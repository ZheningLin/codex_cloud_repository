# 第六阶段 · 让执行过程可见，交付 Mini Pi

[总览](README.md) · [15 终端交互](#lesson-15) · [16 毕业项目](#lesson-16)

工具刚刚读完文件，界面却还在转圈。用户按下取消，屏幕已经显示停止，下一秒又冒出一行回答。最后两讲从这两个故障出发，检查事件、状态、渲染和任务生命周期之间的约定。

<a id="lesson-15"></a>

## 第 15 讲 · pi-tui 如何在终端展示正在运行的 Agent

**目标**　能解释一次增量如何变成终端的几行文字，写一个可复用的状态组件，并保证按键取消后界面与任务同步收尾。

**120 分钟**　现场推演 15 分钟，源码走读 30 分钟，组件实验 35 分钟，键盘与取消 25 分钟，回归检查 15 分钟。

### 1. 两个速度不同的系统

想象模型在 100 毫秒里送来四段文字，同时 `read` 返回一次工具状态。逐条 `console.log` 会留下多个不完整答案。若每次清屏重画，一个两百行的会话也要随每个字重写。更合理的做法是分别处理两件事。

1. 每个事件按顺序更新状态。操作记录不能为了让画面流畅而被丢弃。
2. 请求绘制最新状态。若同一帧之前又来了更新，只需要让屏幕显示足够新的那一份。

```mermaid
flowchart LR
    S[会话事件] --> V[消息内容与工具状态]
    V --> Q[requestRender]
    Q --> R[按终端宽度产生行数组]
    R --> D[比较前后两帧]
    D --> O[终端控制序列和文本]
    K[键盘输入] --> F[输入监听器与焦点组件]
    F -->|提交或取消| S
```

这里的两个“增量”也需要分开。模型的 `text_delta` 是内容增量。终端差量是前后两帧的显示差异。一个换行可能让后续几十行移动。反过来，收到十个增量也可能只需要重画一行。

### 2. 从真实源码沿数据流走一遍

| 阅读位置 | 先找什么 | 带走的结论 |
| --- | --- | --- |
| [交互模式订阅会话](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3660) | `session.subscribe` | 应用层解释事件含义，UI 库无需理解模型协议 |
| [更新流式组件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3790-L3812) | `updateContent`、`pendingTools` | 按工具 ID 管理组件，避免为同一调用反复建卡片 |
| [Component 接口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L131-L158) | `render(width)`、`invalidate()` | 输入列宽，返回只读字符串行数组，调用者不得修改缓存行 |
| [请求一帧](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1404-L1441) | `renderRequested` 与 `process.nextTick` | 普通请求能合并，强制请求会重置渲染状态 |
| [主屏差量计算](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-main-screen.ts#L451-L500) | `firstChanged`、`lastChanged` | 比较行，处理删除、光标移动和图片等特殊情况 |
| [Markdown 组件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/components/markdown.ts#L404) | 构造函数、缓存、`render` | 语法、主题与宽度共同影响最终布局 |

**用纸算一次。** 旧帧是 `["任务", "读取中", "等待回答"]`，新帧是 `["任务", "已读取", "版本 5.8.3"]`。从 0 开始数，第一个变化位置是 1，最后一个是 2。若第三帧只剩 `["任务", "已取消"]`，第二行要更新，末行还要擦掉。只循环到新帧长度会留下“版本 5.8.3”的残影。真实实现还要考虑视口、滚动和整帧重绘。

**宽度为什么不能用字符串长度？** `工具` 在 JS 里长度为 2，常见终端占 4 列。颜色指令又是另一极端，字符串包含控制字符，屏幕上却不占列。比如 ANSI 的 `ESC[31m` 改为红色，`ESC[0m` 恢复样式。按字节截断还可能拆断一个字符或控制序列。使用库的 [visibleWidth](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/utils.ts#L329) 和 [truncateToWidth](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/utils.ts#L1270) 处理这些边界。

### 3. 先做可以在 CI 里检查的组件

新建独立目录。首次安装需要网络。本阶段使用 Node.js 22.19+，后续实验无须模型账号。

```bash
mkdir final-lab
cd final-lab
npm init -y
npm install --ignore-scripts --save-exact @earendil-works/pi-tui@1.12.0
```

保存为 `panel.mts`。本课定义一个**教学事件**接口，便于同一个组件接收模拟数据或第 16 讲的原型。它与 Pi SDK 原始事件字段不同。真实接入时，可将工具开始和结束事件投影到以 `toolCallId` 为键的状态表。示例只显示一个工具。

```ts
import { truncateToWidth, type Component } from "@earendil-works/pi-tui"

export type Notice =
  | { kind: "status"; value: string }
  | { kind: "delta"; value: string }
  | { kind: "final"; value: string }

export class Panel implements Component {
  status = "等待"
  answer = ""

  accept(e: Notice) {
    if (e.kind === "status") this.status = e.value
    if (e.kind === "delta") this.answer += e.value
    if (e.kind === "final") this.answer = e.value
  }

  invalidate() {} // 没有缓存，无需手动清空
  render(width: number) {
    return [this.status, this.answer].map(line =>
      truncateToWidth(line, width, "…"))
  }
}
```

这里故意让 `final` 替换已拼接文本。试想流中间有一段展示更新被跳过，完整消息仍能修正预览。如果直接把最终文本再追加一次，用户会看到两个相同的回答。示例只接收受控的单行测试字符串。真实工具输出需要先处理控制字符、多行、折行与样式范围。

保存为 `panel.test.mts`，运行 `node --test panel.test.mts`。

```ts
import test from "node:test"
import assert from "node:assert/strict"
import { visibleWidth } from "@earendil-works/pi-tui"
import { Panel } from "./panel.mts"

test("完整消息校正预览，窄屏不破坏原始内容", () => {
  const panel = new Panel()
  panel.accept({ kind: "status", value: "工具返回" })
  panel.accept({ kind: "delta", value: "版本 5" })
  panel.accept({ kind: "final", value: "版本 5.8.3" })
  assert.equal(visibleWidth("工具"), 4)
  for (const row of panel.render(6)) assert.ok(visibleWidth(row) <= 6)
  assert.deepEqual(panel.render(40), ["工具返回", "版本 5.8.3"])
})
```

**动手改错。** 把 `truncateToWidth(line, width, "…")` 临时替换为 `line.slice(0, width)`。当第一行有四个汉字、宽度为六列时，字符串仍按四个字符返回，却占八列。测试应失败。还原后再次运行。

### 4. 把组件接到真实终端

保存为 `screen.mts`。在支持交互输入的终端运行 `node screen.mts`，等待自动收尾，再重新执行，趁“读取中”时按 Ctrl+C。用 `TuiMainScreen` 保留滚动历史。需要应用控制整个滚动视口时，可以研究 [TuiAltScreen](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-alt-screen.ts)。

```ts
import { setTimeout as pause } from "node:timers/promises"
import { ProcessTerminal, TuiMainScreen, matchesKey } from "@earendil-works/pi-tui"
import { Panel } from "./panel.mts"

if (!process.stdin.isTTY || !process.stdout.isTTY) throw Error("请在交互终端运行")
const ui = new TuiMainScreen(new ProcessTerminal())
const panel = new Panel()
const control = new AbortController()
ui.addChild(panel)
ui.addInputListener(data => {
  if (matchesKey(data, "ctrl+c")) {
    control.abort()
    return { consume: true }
  }
})
ui.start()
try {
  panel.accept({ kind: "status", value: "读取中，Ctrl+C 取消" })
  ui.requestRender()
  await pause(1500, undefined, { signal: control.signal })
  panel.accept({ kind: "status", value: "已读取" })
  for (const value of ["版本 ", "5.", "8.", "3"]) {
    panel.accept({ kind: "delta", value })
    ui.requestRender()
    await pause(250, undefined, { signal: control.signal })
  }
  panel.accept({ kind: "status", value: "完成" })
} catch (error) {
  if (!control.signal.aborted) throw error
  panel.accept({ kind: "status", value: "已取消" })
} finally {
  ui.requestRender()
  await pause(120)
  ui.stop()
}
```

**为什么 Ctrl+C 要专门处理？** 在终端原始输入模式中，按键可能作为数据交给程序。输入监听器可以先消费全局快捷键，其他输入再交给焦点组件。这里将取消传给正在等待的定时器。若只改面板文字，任务仍在运行，下一次更新会把“取消”覆盖掉。末尾的短等待便于演示最后一帧，不是可靠的工作完成信号。要接入真实会话，应调用会话的取消能力并观察结束事件。

**扩展练习。** 在 [官方组件示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/README.md) 查找 `Editor` 和 `setFocus`。给面板加一个输入框，在 `onSubmit` 里提交任务。假设要显示 Markdown，试着在代码围栏尚未闭合时先展示预览，最终用完整消息重新渲染。对照 [虚拟终端测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/test/tui-render.test.ts)，描述如何观察缩窄窗口再恢复时的显示。

<details>
<summary>回归检查与答案</summary>

- 两个并行工具先后结束，只有一个状态字符串会丢什么？会丢失仍在执行的调用，应按 ID 保留每项状态。
- 一次输入收到 100 次增量，是否要写终端 100 次？每份增量都要正确进入状态，屏幕可以合并绘制。
- 如何证明取消生效？除了界面文字，还要确认任务没有发出后续成功结果，且程序退出后终端正常回显。
- 一份完整消息来了两次，内容应相同。增量重复出现却可能导致内容重复，必要时应通过序号或完整快照纠正。

</details>

**本讲小结。** UI 消费任务状态，任务不依赖屏幕刷新。下一讲用相同的 `Panel` 接收真正来自教学循环的事件。

[进入第 16 讲 ↓](#lesson-16)

<a id="lesson-16"></a>

## 第 16 讲 · 毕业项目，交付一个能解释答案的 Mini Pi

**用时 120 分钟**　明确接口 15 分钟，搭建运行时 40 分钟，检查恢复与界面 25 分钟，故障注入 25 分钟，答辩 15 分钟。已经完成前面实验的同学可以直接复用组件。扩展挑战另计。

### 1. 给自己提一个能被证伪的需求

> 读取项目声明的 TypeScript 版本。若读取被拒绝，应当解释原因。无论任务怎样结束，界面都不能把猜测或半截文本当成已验证的结论。重新打开已完成的报告时，不能再执行任何工具。

先用离线模型和虚拟文件验证运行机制。把同一个样例的声明从 `5.8.3` 改为 `^6.0.0`，输出应当跟着变。断开结果回填必须导致失败。能通过这两个反例，才有理由换接真实模型。

本讲先从零装配一条可运行的教学路径。只实现只读任务、串行单工具、文本增量、可替换策略、有限轮次、摘要与已完成运行的快照。**没有模仿完整 Pi 协议**。真正的模型适配、并行调度和树形会话已在第 03–12 讲单独验证，在本讲最后给出替换顺序。用以下模块划分职责，避免每次扩展都修改同一个循环。

| 模块 | 依赖什么 | 谁来测试 |
| --- | --- | --- |
| `ai` | 请求历史、取消信号 | 两个版本、无效输入、错误 ID |
| `agent` | 决策流、派发函数、观察者 | 步数、取消、未完成消息 |
| `tools` | 预先登记的虚拟文件 | 路径、真实执行次数 |
| `extensions` | 调用前的允许策略 | 拒绝后工具执行次数应为 0 |
| `session` | 完整记录与当前请求视图 | 压缩前后证据、恢复不重放 |
| `tui` | 教学事件 | 最终帧与取消状态 |

### 2. 定义请求、工具和观测点

在第 15 讲的 `final-lab` 下继续。保留 `panel.mts`，从[第 02 讲](01-architecture.md#lesson-02)复制 `types.mts` 和 `tools.mts`，无需复制原型的其他文件。以下四个文件用于实现、测试与演示。若要独立完成，先读验收表与测试，遮住示例实现。

```mermaid
sequenceDiagram
    participant M as 预设模型
    participant L as 循环
    participant P as 权限策略
    participant T as read
    participant U as 界面与记录
    L->>M: 只发送本轮所需历史
    M-->>L: 调用请求
    L->>P: 判断路径与工具
    alt 同意
        L->>T: 调用一次
        T-->>L: 结果
    else 拒绝
        P-->>L: 拒绝原因
    end
    L->>L: 记录同 ID 的成功或失败结果
    L->>M: 携带结果再次请求
    M-->>L: 文本增量和最终回答
    L->>U: 发出完整回答，保存已完成记录
```

工程中常见的问题是展示了部分文本，就以为回答已经结束。本例把增量、完整调用、最终回答定义成互斥的输出项。一个请求可以产生多段增量，最后必须恰好有一个调用或回答。即使流里出现了完整调用，也要等流正常结束后才执行。

保存为 `engine.mts`。

```ts
import type { Call, Message, Reply, Result, Tool } from "./types.mts"
import { dispatch } from "./tools.mts"
import type { Notice } from "./panel.mts"

type Part = { delta: string } | Call | Reply
type Stream = (h: readonly Message[], signal: AbortSignal) => AsyncIterable<Part>
type Options = {
  tools: Map<string, Tool>
  stream: Stream
  allow: (c: Readonly<Call>) => boolean
  observe: (e: Notice) => void
  signal: AbortSignal
  limit?: number
}

export const scripted: Stream = async function* (h, signal) {
  signal.throwIfAborted()
  if (h.length === 1) {
    yield { role: "assistant", id: "r1", name: "read", path: "package.json" }
    return
  }
  const call = h.at(-2)
  const result = h.at(-1)
  if (call?.role !== "assistant" || !("id" in call) ||
      result?.role !== "toolResult" || call.id !== result.toolCallId)
    throw Error("缺少匹配结果")
  const text = result.isError
    ? "无法确认版本，" + result.text
    : "声明版本 " + (JSON.parse(result.text).dependencies?.typescript ?? "未知")
  for (const char of text) {
    signal.throwIfAborted()
    yield { delta: char }
  }
  yield { role: "assistant", text }
}

export async function inspect(o: Options) {
  const log: Message[] = [{ role: "user", text: "读取 TypeScript 声明版本" }]
  const ids = new Set<string>()
  const status = (value: string) => o.observe({ kind: "status", value })
  try {
    for (let i = 0; i < (o.limit ?? 4); i++) {
      o.signal.throwIfAborted()
      let action: Call | Reply | undefined
      for await (const part of o.stream(structuredClone(log), o.signal)) {
        o.signal.throwIfAborted()
        if (action) throw Error("终项之后出现新数据")
        if ("delta" in part) o.observe({ kind: "delta", value: part.delta })
        else action = part
      }
      o.signal.throwIfAborted()
      if (!action) throw Error("流提前结束")
      log.push(action)
      if ("text" in action) {
        o.observe({ kind: "final", value: action.text })
        status("本次运行已结束")
        return log
      }
      if (ids.has(action.id)) throw Error("重复调用")
      ids.add(action.id)
      const allowed = o.allow(Object.freeze(action))
      status(allowed ? "正在读取" : "读取被拒绝")
      o.signal.throwIfAborted()
      const result: Result = allowed
        ? await dispatch(action, o.tools)
        : { role: "toolResult", toolCallId: action.id, isError: true, text: "策略拒绝" }
      o.signal.throwIfAborted()
      log.push(result)
    }
    throw Error("轮次超限")
  } catch (e) {
    o.observe({ kind: "final", value: "" })
    status(o.signal.aborted ? "已取消" : "运行失败")
    throw e
  }
}
```

**暂停检查。** 找出循环中检查取消信号的位置。若在获得工具许可后、真正派发前收到取消，检查能阻止本次派发。若工具已经开始，`dispatch` 复用的是第 02 讲的内存实现，它不接收取消信号。运行时能丢弃迟到的结果，无法撤销已经发生的外部动作。实际文件或子进程工具要把取消能力传到执行器。

### 3. 保留历史，单独生成下一次输入

保存为 `report.mts`。这里使用两种视图。完整记录可供审计，摘要用于下一次询问时提供最近一次已确认的事实。只有一条任务时，摘要未必更短。真正的压缩要比较 token 数量和信息损失。

```ts
import { mkdtemp, readFile, writeFile } from "node:fs/promises"
import { tmpdir } from "node:os"
import { join } from "node:path"
import type { Message } from "./types.mts"

export function summarize(log: readonly Message[]) {
  const reply = log.at(-1)
  const result = log.at(-2)
  const call = log.at(-3)
  if (reply?.role !== "assistant" || !("text" in reply) ||
      result?.role !== "toolResult" || call?.role !== "assistant" ||
      !("id" in call) || result.toolCallId !== call.id) throw Error("证据不完整")
  return { path: call.path, id: call.id, readOK: !result.isError, answer: reply.text }
}

export async function save(log: Message[]) {
  summarize(log)
  const dir = await mkdtemp(join(tmpdir(), "mini-pi-"))
  const file = join(dir, "report.json")
  await writeFile(file, JSON.stringify(log), { flag: "wx", mode: 0o600 })
  return file
}

export async function restore(file: string) {
  const log: Message[] = JSON.parse(await readFile(file, "utf8"))
  return summarize(log)
}
```

这是一份只针对本任务的结束快照。恢复只读自己刚生成的受信文件。检查相邻 ID 只能验证对应关系，无法验证模型总结是否忠于内容，也不能替代输入格式校验。若需要长会话与恢复后继续提问，把摘要作为已标明来源的历史材料，沿用第 12 讲的 `SessionManager` 分支实验。不要把过往摘要当成当前文件内容的证明。

### 4. 用测试验收完整路径

保存为 `engine.test.mts`。执行 `node --test panel.test.mts engine.test.mts`。两份测试文件合计 6 项。

```ts
import test from "node:test"
import assert from "node:assert/strict"
import { inspect, scripted } from "./engine.mts"
import { Panel, type Notice } from "./panel.mts"
import { makeTools } from "./tools.mts"
import { save, restore, summarize } from "./report.mts"
import type { Call } from "./types.mts"

function fixture(version = "5.8.3") {
  const panel = new Panel()
  const control = new AbortController()
  const tools = makeTools(version)
  const read = tools.get("read")!
  let reads = 0
  tools.set("read", async path => { reads++; return read(path) })
  const options = {
    tools, signal: control.signal, stream: scripted,
    allow: (c: Call) => c.name === "read" && c.path === "package.json",
    observe: (e: Notice) => panel.accept(e)
  }
  return { panel, control, options, count: () => reads }
}

test("更换数据、摘要和恢复，工具仍只运行一次", async () => {
  for (const version of ["5.8.3", "^6.0.0"]) {
    const f = fixture(version)
    const log = await inspect(f.options)
    const summary = summarize(log)
    assert.equal(summary.answer, "声明版本 " + version)
    assert.equal(f.panel.answer, summary.answer)
    assert.equal(log.length, 4)
    assert.deepEqual(await restore(await save(log)), summary)
    assert.equal(f.count(), 1)
  }
})

test("策略拒绝也有结论，但无读取", async () => {
  const f = fixture()
  const log = await inspect({ ...f.options, allow: () => false })
  assert.equal(summarize(log).readOK, false)
  assert.match(f.panel.answer, /策略拒绝/)
  assert.equal(f.count(), 0)
})

test("收到首个增量后取消", async () => {
  const f = fixture()
  await assert.rejects(inspect({ ...f.options, observe(e) {
    f.panel.accept(e)
    if (e.kind === "delta") f.control.abort()
  }}), { name: "AbortError" })
  assert.equal(f.panel.status, "已取消")
  assert.equal(f.panel.answer, "")
  assert.equal(f.count(), 1)
})

test("断流不能提交半截内容", async () => {
  const f = fixture()
  await assert.rejects(inspect({ ...f.options, stream: async function* () {
    yield { delta: "猜测 5" }
  }}), /提前结束/)
  assert.equal(f.panel.answer, "")
  assert.equal(f.count(), 0)
})

test("重复 ID 不再次读取", async () => {
  const f = fixture()
  await assert.rejects(inspect({ ...f.options, stream: async function* () {
    yield { role: "assistant", id: "r1", name: "read", path: "package.json" } as const
  }}), /重复调用/)
  assert.equal(f.count(), 1)
})
```

### 5. 交付演示与故障复盘

保存为 `demo.mts`，执行 `node demo.mts`，再执行 `node demo.mts --deny`。最后一次用 `node demo.mts --restore 文件路径` 读取前一次输出的报告。省略路径或使用不可信文件均不属于这个演示的使用范围。

```ts
import { Panel } from "./panel.mts"
import { inspect, scripted } from "./engine.mts"
import { makeTools } from "./tools.mts"
import { save, restore } from "./report.mts"

const [mode, file] = process.argv.slice(2)
if (mode === "--restore") {
  if (!file) throw Error("缺少报告路径")
  console.log(await restore(file))
} else {
  const panel = new Panel()
  const log = await inspect({
    tools: makeTools(), stream: scripted, signal: new AbortController().signal,
    allow: c => mode !== "--deny" && c.name === "read" && c.path === "package.json",
    observe: e => panel.accept(e)
  })
  console.log(panel.render(60).join("\n"))
  console.log(await save(log))
}
```

用样例文件内容与实际输出对照。在本例中，`readOK` 描述工具返回的状态，`answer` 是脚本模型作出的判断。**把脚本中版本号写死、保留成功的读取和匹配 ID，测试仍应该失败。** 这能暴露“证据是真的，答案没用上证据”的情况。

| 验收情形 | 执行次数 | 正确行为 |
| --- | ---: | --- |
| 两份不同的样例分别执行 | 每份 1 次 | 回答分别保留精确值与版本范围 |
| 策略拒绝 | 0 | 将拒绝原因写入带 ID 的错误结果 |
| 收到第一个增量后取消 | 1 | 计数确认读取已经发生，面板清空不完整答案 |
| 输出中途结束 | 0 | 抛出错误，不能生成报告 |
| 同一 ID 再次出现 | 1 | 第二次派发被阻止 |
| 重新打开报告 | 新增 0 次 | 报告结果与保存前一致 |

**追查一次错误。** 设读取被拒绝，但旧的界面仍显示 `5.8.3`。先查计数器是否为 0，再检查 `isError`、最终回答和面板内容。如果报告正确而面板错误，检查面板是否复用了旧状态或漏掉 `final`。若输出源已错，先修复脚本的错误分支。记录“原始输入、首次偏离、根因、修复、回归断言”五项，避免只贴最终截图。

### 6. 从教学原型换回真实模块

任选一条作为拓展，保留既有测试的行为约束。每替换一层先做对照实验，再改下一层。

1. **模型与工具。** 用第二阶段的 Faux Provider 和第三阶段的 Agent 代替脚本，输入仍是两条模拟响应。沿用第 10 讲的可替换后端做法，用 `createReadTool` 接入读取，验证拒绝后没有执行后端。
2. **会话与扩展。** 用第四阶段的活动分支与压缩记录替换单份报告，用第 13 讲的扩展替代 `allow` 回调。模拟用户改主意，检查分支恢复不复用错误的授权。
3. **交互终端。** 将 `demo.mts` 的观察者改为更新 `Panel` 后调用 `ui.requestRender()`，复用第 15 讲的控制器。用带延迟的脚本流为人工取消留出时间。观察取消后有无迟到回答。真实 SDK 要分开处理 `agent_end` 和 `agent_settled`。

对照 [Agent Core 工具测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L358-L452)、[会话运行收尾](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082) 和 [SDK 最小示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/01-minimal.ts)。这些入口分别验证执行、恢复控制和应用装配。课堂的 `allow` 函数、`Notice` 与 `report.json` 都是教学接口，并非 Pi 的扩展或会话格式。

<details>
<summary>答辩问题与参考答案</summary>

1. 为什么要等流结束才执行？终项之后仍可能出现错误或额外数据。先执行会让不完整的响应产生实际影响。
2. 为什么按 ID 去重仍无法保证写操作只发生一次？进程内集合在重启后丢失，文件写入和日志落盘之间还可能崩溃。应记录操作意图、核对真实状态，并为不确定结果安排恢复策略。
3. 能把 `answer` 代替完整历史吗？若只为了展示旧报告可以，但调查来源时还需要原始请求和工具结果。恢复对话时也必须保留授权边界和未解决的问题。
4. 应当用什么证明任务成功？核对结果与文件值、调用次数和终态。界面停止刷新只能说明展示行为。

</details>

**结课交付。** 交一张组件关系图、可以从新目录运行的源文件、一份含命令和实际输出的验收表、一次故障复盘。最后重新回答第 01 讲的提问。请指出哪条调用获得数据，哪条消息携带证据，哪项断言证明模型确实使用了这份证据。

---

[上一节 · 第 14 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/05-extensions.md#lesson-14) · [下一节 · 回到课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md)
