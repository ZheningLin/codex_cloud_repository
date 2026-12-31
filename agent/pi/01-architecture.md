# 第一阶段 · 从一次文件读取到最小 Agent

[总览](README.md) · [01 设计哲学与总体架构](#lesson-01) · [02 从零实现最小 Agent](#lesson-02)

四小时后，你将能沿着一条调用链定位 Pi 的主要模块，还能用一个不联网的程序证明工具结果确实进入了下一次模型请求。两讲都沿用同一份样例，先追踪已有系统，再动手搭建。

<a id="lesson-01"></a>

# 第 01 讲：Pi 的设计哲学与总体架构

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第一阶段 · 建立整体认知  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★☆☆☆

---

## 0. 本讲导读

假设你打开终端，启动 Pi，输入这样一句话。

> 请读取当前项目的 package.json，告诉我这个项目使用了哪些依赖。

几秒后，Pi 给出了答案。

这个过程看起来非常简单，但如果让你自己实现这样的功能，你可能会遇到一系列问题。

- 大模型为什么知道需要读取文件？
- 大模型运行在远程服务器上，如何访问本地文件？
- 谁负责执行文件读取操作？
- 文件内容如何重新交给大模型？
- 为什么用户只提问了一次，大模型却可能被调用多次？
- 谁判断任务已经完成？
- 关闭终端后，之前的对话为什么能够恢复？

这些问题背后，正是 Agent 框架需要解决的核心工程问题。

本讲将以这个简单的文件读取任务为主线，逐步拆解 Pi 的整体架构。

### 0.1 学习目标

完成本讲后，你应该能够：

- [ ] 解释什么是 Agent Harness。
- [ ] 理解 Pi 的极简设计哲学。
- [ ] 描述 Pi 的核心模块及其职责边界。
- [ ] 区分 Model、Agent、AgentSession 和 Tool。
- [ ] 理解 Session、Run、Turn、Message、Event 的关系。
- [ ] 独立画出一次工具调用的完整时序图。
- [ ] 根据具体问题定位对应的源码模块。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 理解 Agent 的本质 | 15 min |
| 第二部分 | Pi 的设计哲学 | 10 min |
| 第三部分 | 总体架构与核心模块 | 25 min |
| 第四部分 | 一次请求的完整生命周期 | 25 min |
| 第五部分 | 核心源码阅读 | 20 min |
| 第六部分 | 实验与思考 | 25 min |

---

# 1. 从 LLM 到 Agent

在研究 Pi 之前，我们需要先理解一个问题。

**为什么已经有了大语言模型，还需要 Agent 框架？**

## 1.1 最简单的大模型应用

一个普通的大模型应用可以简化为以下过程。

```mermaid
flowchart LR
    A[用户输入] --> B[应用程序]
    B --> C[大语言模型]
    C --> D[模型输出]
    D --> E[展示结果]
```

对应的 TypeScript 教学伪代码如下。

```typescript
async function chat(input: string) {
    const response = await model.generate(input)

    return response.text
}
```

当用户询问：

> 什么是 TypeScript？

模型可以直接根据已有知识回答。

但是，当用户询问：

> 当前项目的 package.json 中，TypeScript 的版本是多少？

情况发生了变化。

模型缺少回答问题所需的外部信息。它不知道当前项目的实际文件内容，也没有天然获得本地文件系统的访问能力。

我们需要给模型提供一种获取外部信息的机制。

这就是工具调用。

## 1.2 为模型提供工具

假设应用程序向模型声明了一个工具。

```typescript
const readTool = {
    name: "read",

    description: "读取指定路径的文件内容",

    parameters: {
        type: "object",
        properties: {
            path: {
                type: "string"
            }
        },
        required: ["path"]
    }
}
```

模型接收到用户问题和工具描述后，可以返回一段结构化的工具调用请求。

```json
{
  "type": "toolCall",
  "id": "call_001",
  "name": "read",
  "arguments": {
    "path": "package.json"
  }
}
```

注意，此时文件还没有被读取。

模型只是表达了一个操作意图。

真正访问文件系统的是运行在本地的程序。

```typescript
import { readFile } from "node:fs/promises"

async function executeRead(path: string) {
    return await readFile(path, "utf-8")
}
```

运行时执行工具后，将结果重新交给模型。

```json
{
  "role": "toolResult",
  "toolCallId": "call_001",
  "toolName": "read",
  "content": [
    {
      "type": "text",
      "text": "{\"dependencies\":{\"typescript\":\"5.8.3\"}}"
    }
  ],
  "isError": false
}
```

上面的数据结构经过简化，省略了时间戳等辅助字段。

现在模型拥有了回答问题所需的真实信息。

## 1.3 从工具调用发展到 Agent Loop

如果模型读取 `package.json` 后发现，还需要查看 `tsconfig.json`，该怎么办？

如果查看完配置文件后，又需要搜索源码呢？

一个自然的解决方案是允许模型根据每次执行结果，继续决定下一步动作。

```mermaid
flowchart TD
    A[接收用户任务] --> B[构建模型上下文]
    B --> C[调用大模型]
    C --> D{模型是否请求工具}
    D -->|是| E[解析工具名称和参数]
    E --> F[执行工具]
    F --> G[将结果加入上下文]
    G --> B
    D -->|否| H[返回最终答案]
```

这就是最基础的 Agent Loop。

可以用下面的教学伪代码表示。

```typescript
async function runAgent(input: string) {
    const messages = [
        { role: "user", content: input }
    ]

    for (let step = 0; step < 10; step++) {
        const response = await model.generate({
            messages,
            tools
        })

        messages.push(response)

        const calls = response.content.filter(
            item => item.type === "toolCall"
        )

        if (calls.length === 0) {
            return response
        }

        for (const call of calls) {
            const result = await executeTool(call)

            messages.push({
                role: "toolResult",
                toolCallId: call.id,
                content: result
            })
        }
    }

    throw new Error("超过最大执行步数")
}
```

这段代码省略了流式通信、参数验证、错误处理、消息队列和取消机制。最大步数也是教学示例中的保护措施。

即使如此，它已经呈现了 Agent 的核心运行逻辑。

### 1.4 Agent 的基本组成

我们可以暂时用一个公式帮助理解。

> **Agent = Model + Tools + Context + Control Loop + State**

| 组成部分 | 作用 | 类比 |
|---|---|---|
| Model | 理解任务，生成下一步动作 | 决策者 |
| Tools | 与外部环境交互 | 操作能力 |
| Context | 提供当前决策所需的信息 | 工作资料 |
| Control Loop | 协调模型请求与动作执行 | 调度机制 |
| State | 记录运行状态与任务进度 | 工作记录 |

其中，模型负责生成决策，运行时负责协调这些决策的执行。

这也是我们理解 Pi 的起点。

---

# 2. 什么是 Agent Harness？

## 2.1 Harness 的概念

Pi 官方对自身的描述是：

> Pi is a minimal, extensible agent harness that you can make your own.

可以将 Agent Harness 理解为**支撑大模型持续执行任务的软件运行环境**。

它需要解决大量模型调用之外的工程问题。

例如：

- 怎么组织模型输入？
- 怎么注册工具？
- 怎么执行模型请求的操作？
- 怎么处理工具执行失败？
- 怎么保存会话历史？
- 怎么在上下文过长时进行压缩？
- 怎么支持用户中途改变任务？
- 怎么让开发者扩展 Agent 的能力？

这些问题共同构成了 Agent Harness 的职责。

```mermaid
flowchart TB
    U[用户与应用程序]

    subgraph Harness["Agent Harness"]
        A[任务管理]
        B[上下文管理]
        C[Agent Loop]
        D[工具执行]
        E[会话管理]
        F[事件系统]
    end

    M[大语言模型]
    ENV[文件系统 / 命令行 / 外部服务]

    U --> A
    A --> C
    B <--> C
    C <--> M
    C --> D
    D <--> ENV
    D --> B
    C --> E
    C --> F
    F --> U
```

## 2.2 模型与 Harness 的职责边界

以修复一个程序错误为例。

| 任务 | 主要负责方 |
|---|---|
| 理解用户描述的问题 | Model |
| 判断需要阅读哪些文件 | Model |
| 提供可用工具清单 | Harness |
| 打开文件并读取内容 | Harness |
| 分析代码中的错误 | Model |
| 生成修改方案 | Model |
| 校验工具调用参数 | Harness |
| 将修改写入文件 | Harness |
| 实际运行测试 | Harness |
| 分析测试结果 | Model |
| 维护任务状态 | Harness |
| 保存会话历史 | Harness |

实际系统中，两者会共同影响任务结果。

例如，模型可能选择正确的工具，但 Harness 可能因为上下文截断而没有返回完整的文件内容，最终导致模型判断错误。

因此，当 Agent 表现不符合预期时，我们需要具备区分以下问题的能力。

1. 模型能力问题。
2. 上下文组织问题。
3. 工具实现问题。
4. 调度机制问题。
5. 状态管理问题。

这也是学习 Agent 工程实现的价值所在。

---

# 3. Pi 的设计哲学

理解 Pi 的架构，需要先理解开发者为什么这样组织系统。

## 3.1 极简内核

Pi 的核心设计选择之一，是尽可能保持 Agent 运行时的通用性。

考虑以下两个应用场景。

**场景 A：编程助手**

需要以下工具：

```text
read
write
edit
bash
```

**场景 B：数据分析助手**

需要以下工具：

```text
query_database
execute_python
generate_chart
export_report
```

虽然两个应用的业务能力不同，但它们都需要：

- 调用模型。
- 管理消息。
- 执行工具。
- 处理执行结果。
- 控制任务循环。
- 提供运行事件。

这些能力可以抽象成一个通用的 Agent Core。

```mermaid
flowchart TD
    A[编程助手] --> D[Agent Core]
    B[数据分析助手] --> D
    C[其他智能体应用] --> D

    D --> E[模型抽象]
    D --> F[工具接口]
    D --> G[状态与事件]

    A -.-> H[文件操作工具]
    B -.-> I[数据分析工具]
    C -.-> J[业务工具]
```

这意味着，同一套 Agent Core 可以支持不同类型的应用。

## 3.2 通过组合构建 Agent

假设我们要创建一个具备文件读取能力的 Agent。

从概念上看，可以这样组织。

```typescript
const agent = new Agent({
    initialState: {
        model: selectedModel,
        systemPrompt: systemPrompt,
        tools: [
            readTool,
            searchTool
        ],
        messages: []
    },

    streamFn: modelStream
})
```

这段代码展示了 Pi 中重要的设计思想。

- 模型可以替换。
- 工具可以替换。
- 系统提示词可以调整。
- 历史消息可以恢复。
- 模型通信方式可以注入。

Agent Core 通过稳定的接口协调这些组件。

这种设计方式称为 **Composition，组合**。

后面我们还将看到，Pi 的测试代码正是利用这些接口，将真实大模型替换为模拟模型，从而测试整个 Agent Loop。

## 3.3 通过扩展提供额外能力

很多功能并非所有用户都需要。

例如：

- Plan Mode。
- Sub-Agent。
- 特定的权限审批流程。
- 企业内部代码规范检查。
- 自定义命令。
- 特定业务系统集成。

Pi 允许开发者使用 Extension 机制实现这些功能。

```text
Pi Core
    │
    ├── Extension A：操作审批
    ├── Extension B：任务规划
    ├── Extension C：子 Agent
    ├── Extension D：日志审计
    └── Extension E：企业内部工具
```

这里需要特别理解，**扩展能力与核心能力的边界是一项架构设计决策**。

将功能放进内核，能够提供统一行为，但会增加内核复杂度。

将功能放进扩展，能够提升灵活性，同时也需要处理扩展兼容性、生命周期、权限和错误隔离等问题。

Pi 的设计值得研究的地方，就在于它如何通过一套相对精简的运行机制，支撑丰富的上层功能。

## 3.4 事件驱动

Agent 的工作过程可能持续几秒，也可能持续几分钟。

如果接口只能返回最终结果，用户很难知道当前发生了什么。

Pi 使用事件向外部暴露执行过程。

例如：

```text
agent_start
turn_start
message_start
message_update
message_end
tool_execution_start
tool_execution_end
turn_end
agent_end
```

上层应用可以订阅这些事件，分别用于：

- 实时显示模型输出。
- 展示工具执行状态。
- 记录运行日志。
- 更新应用界面。
- 统计模型使用量。
- 触发扩展逻辑。

这样，Agent 的执行逻辑与界面展示逻辑就可以相对独立地演进。

---

# 4. Pi 的总体工程架构

## 4.1 Monorepo 工程组织

Pi 采用 Monorepo 的工程组织方式，将多个相互关联的 TypeScript Package 放在同一个代码仓库中维护。

源码地址：

[https://github.com/earendil-works/pi](https://github.com/earendil-works/pi)

本课程重点关注以下目录。

```text
pi/
├── packages/
│   │
│   ├── ai/
│   │   └── src/
│   │       ├── types.ts
│   │       ├── models.ts
│   │       ├── api/
│   │       ├── providers/
│   │       └── utils/
│   │
│   ├── agent/
│   │   └── src/
│   │       ├── agent.ts
│   │       ├── agent-loop.ts
│   │       ├── types.ts
│   │       └── stream-fn.ts
│   │
│   ├── coding-agent/
│   │   └── src/
│   │       ├── core/
│   │       │   ├── sdk.ts
│   │       │   ├── agent-session.ts
│   │       │   ├── session-manager.ts
│   │       │   ├── system-prompt.ts
│   │       │   ├── tools/
│   │       │   ├── extensions/
│   │       │   └── compaction/
│   │       └── modes/
│   │           ├── interactive/
│   │           ├── print-mode.ts
│   │           └── rpc/
│   │
│   └── tui/
│       └── src/
│           ├── tui.ts
│           ├── components/
│           └── ...
│
├── package.json
└── README.md
```

以上是经过筛选的目录结构。仓库还包含其他配套 Package，本讲暂不展开。

## 4.2 核心模块关系

```mermaid
flowchart TB
    subgraph Interface["交互与接入层"]
        CLI[Interactive CLI]
        JSON[Print / JSON]
        RPC[RPC]
        SDK[TypeScript SDK]
    end

    subgraph Coding["应用层 · pi-coding-agent"]
        AS[AgentSession]
        SM[SessionManager]
        CM[Compaction]
        EX[Extensions]
        TL[Built-in Tools]
    end

    subgraph Core["运行时层 · pi-agent-core"]
        AG[Agent]
        LOOP[Agent Loop]
        STATE[Agent State]
        EVENT[Agent Events]
    end

    subgraph AI["模型层 · pi-ai"]
        MODEL[Model]
        STREAM[Streaming API]
        PROVIDER[Provider Adapter]
    end

    TUI[pi-tui]
    LLM[大语言模型服务]
    OS[操作系统与文件系统]

    CLI --> TUI
    CLI --> AS
    JSON --> AS
    RPC --> AS
    SDK --> AS

    AS --> SM
    AS --> CM
    AS --> EX
    AS --> AG
    AS --> TL

    AG --> LOOP
    AG --> STATE
    LOOP --> EVENT

    LOOP --> STREAM
    STREAM --> MODEL
    STREAM --> PROVIDER
    PROVIDER --> LLM

    LOOP -->|通过工具接口调用| TL
    TL --> OS

    EVENT -.-> AS
```

这张图描述的是主要运行时协作关系，包含接口调用、组件组合与事件传递。

接下来逐个理解这些模块。

---

## 4.3 pi-ai：模型访问层

**核心职责：为不同的大语言模型提供统一的调用方式。**

源码目录：

[packages/ai/src](https://github.com/earendil-works/pi/tree/v1.12.0/packages/ai/src)

不同模型提供商的接口存在很多差异。

例如：

| 差异 | 具体表现 |
|---|---|
| 请求格式 | 消息结构、参数名称不同 |
| 模型能力 | 图片、工具调用、推理能力不同 |
| 流式协议 | 增量事件格式不同 |
| 工具调用 | 参数和结果格式不同 |
| Token 统计 | 使用量字段不同 |
| 错误处理 | 错误码和重试规则不同 |

如果这些差异直接进入 Agent Loop，主循环中就会出现大量针对具体模型的判断。

```typescript
if (provider === "openai") {
    // 处理 OpenAI 格式
}

if (provider === "anthropic") {
    // 处理 Anthropic 格式
}

if (provider === "google") {
    // 处理 Google 格式
}
```

随着模型提供商不断增加，维护成本也会随之上升。

Pi 将这些差异尽可能封装在 `pi-ai` 层。

```mermaid
flowchart TD
    A[Agent Core] --> B[统一模型调用接口]
    B --> C[OpenAI Adapter]
    B --> D[Anthropic Adapter]
    B --> E[Google Adapter]
    B --> F[其他 Provider]
```

Agent Core 可以面向统一的数据类型和事件接口编程。

本阶段先记住三个核心概念。

| 概念 | 含义 |
|---|---|
| Model | 描述模型身份、能力与调用配置 |
| Message | 模型通信使用的消息结构 |
| Stream | 持续返回模型响应事件的接口 |

**设计价值**

当我们替换模型时，Agent 的任务循环、工具执行和会话管理通常可以继续复用。

---

## 4.4 pi-agent-core：Agent 运行时内核

**核心职责：协调模型、消息、状态和工具之间的交互。**

源码目录：

[packages/agent/src](https://github.com/earendil-works/pi/tree/v1.12.0/packages/agent/src)

这是整个系列中最值得深入阅读的模块。

重点关注三个文件。

| 文件 | 职责 |
|---|---|
| [agent.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts) | Agent 对象、状态管理、消息队列、生命周期 |
| [agent-loop.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts) | 模型请求、工具执行、循环调度 |
| [types.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts) | 核心接口、消息类型、事件定义 |

这里存在一个非常重要的设计区分。

### Agent 与 Agent Loop 的区别

`Agent` 是一个有状态的对象。

它需要知道：

- 当前使用哪个模型。
- 当前存在哪些消息。
- 当前有哪些工具。
- 是否正在运行。
- 是否存在等待执行的消息。
- 谁订阅了运行事件。

`Agent Loop` 则负责执行具体的运行过程。

它关心：

- 下一次模型请求应该什么时候发出。
- 是否出现了工具调用。
- 工具结果如何加入上下文。
- 是否需要继续执行下一轮。
- 什么时候结束。

可以将它们的关系理解为：

```text
Agent
│
├── 持有运行状态
├── 管理消息队列
├── 管理事件订阅
├── 提供对外操作接口
│
└── 启动 Agent Loop
        │
        ├── 请求模型
        ├── 执行工具
        ├── 回填结果
        └── 决定是否继续
```

这种设计使开发者既可以通过高级的 `Agent` 对象运行任务，也可以直接调用底层循环接口，构建自己的调度方式。

---

## 4.5 pi-coding-agent：编程智能体应用层

**核心职责：将通用 Agent Core 组装成一个完整的编程助手。**

源码目录：

[packages/coding-agent/src/core](https://github.com/earendil-works/pi/tree/v1.12.0/packages/coding-agent/src/core)

这个模块包含大量面向实际使用场景的工程实现。

### 核心组件

| 组件 | 文件或目录 | 功能 |
|---|---|---|
| AgentSession | `agent-session.ts` | 管理完整的智能体会话 |
| SessionManager | `session-manager.ts` | 保存与恢复会话树 |
| SDK | `sdk.ts` | 创建并组装智能体 |
| Tools | `tools/` | 提供文件操作与命令执行 |
| Compaction | `compaction/` | 上下文压缩 |
| Extensions | `extensions/` | 扩展运行机制 |
| Skills | `skills.ts` | 技能发现与加载 |
| System Prompt | `system-prompt.ts` | 系统提示词构建 |
| ResourceLoader | `resource-loader.ts` | 加载项目资源与配置 |

其中，最核心的对象是 `AgentSession`。

### 为什么已经有 Agent，还需要 AgentSession？

假设一个 Agent 已经能够正常调用模型和执行工具。

现在产品提出了新的需求：

- 启动时自动读取项目配置。
- 支持恢复昨天的历史会话。
- 用户输入 `/compact` 时执行压缩。
- 自动加载项目中的技能。
- 允许扩展拦截工具调用。
- 模型请求失败后进行自动恢复。

这些需求中，有相当一部分属于应用层的会话管理与业务编排。

如果全部放入 Agent Core，通用内核会逐渐与具体产品绑定。

Pi 使用 `AgentSession` 承担这些上层职责。

```mermaid
flowchart TD
    A[AgentSession] --> B[Agent]
    A --> C[SessionManager]
    A --> D[Extension Runtime]
    A --> E[Context Compaction]
    A --> F[Resource Loader]

    B --> G[Agent Loop]
    G --> H[Model]
    G --> I[Tools]
```

后续课程需要始终注意这个边界。

**Agent Core 管理通用执行机制，AgentSession 管理具体应用会话。**

---

## 4.6 pi-tui：终端交互框架

**核心职责：在终端中构建交互式用户界面。**

源码目录：

[packages/tui/src](https://github.com/earendil-works/pi/tree/v1.12.0/packages/tui/src)

一个成熟的终端智能体需要支持：

- 多行文本输入。
- 文件自动补全。
- Markdown 渲染。
- 流式输出。
- 工具执行状态。
- 快捷键。
- 屏幕局部刷新。
- 用户交互组件。

这些能力本身就构成了一个独立的工程领域。

Pi 将终端 UI 抽离为独立 Package，使其能够与 Agent 运行时分开演进。

这也解释了为什么 Pi 可以提供多种使用方式。

| 使用方式 | 适用场景 |
|---|---|
| Interactive | 在终端中进行交互式编程 |
| Print | 执行一次任务并输出最终结果 |
| JSON | 输出结构化事件，方便程序处理 |
| RPC | 由其他进程控制 Pi |
| SDK | 在 TypeScript 应用中直接嵌入 Pi |

这些入口共享主要的 Agent 和会话机制。

即使完全不使用终端 UI，我们仍可以通过 SDK 构建自己的智能体应用。

---

# 5. 理解 Pi 的五个核心概念

这是本讲最重要的基础知识之一。

如果没有准确理解这五个概念，后续阅读源码时很容易混淆不同层级的执行过程。

## 5.1 Session：会话

Session 表示一次可以持续进行、保存和恢复的对话。

例如：

```text
Session A
│
├── 用户：这个项目使用了什么框架？
├── Agent：分析项目依赖……
│
├── 用户：帮我增加一个接口。
├── Agent：读取文件并修改代码……
│
└── 用户：运行测试。
    └── Agent：执行测试并分析结果……
```

一个 Session 可以包含多次用户交互。

Pi 使用 JSONL 文件保存持久化会话，并通过树形结构管理历史分支。

## 5.2 Run：一次 Agent 运行

Run 表示 Agent Core 从开始执行到本次底层执行结束的过程。

通常可以通过以下两个事件识别。

```text
agent_start
    ...
agent_end
```

在普通情况下，用户提交一次任务会触发一次底层 Run。

如果应用层发生自动重试、上下文恢复或其他继续执行逻辑，一次用户请求也可能触发多个底层 Run。

## 5.3 Turn：一次模型响应及其工具执行

这是 Pi 中一个非常值得注意的定义。

在 Pi 中，一次 Turn 包含：

- 一次助手响应。
- 该响应产生的工具调用。
- 对应的工具执行结果。

例如，用户要求读取文件。

```text
Turn 1
    模型请求读取 package.json
    工具执行读取操作
    工具返回文件内容

Turn 2
    模型根据文件内容回答问题
```

因此，一个用户问题完全可能对应多个 Turn。

一次 Turn 也可以包含多个工具调用。

## 5.4 Message：消息

Message 是参与对话和模型上下文构建的数据单元。

本讲先关注三种常见角色。

| Role | 含义 |
|---|---|
| `user` | 用户输入 |
| `assistant` | 模型生成的内容，包括工具调用 |
| `toolResult` | 工具执行结果 |

Pi 还支持系统消息及应用层自定义消息等类型，后续课程再详细分析。

## 5.5 Event：事件

Event 用于描述运行过程中发生的事情。

例如：

```text
message_start
message_update
message_end
tool_execution_start
tool_execution_end
```

Message 与 Event 的关系可以通过流式输出理解。

假设模型最终输出：

```text
Hello World
```

界面可能依次收到：

```text
message_start
message_update    "Hello"
message_update    " World"
message_end       "Hello World"
```

这里对应一条完成的助手消息，以及多个描述消息生成过程的事件。

### 五个概念的层次关系

```text
Session
│
├── Run 1
│   │
│   ├── Turn 1
│   │   ├── User Message
│   │   ├── Assistant Message（请求工具）
│   │   └── ToolResult Message
│   │
│   └── Turn 2
│       └── Assistant Message（最终回答）
│
└── Run 2
    │
    └── Turn 1
        ├── User Message
        └── Assistant Message

Event 描述上述各阶段的运行过程
```

这是一条正常执行路径的概念示意。实际会话可能包含额外的系统消息、扩展消息和恢复过程。

---

# 6. 一次用户请求的完整生命周期

现在回到本讲开头的问题。

> 请读取当前项目的 package.json，告诉我 TypeScript 的版本。

为了便于分析，我们假设项目文件内容如下。

```json
{
  "name": "demo-project",
  "dependencies": {
    "typescript": "5.8.3",
    "react": "19.0.0"
  }
}
```

我们假设本次任务使用一次工具调用完成，没有额外重试和扩展干预。

## 6.1 完整时序图

```mermaid
sequenceDiagram
    actor User as 用户
    participant UI as 交互层
    participant Session as AgentSession
    participant Agent as Agent Core
    participant AI as pi-ai
    participant Model as 大模型
    participant Tool as Read Tool
    participant FS as 文件系统

    User->>UI: 查询 TypeScript 版本
    UI->>Session: prompt()
    Session->>Session: 准备输入和上下文
    Session->>Agent: agent.prompt()

    Note over Agent,Model: Turn 1

    Agent->>AI: 发起模型请求
    AI->>Model: 发送消息与工具定义
    Model-->>AI: 返回 read 工具调用
    AI-->>Agent: AssistantMessage

    Agent->>Tool: execute(package.json)
    Tool->>FS: 读取文件
    FS-->>Tool: 文件内容
    Tool-->>Agent: ToolResult

    Agent->>Agent: 将工具结果加入历史

    Note over Agent,Model: Turn 2

    Agent->>AI: 携带工具结果再次请求
    AI->>Model: 发送更新后的上下文
    Model-->>AI: TypeScript 版本为 5.8.3
    AI-->>Agent: AssistantMessage

    Agent-->>Session: agent_end
    Session-->>UI: agent_settled
    UI-->>User: 展示最终结果
```

为了突出主线，图中省略了流式事件转发、消息持久化和部分启动过程。真实界面可以在任务执行过程中持续展示内容。

---

## 6.2 第一步：接收用户输入

用户输入以下文本。

```text
请读取 package.json，告诉我 TypeScript 的版本。
```

交互层将用户输入提交给 `AgentSession`。

概念上相当于：

```typescript
await session.prompt(
    "请读取 package.json，告诉我 TypeScript 的版本。"
)
```

在进入 Agent Core 之前，应用层可能需要完成：

- 输入处理。
- 技能与模板展开。
- 模型配置检查。
- 身份认证检查。
- 当前运行状态检查。
- 扩展事件处理。

准备完成后，AgentSession 将消息交给 Agent。

```typescript
await this.agent.prompt(messages)
```

**源码入口**

[agent-session.ts · prompt()](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2257-L2310)

---

## 6.3 第二步：构建第一次模型请求

此时模型还不知道文件内容。

它能够看到的主要信息包括：

- 系统指令。
- 用户输入。
- 可用工具及其参数描述。
- 当前有效历史。
- 模型调用配置。

为了便于阅读，我们使用简化后的逻辑请求结构表示。

```json
{
  "systemPrompt": "你是一个编程助手。",
  "messages": [
    {
      "role": "user",
      "content": "读取 package.json，查询 TypeScript 版本。"
    }
  ],
  "tools": [
    {
      "name": "read",
      "description": "读取文件"
    }
  ]
}
```

这里有一个非常重要的细节。

**模型能够看到工具描述，但通常不会收到工具对应的本地 TypeScript 实现。**

模型只需要知道：

- 工具叫什么。
- 工具能做什么。
- 应该提供哪些参数。

工具的执行逻辑保留在应用程序中。

---

## 6.4 第三步：模型生成工具调用

模型判断需要读取文件，返回一条助手消息。

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "toolCall",
      "id": "call_001",
      "name": "read",
      "arguments": {
        "path": "package.json"
      }
    }
  ],
  "stopReason": "toolUse"
}
```

Agent Loop 从助手消息中提取工具调用。

Pi 源码中的关键逻辑如下。

```typescript
const toolCalls = message.content.filter(
    (c) => c.type === "toolCall"
)
```

源码位置：

[agent-loop.ts · 工具调用识别](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L267-L287)

这段代码也说明了为什么模型输出不能仅被当作普通字符串处理。

一次 AssistantMessage 可以包含多个内容块，其中可能同时存在文本和工具调用。

---

## 6.5 第四步：实际执行工具

Agent Core 找到名称为 `read` 的工具。

Pi 的读取工具定义位于：

[tools/read.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L232-L262)

简化后的工具结构如下。

```typescript
{
    name: "read",

    description: "Read the contents of a file",

    parameters: readSchema,

    async execute(toolCallId, params, signal) {
        // 解析文件路径
        // 检查取消信号
        // 读取文件
        // 处理内容长度
        // 返回结果
    }
}
```

实际实现还需要考虑：

- 相对路径和绝对路径。
- 文件是否存在。
- 操作系统访问权限。
- 图片文件。
- 大文件读取。
- 内容截断。
- 取消操作。

这些都是一个看起来简单的 `read` 工具背后的工程问题。

### 为什么需要限制文件读取长度？

假设模型请求读取一个 500 MB 的日志文件。

如果工具直接将全部内容放入模型上下文，就可能导致：

- 内存消耗过大。
- 超出模型上下文窗口。
- Token 成本增加。
- 有效信息被大量无关内容淹没。

因此，工具实现还承担着控制输入规模的职责。

---

## 6.6 第五步：构建工具结果

工具完成读取后，Agent Core 将执行结果转换成一条 ToolResultMessage。

```json
{
  "role": "toolResult",
  "toolCallId": "call_001",
  "toolName": "read",
  "content": [
    {
      "type": "text",
      "text": "{\"dependencies\":{\"typescript\":\"5.8.3\",\"react\":\"19.0.0\"}}"
    }
  ],
  "isError": false
}
```

这里重点关注一个字段。

```text
toolCallId = call_001
```

它对应前面模型生成的：

```text
toolCall.id = call_001
```

二者构成一次调用与结果之间的关联关系。

假设模型同时请求读取两个文件。

```text
call_001 → package.json
call_002 → tsconfig.json
```

即使第二个读取操作先完成，运行时仍可以通过调用 ID 将结果关联到正确的请求。

源码位置：

[agent-loop.ts · createToolResultMessage()](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L933-L947)

---

## 6.7 第六步：将工具结果加入上下文

这是 Agent 工程中最重要的动作之一。

```typescript
for (const result of toolResults) {
    currentContext.messages.push(result)
    newMessages.push(result)
}
```

源码位置：

[agent-loop.ts · 工具结果回填](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L280-L286)

这里存在两个消息集合。

| 集合 | 作用 |
|---|---|
| `currentContext.messages` | 当前循环使用的上下文消息 |
| `newMessages` | 本次运行新增的消息 |

经过这一步，模型下一次请求就有机会获得刚刚读取的文件内容。

当前对话在逻辑上变成了：

```text
User
    查询 TypeScript 版本

Assistant
    请求 read(package.json)

ToolResult
    返回 package.json 的内容
```

第一轮 Turn 至此结束。

需要注意，框架仍然可能在下一次模型请求之前进行上下文转换、压缩和格式适配。

---

## 6.8 第七步：第二次请求大模型

第二次请求与第一次请求最大的区别在于上下文发生了变化。

| 信息 | 第一次请求 | 第二次请求 |
|---|---|---|
| 系统指令 | 有 | 有 |
| 用户问题 | 有 | 有 |
| 工具描述 | 有 | 有 |
| 已发出的工具调用 | 无 | 有 |
| 文件内容 | 无 | 有 |

模型现在可以依据真实文件内容进行回答。

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "该项目使用的 TypeScript 版本是 5.8.3。"
    }
  ],
  "stopReason": "stop"
}
```

本次响应没有新的工具调用。

如果也没有其他待处理消息和继续执行要求，Agent Loop 就可以结束。

---

## 6.9 第八步：任务完成

在这个例子中，整个过程包含：

| 指标 | 数量 |
|---|---:|
| 用户输入 | 1 |
| 底层 Agent Run | 1 |
| Turn | 2 |
| 模型请求 | 2 |
| 工具执行 | 1 |
| 最终回答 | 1 |

这是本讲应该建立的第一个重要认知。

> **用户只提交了一次任务，但 Agent 可以在内部进行多次模型请求和工具执行。**

---

# 7. 从事件系统观察整个执行过程

前面我们从调用链理解了整个任务。

现在换一个视角，通过事件观察同一个过程。

## 7.1 事件时间线

以下为教学场景对应的简化事件序列，省略系统消息、部分增量事件及其他辅助事件。

```text
agent_start
│
├── turn_start                         # Turn 1
│   │
│   ├── message_start      user
│   ├── message_end        user
│   │
│   ├── message_start      assistant
│   ├── message_update     toolCall
│   ├── message_end        assistant
│   │
│   ├── tool_execution_start   read
│   ├── tool_execution_end     read
│   │
│   ├── message_start      toolResult
│   ├── message_end        toolResult
│   │
│   └── turn_end
│
├── turn_start                         # Turn 2
│   │
│   ├── message_start      assistant
│   ├── message_update     text
│   ├── message_end        assistant
│   │
│   └── turn_end
│
agent_end
│
agent_settled
```

## 7.2 四个容易混淆的结束事件

| 事件 | 说明 | 是否代表整个任务结束 |
|---|---|---|
| `message_end` | 一条消息生成完成 | 否 |
| `tool_execution_end` | 一项工具执行流程结束 | 否 |
| `turn_end` | 一次模型响应及相应工具处理结束 | 否 |
| `agent_end` | 一次底层 Agent Run 结束 | 不一定 |

此外，当前版本还提供了应用层事件：

```text
agent_settled
```

它表示本次会话级运行没有剩余的自动继续工作。

为什么 `agent_end` 之后还需要 `agent_settled`？

因为底层 Agent 执行结束后，AgentSession 还可能进行：

- 自动重试。
- 上下文溢出恢复。
- 压缩后的继续执行。
- 队列消息处理。

如果我们开发一个桌面应用，希望在任务完全停止后重新启用发送按钮，就需要考虑这个差别。

即便收到了 `agent_settled`，仍然需要根据错误信息和 `aborted` 等字段判断任务实际结果。

**执行结束和执行成功是两个不同的判断。**

官方文档：

[Pi JSON Event Format](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/json.md#L48-L60)

---

# 8. 源码精读：沿着一条主线阅读

第一次阅读大型开源工程时，最容易出现的问题是从入口文件开始逐行阅读，随后陷入大量配置、类型和初始化细节。

本讲建议采用**问题驱动的源码阅读方式**。

只追踪一条主线。

```text
用户输入
    ↓
AgentSession.prompt()
    ↓
Agent.prompt()
    ↓
runAgentLoop()
    ↓
runLoop()
    ↓
streamAssistantResponse()
    ↓
executeToolCalls()
    ↓
工具结果回填
    ↓
下一轮模型请求
```

下面选择五个关键阅读点。

## 8.1 阅读点一：Agent 是如何创建的？

源码：

[sdk.ts · 创建 Agent](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L396-L448)

经过删减后，可以看到如下结构。

```typescript
const agent = new Agent({
    initialState: {
        systemPrompt: "",
        model,
        thinkingLevel,
        tools: [],
        messages: existingSession.messages
    },

    convertToLlm: convertToLlmWithBlockImages,

    streamFn: async (model, context, options) => {
        // 省略请求选项和缓存处理
        return modelRuntime.streamSimple(
            model,
            context,
            requestOptions
        )
    },

    transformContext: async (messages) => {
        // 允许扩展处理上下文
    }
})
```

### 观察重点

这里体现了三种重要的抽象。

| 字段 | 含义 |
|---|---|
| `streamFn` | 注入模型通信能力 |
| `convertToLlm` | 将内部消息转换为模型兼容消息 |
| `transformContext` | 在模型请求之前处理上下文 |

还有一个值得思考的细节。

为什么创建 Agent 时：

```typescript
systemPrompt: ""
tools: []
```

系统提示词和工具列表是空的？

因为在这条 SDK 初始化路径中，后续还有 AgentSession 的运行时装配过程，需要结合资源、扩展和工具配置构建最终的可用能力。

这就是分阶段初始化的体现。

---

## 8.2 阅读点二：Agent 如何启动运行循环？

源码：

[agent.ts · runPromptMessages()](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L446-L461)

重点寻找以下调用：

```typescript
await runAgentLoop(...)
```

阅读时尝试回答三个问题。

1. 用户输入从哪里获得？
2. 当前运行状态如何传入？
3. Agent Loop 发出的事件交给谁处理？

特别关注下面这个回调。

```typescript
(event) => this.processEvents(event)
```

这意味着底层 Agent Loop 发出的事件也会进入 Agent 自身的状态处理逻辑。

事件既服务于外部界面，也参与内部状态维护。

---

## 8.3 阅读点三：主循环在哪里？

源码：

[agent-loop.ts · runLoop()](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L172-L330)

第一次阅读时，先搜索三个关键位置。

### 位置 A：请求模型

```typescript
const message = await streamAssistantResponse(...)
```

### 位置 B：识别工具调用

```typescript
const toolCalls = message.content.filter(
    (c) => c.type === "toolCall"
)
```

### 位置 C：执行工具

```typescript
await executeToolCalls(...)
```

然后观察这些代码外围的循环条件。

你会发现，实际的 Pi Agent Loop 比本讲开头的最小循环复杂得多。

它还需要考虑：

- 用户中途追加的消息。
- Follow-up 队列。
- 模型响应被截断。
- 显式继续或结束要求。
- 异常和取消。
- 工具批次要求提前终止。

这些细节将在第 06 讲中逐行分析。

本讲先建立主干认知。

---

## 8.4 阅读点四：模型请求前发生了什么？

源码：

[agent-loop.ts · streamAssistantResponse()](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L390-L417)

关键逻辑如下。

```typescript
let messages = context.messages

if (config.transformContext) {
    messages = await config.transformContext(
        messages,
        signal
    )
}

const llmMessages =
    await config.convertToLlm(messages)
```

这里需要特别注意执行顺序。

```mermaid
flowchart LR
    A[AgentMessage 数组] --> B[transformContext]
    B --> C[转换后的内部消息]
    C --> D[convertToLlm]
    D --> E[模型兼容消息]
    E --> F[模型请求]
```

为什么需要这两个步骤？

因为 Agent 内部维护的消息与模型实际接受的消息可能存在差异。

例如，应用程序内部可能存在以下消息。

```text
用户消息
助手消息
工具执行结果
自定义扩展消息
本地命令执行记录
系统通知
```

其中有些信息适合发送给模型，有些需要转换，还有些只用于应用内部展示。

这说明：

> **Agent 保存的全部历史记录，与一次模型请求实际使用的上下文，可以是不同的数据集合。**

这是后续研究上下文工程与会话存储时非常重要的基础。

---

## 8.5 阅读点五：工具究竟在哪里执行？

源码：

[agent-loop.ts · executePreparedToolCall()](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L860)

重点寻找：

```typescript
const result = await prepared.tool.execute(...)
```

到了这里，Agent Core 真正调用了一个具体工具的实现。

对于文件读取任务，执行路径最终进入：

```text
packages/coding-agent/src/core/tools/read.ts
```

对于自定义数据库工具，则可能进入开发者自己编写的：

```text
extensions/database-tool.ts
```

Agent Core 只需要知道如何通过统一接口调用工具并处理结果。

它无需理解每一种业务工具的具体实现。

这正是工具系统能够扩展的重要原因。

---

# 9. 动手实验

## 实验一：通过官方测试理解 Agent Loop

**难度**：★☆☆☆☆  
**预计时间**：15 分钟  
**前置条件**：无需 API Key，无需安装 Pi。

打开官方测试文件：

[agent-loop.test.ts · should handle tool calls and results](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L358-L452)

这个测试非常适合第一次学习 Agent 框架。

它没有依赖真实大模型，而是通过模拟响应测试工具调用过程。

### 步骤一：找到模拟工具

测试定义了一个名为 `echo` 的工具。

其逻辑可以简化为：

```typescript
async function execute(params) {
    return {
        content: [
            {
                type: "text",
                text: `echoed: ${params.value}`
            }
        ]
    }
}
```

输入：

```json
{
  "value": "hello"
}
```

输出：

```text
echoed: hello
```

### 步骤二：找到模拟大模型

测试通过 `streamFn` 控制两次模型响应。

```text
第一次调用
    返回 echo 工具请求

第二次调用
    返回最终文本 done
```

整个模型行为是确定的。

这样做的好处是，即使没有真正的大模型，我们仍然能够测试：

- Agent 是否正确识别工具调用。
- 工具是否被执行。
- 工具执行事件是否产生。
- 工具结果是否进入运行返回的消息集合。
- Agent 是否能够继续完成任务。

### 步骤三：寻找测试断言

在测试代码中找到：

```typescript
expect(executed).toEqual(["hello"])
```

它验证了什么？

它验证工具实际执行了一次，并且接收到了预期参数。

接着找到：

```typescript
expect(toolStart).toBeDefined()
expect(toolEnd).toBeDefined()
```

它验证工具执行生命周期事件确实产生。

最后，观察测试如何从返回消息中查找：

```typescript
message.role === "toolResult"
```

并验证经过 `afterToolCall` 处理的使用量信息。

### 思考题

如果只验证模型最后返回了 `done`，能否证明工具被正确执行？

不能。

因为这里的模型响应是预先编写好的，即使工具实现出现错误，模拟模型仍然可能返回同样的 `done`。

因此，一个可靠的 Agent 测试需要检查中间状态和实际执行结果。

---

## 实验二：观察一次真实的 Agent 执行过程

**难度**：★★☆☆☆  
**预计时间**：10 分钟  
**前置条件**：已安装对应版本的 Pi，完成模型配置，并安装 `jq`。

本实验为选做内容，会产生真实模型请求。

准备一个独立的测试目录，其中只有一个普通的 `package.json`。

```json
{
  "name": "pi-lesson-01",
  "dependencies": {
    "typescript": "5.8.3"
  }
}
```

在该目录中执行：

```bash
pi --mode json \
  --no-session \
  --no-extensions \
  --no-skills \
  --no-context-files \
  --tools read \
  "请使用 read 工具读取 package.json，并告诉我 TypeScript 的版本。"
```

其中各参数的作用如下。

| 参数 | 作用 |
|---|---|
| `--mode json` | 按 JSONL 输出运行事件 |
| `--no-session` | 不保存本次会话文件 |
| `--no-extensions` | 关闭自动发现、已配置及内置扩展 |
| `--no-skills` | 关闭自动发现和已配置的技能 |
| `--no-context-files` | 关闭项目上下文文件发现 |
| `--tools read` | 选择读取工具 |

这些参数用于减少其他功能对实验结果的影响。工具选择本身不提供操作系统级文件隔离，因此应在无敏感资料的测试环境下执行。

如果事件输出太多，可以使用 `jq` 过滤。

```bash
pi --mode json \
  --no-session \
  --no-extensions \
  --no-skills \
  --no-context-files \
  --tools read \
  "请使用 read 工具读取 package.json，并告诉我 TypeScript 的版本。" |
jq -c '
  select(
    .type != "message_update" and
    .type != "message_start"
  ) |
  [
    .type,
    .message.role,
    .toolName,
    .toolCallId,
    .isError,
    .aborted
  ]
'
```

### 实验记录表

请根据实际事件填写以下内容。

| 观察指标 | 实际结果 |
|---|---|
| `agent_start` 次数 | |
| `turn_start` 次数 | |
| Assistant Message 数量 | |
| `tool_execution_start` 次数 | |
| 工具名称 | |
| Tool Call ID | |
| 工具是否成功 | |
| `turn_end` 次数 | |
| `agent_end` 次数 | |
| 是否收到 `agent_settled` | |
| 最终回答 | |

真实模型具有一定的不确定性，如果执行轨迹与示例不同，应根据事件记录解释产生差异的原因。

---

# 10. 工程设计思考

学完基础架构后，我们进一步思考四个工程问题。

## 10.1 为什么 Agent Core 不直接调用某个模型的 API？

如果直接依赖某一个模型服务商，替换模型就可能需要修改主循环。

通过统一接口和注入的 `streamFn`，可以实现：

- 切换模型。
- 接入自定义模型。
- 使用模拟模型开展测试。
- 在模型调用前后增加监控。
- 独立处理不同 Provider 的通信差异。

对应的软件工程思想是**依赖注入与接口隔离**。

## 10.2 为什么工具参数必须校验？

模型生成的工具参数不一定符合预期。

例如：

```json
{
  "name": "read",
  "arguments": {
    "limit": "很多"
  }
}
```

这个请求缺少文件路径，而且 `limit` 的类型错误。

工具运行时需要在执行前检查参数，并将可理解的错误信息返回给模型。

对可能产生副作用的工具，还需要进行权限与业务规则检查。

## 10.3 为什么工具执行失败后，Agent 仍然可以继续？

假设运行时尝试读取：

```text
package.json
```

但是文件并不存在。

工具可以返回一条失败结果。

```json
{
  "role": "toolResult",
  "toolCallId": "call_001",
  "toolName": "read",
  "isError": true,
  "content": [
    {
      "type": "text",
      "text": "File not found: package.json"
    }
  ]
}
```

模型获得这个结果后，还可以尝试：

- 查看当前目录。
- 判断项目结构。
- 尝试其他文件位置。
- 向用户说明无法完成的原因。

对于 Agent 来说，一次工具失败也可能提供有价值的环境信息。

这正是 Agent Loop 相比固定执行流程具有适应性的原因之一。

## 10.4 为什么需要把会话持久化与模型上下文分开？

假设一个用户与 Agent 连续交互了三天。

历史记录已经超过模型能够接受的最大上下文窗口。

此时存在两个不同的问题。

| 问题 | 解决方式 |
|---|---|
| 如何保留完整工作记录？ | 会话持久化 |
| 下一次模型请求应使用哪些信息？ | 上下文选择与压缩 |

Pi 的会话树可以保留原始历史，同时利用压缩摘要构建后续模型请求。

因此，历史保存量不必严格等于模型每次接收到的信息量。

这一部分将在第 11、12 讲深入展开。

---

# 11. 本讲知识地图

```mermaid
mindmap
  root((Pi Agent))
    设计思想
      极简内核
      组合
      依赖注入
      事件驱动
      扩展机制
    模型层 pi-ai
      Provider
      Model
      Message
      Streaming
    运行时 pi-agent-core
      Agent
      Agent Loop
      Agent State
      Tool Calling
      Events
    应用层 pi-coding-agent
      AgentSession
      SessionManager
      Tools
      Extensions
      Compaction
    交互层
      TUI
      Print
      JSON
      RPC
      SDK
    生命周期
      Session
      Run
      Turn
      Message
      Event
```

---

# 12. 课后练习

## 12.1 基础理解题

1. Agent Harness 解决了哪些大模型自身无法独立解决的工程问题？
2. `pi-ai` 与 `pi-agent-core` 的职责分别是什么？
3. `Agent` 与 `AgentSession` 为什么需要分开设计？
4. 模型生成 `toolCall` 时，工具是否已经执行？
5. 为什么一次用户请求可能触发多次模型请求？
6. Message 与 Event 有什么区别？
7. 为什么工具需要唯一的调用 ID？

## 12.2 架构分析题

假设现在需要增加一个数据库查询工具。

```text
query_database(sql)
```

请回答：

- 工具定义应该放在哪个模块？
- 是否需要修改 Agent Loop？
- 谁负责校验 SQL 参数？
- 谁负责访问数据库？
- 查询结果如何返回给模型？
- 如果结果有一百万行，应在哪一层限制输出？
- 如果希望通过扩展提供该工具，需要哪些能力？

## 12.3 执行过程推演题

假设用户要求：

> 帮我检查项目使用的 TypeScript 版本和编译目标。

模型执行过程如下。

```text
第一次模型响应
    请求读取 package.json
    请求读取 tsconfig.json

两个工具执行完成

第二次模型响应
    给出最终回答
```

请填写：

| 指标 | 数量 |
|---|---:|
| 用户输入次数 | ? |
| Agent Run 次数 | ? |
| Turn 次数 | ? |
| 模型请求次数 | ? |
| 工具调用次数 | ? |
| 工具结果消息数量 | ? |
| Assistant Message 数量 | ? |

<details>
<summary>点击查看参考答案</summary>

假设没有自动重试、取消和其他附加工作。

| 指标 | 数量 |
|---|---:|
| 用户输入次数 | 1 |
| Agent Run 次数 | 1 |
| Turn 次数 | 2 |
| 模型请求次数 | 2 |
| 工具调用次数 | 2 |
| 工具结果消息数量 | 2 |
| Assistant Message 数量 | 2 |

两个工具调用可以由同一条 AssistantMessage 同时提出，因此第一轮仍然只计算一次 Turn。

</details>

## 12.4 开放思考题

假设让你重新设计一个 Agent 框架，以下功能分别应该放在内核、应用层还是扩展层？

- 自动任务规划。
- 工具执行。
- Git 提交。
- 权限审批。
- 模型调用。
- 多智能体协作。
- 对话压缩。
- 企业微信通知。

请给出自己的架构方案，并说明这样划分的原因。

这道题没有唯一答案。重点是理解模块边界的设计依据。

---

# 13. 本讲源码阅读清单

建议按照以下顺序阅读，暂时不需要逐行理解全部实现。

| 顺序 | 源码或文档 | 阅读目标 |
|---|---|---|
| 01 | [官方 README](https://github.com/earendil-works/pi/tree/v1.12.0) | 理解设计理念与 Package 组织 |
| 02 | [How Pi Works](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/how-pi-works.md) | 理解官方运行机制 |
| 03 | [agent/types.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L381-L535) | 认识核心数据结构 |
| 04 | [agent/agent.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L385-L470) | 理解 Agent 对外接口 |
| 05 | [agent/agent-loop.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L172-L330) | 找到运行循环主干 |
| 06 | [coding-agent/core/sdk.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L396-L448) | 理解组件如何组装 |
| 07 | [coding-agent/core/agent-session.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082) | 理解上层会话编排 |
| 08 | [agent-loop.test.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L358-L452) | 理解如何独立测试 Agent Loop |

---

# 14. 本讲总结

本讲最重要的知识可以归纳为五点。

**第一，Agent 的核心是持续决策与环境交互。**

模型根据上下文生成动作，运行时执行动作，并将结果重新提供给模型。

**第二，Pi 通过分层架构控制系统复杂度。**

`pi-ai` 负责模型通信，`pi-agent-core` 负责通用执行机制，`pi-coding-agent` 负责应用编排，`pi-tui` 负责终端交互。

**第三，Agent Loop 是整个运行时的核心。**

理解模型请求、工具调用、结果回填和继续执行条件，就掌握了 Agent 运行机制的主干。

**第四，事件系统让 Agent 的执行过程可以被观察。**

界面、日志、扩展和自动化程序都可以利用运行事件了解任务状态。

**第五，Agent 框架的设计质量很大程度上取决于抽象边界。**

哪些能力应该进入内核，哪些能力应该由应用层负责，哪些能力应该通过扩展提供，是设计 Agent 框架时需要持续思考的问题。

---

# 15. 下一讲预告

## 第 02 讲：从零实现一个最小 Agent

下一讲将暂时离开庞大的源码工程，从一个空白 TypeScript 项目开始，逐步实现以下组件。

```text
mini-pi/
├── types.ts          # 消息和工具类型
├── model.ts          # 模拟大语言模型
├── tools.ts          # 工具定义与执行
├── agent-loop.ts     # Agent 主循环
├── main.ts           # 程序入口
└── agent.test.ts     # 自动化测试
```

通过五个渐进版本完成实现。

| 版本 | 实现内容 | 需要解决的问题 |
|---|---|---|
| V1 | 普通 Chatbot | 如何完成一次模型调用？ |
| V2 | 注册工具 | 如何让模型知道工具的存在？ |
| V3 | 执行工具 | 如何将模型决策变成实际动作？ |
| V4 | Agent Loop | 如何根据执行结果持续决策？ |
| V5 | 状态与异常处理 | 如何避免无限循环以及处理执行失败？ |

最终实现一个不依赖第三方 Agent 框架、可以离线测试的 Mini Agent。

---

**讲义审阅说明**

本讲已对照 Pi `v1.12.0` 官方源码、文档和测试编写。教学示例与简化伪代码均用于解释运行机制，真实模型实验尚未实际执行。

当前仅提供讲义审阅稿，未修改仓库文件。

[进入第 02 讲 ↓](#lesson-02)

<a id="lesson-02"></a>

# 第 02 讲：从零实现一个最小 Agent

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第一阶段 · 建立整体认知  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★☆☆

---

## 0. 本讲导读

这次让模型提出正确的文件名，却让工具悄悄失效。只要程序还能凭空返回 `5.8.3`，就说明我们的测试没有把回答与证据绑在一起。最终要做出一个**换掉文件内容就会改变答案，拿掉工具结果就不能回答**的程序。

上一讲的问题是“谁来读文件”。现在给自己一个约束：手上没有模型账号，能不能在本地把整条流程跑通？

先不要打开编辑器。想象同事交来一个能答出 5.8.3 的程序，你想知道下面几件事。

- 它真的需要工具吗？换成问候语，工具会不会照样跑？
- 读取函数和决定读什么的函数能否互相替换？
- 如果一次请求产生了调用，下一次请求如何知道哪份结果属于它？
- 模型不断重复同一句请求时，谁能让它停下来？
- 如果单元测试只检查答案，怎样发现工具多读了一次？

我们会有意把“模型”写成一个确定的函数。这样每次只改变一个条件，就能把上面的疑问变成可以复现的测试。

### 0.1 学习目标

- [ ] 能用联合类型区分回答和调用
- [ ] 能在错误路径保留调用 ID
- [ ] 能用变化的输入揭穿写死的答案

- [ ] 不看实现画出两轮请求中的四条消息。
- [ ] 能解释运行上限与实际执行次数的区别。
- [ ] 能对照 Pi 源码指出教学原型省略的三个步骤。

### 0.2 本讲学习路线

| 分钟 | 任务 | 检查成果 |
| --- | --- | --- |
| 20 | 定义边界 | 类型和时序图 |
| 35 | 编写模型与工具 | 单独执行两端 |
| 25 | 连接循环 | 预测历史长度 |
| 30 | 运行测试 | 复现三个缺陷 |
| 10 | 对照源码 | 说明原型的局限 |

```mermaid
sequenceDiagram
    actor U as 用户
    participant L as run
    participant M as inspectVersion
    participant D as dispatch
    participant R as read
    U->>L: 查询声明版本
    L->>M: h 为 1 条，工具名有 read
    M-->>L: r1 请求读取 package.json
    L->>D: 校验 r1
    D->>R: path 等于 package.json
    R-->>D: 样例 JSON 字符串
    D-->>L: toolResult，关联 r1
    L->>M: h 为 3 条，含调用与结果
    M-->>L: 从 JSON 取出声明值
    L-->>U: 返回 answer、turn 和 history
```

先跟踪每个接口的输入和输出。`inspectVersion` 需要的数据是历史，它不接收文件表。`dispatch` 持有工具函数，它无需分析“TypeScript 版本”这句话。`run` 拿到两者后只协调执行顺序。任何一层发生变化，都可以单独替换它来测试。

---

# 1. 先约定边界，再选实现顺序

## 1.1 从最后一条断言倒推文件结构

```text
mini-pi/
├── types.mts        消息协议
├── model.mts        读取历史并做一次决定
├── tools.mts        创建工具表、执行和封装失败
├── agent-loop.mts   保存决定与结果，选择继续还是返回
├── main.mts         组装依赖，启动一次任务
└── agent.test.mts   改变输入，验证行为
```

这里把预告里的 `.ts` 后缀统一写作 `.mts`，让 Node 明确采用 ES 模块。文件职责不变。先建立两个事实。模型函数不持有样例文件，工具函数也拿不到用户问题。两边交换的信息都要经过运行时。代码在同一进程执行，这种参数约定便于测试，不能隔离不可信代码。

## 1.2 建立实验目录

```bash
mkdir mini-pi
cd mini-pi
node -v
```

使用 Node.js 22.19 或更高版本。新建一个空目录 `mini-pi`，以下六个代码块分别保存为标题中的文件。`.mts` 表示采用 ES 模块的 TypeScript，Node 直接擦除可擦除的类型，执行时不做静态类型检查。无第三方库、无模型密钥。这个实验只在内存里读取两份模拟文件，避免课程意外读取你机器上的资料。

| 版本 | 添加的能力 | 可以提前做的验证 |
| --- | --- | --- |
| V1 | 用函数表示一次模型请求 | 直接回答无需工具的问题 |
| V2 | 声明并注册工具 | 只允许调用注册过的名字 |
| V3 | 执行工具 | 检查正确路径、缺少路径、未知工具 |
| V4 | 结果回填并继续 | 模型能看到与调用匹配的结果 |
| V5 | 状态观察、步数上限与回归测试 | 故意删掉回填，测试变红 |

下方按文件给出最终代码。边学边做时，可以先只输入一个函数，等理解了它的输入与输出再补下一个。这里用一个助手决策代表一轮，最多请求一个工具。Pi 的真实消息允许多个内容块和多个调用，第 07 讲将检验这个差异。

---

# 2. V1 · 把模型看作一个函数

## 2.1 先区分两种助手消息

普通聊天只有一种成功结果，即可以拿去显示的文字。现在把下面两个值交给同一个展示函数，它应该怎么做？

```typescript
const reply = { role: "assistant", text: "你好" }
const request = { role: "assistant", id: "r1", name: "read", path: "package.json" }
```

它们的 `role` 完全一样。直接打印 `text` 会把第二个值显示为 `undefined`。这里约定顶层有 `text` 的助手输出表示回答，另一种助手输出表示需要运行时执行的请求。这条约定只在本课的 `Call | Reply` 内成立，工具结果也有 `text`，不能对所有消息照搬这个判断。

## 2.2 把决定写成类型

## `types.mts`

```ts
export type Call = { role: "assistant"; id: string; name: string; path: string }
export type Reply = { role: "assistant"; text: string }
export type Result = { role: "toolResult"; toolCallId: string; text: string; isError: boolean }
export type Message = { role: "user"; text: string } | Call | Reply | Result
export type Model = (history: readonly Message[], names: readonly string[]) => Promise<Call | Reply>
export type Tool = (path: string) => Promise<string>
```

用 `"text" in action` 区分回答和工具请求。决策函数只接收历史和工具名，无法通过这个接口直接读取文件。先在纸上把模型写成 `async () => ({ role: "assistant", text: "你好" })`。无论谁问什么，它都直接回答，这就是 V1 的最小情形。

## `model.mts`

换成一个严格遵循剧本的模型。它没有语言理解能力，只支持检查声明版本这一个任务。故意让它在缺少证据时抛错，可以暴露循环实现的缺陷。

```ts
import type { Model } from "./types.mts"

export const inspectVersion: Model = async (history, names) => {
  if (history.length === 1) {
    if (!names.includes("read")) throw Error("缺少 read 工具")
    return { role: "assistant", id: "r1", name: "read", path: "package.json" }
  }
  const call = history.at(-2)
  const result = history.at(-1)
  if (call?.role !== "assistant" || !("id" in call) ||
      result?.role !== "toolResult" || result.toolCallId !== call.id) {
    throw Error("缺少匹配的工具结果")
  }
  if (result.isError) return { role: "assistant", text: "无法读取声明" }
  const version = JSON.parse(result.text).dependencies?.typescript
  return { role: "assistant", text: version ?? "dependencies 中未声明" }
}
```

这里的固定 ID 只用于一次调用的脚本。支持第二次读取时要产生新 ID。另一个刻意限制是只检查 `dependencies`。现实项目还可能在 `devDependencies` 或工作区配置里声明版本，不能把本例推论扩大到整个项目。

## 2.3 验证 V1 的直接回答

先用 Node 模拟一个仅返回文本的模型。下面的命令独立于其他文件。

```bash
node --input-type=module -e 'const model = async () => ({ role: "assistant", text: "你好" }); console.log(await model([{ role: "user", text: "问好" }], []))'
```

预期只看到一条助手文本。这个版本即便收到 `工具名 read` 也不会去执行，因为还没有实现派发。当你阅读 `inspectVersion` 时，分别写出下面三个输入对应的输出。

| 历史与工具名 | 判定顺序 | 预期结果 |
| --- | --- | --- |
| 一条用户消息，工具名有 `read` | 走首次请求分支 | 返回调用 `r1` |
| 一条用户消息，工具表为空 | 检查是否有 `read` | 错误“缺少 read 工具” |
| 历史已经包含 `r1`，最后一条结果关联 `r2` | 先比 ID，再检查错误 | 错误“缺少匹配的工具结果” |

一个常见误解是把 toolResult 的 `text` 当作模型最终答案。这里它是待分析的 JSON 字符串。先配对，再查 `isError`，最后解析字段。若顺序反过来，读取失败给出的文本可能会被 `JSON.parse` 当成无效 JSON，而处理器没有机会解释原始读取失败。

---

# 3. V2 和 V3 · 把工具登记与执行分开

## 3.1 V2：同一个名字的两种用途

现在有一个新问题。模型应该收到读取函数本身吗？

```mermaid
flowchart LR
    R[工具表] -->|keys| M[模型只看到名字]
    M -->|read 与 path| D[派发器]
    R -->|get| D
    D --> F[真正的函数]
    F -->|字符串或异常| T[带 ID 的结果]
```

注册工具时，`Map` 的键让模型知道可选名称，值留在宿主侧。这个最小模型已经知道 read 接受 path。换成通用模型，还要把工具说明和参数 schema 发出去。第 07 讲会把这一步加回来。

试着在调用产生以后删除注册表里的 read。模型看到名字的时刻与派发器查表的时刻不同，因此派发器仍得处理未知名称。若没有这道检查，调用 `undefined` 产生的报错很难直接告诉使用者缺少哪项能力。

## 3.2 V3：把一次调用变成可配对的结果

下面先看 `makeTools` 如何用闭包保存文件表，再看 `dispatch` 如何面对查找失败、参数不合法和后端异常。

## `tools.mts`

```ts
import type { Call, Result, Tool } from "./types.mts"

export function makeTools(version = "5.8.3") {
  const files = new Map([
    ["package.json", JSON.stringify({ dependencies: { typescript: version } })],
    ["tsconfig.json", JSON.stringify({ compilerOptions: { target: "ES2022" } })]
  ])
  const read: Tool = async path => {
    const content = files.get(path)
    if (content === undefined) throw Error("文件不存在")
    return content
  }
  return new Map<string, Tool>([["read", read]])
}

export async function dispatch(call: Call, tools: Map<string, Tool>): Promise<Result> {
  try {
    const tool = tools.get(call.name)
    if (!tool) throw Error("未知工具")
    if (typeof call.path !== "string" || !call.path.trim()) throw Error("缺少路径")
    return { role: "toolResult", toolCallId: call.id, text: await tool(call.path), isError: false }
  } catch (error) {
    return { role: "toolResult", toolCallId: call.id, text: String(error), isError: true }
  }
}
```

注册表的键是工具名，值是可执行函数。模型只得到键。调用方拿到结构化请求后，再根据名称找函数。这意味着可以给 `read` 换一个实现，而不必重写循环。`dispatch` 把可预期的调用失败变成模型可见的错误结果。生产代码还应区分内部故障、取消与可恢复错误，并对错误文本脱敏。

---

# 4. 单独验证工具派发

保存本节工具文件后，在 `mini-pi` 目录执行下面命令。它不经过模型，可以验证 V2 与 V3 的边界。

```bash
node --input-type=module <<'JS'
import { dispatch, makeTools } from "./tools.mts"
const tools = makeTools()
const base = { role: "assistant", id: "r1", name: "read", path: "package.json" }
for (const call of [base, {...base, name: "unknown"}, {...base, path: "absent"}]) {
  console.log(await dispatch(call, tools))
}
JS
```

第一条结果 `isError` 为 `false`，内容包含 `5.8.3`。后两条为 `true`，第一条异常属于注册表找不到函数，第二条属于找到函数后读取失败。三条都应带 `toolCallId: "r1"`。这里复用 ID 只是为了比较三个彼此独立的调用。一次正式 Run 中要给每项操作独立编号。

## 4.1 三条路径的分岔点

| 输入变化 | 能查到函数 | 进入 read | 得到项目内容 |
| --- | --- | --- | --- |
| 名称改为 unknown | 否 | 否 | 否 |
| 路径改成空串 | 是 | 否 | 否 |
| 路径改成 absent | 是 | 是 | 否 |
| 保持原样 | 是 | 是 | 是 |

给 `read` 入口加一行 `console.count("read")`，依次输入四组数据。最后计数应为 2。若统计的是 `dispatch` 的入口，计数将是 4。运维报表里的“工具调用次数”究竟指哪一个？写下你的定义，再选择插桩位置。

---

# 5. V4 · 用历史连接两次请求

## 5.1 为什么一轮只调用一次模型

先把循环缩成一张判断图。注意返回答案的箭头在派发之前，派发之后要回到预算检查。

```mermaid
flowchart TD
    A[写入用户问题] --> B{还有轮次吗}
    B -->|有| C[生成并保存助手决定]
    B -->|无| G[报告超限]
    C --> D{包含 text 吗}
    D -->|是| E[返回完整历史]
    D -->|否| F[执行并保存结果]
    F --> B
```

如果把 `await model` 放到派发器内部，工具要知道如何继续推理，直接回答和使用工具会形成两套停止条件。把所有请求收回循环顶部后，轮次计数就只有一个更新位置。

## 5.2 让执行顺序显式可见

## `agent-loop.mts`

```ts
import type { Message, Model, Tool } from "./types.mts"
import { dispatch } from "./tools.mts"

export async function run(input: string, model: Model, tools: Map<string, Tool>, maxTurns = 4) {
  const history: Message[] = [{ role: "user", text: input }]
  for (let turn = 1; turn <= maxTurns; turn++) {
    const action = await model([...history], [...tools.keys()])
    history.push(action)
    if ("text" in action) return { answer: action.text, turn, history }
    const result = await dispatch(action, tools)
    history.push(result)
  }
  throw Error("轮次超限")
}
```

先预测两次模型调用收到的数组长度。初始只有用户消息，第一轮加入调用和结果，第二次请求带三条消息。返回时再加入最终回答，历史共四条。数组展开产生浅拷贝，避免之后的 `push` 改变先前的数组长度，但内部对象仍共享。若模型能修改对象，必须另外设计不可变约束。

## `main.mts`

```ts
import { run } from "./agent-loop.mts"
import { inspectVersion } from "./model.mts"
import { makeTools } from "./tools.mts"

const task = await run("TypeScript 声明版本？", inspectVersion, makeTools())
console.log(task.answer, task.turn)
console.log(task.history.map(m => m.role).join(" → "))
```

运行 `node main.mts`，预期得到：

```text
5.8.3 2
user → assistant → toolResult → assistant
```

---

# 6. 在每个决策点冻结历史

| 时点 | 运行时历史 | 下一步有权得出什么 |
| --- | --- | --- |
| 进入循环 | `user` | 模型只知道要查版本 |
| 第一次模型返回 | `user, assistant(call r1)` | 知道要读哪个文件 |
| 工具执行后 | 再加 `toolResult(r1)` | 知道读取是否成功及数据是什么 |
| 第二次模型返回 | 再加 `assistant(reply)` | 可以向用户报告基于数据的结论 |

试着将工具注册表换成一个读取失败的桩。它会产生 `isError: true` 的结果，模型仍可发出“无法读取声明”。这个运行完成了消息流程，但没有获得版本。这也是第一讲区分结束与成功的一个具体例子。

先关注一个容易漏掉的边界条件。把 `maxTurns` 设为 1，让模型请求读取。第一次模型调用占用唯一预算，工具仍然执行，随后循环抛错。限制决策次数只控制请求模型的次数。要限制工具支出，还应在 `dispatch` 之前检查独立预算。若工具具有写入副作用，抛错也不会撤销已经发生的写入。

## 6.1 手工执行第二次请求

暂时不看 `inspectVersion` 的返回值，把第二轮末尾两条输入抄在纸上。

```json
[
  {"role":"assistant","name":"read","id":"r1","path":"package.json"},
  {"role":"toolResult","toolCallId":"r1","text":"{\"dependencies\":{\"typescript\":\"5.8.3\"}}","isError":false}
]
```

第一步取倒数第二条，检查是不是调用。第二步检查最后一条的角色和 ID。第三步确认读取成功。最后才解析字符串。把结果 ID 改成 r2，哪一步会失败？第二步。即使内容完全正确，也不能把这份证据归给 r1。

## 6.2 四条消息怎样变成六个观察点

| 观察点 | 历史长度 | 可记录的值 |
| --- | ---: | --- |
| 提交问题 | 1 | 用户意图 |
| 第一次进入模型 | 1 | 可用工具名 |
| 决定已保存 | 2 | r1 和目标路径 |
| 工具刚返回 | 2 | 局部变量 result |
| 回填完成，第二次进入模型 | 3 | r1 的结果 |
| 返回前 | 4 | 最终回答 |

这里的观察点是断点位置，原型没有实现 Pi 的事件总线。尤其注意第四行，此时在调试器里能看见 `result`，检查历史却还找不到它。把日志放在 `push` 两侧，能区分执行失败和记录遗漏。

---

# 7. V5 · 用测试区分正确和碰巧答对

## `agent.test.mts`

```ts
import test from "node:test"
import assert from "node:assert/strict"
import { run } from "./agent-loop.mts"
import { inspectVersion } from "./model.mts"
import { dispatch, makeTools } from "./tools.mts"
import type { Call } from "./types.mts"

const call: Call = { role: "assistant", id: "r1", name: "read", path: "package.json" }

test("直接回答不需要工具", async () => {
  const r = await run("问好", async () => ({ role: "assistant", text: "你好" }), new Map())
  assert.equal(r.turn, 1)
  assert.equal(r.history.length, 2)
})

test("版本来自工具，第二次请求收到结果", async () => {
  for (const v of ["5.8.3", "^6.0.0"]) {
    const lengths: number[] = []
    const r = await run("查版本", async (h, names) => {
      lengths.push(h.length)
      return inspectVersion(h, names)
    }, makeTools(v))
    assert.deepEqual(lengths, [1, 3])
    assert.equal(r.answer, v)
    assert.equal(r.turn, 2)
  }
})

test("错配 ID 无法作为证据", async () => {
  const result = await dispatch(call, makeTools())
  await assert.rejects(inspectVersion([call, { ...result, toolCallId: "other" }], ["read"]), /缺少匹配/)
})

test("未知工具、空路径和不存在的文件均保留调用 ID", async () => {
  for (const patch of [{ name: "unknown" }, { path: "" }, { path: "absent" }]) {
    const r = await dispatch({ ...call, ...patch }, makeTools())
    assert.equal(r.isError, true)
    assert.equal(r.toolCallId, "r1")
  }
})

test("模型不断请求工具时恰好执行三轮", async () => {
  let count = 0
  await assert.rejects(run("循环", async () => ({ ...call, id: String(++count) }), makeTools(), 3), /超限/)
  assert.equal(count, 3)
})
```

执行 `node --test agent.test.mts`。确认 5 项测试实际执行、全部通过，随后在练习副本中分别注入以下故障，每次只改一个位置并在下一次实验前还原。

| 变更 | 应观察到什么 | 它揭示的问题 |
| --- | --- | --- |
| 注释掉 `history.push(result)` | 第二次请求无法匹配结果 | 工具执行了，但模型没有证据 |
| 把回答写死为 `5.8.3` | 变更版本的用例失败 | 单个样本掩盖了假成功 |
| 将循环条件改为 `turn < maxTurns` | 计数从 3 变为 2 | 明确预算包含第几轮 |

---

# 8. 源码精读：从四条消息回到真实内核

回到 Pi 仓库，今天只打开 `packages/agent/src/agent-loop.ts`。在纸上画两列，左边记录我们自己的变量，右边写 Pi 的变量。每读完一个位置都要能指出一个实现差异。

```text
runAgentLoop → streamAssistantResponse → prepareToolCall
             → executePreparedToolCall → runLoop 中的回填
```

这是阅读顺序。`runLoop` 实际包住后面几步，派发还经过批次调度。


## 8.1 阅读点一：用户消息从哪里进入本次运行？

源码：[`agent/src/agent-loop.ts` 第 119–124 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L119-L124)

先打开 `runAgentLoop`。教学代码用一条用户消息初始化 `history`。如果会话里昨天已有十条消息，今天的执行应该返回十一条新消息吗？

```typescript
const initialMessages = declareToolChanges(context, prompts);
const newMessages: AgentMessage[] = [...initialMessages];
const currentContext: AgentContext = {
    ...context,
    messages: [...context.messages, ...initialMessages],
};
```

请圈出两次展开运算。`newMessages` 从本次初始消息开始，`currentContext.messages` 还包括传入的历史。假设没有工具变化，初始消息只有一个问题，那么两边长度分别为 1 和 11。旧消息供模型参考，调用方若把这十一条全部追加回原历史，就会重复保存昨天的记录。

**观察重点**　`declareToolChanges` 也可能影响初始消息。断点应设在它返回后。不能永远把用户输入条数当作初始消息条数。


---

## 8.2 阅读点二：模型看到的数组和运行时记录相同吗？

源码：[`agent/src/agent-loop.ts` 第 397–406 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L397-L406)

从 `streamAssistantResponse` 的入口往下读，到调用供应商之前停下。找出可选步骤和必经步骤。

```typescript
// Apply context transform if configured (AgentMessage[] → AgentMessage[])
let messages = context.messages;
if (config.transformContext) {
    messages = await config.transformContext(messages, signal);
}

// Convert to LLM-compatible messages (AgentMessage[] → Message[])
const llmMessages = await config.convertToLlm(messages);

const llmContext = normalizeContext({ messages: llmMessages });
```

先由 `transformContext` 选择或整理消息，然后由 `convertToLlm` 转换消息类型，再规范化请求上下文。教学版的 `[...history]` 只复制容器，没做这三件事。

假设运行时有三条记录，转换时误删工具结果。应在哪里打断点？依次记录 `context.messages`、`messages`、`llmMessages` 中的 r1。第一次看不到结果的位置就是需要检查的转换边界。不要把完整私有文件写进日志，记录角色、ID 与长度即可。


---

## 8.3 阅读点三：模型请求一个不存在的工具时，谁负责拒绝？

源码：[`agent/src/agent-loop.ts` 第 725–736 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L725-L736)

沿 `prepareToolCall` 找到按名字查找的那一行。把模型请求改成 `read_missing`，预测参数校验有没有机会执行。

```typescript
const tool = tools.find((t) => t.name === toolCall.name);
if (!tool) {
    return {
        kind: "immediate",
        result: createErrorToolResult(config.missingToolError?.(toolCall) ?? `Tool ${toolCall.name} not found`),
        isError: true,
    };
}

try {
    const preparedToolCall = prepareToolCallArguments(tool, toolCall);
    const validatedArgs = validateToolArguments(tool, preparedToolCall);
```

查找失败后立刻返回 `immediate`，不会走到参数校验，更不会执行工具。工具存在时，还会先准备参数，再校验。对照教学版的 `tools.get`、路径检查和 `catch`。两者都需要把错误带回流程，真实实现还保留前置钩子等介入位置。

试着把名字改回 read，并完全省略必填的 path。此时查表成功，失败位置移到参数校验。Pi 的校验流程可能把数字转换成字符串，不能用数字路径断定校验必然失败。给这两条路径分别写断言，才能知道失败发生在注册还是参数准备阶段。


---

## 8.4 阅读点四：真正执行发生在哪一行？

源码：[`agent/src/agent-loop.ts` 第 834–847 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L834-L847)

现在只找产生外部操作的那一个 `await`。与 `await tool(call.path)` 对照，真实工具额外收到了什么？

```typescript
try {
    const result = await prepared.tool.execute(
        prepared.toolCall.id,
        prepared.args as never,
        signal,
        (partialResult) => {
            if (!acceptingUpdates) return;
            updateEvents.push(Promise.resolve(onUpdate(partialResult)));
        },
    );
    const durationMs = elapsed();
    acceptingUpdates = false;
    await Promise.all(updateEvents);
    return { result, isError: result.isError === true, durationMs };
```

第一个参数关联调用，第二个是准备后的参数。信号允许工具配合取消，回调允许上报部分结果。`acceptingUpdates` 关闭后，迟到的更新会被忽略，已收集的更新要等到处理完才返回。

**想一想**　收到进度 90% 后能否认为读取成功？还不能。执行函数可能抛错，正常返回也可以携带 `isError`。我们的最小实现只接收字符串，因而要用异常表达读取失败。


---

## 8.5 阅读点五：工具返回以后，为什么还要追加两次？

源码：[`agent/src/agent-loop.ts` 第 276–287 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L276-L287)

把断点从工具函数跳回 `runLoop`。从 `executedToolBatch` 开始读。先假设正常完成且有一条结果。

```typescript
    const executedToolBatch =
        message.stopReason === "length"
            ? await failToolCallsFromTruncatedMessage(toolCalls, emit)
            : await executeToolCalls(currentContext, message, config, signal, emit);
    toolResults.push(...executedToolBatch.messages);
    hasMoreToolCalls = !executedToolBatch.terminate;

    for (const result of toolResults) {
        currentContext.messages.push(result);
        newMessages.push(result);
    }
}
```

两个 `push` 写向不同数组。前者供之后的推理使用，后者供外部获取本次新增记录。删掉前者，外部可能看见结果而下一次模型调用缺少结果。删掉后者，内核仍可能正确回答，但返回的新增记录不完整。

再把 `stopReason` 改成 `length` 做纸面推演。即便助手消息里看起来有完整调用，参数仍可能被截断。Pi 走失败结果分支，阻止实际执行。教学版始终一次返回完整决定，尚未处理截断。到第 04 讲请带着这个问题继续读。

---

# 9. 动手实验

## 实验一：用计数器检验 V1–V5（约 10 分钟）

先在六个文件所在目录执行 `node --test agent.test.mts`。只有基线五项全绿时才继续。将下列代码保存成额外的 `probe.mts`。

```ts
import assert from "node:assert/strict"
import { run } from "./agent-loop.mts"
import { inspectVersion } from "./model.mts"
import { makeTools } from "./tools.mts"

for (const limit of [1, 2]) {
  let reads = 0
  const tools = makeTools("^6.0.0")
  const read = tools.get("read")!
  tools.set("read", async path => { reads++; return read(path) })
  const lengths: number[] = []
  const job = run("查版本", async (h, names) => {
    lengths.push(h.length)
    return inspectVersion(h, names)
  }, tools, limit)
  if (limit === 1) await assert.rejects(job, /轮次超限/)
  else assert.equal((await job).answer, "^6.0.0")
  assert.deepEqual(lengths, limit === 1 ? [1] : [1, 3])
  assert.equal(reads, 1)
  console.log({ limit, lengths, reads })
}
```

运行 `node probe.mts`。在看输出前先填最后两列。

| 预算 | 模型请求时的历史长度 | read 进入次数 | 任务结果 |
| --- | --- | ---: | --- |
| 1 | 1 | 1 | 抛出超限错误 |
| 2 | 1、3 | 1 | 返回 ^6.0.0 |

第一行最值得停下来。外部收到异常，工具却确实跑了一次。如果把工具换成发送通知，调用方捕获异常就重跑会有什么后果？先确认先前动作的结果，再考虑重试。真实写入需要单独设计去重和恢复机制。

## 实验二：两份文件，部分成功（约 15 分钟）

继续使用原始六个文件，不保留故障注入的改动。先画出三次请求各自携带的消息，再执行下一段脚本。

**作业。** 添加读取 `tsconfig.json` 的第二次调用，同时汇报版本与编译目标。先写测试，再改脚本模型。删除第二个文件时，报告中必须保留已经确认的版本，并说明编译目标未知。

<details>
<summary>提示与验收</summary>

第一轮发 `r1` 读取依赖，第二轮先确认 `r1` 成功，再发 `r2` 读取配置，第三轮按 ID 查找两份结果再回答。请求历史长度应为 1、3、5。成功路径输出 `5.8.3` 和 `ES2022`，删除配置后不得猜测默认值。若把两次调用放入同一个助手响应，需要修改 `Model` 的返回类型与调度器，不能只改工具函数。

</details>

沿用 `run` 和之前的两个样例。第 02 讲的 `run` 一轮只接一个调用，所以用三个 Turn。将以下代码保存为 `two-files.mts`。它只改决策函数，与原来的执行器共用同一套接口。

```ts
import assert from "node:assert/strict"
import type { Model, Result } from "./types.mts"
import { run } from "./agent-loop.mts"
import { makeTools } from "./tools.mts"

const resultFor = (history: Parameters<Model>[0], id: string) =>
  history.find((m): m is Result => m.role === "toolResult" && m.toolCallId === id)

const checkProject: Model = async history => {
  if (history.length === 1) {
    return { role: "assistant", id: "r1", name: "read", path: "package.json" }
  }
  const pkg = resultFor(history, "r1")
  if (!pkg) throw Error("缺少 package.json 的结果")
  if (pkg.isError) return { role: "assistant", text: "无法确认版本" }
  const version = JSON.parse(pkg.text).dependencies.typescript
  if (history.length === 3) {
    return { role: "assistant", id: "r2", name: "read", path: "tsconfig.json" }
  }
  const config = resultFor(history, "r2")
  if (!config) throw Error("缺少 tsconfig.json 的结果")
  const target = config.isError ? "未知" : JSON.parse(config.text).compilerOptions.target
  return { role: "assistant", text: version + " / " + target }
}

const lengths: number[] = []
const good = await run("查版本和目标", (h, names) => {
  lengths.push(h.length)
  return checkProject(h, names)
}, makeTools())
assert.deepEqual(lengths, [1, 3, 5])
assert.equal(good.answer, "5.8.3 / ES2022")

const missingConfig = makeTools()
const read = missingConfig.get("read")!
missingConfig.set("read", async path => {
  if (path === "tsconfig.json") throw Error("样例缺少配置")
  return read(path)
})
const partial = await run("查版本和目标", checkProject, missingConfig)
assert.equal(partial.answer, "5.8.3 / 未知")
assert.ok(resultFor(partial.history, "r2")?.isError)
console.log(good.answer)
console.log(partial.answer)
```

执行 `node two-files.mts`。第一行应为 `5.8.3 / ES2022`，第二行应为 `5.8.3 / 未知`。逐步说明两个实现差异。

1. 第一次读取只增加依赖信息。第二次读取有自己的调用 ID，模型不能靠工具名区分两个结果。
2. 第二个工具失败时，已有依赖证据仍然有效。测试检查了正确的部分结果与后续错误，两个条件都要满足。
3. 若把 `r2` 查询错误写成 `r1`，工具结果虽然存在，程序会尝试从第一份 JSON 里读 `compilerOptions`。这说明只测试“结果数组非空”太宽松。

### 实验记录表

| 输入 | 第二次读取 | 最后一次请求要看到什么 | 最终回答 |
| --- | --- | --- | --- |
| 两份样例齐全 | 成功 | r1 与 r2 都成功 | 5.8.3 / ES2022 |
| 第二份文件不可用 | 失败 | r1 成功、r2 报错 | 5.8.3 / 未知 |

若第一次读取就失败，先检查脚本是否仍然请求第二份文件。比较两种处理办法：立刻返回可以节省请求次数，继续查询能保留另一项独立结论。把这项选择写入验收表。

---

# 10. 工程设计思考

## 10.1 如何减少一次请求？

设第二项任务不依赖第一项，能否把两个读取放在同一轮？先写出预期历史。用户、含两个调用的助手消息、两条工具结果、最终回答，共五条。第二次模型请求带前四条。当前 `Call | Reply` 无法描述这样的助手消息，需要引入内容块数组，随后才能讨论哪些调用可以并行。

## 10.2 文件名能替代 ID 吗？

再考虑两个工具都用 `r1`。即使路径不同，按 ID 检索也会发生歧义。可以在派发前维护已见 ID 集合，碰到重复值就停止，避免带着含糊证据继续。用两个相同文件名、不同结果的调用检查设计，文件名无法替代调用 ID。

## 10.3 类型声明能约束外部输入吗？

在 `tools.mts` 中删去路径类型判断，试着从 JavaScript 传入数字。TypeScript 的声明在执行时已经擦除。即使上游使用同一份类型，来自网络的 JSON 仍需运行时校验。路径合法也不代表有权访问对应文件。

## 10.4 谁来保存失败前的历史？

`run` 在成功时返回数组，在超限时抛出异常。调用者捕获异常后拿不到局部历史。若要排查循环，最简单的改动是在每次保存后通知外部观察者。需要先约定观察者失败是否影响主任务，以及其中的敏感内容能否落盘。第 05 讲会看到 Pi 如何维护这些状态。

---

# 11. 本讲知识地图

```mermaid
mindmap
  root((最小 Agent))
    协议
      回答和调用
      结果与调用 ID
    控制流
      注册与验证
      执行与回填
      直接返回或超限
    证据
      改变文件版本
      统计执行次数
      检查部分失败
```

---

# 12. 课后练习

## 12.1 基础理解题

谁拥有文件表？为什么要先保存调用？异常怎样变成消息？`maxTurns` 统计什么？ID 错配为什么要拒绝？`readonly` 能防止运行时修改吗？问候语需要几次派发？

<details>
<summary>核对基础概念</summary>

文件表在工具闭包内。保存调用才能关联结果。派发器捕获异常并生成带 ID 的错误消息。预算按模型决策计数。错配会误用别的证据。只读类型在运行时不会自动冻结对象。直接问候可零派发。

</details>

## 12.2 架构分析题

把 read 换成按订单号查询配送状态的工具。分别画出模型能看到的参数、执行器掌握的身份信息和结果需要保留的字段。

<details>
<summary>参考设计</summary>

模型提出订单号。身份由宿主从已认证会话中取得，后端检查该身份能否访问订单。结果保留调用 ID、查询成功标记和获准展示的配送状态。把账号身份也交给模型自由生成会破坏权限边界。循环本身不用理解物流状态。

</details>

## 12.3 执行过程推演题

若连续两个工具请求都成功，预算却只有 2，最终历史有几条？用户能看到两个字段的回答吗？

<details>
<summary>推演过程</summary>

起始 1 条，每轮增加一次调用和一个结果。第二轮结束局部数组有 5 条，进入第三轮之前预算耗尽，无法生成总结，调用者收到异常。两个成功结果和一次失败任务可以同时成立。

</details>

## 12.4 开放思考题

1. 让模型刻意修改收到的第一条消息。怎样保护已有历史？
2. 配置缺失时，应把两个字段都标为未知吗？
3. 写出一个能检出多执行一次工具的测试。只检查最终答案够吗？

<details>
<summary>为什么模型收到数组副本却仍有机会修改历史？</summary>

数组展开只复制数组容器。里面的消息对象仍由双方共享。可以在新目录中对模型传入 `structuredClone(history)`，再写一个测试让模拟模型修改一条历史，检查运行时原始记录保持不变。真实应用还要明确复制成本及消息所有权。

</details>

<details>
<summary>为什么在第二次读取失败后还能输出部分答案？</summary>

这里第二个失败不会改变第一份读取结果。模型使用不同 ID 查找证据，通过 `isError` 确认每个字段的状态。若第一个读取也失败，原型采用简化策略，直接报告“无法确认版本”。可继续扩展为分别查询、分别报告。

</details>

<details>
<summary>第三题提示</summary>

用包装函数在真正进入 read 时递增计数器，在成功回答后同时断言版本和次数。再临时重复调用一次 read，确认只有次数断言失败。模型请求数与工具调用数需要分开记录。

</details>

---

# 13. 本讲源码阅读清单

| 教学代码 | Pi 源码入口 | 设计差异 |
| --- | --- | --- |
| `inspectVersion` | [streamAssistantResponse](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L390) | 真实实现处理流式增量与请求配置 |
| `dispatch` | [prepareToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708) | 通用参数结构、校验与前置钩子 |
| `for` 循环 | [runLoop](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L172) | 真实实现支持队列、多工具和显式继续 |
| 返回的 `history` | [AgentState](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L389) | 真实状态还维护流式消息和待执行工具等信息 |

---

# 14. 本讲总结

检查自己能否合上页面画出四条消息。第一条定义目标，第二条声明要做的操作，第三条带回可核查的数据，第四条使用数据给出结论。把第三条替换成错误结果，最后一条就需要说明缺失的信息。测试同时改变数据和失败方式，才能检验这条依赖关系。

---

# 15. 下一讲预告

如果模型 A 把调用放进消息数组，模型 B 却把参数拆成多段字符串，`run` 应该认识多少供应商字段？第 03 讲把这一变化放进模型适配层。

**阶段小结。** 现在你可以解释一个依赖版本从哪里来、经过哪些消息，以及错误如何返回。下一阶段将交换模拟供应商，并把一次性响应改成事件流。保留 `mini-pi` 目录作为对照，后续真实包实验使用各自的练习目录。

---

[上一节 · 课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一节 · 第 03 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-03)
