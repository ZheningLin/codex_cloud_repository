# 第三阶段 · 让模型、工具和用户输入协同工作

如果让运行时只记录一句“已读取文件”，你无法判断文件究竟读过没有，也无法知道模型是否收到了结果。本阶段用四个实验形成一条可以检查的证据链。

| 讲次 | 关键问题 | 动手产物 |
| --- | --- | --- |
| [05](#lesson-05) | 运行时现在在忙什么？ | 状态观察器 |
| [06](#lesson-06) | 为什么还有下一次模型请求？ | 带输入断言的两轮运行 |
| [07](#lesson-07) | 两个工具先后返回，如何保证结果没串？ | 可控制执行次序的并发测试 |
| [08](#lesson-08) | 用户改主意了，哪一步能响应？ | 队列与取消实验 |

继续使用[第二阶段的实验环境](02-models.md)。在同一目录新建下列 `.mts` 文件。示例可各自独立运行，使用 Pi v1.12.0 的真实内核、预设模型和内存工具。这样既无需登录，也可以逐条控制模型输出。这里不启动终端应用，因而不会出现应用层的 `agent_settled`。

<a id="lesson-05"></a>

## 第 05 讲 · Agent 对象与状态管理

**目标**　从事件还原状态变化，识别历史、流式草稿和待处理调用，掌握启动、继续和等待空闲的条件。

**120 分钟**　预测 10 分钟，状态模型 25 分钟，精读 30 分钟，实验 35 分钟，故障复盘 20 分钟。

### 1. 界面已经显示答案，为什么发送按钮还不能用？

模型的最后一个字已经出现在终端，但一位订阅者仍在保存运行统计。此时用户又提交一个任务。如果界面将“收到最后一个字”理解成“可以接受新任务”，就可能在活动运行尚未结束时启动第二个 `prompt()`。

这里有三个不同的时间点。最后一个文本增量到达时，完整助手消息还可能包含工具调用。`agent_end` 发出时，监听器还可能在工作。待监听器完成、内核运行清理结束，才真正进入空闲状态。

### 2. 画出 Agent 持有的数据

```mermaid
flowchart LR
    A["Agent.prompt"] --> L["运行循环"]
    L --> E["事件"]
    E --> S["processEvents 更新状态"]
    S --> O["按订阅顺序等待监听器"]
    O --> L
    O -->|末个事件处理完| F["finishRun 清理并释放等待者"]
```

把 [AgentState](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L389-L429) 分成四组，理解每一组的寿命。

| 数据 | 典型内容 | 什么时候读 |
| --- | --- | --- |
| 运行配置 | `model`、`thinkingLevel`、`tools` | 需要确认下一轮使用哪种模型和工具时 |
| 对话记录 | `messages`、由系统消息重建的 `systemPrompt` | 要知道已完成的对话包含哪些信息时 |
| 正在处理的内容 | `streamingMessage`、`pendingToolCalls` | 刷新流式预览或显示执行进度时 |
| 运行标志 | `isStreaming`、`errorMessage` | 决定能否重新启动以及显示运行错误时 |

`AgentMessage` 包含模型消息，也允许应用通过类型扩展声明自定义消息。某些消息只服务于本地界面。如果直接把任意本地记录交给模型服务，可能无法编码。第 03 讲中的模型层只接受兼容消息，运行时通过 `convertToLlm` 完成这个边界上的转换。

### 3. 源码精读 · 状态先变，观察者后读

沿 [processEvents](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L581-L628) 对照以下四件事。

1. `message_start` 和 `message_update` 更新临时消息。每个增量都写入完整历史会重复计入同一句话。
2. `message_end` 清空临时消息，将完成的消息放进 `messages`。此时读取最近历史项即可获得完整结果。
3. `tool_execution_start` 增加待处理 ID，`tool_execution_end` 删除 ID。集合为空只能说明当前没有待处理调用，后续模型请求仍可能产生新的调用。
4. 状态更新后，框架逐个 `await` 监听器。慢监听器会推迟后续流程。回调里如果等待同一 Agent 的 `waitForIdle()`，就会形成相互等待。

再读 [prompt 与 continue](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L384-L425)。`prompt` 添加输入，`continue` 尝试从当前记录继续。没有可用历史，或最后一条已经是助手消息且没有新排队内容时，调用 `continue()` 会失败。`abort()` 通过信号请求停止，后续可以从回调外等待 `waitForIdle()`。

### 4. 实验 · 捕捉结束事件里的最后一刻

新建 `05-state.mts`。运行前写下你期望得到的最后两行布尔值。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import { createModels, fauxProvider, fauxAssistantMessage } from "@earendil-works/pi-ai"

const f = fauxProvider()
const models = createModels()
models.setProvider(f.provider)
f.setResponses([fauxAssistantMessage("只读检查完成")])
const agent = new Agent({
  initialState: { model: f.getModel() },
  streamFn: (m, c, o) => models.streamSimple(m, c, o)
})

let endBusy: boolean | undefined
const off = agent.subscribe(e => {
  const s = agent.state
  if (e.type === "message_end") {
    assert.equal(s.messages.at(-1)?.role, e.message.role)
    console.log(e.type, e.message.role, s.messages.length)
  }
  if (e.type === "agent_end") {
    endBusy = s.isStreaming
    console.log("监听器内", endBusy)
  }
})
await agent.prompt("检查项目")
await agent.waitForIdle()
off()
console.log("清理完毕", agent.state.isStreaming)
assert.equal(endBusy, true)
assert.equal(agent.state.isStreaming, false)
assert.equal(agent.state.pendingToolCalls.size, 0)
await assert.rejects(agent.continue(), /assistant/)
```

执行 `node 05-state.mts`。保留 `true → false` 这对观测。记录状态时优先保存布尔值、计数等当时的值。若每次都把 `agent.state` 引用存入数组，稍后读取可能看见同一对象的最新状态。

**故障注入**　把订阅回调改成 `async`，在 `agent_end` 分支增加一次 100 毫秒等待。用计时器分别测量收到事件和 `prompt()` 返回的时间。接着删除等待，比较两次。真实应用中应将耗时的非关键统计交给独立处理流程，并明确失败时如何补偿。

<details>
<summary>自测 · 什么时候可以重开任务？</summary>

收到 `agent_end` 可以记录底层运行的事件边界。若要确保所有被等待的监听器都结束，应在回调外等待当前 `prompt()` 或 `waitForIdle()`。若操作的是上层会话，须另行考虑自动恢复。对照 [官方异步订阅测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent.test.ts#L362-L434) 和 [finishRun](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L566-L580)。

验收时，再在事件表中加一列“上次完成消息的角色”。解释为何 UI 草稿和历史记录不应重复显示。能读懂状态后，再进入第 06 讲追踪是谁发出了这些事件。

</details>

<a id="lesson-06"></a>

## 第 06 讲 · Agent Loop 的内外两层循环

**目标**　从真实代码解释一条用户输入如何引发两次模型请求，能说明循环继续、停止及异常退出的依据。

**120 分钟**　画时序 15 分钟，读代码 35 分钟，实验 40 分钟，修改停止条件与复盘 30 分钟。

### 1. 用四个问题读一份长函数

用户问“项目声明的 TypeScript 版本是多少？”第一次模型响应请求读取 `package.json`，第二次才返回 `5.8.3`。如果删除第二次请求，用户拿到的就可能只有一条工具记录。如果第二次请求没有包含结果，又可能反复读取同一个文件。

带着四个问题打开 [agent-loop.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L111-L330)。

| 问题 | 从哪里看 | 观察点 |
| --- | --- | --- |
| 谁启动第一轮？ | `runAgentLoop` | 合并输入并发送 `agent_start`、`turn_start` |
| 每次请求读取什么？ | `streamAssistantResponse` | 处理当前上下文，转换为模型消息并消费流 |
| 结果在哪里留下来？ | `currentContext.messages`、`newMessages` | 前者供循环继续使用，后者记录本次运行新增内容 |
| 为什么还有下一轮？ | `hasMoreToolCalls`、`pendingMessages`、`explicitContinuation` | 工具、用户输入或显式策略都能改变后续动作 |

低层的 `agentLoop`、`agentLoopContinue` 返回可遍历的事件流，`runAgentLoop`、`runAgentLoopContinue` 接收事件处理函数并返回 Promise。带状态的 [Agent 包装层](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L446-L473) 使用后者更新自身。继续已有对话时要留意输入是否已经在历史中，重复追加同一条用户消息会制造两份请求依据。

### 2. 内层处理当前工作，外层检查是否还有新工作

```mermaid
flowchart TD
    A["开始并取出可用 steering"] --> B["准备本轮输入"]
    B --> C["请求模型"]
    C --> D{"错误或取消？"}
    D -->|是| X["调用可选的 finishTurn，忽略其继续决定"]
    X --> Y["发出 turn_end，工具结果为空"]
    Y --> Z["发出 agent_end 并结束底层运行"]
    D -->|否| E["检查工具调用并记录结果"]
    E --> F["finishTurn 与 turn_end"]
    F --> G{"明确要求结束？"}
    G -->|是| Z
    G -->|否| H{"要继续处理工具结果或 steering？"}
    H -->|是| B
    H -->|否| I{"有 follow-up 或未满足的继续要求？"}
    I -->|是| B
    I -->|否| Z
```

图中省略了准备下一轮时的第二次队列检查。把源码拆成四个阅读区间会更容易理解。

**① 准备下一轮。** [第 184–226 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L184-L226) 在开始时读取 steering。如果存在上一轮，就给 `prepareNextTurn` 机会替换上下文、模型或思考级别。准备可能很慢，因此之前没有取到待发消息时，准备后还会再看一次队列。

**② 让模型回答。** [第 228–265 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L228-L265) 在待发消息进入记录后运行 `prepareRequest`，再调用 `streamAssistantResponse`。返回的助手消息若以 `error` 或 `aborted` 结束，内核仍会调用可选的 `finishTurn`，但不使用其返回的决定。接着发出带空工具结果的 `turn_end`，再发出 `agent_end` 并退出，不继续执行其中的操作。

**③ 处理调用。** [第 267–287 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L267-L287) 从消息里找 `toolCall`。如果响应以 `length` 结束，Pi 为被截断的调用产生错误结果，避免拿半份参数执行。正常批次交给执行器，结果写入当前上下文和本次新增消息。

**④ 决定是否继续。** [第 289–329 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L289-L329) 先询问 `finishTurn`，再发 `turn_end`。显式 `end` 能结束运行。否则还有工具结果需要处理或用户排队调整方向时，进入下一轮。内层即将停止时再检查 follow-up。如果仍无自然产生的请求，而 `finishTurn` 又明确要求继续，则发起一次只基于当前上下文的后续轮次。已有自然请求就不用再为相同意图多发一次。

### 3. 实验 · 让第二次请求证明它真的拿到了数据

新建 `06-loop.mts`。内存工具只允许一个路径。第二个模拟响应从实际输入中解析版本，故意不把正确答案写死在助手回复里。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import { obj, str } from "@earendil-works/pi-schema"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall
} from "@earendil-works/pi-ai"

const f = fauxProvider()
const models = createModels()
models.setProvider(f.provider)
f.setResponses([
  fauxAssistantMessage(fauxToolCall("read", { path: "package.json" },
    { id: "read-1" }), { stopReason: "toolUse" }),
  ctx => {
    const r = ctx.messages.find(m => m.role === "toolResult")
    assert.ok(r?.role === "toolResult" && !r.isError)
    assert.equal(r.toolCallId, "read-1")
    const text = r.content[0]
    assert.ok(text?.type === "text")
    return fauxAssistantMessage(JSON.parse(text.text).dependencies.typescript)
  }
])

let reads = 0
const agent = new Agent({
  initialState: {
    model: f.getModel(),
    tools: [{
      name: "read", label: "读取样本", description: "查询项目清单",
      parameters: obj({ path: str() }),
      async execute(id, args) {
        assert.equal(args.path, "package.json")
        reads++
        const text = JSON.stringify({ dependencies: { typescript: "5.8.3" } })
        return { content: [{ type: "text", text }], details: { id } }
      }
    }]
  },
  streamFn: (m, c, o) => models.streamSimple(m, c, o)
})
const turns: number[] = []
agent.subscribe(e => {
  if (e.type === "turn_end") turns.push(e.toolResults.length)
})
await agent.prompt("读取 package.json，报告 TypeScript 声明值")
const last = agent.state.messages.at(-1)
assert.ok(last?.role === "assistant" && last.stopReason === "stop")
assert.deepEqual(last.content, [{ type: "text", text: "5.8.3" }])
assert.equal(reads, 1)
assert.equal(f.state.callCount, 2)
assert.deepEqual(turns, [1, 0])
console.log("每轮工具结果数", turns)
```

运行 `node 06-loop.mts`。看到 `[1, 0]` 时先不要翻页。分别指出哪条断言证明了函数运行、调用 ID 匹配、模型有机会读取结果和最终输出正确。检查 `stopReason` 很重要，模拟回调中的异常可能被模型层转成错误消息。

### 4. 破坏实验与验收

| 修改 | 先预测 |
| --- | --- |
| 将内存文件中的声明值改成 `5.9.0`，保持最后的断言不变 | 哪个条件先失败？ |
| 仅把首个 `stopReason` 改成 `length` | `reads` 和首轮错误结果如何变化？ |
| 加入 `finishTurn: async () => ({ action: "end" as const })` 作为 Agent 构造参数 | 是否还有第二次请求？最后一条消息是什么角色？ |

<details>
<summary>参考答案</summary>

第一种改动会让最终内容断言失败，因为第二次响应读的确实是新版本值。第二种改动会让 `reads` 保持 0，首轮结果带有错误标记，后续脚本要求成功输入，因而最后的正常停止断言不能通过。第三种改动会在首轮结果处理后结束，最后一条是 `toolResult`，只消耗了一份脚本。可以把计数和消息角色打印在最终断言前验证。

再对照 [官方继续策略测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1340-L1470)，看显式继续与工具结果如何共用下一次请求。验收要求能在自己的时序图上标出上面三个实验分别在哪一步偏离基线。

</details>

工具结果可以驱动再次请求。下一讲把一个调用增加到两个，观察“先做完”和“先进入历史”为什么可能不同。
<a id="lesson-07"></a>

## 第 07 讲 · 工具的注册、验证与并发

**目标**　沿工具 ID 还原一次分发，解释串行选择条件，用确定性测试区分完成顺序和历史顺序。

**120 分钟**　数据契约 20 分钟，源码精读 30 分钟，并发实验 40 分钟，错误实验与验收 30 分钟。

### 1. 读取两个文件，只需要一个工具

现在用户同时想知道 TypeScript 的声明版本和编译目标。模型可以在一条消息里产生两个调用，A 读取 `package.json`，B 读取 `tsconfig.json`。两个调用都叫 `read`，只按工具名查找结果会出现覆盖。调用 ID 才能把参数、进度和结果关联起来。

先把 [AgentTool 接口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L485-L519) 拆成两部分。

| 供谁使用 | 关键字段 | 以读取工具为例 |
| --- | --- | --- |
| 模型 | `name`、`description`、`parameters` | 工具名、用途与必填参数 `path` |
| 本地运行时 | `execute`、`executionMode`、`prepareArguments` | 具体函数、调度方式和兼容参数转换 |

把实现对象加入 `initialState.tools` 即可注册。运行期间可以重新给 `agent.state.tools` 赋值。[declareToolChanges](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L342-L388) 比较当前工具集与历史中声明的工具，必要时生成系统消息通知模型。调试时，将“当前工具列表”和“本次请求中模型能看到的声明”分别取证。历史里出现过某个工具，不保证后续每一轮它都还在。

### 2. 一个工具调用要经过哪些关卡

```mermaid
flowchart LR
    A["按名称查找"] --> B["兼容转换和 Schema 验证"]
    B --> C["beforeToolCall"]
    C -->|放行| D["execute"]
    C -->|拦截| E["错误结果"]
    D --> F["afterToolCall"]
    F --> G["完成事件与结果消息"]
    E --> G
```

沿 [prepareToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L779) 找取消、找不到工具、校验失败和显式拦截四条路径。这些路径可以产生错误结果而不进入 `execute`。前置钩子接收已校验的参数；若钩子自己更改了字段，框架不会自动再校验一次，所以修改者要维护相同约束。对照 [官方参数修改测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L581-L641)。

进入 [executePreparedToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L860) 后，`execute` 取得调用 ID、参数、取消信号和进度回调。处理函数可以抛异常，也可以返回带 `isError: true` 的结果。只返回一段写着“失败”的文字，运行时无法可靠地据此识别错误。

[工具返回结构](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L431-L455) 的 `content` 给模型使用，`details` 适合 UI 和记录。`structuredContent` 可给程序化调用者使用。要让模型知道读取结果，请把关键内容放在 `content` 中。`onUpdate` 是进度通道，接收者不能把每次进度都当作一次完成消息。

### 3. 同时执行是否意味着乱序写入？

[调度入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L518-L533) 会检查全局 `toolExecution` 和本批各工具的 `executionMode`。只要全局要求串行，或其中一个目标工具要求串行，整批就顺序执行。裸 `Agent` 默认并行，具体应用可以覆盖它。

读 [并行执行路径](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L592-L659) 时，在纸上列三行。第一行是请求顺序，第二行是 `tool_execution_end` 的到达顺序，第三行是 `toolResult` 消息顺序。准备工作依次进行，可执行调用再并发启动。完成事件跟随完成时刻，`Promise.all` 的结果数组保留提交顺序，框架按此顺序产生结果消息。

### 4. 实验 · 让 B 确定地先完成

新建 `07-parallel.mts`。A 等待一把由 B 完成事件释放的锁。这个设计保证先后关系，不需要猜测两次磁盘读取谁更快。另设超时避免调度条件错误时一直等待。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import { obj, str } from "@earendil-works/pi-schema"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall
} from "@earendil-works/pi-ai"

const f = fauxProvider()
const models = createModels()
models.setProvider(f.provider)
f.setResponses([
  fauxAssistantMessage([
    fauxToolCall("read", { path: "package.json" }, { id: "A" }),
    fauxToolCall("read", { path: "tsconfig.json" }, { id: "B" })
  ], { stopReason: "toolUse" }),
  fauxAssistantMessage("读取结束")
])
const samples = new Map([
  ["package.json", '{"dependencies":{"typescript":"5.8.3"}}'],
  ["tsconfig.json", '{"compilerOptions":{"target":"ES2022"}}']
])
const gate = Promise.withResolvers<void>()
const finished: string[] = []
const agent = new Agent({
  toolExecution: "parallel",
  initialState: {
    model: f.getModel(),
    tools: [{
      name: "read", label: "读取", description: "读取两份内存样本",
      parameters: obj({ path: str() }),
      async execute(id, args, signal, onUpdate) {
        signal?.throwIfAborted()
        const text = samples.get(args.path)
        if (!text) throw new Error("样本不存在")
        onUpdate?.({ content: [{ type: "text", text: "正在读取" }], details: {} })
        if (id === "A") await gate.promise
        return { content: [{ type: "text", text }], details: { id } }
      }
    }]
  },
  streamFn: (m, c, o) => models.streamSimple(m, c, o)
})
agent.subscribe(e => {
  if (e.type === "tool_execution_end") {
    finished.push(e.toolCallId)
    if (e.toolCallId === "B") gate.resolve()
  }
})
const timer = setTimeout(() => gate.reject(new Error("B 未完成")), 3000)
try {
  await agent.prompt("检查版本和编译目标")
} finally {
  clearTimeout(timer)
}
const history = agent.state.messages.filter(m => m.role === "toolResult")
assert.deepEqual(finished, ["B", "A"])
assert.deepEqual(history.map(r => r.toolCallId), ["A", "B"])
assert.ok(history.every(r => !r.isError))
assert.deepEqual(history.map(r => r.content[0]), [...samples.values()].map(
  text => ({ type: "text", text })
))
console.log("完成", finished, "历史", history.map(r => r.toolCallId))
```

运行 `node 07-parallel.mts`。再把 `toolExecution` 改为 `"sequential"`，**同时删除 A 等待 gate 的那一行**，预期完成顺序改为 A、B。否则 A 必须等待尚未调度的 B，测试只能由超时打破僵局。这也解释了为什么真实任务应把依赖关系表达给调度器，避免在同批工具内部互相等待。

### 5. 故障实验 · 事件不等于副作用

把 B 的参数改成 `{}`，在 `execute` 入口记录实际进入的 ID。观察 B 的 `tool_execution_start`、`tool_execution_end` 和错误标志，并比较实际执行清单。实验原有的“全部成功”断言应当失败。思考为什么 B 仍然能够释放 gate。

<details>
<summary>参考答案与验收</summary>

开始事件在准备阶段前就发出。参数校验失败会生成带调用 ID 的错误结果和结束事件，因此 B 可以触发监听器，但 B 的函数体没有运行。结束事件包含 `isError`，实际运行过函数时还可观察 `durationMs`。确认真实写入时仍需检查文件或其他业务状态。

验收标准是用相同案例画出并行、串行、B 参数非法三种时间线，并为每条结果标注调用 ID 与内容。对照 [官方并行顺序测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L721-L814)。当一项操作写入文件、另一项依赖最新内容时，应将依赖安排成明确的先后步骤。

</details>

现在加入人的干预。如果 B 正在执行，用户说“改成只报告版本”，这个指令会让 B 消失吗？

<a id="lesson-08"></a>

## 第 08 讲 · Steering、Follow-up 与中断

**目标**　能根据用户意图选择插入消息、追加任务或请求取消。能通过下一次请求的输入验证实际生效时机。

**120 分钟**　情境判断 15 分钟，读队列 20 分钟，消息实验 35 分钟，取消实验 30 分钟，复盘与验收 20 分钟。

### 1. 三句话对应三种操作

假设助手正在读两份文件。先判断哪句话需要立即制止副作用，哪句话只影响下一次回答。

| 用户说 | 应用可调用的裸 Agent 接口 | 实际语义 |
| --- | --- | --- |
| “把报告改成一行。” | `steer(message)` | 放入调整方向的队列，等下一次允许取消息时注入 |
| “完成后再补一份升级清单。” | `followUp(message)` | 在当前工作本可停止的时点取出后续任务 |
| “停下来。” | `abort()` | 将当前运行的取消信号置为已取消，处理者需要配合 |

Steering 无法撤回已经提交给模型的输入，也不保证跳过当前批次中尚未结束的调用。若业务要求写入前必须获得确认，应在执行边界实施检查，不能把用户可能来得及发送调整消息当成授权机制。

### 2. 源码精读 · 入队、选择和消费是三件事

1. [PendingMessageQueue](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L151-L182) 用 `enqueue` 写入，`peek` 只查看，`drain` 才消耗选中的消息。`one-at-a-time` 每次取一条，`all` 一次取出该队列当前的所有消息。两条队列独立配置，裸 Agent 默认都逐条取。
2. [Agent 的队列方法](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L312-L365) 允许查看和清空。`peekQueuedMessages` 优先返回可取的 steering，不能凭一次查看结果推断另一个队列为空。
3. [主循环](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L295-L329) 在普通轮次结束后检查 steering，待内层即将停止时检查 follow-up。若调整消息在 `prepareNextTurn` 的漫长准备期间到达，先前没有等候输入时还有一次补取机会。测试可看 [准备期间的消息](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1703)。
4. [取消入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L349-L366) 使用本次运行自己的 `AbortController`。`abort()` 本身不等待工具退出，也不会调用 `clearAllQueues()`。队列清理和“是否将草稿交还用户”属于另外的决策。

### 3. 实验 · 精确定位队列生效的请求

新建 `08-queue.mts`。两条追加消息在同一个工具开始事件中入队。为了检验优先级，先放入 follow-up。把每次模型实际收到的用户消息记下来，忽略历史里其他角色。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import { obj } from "@earendil-works/pi-schema"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall, type UserMessage
} from "@earendil-works/pi-ai"

const f = fauxProvider()
const models = createModels()
models.setProvider(f.provider)
const user = (content: string): UserMessage =>
  ({ role: "user", content, timestamp: Date.now() })
const seen: string[][] = []
f.setResponses([
  fauxAssistantMessage(fauxToolCall("read", {}), { stopReason: "toolUse" }),
  fauxAssistantMessage("5.8.3"),
  fauxAssistantMessage("升级清单已生成")
])
const agent = new Agent({
  initialState: {
    model: f.getModel(),
    tools: [{
      name: "read", label: "查版本", description: "读取预设版本",
      parameters: obj({}),
      async execute() {
        return { content: [{ type: "text", text: "5.8.3" }], details: {} }
      }
    }]
  },
  streamFn: (m, c, o) => {
    seen.push(c.messages.flatMap(item => {
      if (item.role !== "user") return []
      if (typeof item.content === "string") return [item.content]
      return item.content.flatMap(b => b.type === "text" ? [b.text] : [])
    }))
    return models.streamSimple(m, c, o)
  }
})
agent.subscribe(e => {
  if (e.type !== "tool_execution_start") return
  agent.followUp(user("补清单"))
  agent.steer(user("只写一行"))
})
await agent.prompt("查版本")
assert.deepEqual(seen, [
  ["查版本"],
  ["查版本", "只写一行"],
  ["查版本", "只写一行", "补清单"]
])
assert.equal(agent.hasQueuedMessages(), false)
console.log(seen)
```

运行 `node 08-queue.mts`。模型第二次请求同时具有工具结果和“只写一行”的新指令。第三次才接到“补清单”。把两次入队调用交换，确认请求顺序不变。再把两条都改成 `steer`，同时设置 `steeringMode: "all"`，预测请求总数和模拟响应剩余数量。

### 4. 实验 · 取消一项尚未提交的写入

新建 `08-abort.mts`。本实验只修改内存计数器，故意在“准备”和“提交”之间安排一个可以观察的暂停点。使用 Promise 通知外层，避免在测试中猜测任务启动耗时。

```ts
import assert from "node:assert/strict"
import { setTimeout as sleep } from "node:timers/promises"
import { Agent } from "@earendil-works/pi-agent-core"
import { obj } from "@earendil-works/pi-schema"
import { createModels, fauxProvider, fauxAssistantMessage, fauxToolCall } from "@earendil-works/pi-ai"

const f = fauxProvider()
const models = createModels()
models.setProvider(f.provider)
f.setResponses([
  fauxAssistantMessage(fauxToolCall("save", {}, { id: "write-1" }),
    { stopReason: "toolUse" })
])
const ready = Promise.withResolvers<void>()
let writes = 0
const agent = new Agent({
  initialState: {
    model: f.getModel(),
    tools: [{
      name: "save", label: "模拟保存", description: "提交记录",
      parameters: obj({}),
      async execute(id, args, signal) {
        ready.resolve()
        await sleep(5000, undefined, { signal })
        signal?.throwIfAborted()
        writes++
        return { content: [{ type: "text", text: "已保存" }], details: {} }
      }
    }]
  },
  streamFn: (m, c, o) => models.streamSimple(m, c, o)
})
const running = agent.prompt("保存检查结果")
await Promise.race([ready.promise, running.then(() => {
  throw new Error("未进入工具")
})])
agent.abort()
await running
await agent.waitForIdle()
assert.equal(writes, 0)
assert.equal(agent.state.isStreaming, false)
assert.equal(agent.state.pendingToolCalls.size, 0)
const record = agent.state.messages.find(m => m.role === "toolResult")
assert.ok(record?.role === "toolResult" && record.toolCallId === "write-1" && record.isError)
f.setResponses([fauxAssistantMessage("仍可运行")])
await agent.prompt("检查状态")
const last = agent.state.messages.at(-1)
assert.ok(last?.role === "assistant" && last.stopReason === "stop")
console.log("未提交写入，保留错误结果，下次运行成功")
```

运行 `node 08-abort.mts`。把 `writes++` 移到 `ready.resolve()` 前再运行。计数应当变成 1，即使外层随后取消也无法回到 0。这个变化表明取消只影响后续处理，要撤销已提交的修改，需要工具自己支持事务或补偿。真实系统还可能在提交成功、响应丢失的窗口遇到未知结果，重试前先核对外部状态。

### 5. 本阶段验收与思考题

1. 一次 `tool_execution_start` 后立刻看到结束事件，如何判断工具函数体是否真的执行过？
2. 同一轮发出 A、B 两项工具调用，A 结束时用户发了一条 steering。B 会跳过吗？
3. 如果在订阅者中调用 `abort()`，能否紧接着在同一回调中等待 `waitForIdle()`？
4. 若取消发生在串行批次的第一项执行期间，剩余调用是否可以直接从历史删掉？

<details>
<summary>参考答案与交付物</summary>

第一题查看函数计数或真实外部副作用，结合错误和持续时间字段。第二题中的 steering 只改变后续输入，当前批次仍会处理 B。第三题会形成等待环，取消请求可以发出，但等待空闲要放到回调外。第四题应当为已经声明的调用留下配对结果。阅读 [串行与并行取消测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1003-L1068)，观察未执行项如何获得错误结果。

交付一份按 `run → turn → toolCallId` 分组的运行记录。分别展示正常、并发乱序、结果截断、用户改变方向、主动取消五条路径。对每条路径标注实际调用次数、最后消息角色、是否存在未配对调用、能否继续提交下一次任务。只展示最终答案不足以判断这些状态。

</details>

下一阶段会把视角从内存中的 Agent 扩大到完整应用。重新启动进程后，哪些记录应当恢复？哪些工具需要重新装配？应当用什么信息构造下一次模型请求？

---

[上一节 · 第 04 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-04) · [总览](README.md) · [下一节 · 第 09 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-09)
