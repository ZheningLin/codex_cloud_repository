# 第一阶段 · 从一次文件读取到最小 Agent

[总览](README.md) · [01 设计哲学与总体架构](#lesson-01) · [02 从零实现最小 Agent](#lesson-02)

四小时后，你将能沿着一条调用链定位 Pi 的主要模块，还能用一个不联网的程序证明工具结果确实进入了下一次模型请求。两讲都沿用同一份样例，先追踪已有系统，再动手搭建。

<a id="lesson-01"></a>
## 第 01 讲 · Pi 的设计哲学与总体架构

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第一阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★☆☆☆ · 120 分钟

### 0. 本讲导读

请读取当前项目的 `package.json`，告诉我这个项目使用了哪些依赖。远端模型怎样看见本地文件？我们先把大问题缩小到一项可以复核的事实。

#### 0.1 学习目标

- [ ] 能画出能力声明、执行与证据回传的边界
- [ ] 能用五个术语讲清一次执行
- [ ] 能从事件排除三种假完成

#### 0.2 学习路线

| 分钟 | 任务 | 检查成果 |
| --- | --- | --- |
| 15 | 推演聊天和工具调用 | 一次调用的 ID |
| 10 | 分析设计取舍 | 找到可替换组件 |
| 25 | 阅读包与对象 | 画出职责图 |
| 25 | 追踪一次请求 | 两张输入快照 |
| 20 | 走读源码 | 标记六个断点 |
| 25 | 实验与复盘 | 解释一次失败 |

> 请读取当前项目的 package.json，告诉我它声明的 TypeScript 版本。

几秒后，助手给出 `5.8.3`。你怎么判断它真的看过文件？如果它说得恰好正确，有没有可能只是猜中了？先把下面这份数据当作本讲唯一的项目文件。假定内容没有被预先塞进模型请求，工具运行期间也不变。

```json
{
  "name": "demo-project",
  "dependencies": {
    "typescript": "5.8.3",
    "react": "19.0.0"
  }
}
```

这里特意问“声明的版本”。如果值是 `^5.8.3`，仅凭这份文件就无法知道包管理器实际安装了哪个版本。**任务要什么证据，决定 Agent 需要获取哪些信息。**

读完本讲，试着合上页面回答四个问题。

- 谁知道模型能用哪些工具，谁真正有权读文件？
- 用户只输入一次，为什么可能有两次模型响应？
- 如何把模型提出的调用、工具返回的结果和界面上的执行记录对应起来？
- 怎么区分“一条消息结束”“本轮结束”和“会话不再自动继续”？

#### 0.3 验收标准

| 学完能做什么 | 用什么验收 |
| --- | --- |
| 分清模型、工具和 Harness 的职责 | 把“决定读文件”和“真正读文件”分配给正确一方 |
| 读懂四个核心包的边界 | 为协议、状态、会话、终端四类问题各找到源码入口 |
| 解释 Session、Run、Turn、Message、Event | 对一次双工具任务正确计数 |
| 从源码追踪一次工具调用 | 画出首次请求、工具结果和第二次请求，标注对应 ID |
| 使用事件判断完成与失败 | 从记录中找出最终消息、调用结果和会话终态 |

必修部分只需要能阅读 GitHub 代码。对 TypeScript 不熟时，先认识三个符号。`await` 表示等待异步结果，`x?.y` 表示前项存在时才读取属性，`type` 描述值的形状。

### 1. 从 LLM 到 Agent

普通聊天程序可能只有这样一条路径。用户发消息，应用请求模型，模型生成回答，应用展示文本。询问 TypeScript 的用途时，这条路径通常已经够用。询问本地文件内容时，远端模型缺少一份关键材料。

一种办法是每次请求都附上所有文件。试想仓库有 8000 个文件，用户只问一个依赖版本。除了传输和上下文成本，这还可能让模型看到与任务无关的私密内容。另一种做法是让模型按需请求信息。

应用提供一份工具说明，告诉模型 `read` 的用途和参数。模型在助手消息里生成一个结构化的内容块。以下只保留和本讲有关的字段。

```json
{
  "type": "toolCall",
  "id": "call_001",
  "name": "read",
  "arguments": { "path": "package.json" }
}
```

到这一步，文件仍可能从未被打开。真正执行读取的是持有工具实现的进程。它要识别工具、校验参数、调用操作系统，再把结果转换为消息。模型根据新消息选择回答问题或请求更多资料。

```mermaid
flowchart LR
    U[用户任务] --> C[组装上下文]
    C --> L[调用模型]
    L --> D{完整响应里有工具调用吗}
    D -->|有| X[校验并执行工具]
    X --> R[按调用 ID 记录结果]
    R --> C
    D -->|无且没有后续工作| A[交付回答]
```

#### 1.1 用代码找出新增的职责

先用教学伪代码把边界画出来。`model.generate` 是这里假想的接口，第 02 讲会给出可直接运行的原型。

```ts
async function chat(prompt: string) {
  const response = await model.generate({ messages: [{ role: "user", content: prompt }] })
  return response.text
}
```

这一段代码只发起一次请求。如果模型收到了“读取 package.json”的问题，而请求里只有用户文本，模型还缺少本地文件事实。给它增加工具定义时，定义与执行要分别准备。

```ts
const readDefinition = {
  name: "read",
  description: "读取指定路径的文本文件",
  parameters: {
    type: "object",
    properties: { path: { type: "string" } },
    required: ["path"]
  }
}

// 本地教学执行器，只允许本课这一份样例。
async function readFixture(path: string) {
  if (path !== "package.json") throw Error("本课只开放样例文件")
  return await readFile(path, "utf8")
}
```

`parameters` 告诉模型该生成什么形状的参数。运行时仍需检查收到的值。例如 `{"path":42}` 不符合约定。即使路径类型正确，是否允许读取也要由宿主判断。`readFixture` 仅示意受控样例的执行位置，Pi 的真实 `read` 会解析路径、处理可选偏移和输出上限。

再把单次调用扩展成循环。注意代码中有两次不同的 `push`。保存助手调用有利于保留原始意图，保存结果才让决策能使用刚拿到的信息。

```ts
async function runTask(input: string) {
  const messages = [{ role: "user", content: input }]
  for (let turn = 0; turn < 4; turn++) {
    const response = await model.generate({ messages, tools: [readDefinition] })
    messages.push(response)
    const calls = response.content.filter(item => item.type === "toolCall")
    if (calls.length === 0) return response
    for (const call of calls) {
      const result = await dispatch(call) // 查找工具、验证参数、执行并封装结果
      messages.push(result)
    }
  }
  throw Error("教学原型达到轮次上限")
}
```

试着把这三段代码放到刚才的流程图。对“TypeScript 是什么”，`chat` 可以返回文本。对“当前项目声明了哪个版本”，第一次助手响应可以只是计划读取。工具真正返回文件后，第二次请求才具备回答的条件。若模型还要求查看锁文件，循环可以继续。真实 Pi 还要考虑取消、错误、队列和显式继续。这里的四轮上限仅用于教学。

这条循环是最简的 **Agent Loop**。它只画了正常路径。参数错误、取消、队列中仍有新输入时，下一步可能不同。

#### 1.2 给循环做一次拆解

| 要素 | 把它想成 | 在读文件例子中 | 拿掉它的后果 |
| --- | --- | --- | --- |
| Model | 做判断的人 | 选择 read，解释版本 | 无人根据观察决定下一步 |
| Tools | 可以操作的仪器 | 读取文件 | 只有计划，没有新数据 |
| Context | 桌面上的材料 | 本次发送的消息和工具定义 | 结果已保存也可能没被看到 |
| Control Loop | 工作步骤 | 判断是否还有调用 | 返回调用时程序就停了 |
| State | 工作记录 | 历史、执行中标记、队列 | 很难区分正在做和已经做完 |

容易混淆的是表中的上下文与状态。设想用户等待读取时又输入一句“只看生产依赖”。这句话可以已经排队，却还没出现在正在进行的模型请求中。状态描述此刻系统掌握什么，上下文描述某次决策实际看到了什么。

### 2. 什么是 Agent Harness？

```mermaid
flowchart LR
    U[用户] --> S[会话]
    subgraph H[Harness]
      S --> L[控制循环]
      L --> T[受控工具]
      T --> L
      L --> R[记录与事件]
      R --> S
    end
    L -->|构造请求| M[模型]
    M -->|文本或调用| L
```

Pi 将自己定位为 *a minimal, extensible agent harness*。这里的 **Harness** 指支撑模型持续工作的软件运行环境。假如上图只剩模型方框，谁保存上一步的文件内容？谁保证一个无效参数不会直接传给文件系统？谁告诉界面任务已结束？这些职责由运行环境中的不同组件承担。

| 工作 | 主要决策或执行方 | 能观察到的证据 |
| --- | --- | --- |
| 判断是否缺少文件内容 | 模型 | 助手消息中的 `toolCall` |
| 决定提供哪些能力 | 应用配置与扩展 | 当次请求可见的工具定义 |
| 找到匹配工具并准备参数 | Agent Core | 调用名称、参数或校验错误 |
| 读出真实数据 | 工具与操作系统 | 工具返回内容、错误和耗时 |
| 根据证据回答 | 模型 | 下一条助手消息 |
| 协调上述步骤 | 运行时和会话层 | 消息历史、轮次与会话事件 |

**诊断练习。** 同样是“回答了错误的版本”，可以有三个修复位置。请求里没有 read，先查工具配置。请求有 read、模型也调用了它，但结果没进下一次请求，先查执行和历史转换。结果完整且位置正确，模型把 React 的值当成 TypeScript，再检查字段解释与输出。比较三次记录时保持项目、问题和文件内容一致，才能排除输入变化。

### 3. 极简内核具体省掉了什么

想象你要把编程助手改成报表助手。`read`、`edit` 可以换成 `query_sales`、`plot`，而“请求模型、取出工具调用、等待结果、再次请求”的流程几乎不变。把不变部分放进通用内核，是理解 Pi 分层的第一步。

**组合。** 应用将模型、初始历史、可用工具、通信函数交给 Agent。测试时可以只替换通信函数，仍运行真实的工具调度逻辑。代价是每个实现都必须遵守相同的数据和事件约定。

**扩展。** 计划模式、任务委派或团队审批规则的细节取决于应用。Pi 提供扩展接口，让上层选择如何实现。扩展在 Pi 进程中运行，安装前要审查代码。项目资源信任判断、给模型选择工具和操作系统隔离，是三种不同的控制手段。只暴露 `read` 仍可能读到进程有权访问的其他文件。详见[运行安全说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/security.md)。

**事件。** 假设一个工具执行 30 秒。界面要显示进度，日志需要耗时，测试关心完成顺序。若把三者都写进读取函数，它很快会依赖终端、日志服务和测试框架。由运行时发出事件，消费者各自处理，同一段逻辑就能供多种入口复用。代价是消费者必须弄清事件何时发生、哪些字段才是最终值。

#### 3.1 设计取舍落在哪些接口

**换工具。** 同一个 `Agent` 可以在一个实例中配置 `read`、`edit`，在另一个实例中配置 `query_sales`。运行时搜索名字并调用 `execute`。业务工具定义自己的 schema、失败条件、结果大小和授权逻辑。这样报表需求不会把数据库连接细节塞进循环。

**换模型。** 配置中的 `streamFn` 规定了从模型描述、请求上下文和选项到事件流的边界。测试可以换成返回预设事件的函数。它仍需遵守结束信号、错误结果和消息格式。若模拟流悄悄省略终态，运行时的行为会与真实 Provider 不同。

**加审批。** 在编程助手里，团队可以用扩展处理写入前确认。用一句 system prompt 要求“先问用户”，只能影响模型行为。要确保拒绝后不调用执行器，需要在运行时分发前加策略并用调用次数验证。操作系统隔离进一步限制工具进程实际可访问的资源。第 10、13 讲将分别在工具和扩展层验证这条边界。

**做第二种界面。** 终端想高频刷新，审计希望记录完整调用，CI 希望断言最后的结果。它们都可以消费生命周期事件，但应按各自需要选择事件。渲染组件可以合并帧，审计不能因此丢掉一次工具结束。

### 4. 打开 Monorepo，找到四个核心包

Monorepo 将多个可独立使用或发布的包放在同一个仓库中。目录名和发布名有时不同，例如 `packages/agent` 对应 `@earendil-works/pi-agent-core`。先用四个问题记住主要边界。

| 你要查什么 | 包与源码 | 先读哪里 |
| --- | --- | --- |
| 不同供应商怎样返回统一消息 | [pi-ai](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/README.md) | `ai/src/types.ts`、`api/`、`providers/` |
| 为什么执行工具后还会再请求模型 | [pi-agent-core](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts) | `agent.ts`、`agent-loop.ts`、`types.ts` |
| 如何把一次对话恢复成可运行的编程助手 | [pi-coding-agent](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts) | `agent-session.ts`、`session-manager.ts`、`tools/` |
| 长回答如何在终端局部刷新 | [pi-tui](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/README.md) | `tui.ts`、`tui-main-screen.ts`、`components/` |

```mermaid
flowchart TB
    UI[交互式 CLI] --> TUI[pi-tui 组件与渲染]
    UI --> S
    P[Print / JSON / RPC / SDK] --> S
    subgraph app[pi-coding-agent]
        S[AgentSession] --> H[SessionManager]
        S --> E[上下文压缩与扩展]
        Tools[read / edit / write / bash]
    end
    S --> A
    subgraph core[pi-agent-core]
        A[Agent 状态和订阅] --> Loop[Agent Loop]
        Loop -.事件.-> A
    end
    A -.事件.-> S
    Loop -->|通过注入的流函数| AI[pi-ai 模型协议适配]
    AI <--> LLM[模型服务]
    Loop -->|调用已注册工具| Tools
    Tools --> FS[文件系统或执行环境]
```

图中箭头表示主要运行时协作。内核通过工具接口调用应用装配好的 `read`，无需导入整个编程应用。反过来，应用层可以同时使用模型层与运行时层。

#### 源码目录树

```text
pi/
└── packages/
    ├── ai/src/
    │   ├── types.ts                模型、消息、流事件
    │   ├── models.ts               模型查询和路由
    │   ├── api/                    各 API 的适配
    │   └── providers/              Provider 装配
    ├── agent/src/
    │   ├── agent.ts                状态、队列、订阅
    │   ├── agent-loop.ts           请求、执行、回填和停止
    │   └── types.ts                运行配置与工具协议
    ├── coding-agent/src/
    │   ├── core/
    │   │   ├── sdk.ts              创建 Agent 与 AgentSession
    │   │   ├── agent-session.ts    会话级输入、执行和恢复
    │   │   ├── session-manager.ts  持久化、活动分支
    │   │   ├── tools/              内置工具
    │   │   ├── compaction/         压缩
    │   │   └── extensions/         扩展注册和分发
    │   └── modes/                  交互、打印、JSON、RPC
    └── tui/src/
        ├── tui.ts                  组件与渲染调度
        ├── tui-main-screen.ts      主屏显示
        └── components/             组件实现
```

目录树只展示本课的路径。读源码时用 `packages/agent` 定位，写代码导入时用包名 `@earendil-works/pi-agent-core`。这两处名称不必相同。

#### 4.1 模型层如何隐藏差异

一家供应商把参数分为多个增量片段，另一家可能一次发回完整对象。若主循环分别解析每一种原始协议，新增供应商就会影响工具调度。`pi-ai` 提供模型描述、消息类型和统一流事件。适配器处理具体 API 的格式。不同模型仍有能力限制，例如某些模型不支持图片。统一接口让调用方知道在何处处理差异。

#### 4.2 Agent 和 Agent Loop 为什么分开

`Agent` 持有模型、工具、消息、流式状态和待处理队列，提供 `prompt()`、`continue()`、`abort()` 等操作。`runAgentLoop` 接收运行所需的上下文、配置和回调，协调一次执行。一个长寿命的 Agent 可以多次启动循环。若只想测试“收到调用后会做什么”，直接调用底层循环也可以。

#### 4.3 AgentSession 为什么还需要 SessionManager

用户可能希望展开提示模板、读取项目约定、恢复昨天的会话，甚至在上下文不足时压缩并重试。`AgentSession` 负责组织这些行为。`SessionManager` 关注记录和分支，知道该沿着哪条路径恢复历史。持久化会话可以写成 JSONL，每行一个 JSON 对象。活动分支以外的记录可以留在文件中，却不出现在当前请求里。

#### 4.4 同一个核心可以有几种界面

交互模式用 `pi-tui` 展示输入、工具进度和 Markdown。Print 适合脚本取得最终回答，JSON 模式向标准输出写事件，RPC 允许另一个进程通过 JSONL 发命令，TypeScript SDK 则在进程内直接操作会话对象。想给工具换个进度条，先看交互层。想改模型可见内容，先看请求准备逻辑。两处修改的影响范围完全不同。

#### 4.5 用一个产品变化验证职责划分

假设要让一次失败的读取在另一个界面里重试。`Agent` 提供开始、继续、取消的机制，`AgentSession` 判断新输入能否开始，是否要在当前执行后继续。`SessionManager` 提供当前分支的上下文。界面通过订阅显示进度，本身无需知道文件读取实现。若仍需更改底层 HTTP 重试行为，应追到 `pi-ai` 或相应 Provider。

| 需求 | 首选落点 | 原因 |
| --- | --- | --- |
| 把错误结果标红 | 终端应用与 TUI 组件 | 颜色只影响展示 |
| 新增一个图片理解模型 | 模型层及应用模型配置 | 模型能力和线上格式由这里定义 |
| 加“读取后要关联原调用”的断言 | Agent Core | 编程工具和其他业务工具都依赖关联 |
| 恢复昨天的第二个分支 | AgentSession 与 SessionManager | 读取记录、选择分支、恢复运行涉及不同职责 |
| 将项目的团队规则注入下一次请求 | 应用资源与扩展 | 团队约定属于项目配置 |

这组落点是假设暂无其他项目约束时的定位方法。遇到跨层问题，先找负责决策的组件，再找负责保存和呈现的组件。

### 5. 用五个概念读懂一次执行

| 概念 | 在本例中的含义 | 容易误判的地方 |
| --- | --- | --- |
| Session | 可以继续对话的会话 | 同一个会话可以容纳多次运行 |
| Run | 从 `agent_start` 到 `agent_end` 的一次底层执行 | 会话层可能因恢复或重试启动下一次执行 |
| Turn | 一次助手响应及它产生的工具调用和结果 | 一轮可请求多个工具 |
| Message | 一条用户、助手、工具结果或其他内部消息 | 助手消息中可以同时有文本和多次调用 |
| Event | 执行过程中的通知 | 多个增量事件可能只描述一条消息 |

假设屏幕上先出现 `Hello`，后出现 ` World`。两次 `message_update` 可以属于同一条消息，完成时的 `message_end` 才携带完整消息。统计回答次数时，不要把每个文本增量都算成一次回答。

```text
Session（今天讨论一个项目）
├── Run A（查询版本）
│   ├── Turn 1  用户输入 → 助手调用 → 工具结果
│   └── Turn 2  助手回答
└── Run B（追问该依赖的用途）
    └── Turn 1  新输入 → 助手回答
```

把 Event 画在这棵树旁边。它可以报告消息的局部变化、工具进度或整个运行的结束。一个流式消息有十次增量，树上仍只多一条消息。这张图描述普通执行路径，后面会看到会话层还能主动开始新的运行。

### 6. 完整时序与两份请求快照

下面固定一条正常路径。无额外输入、无重试、没有扩展改写上下文。界面和持久化细节暂时省略。

```mermaid
sequenceDiagram
    actor U as 用户
    participant S as AgentSession
    participant A as Agent Core
    participant M as 模型服务与适配器
    participant R as read 工具
    participant F as 文件系统
    U->>S: 查询声明的 TypeScript 版本
    S->>A: agent.prompt(messages)
    Note over A,M: Turn 1
    A->>M: 用户问题和工具定义
    M-->>A: read 调用 call_001
    A->>R: execute 读取 package.json
    R->>F: 打开并读取
    F-->>R: 文件内容
    R-->>A: 工具输出
    A->>A: 按 call_001 创建并记录工具结果
    Note over A,M: Turn 2
    A->>M: 历史含原调用和工具结果
    M-->>A: 声明版本为 5.8.3
    A-->>S: agent_end
    S-->>U: 经界面呈现结果和结束状态
```

**步骤一，接收输入。** 空闲会话收到 `session.prompt(text)`，先处理模板、技能和输入钩子，再检查模型与认证。若已有任务在运行，新的输入需要按照队列策略处理，不能假定总能并发启动另一个 Run。

**步骤二，准备第一次请求。** 下面是逻辑快照，不代表任一供应商的 HTTP 报文。工具的名称、用途和参数会影响模型决策，本地 `execute` 函数保留在执行进程。

```text
基础指令     你是一个编程助手
可用工具     read(path, offset?, limit?)
user         读取 package.json，查询 TypeScript 声明版本
```

**步骤三，获得调用。** 模型返回包含 `call_001` 的助手消息。运行时从完整响应的 `content` 中提取类型为 `toolCall` 的块。即使参数片段看起来已经是合法 JSON，若最终响应因为长度限制被截断，这个版本的循环仍会把该消息内的工具调用处理为失败，避免执行不完整意图。

**步骤四，执行读取。** [读取工具的参数](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L14-L18)包括路径、从 1 开始的可选起始行和行数限制。读取文本时，超出输出限制会截断并提示后续偏移。假设依赖位于文件末尾，第一段没有出现 `typescript`，此时直接回答“项目没有 TypeScript”有什么漏洞？

**步骤五，把结果变成消息。** 为节省篇幅，下面只展示文件的一项依赖并省略时间戳。

```json
{
  "role": "toolResult",
  "toolCallId": "call_001",
  "toolName": "read",
  "content": [{"type": "text", "text": "{\"dependencies\":{\"typescript\":\"5.8.3\"}}"}],
  "isError": false
}
```

**步骤六，加入历史。** 调用块的 `id` 和结果的 `toolCallId` 必须相同。即使同一响应连读两份文件、工具名完全相同，仍能对应到正确的请求。Core 将结果加入当前上下文和本次新增消息集合。前者服务于下一次推理，后者便于返回本次执行产生的消息。

**步骤七，再次请求。** 对照下面的逻辑快照，圈出第二次请求新增的两项信息。

```text
基础指令     你是一个编程助手
可用工具     read(path, offset?, limit?)
user         读取 package.json，查询 TypeScript 声明版本
assistant    call_001 → read({"path":"package.json"})
toolResult   call_001 → 文件内容，含 "typescript": "5.8.3"
```

**步骤八，结束执行。** 模型现在可以生成文本回答。没有新的工具调用、排队消息或显式继续要求时，底层运行结束。会话层随后检查是否还有待恢复的工作。这个例子最终有 **1 次用户输入、1 次底层 Run、2 个 Turn、1 次读取**。

#### 6.1 在八个关键点比较数据

息屏运行同样的任务时，哪些数据仍然存在？沿着一次 `session.prompt()` 填表。若要实际调试，可以在源码处记下值或用测试替换下游实现。

| 断点 | 观察值 | 在本例应满足 |
| --- | --- | --- |
| 用户输入准备后 | 用户消息文本 | 询问声明值，尚无版本内容 |
| 构造首次请求时 | 统一消息序列与工具定义 | 有用户问题和 `read` 说明 |
| 首次流结束时 | 最终助手消息的 `content` | 包含 `read` 和 `call_001` |
| 工具接到参数时 | 工具名、`path`、信号 | 本例路径为 `package.json` |
| 工具完成时 | 返回内容、是否错误 | 返回样例数据且未报错 |
| 结果加入历史时 | `toolCallId` | 同一条调用仍是 `call_001` |
| 构造第二次请求时 | 转换后的上下文 | 能按 ID 找到调用与结果这对消息 |
| 完成时 | 最终文本、底层终态、会话终态 | 有声明值，且没有后续工作 |

把第一条助手响应的内容写开看，模型可能在一个消息内同时包含预告文本和调用。下面是简化快照。

```json
{
  "role": "assistant",
  "content": [
    { "type": "text", "text": "我先检查依赖声明。" },
    {
      "type": "toolCall",
      "id": "call_001",
      "name": "read",
      "arguments": { "path": "package.json" }
    }
  ],
  "stopReason": "toolUse"
}
```

第一段文本只描述意图，不能当作“已查过”。程序检查工具调用块后去派发。第二次模型请求正常结束时，完整助手消息可以形如下面这样。

```json
{
  "role": "assistant",
  "content": [{ "type": "text", "text": "项目声明的 TypeScript 版本是 5.8.3。" }],
  "stopReason": "stop"
}
```

如果第二次请求只携带 `toolResult` 而把前一条带 ID 的助手调用丢了，配对会不完整，协议适配可能无法正确解释这条结果。定位时要查看请求准备后的消息序列，单看本地工具 stdout 或 UI 卡片不够。

### 7. 从事件看同一次任务

打印事件时，先忽略系统消息和流式片段。下面是示意序列。

```text
agent_start
  turn_start
    message_end          user
    message_end          assistant，含 read 调用
    tool_execution_start read，call_001
    tool_execution_end   read，call_001，isError=false
    message_end          toolResult，call_001
  turn_end
  turn_start
    message_end          assistant，含最终回答
  turn_end
agent_end
agent_settled
```

| 假设你在做一个界面 | 可参考的事件 | 仍要检查什么 |
| --- | --- | --- |
| 固定一条流式消息的最终内容 | `message_end` | 消息角色与内容块 |
| 结束某个工具的进度显示 | `tool_execution_end` | `isError`、`result`、`toolCallId` |
| 统计助手轮次 | `turn_end` | 本轮可能有零个或多个工具结果 |
| 统计底层运行 | `agent_end` | 上层仍可能自动重试 |
| 会话本次自动工作已结束 | `agent_settled` | `aborted` 和最终错误，另需验证任务结果 |

工具开始事件也可能出现在参数无效或响应截断的分支。统计实际读取次数时，应结合工具结果与执行器的计数。

[JSON 模式文档](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/json.md#L48-L60)区分了最后两个事件。在底层循环单元测试里等 `agent_settled` 会有什么结果？它由上层会话发出，只运行 Core 的测试不会产生这个事件。

### 8. 源码精读，沿一条调用链设置六个断点

第一遍阅读只跟踪“用户问题如何得到一个可验证答案”。每走到一个断点，把一个变量名写在时序图旁。

1. [sdk.ts 的组装过程](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L396-L448)。找到 `new Agent` 和 `new AgentSession`。初始工具数组为空，应用随后装配资源和工具。沿 `streamFn` 找到 `modelRuntime.streamSimple`。如果测试只想替换模型，应该从哪儿切入？
2. [AgentSession.prompt](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2257-L2310) 与 [_startRun](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082)。前者在异步检查后再次判断流式状态，避免两个并发输入都误判会话为空闲。后者调用 `this.agent.prompt`，并在收尾逻辑中发出会话完成通知。
3. [Agent.runPromptMessages](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L446-L461)。找出 `runAgentLoop` 的事件回调。跳到 [processEvents](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L581)，观察 Agent 如何使用事件维护自己的状态。
4. [streamAssistantResponse](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L390-L417)。先执行可选的 `transformContext`，再 `convertToLlm`，随后规范化上下文并调用流函数。内部消息、转换后的消息和线上序列化报文分属不同观察位置。
5. [runLoop 的工具分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L250-L307)。搜索下面三行关键语句，注意它们之间的分支。阅读时回答“这次调用发给谁，结果被谁消费”。
6. [执行入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L860)通过 `prepared.tool.execute` 调用已经注册的处理器。对照 [read 的实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L232-L320) 和 [结果消息构造](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L933-L952)，找到 `toolCallId` 的来源。

```ts
// 摘自不同位置，仅用于定位，不能单独运行
const toolCalls = message.content.filter((c) => c.type === "toolCall")
// 在工具结果循环中
currentContext.messages.push(result)
newMessages.push(result)
```

将 SDK 和 Core 的首个请求放在一起时，可以按下面三步阅读。代码是摘取变量后拼出的教学片段，省略了选项、认证和缓存处理。

```ts
// 1. 应用组装时，将实际模型运行时交给 Agent
const streamFn = (model, context, options) =>
  modelRuntime.streamSimple(model, context, options)

// 2. Core 先调整内部消息，再做模型消息转换
const messages = config.transformContext
  ? await config.transformContext(context.messages, signal)
  : context.messages
const llmMessages = await config.convertToLlm(messages)

// 3. 真实调用还会规范化上下文和补充请求选项
const contextForRequest = normalizeContext({ messages: llmMessages })
const response = await streamFn(config.model, contextForRequest, { signal })
```

给 `context.messages` 和 `llmMessages` 各画一列。业务扩展可以让一条内部分支消息留在第一列，或先转成模型认识的角色再进入第二列。检查模型实际看到的内容时，应该观察第二列，以及其后的 Provider 请求。

**反向排查。** 如果界面上工具显示成功，模型却反复说没有看到文件，应先看 `toolResult` 的内容和 ID，再比较 `currentContext.messages` 与转换后的 `llmMessages`。工具完成事件能证明执行流程已结束，无法单独证明下一次请求携带了有效内容。

### 9. 实验一 · 不联网运行模型也能检查什么

用 15 分钟阅读官方的 [should handle tool calls and results](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L358-L452)。浏览网页即可，无需模型密钥。测试用 `echo` 替换了文件读取，把重点放在调度上。

| 找到这段逻辑 | 写下你的预测 | 对照测试证据 |
| --- | --- | --- |
| `streamFn` 内的 `callIndex` | 第一次与第二次分别给出什么 | 第一次请求 `echo("hello")`，第二次给出 `done` |
| 工具内的 `executed.push` | 参数传递错会怎样 | 数组应恰好为 `["hello"]` |
| `tool_execution_end` | 工具失败时哪个字段会变 | 测试检查 `isError` 为假 |
| `afterToolCall` | 工具的使用量数据允许被加工吗 | 比较原始使用量和结果消息中的修改值 |

思考一个测试盲点。如果模拟模型第二次永远回答 `done`，仅检查最终文本能发现结果丢失吗？这个测试还检查了执行与返回消息，但它没有直接断言第二次模型请求里包含正确的文件内容。第 02 讲会让模拟模型拒绝在缺少证据时作答。

#### 9.1 验证测试能够发现什么

先展开 `should handle tool calls and results` 的输入和三个输出面。模型桩按调用顺序消费两份脚本，工具将实参追加到 `executed`，`afterToolCall` 看到实际使用量并返回一个改写值。

| 改动 | 哪项断言应先报问题 | 哪项行为仍可能正常 |
| --- | --- | --- |
| 模型把 `hello` 写成 `hi` | `executed` 与 `["hello"]` 不相等 | 第二次仍可返回 `done` |
| 工具不再回传 `usage` | 钩子看到的值不等于 `toolUsage` | 工具文本仍可能正确 |
| 有工具结果但跳过 `afterToolCall` | 观测到的用量或结果消息用量不符 | 调用次数仍可能正确 |
| 工具执行后却不发结束事件 | `toolEnd` 缺失 | 底层执行可能已经成功 |

用另一条[验证上下文的测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L213-L251)区分“测试确实看到请求上下文”与“测试只是看到运行返回值”。阅读 `streamFn` 的参数，想想可以在哪里增加断言，要求第二次请求带有 `call_001` 的结果，而不是从进程中的其他变量取文件内容。

#### 9.2 验证截断反例

打开[截断响应回归测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L509-L580)，先标出模型的 `stopReason`，再看计数与工具结束事件。练习用一句话解释两个事实同时成立的原因。**工具事件存在，且底层工具处理器没有被执行。** `tool_execution_start` 是调度生命周期的一环。截断时，运行时仍会为调用创建失败结果，才能让观察者和历史收到一份闭合记录。

#### 9.3 可选实验 · 从命令行观察真实事件

已安装对应版本的 Pi、配置模型并具备 `jq` 时，可以在仅有本讲样例 `package.json` 的独立练习目录执行。该步骤会把问题和可能读取的内容交给模型服务，可能计费。仅用无敏感信息的隔离环境。`--no-session` 关闭此次会话文件保存，其他开关减少扩展与项目指令干扰。

```bash
set -o pipefail
pi --mode json --no-session --no-extensions --no-skills --no-context-files \
  --tools read "请用 read 读取 package.json，告诉我 TypeScript 的声明版本。" |
tee events.jsonl |
jq -c 'select(.type != "message_update" and .type != "message_start") |
  [.type, .message.role, .toolName, .toolCallId, .isError, .aborted]'
```

记下 `turn_start` 的数量、工具 ID 和结束状态。若与本讲不同，先检查模型是否直接作答、重复读取或发生错误。要查看助手最终文本，可改用 `jq 'select(.type=="message_end" and .message.role=="assistant") | .message.content'` 处理原始输出。没有模型时，直接按第 7 节做纸面推演。

#### 9.4 按记录顺序核对结果

JSON 模式一行一个事件。前一条命令通过 `tee` 将原始事件写入 `events.jsonl`，同时把筛选后的摘要显示在终端。确认日志中只有教学数据，再用下列命令分别查工具和最终回答。将 `jq` 的输入指向同一个文件，可以避免为了观察不同字段而重复调用模型。

```bash
jq -c 'select(.type == "tool_execution_end") |
  {toolCallId, toolName, isError, durationMs}' events.jsonl

jq -r 'select(.type == "message_end" and .message.role == "assistant") |
  .message.content[] | select(.type == "text") | .text' events.jsonl

jq -c 'select(.type == "turn_end" or .type == "agent_end" or .type == "agent_settled") |
  {type, willRetry, aborted}' events.jsonl
```

先按 `toolCallId` 配对工具记录，再根据 `message_end` 判断助手完整回答，最后检查是否结束。`durationMs` 空缺时不能当作执行耗时为 0。若只看得到最终回答，至少再检查 `message_end` 中是否出现过对应的 `toolResult`。

| 实验现象 | 排查步骤 | 可能的结论 |
| --- | --- | --- |
| 第一轮就返回版本 | 检查工具事件和请求是否预先带有文件内容 | 无读取证据时，回答可能是猜测 |
| 读取成功后仍说没看到文件 | 检查结果、工具 ID、历史转换 | 文件已读，模型输入仍可能缺少证据 |
| `isError=true` 后再次请求模型 | 读下一轮上下文 | 模型收到的是错误结果，可以据此说明失败 |
| `agent_end` 后又出现 `agent_start` | 看 `willRetry` 和最后的 `agent_settled` | 会话层触发了另一次底层运行 |

### 10. 工程设计思考

**为什么不让界面直接调用模型 API？** 试着加入第二个入口，例如用 RPC 将事件发给编辑器。如果两个入口分别实现工具循环，修一次“工具失败后丢失历史”就得改两处。把请求和回填留给同一内核，入口只需约定怎样呈现失败。代价是事件协议也成为需要维护的接口。

**模型已经输出符合 schema 的路径，为什么还要检查？** 字符串类型无法说明一个路径是否属于当前项目。要区分结构检查、授权和真正打开文件时的系统错误。前者防止格式错误，中间一步体现应用规则，最后一步仍可能遇到文件消失。三者都值得单独测试。

**把错误回填是否一定能修好问题？** 对路径拼写错误，下轮有机会纠正。对明确拒绝的访问，应用应维持限制，模型可以解释证据缺失。记录错误不意味着授权重试，更无法保证最终回答正确。

### 11. 本讲知识地图

```mermaid
mindmap
  root((Pi))
    设计
      最小内核
      组合与扩展
    运行
      会话与状态
      模型决策
      工具执行与回填
    观察
      消息与增量
      轮次与结束
      记录与分支
```

### 12. 课后练习

先口述七个短问题。谁提供工具清单？谁提出调用？谁读磁盘？哪两个字段关联调用和结果？两段文本增量产生几条消息？工具结束说明了什么？哪一层可以在运行结束后安排重试？

<details>
<summary>短题参考答案</summary>

应用装配可见能力，模型提出调用，工具通过操作系统读取。调用的 `id` 对应结果的 `toolCallId`。同一消息的两段增量仍属于一条消息。工具结束只说明该调用已经收尾，结果可能为错误。会话层仍可依据策略发起重试。

</details>

再用以下四题检验你能否迁移这套判断。

1. 第一次模型响应同时要求读取 `package.json` 和 `tsconfig.json`，第二次响应直接回答。无其他工作时，有几个 Turn、几次工具调用和几条工具结果？
2. 如果工具读取失败，为什么仍可能看到第二次模型响应？读取被截断时又应该怎么办？
3. 如果在数据分析助手里新增查询工具，哪些逻辑留在通用内核？谁负责授权和控制行数？
4. 历史已经保存，为什么模型不一定知道昨天另一个分支中的决定？

<details>
<summary>核对推演与设计取舍</summary>

1. 一次 Run，两轮，两次调用，两条结果，两条助手消息。统计时按响应划分轮次。
2. 失败可以作为带 `isError` 的结果交给模型，它可能改查其他文件或说明无法回答。截断只代表看到了局部内容，检查提示的偏移再决定是否续读。
3. 调用调度、校验流程和结果配对可以复用。业务工具和数据服务负责查询权限、只读约束与返回上限。若功能只对一个团队开放，可用扩展注册。
4. 会话保存、分支选择、历史压缩和模型消息转换会影响最终请求。检查活动分支和实际请求比直接翻整个日志更有针对性。

</details>

**迁移题。** 给同一个 Harness 接一个“从只读报表取销量”的工具。用不同的工具名和结果字段重画时序图。保留首次请求、工具执行、带 ID 回填、再次请求四个动作。模型的输入内容和授权对象会改变，调度流程仍能复用。最后解释为何只查看 UI 的“完成”无法证明结果来自报表。

### 13. 本讲源码阅读清单

| 阅读顺序 | 在什么时候打开 | 拿走的证据 |
| --- | --- | --- |
| [How Pi Works](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/how-pi-works.md) | 画第一版流程图 | 官方对 Turn、上下文和分支的定义 |
| [Agent 类型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L381-L535) | 给图加值和字段 | 状态、工具、消息和循环事件的边界 |
| [应用组装](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L396-L448) | 想知道依赖从哪里来 | 创建 Agent 时注入的流函数与转换器 |
| [循环与模型响应](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L250-L307) | 验证第二次请求的前提 | 结果回填先于继续条件 |
| [工具调用实验](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L358-L452) | 为图补上断言 | 调用次数、执行事件和结果记录 |

### 14. 本讲总结

1. 能力声明让模型知道可以请求什么，执行权限由宿主掌握。
2. Harness 管理从模型决策到工具结果再到下一次决策的过程。
3. 四个包分别给协议、循环、产品会话和显示提供独立的修改位置。
4. 一条用户输入可以产生多轮响应，调用 ID 连接意图与证据。
5. 评估完成度要同时看执行边界和答案依据。

### 15. 下一讲预告

把刚画的箭头逐一换成函数。V1 只会回答，V2 发现工具，V3 尝试执行，V4 回填后继续，V5 用失败测试验证前四步。先猜一下，删掉哪一行，终端仍能显示工具执行成功，模型却读不到版本？

[进入第 02 讲 ↓](#lesson-02)

<a id="lesson-02"></a>

## 第 02 讲 · 从零实现一个最小 Agent

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第一阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★☆☆ · 120 分钟

### 0. 本讲导读

这次让模型提出正确的文件名，却让工具悄悄失效。只要程序还能凭空返回 `5.8.3`，就说明我们的测试没有把回答与证据绑在一起。最终要做出一个**换掉文件内容就会改变答案，拿掉工具结果就不能回答**的程序。

#### 0.1 学习目标

- [ ] 能用联合类型区分回答和调用
- [ ] 能在错误路径保留调用 ID
- [ ] 能用变化的输入揭穿写死的答案

#### 0.2 学习路线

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

### 1. 先约定边界，再选实现顺序

使用 Node.js 22.19 或更高版本。新建一个空目录 `mini-pi`，以下六个代码块分别保存为标题中的文件。`.mts` 表示采用 ES 模块的 TypeScript，Node 直接擦除可擦除的类型，执行时不做静态类型检查。无第三方库、无模型密钥。这个实验只在内存里读取两份模拟文件，避免课程意外读取你机器上的资料。

| 版本 | 添加的能力 | 可以提前做的验证 |
| --- | --- | --- |
| V1 | 用函数表示一次模型请求 | 直接回答无需工具的问题 |
| V2 | 声明并注册工具 | 只允许调用注册过的名字 |
| V3 | 执行工具 | 检查正确路径、缺少路径、未知工具 |
| V4 | 结果回填并继续 | 模型能看到与调用匹配的结果 |
| V5 | 状态观察、步数上限与回归测试 | 故意删掉回填，测试变红 |

下方按文件给出最终代码。边学边做时，可以先只输入一个函数，等理解了它的输入与输出再补下一个。这里用一个助手决策代表一轮，最多请求一个工具。Pi 的真实消息允许多个内容块和多个调用，第 07 讲将检验这个差异。

### 2. V1 · 把模型看作一个函数

#### `types.mts`

```ts
export type Call = { role: "assistant"; id: string; name: string; path: string }
export type Reply = { role: "assistant"; text: string }
export type Result = { role: "toolResult"; toolCallId: string; text: string; isError: boolean }
export type Message = { role: "user"; text: string } | Call | Reply | Result
export type Model = (history: readonly Message[], names: readonly string[]) => Promise<Call | Reply>
export type Tool = (path: string) => Promise<string>
```

用 `"text" in action` 区分回答和工具请求。决策函数只接收历史和工具名，无法通过这个接口直接读取文件。先在纸上把模型写成 `async () => ({ role: "assistant", text: "你好" })`。无论谁问什么，它都直接回答，这就是 V1 的最小情形。

#### `model.mts`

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

#### 2.1 验证 V1 的直接回答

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

### 3. V2 和 V3 · 把工具登记与执行分开

#### `tools.mts`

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

### 4. 单独验证工具派发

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

### 5. V4 · 用历史连接两次请求

#### `agent-loop.mts`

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

#### `main.mts`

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

### 6. 在每个决策点冻结历史

| 时点 | 运行时历史 | 下一步有权得出什么 |
| --- | --- | --- |
| 进入循环 | `user` | 模型只知道要查版本 |
| 第一次模型返回 | `user, assistant(call r1)` | 知道要读哪个文件 |
| 工具执行后 | 再加 `toolResult(r1)` | 知道读取是否成功及数据是什么 |
| 第二次模型返回 | 再加 `assistant(reply)` | 可以向用户报告基于数据的结论 |

试着将工具注册表换成一个读取失败的桩。它会产生 `isError: true` 的结果，模型仍可发出“无法读取声明”。这个运行完成了消息流程，但没有获得版本。这也是第一讲区分结束与成功的一个具体例子。

先关注一个容易漏掉的边界条件。把 `maxTurns` 设为 1，让模型请求读取。第一次模型调用占用唯一预算，工具仍然执行，随后循环抛错。限制决策次数只控制请求模型的次数。要限制工具支出，还应在 `dispatch` 之前检查独立预算。若工具具有写入副作用，抛错也不会撤销已经发生的写入。

### 7. V5 · 用测试区分正确和碰巧答对

#### `agent.test.mts`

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

### 8. 源码精读 · 三处值得停下来的分支

先读 `run` 中的 `history.push(action)`。即使下一行直接返回，也要先保存助手回答。把追加动作放在返回分支之后，会出现用户看到答案，保存记录里却查不到答案的情况。写一条断言比较 `history.at(-1)` 和 `answer`。

再读 `dispatch` 的错误路径。把“未知工具”改为抛出未捕获的异常，观察 `run` 在哪一行离开。异常跨出循环以后，脚本模型再也没有机会解释失败。把可预计的执行错误编码成带 ID 的结果，能让下一轮有材料可用。不能继续的程序错误仍应暴露给调用者。

最后查看真实 Pi 的 [runLoop](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L172)。在内层找到工具结果进入上下文的位置，沿着继续条件回到模型请求。再找一次外层循环的输入来源。我们的 `for` 只演示前一条路径，尚不能接收运行期间追加的任务。

### 9. 动手实验 · 两份文件，部分成功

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

### 10. 工程设计思考

设第二项任务不依赖第一项，能否把两个读取放在同一轮？先写出预期历史。用户、含两个调用的助手消息、两条工具结果、最终回答，共五条。第二次模型请求带前四条。当前 `Call | Reply` 无法描述这样的助手消息，需要引入内容块数组，随后才能讨论哪些调用可以并行。

再考虑两个工具都用 `r1`。即使路径不同，按 ID 检索也会发生歧义。可以在派发前维护已见 ID 集合，碰到重复值就停止，避免带着含糊证据继续。用两个相同文件名、不同结果的调用检查设计，文件名无法替代调用 ID。

### 11. 本讲知识地图

```text
模型接口 → 接收历史与工具名，返回调用或回答
工具注册 → 描述可用能力，执行器独立检查参数
调度循环 → 先保存调用，再回填结果
验收断言 → 改变真值后答案变化，缺少证据时失败
```

### 12. 课后练习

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

### 13. 本讲源码阅读清单

| 教学代码 | Pi 源码入口 | 设计差异 |
| --- | --- | --- |
| `inspectVersion` | [streamAssistantResponse](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L390) | 真实实现处理流式增量与请求配置 |
| `dispatch` | [prepareToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708) | 通用参数结构、校验与前置钩子 |
| `for` 循环 | [runLoop](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L172) | 真实实现支持队列、多工具和显式继续 |
| 返回的 `history` | [AgentState](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L389) | 真实状态还维护流式消息和待执行工具等信息 |

### 14. 本讲总结

检查自己能否合上页面画出四条消息。第一条定义目标，第二条声明要做的操作，第三条带回可核查的数据，第四条使用数据给出结论。把第三条替换成错误结果，最后一条就需要说明缺失的信息。测试同时改变数据和失败方式，才能检验这条依赖关系。

### 15. 下一讲预告

如果模型 A 把调用放进消息数组，模型 B 却把参数拆成多段字符串，`run` 应该认识多少供应商字段？第 03 讲把这一变化放进模型适配层。

**阶段小结。** 现在你可以解释一个依赖版本从哪里来、经过哪些消息，以及错误如何返回。下一阶段将交换模拟供应商，并把一次性响应改成事件流。保留 `mini-pi` 目录作为对照，后续真实包实验使用各自的练习目录。

---

[上一节 · 课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一节 · 第 03 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-03)
