# 第六阶段 · 让执行过程可见，交付 Mini Pi

[总览](README.md) · [15 终端交互](#lesson-15) · [16 毕业项目](#lesson-16)

工具刚刚读完文件，界面却还在转圈。用户按下取消，屏幕已经显示停止，下一秒又冒出一行回答。最后两讲从这两个故障出发，检查事件、状态、渲染和任务生命周期之间的约定。

<a id="lesson-15"></a>

# 第 15 讲：pi-tui 如何在终端展示正在运行的 Agent

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第六阶段 · 终端交互与综合实践  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆

---

## 0. 本讲导读

如果按下取消之后屏幕不再更新，能否证明工具也停了？请把手放在 Ctrl+C 上，先写下从按键到任务停止之间至少三个可观测的变化。

假设你已经实现了一个只读评审工具。终端显示“正在检查”，接着出现半句结论。你按下取消，界面先说“已取消”，片刻后却又显示“检查通过”。问题出在哪里？

- 是工具没收到中止信号，还是旧任务的结果覆盖了新面板？
- 模型发出一百次增量，终端应该重写多少次？
- 假如窗口高度变小，哪些旧行需要擦掉？
- 为什么同一行英文显示正常，换成中文就破坏了边框？
- 怎样在没有屏幕截图的测试环境里证明修复有效？

本讲先把平台、审批、工具权限全部固定下来，用一个延时的读取任务制造这个故障。越少的输入越容易发现是哪次更新改变了结果。确认机制后，再把同样的判断迁回上一讲的评审流程。

### 0.1 学习目标

- [ ] 画出事件送达、组件更新和终端写入的路径
- [ ] 区分字符长度、可见列宽和绘制行数
- [ ] 在不启动交互终端时测试组件
- [ ] 证明取消已传到等待中的工作

- [ ] 解释同一消息的一组增量怎样共享一次绘制。
- [ ] 预测旧帧缩短后需要清理的行号。
- [ ] 区分完整消息替换、增量追加和迟到更新丢弃。

### 0.2 本讲学习路线

| 分钟 | 任务 | 检查成果 |
| --- | --- | --- |
| 15 | 手推事件 | 三张快照 |
| 30 | 读源码 | 输入与输出两条路径 |
| 35 | 组件实验 | 窄屏断言 |
| 25 | 键盘实验 | 取消前后记录 |
| 15 | 回归检查 | 解释迟到更新 |

---

# 1. 两个速度不同的系统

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

## 从一条日志开始

假设每次收到事件都调用 `console.log`。依次收到“版本 ”、“5.”、“8.3”后，会得到三行互不相关的输出。改成每次输出累计值呢？

```text
版本
版本 5.
版本 5.8.3
```

这份记录很适合回看过程。可我们想让用户只看到一个不断长大的回答，始终能在下面继续输入。需要为每次变化找回原来的显示位置。先把内容保存在一个可以随时读取的对象里，再由显示层比较两次看到的行数组。

```typescript
// 教学伪代码，render 不会消费或删除文本
let answer = ""
function onDelta(part: string) {
    answer += part
    requestRender()
}
function render() {
    return [answer]
}
```

把三次 `onDelta` 放到同一次同步执行中。如果真正绘制只发生在三次更新之后，`answer` 仍是完整字符串。反过来，若为了减少绘制而只处理最后一次 `onDelta`，答案就只剩“8.3”。这个差别解释了为什么状态更新与屏幕绘制要分开。

## 1.1 先手工回放一组事件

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

---

# 2. 终端画面是怎样生成的

先把控制台想成一张按列定位的纸。光标已经停在旧答案下面，如果此刻直接写新答案，用户会看见旧答案和新答案同时存在。组件只需要回答“给我这些列，我现在应该占哪几行”。屏幕管理器持有上一次的输出，才能决定往回移动几行、覆盖哪里、是否清掉余下内容。

**用纸算一次。** 旧帧是 `["任务", "读取中", "等待回答"]`，新帧是 `["任务", "已读取", "版本 5.8.3"]`。从 0 开始数，第一个变化位置是 1，最后一个是 2。若第三帧只剩 `["任务", "已取消"]`，第二行要更新，末行还要擦掉。只循环到新帧长度会留下“版本 5.8.3”的残影。真实实现还要考虑视口、滚动和整帧重绘。

**宽度为什么不能用字符串长度？** `工具` 在 JS 里长度为 2，常见终端占 4 列。颜色指令又是另一极端，字符串包含控制字符，屏幕上却不占列。比如 ANSI 的 `ESC[31m` 改为红色，`ESC[0m` 恢复样式。按字节截断还可能拆断一个字符或控制序列。使用库的 [visibleWidth](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/utils.ts#L329) 和 [truncateToWidth](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/utils.ts#L1270) 处理这些边界。

## 2.1 三种长度分别回答什么问题？

```typescript
const raw = "\x1b[31m工具\x1b[0m"
```

先看两个汉字。UTF-8 传输占 6 字节，在这里有 2 个 UTF-16 代码单元，常见终端占 4 列。前后两段控制序列额外使用 9 个 ASCII 字符，因此传输共 15 字节，`raw.length` 为 11，可见宽度仍是 4。

| 你在做什么 | 该量什么 | 用错时的故障 |
| --- | --- | --- |
| 限制写入缓冲区 | 编码后的字节数 | 超过传输预算 |
| 在字符串里定位控制序列 | 字符串索引 | 截断转义序列 |
| 决定能否放入一行 | 可见列宽 | 意外换行，下一行光标偏移 |

试着再加一个字符“!”。终端可见宽度变成 5。若边框一共占两列，整个组件至少要七列。这里假设终端采用常见字符宽度规则，组合字符和 emoji 还会受终端实现影响。

## 2.2 谁负责折行？

组件知道哪些部分可以省略。文件名可能更需要尾部，状态提示通常要保留开头，代码块可能要允许横向查看。屏幕管理器只拿到组件排好的行。若先把全屏拼成一段文本再统一截断，就很难保留这些区别。第 6 节选择了最简单的单行省略策略。

---

# 3. 一个按键怎样到达正在工作的组件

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

## 3.1 模态窗口打开后，谁有权处理 Enter？

设主编辑器当前内容是“继续检查”。现在弹出一个确认框，焦点从编辑器转移到确认框。你按 Enter，只期待一次批准，绝不希望同时又提交一条用户消息。

按照下面的顺序检查问题。

1. 在全局监听器判断它是否负责该键。若它已经执行动作，需要明确消费输入。
2. 没有被消费的事件继续经过焦点选择。记录此刻拥有焦点的组件。
3. 在最终处理器统计提交次数，关闭弹窗后验证焦点是否恢复。
4. 再输入一个普通字符，确认它只到达主编辑器。

这里讨论的是输入路由。批准动作仍要经过第 13 讲的执行策略。仅靠隐藏按钮或移动焦点不能保证工具不会执行。

---

# 4. 重绘、清理和滚动的代价

普通 `requestRender()` 只提出绘制请求。连续调用可能合并到一帧。强制重绘还会重置上一帧状态，适合缓存或终端状态失效后的恢复。做如下纸面计算，行号从 0 开始。

| 上一帧 → 下一帧 | 变化范围 | 还需做什么 |
| --- | --- | --- |
| `["A","B","C"]` → `["A","X","C"]` | 1 到 1 | 更新第二行 |
| `["A","B"]` → `["A","B","C"]` | 从 2 开始 | 追加并移动光标 |
| `["A","B","C"]` → `["A"]` | 1 到 2 | 擦除两行旧内容 |
| `["A","B"]` → `["A","B"]` | 无内容变化 | 检查光标、视口等状态 |

ANSI 控制序列会决定终端如何解释接下来的字节。比如 `ESC[2K` 擦除整行，`ESC[1A` 把光标上移一行，`ESC[0m` 恢复文本样式。应用不能简单把每行都用 `console.log` 再写一遍，因为当前位置和旧内容未必正确。动画、并发输出与尺寸变化时尤其容易错位。[主屏差量实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-main-screen.ts#L451-L500)

## 4.1 自己写一次最小的行比较

```typescript
function changedRows(oldRows: string[], newRows: string[]) {
  const changed: number[] = []
  for (let i = 0; i < Math.max(oldRows.length, newRows.length); i++) {
    if (oldRows[i] !== newRows[i]) changed.push(i)
  }
  return changed
}
```

将 `["问题","输出",""]` 改成 `["问题","输出"]`。返回 `[2]`，即便旧的第三行没有字符。空行仍占位置。若比较前用 `?? ""` 把不存在的行转成空串，两个状态就会被错误归为相同。

再将 `["A","B","C"]` 改为 `["X","B","Y"]`。变化行号为 0 和 2，首尾范围包含没有变化的第 1 行。记录范围比维护稀疏集合更简单，却可能多写一行。判断真实开销时还要把移动光标和重新设置样式的成本计算进去。

---

# 5. Markdown 预览怎样收尾

假设前一段只有开头三个反引号，后一段才结束代码围栏。单独渲染每个片段会让第二段失去前一段的语法上下文。比较“每段分别以 Markdown 渲染”和“拼接文本后渲染预览”，两种方式显示结构不同。拿到最终 `message_end` 后，用完整内容重新渲染，随后在改变窗口宽度时重新布局。这个过程对应“内容状态”和“给定 width 后的行”两项输入。[Markdown.render](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/components/markdown.ts#L466)

把同一份响应分两次送达。第一段只有开头的代码围栏和半行 TypeScript，第二段补上结尾围栏与解释。第一帧里哪些字符应当着色，取决于解析器对未闭合块的处理。第二帧需要重新判断边界。若缓存只以最后追加的字符串为键，改变宽度后即使正文相同，换行也可能错误。

**纸面测试。** 在宽度 40 时缓存一份刚好一行的文本，接着把宽度改为 12，不发任何新消息。预期布局仍要变化。给缓存键加入宽度或在尺寸变化后失效缓存，再做一次测试。第 6 节的面板每次都重新计算，省去了缓存失效的维护成本。

## 5.1 把预览和最终消息分开保存

设前端收到了两个增量 `"A"`、`"B"`，随后收到最终快照 `"ABC"`。请预测三种更新方式。

| 更新规则 | 第一次 | 第二次 | 完整消息到达 |
| --- | --- | --- | --- |
| 永远追加 | A | AB | ABABC |
| 永远替换 | A | B | ABC |
| 增量追加，完整消息替换 | A | AB | ABC |

第二种方式的最终截图完全正确。仅断言最后一帧会放过预览丢失的问题。第 9 节会要求你在每个中间时点保存一份输出，再把漏掉一个增量的情况加入测试。

---

# 6. 先做可以在 CI 里检查的组件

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

## 6.1 跟踪一次从事件到终端的完整请求

| 步骤 | 进入这一层的值 | 发生什么变化 | 可以怎样验证 |
| --- | --- | --- | --- |
| 1 启动 | 空面板 | 初始状态为等待 | 调用 render 查看第一行 |
| 2 请求读取 | status | 更新状态，无版本内容 | 断言第二行为空 |
| 3 收到增量 | delta 版本 | 字符串追加 | 观察 answer |
| 4 请求绘制 | 内容已变 | 标记有待绘制的帧 | 记录 requestRender 调用 |
| 5 窗口变窄 | 新列宽 | 截断输出行 | 比较原字符串和第二行 |
| 6 收到最后的值 | final | 替换预览 | 检查没有重复 |
| 7 屏幕比较 | 两组行数组 | 计算需要更新的范围 | 找到第一处差异 |
| 8 结束 | 不再有任务 | 停止 UI，恢复输入模式 | 退出后输入字符验证回显 |

这张表把完整消息和交互终端放在一条概念路径上。下面的组件实验注入 final，交互实验用定时器发送增量和状态，第 16 讲才把流式模型与最终消息接在一起。

---

# 7. 将显示状态和任务状态分开

`Panel.accept` 能接收任意顺序的教学事件。先发 `final("5.8.3")`，再发 `delta("8")`，屏幕会拼出 `5.8.38`。这是一个有意留下的接口边界。面板只认识更新，不知道哪次运行还有资格发更新。

| 到达次序 | 控制器应作的决定 | 面板能看见什么 |
| --- | --- | --- |
| A 开始，A 增量 | 接受，标记 A 活跃 | A 的预览 |
| 取消 A，启动 B | 结束 A 的订阅，重置显示 | B 的初始状态 |
| A 的结果迟到 | 比较运行标识，丢弃过期显示更新 | B 保持不变 |
| B 正常结束 | 用完整回答替代预览，关闭增量入口 | B 的最终消息 |

可以用一个递增序号做实验。在创建订阅时捕获本次序号，收到更新时和当前序号比较。序号保护的是界面归属，取消信号控制工作是否继续，已经发生的操作还需从运行记录核对。下面的单任务示例只需处理后两件事。

---

# 8. 源码精读：一次 Ctrl+C 怎样走到最后一帧

打开 `packages/tui/src`。沿着输入、路由、绘制请求、行比较、终端恢复五站走。每经过一个位置，写下这里能决定什么、还不知道什么。先不要假设按下 Ctrl+C 一定会杀掉进程。

```text
ProcessTerminal.start → 输入监听器 → 应用中止任务
    → requestRender → 主屏比较新旧行 → ProcessTerminal.stop
```


## 8.1 阅读点一：程序怎样接管终端输入？

源码：[`tui/src/terminal.ts` 第 207–216 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/terminal.ts#L207-L216)

交互程序启动时需要记录输入回调，也需要保存进入前的环境。先用手遮住最后几行，猜猜 `wasRaw` 何时会被读取。

```typescript
start(onInput: (data: string) => void, onResize: () => void): void {
    this.inputHandler = onInput;
    this.resizeHandler = onResize;

    // Save previous state and enable raw mode
    this.wasRaw = process.stdin.isRaw || false;
    if (process.stdin.setRawMode) {
        process.stdin.setRawMode(true);
    }
    process.stdin.setEncoding("utf8");
```

`onInput` 和 `onResize` 分别负责输入和尺寸变化。`setRawMode(true)` 改变终端向进程交付输入的方式。常见终端在此模式下会把 Ctrl+C 作为按键数据交给程序。你需要明确告诉程序该做什么。

**观察问题**　为什么不在停止时直接设为 false？如果外层宿主原来就开启了原始模式，固定改成 false 会破坏它的约定。将 `wasRaw` 写在纸上，留到 8.5 验证。


---

## 8.2 阅读点二：为什么取消键没有到达编辑器？

源码：[`tui/src/tui.ts` 第 1503–1518 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1503-L1518)

假设有两个监听器。第一个处理取消，第二个把输入记录到调试窗口。沿着返回值 `{ consume: true }` 走一遍。

```typescript
if (this.inputListeners.size > 0) {
    let current = data;
    for (const listener of this.inputListeners) {
        const result = listener(current);
        if (result?.consume) {
            return;
        }
        if (result?.data !== undefined) {
            current = result.data;
        }
    }
    if (current.length === 0) {
        return;
    }
    data = current;
}
```

第一个监听器一旦返回消费标记，函数立即返回，后面的监听器和焦点组件都收不到该输入。若只返回新 `data`，下一位收到的是替换后的内容。还要检查循环结束后是否变成空串。

继续读 [焦点分发](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1561-L1568)。未被消费的普通输入仍要通过焦点和按键释放检查。要调查重复提交，先找是谁调用了两次提交函数，再检查前一层是否漏掉消费标志。


---

## 8.3 阅读点三：为什么调用三次 requestRender 只看到一帧？

源码：[`tui/src/tui.ts` 第 1429–1433 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1429-L1433)

先看 [requestRender](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1404-L1412)。普通请求标记内容已变并调用下面的方法。假设初始没有待绘制帧。

```typescript
private requestFrame(): void {
    if (this.renderRequested) return;
    this.renderRequested = true;
    process.nextTick(() => this.scheduleRender());
}
```

第一次调用把标志设为 true，安排稍后调度。同步到来的第二次和第三次调用直接返回。此处只合并调度，三条增量仍然应该全部到达面板。`nextTick` 中调用的是调度函数，不能据此断言终端已经写完。

**反例**　如果你每次都传入 true，调用会先重置显示状态，走立即请求路径。它有助于修复旧画面失效，不能解决任务没有收到取消的问题。


---

## 8.4 阅读点四：为什么删掉的一行也要比较？

源码：[`tui/src/tui-main-screen.ts` 第 456–471 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-main-screen.ts#L456-L471)

假设没有提前走整屏重画分支。旧帧是三行“检查、读取、版本”，新帧只有两行“检查、取消”。

```typescript
// Find first and last changed lines
let firstChanged = -1;
let lastChanged = -1;
const maxLines = Math.max(newLines.length, this.previousLines.length);
for (let i = 0; i < maxLines; i++) {
    // A missing row differs from every line, also from an empty one, so added and removed rows count as changed.
    const oldLine = i < this.previousLines.length ? this.previousLines[i] : undefined;
    const newLine = i < newLines.length ? newLines[i] : undefined;

    if (oldLine !== newLine) {
        if (firstChanged === -1) {
            firstChanged = i;
        }
        lastChanged = i;
    }
}
```

逐次代入 i。第 0 行相同。第 1 行第一次不同，首尾都置为 1。第 2 行新值为 `undefined`，旧值仍为版本，尾部更新为 2。若只遍历新帧长度，最后一行会漏掉。

**继续追踪**　范围计算只给出候选区间。向下看图片行扩展、追加和视口判断。光标位置、滚动和窗口变化也影响最终写入，不能直接用 `lastChanged - firstChanged + 1` 预测字节数。


---

## 8.5 阅读点五：任务取消后，谁把终端交还给用户？

源码：[`tui/src/terminal.ts` 第 524–532 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/terminal.ts#L524-L532)

回到 8.1 保存的 `wasRaw`。读 stop 的收尾步骤，检查暂停输入和恢复模式的先后顺序。

```typescript
// Pause stdin to prevent any buffered input (e.g., Ctrl+D) from being
// re-interpreted after raw mode is disabled. This fixes a race condition
// where Ctrl+D could close the parent shell over SSH.
process.stdin.pause();

// Restore raw mode state
if (process.stdin.setRawMode) {
    process.stdin.setRawMode(this.wasRaw);
}
```

先暂停输入，避免缓冲数据在恢复后被重新解释。然后把原始模式恢复为进入前的值。第 9 节将 `ui.stop()` 放进 `finally`，让正常完成、取消和异常都能走到清理。

**观察重点**　这里没有取消模型请求的代码。停止 UI 与停止业务是两项独立工作。分别记录等待任务是否退出、退出后命令行能否正常输入。任何一项失败都不能算完成。

---

# 9. 动手实验 · 把组件接到真实终端

## 实验一：找出最后一帧看不见的错误



**建议用时与难度**　10 分钟 · 基础

使用第 6 节的目录。先运行 `node --test panel.test.mts`，再把以下代码保存为 `frames.mts`。

```ts
import { Panel } from "./panel.mts"
import assert from "node:assert/strict"
import { visibleWidth } from "@earendil-works/pi-tui"

const panel = new Panel()
const seen: string[] = []
for (const value of ["版本 ", "5.", "8"]) {
  panel.accept({ kind: "delta", value })
  seen.push(panel.render(40)[1])
}
panel.accept({ kind: "final", value: "版本 5.8.3" })
seen.push(panel.render(40)[1])
assert.deepEqual(seen, ["版本 ", "版本 5.", "版本 5.8", "版本 5.8.3"])
for (const w of [4, 7, 20, 40]) {
  const row = panel.render(w)[1]
  assert.ok(visibleWidth(row) <= w)
  console.log(w, row)
}
assert.equal(panel.answer, "版本 5.8.3")
```

**步骤一**　执行 `node frames.mts`。预览缺了末尾的 .3，最后一帧应能纠正它。记录四个宽度下的字符串。

**步骤二**　在独立实验副本里把 delta 处理从 `+=` 改成 `=`。再次执行。第一次预览仍正确，第二次只剩下 5.，最终消息依然正确。找出哪条断言失败。

**步骤三**　还原改动，改为用窄屏显示结果覆盖 `panel.answer`。再次拓宽后，丢掉的字符无法自动恢复。还原后重新执行两个测试。

| 检查目标 | 观测方法 | 仅看最终截图可能漏掉什么 |
| --- | --- | --- |
| 预览保留已有内容 | seen 的第二项 | 中途文本消失 |
| 最终值完整 | seen 的末项 | 预览正常，最终重复 |
| 尺寸变化可逆 | 重新读取 answer | 宽屏时仍残留省略号 |

## 实验二：把 Ctrl+C 接到等待任务



**建议用时与难度**　15 分钟 · 进阶

这次需要交互终端。把下面的程序存为 `screen.mts`，启动后先不要按任何键。记录整个任务的时间，第二次运行在第一段等待中发出取消。

执行 `node screen.mts`。用 `TuiMainScreen` 保留滚动历史。需要应用控制整个滚动视口时，可以研究 [TuiAltScreen](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-alt-screen.ts)。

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

### 界面错误与执行错误

用同一个 `screen.mts` 做四次对照。每次只改变一项，先猜结果，再恢复默认代码验收。

| 实验 | 操作 | 应观察到什么 |
| --- | --- | --- |
| 正常收尾 | 在交互终端运行并等待 | 先读，再逐段显示版本，最后“完成” |
| 取消 | “读取中”按 Ctrl+C | 显示“已取消”，随后退出 |
| 假取消 | 暂移除 `control.abort()`，只改为更新面板文字并请求重绘 | 任务仍会继续，后续内容将覆盖取消状态 |
| 终端宽度 | 在显示期间缩窄窗口，再恢复 | 仍返回两行，窄屏出现省略号，恢复宽屏后可见完整内容 |

若没法看清窄窗口变化，运行组件测试验证 `visibleWidth`，再临时用 `ui.requestRender(true)` 对照强制绘制。这个命令能帮助定位显示缓存问题；如果任务本身未取消，强制绘制也无法修复迟到结果。

---

# 10. 工程设计思考

## 10.1 谁有责任恢复原来的终端模式？

**为什么要在 finally 中恢复终端？** 沿成功、取消、意外异常三条路径分别读一遍。只把 `stop` 写在成功分支里，后两条路径都会绕过清理。若遇到异常后输入不再回显，应先调查原始输入模式和终端清理，再看面板内容。

## 10.2 怎样定义取消完成？

**为什么不用最后一帧证明任务完成？** 如果取消恰好发生在一次追加之后，用户已经看见前半句，任务却还在等待下一次定时器。示例保留这段预览并显示取消。若产品要求不显示未确认数据，取消时还应清空预览。下一讲会把这个决定写进测试。

## 10.3 为什么不能简单地限流所有事件？

一个进度快照 75% 可以覆盖之前的 50%。两个独立增量“5.”与“8.3”却必须按序拼接。先把事件解释成新的状态，再在显示层合并绘制。若内存不足，还需要考虑对生产端施加流量控制，避免只把积压从屏幕移到队列。

## 10.4 如果用户同时打开两个窗口呢？

同一份执行记录可以被两个视图读取。每个窗口的列宽、滚动位置、焦点都独立。共享上一帧会导致窗口 A 认为 B 的输出已经写到了自己这里。把状态分为任务事实、每个视图的布局、每个终端的前一帧，可以分别重放、重排和清理。

---

# 11. 本讲知识地图

```mermaid
mindmap
  root((终端交互))
    接受输入
      原始模式
      消费与焦点
    维护状态
      追加增量
      替换快照
      丢弃过期更新
    绘制
      列宽和行数
      合并调度
      清理旧行
    收尾
      取消任务
      恢复输入
```

```text
输入处理 → 监听器、焦点、编辑器
事件投影 → 预览、最终消息、按调用 ID 更新
组件绘制 → 取得终端列宽、生成只读行数组
差量输出 → 比较前后帧、写控制序列
运行收尾 → 传递取消信号、停止更新、恢复终端
```

---

# 12. 课后练习 · 给工具状态加第二个观测点

## 12.1 基础理解题

1. 组件返回什么值？宽度参数的单位是什么？
2. 为什么 `raw.length` 不能表示终端列数？
3. 哪个返回值能阻止键盘事件继续传递？
4. `requestRender` 返回后屏幕一定已经更新了吗？
5. 为什么终态必须替换预览？
6. 为什么删除空行也可能需要移动光标？
7. 在原始模式下如何验证 Ctrl+C 生效？

<details>
<summary>基础题答案</summary>

组件返回行数组，宽度按可见列计算。控制序列和宽字符会使字符串长度偏离可见列数。`consume: true` 停止后续处理。绘制请求可以延迟。完整快照用于校正或替换预览，追加会重复。空行同样占位置。取消要同时检查等待中的任务、后续状态和退出后的输入回显。

</details>

## 12.2 架构分析题

让两个窗口共享同一条工具记录，其中一个窗口只有 20 列。谁应该保存未截断的文本？谁应该持有上一帧？如果窄窗口关闭，后台任务一定要取消吗？

<details>
<summary>参考设计</summary>

任务层保存完整数据，窗口持有自己的截断结果和前一帧。关闭窗口首先解除该视图的订阅。任务是否继续由发起任务的宿主决定。测试时保留宽窗口，确认窄窗口消失后它仍可看到后续输出。

</details>

## 12.3 执行过程推演题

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

## 12.4 开放思考题

把第 14 讲的平台评审任务接到面板上。平台超时后“未知”与“拒绝”能否用同一种颜色？如果批准已经过期，界面还应保留原来的批准记录吗？

<details>
<summary>讨论方向</summary>

可用状态文字分别说明缺少证据和明确拒绝，避免只靠颜色传递结果。保留原批准的时间和适用对象，把当前状态改为需重新确认。测试时让旧任务的成功结果迟到，验证新任务没有获得旧的批准。

</details>

---

# 13. 本讲源码阅读清单

| 文件 | 阅读任务 | 自查 |
| --- | --- | --- |
| [交互入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3790-L3812) | 找出工具组件的索引 | 两个并发工具如何区分 |
| [组件和渲染](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui.ts#L1404-L1441) | 标出普通请求合并的条件 | 强制刷新时什么会重置 |
| [主屏比较](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/src/tui-main-screen.ts#L451-L500) | 用三行缩到两行的样本走读 | 谁负责旧末行 |
| [回归测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/tui/test/tui-render.test.ts) | 观察虚拟终端如何读取输出 | 哪些断言可脱离人工截图 |

---

# 14. 本讲总结

事件的顺序决定状态，列宽决定布局，前后两帧决定需要更新的区域。按键进入控制器后，还要让正在等待的工作收到取消信号。把这几步分别记录，才能区分“显示旧了”和“任务还在运行”。

交付一张“事件 → 状态 → 帧”记录表和两次测试记录。第一次改变列宽，第二次在任务中按取消。若只能提交一份截图，补上一条能证明终端随任务正确退出的日志。下一讲将把同样的观测点用于真正驱动的教学运行时。

---

# 15. 下一讲预告

保留 `panel.mts`。接下来我们会移除定时器模拟的成功路径，让同一面板接收来自模型流、权限判断和工具执行的真实程序事件。第一个测试会故意把文件版本改成一个范围。

[进入第 16 讲 ↓](#lesson-16)

<a id="lesson-16"></a>

# 第 16 讲：毕业项目，交付一个能解释答案的 Mini Pi

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第六阶段 · 终端交互与综合实践  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★★

---

## 0. 本讲导读

今天请同伴扮演验收人。他可以更改文件、拒绝读取、打断流，也可以重新打开昨天的报告。你只能用程序记录解释每次输出。

先回到课程开始时的那句提问。

> 请读取当前项目的 package.json，告诉我这个项目使用了哪些依赖。

今天先交付一个范围更小、每一步都可被验证的版本。我们只查 TypeScript 的声明值。答辩时，评审人会问你六个问题。

- 如果版本值从精确版本变成范围，是否有人偷偷把它改回单个版本？
- 文件读取成功，能否推断最终回答真的用了读取结果？
- 策略拒绝时，模型收到的是什么？工具执行了几次？
- 一条看似完整的调用后面紧跟着流错误，是否还能执行？
- 用户取消时，已经显示的半句话怎么办？
- 打开昨天的报告，为什么不应该自动访问今天的文件？

这六个问题将决定哪些值要存进报告、哪些事件只用于临时显示、哪些地方必须在执行前停下来。

### 0.1 学习目标

- [ ] 定义工具执行前必须满足的条件
- [ ] 分别检查预览、答案和保存的证据
- [ ] 用计数证明拒绝和查看报告没有触发新读取
- [ ] 能说明原型和真实 Pi 各自的约束

- [ ] 根据运行记录还原一次成功读取和一次策略拒绝。
- [ ] 指出报告能证明的事实，识别仅有调用配对仍无法发现的错误。
- [ ] 给出从原型替换为 Pi 模块的顺序和可重复运行的验收命令。

### 0.2 本讲学习路线

| 分钟 | 任务 | 检查成果 |
| --- | --- | --- |
| 15 | 确认需求 | 验收矩阵 |
| 40 | 编写运行时 | 成功和拒绝路径 |
| 25 | 生成报告 | 快照与展示 |
| 25 | 注入故障 | 计数和断言 |
| 15 | 复盘 | 模块替换计划 |

---

# 1. 给自己提一个能被证伪的需求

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

## 1.1 毕业验收范围与模块依赖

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

## 1.2 交付物怎样对应前面五个阶段？

```text
final-lab/
├── types.mts、tools.mts       从第 02 讲复制
├── panel.mts、panel.test.mts  复用第 15 讲
├── engine.mts                 决策流、策略、循环、通知
├── report.mts                 摘要与已完成报告
├── engine.test.mts            自动验收
├── demo.mts                   命令行演示
└── edge-cases.mts             在派发前故意制造失败
```

从第 03、04 讲带走的约定是区分增量与完整决定。从第 05–08 讲带走的是消息归属、轮次和取消边界。第 09–12 讲要求我们解释历史和下一次输入的差异。第 13–14 讲要求执行前能给出明确的许可决定。这些约定在本项目里都能找到对应的测试位置，但真实供应商、文件系统写入和跨进程续跑不在基础交付范围内。

---

# 2. 定义请求、工具和观测点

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

## 2.1 先写协议，再读循环

把脚本模型看成一个异步序列。每次 `yield` 让出一项，`for await` 逐项接收，正常返回或抛错会结束这条序列。

| 产出项 | 允许出现的位置 | 能否立刻触发工具 |
| --- | --- | --- |
| delta | 终项之前，可有多次 | 不能 |
| Call | 至多一个终项 | 等待流结束后再检查 |
| Reply | 至多一个终项 | 作为回答，不触发工具 |

做一次排除法。只有 delta 的序列可以显示预览，无法提交答案。Call 后又跟 Reply 的序列看起来信息更丰富，却违反了本原型的规则。需要先验证一轮是否完整，再决定是否接受其中的动作。

## 2.2 从两个方向阅读同一份实现

第一遍只读 `scripted`，标出它何时让出调用、增量和完整回答。第二遍只读 `inspect`，在每个 `await` 后检查一件事：等待这段时间内有没有人可能要求取消？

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

---

# 3. 把输出流变成一次确定的动作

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

## 3.1 在两个请求之间暂停

让脚本先返回调用 r1。在第一次 `log.push(action)` 之后暂停，日志有两条。让策略返回 false，进入生成错误结果的分支。此时没有任何读取函数运行。等到 `log.push(result)`，日志变成三条。

第二次请求的最后两条消息应当形如下面这样。

```json
[
  {"role":"assistant","id":"r1","name":"read","path":"package.json"},
  {"role":"toolResult","toolCallId":"r1","isError":true,"text":"策略拒绝"}
]
```

逐步运行 `scripted`。它先比 ID，再根据 `isError` 选择说明原因的文本，最后逐字发出预览。此处如果盲目调用 `JSON.parse`，失败原因会从“策略拒绝”变成 JSON 语法错误，真正需要解释的信息反而丢掉了。

## 3.2 回放完整生命周期

| 顺序 | 成功路径 | 拒绝路径 | 日志长度 |
| --- | --- | --- | ---: |
| 1 | 提交问题 | 提交问题 | 1 |
| 2 | 收到调用，流仍可能报错 | 同左 | 1 |
| 3 | 流正常结束，记下调用 | 同左 | 2 |
| 4 | 通过策略 | 得到拒绝 | 2 |
| 5 | 读取并记录内容 | 记录拒绝原因 | 3 |
| 6 | 发出版本预览 | 发出解释预览 | 3 |
| 7 | 提交最终回答 | 提交最终解释 | 4 |
| 8 | 保存报告 | 保存报告 | 4 |

只看长度无法区分这两条路径。检查工具计数与第三条消息，能解释为什么第二份报告没有版本号。

---

# 4. 取消发生在哪一行

1. 已完成工具回填后取消，历史里已经发生一次读取。丢弃后来的界面增量不能回滚读取。
2. 策略批准以后，若在 `status` 通知中取消，`throwIfAborted` 位于派发前，应使实际执行次数仍为 0。
3. 如果工具自己长时间阻塞且不接收取消，运行时只能等它返回后再停止继续工作。要尽快收尾，应让工具提供能配合中断的实现。第 08 讲的自定义 `save` 工具实验给出了实际例子。

对照[真实内核的调用准备](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L778)和[执行逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L860)，标注它们怎样把合法参数、取消和错误封装接到下一步。课堂的单工具状态机便于测试；Pi 还有批次、钩子、进度和输出加工。

## 4.1 用一条时间线区分两种取消

```mermaid
sequenceDiagram
    participant C as 控制器
    participant L as 循环
    participant T as 工具
    participant P as 面板
    L->>P: 准备读取
    alt 在派发前取消
        C->>L: abort
        L->>P: 清空并显示已取消
    else 读取完成后取消
        L->>T: 调用 r1
        T-->>L: 返回内容
        L->>P: 第一个预览字
        C->>L: abort
        L->>P: 清空并显示已取消
    end
```

两条路径的最终面板相同。前者计数为 0，后者为 1。再试第三个时刻：如果读函数已开始，取消后才返回，派发后的检查会阻止结果进入后续决策。此时文件读取已经发生，面板没有答案。要解释这种情况，需要额外保存执行记录，单靠成功时才返回的 `log` 无法追查全部中止过程。

---

# 5. 保留完整历史，生成只读报告

保存为 `report.mts`。这里使用两种视图。完整记录可供审计，摘要用于快速查看上次运行记录，需要再次提问时还要决定哪些信息需要更新。只有一条任务时，摘要未必更短。真正的压缩要比较 token 数量和信息损失。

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

---

# 6. 对照完整历史与摘要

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

## 6.1 事件表与持久化表为什么不能混用？

| 观察到的变化 | 进入 Panel | 出现在保存的 log | 可作为何种证据 |
| --- | --- | --- | --- |
| 正在读取 | 是 | 否 | 进入了允许分支，仍可能在派发前取消 |
| 已有 r1 的成功结果 | 本例不直接通知 | 是 | 工具返回的数据 |
| 预览出现第一个字 | 是 | 否 | 脚本开始生成回答 |
| 完整回答 | 是 | 是 | 运行时接受的结论 |
| 取消状态 | 是 | 此路径不会写完成报告 | 用户操作后的界面状态 |

如果审核要求记录拒绝和取消，当前报告能覆盖哪一个？策略拒绝可以被模型正常解释，因而可保存报告。取消会抛出异常，默认演示没有保存完成报告。扩展时应保留单独的操作记录，标明状态和时间，避免把中止记录当成完整答案。

---

# 7. 用测试验收完整路径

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

## 7.1 故意让正确的程序变坏

先复制实验目录。每次只改一行，执行 `node --test engine.test.mts`，记录第一个失败，再还原副本。

| 注入故障 | 预计先失败的断言 | 若没有失败要补什么 |
| --- | --- | --- |
| 回答总写 5.8.3 | 范围版本的答案比较 | 再换一组输入 |
| 拒绝后仍派发 | 拒绝场景的状态或计数 | 统计真实 read 入口 |
| 去掉取消时清空预览 | 首次增量取消后的面板 | 检查 answer 和状态 |
| 打开报告时偷偷再执行 | 仅在复用被计数的工具时可见 | 断开工具依赖，独立进程打开报告 |

最后一行尤其重要。局部计数器只能观察它包装的那一个函数。如果恢复时创建了另一套工具，原计数器不会变化。还要检查 `report.mts` 的导入与调用链，确保恢复没有执行器入口。

---

# 8. 源码精读：把 Mini Pi 的验收条件带回真实 Pi

这次反向读代码。先问“哪条性质必须保留”，再去 Pi 找承担同一职责的位置。画出真实系统接收、允许、记录、继续和保存的边界。

```text
streamAssistantResponse → prepareToolCall → createToolResultMessage
                → AgentSession 的运行后处理 → SessionManager 的记录结构
```

这是五个验证问题的阅读顺序。真实持久化可以发生在事件处理期间，不需要等全部运行结束。


## 8.1 阅读点一：消息结束和模型成功是一回事吗？

源码：[`agent/src/agent-loop.ts` 第 453–465 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L453-L465)

打开流消费代码。先观察 `done` 与 `error` 有没有独立的消息收尾流程，再找已有预览时使用的数组下标。

```typescript
case "done":
case "error": {
    const finalMessage = await result();
    if (addedPartial) {
        context.messages[context.messages.length - 1] = finalMessage;
    } else {
        context.messages.push(finalMessage);
    }
    if (!addedPartial) {
        await emit({ type: "message_start", message: { ...finalMessage } });
    }
    await emit({ type: "message_end", message: finalMessage });
    return finalMessage;
```

两个分支共享终态处理。已有部分消息时替换最后一个位置，否则追加并补发开始事件。两条路径都可以发出 `message_end`。因此消费者必须看最终消息的停止原因。再到 [主循环错误分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L250-L266) 找到不再执行工具的条件。

我们的 `inspect` 用生成器抛错表达失败，失败时清空面板。这是本项目的展示选择。换成真实流时保留错误原因，并给已有片段标明状态，不能把结束事件直接映射成成功报告。


---

## 8.2 阅读点二：策略等待期间取消，允许决定还有效吗？

源码：[`agent/src/agent-loop.ts` 第 735–764 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L735-L764)

在 `beforeToolCall` 前后各放一个断点。让用户在等待批准时取消，再让钩子返回允许。

```typescript
const preparedToolCall = prepareToolCallArguments(tool, toolCall);
const validatedArgs = validateToolArguments(tool, preparedToolCall);
if (config.beforeToolCall) {
    const beforeResult = await config.beforeToolCall(
        {
            assistantMessage,
            toolCall,
            args: validatedArgs,
            context: currentContext,
        },
        signal,
    );
    if (signal?.aborted) {
        return {
            kind: "immediate",
            result: createErrorToolResult("Operation aborted"),
            isError: true,
        };
    }
    if (beforeResult?.block) {
        const result = createErrorToolResult(beforeResult.reason || "Tool execution was blocked");
        if (beforeResult.terminate === true) {
            result.terminate = true;
        }
        return {
            kind: "immediate",
            result,
            isError: true,
        };
    }
```

先准备并校验参数，随后把校验后的参数交给前置钩子。等待结束时先看 `signal`。已经中止会返回立即错误结果。只有仍可继续时才解释阻止决定，阻止还可以携带终止意图。

对照 `allow`。我们的策略同步执行，但观察者在收到状态时仍能触发取消。因此紧邻派发的检查不能因为前面已经检查过就删除。第 9 节的第二项实验专门测试这个间隙。


---

## 8.3 阅读点三：怎样把真实调用和报告中的结果对上？

源码：[`agent/src/agent-loop.ts` 第 933–947 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L933-L947)

从返回值里找出三个值：关联标识、工具名和错误状态。试着把它们对应到教学类型 `Result`。

```typescript
function createToolResultMessage(finalized: FinalizedToolCallOutcome): ToolResultMessage {
    return {
        role: "toolResult",
        toolCallId: finalized.toolCall.id,
        toolName: finalized.toolCall.name,
        // Untyped tools (JS extensions) can return results without content; normalize
        // so the null never enters session history or provider payloads.
        content: finalized.result.content ?? [],
        details: finalized.result.details,
        usage: finalized.result.usage,
        isError: finalized.isError,
        ...(finalized.durationMs === undefined ? {} : { durationMs: finalized.durationMs }),
        timestamp: Date.now(),
    };
}
```

`toolCallId` 从原始调用取得，`isError` 来自最终处理后的状态。Pi 还携带内容块、详情、可选的耗时和时间戳。即使内容缺失也会规范化成数组。一个空数组不能单独证明成功或失败。

教学版只处理文本和单个调用。若要接入图片或多工具，先按调用 ID 建索引，再按内容类型决定怎样展示。把最后一条工具消息永远当成目标结果，会在并行任务里引用别的文件。


---

## 8.4 阅读点四：为什么第一次运行结束时还不能关掉界面？

源码：[`coding-agent/src/core/agent-session.ts` 第 2062–2073 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2062-L2073)

假设界面在第一次 `agent_end` 后立即停止订阅。沿着下一段代码寻找所有重新启动内核的路径。

```typescript
try {
    await this.agent.prompt(messages);
    while (!this._agentRunAbortRequested) {
        if (await this._handlePostAgentRun()) {
            if (this._agentRunAbortRequested) break;
            await this.agent.continue();
            continue;
        }
        if (this._agentRunAbortRequested || !(await this._runBeforeSettleBoundary())) break;
        if (this._agentRunAbortRequested) break;
        await this.agent.continue();
    }
```

首次 `prompt` 返回以后，会话仍检查后处理和最终收尾前的工作。两处都可能触发 `continue`，还要再次检查取消。若界面已经解除订阅，用户看不见后续运行产生的更正。

教学版 `inspect` 只完成一个固定任务。迁移时应把低层运行记录和会话收尾分开，等会话的 `agent_settled` 等合适边界再结束交互。即便会话已收尾，仍要独立检查读取是否成功。


---

## 8.5 阅读点五：重新打开报告，为什么与恢复分支不同？

源码：[`coding-agent/src/core/session-manager.ts` 第 1247–1257 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1247-L1257)

在这十几行里找三个不同的标识。注意第三个标识位于传入的消息里，只有工具相关消息才需要它。

```typescript
appendMessage(message: Message | CustomMessage | BashExecutionMessage): string {
    const entry: SessionMessageEntry = {
        type: "message",
        id: generateId(this.byId),
        parentId: this.leafId,
        timestamp: new Date().toISOString(),
        message,
    };
    this._appendEntry(entry);
    return entry.id;
}
```

`entry.id` 标识记录，`parentId` 指向此前的叶节点，工具结果内部的 `toolCallId` 关联调用。前两者构成历史路径，第三个表示动作与结果的对应关系。若用户回到旧分支，记录的父节点决定哪些消息属于当前路径。

`report.json` 存的是线性数组。`restore` 只能检验末尾三条消息并展示旧结论。它没有分支身份、待恢复的动作和当前授权。若需求变成“从两天前的分支继续”，复用第 12 讲的活动路径构建，不能把报告文本当作今天重新读取的事实。

---

# 9. 动手实验 · 交付演示与故障复盘

## 实验一：成功、拒绝与只读恢复



**建议用时与难度**　10 分钟 · 基础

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

## 实验二：派发前取消与终项后断流



**建议用时与难度**　15 分钟 · 进阶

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

### 实验记录表

| 故障位置 | 异常 | 真实 read 次数 | 最后状态 |
| --- | --- | ---: | --- |
| 收到“正在读取”时取消 | AbortError | 0 | 已取消 |
| 调用项后抛错 | 模拟连接中断 | 0 | 运行失败 |
| 对照第 7 节首个增量时取消 | AbortError | 1 | 已取消 |

前两条计数相同，错误原因不同。第一条和第三条状态相同，计数不同。用这三个例子检查自己的日志能否回答“有没有执行过”和“为什么没有完成”两个独立问题。

---

# 10. 工程设计思考 · 从教学原型换回真实模块

## 10.1 是否应该自动重新执行失败的工具？

先看错误发生在派发前还是派发后。已知请求未执行，可以在满足权限和重试条件后再次尝试。若超时发生在操作发出之后，结果可能未知。只读查询和写入操作的处理不同。后者要先向服务核对实际结果，避免重复操作。

## 10.2 报告里保存多少信息才合适？

如果用户只关心声明版本，整份私有配置可能包含多余数据。本例把虚拟文件存入日志，便于逐项验收。接真实文件时，先约定可保留的字段和期限。摘要中的路径也可能敏感。为测试记录格式，使用专门构造的样例。

## 10.3 换成真实模型还能断言逐字相同吗？

脚本模型的措辞固定，可以直接比较字符串。真实模型可能给出等义回答。保留确定性的运行时断言，如权限拒绝后零派发、结果配对、没有未完成消息。对内容另做字段提取和证据核对，避免把一次措辞变化误判成运行时故障。

## 10.4 应该先替换哪个模块？

任选一条作为拓展，保留既有测试的行为约束。每替换一层先做对照实验，再改下一层。

1. **模型与工具。** 用第二阶段的 Faux Provider 和第三阶段的 Agent 代替脚本，输入仍是两条模拟响应。沿用第 10 讲的可替换后端做法，用 `createReadTool` 接入读取，验证拒绝后没有执行后端。
2. **会话与扩展。** 用第四阶段的活动分支与压缩记录替换单份报告，用第 13 讲的扩展替代 `allow` 回调。模拟用户改主意，检查分支恢复不复用错误的授权。
3. **交互终端。** 将 `demo.mts` 的观察者改为更新 `Panel` 后调用 `ui.requestRender()`，复用第 15 讲的控制器。用带延迟的脚本流为人工取消留出时间。观察取消后有无迟到回答。真实 SDK 要分开处理 `agent_end` 和 `agent_settled`。

---

# 11. 本讲知识地图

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

---

# 12. 课后练习与答辩

## 12.1 基础理解题

1. `Part` 一共有哪三类值？
2. 为什么在调用模型时复制日志？
3. 一轮允许多少个终项？
4. 什么时候会生成带 ID 的策略错误？
5. 取消后旧的预览在哪里清理？
6. `readOK` 能验证答案里的版本号吗？
7. 哪个函数在恢复时只读取报告？

<details>
<summary>参考答案</summary>

增量、调用、回答。复制用于隔离脚本对日志对象的修改。正常结束时必须恰有一个终项。策略返回 false 且没有中止时生成错误结果。`inspect` 的异常分支发送空的 final。`readOK` 只反映工具结果。`restore` 读取已保存文件并调用 `summarize`。

</details>

## 12.2 架构分析题

把需求换成“读取两个工作区的版本并比较”。两个工作区都存在 `package.json`。怎样修改现有查询、授权和报告逻辑？

<details>
<summary>参考设计</summary>

给调用增加工作区标识。由宿主将已授权的工作区映射到隔离的根目录，工具再解析相对路径。分别保留两个调用 ID、工作区和版本。报告按 ID 匹配两次结果，遇到一侧拒绝时只给出可确认的值。现有摘要只检查最后一次调用，必须修改并增加交叉错配测试。

</details>

## 12.3 执行过程推演题

第一次请求让出 r1 后正常结束，工具读取成功。第二次请求先让出增量，又让出同一个 r1，随后正常结束。预测面板、工具计数和报告。

<details>
<summary>逐步推演</summary>

第一次读取计数为 1。第二次增量只能进入预览。流关闭后，重复 ID 检查会抛错，异常路径清空预览并显示运行失败。工具不会执行第二次，调用方拿不到成功日志，因此这次不会保存新报告。

</details>

## 12.4 开放思考题

先让同伴删除一个条件，保留其他代码。你要靠测试定位缺失的约束。接着回答四个问题。为何不能一看到调用项就执行？为什么本地调用 ID 集合不能保障跨进程重试安全？什么时候只保存答案就够了？用哪两种相互独立的证据判断成功？

<details>
<summary>答辩问题与参考答案</summary>

1. 为什么要等流结束才执行？终项之后仍可能出现错误或额外数据。先执行会让不完整的响应产生实际影响。
2. 为什么按 ID 去重仍无法保证写操作只发生一次？进程内集合在重启后丢失，文件写入和日志落盘之间还可能崩溃。应记录操作意图、核对真实状态，并为不确定结果安排恢复策略。
3. 能把 `answer` 代替完整历史吗？若只为了展示旧报告可以，但调查来源时还需要原始请求和工具结果。恢复对话时也必须保留授权边界和未解决的问题。
4. 应当用什么证明任务成功？核对结果与文件值、调用次数和终态。界面停止刷新只能说明展示行为。

</details>

---

# 13. 本讲源码阅读清单

对照 [Agent Core 工具测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L358-L452)、[会话运行收尾](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082) 和 [SDK 最小示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/01-minimal.ts)。这些入口分别验证执行、恢复控制和应用装配。课堂的 `allow` 函数、`Notice` 与 `report.json` 都是教学接口，并非 Pi 的扩展或会话格式。

从官方工具测试里选一个断言，找出原型中的对应断言。再从会话代码里选一个原型没有的能力，例如自动继续，说明接入后哪条关于结束的判断需要重写。最后看 SDK 如何创建会话，列出切换真实模型才需要的配置。

---

# 14. 本讲总结

| 老师问什么 | 你可以当场展示 |
| --- | --- |
| 答案为什么可信？ | 更换样例版本，观察回填、最终消息和报告同时改变 |
| 权限放在哪里？ | 给出调用前策略位置，演示拒绝结果有原 ID、计数为 0 |
| 中止和失败怎么区分？ | 对比耗时、错误和取消后的面板终态 |
| 历史可恢复到哪里？ | 打开已存快照，说明活动分支和跨进程继续的能力边界 |
| 要增加一个供应商，改哪些文件？ | 指向模型流接口，说明组件、工具和会话何处复用 |

若还想提高覆盖率，先对照各阶段的失败样例。模型层看第 04 讲截断，运行时看第 07–08 讲并发与取消，会话层看第 11–12 讲压缩和历史，扩展层看第 13–14 讲拒绝与过期证据，显示层看第 15 讲终端模式恢复。每个新增场景都记录一项状态断言和一项事件或次数断言，方便分层定位。

**结课交付。** 交一张组件关系图、可以从新目录运行的源文件、一份含命令和实际输出的验收表、一次故障复盘。最后重新回答第 01 讲的提问。请指出哪条调用获得数据，哪条消息携带证据，哪项断言证明模型确实使用了这份证据。

---

# 15. 结课后的下一次迭代

回到第 01 讲，再回答一次“这个项目使用了哪些依赖”。目前毕业项目只核对单个版本。下一次迭代可以增加 `dependencies` 和 `devDependencies` 两列，给每个字段附上证据来源。测试至少覆盖同名依赖、缺少字段、版本范围和拒绝读取。最后向同伴解释，为什么即使列出了全部声明，仍不能断言机器上安装的确切版本。

---

[上一节 · 第 14 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/05-extensions.md#lesson-14) · [下一节 · 回到课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md)
