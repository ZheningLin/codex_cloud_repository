# 第六阶段 · 让执行过程可见，交付 Mini Pi

[总览](README.md) · [15 终端交互](#lesson-15) · [16 毕业项目](#lesson-16)

工具刚刚读完文件，界面却还在转圈。用户按下取消，屏幕已经显示停止，下一秒又冒出一行回答。最后两讲从这两个故障出发，检查事件、状态、渲染和任务生命周期之间的约定。

<a id="lesson-15"></a>

## 第 15 讲 · pi-tui 如何在终端展示正在运行的 Agent

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第六阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★★☆ · 120 分钟

### 0. 本讲导读

如果按下取消之后屏幕不再更新，能否证明工具也停了？请把手放在 Ctrl+C 上，先写下从按键到任务停止之间至少三个可观测的变化。

#### 0.1 学习目标

- [ ] 画出事件送达、组件更新和终端写入的路径
- [ ] 区分字符长度、可见列宽和绘制行数
- [ ] 在不启动交互终端时测试组件
- [ ] 证明取消已传到等待中的工作

#### 0.2 学习路线

| 分钟 | 任务 | 检查成果 |
| --- | --- | --- |
| 15 | 手推事件 | 三张快照 |
| 30 | 读源码 | 输入与输出两条路径 |
| 35 | 组件实验 | 窄屏断言 |
| 25 | 键盘实验 | 取消前后记录 |
| 15 | 回归检查 | 解释迟到更新 |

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

#### 1.1 先手工回放一组事件

把第 01 讲同一次文件读取投影到终端。模型请求仍然是两轮，交互界面却可以产生更多帧。以下列出六个状态观测点，实际帧数取决于调度。每个增量仍应进入内存状态。

| 到达的事件 | 界面内存变化 | 下一帧应显示 |
| --- | --- | --- |
| 用户提交任务 | 新增用户消息，状态置为等待 | 用户问题、模型开始处理 |
| `tool_execution_start`，`call_001` | 按调用 ID 设置为运行中 | “读取 package.json” |
| `tool_execution_end`，`call_001` | 标出结果状态，保留调用 ID | “已读取”，等待模型解释 |
| `message_update`，取得两段文本 | 拼接当前消息的预览 | “版本 5.8” |
| `message_end`，取得完整消息 | 用最后的完整文本替换预览 | “版本 5.8.3” |
| `agent_end`，其后 `agent_settled` | 会话最后确认无自动继续工作 | 恢复输入操作 |

注意 `tool_execution_end` 只能更新对应调用。假设还有一张并行工具卡片 `call_002`，它不能因为 `call_001` 结束就一起变成“已完成”。状态表中的键来自运行时，显示时复用同一个键。

### 2. 终端画面是怎样生成的

先把控制台想成一张按列定位的纸。光标已经停在旧答案下面，如果此刻直接写新答案，用户会看见旧答案和新答案同时存在。组件只需要回答“给我这些列，我现在应该占哪几行”。屏幕管理器持有上一次的输出，才能决定往回移动几行、覆盖哪里、是否清掉余下内容。

**用纸算一次。** 旧帧是 `["任务", "读取中", "等待回答"]`，新帧是 `["任务", "已读取", "版本 5.8.3"]`。从 0 开始数，第一个变化位置是 1，最后一个是 2。若第三帧只剩 `["任务", "已取消"]`，第二行要更新，末行还要擦掉。只循环到新帧长度会留下“版本 5.8.3”的残影。真实实现还要考虑视口、滚动和整帧重绘。

**宽度为什么不能用字符串长度？** `工具` 在 JS 里长度为 2，常见终端占 4 列。颜色指令又是另一极端，字符串包含控制字符，屏幕上却不占列。比如 ANSI 的 `ESC[31m` 改为红色，`ESC[0m` 恢复样式。按字节截断还可能拆断一个字符或控制序列。使用库的 [visibleWidth](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/utils.ts#L329) 和 [truncateToWidth](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/utils.ts#L1270) 处理这些边界。

### 3. 一个按键怎样到达正在工作的组件

一个终端应用需要说明谁消费按键。如果全局监听器已经把 Ctrl+C 变成取消信号，焦点组件不应该再把它处理成编辑动作。普通输入则继续流向编辑器的 `handleInput`。尺寸变化触发绘制，以新列宽重新排版。

```mermaid
sequenceDiagram
    participant K as 终端输入
    participant H as TUI 输入监听
    participant E as 焦点编辑器
    participant A as 任务控制
    K->>H: 输入数据
    alt 命中 Ctrl+C
        H->>A: abort
        H-->>K: 消费输入
    else 普通字符
        H->>E: handleInput
        E->>E: 更新编辑状态
    end
```

[ProcessTerminal.start](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/terminal.ts#L207-L231)设置原始模式并提供输入回调。[焦点输入分发](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1555-L1568)定位终端事件怎样交给焦点组件。[终端模式恢复](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/terminal.ts#L525-L535)用于解释为何应在 `finally` 停止 UI。程序响应 Ctrl+C 和进程收到 SIGINT 属于不同路径，在原始模式下应验证实际交互行为。

### 4. 重绘、清理和滚动的代价

普通 `requestRender()` 只提出绘制请求。连续调用可能合并到一帧。强制重绘还会重置上一帧状态，适合缓存或终端状态失效后的恢复。做如下纸面计算，行号从 0 开始。

| 上一帧 → 下一帧 | 变化范围 | 还需做什么 |
| --- | --- | --- |
| `["A","B","C"]` → `["A","X","C"]` | 1 到 1 | 更新第二行 |
| `["A","B"]` → `["A","B","C"]` | 从 2 开始 | 追加并移动光标 |
| `["A","B","C"]` → `["A"]` | 1 到 2 | 擦除两行旧内容 |
| `["A","B"]` → `["A","B"]` | 无内容变化 | 检查光标、视口等状态 |

ANSI 控制序列会决定终端如何解释接下来的字节。比如 `ESC[2K` 擦除整行，`ESC[1A` 把光标上移一行，`ESC[0m` 恢复文本样式。应用不能简单把每行都用 `console.log` 再写一遍，因为当前位置和旧内容未必正确。动画、并发输出与尺寸变化时尤其容易错位。[主屏差量实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-main-screen.ts#L451-L500)

### 5. Markdown 预览怎样收尾

假设前一段只有开头三个反引号，后一段才结束代码围栏。单独渲染每个片段会让第二段失去前一段的语法上下文。比较“每段分别以 Markdown 渲染”和“拼接文本后渲染预览”，两种方式显示结构不同。拿到最终 `message_end` 后，用完整内容重新渲染，随后在改变窗口宽度时重新布局。这个过程对应“内容状态”和“给定 width 后的行”两项输入。[Markdown.render](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/components/markdown.ts#L466)

把同一份响应分两次送达。第一段只有开头的代码围栏和半行 TypeScript，第二段补上结尾围栏与解释。第一帧里哪些字符应当着色，取决于解析器对未闭合块的处理。第二帧需要重新判断边界。若缓存只以最后追加的字符串为键，改变宽度后即使正文相同，换行也可能错误。

**纸面测试。** 在宽度 40 时缓存一份刚好一行的文本，接着把宽度改为 12，不发任何新消息。预期布局仍要变化。给缓存键加入宽度或在尺寸变化后失效缓存，再做一次测试。第 6 节的面板每次都重新计算，省去了缓存失效的维护成本。

### 6. 先做可以在 CI 里检查的组件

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

### 7. 将显示状态和任务状态分开

`Panel.accept` 能接收任意顺序的教学事件。先发 `final("5.8.3")`，再发 `delta("8")`，屏幕会拼出 `5.8.38`。这是一个有意留下的接口边界。面板只认识更新，不知道哪次运行还有资格发更新。

| 到达次序 | 控制器应作的决定 | 面板能看见什么 |
| --- | --- | --- |
| A 开始，A 增量 | 接受，标记 A 活跃 | A 的预览 |
| 取消 A，启动 B | 结束 A 的订阅，重置显示 | B 的初始状态 |
| A 的结果迟到 | 比较运行标识，丢弃过期显示更新 | B 保持不变 |
| B 正常结束 | 用完整回答替代预览，关闭增量入口 | B 的最终消息 |

可以用一个递增序号做实验。在创建订阅时捕获本次序号，收到更新时和当前序号比较。序号保护的是界面归属，取消信号控制工作是否继续，已经发生的操作还需从运行记录核对。下面的单任务示例只需处理后两件事。

### 8. 源码精读 · 从订阅走到写屏

从应用接收消息的位置开始，在每个入口旁写下它知道什么。到达 `render(width)` 时，代码应已不需要理解供应商的消息格式。

| 阅读位置 | 先找什么 | 带走的结论 |
| --- | --- | --- |
| [交互模式订阅会话](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3660) | `session.subscribe` | 应用层解释事件含义，UI 库无需理解模型协议 |
| [更新流式组件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3790-L3812) | `updateContent`、`pendingTools` | 按工具 ID 管理组件，避免为同一调用反复建卡片 |
| [Component 接口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L131-L158) | `render(width)`、`invalidate()` | 输入列宽，返回只读字符串行数组，调用者不得修改缓存行 |
| [请求一帧](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1404-L1441) | `renderRequested` 与 `process.nextTick` | 普通请求能合并，强制请求会重置渲染状态 |
| [主屏差量计算](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-main-screen.ts#L451-L500) | `firstChanged`、`lastChanged` | 比较行，处理删除、光标移动和图片等特殊情况 |
| [Markdown 组件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/components/markdown.ts#L404) | 构造函数、缓存、`render` | 语法、主题与宽度共同影响最终布局 |

尝试在 `requestRender` 处连续命中两次，在实际绘制入口计数。若两次调用发生在同一轮调度内且没有强制刷新，通常可以合并。再把第二次调用移到下一次绘制之后，比较计数。终端写入次数还受行差异影响，勿把绘制请求数直接当成写入数。

### 9. 动手实验 · 把组件接到真实终端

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

#### 9.1 界面错误与执行错误

用同一个 `screen.mts` 做四次对照。每次只改变一项，先猜结果，再恢复默认代码验收。

| 实验 | 操作 | 应观察到什么 |
| --- | --- | --- |
| 正常收尾 | 在交互终端运行并等待 | 先读，再逐段显示版本，最后“完成” |
| 取消 | “读取中”按 Ctrl+C | 显示“已取消”，随后退出 |
| 假取消 | 暂移除 `control.abort()`，只改为更新面板文字并请求重绘 | 任务仍会继续，后续内容将覆盖取消状态 |
| 终端宽度 | 在显示期间缩窄窗口，再恢复 | 仍返回两行，窄屏出现省略号，恢复宽屏后可见完整内容 |

若没法看清窄窗口变化，运行组件测试验证 `visibleWidth`，再临时用 `ui.requestRender(true)` 对照强制绘制。这个命令能帮助定位显示缓存问题；如果任务本身未取消，强制绘制也无法修复迟到结果。

### 10. 工程设计思考

**为什么要在 finally 中恢复终端？** 沿成功、取消、意外异常三条路径分别读一遍。只把 `stop` 写在成功分支里，后两条路径都会绕过清理。若遇到异常后输入不再回显，应先调查原始输入模式和终端清理，再看面板内容。

**为什么不用最后一帧证明任务完成？** 如果取消恰好发生在一次追加之后，用户已经看见前半句，任务却还在等待下一次定时器。示例保留这段预览并显示取消。若产品要求不显示未确认数据，取消时还应清空预览。下一讲会把这个决定写进测试。

### 11. 本讲知识地图

```text
输入处理 → 监听器、焦点、编辑器
事件投影 → 预览、最终消息、按调用 ID 更新
组件绘制 → 取得终端列宽、生成只读行数组
差量输出 → 比较前后帧、写控制序列
运行收尾 → 传递取消信号、停止更新、恢复终端
```

### 12. 课后练习 · 给工具状态加第二个观测点

选做一个没有模型的实验。把 `Panel` 的单个 `status` 改成 `Map<toolCallId, state>`。按下列顺序注入事件，然后核对屏幕。预期顺序指来源和可见状态，不依赖动画时机。

```text
start(r1), start(r2), end(r2, success), end(r1, error)

在 r2 结束后：
r1 仍在执行
r2 已完成

最后：
r1 失败
r2 已完成
```

若最后一列只存一个字符串，最后一次更新会覆盖另一个调用的状态。可写一条断言，要求在 `r2` 完成时 `r1` 仍可见，再加重复的结束事件检查，同一个 ID 是否始终只保留一行。取消前已成功的工具状态不应该被粗略标成“从未执行”。

<details>
<summary>回归检查与答案</summary>

- 两个并行工具先后结束，只有一个状态字符串会丢什么？会丢失仍在执行的调用，应按 ID 保留每项状态。
- 一次输入收到 100 次增量，是否要写终端 100 次？每份增量都要正确进入状态，屏幕可以合并绘制。
- 如何证明取消生效？除了界面文字，还要确认任务没有发出后续成功结果，且程序退出后终端正常回显。
- 一份完整消息来了两次，内容应相同。增量重复出现却可能导致内容重复，必要时应通过序号或完整快照纠正。

</details>

### 13. 本讲源码阅读清单

| 文件 | 阅读任务 | 自查 |
| --- | --- | --- |
| [交互入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3790-L3812) | 找出工具组件的索引 | 两个并发工具如何区分 |
| [组件和渲染](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1404-L1441) | 标出普通请求合并的条件 | 强制刷新时什么会重置 |
| [主屏比较](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-main-screen.ts#L451-L500) | 用三行缩到两行的样本走读 | 谁负责旧末行 |
| [回归测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/test/tui-render.test.ts) | 观察虚拟终端如何读取输出 | 哪些断言可脱离人工截图 |

### 14. 本讲总结

事件的顺序决定状态，列宽决定布局，前后两帧决定需要更新的区域。按键进入控制器后，还要让正在等待的工作收到取消信号。把这几步分别记录，才能区分“显示旧了”和“任务还在运行”。

交付一张“事件 → 状态 → 帧”记录表和两次测试记录。第一次改变列宽，第二次在任务中按取消。若只能提交一份截图，补上一条能证明终端随任务正确退出的日志。下一讲将把同样的观测点用于真正驱动的教学运行时。

### 15. 下一讲预告

保留 `panel.mts`。接下来我们会移除定时器模拟的成功路径，让同一面板接收来自模型流、权限判断和工具执行的真实程序事件。第一个测试会故意把文件版本改成一个范围。

[进入第 16 讲 ↓](#lesson-16)

<a id="lesson-16"></a>

## 第 16 讲 · 毕业项目，交付一个能解释答案的 Mini Pi

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第六阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★★★ · 120 分钟

### 0. 本讲导读

今天请同伴扮演验收人。他可以更改文件、拒绝读取、打断流，也可以重新打开昨天的报告。你只能用程序记录解释每次输出。

#### 0.1 学习目标

- [ ] 定义工具执行前必须满足的条件
- [ ] 分别检查预览、答案和保存的证据
- [ ] 用计数证明拒绝和查看报告没有触发新读取
- [ ] 能说明原型和真实 Pi 各自的约束

#### 0.2 学习路线

| 分钟 | 任务 | 检查成果 |
| --- | --- | --- |
| 15 | 确认需求 | 验收矩阵 |
| 40 | 编写运行时 | 成功和拒绝路径 |
| 25 | 生成报告 | 快照与展示 |
| 25 | 注入故障 | 计数和断言 |
| 15 | 复盘 | 模块替换计划 |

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

#### 1.1 毕业验收范围与模块依赖

| 学员目标 | 必做证据 | 进阶扩展 |
| --- | --- | --- |
| 证明模型使用了工具结果 | 两份不同输入生成不同结论，且后续请求携带对应 ID | 换成 Faux Provider 做同一验证 |
| 证明拒绝可执行 | 使用拒绝策略，实际工具计数为 0，回答指出原因 | 用 Pi 扩展注册可审计的调用前策略 |
| 证明会话恢复不会重放 | 读取已完成报告，工具计数保持不变 | 换成树形记录并恢复活动分支 |
| 证明 UI 与运行一致 | 断流后无最终答案，取消后无迟到成功 | 接第 15 讲真实终端与 Ctrl+C |
| 解释上下文压缩 | 展示完整记录与摘要各保留什么 | 增加跨多轮预算、保留最近条件 |

下图画的是最终示例的依赖。终端组件接收教学事件，不读取模型历史。报告只读最终日志，不回调工具。

```mermaid
flowchart TD
    D[demo 入口] --> E[engine 运行时]
    D --> R[report 保存与恢复]
    E --> M[scripted 决策流]
    E --> P[allow 策略]
    E --> T[dispatch 工具注册表]
    E --> N[Notice 事件]
    N --> U[Panel 组件]
    E --> H[带 ID 的完整历史]
    H --> R
    R --> S[摘要]
```

建议先完成能可靠运行的只读路径。若先实现多个供应商、并发和树形 UI，却没有任何断言检查第二次模型读取了什么，很难定位“答案偶尔正确”究竟来自哪一层。

### 2. 定义请求、工具和观测点

在第 15 讲的 `final-lab` 下继续。保留 `panel.mts`，从[第 02 讲](01-architecture.md#lesson-02)复制 `types.mts` 和 `tools.mts`，无需复制原型的其他文件。本讲提供四个主文件，以及独立的 `edge-cases.mts` 故障实验。若要独立完成，先读验收表与测试，遮住示例实现。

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

### 3. 把输出流变成一次确定的动作

把 `inspect` 拆成四个观察区。每一步都有不同的中止条件。选其中一行在本地加断点，观察代码走到的位置。

| 观察区 | 要检查的变量 | 成功条件 | 故障表现 |
| --- | --- | --- | --- |
| 流读取 | `part`、`action` | 零至多条增量后恰有一个终项，流正常关闭 | 提前结束或终项后仍有内容 |
| 工具调用 | `ids`、`allowed` | 新 ID 通过检查，策略决定是否派发 | 重复 ID 立即停止，拒绝生成错误结果 |
| 工具回填 | `result.toolCallId`、`log` | 结果关联当前调用，保存后进入下一轮 | ID 缺失时脚本不能回答 |
| UI 收尾 | `final`、状态 | 完整结果替代预览 | 异常与取消都清空尚未完成的回答 |

给下面三段输入事件标上结果。从左到右读取，只有流结束才允许进入派发。

```text
增量「正在分析」 → 完整调用 r1 → EOF              派发一次
完整调用 r1 → 多一段增量「还没好」 → EOF            拒绝派发
增量「版本 5」 → EOF                             清空预览并报流提前结束
```

这里的 EOF 是教学用异步生成器正常结束。生产协议通常另有明确的结束或错误事件，要按照协议处理。`structuredClone` 复制历史以隔离模型桩对调用对象的修改，`Object.freeze` 防止策略直接重写当前调用。真正的扩展可能在专门阶段允许改参数，因此还要考虑变更发生在校验之前还是之后。

### 4. 取消发生在哪一行

1. 已完成工具回填后取消，历史里已经发生一次读取。丢弃后来的界面增量不能回滚读取。
2. 策略批准以后，若在 `status` 通知中取消，`throwIfAborted` 位于派发前，应使实际执行次数仍为 0。
3. 如果工具自己长时间阻塞且不接收取消，运行时只能等它返回后再停止继续工作。要尽快收尾，应让工具提供能配合中断的实现。第 08 讲的自定义 `save` 工具实验给出了实际例子。

对照[真实内核的调用准备](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L778)和[执行逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L860)，标注它们怎样把合法参数、取消和错误封装接到下一步。课堂的单工具状态机便于测试；Pi 还有批次、钩子、进度和输出加工。

### 5. 保留历史，单独生成下一次输入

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

### 6. 对照完整历史与摘要

保存前可以打印 `log`，关注中间的调用和结果，而不是最终一句话。

```text
user        读取 TypeScript 声明版本
assistant   r1 → read("package.json")
toolResult  r1 → {"dependencies":{"typescript":"5.8.3"}}
assistant   声明版本 5.8.3
```

`summarize` 返回的对象则是：

```json
{
  "path": "package.json",
  "id": "r1",
  "readOK": true,
  "answer": "声明版本 5.8.3"
}
```

若更改摘要中的 `answer`，就无法仅靠这个摘要解释改动原因。若将日志内的 `r1` 错配成 `r2`，`summarize` 应直接拒绝。这两个实验分别说明摘要的可追溯性边界与结构约束。需要下一轮重用信息时，把摘要作为“历史上确认过的内容”，另保留文件版本、时间或读取上下文。用户问现在的版本时，需要重新取证。

**恢复决策。** 假设进程在显示“正在读取”后退出，目录里并没有成功保存的报告。这个原型只能提示没有可恢复记录。它不会重放未完成操作。生产应用若支持重启继续，需要区分“未派发”“已派发而结果不明”“已完成”三个状态，第 12 讲的恢复练习提供了记录与活动路径实例。

### 7. 用测试验收完整路径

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

### 8. 源码精读 · 找到产生副作用的第一行

先在 `engine.mts` 里圈出实际调用 `dispatch` 的位置，从那里逆向读。进入该路径时，流已经正常结束，输出被判定为调用，ID 通过检查，策略允许，取消信号也经过最后一次确认。再把其中任意一项改成失败，预测能到达的最后一行和计数器的值。

| 观察位置 | 运行时已经知道什么 | 还不能承诺什么 |
| --- | --- | --- |
| 收到调用项 | 模型提出了操作 | 后面是否还有非法输出 |
| 流正常关闭 | 输出满足本例的终项规则 | 这项操作是否获准 |
| 通过策略 | 本次请求符合规则 | 后端是否成功 |
| 收到工具结果 | 后端报告了什么 | 模型会不会错误解读 |
| 写入报告 | 本次记录可用于展示 | 能否从中断点继续执行 |

随后对读 [Pi 的工具准备](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L778)。寻找参数从模型数据变成可执行参数的位置，再沿着错误路径找到工具结果。回到自己的程序，用两个标记分别标出策略拒绝和工具内部失败。它们都能产生错误结果，但只有后者应当进入工具函数。

### 9. 动手实验 · 交付演示与故障复盘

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

#### 9.1 复跑两个更细的故障路径

基础测试确保了主流程。下面的独立脚本再验证两个具体问题。第一个在工具本将执行时取消，第二个让流先发出合法调用再报错。保存为 `edge-cases.mts` 并执行 `node edge-cases.mts`。

```ts
import assert from "node:assert/strict"
import { inspect, scripted } from "./engine.mts"
import { makeTools } from "./tools.mts"
import { Panel } from "./panel.mts"

const tools = makeTools()
let count = 0
const read = tools.get("read")!
tools.set("read", async path => {
  count++
  return read(path)
})
const panel = new Panel()
const first = new AbortController()
await assert.rejects(inspect({
  tools, stream: scripted, signal: first.signal, allow: () => true,
  observe(e) {
    panel.accept(e)
    if (e.kind === "status" && e.value === "正在读取") first.abort()
  }
}), { name: "AbortError" })
assert.equal(count, 0)
assert.equal(panel.status, "已取消")

await assert.rejects(inspect({
  tools, signal: new AbortController().signal, allow: () => true,
  async *stream() {
    yield { role: "assistant", id: "r1", name: "read", path: "package.json" }
    throw Error("模拟连接中断")
  },
  observe(e) { panel.accept(e) }
}), /模拟连接中断/)
assert.equal(count, 0)
assert.equal(panel.status, "运行失败")
console.log("派发前取消和终项后断流均未执行工具")
```

如果为了提早显示成功而把派发放到 `for await` 里面，第二个断言有机会抓住提前读取。若把派发前的取消检查删掉，第一个断言能检查出错误的执行次数。与第 04 讲的流协议实验对照，分别画出“消息看起来完整”和“流已按契约成功结束”对应的事件。

### 10. 工程设计思考 · 从教学原型换回真实模块

任选一条作为拓展，保留既有测试的行为约束。每替换一层先做对照实验，再改下一层。

1. **模型与工具。** 用第二阶段的 Faux Provider 和第三阶段的 Agent 代替脚本，输入仍是两条模拟响应。沿用第 10 讲的可替换后端做法，用 `createReadTool` 接入读取，验证拒绝后没有执行后端。
2. **会话与扩展。** 用第四阶段的活动分支与压缩记录替换单份报告，用第 13 讲的扩展替代 `allow` 回调。模拟用户改主意，检查分支恢复不复用错误的授权。
3. **交互终端。** 将 `demo.mts` 的观察者改为更新 `Panel` 后调用 `ui.requestRender()`，复用第 15 讲的控制器。用带延迟的脚本流为人工取消留出时间。观察取消后有无迟到回答。真实 SDK 要分开处理 `agent_end` 和 `agent_settled`。

### 11. 本讲知识地图

```mermaid
flowchart TD
    A[历史投影] --> B[脚本模型流]
    B --> C{流正常结束且终项唯一}
    C -->|否| D[失败或取消并清理预览]
    C -->|是| E{调用还是回答}
    E -->|调用| F[检查 ID 和权限]
    F -->|重复 ID| D
    F -->|允许| G[执行并记录]
    F -->|拒绝| H[记录错误结果]
    G --> A
    H --> A
    E -->|回答| I[完整文本替换预览]
    I --> J[保存报告]
    J --> K[只读查看]
```

图里有两条返回模型的路径。把工具计数器放在真正执行的位置，分别沿允许和拒绝两条路径走一遍。两条路径都可能给出最终回答，只有一条路径获得了新文件内容。

### 12. 课后练习与答辩

先让同伴删除一个条件，保留其他代码。你要靠测试定位缺失的约束。接着回答四个问题。为何不能一看到调用项就执行？为什么本地调用 ID 集合不能保障跨进程重试安全？什么时候只保存答案就够了？用哪两种相互独立的证据判断成功？

<details>
<summary>答辩问题与参考答案</summary>

1. 为什么要等流结束才执行？终项之后仍可能出现错误或额外数据。先执行会让不完整的响应产生实际影响。
2. 为什么按 ID 去重仍无法保证写操作只发生一次？进程内集合在重启后丢失，文件写入和日志落盘之间还可能崩溃。应记录操作意图、核对真实状态，并为不确定结果安排恢复策略。
3. 能把 `answer` 代替完整历史吗？若只为了展示旧报告可以，但调查来源时还需要原始请求和工具结果。恢复对话时也必须保留授权边界和未解决的问题。
4. 应当用什么证明任务成功？核对结果与文件值、调用次数和终态。界面停止刷新只能说明展示行为。

</details>

### 13. 本讲源码阅读清单

对照 [Agent Core 工具测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L358-L452)、[会话运行收尾](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082) 和 [SDK 最小示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/01-minimal.ts)。这些入口分别验证执行、恢复控制和应用装配。课堂的 `allow` 函数、`Notice` 与 `report.json` 都是教学接口，并非 Pi 的扩展或会话格式。

从官方工具测试里选一个断言，找出原型中的对应断言。再从会话代码里选一个原型没有的能力，例如自动继续，说明接入后哪条关于结束的判断需要重写。最后看 SDK 如何创建会话，列出切换真实模型才需要的配置。

### 14. 本讲总结

| 老师问什么 | 你可以当场展示 |
| --- | --- |
| 答案为什么可信？ | 更换样例版本，观察回填、最终消息和报告同时改变 |
| 权限放在哪里？ | 给出调用前策略位置，演示拒绝结果有原 ID、计数为 0 |
| 中止和失败怎么区分？ | 对比耗时、错误和取消后的面板终态 |
| 历史可恢复到哪里？ | 打开已存快照，说明活动分支和跨进程继续的能力边界 |
| 要增加一个供应商，改哪些文件？ | 指向模型流接口，说明组件、工具和会话何处复用 |

若还想提高覆盖率，先对照各阶段的失败样例。模型层看第 04 讲截断，运行时看第 07–08 讲并发与取消，会话层看第 11–12 讲压缩和历史，扩展层看第 13–14 讲拒绝与过期证据，显示层看第 15 讲终端模式恢复。每个新增场景都记录一项状态断言和一项事件或次数断言，方便分层定位。

**结课交付。** 交一张组件关系图、可以从新目录运行的源文件、一份含命令和实际输出的验收表、一次故障复盘。最后重新回答第 01 讲的提问。请指出哪条调用获得数据，哪条消息携带证据，哪项断言证明模型确实使用了这份证据。

### 15. 结课后的下一次迭代

回到第 01 讲，再回答一次“这个项目使用了哪些依赖”。目前毕业项目只核对单个版本。下一次迭代可以增加 `dependencies` 和 `devDependencies` 两列，给每个字段附上证据来源。测试至少覆盖同名依赖、缺少字段、版本范围和拒绝读取。最后向同伴解释，为什么即使列出了全部声明，仍不能断言机器上安装的确切版本。

---

[上一节 · 第 14 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/05-extensions.md#lesson-14) · [下一节 · 回到课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md)
