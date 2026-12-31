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

上一讲，我们跟着 Pi 读了一次 `package.json`。现在把问题缩小到一个可以当场验证的字段。

> 这个项目在 `dependencies` 里声明的 TypeScript 版本是多少？

假设有人演示了一个能回答 `5.8.3` 的程序。你把样例改成 `^6.0.0`，它依然回答 `5.8.3`。再问一句“你好”，它竟然又读了一次文件。

这两个故障提醒我们，写一个 Agent 至少要回答两个问题。

1. **谁决定下一步做什么？** 面对问候，能否直接回答？面对本地事实，怎样请求工具？
2. **谁保证上一步真的有用？** 工具读到了新版本，第二次请求能否看到它？读取失败或模型反复提出同一个动作时，程序会在哪里停下？

本讲从一个只能回答一次的 Chatbot 开始，一次加一种能力，最后在本机运行一个支持工具调用的 TypeScript 程序。我们用确定性的脚本模拟模型，用内存里的两份 JSON 模拟项目。这样可以控制每次返回值，不需要 API 密钥。

### 0.1 学习目标

完成本讲后，你应该能够：

- [ ] 画出最小 Agent，说明模型、工具、上下文、控制循环和状态各自承担什么职责。
- [ ] 用一次真实的函数调用区分 `Model`、`Message`、`Context` 和 `Tool`。
- [ ] 对照同一条输入，解释单次聊天程序和 Agent 分别在哪一步停止。
- [ ] 独立写出工具注册、参数检查、调用执行和按 ID 回填的代码。
- [ ] 预测两轮请求各自能看到哪些消息，解释新证据如何改变下一步决定。
- [ ] 区分正常回答、工具失败、模型异常和轮次耗尽，用断言验证每条路径。
- [ ] 在 Pi v1.12.0 源码中找到教学程序的对应实现，并指出简化之处。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 从单次聊天到最小 Agent，梳理四个接口 | 15 min |
| 第二部分 | V1–V3：写出模型、注册工具、验证派发 | 25 min |
| 第三部分 | V4：把调用和结果放进下一次请求 | 15 min |
| 第四部分 | V5：判断停止原因并编写测试 | 15 min |
| 第五部分 | 沿一条调用链精读 Pi 的五处实现 | 20 min |
| 第六部分 | 两个实验、工程取舍与复盘 | 30 min |

先给自己出一道预测题。在接下来的两组对照中，工具表里始终放着 `read`。同一套程序收到下面两句话时，各要请求几次模型、真正读取几次文件？

| 输入 | 你的预测 | 在哪里核对 |
|---|---|---|
| 你好 | 模型 ___ 次，读取 ___ 次 | 第 5 节运行入口，第 7 节检查计数 |
| TypeScript 声明版本？ | 模型 ___ 次，读取 ___ 次 | 第 6 节跟踪上下文，第 9 节改变预算 |

---

# 1. 从普通 Chatbot 到一个能自己查文件的 Agent

假设你正在维护两个项目。打开项目 A，向助手提问。

> TypeScript 声明版本？

然后切换到项目 B，再问一遍。

> TypeScript 声明版本？

两次输入完全相同。你知道两个项目的 `package.json` 并不一样。

| 项目 | `dependencies.typescript` 的值 | 希望助手返回 |
| --- | --- | --- |
| A | `"5.8.3"` | `5.8.3` |
| B | `"^6.0.0"` | `^6.0.0` |

这里问的是清单中写下的声明值。第二个答案中的 `^` 也要保留。仅凭这份清单，还无法确认本地实际安装了哪个版本。

先不考虑接入哪一家模型服务。我们只问一个工程问题。

**如果把同一段程序分别交给这两个项目运行，项目之间的差异究竟从哪一行进入程序？**

## 1.1 第一个程序：问一次，显示一次

我们先写一个最简单的 Chatbot。它把用户输入包装成一条消息，请模型作一次决定，然后显示回答。

本节先用两段教学伪代码比较控制流程，无需保存到文件。

```typescript
async function chat(input, model, names) {
    const history = [{ role: "user", text: input }]
    const action = await model(history, names)

    if ("text" in action) return action.text
    return "模型请求了工具，当前程序无法执行"
}
```

先传入 `"你好"`。本讲的模拟模型 `inspectVersion` 可以直接返回一条文本消息。

```json
{"role":"assistant","text":"你好"}
```

这时程序已经完成了用户的要求。

现在换成 `"TypeScript 声明版本？"`。为了让对比更公平，即使是这个只能对话的程序，我们也把可用工具名 `["read"]` 告诉模型。

模型这次给出另一种决定。

```json
{"role":"assistant","id":"r1","name":"read","path":"package.json"}
```

读到这里，请先停一下。

- 模型已经说出了文件名。
- 程序已经拿到了一次调用的编号 `r1`。
- 此时有没有任何一行代码取出了 `package.json` 的内容？

没有。`chat` 只有一次模型调用，遇到工具请求只能显示提示并返回。

更值得注意的是，项目 A 和 B 都会得到上面这条一模一样的请求。它包含了**去哪里找答案**的信息。两个项目真正不同的那个值，仍然留在各自的文件里。

## 1.2 第二个程序：执行一次，再让模型看结果

现在保留同一个模型和同一个问题。让应用程序多做三件事。

1. 保存模型刚刚提出的调用。
2. 找到对应的工具，执行它，把结果也保存下来。
3. 让模型读一遍更新后的记录，再决定能否回答。

```text
history = [用户消息]
在轮次预算内重复以下步骤
    names = [...tools.keys()]
    action = await model([...history], names)
    history.push(action)
    如果 action 是文本回答，就返回答案、轮次和历史
    result = await dispatch(action, tools)
    history.push(result)
预算耗尽仍未得到回答，报告轮次超限
```

先看两段代码里相同的部分。每次模型调用都接收两项输入。一项是到目前为止的消息，另一项是可用工具的名称。

接着把手指停在 `await dispatch(action, tools)` 这一行。

面对同一条 `read` 请求，项目 A 的工具取回第一份清单，项目 B 的工具取回第二份。程序第一次拿到了能区分这两个项目的数据。本讲把两份清单分别放在内存里，所以改变工具所持有的样本就可以模拟切换项目。

再往下看一行。

```typescript
history.push(result)
```

为什么已经拿到了文件，还要专门写这一行？

想象你是下一次被调用的模型。前一次函数执行时产生的局部变量 `result`，并没有出现在你的参数列表里。把结果变成一条消息，放进即将再次传入的 `history`，你才有机会看到它。

```mermaid
flowchart TD
    U["同一个问题"] --> M["模型作一次决定"]
    M --> D{"决定是什么？"}
    D -->|文本回答| A["交给用户"]
    D -->|请求 read| R["调用 r1，路径为 package.json"]
    R -->|普通聊天程序| H["提示无法执行，结束"]
    R -->|Mini Agent| T["执行当前项目的 read"]
    T --> E["把 r1 的结果写入历史"]
    E --> M
```

图中的回路说明了这里所说的“自主执行”。用户无需再手动复制文件内容、另发一条追问。模型提出下一步，程序负责执行并把新信息带回去。如果第一步就能直接回答，例如问候，`run` 也可以在第一轮结束。

## 1.3 一个最小 Agent 需要哪些组成部分？

现在合上伪代码，只留下刚才发生的事情。尝试给每一步找一个负责它的对象。

| 概念 | 在我们的程序里 | 它负责回答的问题 |
| --- | --- | --- |
| Model，模型 | `inspectVersion(history, names)` | 根据现在知道的信息，直接回答还是请求一次读取？ |
| Message，消息 | `history` 中的一项 | 这条信息来自用户、助手，还是工具执行结果？ |
| Context，上下文 | 本次传给模型的 `history` 和 `names` | 这一次作决定时，模型能看到哪些信息？ |
| Tool，工具 | 工具表中名为 `read` 的函数 | 给定路径，怎样取得对应文件的内容？ |
| Loop，循环 | `run` 中的 `for` 循环 | 下一步该执行工具、再次请求模型、返回答案，还是报告超限？ |

有两处容易混淆。

**第一，模型在这里是一个函数。**

真实大模型可以根据语言和上下文选择动作。为了研究程序如何执行这些动作，本讲先用 `inspectVersion` 模拟问候和查询声明版本两种行为。它只按预设规则作决定。模型账户、网络延迟和随机输出暂时都不会影响实验。

**第二，消息是传递信息的单位，上下文是本次决策使用的信息集合。**

例如，`{"role":"user","text":"TypeScript 声明版本？"}` 是一条消息。把它放进历史，再把可用的工具名一起交给模型，才构成第一次决策的完整输入。工具名会出现在上下文中，却不需要伪装成用户发来的第二句话。

这也解释了工具表为什么有两种用法。

```text
tools
└── "read"  →  读取当前项目样本的函数
      │                 │
      │                 └── 留给 dispatch 调用
      └── 放进 names，告诉模型有这项能力
```

我们的模拟模型事先知道 `read` 需要 `path`，所以只给名字就够了。接入通用模型时，通常还要说明用途和参数结构。第 01 讲中的工具声明就比这里丰富。

## 1.4 打开模型的两个输入快照

下面是按本讲原型运行项目 A 时，分别在两次调用 `inspectVersion` 的入口记录的参数。为了便于对照，把两个参数放进一个名为 `Context` 的对象中展示。

代码中的实际调用形式仍然是 `model(history, names)`。后面定义的 `Context` 类型帮助我们描述这两项数据，无需改成 `model(context)`。

**第一次调用**

```json
{
  "history": [
    {"role": "user", "text": "TypeScript 声明版本？"}
  ],
  "names": ["read"]
}
```

你能从这份输入看出项目用的是 `5.8.3` 还是 `^6.0.0` 吗？

不能。项目 B 的第一份快照与它完全相同。此时能够做出的合理决定，是申请读取清单。

**第二次调用**

```json
{
  "history": [
    {"role": "user", "text": "TypeScript 声明版本？"},
    {"role": "assistant", "id": "r1", "name": "read", "path": "package.json"},
    {
      "role": "toolResult",
      "toolCallId": "r1",
      "text": "{\"dependencies\":{\"typescript\":\"5.8.3\"}}",
      "isError": false
    }
  ],
  "names": ["read"]
}
```

从下往上读这份快照。

1. `names` 仍然是 `["read"]`。能力没有变化。
2. 最后一条消息标明读取成功，`text` 里存着文件原文。反斜杠是把 JSON 文本放进另一个 JSON 字符串时的转义。
3. `toolCallId` 指向上一条助手消息的 `id`。现在可以确认，这段文字是对读取 `package.json` 的请求 `r1` 的回应。
4. 第一条消息仍然保留着用户的目标。清单里可以有很多依赖，用户要的是 TypeScript 的声明值。

把项目换成 B，保留问题、工具名和调用编号。两次独立运行的差异就可以压缩成下面这张表。

| 观察位置 | 项目 A | 项目 B |
| --- | --- | --- |
| 第一次请求的历史长度 | 1 | 1 |
| 第一次决定 | `read("package.json")` | `read("package.json")` |
| 第二次请求中结果正文的 `dependencies.typescript` | `5.8.3` | `^6.0.0` |
| 第二次决定中的回答 | `5.8.3` | `^6.0.0` |

请特别留意，第二次输入里只有三条消息。第四条助手回答是这次调用的**输出**。如果在第二次调用之前就看到了最终回答，先检查自己记录的是那个时刻的快照，还是程序返回之后的整份历史。

## 1.5 上一讲提到的 State 去了哪里？

第 01 讲把 State 列为 Agent 的基本组成之一。刚才的程序里没有一个名叫 `State` 的类，运行状态由谁保存？

下面用 `turn` 表示当前轮次，用 `maxTurns` 表示决策次数上限。回到第一次工具刚刚返回的瞬间。假设调试器停在 `history.push(result)` 之前。

```text
turn      = 1
maxTurns  = 4
history   = [用户问题, 助手请求 r1]
result    = 工具刚返回的 r1 结果
```

这几个变量已经足以描述程序进行到了哪里。即使没有专门的状态对象，程序也在维护状态。

再看模型能获得什么。

| 数据 | 由谁保管或计算 | 何时进入模型输入 |
| --- | --- | --- |
| 用户问题、调用和结果 | `run` 维护的 `history` | 在相应消息被追加后的下一次请求中 |
| 可用工具名 | `run` 从工具表提取 | 每次请求的 `names` 参数 |
| 当前轮次、最大轮次 | `run` 的局部变量与参数 | 本讲没有传给模型 |
| 样例文件表 | `read` 函数内部持有 | 文件表留在本地，读取结果可经消息传入 |
| 尚未写入历史的 `result` | 当前循环的局部变量 | 完成追加并再次调用模型后 |

可以用两个不同的问题检查自己是否分清了两者。

- **State** 回答“程序现在进行到哪一步，还保存着什么？”
- **Context** 回答“如果此刻请求模型，它会拿到什么？”

本讲把完整历史作为上下文的一部分。后面读到 Pi 的上下文转换和压缩时，即使运行时拥有完整的记录，每次请求也可能只使用其中一部分。

## 1.6 动手前自测

先遮住答案，分别从用户、模型和工具的角度推演下面三种情况。

1. 把问题换成 `"你好"`，仍然注册 `read`。模型请求几次？读取几次？
2. 两次运行只改变清单里的版本。第一份模型输入会变化吗？最早在哪一份模型输入中能看到变化？
3. 读取成功后，只把 `result.text` 打印到终端，删掉 `history.push(result)`。人看到了文件，模型也能看到吗？

<details>
<summary>点击查看推演过程</summary>

第一种情况，模拟模型第一次就给出文本。程序保存这条回答后返回，模型请求一次，工具执行零次。注册能力不会强制触发使用。

第二种情况，两次运行的原始问题和工具名一致，第一份模型输入相同。工具取回的正文首先出现差异。它被写入历史后，第二次模型输入才出现差异。

第三种情况，终端输出不会自动加入模型输入。下一次请求的历史只有用户问题和调用，缺少与 `r1` 配对的结果。后面实现的 `inspectVersion` 会报告缺少匹配的工具结果。我们正好可以用这个错误检查回填步骤。

</details>

## 1.7 按职责安排六个文件

最后，我们希望有一条测试可以把项目 A 换成项目 B，验证回答也从 `5.8.3` 变成 `^6.0.0`。要让测试只替换样例，就得把样例放在工具里，把决策与循环分别保存。这样，测试文件可以和程序入口使用相同的模型与循环，只在创建工具时选择不同的样本。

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

## 1.8 建立实验目录

```bash
mkdir mini-pi
cd mini-pi
node -v
```

使用 Node.js 22.19 或更高版本。按照各节指示首次创建文件或追加代码。`model.mts` 与 `tools.mts` 各分两步完成。`.mts` 表示采用 ES 模块的 TypeScript，Node 可直接运行这里使用的类型语法，执行时不做静态类型检查。无第三方库、无模型密钥。这个实验只在内存里读取两份模拟文件，避免课程意外读取你机器上的资料。

| 版本 | 添加的能力 | 可以提前做的验证 |
| --- | --- | --- |
| V1 | 用函数表示一次模型请求 | 直接回答无需工具的问题 |
| V2 | 声明并注册工具 | 查版本时提供 read 得到调用，移除它则报告缺少工具 |
| V3 | 执行工具 | 检查正确路径、缺少路径、未知工具 |
| V4 | 结果回填并继续 | 模型能看到与调用匹配的结果 |
| V5 | 状态观察、步数上限与回归测试 | 故意删掉回填，测试变红 |

第 2–7 节完成六个主文件，第 9 节另外加入两个独立实验脚本。这里用一个助手决策代表一轮，最多请求一个工具。Pi 的真实消息允许多个内容块和多个调用，第 07 讲将检验这个差异。

---

# 2. V1：先写一个只回答一次的 Chatbot

## 2.1 一次模型请求的输入是什么？

先把对话放进一个普通对象。即使只有一句问候，我们也保留角色和工具列表。接下来增加工具时，调用方式就不必变化。

```typescript
const context = {
  history: [{ role: "user", text: "你好" }],
  names: []
}
```

这里有两个层次。`history[0]` 是一条消息，记录谁说了什么。`context` 描述这次请求提供哪些消息和可用工具。把 `names` 改成 `["read"]`，用户那句话没有改变，模型面前的选择却变了。

## 2.2 用 TypeScript 描述消息与能力

将下面的内容保存为 `types.mts`。初读时先看 `Reply`、`Message` 和 `Context`。为了让后面的文件可以依次运行，这里也把 V2 和 V3 才用到的调用与结果类型写好。

```ts
export type Reply = { role: "assistant"; text: string }
export type Call = { role: "assistant"; id: string; name: string; path: string }
export type Result = {
  role: "toolResult"
  toolCallId: string
  text: string
  isError: boolean
}
export type Message = { role: "user"; text: string } | Call | Reply | Result

export type Context = {
  history: readonly Message[]
  names: readonly string[]
}
export type Model = (history: Context["history"], names: Context["names"]) => Promise<Call | Reply>
export type Tool = (path: string) => Promise<string>
```

### 怎样读懂最后两行？

`Context["history"]` 表示取出 `Context` 中 `history` 字段的类型。调用者构造一份上下文，再把其中两项交给模型。`Promise` 表示调用完成前需要等待，`Call | Reply` 表示等待之后可能得到两种决定。

| 接口 | 输入 | 输出 | 谁使用 |
|---|---|---|---|
| `Model` | 当前请求的历史和可选工具名 | 请求动作或给出回答 | 运行循环 |
| `Tool` | 已通过检查的路径 | 文件内容字符串，也可能抛错 | 派发器 |

留意 `Result` 与 `Reply` 都包含 `text`。只在已知值来自 `Model`、范围缩小为 `Call | Reply` 后，才可以用 `"text" in action` 判断它是不是回答。对任意一条历史消息还要先检查 `role`。

## 2.3 跑通第一次请求

把下面的程序保存为 `model.mts`。`chatOnce` 只把用户输入交给模型一次，然后把模型的决定原样交还调用方。这个函数稍后会成为对照组。

```ts
import type { Context, Model } from "./types.mts"

export const greet: Model = async () => ({ role: "assistant", text: "你好" })

export function chatOnce(input: string, model: Model, names: readonly string[] = []) {
  const context: Context = { history: [{ role: "user", text: input }], names }
  return model(context.history, context.names)
}
```

在练习目录执行：

```bash
node --input-type=module -e 'import { chatOnce, greet } from "./model.mts"; console.log(await chatOnce("你好", greet))'
```

```text
{ role: 'assistant', text: '你好' }
```

现在只把输入换成“查版本”。你会得到同一句问候。原因很简单，`greet` 根本没有读取参数。改进模型可以让它理解任务，但就算它完全理解问题，这次请求里依然没有本地文件的内容。

**思考题**　能否在用户提问前就由应用读取文件，把内容一起发给模型？

<details>
<summary>展开分析</summary>

可以。若任务永远是分析同一份已知文件，预先提供内容就足够了。但这样一来，问候也可能触发读取，应用还要提前猜到用户需要哪些文件。下面把“选择文件”和“读取文件”分成两步，让是否读取取决于本次决定。

</details>

---

# 3. V2：注册工具，让模型有机会选择

## 3.1 同一个名字的两种用途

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

## 3.2 用一个注册表保存本地能力

创建 `tools.mts`，写入下面的第一部分。先看 `makeTools` 的返回值，再看 `read` 捕获了哪些变量。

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
```

这里存放的是两份**虚拟文件**。`read` 通过闭包持有 `files`，传给模型的工具名列表里没有这个对象。`makeTools("^6.0.0")` 会构造一份新样例，适合检验答案有没有跟着输入变化。

```text
调用方持有                        模型看到
Map                               ["read"]
└── "read" → 异步函数
               └── files
                   ├── package.json
                   └── tsconfig.json
```

## 3.3 让同一个模型在回答与调用之间选择

**追加到 `model.mts` 末尾**，保留上一节的 `greet` 和 `chatOnce`。先看第一轮的两个出口，再看第二轮怎样使用结果。

```ts
export const inspectVersion: Model = async (history, names) => {
  const first = history[0]
  if (first?.role !== "user") throw Error("缺少用户输入")

  if (history.length === 1) {
    if (["你好", "问好"].includes(first.text.trim())) {
      return { role: "assistant", text: "你好" }
    }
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

这里用两个问候词代表无需外部数据的任务，其余输入都按查询声明版本处理。这个脚本不会理解任意自然语言。固定 `r1` 也只适用于这次运行中只有一次调用的场景。第二个实验会引入 `r2`。

## 3.4 实测：模型请求了读取，文件读了吗？

保留同一个模型、同一张工具表，只换用户输入。

```bash
node --input-type=module <<'JS'
import { chatOnce, inspectVersion } from "./model.mts"
import { makeTools } from "./tools.mts"
const names = [...makeTools().keys()]
for (const input of ["你好", "查版本"]) {
  console.log(JSON.stringify(await chatOnce(input, inspectVersion, names)))
}
JS
```

```json
{"role":"assistant","text":"你好"}
```

```json
{"role":"assistant","id":"r1","name":"read","path":"package.json"}
```

每条输入都只触发一次模型请求。第一次可以直接展示，第二次得到的是一个动作请求。查一下 `chatOnce` 的函数签名。它拿到了 `names`，但没有拿到 `tools`，连查找本地函数的入口都没有。此时读取次数为零。

**为什么要保存 `id`？** 同一个 `read` 可以先读依赖，再读编译配置。名字说明调用哪种能力，ID 让每个结果找到发起它的那次请求。下一步要把 `id: "r1"` 原样写入结果的 `toolCallId`。

---

# 4. V3：把工具请求变成一次实际操作

## 4.1 从调用到结果，中间有哪几道检查？

先问工具名能否在注册表里找到，再检查参数，最后才有机会运行 `read`。如果其中一步失败，保留原调用的 ID，下一轮才知道失败的是哪件事。

将下面的函数**追加到 `tools.mts` 末尾**。第 3 节已经导入了 `Call` 和 `Result`。

```ts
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

注意 `await tool(call.path)` 所在的位置。如果 `read` 返回一个被拒绝的 Promise，`await` 会让错误在这个 `try` 中被捕获。`dispatch` 把它包装为一条错误消息。生产代码还需要区分取消、可恢复的工具错误和内部故障，并避免直接把敏感错误文本发给模型。

```mermaid
flowchart LR
    C[调用 r1] --> N{工具存在吗}
    N -->|否| E[错误结果 r1]
    N -->|是| P{路径非空吗}
    P -->|否| E
    P -->|是| T[等待 read]
    T -->|失败| E
    T -->|成功| S[成功结果 r1]
```

## 4.2 先脱离模型，验证派发器

在 `mini-pi` 目录执行。这里每行都是相互独立的用例，故意复用 `r1` 以便对比结果。

```bash
node --input-type=module <<'JS'
import { dispatch, makeTools } from "./tools.mts"
const tools = makeTools()
const base = { role: "assistant", id: "r1", name: "read", path: "package.json" }
for (const patch of [{ name: "unknown" }, { path: "" }, { path: "absent" }, {}]) {
  const result = await dispatch({ ...base, ...patch }, tools)
  console.log(result.toolCallId, result.isError, result.text)
}
JS
```

```text
r1 true Error: 未知工具
r1 true Error: 缺少路径
r1 true Error: 文件不存在
r1 false {"dependencies":{"typescript":"5.8.3"}}
```

## 4.3 四次派发，几次真正读取？

| 输入变化 | 能查到函数 | 进入 read | 得到项目内容 |
| --- | --- | --- | --- |
| 名称改为 unknown | 否 | 否 | 否 |
| 路径改成空串 | 是 | 否 | 否 |
| 路径改成 absent | 是 | 是 | 否 |
| 保持原样 | 是 | 是 | 是 |

给 `read` 入口加一行 `console.count("read")`，依次输入四组数据。最后计数应为 2。若统计的是 `dispatch` 的入口，计数将是 4。运维报表里的“工具调用次数”究竟指哪一个？写下你的定义，再选择插桩位置。完成后移除计数日志，后面几节的预期输出都以原始代码为准。

---

# 5. V4：用历史连接两次请求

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

创建 `agent-loop.mts`。先只追踪两处 `push`。一次用来记住决定，一次用来记住动作的结果。入口还会检查预算，避免把 `Infinity` 当作有效上限。

```ts
import type { Context, Message, Model, Tool } from "./types.mts"
import { dispatch } from "./tools.mts"

export async function run(input: string, model: Model, tools: Map<string, Tool>, maxTurns = 4) {
  if (!Number.isSafeInteger(maxTurns) || maxTurns < 1) {
    throw new RangeError("轮次上限必须为正安全整数")
  }
  const history: Message[] = [{ role: "user", text: input }]
  for (let turn = 1; turn <= maxTurns; turn++) {
    const context: Context = { history: [...history], names: [...tools.keys()] }
    const action = await model(context.history, context.names)
    history.push(action)
    if ("text" in action) return { answer: action.text, turn, history }
    const result = await dispatch(action, tools)
    history.push(result)
  }
  throw Error("轮次超限")
}
```

为什么把 `context` 放在循环里面重新构造？如果把这行移到 `for` 之前，第一次请求仍然正确，第二次却还在看最初那一条问题。运行时明明保存了结果，模型仍会重复请求读取，直到超限。

数组展开保证后续的 `push` 不会改变旧数组的长度。它是浅拷贝，内部的消息对象仍然共享。第 12 节会让你检查这个边界。

## 5.3 把 Chatbot 和 Agent 放在一起运行

将下面的程序保存为 `main.mts`。两条路径拿到相同的问题、模型和工具名。`run` 还持有可执行的工具表。

```ts
import { run } from "./agent-loop.mts"
import { chatOnce, inspectVersion } from "./model.mts"
import { makeTools } from "./tools.mts"

const tools = makeTools()
for (const input of ["你好", "TypeScript 声明版本？"]) {
  const first = await chatOnce(input, inspectVersion, [...tools.keys()])
  console.log("一次请求", "text" in first ? first.text : first.name + " " + first.path)
  const task = await run(input, inspectVersion, tools)
  console.log("Agent", task.answer, task.turn)
  console.log(task.history.map(m => m.role).join(" → "))
}
```

执行 `node main.mts`，预期输出如下。

```text
一次请求 你好
Agent 你好 1
user → assistant
一次请求 read package.json
Agent 5.8.3 2
user → assistant → toolResult → assistant
```

这是两组独立对照。`chatOnce` 的结果没有传给 `run`，也不计入 `task.turn`。查询版本时，前者交回一个待处理的请求，后者用两轮决策取得答案。整个循环没有判断文件名，也没有写死第二次必须回答。

---

# 6. 追踪一次任务的完整生命周期

## 6.1 同一个入口，两条路径

第 5 节打印了两组结果。现在只看 `run` 的那一半。把两次实验并排画出来，找出第一处分岔。

```mermaid
sequenceDiagram
    actor U as 用户
    participant L as run
    participant M as inspectVersion
    participant D as dispatch
    participant R as read
    U->>L: 提交一句话
    L->>M: 1 条用户消息和工具名 read
    alt 问候
        M-->>L: Reply 你好
        L-->>U: 第 1 轮返回
    else 查询版本
        M-->>L: Call r1
        L->>L: 保存调用
        L->>D: 派发 r1
        D->>R: package.json
        R-->>D: 文件正文
        D-->>L: Result 关联 r1
        L->>L: 保存结果，重新构造上下文
        L->>M: 3 条消息和工具名 read
        M-->>L: Reply 5.8.3
        L-->>U: 第 2 轮返回
    end
```

## 6.2 逐步执行查询分支

| 步骤 | 当前动作 | 历史长度 | 此刻能确定什么 |
|---|---|---:|---|
| 1 | `run` 写入问题 | 1 | 用户想查声明值 |
| 2 | 创建第一份 `context` | 1 | 这轮可以请求 read |
| 3 | `model` 返回 `Call` 并保存 | 2 | r1 的目标是 package.json |
| 4 | `dispatch` 找到函数、验证参数 | 2 | 可以尝试读取，尚不知道能否成功 |
| 5 | 工具返回，局部变量 `result` 已有值 | 2 | 运行时已经拿到文件 |
| 6 | 执行 `history.push(result)` | 3 | 后续请求可以获得这个结果 |
| 7 | 第二次构造 `context`，请求模型 | 3 | 模型终于可以核对 r1 的结果并解析 JSON |
| 8 | 保存 `Reply`，返回对象 | 4 | 调用方拿到回答、轮次和完整历史 |

## 6.3 手工执行第二次请求

暂时不看 `inspectVersion` 的返回值，把第二轮末尾两条输入抄在纸上。

```json
[
  {"role":"assistant","name":"read","id":"r1","path":"package.json"},
  {"role":"toolResult","toolCallId":"r1","text":"{\"dependencies\":{\"typescript\":\"5.8.3\"}}","isError":false}
]
```

第一步取倒数第二条，检查是不是调用。第二步检查最后一条的角色和 ID。第三步确认读取成功。最后才解析字符串。把结果 ID 改成 r2，哪一步会失败？第二步。即使内容完全正确，也不能把这份证据归给 r1。

## 6.4 怎样观察模型每次实际拿到的内容？

在原来的练习目录运行下面的跟踪脚本。这里给模型和工具分别包上一层函数。它们只负责记录调用顺序，真正的工作仍交给原函数。

```bash
node --input-type=module <<'JS'
import { run } from "./agent-loop.mts"
import { inspectVersion } from "./model.mts"
import { makeTools } from "./tools.mts"
const tools = makeTools()
const read = tools.get("read")
tools.set("read", async path => {
  console.log("工具开始", path)
  const text = await read(path)
  console.log("工具完成", text)
  return text
})
const task = await run("查版本", async (history, names) => {
  console.log("模型输入", history.map(x => x.role).join(" → "), names.join(","))
  const action = await inspectVersion(history, names)
  console.log("模型决定", "text" in action ? action.text : action.id)
  return action
}, tools)
console.log("运行结束", task.history.length)
JS
```

```text
模型输入 user read
模型决定 r1
工具开始 package.json
工具完成 {"dependencies":{"typescript":"5.8.3"}}
模型输入 user → assistant → toolResult read
模型决定 5.8.3
运行结束 4
```

这七行是练习程序的日志。对照第一讲的事件时间线，工具完成之后还需要等模型返回最终回答。第四行能证明读取发生过，第五行能证明下一次请求里有一条工具消息。想确认它就是 r1 的结果，还要检查对应的 ID。

如果把工具内容换成真实文件，调试时优先记录角色、ID 和长度，避免把私有内容写到终端或日志中。

---

# 7. V5：停止条件、异常处理与回归测试

## 7.1 谁来决定这次运行可以停下了？

先做一道判断题。

> 程序刚刚执行完 `read("package.json")`。文件存在，返回的内容也完全正确。现在 `run` 可以把结果交给用户了吗？

回到 `agent-loop.mts`，从循环内部寻找能把控制权交还给调用者的语句。

```ts
const action = await model(context.history, context.names)
history.push(action)
if ("text" in action) return { answer: action.text, turn, history }
const result = await dispatch(action, tools)
history.push(result)
```

注意第三行判断的是 `action`。它出现在调用工具之前。

如果用户说“问好”，模型第一轮便返回：

```json
{"role":"assistant","text":"你好"}
```

这条消息先进入历史。接着 `"text" in action` 为真，函数立即返回。即使还剩三轮预算，也不会再请求一次模型来确认“你真的结束了吗”。

如果用户问的是版本，第一轮的 `action` 是一个 `Call`。此时判断为假，程序继续执行下面两行。等工具把文件交回来，局部变量 `result` 里也有一个 `text` 字段。

**为什么同样有 `text`，这次却没有返回？**

因为这是另一种消息，代码也没有再执行一次第三行判断。文件内容只是回答问题所需的材料。用户问的是一个依赖的声明值，把整份清单直接返回，会把提取答案的工作留给用户。

把刚才的判断画成一张图。假设入口处已经确认 `maxTurns` 是正安全整数。

```mermaid
flowchart TD
    A[进入下一轮前] --> B{turn 是否小于等于 maxTurns}
    B -->|否| X[抛出轮次超限]
    B -->|是| M[等待模型决定]
    M -->|模型抛错| Y[run 拒绝并传出异常]
    M -->|得到 action| P[把 action 放入历史]
    P --> C{action 是否有 text 字段}
    C -->|有| F[返回 answer、turn、history]
    C -->|没有| D[派发调用]
    D -->|取得内容| R[写入匹配的工具结果]
    D -->|捕获工具错误| E[写入带错误标记的工具结果]
    R --> N[turn 增加 1]
    E --> N
    N --> A
```

图中有三个离开循环的方向。一个返回回答，一个传出模型异常，还有一个在轮次用尽时抛错。工具报告的失败走了第四条路径，它会回到循环入口。

### 思考：回答里出现“失败”，函数也算失败吗？

要看你在检查哪一层。

假设模型返回 `{ role: "assistant", text: "无法读取声明" }`。执行 `await run(...)` 的代码会拿到一个包含 `answer` 的对象，调用方的 `catch` 不会执行。但如果验收条件是取得项目的版本，这次任务仍然没有完成。

所以在写测试之前，需要先选定要验证的事实。验证调用正常返回、验证模型说明了限制、验证拿到了正确版本，是三个不同的断言。

---

## 7.2 为什么有些错误能交给模型，有些却让循环直接退出？

保持用户问题、模型和轮次预算不变，只改变读取环节的一件事。

> 情形 A：读取函数抛出错误，文件不存在。
>
> 情形 B：读取函数正常返回，但内容只有一个左花括号。

你可能会猜，A 的问题更严重，程序应该在 A 停止，在 B 继续。沿着代码里的 `await` 和 `catch` 走一遍，看看实际结果。

### 情形 A：工具抛错，下一轮却能正常回答

第一轮模型已经给出了调用 `r1`。在 `dispatch` 的 `try` 中，等待工具返回的表达式是：

```ts
return { role: "toolResult", toolCallId: call.id, text: await tool(call.path), isError: false }
```

假设读取函数执行了 `throw Error("文件不存在")`。对象还没有构造完成，控制流便跳到了 `catch`。这里使用原调用的 ID，把错误转换成一条可以写回历史的消息。

```json
{
  "role": "toolResult",
  "toolCallId": "r1",
  "text": "Error: 文件不存在",
  "isError": true
}
```

第二轮，`inspectVersion` 先确认这个结果属于 `r1`，再执行下面两行。

```ts
if (result.isError) return { role: "assistant", text: "无法读取声明" }
const version = JSON.parse(result.text).dependencies?.typescript
```

第一行就已经返回，因此没有尝试把错误说明当成 JSON 解析。外层收到一条 `Reply`，至此运行正常返回。

这里说的“可恢复”有明确含义：工具失败后，模型还能依据错误结果作出下一步决定。这份模型脚本选择解释原因。整个过程中只调用了一次读取函数，没有自动重试。

### 情形 B：工具正常返回，下一轮却抛出了异常

仍然使用调用 `r1`，这次工具返回一个字符串 `"{"`。在 `dispatch` 看来，读取操作正常完成。它没有检查文件是不是一份完整的 JSON 文档。

```json
{"role":"toolResult","toolCallId":"r1","text":"{","isError":false}
```

第一轮结束时，两种情形的历史长度都是 3。差别出现在第二轮。

1. 调用 ID 匹配，配对检查通过。
2. `isError` 为假，跳过“无法读取声明”这一分支。
3. `JSON.parse("{")` 抛出 `SyntaxError`。
4. `run` 中的 `await model(...)` 没有取得新的 `action`。紧接着的 `history.push(action)` 也未执行。

为什么刚才的 `catch` 没能处理这个错误？

`dispatch` 在第一轮已经返回。解析错误发生在第二轮的模型函数中，超出了那个 `try` 的范围。`run` 没有在这里捕获异常，因此调用方会在 `await run(...)` 处收到错误。

### 再往前走一步：如果连证据属于谁都不知道呢？

假设测试故意把工具结果中的 `toolCallId` 改成 `"other"`，同时保留 `isError: true`。这时模型应该回答“无法读取声明”，还是报告“缺少匹配的工具结果”？

看判断顺序。

```ts
if (call?.role !== "assistant" || !("id" in call) ||
    result?.role !== "toolResult" || result.toolCallId !== call.id) {
  throw Error("缺少匹配的工具结果")
}
if (result.isError) return { role: "assistant", text: "无法读取声明" }
```

前一个条件为真，配对检查先抛出了异常。我们连这条错误消息是不是来自 `r1` 都无法确认，自然不能把它解释成 `r1` 读取失败。这个反例需要在测试里主动构造。原来的 `dispatch` 无论成功还是捕获错误，都会沿用 `call.id`。

| 比较项 | 文件不存在 | 文件内容为 `{` | 测试故意替换结果 ID |
|---|---|---|---|
| 工具结果能否与请求配对 | 能 | 能 | 不能 |
| 是否进入 JSON 解析 | 否 | 是 | 否 |
| 第二轮能否产生回答 | 能，说明读取失败 | 不能，解析异常 | 不能，配对检查抛错 |
| 最适合验证的行为 | 检查错误标记和回答 | 断言模型调用被拒绝 | 断言抛出配对错误 |

**思考：如果读取成功，文件内容是合法的 `{}` 呢？**

这次解析成功，`dependencies?.typescript` 得到 `undefined`，模型会回答“dependencies 中未声明”。这与文件不存在、文件损坏都有区别。还要记住，这个结论仅覆盖本讲检查的字段。

---

## 7.3 最后一轮还能做什么？手推一次永远请求工具的模型

前面几次运行都依赖模型主动给出回答。如果模型每次都说“再读一次”，哪一行代码能让循环结束？

下面是稍后第五项测试采用的决策方式。假设 `call` 已经描述了一次对 `package.json` 的读取。

```ts
let count = 0
const repeat = async () => ({ ...call, id: String(++count) })
```

每请求一次模型，`count` 就加一。它没有查看已经返回的数据，也从不生成带 `text` 的回答。第一次生成的调用 ID 是字符串 `"1"`，第二次是 `"2"`，依此类推。

设 `maxTurns = 3`。先遮住表格最后一行，自己填出三个数：第三轮结束时的历史长度、下一次检查时的 `turn`、模型调用次数。

| 检查时的 `turn` | 允许进入循环吗 | 送给模型的历史长度 | 本轮追加 | 追加后的历史长度 |
|---:|---|---:|---|---:|
| 1 | 是 | 1 | 调用 1、结果 1 | 3 |
| 2 | 是 | 3 | 调用 2、结果 2 | 5 |
| 3 | 是 | 5 | 调用 3、结果 3 | 7 |
| 4 | 否 | 没有发起请求 | 无 | 仍为 7 |

这三个数分别是 **7、4、3**。最容易多算一次的是最后一个数。执行了第四次条件判断，模型函数却只进入了三次。

跳出 `for` 后，程序才会执行：

```ts
throw Error("轮次超限")
```

表中的 7 是离开循环前，调试器在 `run` 内部能看到的长度。这条路径没有返回包含 `history` 的对象。稍后的测试通过模型函数外部的 `count` 验证请求次数。

### 思考一：第三轮如果恰好给出回答，会不会仍然超限？

不会。前两轮各加入一次调用和一次结果，第三轮开始时历史长度为 5。模型这次给出 `Reply`，历史长度增加到 6，随后立即返回 `turn: 3`。程序没有机会再检查第四轮。

| 前两轮完全相同，第三轮返回什么 | 历史最后一项 | `run` 的结果 |
|---|---|---|
| 回答 | 第 6 条，助手回答 | 正常返回 |
| 工具请求，工具成功 | 第 7 条，成功结果 | 抛出轮次超限 |
| 工具请求，工具失败且被捕获 | 第 7 条，错误结果 | 抛出轮次超限 |
| 模型自身抛错 | 第 5 条，第二轮的工具结果 | 传出原异常 |

最后一轮允许模型给出回答，也允许它提出新调用。只有产生了下一轮，模型才有机会解释刚得到的工具结果。

### 思考二：有了轮次上限，程序是否一定能在有限时间内结束？

设第一轮已经进入 `await tool(call.path)`，工具返回的 Promise 一直没有完成。此时 `turn` 仍为 1，执行流无法回到循环开头，轮次上限也就没有机会生效。

本讲的上限约束模型决策次数。要约束等待时间，还要为实际异步操作设计超时与取消机制。这将在后续讨论中断时继续展开。

### 把推演结果变成测试

接下来先为每个测试选定观察位置。直接回答和正常查版本，检查 `run` 返回的对象。错配 ID，单独把构造好的历史交给 `inspectVersion`。工具失败，直接检查 `dispatch` 是否产生正确的结果消息。无限请求工具，则同时检查超限异常与模型调用次数。

留意第五项测试的局限。即使模型函数恰好执行了三次，单凭 `count` 仍无法证明读取函数也执行了三次。要验证工具实际执行了多少次，需要把观察点放进工具函数。第 9 节会用同样的办法比较两种轮次预算下的实际读取次数。

## 7.4 编写自动化测试

保存为 `agent.test.mts`。前五项验证主流程和预算，后四项分别验证失败的读取、损坏的文件、无效预算及同一模型在单次聊天和循环中的表现。

```ts
import test from "node:test"
import assert from "node:assert/strict"
import { run } from "./agent-loop.mts"
import { chatOnce, inspectVersion } from "./model.mts"
import { dispatch, makeTools } from "./tools.mts"
import type { Call } from "./types.mts"

const call: Call = { role: "assistant", id: "r1", name: "read", path: "package.json" }

test("问候和查询共用模型与工具表，只有查询进入 read", async () => {
  const tools = makeTools()
  const read = tools.get("read")!
  let reads = 0
  tools.set("read", async path => { reads++; return read(path) })
  const r = await run("你好", inspectVersion, tools)
  assert.equal(r.answer, "你好")
  assert.equal(r.turn, 1)
  assert.equal(r.history.length, 2)
  assert.equal(reads, 0)
  await run("查版本", inspectVersion, tools)
  assert.equal(reads, 1)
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
  for (const isError of [false, true]) {
    const wrong = { ...result, toolCallId: "other", isError }
    await assert.rejects(
      inspectVersion([{ role: "user", text: "查版本" }, call, wrong], ["read"]),
      /缺少匹配/
    )
  }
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

test("读取失败会回填错误并得到解释", async () => {
  const tools = makeTools()
  tools.set("read", async () => { throw Error("文件不存在") })
  const r = await run("查版本", inspectVersion, tools)
  const result = r.history[2]
  assert.ok(result?.role === "toolResult" && result.isError)
  assert.equal(result.toolCallId, "r1")
  assert.equal(r.answer, "无法读取声明")
  assert.equal(r.turn, 2)
})

test("读取成功但 JSON 损坏，模型抛出异常", async () => {
  const tools = makeTools()
  tools.set("read", async () => "{")
  await assert.rejects(run("查版本", inspectVersion, tools), SyntaxError)
})

test("无效预算在模型被调用以前被拒绝", async () => {
  let requests = 0
  for (const limit of [0, -1, 1.5, Infinity]) {
    await assert.rejects(run("查版本", async () => {
      requests++
      return call
    }, makeTools(), limit), RangeError)
  }
  assert.equal(requests, 0)
})

test("单次请求只获得动作，循环能取得答案", async () => {
  const tools = makeTools()
  const once = await chatOnce("查版本", inspectVersion, [...tools.keys()])
  assert.deepEqual(once, call)
  const task = await run("查版本", inspectVersion, tools)
  assert.deepEqual(task.history[1], once)
  assert.equal(task.answer, "5.8.3")
})
```

执行 `node --test agent.test.mts`。确认 9 项测试实际执行、全部通过，随后在练习副本中分别注入以下故障，每次只改一个位置并在下一次实验前还原。

| 变更 | 应观察到什么 | 它揭示的问题 |
| --- | --- | --- |
| 注释掉 `history.push(result)` | 第二次请求无法匹配结果 | 工具执行了，但模型没有证据 |
| 把回答写死为 `5.8.3` | 变更版本的用例失败 | 单个样本掩盖了假成功 |
| 将循环条件改为 `turn < maxTurns` | 计数从 3 变为 2 | 明确预算包含第几轮 |

---

# 8. 源码精读：从四条消息回到真实内核

回到 Pi 仓库，今天以 `packages/agent/src/agent-loop.ts` 为主，遇到上下文类型时再查类型定义。在纸上画两列，左边记录我们自己的变量，右边写 Pi 的变量。每读完一个位置都要能指出一个实现差异。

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

请圈出两处构造消息数组的地方，分别看它们展开了哪些数组。`newMessages` 从本次初始消息开始，`currentContext.messages` 还包括传入的历史。假设没有工具变化，初始消息只有一个问题，那么两边长度分别为 1 和 11。旧消息供模型参考，调用方若把这十一条全部追加回原历史，就会重复保存昨天的记录。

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

### 同样叫 Context，究竟由谁使用？

打开 [AgentContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L521-L526) 和 [模型层的 Context 与 TranscriptContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L825-L841)。先找哪个对象握有可执行函数，再看供应商最终接收什么。

| 位置 | 消息 | 工具 | 指令 |
|---|---|---|---|
| 本讲教学 `Context` | `history` 快照 | `names` 只有名字 | 决策规则写在脚本里 |
| Pi 运行时 `AgentContext` | `AgentMessage[]` | 可选的 `AgentTool[]`，包含执行函数 | 看消息中的系统内容 |
| pi-ai 的输入 `Context` | `Message[]` | 可选的工具声明 | 可接受 `systemPrompt` |
| 规范化后的 `TranscriptContext` | 规范化消息 | 声明由系统消息承载 | 指令同样进入系统消息 |

**再读一次上面的最后一行。** 为什么只传了 `messages`，没有单独列出工具？沿 [declareToolChanges](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L342-L374) 回看第一个阅读点。运行时已经能把工具声明变化放进消息。不要从某一行里看不到 `tools` 就推断模型无法调用工具。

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

先在六个文件所在目录执行 `node --test agent.test.mts`。确认九项基线测试通过后继续。将下列代码保存成额外的 `probe.mts`。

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

**作业。** 添加读取 `tsconfig.json` 的第二次调用，同时汇报版本与编译目标。先写下成功和失败时的预期答案，再看下方的脚本模型。模拟第二个文件缺失时，报告中必须保留已经确认的版本，并说明编译目标未知。

<details>
<summary>提示与验收</summary>

第一轮发 `r1` 读取依赖，第二轮先确认 `r1` 成功，再发 `r2` 读取配置，第三轮按 ID 查找两份结果再回答。请求历史长度应为 1、3、5。成功路径输出 `5.8.3` 和 `ES2022`，模拟配置缺失后不得猜测默认值。若把两次调用放入同一个助手响应，需要修改 `Model` 的返回类型与调度器，不能只改工具函数。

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

执行 `node two-files.mts`。第一行应为 `5.8.3 / ES2022`，第二行应为 `5.8.3 / 未知`。按顺序核对下面三点。

1. 第一次读取只增加依赖信息。第二次读取有自己的调用 ID，模型不能靠工具名区分两个结果。
2. 第二次读取失败时，已有依赖证据仍然有效。测试检查了正确的部分结果与后续错误，两个条件都要满足。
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

在练习副本里只删掉 `typeof call.path !== "string" ||`，再从 JavaScript 传入数字。派发器会尝试对数字调用 `trim()`，返回的错误内容也会从“缺少路径”变成方法调用错误。TypeScript 的声明在执行时已经擦除。即使上游使用同一份类型，来自网络的 JSON 仍需运行时校验。路径合法也不代表有权访问对应文件。

## 10.4 谁来保存失败前的历史？

`run` 正常返回时交还包含 `answer`、`turn` 和 `history` 的对象，超限时抛出异常。调用者捕获异常后拿不到局部历史。若要排查循环，最简单的改动是在每次保存后通知外部观察者。需要先约定观察者失败是否影响主任务，以及其中的敏感内容能否落盘。第 05 讲会看到 Pi 如何维护这些状态。

---

# 11. 本讲知识地图

```mermaid
mindmap
  root((最小 Agent))
    决策输入
      Model 根据 Context 决定下一步
      Message 记录一次事实
      Tool 访问外部数据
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

1. `Model` 作出一次决定，`run` 又负责什么？
2. `Message` 和 `Context` 分别表示什么？`turn` 属于哪一层的状态？
3. 为什么普通 Chatbot 即使拿到 `read` 的名字，也可能无法给出文件内容？
4. 工具表里已经有 `read`，问候时为什么一次也不会读取？
5. 两次调用指向同一份文件，靠什么区分两份结果？
6. `dispatch` 返回 `isError: true` 后，谁决定接下来要做什么？
7. 轮次上限可以保证异步任务在十秒内结束吗？

<details>
<summary>核对基础概念</summary>

1. `run` 维护历史、检查预算、执行动作并决定是否继续请求。
2. 一条消息记录一次输入、决定或结果。上下文是一次决策能用的信息。`turn` 由循环维护，本例没有传给模型。
3. 名字用于声明能力。真正读取还需要函数、派发逻辑，以及让模型解释结果的后续请求。
4. 问候分支直接给出 `Reply`，控制流在派发之前返回。
5. 每次调用分配独立 ID，结果用 `toolCallId` 指回那一次调用。
6. 循环先检查预算。还有轮次时，模型根据错误结果作出决定。本例选择解释失败。
7. 不可以。一次等待就可能超过十秒，时间限制需要另行设计超时与取消。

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

第 01 讲，我们画出了 Pi 读取 `package.json` 的时序图。这一讲，我们用 TypeScript 把图中的两次模型请求和一次工具执行写成了一个可以离线运行的 Mini Agent。

怎样让助手在问候时直接回答，在查版本时根据文件里的最新内容作答？沿着 `run` 的执行顺序，可以把本讲的核心知识归纳为五点。

**第一，模型根据当前上下文决定下一步。**

同一个 `inspectVersion` 收到“你好”时直接返回 `Reply`，收到“查版本”时则先返回 `Call`，请求读取 `package.json`。

**第二，工具请求由运行时负责执行。**

模型只需要知道有哪些工具可用。收到调用请求后，`dispatch` 按名称查找工具、检查路径，再调用 `read` 取得文件内容。

**第三，结果回填让下一轮决策有了依据。**

`run` 把调用和结果依次写入历史。第二次请求时，模型通过调用 ID `r1` 找到对应的 `toolResult`，从中读出 `dependencies.typescript`。

**第四，运行循环要明确何时继续、何时停止。**

读取失败也会产生工具结果，模型可以据此解释失败。收到 `Reply` 时，`run` 返回答案。如果模型反复请求工具，`maxTurns` 为循环设定上限。

**第五，改变输入，可以验证答案是否真的来自工具。**

把声明值从 `5.8.3` 改为 `^6.0.0`，答案也应随之改变。如果仍然得到旧值，就依次检查 `read` 的返回值、第二次请求的消息和模型读取的字段。

---

# 15. 下一讲预告

## 第 03 讲：多模型统一抽象

本讲改变文件内容，观察答案是否跟着变。下一讲，我们保留同一份文件、同一个 `read` 和同一个 `run`，只切换模型服务。

假设两家服务都提供名为 `reader` 的模型。用它们分别查一次版本，结果如下。

```text
选择 lab-b/reader → 读取一次 package.json → ^6.0.0
选择 lab-a/reader → 读取一次 package.json → ^6.0.0
```

两次答案都对。可切换到 `lab-a` 后，怎样证明第一次请求和带着工具结果发出的第二次请求都到了 A？

我们将围绕这个问题，依次学习以下内容。

| 学习内容 | 需要解决的问题 |
|---|---|
| Model 与 Provider | 两家服务的模型同名，怎样区分它们？ |
| API 协议差异 | 一家返回 JSON 字符串，另一家返回对象，工具参数怎样解析？ |
| 统一消息结构 | 转换消息时，怎样保留工具调用和结果之间的对应关系？ |
| 模型注册与动态选择 | 怎样切换服务，同时复用原来的运行循环？ |
| 自定义 Provider | 怎样接入自己的服务，并核对它实际收到了哪些请求？ |

下一讲将复用 `mini-pi` 中的 `types.mts`、`tools.mts` 和 `agent-loop.mts`，实现一个能切换两个模拟模型的统一接口，再用服务端的请求记录验证切换是否生效。请保留这份工程，第 16 讲还会用到其中的消息类型和工具实现。

---

[上一节 · 课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一节 · 第 03 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-03)
