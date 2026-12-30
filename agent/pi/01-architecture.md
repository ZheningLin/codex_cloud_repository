# 第一阶段 · 从一次文件读取到最小 Agent

[总览](README.md) · [01 设计哲学与总体架构](#lesson-01) · [02 从零实现最小 Agent](#lesson-02)

四小时后，你将能沿着一条调用链定位 Pi 的主要模块，还能用一个不联网的程序证明工具结果确实进入了下一次模型请求。两讲都沿用同一份样例，先追踪已有系统，再动手搭建。

<a id="lesson-01"></a>
## 第 01 讲 · Pi 的设计哲学与总体架构

**用时 120 分钟**　基本原理 15 分钟，设计取舍 10 分钟，工程结构 25 分钟，任务时序 25 分钟，源码精读 20 分钟，实验与复盘 25 分钟。

### 1. 在终端按下回车以后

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

### 2. 从 LLM 到 Agent Harness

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

这条循环是最简的 **Agent Loop**。它只画了正常路径。参数错误、取消、队列中仍有新输入时，下一步可能不同。

Pi 将自己定位为 *a minimal, extensible agent harness*。这里的 **Harness** 指支撑模型持续工作的软件运行环境。假如上图只剩模型方框，谁保存上一步的文件内容？谁保证一个无效参数不会直接传给文件系统？谁告诉界面任务已结束？这些职责由运行环境中的不同组件承担。

| 工作 | 主要决策或执行方 | 能观察到的证据 |
| --- | --- | --- |
| 判断是否缺少文件内容 | 模型 | 助手消息中的 `toolCall` |
| 决定提供哪些能力 | 应用配置与扩展 | 当次请求可见的工具定义 |
| 找到匹配工具并准备参数 | Agent Core | 调用名称、参数或校验错误 |
| 读出真实数据 | 工具与操作系统 | 工具返回内容、错误和耗时 |
| 根据证据回答 | 模型 | 下一条助手消息 |
| 协调上述步骤 | 运行时和会话层 | 消息历史、轮次与会话事件 |

### 3. 极简内核具体省掉了什么

想象你要把编程助手改成报表助手。`read`、`edit` 可以换成 `query_sales`、`plot`，而“请求模型、取出工具调用、等待结果、再次请求”的流程几乎不变。把不变部分放进通用内核，是理解 Pi 分层的第一步。

**组合。** 应用将模型、初始历史、可用工具、通信函数交给 Agent。测试时可以只替换通信函数，仍运行真实的工具调度逻辑。代价是每个实现都必须遵守相同的数据和事件约定。

**扩展。** 计划模式、任务委派或团队审批规则的细节取决于应用。Pi 提供扩展接口，让上层选择如何实现。扩展在 Pi 进程中运行，安装前要审查代码。项目资源信任判断、给模型选择工具和操作系统隔离，是三种不同的控制手段。只暴露 `read` 仍可能读到进程有权访问的其他文件。详见[运行安全说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/security.md)。

**事件。** 假设一个工具执行 30 秒。界面要显示进度，日志需要耗时，测试关心完成顺序。若把三者都写进读取函数，它很快会依赖终端、日志服务和测试框架。由运行时发出事件，消费者各自处理，同一段逻辑就能供多种入口复用。代价是消费者必须弄清事件何时发生、哪些字段才是最终值。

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

#### 4.1 模型层如何隐藏差异

一家供应商把参数分为多个增量片段，另一家可能一次发回完整对象。若主循环分别解析每一种原始协议，新增供应商就会影响工具调度。`pi-ai` 提供模型描述、消息类型和统一流事件。适配器处理具体 API 的格式。不同模型仍有能力限制，例如某些模型不支持图片。统一接口让调用方知道在何处处理差异。

#### 4.2 Agent 和 Agent Loop 为什么分开

`Agent` 持有模型、工具、消息、流式状态和待处理队列，提供 `prompt()`、`continue()`、`abort()` 等操作。`runAgentLoop` 接收运行所需的上下文、配置和回调，协调一次执行。一个长寿命的 Agent 可以多次启动循环。若只想测试“收到调用后会做什么”，直接调用底层循环也可以。

#### 4.3 AgentSession 为什么还需要 SessionManager

用户可能希望展开提示模板、读取项目约定、恢复昨天的会话，甚至在上下文不足时压缩并重试。`AgentSession` 负责组织这些行为。`SessionManager` 关注记录和分支，知道该沿着哪条路径恢复历史。持久化会话可以写成 JSONL，每行一个 JSON 对象。活动分支以外的记录可以留在文件中，却不出现在当前请求里。

#### 4.4 同一个核心可以有几种界面

交互模式用 `pi-tui` 展示输入、工具进度和 Markdown。Print 适合脚本取得最终回答，JSON 模式向标准输出写事件，RPC 允许另一个进程通过 JSONL 发命令，TypeScript SDK 则在进程内直接操作会话对象。想给工具换个进度条，先看交互层。想改模型可见内容，先看请求准备逻辑。两处修改的影响范围完全不同。

### 5. 用五个概念读懂一次执行

| 概念 | 在本例中的含义 | 容易误判的地方 |
| --- | --- | --- |
| Session | 可以继续对话的会话 | 同一个会话可以容纳多次运行 |
| Run | 从 `agent_start` 到 `agent_end` 的一次底层执行 | 会话层可能因恢复或重试启动下一次执行 |
| Turn | 一次助手响应及它产生的工具调用和结果 | 一轮可请求多个工具 |
| Message | 一条用户、助手、工具结果或其他内部消息 | 助手消息中可以同时有文本和多次调用 |
| Event | 执行过程中的通知 | 多个增量事件可能只描述一条消息 |

假设屏幕上先出现 `Hello`，后出现 ` World`。两次 `message_update` 可以属于同一条消息，完成时的 `message_end` 才携带完整消息。统计回答次数时，不要把每个文本增量都算成一次回答。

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

### 10. 实验二 · 可选的真实事件观察

已安装对应版本的 Pi、配置模型并具备 `jq` 时，可以在仅有本讲样例 `package.json` 的独立练习目录执行。该步骤会把问题和可能读取的内容交给模型服务，可能计费。仅用无敏感信息的隔离环境。`--no-session` 关闭此次会话文件保存，其他开关减少扩展与项目指令干扰。

```bash
set -o pipefail
pi --mode json --no-session --no-extensions --no-skills --no-context-files \
  --tools read "请用 read 读取 package.json，告诉我 TypeScript 的声明版本。" |
jq -c 'select(.type != "message_update" and .type != "message_start") |
  [.type, .message.role, .toolName, .toolCallId, .isError, .aborted]'
```

记下 `turn_start` 的数量、工具 ID 和结束状态。若与本讲不同，先检查模型是否直接作答、重复读取或发生错误。要查看助手最终文本，可改用 `jq 'select(.type=="message_end" and .message.role=="assistant") | .message.content'` 处理原始输出。没有模型时，直接按第 7 节做纸面推演。

### 11. 课后验收与答案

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

**本讲小结。** 画出用户、会话、内核、模型、工具五条泳道，分别标出调用 ID、结果回填和停止条件。能指出最终文本以外的两份证据，就可以动手实现它们了。

[进入第 02 讲 ↓](#lesson-02)

<a id="lesson-02"></a>

## 第 02 讲 · 从零实现一个最小 Agent

**用时 120 分钟**　预测和类型设计 20 分钟，工具与模型 35 分钟，循环 25 分钟，测试与排错 30 分钟，复盘 10 分钟。

这次让模型提出正确的文件名，却让工具悄悄失效。只要程序还能凭空返回 `5.8.3`，就说明我们的测试没有把回答与证据绑在一起。最终要做出一个**换掉文件内容就会改变答案，拿掉工具结果就不能回答**的程序。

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

### 4. V4 · 用历史连接两次请求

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

### 5. V5 · 让失败可以复现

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

### 6. 对照真实内核与课后作业

| 教学代码 | Pi 源码入口 | 设计差异 |
| --- | --- | --- |
| `inspectVersion` | [streamAssistantResponse](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L390) | 真实实现处理流式增量与请求配置 |
| `dispatch` | [prepareToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708) | 通用参数结构、校验与前置钩子 |
| `for` 循环 | [runLoop](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L172) | 真实实现支持队列、多工具和显式继续 |
| 返回的 `history` | [AgentState](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L389) | 真实状态还维护流式消息和待执行工具等信息 |

**作业。** 添加读取 `tsconfig.json` 的第二次调用，同时汇报版本与编译目标。先写测试，再改脚本模型。删除第二个文件时，报告中必须保留已经确认的版本，并说明编译目标未知。

<details>
<summary>提示与验收</summary>

第一轮发 `r1` 读取依赖，第二轮先确认 `r1` 成功，再发 `r2` 读取配置，第三轮按 ID 查找两份结果再回答。请求历史长度应为 1、3、5。成功路径输出 `5.8.3` 和 `ES2022`，删除配置后不得猜测默认值。若把两次调用放入同一个助手响应，需要修改 `Model` 的返回类型与调度器，不能只改工具函数。

</details>

**阶段小结。** 现在你可以解释一个依赖版本从哪里来、经过哪些消息，以及错误如何返回。下一阶段将交换模拟供应商，并把一次性响应改成事件流。保留 `mini-pi` 目录作为对照，后续真实包实验使用各自的练习目录。

---

[上一节 · 课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一节 · 第 03 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-03)
