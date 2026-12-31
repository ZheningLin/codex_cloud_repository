# 第三阶段 · 让模型、工具和用户输入协同工作

如果让运行时只记录一句“已读取文件”，你无法判断文件究竟读过没有，也无法知道模型是否收到了结果。本阶段分四讲，每讲安排两组主实验。我们会沿着一次项目检查记录请求、工具执行和回答，再逐步加入并发、用户修正和取消。

| 讲次 | 关键问题 | 动手产物 |
| --- | --- | --- |
| [05](#lesson-05) | 运行时现在在忙什么？ | 状态观察器 |
| [06](#lesson-06) | 为什么还有下一次模型请求？ | 自写双层循环与内核事件对照 |
| [07](#lesson-07) | 三个工具先后返回，如何保证结果没串？ | 临时项目和可控制执行次序的并发测试 |
| [08](#lesson-08) | 用户改主意了，哪一步能响应？ | 队列与取消实验 |

继续使用[第二阶段的实验环境](02-models.md)。在同一目录按顺序新建下列 `.mts` 文件。第 06、07 讲各有一个脚本会导入本讲前面写好的模块。我们使用 Pi v1.12.0、模拟模型和受控的样本数据，第 07 讲还会创建并自动清理一个临时项目。所有实验都无需登录。这里不启动终端应用，因而不会出现应用层的 `agent_settled`。

<a id="lesson-05"></a>

# 第 05 讲：Agent 对象与状态管理

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★☆☆

---

## 0. 本讲导读

第 04 讲里，我们已经可以从模拟流式服务接收工具参数、文本增量和最终消息。把这个消费者接到编辑器里，用户发来一句话。

> 读一下 package.json，告诉我 TypeScript 的声明版本。

你先后收到两次模型流的结束事件。第一次，模型说它需要读取文件。第二次，模型回答 `^6.0.0`。如果每收到一次 `done` 就把按钮从“停止”改成“发送”，用户会在什么时刻看到第一个可以点击的按钮？

这个小问题会把我们从一条模型流带到整个 Agent 的生命周期。

你正在实现一个 IDE 侧栏。上面显示“助手正在回复”，中间逐字显示内容，下面有一个“发送”按钮。测试同事报告了两个问题。

> 回答已经显示完了，立刻发送第二个问题却提示上一次还在执行。切换到另一个项目再回来，助手把一行消息显示了两次。

如果只看模型服务的日志，两个请求可能都很正常。我们需要找到是谁持有状态、谁更新状态，以及“忙碌”究竟持续到什么时候。

### 0.1 学习目标

- [ ] 给模型配置、完成历史、临时草稿和工具状态分别确定生命周期。
- [ ] 解释为什么 `AgentMessage` 与送给模型的 `Message` 可以不同。
- [ ] 在用户消息、工具和监听器的不同阶段预测 `AgentState` 的值。
- [ ] 根据历史最后一条消息选择 `prompt()` 或 `continue()`。
- [ ] 用取消信号中断一次续跑，验证下一次输入使用新信号。
- [ ] 写出能区分“模型结束”和“Agent 空闲”的自动化测试。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 从两条流回到同一次任务 | 10 min |
| 第二部分 | 划分配置、历史与临时状态 | 15 min |
| 第三部分 | 把模型事件变成可观察的 Agent 状态 | 15 min |
| 第四部分 | 手推生命周期，试验继续、取消和重入 | 20 min |
| 第五部分 | 对照源码定位状态更新 | 20 min |
| 第六部分 | 两次实验与故障复盘 | 40 min |

### 0.3 准备一个能离线运行的 Agent

继续使用第 03、04 讲的 `model-lab`。从本讲开始，我们把第 02 讲自己写的 `run` 暂时放在一边，使用 `@earendil-works/pi-agent-core` 的 `Agent` 驱动同一个检查任务。上两讲的 `pi-ai` 仍然负责提供模型流。

若单独阅读本讲，准备 Node.js 24（最低 22.19），在新目录里安装下面三个包。已安装相同版本的读者可以跳过。

```bash
mkdir model-lab
cd model-lab
npm init -y
npm install --ignore-scripts --save-exact @earendil-works/pi-ai@1.12.0 @earendil-works/pi-agent-core@1.12.0 @earendil-works/pi-schema@1.12.0
```

本讲有三个独立文件。第 7 节的 `05-lifecycle.mts` 让一次恢复的运行恰好停在模型请求入口。第 9 节的 `05-state.mts` 逐事件观察一次真实的工具调度，`05-projection.mts` 比较本地历史与发给模型的消息。模型使用内存脚本，不需要 API Key。只有标明文件名的完整代码需要保存。

---

# 1. 一条模型流结束之后，还有谁在工作？

## 1.1 先给发送按钮接一个事件

设想你已经从第 04 讲拿到模型流。下面是一个很容易写出来的界面处理片段。`view` 代表你的界面。

```typescript
for await (const event of stream) {
    if (event.type === "text_delta") view.append(event.delta)
    if (event.type === "done") view.enableSend()
}
```

对一句“你好”，它可能恰好能用。现在把任务换成读取文件，先沿时间轴走一遍。

```text
模型请求一     start → toolcall_start → … → toolcall_end → done(toolUse)
本地程序                                                   ↓
              查找 read → 检查参数 → 读取文件 → 保存 toolResult
模型请求二                                                   ↓
              start → text_start → … → text_end → done(stop)
```

第一条流结束时，模型已经把 `read("package.json")` 表达清楚了。此时读取函数甚至可能还没开始工作。界面却已经让用户提交下一项任务。这个缺陷和参数解析是否正确毫无关系。

## 1.2 改成等待最后一条助手消息呢？

再把按钮的判断改成“收到助手消息，而且里面有文字”。模型可能先说“我来检查”，随后在同一条消息里给出工具调用。即使这一条消息只有答案，上一讲的消费者也只能确认模型完成了一次响应。保存统计、通知其他观察者等动作可能还没结束。

现在换一张时间轴，跟踪用户的这一次工作。

```mermaid
sequenceDiagram
    actor U as 用户
    participant A as Agent
    participant M as 模型服务
    participant T as read 工具
    participant V as 界面和记录器
    U->>A: prompt 查询版本
    Note over A: isStreaming 变为 true
    A->>M: 第一次请求
    M-->>A: done，toolUse
    A->>T: 读取 package.json
    T-->>A: 返回清单
    A->>M: 第二次请求，带回结果
    M-->>A: done，stop
    A->>V: agent_end
    V-->>A: 最后一个监听器处理完毕
    Note over A: isStreaming 变为 false
    A-->>U: prompt 完成
```

一个有意思的现象是，读取本地文件时，模型可以完全没有数据传输，但 `agent.state.isStreaming` 仍然为真。在这里，它描述整个底层运行是否仍在处理工作。

## 1.3 我们真正想知道的三个问题

| 界面上的问题 | 观察什么 | 不能单凭什么判断 |
| --- | --- | --- |
| 当前这段文字要继续刷新吗 | `message_update`、`message_end` | 是否已经出现句号 |
| 哪个工具还在处理 | `pendingToolCalls` 中的调用编号 | 历史里有没有同名工具 |
| 此刻可以给这个 Agent 再发一条独立请求吗 | 是否仍有活动运行，外层等待何时完成 | 模型的某一次 `done` |

本讲只讨论同一个内存 Agent。第 09 讲会把应用会话加回来。那时底层运行结束后，应用还可能继续恢复任务。

---

# 2. 哪些状态应当保留，哪些应当丢弃

假设你在写一个项目检查面板。顶端显示当前模型，中间展示对话，下方显示“读取中”的文件名。用户切换到另一个项目，再切回来时，希望看到原来的对话。你会把所有字段放进同一个对象吗？

先画两条时间线。一条跨越整个页面存在期间，保留项目各自的聊天记录。另一条只持续到当前任务结束，记录还有哪些调用没处理完。它们在页面上一同出现，但寿命不同。

```text
时间         开始提问       工具执行        收到回答       再次提问
对话记录     用户问题    →  工具请求与结果 →  最终回答    →  追加新问题
临时预览     空          →  清空或刷新     →  清空        →  下一条草稿
活动调用     空集合      →  含 read-1      →  空集合      →  新的调用 ID
取消信号     创建 A      →  仍使用 A       →  释放 A      →  创建 B
```

如果把旧的取消信号随历史一起恢复，刚创建的新请求就可能一开始便被取消。如果把最后一个增量当成已经完成的助手消息存入历史，重建时可能遗漏后半句。**读取状态之前先确认它属于哪个生命期。**

本讲的 `Agent` 对象负责内存里的执行状态。页面怎样长期保存、何时在磁盘恢复，留到应用层的第 12 讲。在这里，切换项目可以先用“两个 Agent 各有一份自己的消息数组”来建模。

## 2.1 在同一项目里重试一次

假设第一次检查 `package.json` 时用户主动停止，第二次重新发起检查。历史中可能希望保留第一次取消的事实，但第二次工具不应该沿用第一次发出的取消信号。

| 状态 | 第二次运行时怎样处理 | 理由 |
| --- | --- | --- |
| 当前模型 | 可沿用，也可明确重新选择 | 配置具有跨轮意义 |
| 已完成的对话 | 按需要继续使用 | 记录先前目标和证据 |
| 正在显示的增量文字 | 为新消息重新建立 | 两个运行可能恰好都从第 0 块开始 |
| 取消控制器 | 创建新的实例 | 已取消的信号不能当作全新运行的信号 |
| 未完成的工具 ID | 由新运行重新维护 | 恢复时需要单独调查旧操作是否生效 |

## 2.2 为什么还需要把一部分信息留在 AgentState 之外？

你可能打算把所有东西都放进一份 `state`，这样界面刷新时读它一次就够了。现在试着回答几个问题。

- 切换项目后，刚才的订阅函数还应该继续接收事件吗？
- 刚才那次请求的取消控制器能否写入文件，明天恢复使用？
- 正在执行的工具有哪些，与用户排队要求下一步做什么，是同一张清单吗？

第一个问题需要管理订阅关系。第二个问题涉及一次运行在本进程里的资源。第三个问题需要两种独立的数据结构。把它们统称为“状态”可以帮助讨论，但读代码时仍要找到各自的持有者。

| 需要的信息 | 从哪里取得 |
| --- | --- |
| 消息、草稿和待处理工具编号 | `agent.state` |
| 当前运行是否收到取消 | `agent.signal?.aborted` |
| 是否有尚未取走的排队消息 | `agent.hasQueuedMessages()` |
| 如何移除某个监听器 | 保存 `agent.subscribe(...)` 返回的函数 |
| 当前这次工作何时结束 | 在外层等待 `prompt()`、`continue()` 或 `waitForIdle()` |

空闲时 `agent.signal` 可以是 `undefined`。若要复盘取消，需要在运行期间取得当次信号，或在回调中保存当时的布尔值。

---

# 3. Agent 对象为循环增加了什么

把第 02 讲的程序想象成一个函数，输入消息数组，输出新的消息数组。某个网页希望在它运行时显示进度，同时允许取消和追加输入。这时你需要一个长期存在的对象，才能在函数尚未返回时找到本次运行的信号、消息和监听器。

```text
Agent 实例
├── 可跨次使用的配置           模型、工具、转换函数
├── 当前会话中的消息           已完成的记录
├── 本次运行控制               activeRun、取消信号
├── 等待处理的用户输入         steering、follow-up
└── 接收通知的组件             监听器集合
```

函数定义“怎样完成一段工作”，对象提供“当前这段工作是谁、进展到了哪里、还能做什么”的入口。因此只想验证主循环时，测试可以直接向低层函数传入事件回调。实现有状态的终端工具时，`Agent` 已经替你协调这些职责。

## 3.1 从上一讲的调用入口接入 Agent

上一讲创建一条流时，程序自己选择模型、构造上下文，然后遍历事件。在 Agent 中，我们把创建流的能力交给构造函数。先看第 9 节实验的骨架，省略响应脚本与工具定义。

```typescript
const agent = new Agent({
    initialState: {
        model: f.getModel(),
        tools: [read]
    },
    streamFn: (model, context, options) =>
        models.streamSimple(model, context, options)
})
```

这里的 `f` 是第 03 讲用过的模拟服务句柄，`models` 是已经注册该服务的集合。`f.getModel()` 返回模型描述。`streamFn` 才是运行时每次需要模型时实际调用的函数。

如果把 `streamFn` 改成返回上一讲模拟流式服务的同类事件流，只要履行相同的输入输出约定，状态观察器就可以继续使用。后面的实验选择 Faux Provider，便于给每次请求预先安排一条确定的响应。

## 3.2 订阅一次，后面的每次运行都会收到事件吗？

```typescript
const off = agent.subscribe((event, signal) => {
    console.log(event.type, agent.state.isStreaming, signal.aborted)
})

try {
    await agent.prompt("查版本")
} finally {
    off()
}
```

逐行读这段使用方式。

1. `subscribe` 在实例的监听器集合里注册一个函数。第二个回调参数是此次运行的取消信号。
2. `prompt` 启动工作。回调可能运行很多次，状态随着事件变化。
3. 离开视图时调用 `off`。若把它留到下一个页面才处理，那么旧界面在离开后仍可能收到新事件。

这里的 `await agent.prompt(...)` 完成后得到的是 `void`。想取答案，读取助手消息并检查停止原因。想连续显示变化，订阅事件。我们会分别做这两件事。

---

# 4. 一张事件驱动的状态图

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

## 4.1 为什么监听器读到的状态已经更新了？

假设 `tool_execution_start` 对应的 ID 是 `read-1`。心里演算下面两个顺序。

```text
顺序 A    通知界面 → 把 read-1 放进 pendingToolCalls
顺序 B    把 read-1 放进 pendingToolCalls → 通知界面
```

顺序 A 要求每个界面自行记住“刚刚通知的调用尚未进入状态”。顺序 B 让界面拿到事件之后可以直接借助状态渲染。Pi 使用后者。代价是观察者如果想知道事件发生前的值，需要自己保存上一份快照。

## 4.2 把第 04 讲的一次增量放大

模型流一次送来一个增量。假设服务把 `^6.0.0` 分成两段，先送 `^6.`，再送 `0.0`。以下只写关键字段，实际分片边界不固定。

```text
模型事件        text_delta，contentIndex=0，delta="0.0"
Agent 事件      message_update
                ├─ assistantMessageEvent.delta = "0.0"
                └─ message.content[0].text     = "^6.0.0"
AgentState      streamingMessage 的文本已经是 "^6.0.0"
```

一条事件同时提供两类数据。前者是**这次增加的部分**，后者是**到目前为止的整条消息**。一个界面如果每次都把后者追加到尾部，会显示 `^6.^6.0.0`。可以只追加增量，也可以用当前草稿覆盖同一个预览位置。

接着是 `message_end`。原来预览的位置应该被完成项接替。若保留旧预览，再从 `state.messages` 绘制一份完成项，就会复现导读里的“回答出现两次”。

## 4.3 从状态快照中看出发生了什么

把下面这段记录放进事件监听器里。它是第 9 节观察器的最小形式。

```typescript
const state = agent.state
const snapshot = {
    busy: state.isStreaming,
    history: state.messages.map(m => m.role),
    draft: state.streamingMessage?.role,
    pending: [...state.pendingToolCalls]
}
```

为什么不直接 `snapshots.push(agent.state)`？看 [state 访问器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L285-L292)，返回的是实例正在维护的对象。把同一个对象保存十次，运行结束再展开，前面九份也可能显示最终状态。这里立刻提取角色、布尔值和 ID，既能还原那一刻，也不必复制用户文件。

---

# 5. 同一个问题为什么有三种记录

想象用户在终端里已经选中了 `package.json`，界面先记了一条“当前高亮行号为 12”的本地通知，用户接着输入“检查第一个依赖”。这时可能有三份互相有关、内容并不完全相同的记录。

| 位置 | 数据示意 | 谁需要它 |
| --- | --- | --- |
| `agent.state.messages` | 系统指令、本地通知、用户输入 | 应用和有状态的 Agent |
| 当前轮次的 `AgentContext` | 消息快照以及带 `execute` 的工具实现 | Agent Loop |
| 转换后的模型请求 | 系统指令、被允许发送的用户输入及工具声明 | 模型服务 |

[AgentMessage 的类型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L358-L381) 可以表示上层的自定义消息。`Message` 只包含模型层定义的角色。`convertToLlm` 就像一道转换关口。以本地通知为例，至少有三种可选策略。

- 高亮行号与问题无关，直接丢弃这一条通知。
- 用户说“解释选中的这段”，应用取得授权后把选中内容转换为用户输入的一部分。
- 选择内容无法读取，应用先提示用户补充信息，不在后台猜测。

模型看到的信息越少，有时越难完成任务。把整份 UI 状态都传给模型，又会带入无关或敏感信息。转换规则要能说明任务依据来自哪里，并为每类本地记录明确设置预期。

## 5.1 实际输入从字符串到消息数组

当你执行 `await agent.prompt("查版本")`，输入字符串会经过一次包装。下面只显示与理解转换有关的字段。

```json
{
  "role": "user",
  "content": [
    {"type": "text", "text": "查版本"}
  ],
  "timestamp": 1
}
```

时间戳 1 是示意值。若你的日志器只处理 `typeof content === "string"`，它就会漏掉这次输入。反过来，用户消息也可能直接使用字符串内容。分支判断要看实际类型，不能只依靠角色。

这条消息和一个自定义通知的差异也很直观。自定义通知可能只有 `role`、`text` 和 `timestamp`，根本没有标准内容块。应用要明确决定它是否应该转换成模型可理解的消息。

## 5.2 一条本地通知能否出现在模型输入里？

看下面两份数据，假设应用已经声明 `notification` 这种自定义角色。

```json
[
  {"role":"notification","text":"当前高亮行 12","timestamp":1},
  {"role":"user","content":[{"type":"text","text":"请检查依赖"}],"timestamp":2}
]
```

如果行号只供编辑器展示，转换后的输入只剩一项。

```json
[
  {"role":"user","content":[{"type":"text","text":"请检查依赖"}],"timestamp":2}
]
```

这里省略系统提示和工具。默认转换如何认识这两项？沿 [AgentMessage 的定义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L372-L381) 找到下面一行。

```typescript
export type AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages];
```

先读竖线左侧。所有模型消息都可以保存在 Agent 里。再读右侧。应用可通过声明合并，把编辑器事件等本地记录加入联合类型。多出来的消息在进入模型时必须有明确去向。

[agent.ts · 39-47 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L39-L47)

```typescript
function defaultConvertToLlm(messages: AgentMessage[]): Message[] {
    return messages.filter(
        (message) =>
            message.role === "system" ||
            message.role === "user" ||
            message.role === "assistant" ||
            message.role === "toolResult",
    );
}
```

对着列表逐项代入。`notification` 与四种角色都不相等，筛选掉。`user` 命中第二个条件，保留。这个函数返回一个新数组，本地历史仍有两项。

**反过来想。** 如果用户问的是“解释我选中的行”，仅仅把通知过滤掉会丢失重要线索。应用首先要取得允许发送的选中内容，再把必要信息转换成模型理解的消息。传入一个行号，无法让远程模型自动看到本地文件。

## 5.3 转换和保存会不会互相影响？

```mermaid
flowchart LR
    A["Agent 历史，2 条"] --> B["循环快照，2 条"]
    B --> C["可选 transformContext"]
    C --> D["convertToLlm"]
    D --> E["本例模型消息，1 条"]
    E --> F["streamFn"]
    F --> G["助手回答"]
    G -->|"消息结束事件"| H["本地历史，3 条"]
```

这里没有压缩，也没有自定义的上下文变换。若观察到模型入口有 1 条、本地最后有 3 条，不要直接判定“模型丢了两条消息”。一条是只供本地展示的通知，另一条是本次请求发出后才生成的回答。比较长度时必须对齐时间点。

---

# 6. 一次 prompt 的完整生命周期

```mermaid
sequenceDiagram
    actor U as 用户
    participant A as Agent
    participant L as Agent Loop
    participant V as 订阅者
    U->>A: prompt 查版本
    A->>A: 规范化输入并建立本次运行
    A->>L: 传入上下文快照和事件回调
    L-->>A: message_start 与增量
    A->>V: 状态更新，通知绘制
    L-->>A: message_end
    A->>V: 完成项进入历史
    L-->>A: agent_end
    A->>V: 等待最后的监听器
    V-->>A: 监听完成
    A->>A: finishRun 清理
    A-->>U: 可以提交下一次工作
```

## 6.1 第一步：检查运行是否重入

`prompt` 入口检查当前是否已有活动运行。对于裸 `Agent`，在运行中再次直接提交会被拒绝。若需要在当前工作中追加消息，应使用第 08 讲介绍的队列接口。

## 6.2 第二步：建立此次运行的临时资源

新建取消控制器，建立空闲等待者所需的 Promise，清理上一次错误和临时输出。此时 `isStreaming` 可以已经为真，尽管第一条模型事件还没有到达。这个名字容易使人误认为它仅覆盖网络传输期间。

## 6.3 第三步：给循环一份上下文快照

取出消息和工具的数组副本。若在执行过程中替换原有数组，已经存在的快照并不会因为顶层引用改变而自动换成新数组。但是，多份浅拷贝里仍然可能指向同一个消息对象。后面修改对象内部字段时必须慎重。

## 6.4 第四步：事件驱动状态更新

沿 [processEvents](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L581-L628) 对照以下四件事。

1. `message_start` 和 `message_update` 更新临时消息。每个增量都写入完整历史会重复计入同一句话。
2. `message_end` 清空临时消息，将完成的消息放进 `messages`。此时读取最近历史项即可获得完整结果。
3. `tool_execution_start` 增加待处理 ID，`tool_execution_end` 删除 ID。集合为空只能说明当前没有待处理调用，后续模型请求仍可能产生新的调用。
4. 状态更新后，框架逐个 `await` 监听器。慢监听器会推迟后续流程。回调里如果等待同一 Agent 的 `waitForIdle()`，就会形成相互等待。

## 6.5 第五步：释放本次运行

收到最后一个事件后，内核还要等待监听器返回。`finishRun` 再清理忙碌标记、临时消息和未完成 ID，并唤醒空闲等待者。界面应从回调之外等待这段流程，避免监听器等待自己。

## 6.6 把控制权交还给用户之前，先看最后一条消息

第 02 讲里 `run` 返回 `{answer, turn, history}`。现在用户直接操作 `Agent`，想在命令行输出一行回答，怎么办？

```typescript
await agent.prompt("查版本")
const last = agent.state.messages.at(-1)
if (last?.role === "assistant" && last.stopReason === "stop") {
    const text = last.content
        .filter(block => block.type === "text")
        .map(block => block.text)
        .join("")
    console.log(text)
}
```

这段示意只处理普通文本完成路径。若底层收到错误助手消息，`prompt` 仍可能正常结束，应用还要检查 `stopReason`、`errorMessage`。若本轮被要求在执行工具后停止，末项还可能是一条 `toolResult`。能再次提交、获得一条完整回答、文件读取成功，需要分开判断。

---

# 7. 怎样判断当前允许哪些操作

## 7.1 时间点快照

在订阅函数里，按事件分别记录以下列。表格对应当前示例，假设初始历史为空，且没有额外系统消息和工具。

| 时点 | 完成历史的角色 | 临时消息 | `isStreaming` | 还能否启动新的 `prompt` |
| --- | --- | --- | --- | --- |
| 提交前 | 空 | 无 | false | 可以 |
| `agent_start` | 空 | 无 | true | 暂停 |
| 用户 `message_end` | user | 无 | true | 暂停 |
| 助手 `message_update` | user | 助手草稿 | true | 暂停 |
| 助手 `message_end` | user、assistant | 无 | true | 暂停 |
| `agent_end` 监听器内 | user、assistant | 无 | true | 暂停 |
| 等待结束 | user、assistant | 无 | false | 可以 |

这里为什么不统计 `message_update` 的次数？同一句话可被分成不同数量的增量。用事件数量推断历史长度会得到不稳定的结果。每次 `message_end` 后恰好新增一个完成项，更适合做回归检查。

稍后做第 9 节实验一时，留意 `off()`。如果页面每次切换到前台都注册一个新回调，但从不取消订阅，第二次进来时同一条消息就可能显示两次。调试时检查回调注册生命周期，在视图销毁或切换 Agent 时释放旧订阅。

## 7.2 继续一次运行的前置条件

| 当前条件 | `continue()` 的处理 | 合适的操作 |
| --- | --- | --- |
| 同一 Agent 正在运行 | 拒绝重入 | 调整方向用 steering，追加任务用 follow-up |
| 空记录或只有系统消息 | 没有待继续的任务 | 用 `prompt` 提出问题 |
| 末尾是一条尚未处理的用户消息 | 从现有记录发起续跑 | 避免重复插入用户输入 |
| 末尾是已记录的工具结果 | 继续让模型消费结果 | 检查调用与结果是否配对 |
| 末尾是助手消息且有排队输入 | 优先消耗 steering，再考虑 follow-up | 核实队列里究竟等待着什么 |
| 末尾是助手消息且队列为空 | 抛出无法继续的错误 | 明确提交下一个问题 |

这里说的是底层 `Agent` 的公开接口。上层应用对用户输入还有自己的预处理和排队策略。阅读 [continue 的分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L397-L425) 时，注意它并没有对所有自定义消息逐一验证语义。应用定义了新的本地消息类型，就应同时定义恢复时的处理规则。

有一个常见业务错误。页面恢复后先把最后的用户消息放进历史，又用相同文字调用 `prompt`。这会引入两条用户消息。若已经确认恢复点的最后一条用户消息尚未处理，可以考虑从记录继续。若历史停在完整的助手回复上，用户又有新要求，应将新要求作为新输入。先确定“已有记录最后一项代表什么”，再决定调用入口。

## 7.3 把恢复、重入、取消和再次提交连在一起

假设程序恢复了一条用户消息。新的用户输入还没到，模型也没有回答。我们希望确认三件事。

1. 直接 `continue` 会使用这条现成的消息，不会再次添加它。
2. 运行中调用 `prompt` 会被拒绝。`abort` 可以立刻改变本次运行的取消信号，但本次异步运行仍要完成收尾。
3. 清理后可以重新提问，下一次请求不使用旧的取消信号。

有一个测试技巧。我们不必知道模型多快。在 `streamFn` 的入口暂停，直到测试主动允许它继续。`entered` 意味着已经到达检查点，`release` 决定何时离开。

新建 `05-lifecycle.mts`。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import { createModels, fauxAssistantMessage, fauxProvider } from "@earendil-works/pi-ai"

const models = createModels()
const f = fauxProvider()
models.setProvider(f.provider)
const entered = Promise.withResolvers<void>()
const release = Promise.withResolvers<void>()
const snapshots: string[][] = []
const signals: AbortSignal[] = []

const agent = new Agent({
  initialState: {
    model: f.getModel(),
    messages: [{ role: "user", content: "查版本", timestamp: 1 }]
  },
  streamFn: async (model, context, options) => {
    assert.ok(options?.signal)
    signals.push(options.signal)
    snapshots.push(context.messages.map(m => m.role))
    if (signals.length === 1) {
      entered.resolve()
      await release.promise
    }
    return models.streamSimple(model, context, options)
  }
})

const running = agent.continue()
await Promise.race([entered.promise, running.then(() => {
  throw Error("续跑提前结束，未进入模型入口")
})])
try {
  assert.deepEqual(snapshots[0], ["user"])
  await assert.rejects(agent.prompt("新的问题"), /already processing/)
  assert.equal(agent.state.messages.length, 1)
  agent.abort()
  assert.equal(signals[0].aborted, true)
  assert.equal(agent.state.isStreaming, true)
  console.log("暂停处", signals[0].aborted, agent.state.isStreaming)
} finally {
  release.resolve()
}
await running
await agent.waitForIdle()
const stopped = agent.state.messages.at(-1)
assert.ok(stopped?.role === "assistant" && stopped.stopReason === "aborted")
assert.equal(agent.signal, undefined)
assert.equal(agent.state.isStreaming, false)
await assert.rejects(agent.continue(), /assistant/)

f.setResponses([fauxAssistantMessage("可以继续")])
await agent.prompt("再检查一次")
const last = agent.state.messages.at(-1)
assert.ok(last?.role === "assistant" && last.stopReason === "stop")
assert.notEqual(signals[0], signals[1])
assert.equal(signals[1].aborted, false)
assert.deepEqual(snapshots[1], ["user", "assistant", "user"])
console.log("两次入口", snapshots)
console.log("两次信号", signals.map(s => s.aborted))
```

执行 `node 05-lifecycle.mts`，预期看到下面三组信息。

```text
暂停处 true true
两次入口 [ [ 'user' ], [ 'user', 'assistant', 'user' ] ]
两次信号 [ true, false ]
```

### 第一步：确认原来的用户问题没有重复进入历史

`entered.resolve()` 唤醒测试代码，此时 `streamFn` 还在等待。第一份快照只有一个 user。接着我们故意在同一个实例上重入 `prompt`，观察错误和历史长度。任何一项失败，都可能意味着新的输入意外进入了原任务。

### 第二步：同时读到两个 true

第一项 `true` 说明这个信号已经发出取消通知。第二项 `true` 表示本次运行仍忙。`release.promise` 是我们自己设的等待点，它没有监听信号，因此取消请求不会自动让它结束。`finally` 负责放行，后续 `streamSimple` 接到已经取消的信号，返回带 `aborted` 的消息。第 08 讲会让等待本身响应取消。

### 第三步：选择再次提交的入口

收尾后，历史末尾已经是一条助手消息。没有排队输入时，`continue` 会拒绝。这里选择用 `prompt` 明确提交“再检查一次”。第二份快照既保留上一次取消的消息，也包含本次新输入。新旧两份信号各有自己的状态。

### 故障推演

| 只做一个改动 | 观察哪条检查 | 为什么 |
| --- | --- | --- |
| 把首个 `agent.continue()` 改成 `agent.prompt("查版本")` | 第一个角色数组出现两个 user | 第二次提交又构造一条输入 |
| 删除 `agent.abort()` | 信号检查失败 | 解除等待只能让代码继续执行 |
| 把 `await running` 放到 `release.resolve()` 前 | 互相等待，纸面分析即可 | 请求等待放行，外层却先等请求完成 |

---

# 8. 源码精读：谁决定 Agent 何时能接受下一条消息？

在 `agent.ts` 文件里用“查版本”作为输入，依次搜索 `initialMessage`、`activeRun`、`createContextSnapshot`、`processEvents` 和 `finishRun`。以下摘录来自 v1.12.0，只保留当前讨论的函数或分支。

```text
构造对象 → 初始化历史
提交文字 → 检查重入 → 包装 user
建立本次运行 → 快照与注入的回调
接收事件 → 先修改状态，再通知观察者
最后一次通知返回 → 清理临时资源
```

## 8.1 阅读点一：初始消息是从哪里来的？

界面只发送一个问题，模型入口却有一条系统消息。先别去找界面重复提交，打开状态初始化函数。

[agent.ts · 83–111 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L83-L111)

```typescript
function createMutableAgentState(initialState?: AgentInitialState): MutableAgentState {
    let tools = initialState?.tools?.slice() ?? [];
    let messages = initialState?.messages?.slice() ?? [];
    const initialMessage = createInitialSystemMessage(initialState?.systemPrompt, tools.map(toToolDeclaration));
    if (messages[0]?.role !== "system" && initialMessage) messages.unshift(initialMessage);
```

把三份配置依次带入。

| 初始历史 | 另外传入的字段 | 构造结束后的历史 |
| --- | --- | --- |
| 空 | 没有文字或工具 | 空 |
| user | `tools = [read]` | system 声明 read，随后 user |
| system(旧规则)、user | `systemPrompt = "新规则"` | 保留原 system 和 user |

### 观察重点

这里和第 03 讲的 `normalizeContext` 有什么差异？

这里会先检查历史第一条是否已经是 system。恢复时，原有系统消息受保护。模型集合直接接收带便捷字段的 `Context` 时则会按便捷字段构造前置项。两个入口处于不同层次，不能凭一处实现推断另一处的行为。若恢复后工具不可见，应同时核对历史中的声明与实际注册的工具。

---

## 8.2 阅读点二：提交输入和继续历史为什么分成两个入口？

先看字符串入口，注意它在调用标准化函数之前检查了什么。

[agent.ts · 384–395 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L384-L395)

```typescript
    if (this.activeRun) {
        throw new Error(
            "Agent is already processing a prompt. Use steer() or followUp() to queue messages, or wait for completion.",
        );
    }
    const messages = this.normalizePromptInput(input, images);
    await this.runPromptMessages(messages);
}
```

实例空闲后，文本输入走到以下几行。

[agent.ts · 427–444 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L427-L444)

```typescript
const content: Array<TextContent | ImageContent> = [{ type: "text", text: input }];
if (images && images.length > 0) {
    content.push(...images);
}
return [{ role: "user", content, timestamp: Date.now() }];
```

代入 `prompt("查版本")`，得到一条 user，其 `content[0].text` 等于“查版本”。如果有两张图片，`content.length` 就是 3。输入本身是消息数组时，前面的分支会直接返回数组。

### 观察重点

刚恢复的历史已经以 `user("查版本")` 结尾，而且还没有对应回复，再次 `prompt` 会怎样？

仍会创建一条新 user。请对照 [continue 的尾项检查](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L397-L425)，该入口可直接让已有待处理历史进入续跑。若尾项变成助手，必须再考虑排队输入；空队列时框架会拒绝从这里继续。

---

## 8.3 阅读点三：循环拿到的是原来的 Agent 对象吗？

找到 `runPromptMessages`。这里把多种职责分别交给循环。

[agent.ts · 446–460 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L446-L460)

```typescript
await this.runWithLifecycle(async (signal) => {
    await runAgentLoop(
        messages,
        this.createContextSnapshot(),
        this.createLoopConfig(options),
        (event) => this.processEvents(event),
        signal,
        this.streamFunction,
    );
});
```

把第三行参数里的方法展开。

[agent.ts · 474–479 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L474-L479)

```typescript
private createContextSnapshot(): AgentContext {
    return {
        messages: this._state.messages.slice(),
        tools: this._state.tools.slice(),
    };
}
```

假设初始历史为 `[system, user₀, assistant₀]`，此次提交 `[user₁]`。快照长度仍为 3，新增输入单独传给循环。随后循环把新输入放入自己的上下文，Agent 通过事件把这条消息加入自己的状态。

### 观察重点

为什么循环修改了自己的数组，Agent 的历史仍然会增长？为什么又不能随便改历史对象？

`slice()` 隔离数组本身，两个数组仍共享各项对象。循环追加时应通过回调通知 Agent，若直接修改旧消息的嵌套内容，另一方可能同时观察到变化。模型配置、消息转换和队列读取函数则由 [createLoopConfig](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L481-L521) 提供。

---

## 8.4 阅读点四：订阅者看到的是事件之前还是之后的状态？

沿着上一段的事件回调进入 `processEvents`。先看消息结束和工具启动。

[agent.ts · 581–608 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L581-L608)

```typescript
case "message_update":
    this._state.streamingMessage = event.message;
    break;

case "message_end":
    this._state.streamingMessage = undefined;
    this._state.messages.push(event.message);
    break;

case "tool_execution_start": {
    const pendingToolCalls = new Set(this._state.pendingToolCalls);
    pendingToolCalls.add(event.toolCallId);
    this._state.pendingToolCalls = pendingToolCalls;
    break;
}
```

处理完上面的分支，才会走到监听器循环。

[agent.ts · 616–627 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L616-L627)

```typescript
for (const listener of this.listeners) {
    await listener(event, signal);
}
```

| 监听器接收到 | `streamingMessage` | 完成历史尾项 | 待处理 ID |
| --- | --- | --- | --- |
| 助手 message_update | assistant 草稿 | user | 空 |
| 助手 message_end | 空 | assistant | 空 |
| tool_execution_start | 空 | assistant | read-1 |
| tool_execution_end | 空 | assistant | 空 |
| 结果 message_end | 空 | toolResult | 空 |

### 观察重点

在 `tool_execution_end` 里读取历史最后一项，为什么它还可能是助手？

待处理集合在工具结束事件中删除 ID，历史要等到结果消息自己的 `message_end` 才会追加。两个状态由不同事件更新。若需要展示实时返回值，从结束事件读取；若需要读取历史中的结果，则观察结果消息。

---

## 8.5 阅读点五：最后一个事件已经发出，为什么仍会拒绝新输入？

打开运行外层。在进入以下语句之前，框架已经建立了本次运行的 Promise、控制器和忙碌标志。执行期间抛出的异常会交给失败处理函数。

[agent.ts · 523–546 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L523-L546)

```typescript
try {
    await executor(abortController.signal);
} catch (error) {
    await this.handleRunFailure(error, abortController.signal.aborted);
} finally {
    this.finishRun();
}
```

最后一步无论成功还是失败都会清理活动资源。

[agent.ts · 566–572 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L566-L572)

```typescript
private finishRun(): void {
    this._state.isStreaming = false;
    this._state.streamingMessage = undefined;
    this._state.pendingToolCalls = new Set<string>();
    this.activeRun?.resolve();
    this.activeRun = undefined;
}
```

```text
agent_end 进入监听器       activeRun 存在，isStreaming = true
最后一个监听器返回          executor 可以完成
进入 finishRun             isStreaming = false，清空草稿与待处理集合
唤醒等待者并解除 activeRun   下一项输入可以进入
```

### 观察重点

若在 `agent_end` 监听器里 `await agent.waitForIdle()`，谁先返回？

双方都在等。查看 [waitForIdle](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L359-L366)，它返回本次运行的 Promise，而解决这个 Promise 的方法在监听器完成后才能执行。把等待放在发起任务的外层，回调只记录要处理的动作。实验一会人为延长监听器，观察这个边界。

## 8.6 阅读点六：取消之后，为什么原来的信号仍然为真？

第 7 节保存了两份 `signal` 引用。追到开始运行时的几行。

[agent.ts · 523-537 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L523-L537)

```typescript
const abortController = new AbortController();
let resolvePromise = () => {};
const promise = new Promise<void>((resolve) => {
    resolvePromise = resolve;
});
this.activeRun = { promise, resolve: resolvePromise, abortController };

this._state.isStreaming = true;
this._state.streamingMessage = undefined;
this._state.errorMessage = undefined;
```

把第一次的控制器记作 C1。`agent.signal` 和传给模型的信号都来自 C1。随后看取消入口。

[agent.ts · 349-357 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L349-L357)

```typescript
/** Active abort signal for the current run, if any. */
get signal(): AbortSignal | undefined {
    return this.activeRun?.abortController.signal;
}

/** Abort the current run, if one is active. */
abort(): void {
    this.activeRun?.abortController.abort();
}
```

调用 `abort` 之后，C1 的信号已取消，但这里没有直接清空 `activeRun`。为什么不能在这里把 `isStreaming` 也改成假？

上一段实验还停在 `await release.promise`。如果此刻让第二次 `prompt` 进入，同一个 Agent 就会有两组异步回调试图写入同一份历史。只有等执行函数和监听器都退出后，清理本次运行才有意义。

下一次运行又执行一次 `new AbortController()`，得到 C2。实验里保存的旧变量仍指向 C1，读它不会得到 C2 的状态。这就是两个引用可以分别显示 `true` 和 `false` 的原因。

### 再考虑一条错误路径

按照 [StreamFn 接口约定](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L24-L37)，正常的请求错误应在流中编码。若某个接入实现违反约定，在返回流之前直接抛错，查看 [handleRunFailure](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L548-L564)。在正常的监听器能够处理错误事件的前提下，框架会构建失败助手消息，依次交给消息开始、消息结束、轮次结束和运行结束的处理逻辑。它和 `prompt` 入口因重入直接拒绝不同。前者是已启动运行的失败记录，后者连新的运行都没有建立。

---

# 9. 动手实验

## 实验一：实现一个实时状态观察器

**难度** ★★★☆☆　**预计时间** 25 分钟　**前置条件** 本讲第 0.3 节的环境。

### 步骤一：确定要记录的值

本次使用第 03 讲的样例 `^6.0.0`。让读取工具对应编号 `read-1`，以便在两轮事件中一眼找到它。本地工具会返回一份清单，第二个脚本从清单中提取声明值。

请先判断下面两处断点会看到什么。

- `tool_execution_end` 中，待处理集合已经为空，历史里是否已经有工具结果？
- `agent_end` 中，用户已看到答案，新的独立问题可以立刻进入吗？

### 步骤二：写一个只读状态、不修改状态的监听器

新建 `05-state.mts`。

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
  fauxAssistantMessage(
    fauxToolCall("read", { path: "package.json" }, { id: "read-1" }),
    { stopReason: "toolUse" }
  ),
  context => {
    const result = context.messages.at(-1)
    assert.ok(result?.role === "toolResult" && !result.isError)
    assert.equal(result.toolCallId, "read-1")
    const block = result.content[0]
    assert.ok(block?.type === "text")
    return fauxAssistantMessage(JSON.parse(block.text).dependencies.typescript)
  }
])

const agent = new Agent({
  initialState: {
    model: f.getModel(),
    tools: [{
      name: "read", label: "读取", description: "读取项目清单",
      parameters: obj({ path: str() }),
      async execute(id, args) {
        assert.equal(id, "read-1")
        assert.equal(args.path, "package.json")
        return {
          content: [{ type: "text", text: '{"dependencies":{"typescript":"^6.0.0"}}' }],
          details: {}
        }
      }
    }]
  },
  streamFn: (m, c, o) => models.streamSimple(m, c, o)
})

const atEnd = Promise.withResolvers<void>()
const release = Promise.withResolvers<void>()
function sample(event: string) {
  const s = agent.state
  return {
    event,
    busy: s.isStreaming,
    count: s.messages.length,
    tail: s.messages.at(-1)?.role ?? "-",
    draft: s.streamingMessage?.role ?? "-",
    pending: [...s.pendingToolCalls].join(",") || "-"
  }
}
const rows = [sample("idle")]
const off = agent.subscribe(async e => {
  const row = sample(e.type)
  rows.push(row)
  if (e.type !== "message_update") console.log(Object.values(row).join(" "))
  if (e.type === "agent_end") {
    atEnd.resolve()
    await release.promise
  }
})

const running = agent.prompt("TypeScript 声明版本？")
await Promise.race([atEnd.promise, running.then(() => {
  throw Error("没有等到 agent_end")
})])
try {
  assert.equal(agent.state.isStreaming, true)
  assert.ok(agent.signal)
  await assert.rejects(agent.prompt("下一题"), /already processing/)
} finally {
  release.resolve()
}
await running
await agent.waitForIdle()
off()
rows.push(sample("idle"))
console.log(Object.values(rows.at(-1)!).join(" "))

const ends = rows.filter(r => r.event === "message_end")
assert.deepEqual(ends.map(r => r.tail), ["user", "assistant", "toolResult", "assistant"])
assert.deepEqual(ends.map(r => r.count), [2, 3, 4, 5])
assert.ok(rows.some(r => r.event === "message_update" && r.draft === "assistant"))
assert.equal(rows.find(r => r.event === "tool_execution_start")?.pending, "read-1")
const finished = rows.find(r => r.event === "tool_execution_end")
assert.equal(finished?.pending, "-")
assert.equal(finished?.tail, "assistant")
assert.equal(rows.at(-2)?.busy, true)
assert.equal(rows.at(-1)?.busy, false)
const last = agent.state.messages.at(-1)
assert.ok(last?.role === "assistant" && last.stopReason === "stop")
const text = last.content[0]
assert.ok(text?.type === "text" && text.text === "^6.0.0")
```

### 步骤三：逐行核对一次运行

执行 `node 05-state.mts`。日志列依次为事件、是否忙、历史长度、历史末项、临时消息、待处理 ID。下面摘出关键行。

```text
agent_start true 1 system - -
message_end true 2 user - -
message_end true 3 assistant - -
tool_execution_start true 3 assistant - read-1
tool_execution_end true 3 assistant - -
message_end true 4 toolResult - -
message_end true 5 assistant - -
agent_end true 5 assistant - -
idle false 5 assistant - -
```

**为什么从 1 开始？** 第 7 节的纸面例子没有工具。这里注册了 `read`，初始 system 消息携带工具声明。它在监听器注册之前就存在，因此长度为 1，却没有相应的新增消息事件。

**为什么两行工具事件的长度都是 3？** 它们改变的是待处理集合。直到下面的结果消息结束，长度才从 3 增加到 4。若在结束事件中按历史最后一项取文件内容，拿到的还是先前那条助手消息。

**为什么最后两行只有 busy 改变？** 监听器在 `agent_end` 主动暂停。外层这时尝试提交新问题，重入检查拒绝它。`release.resolve()` 放行后，`finishRun` 清理实例，历史保持原样。这比人为延迟 100 毫秒再猜测时序更直接。

### 步骤四：让错误显现

| 改动 | 首先偏离预期的现象 | 定位 |
| --- | --- | --- |
| 把 `rows.push(row)` 改成只在 `message_end` 时记录 | 草稿和工具事件的断言失败 | 缺少中间状态，不能只采集历史提交 |
| 把文件声明改成 `5.8.3`，保持断言 | 最后的文本断言失败 | 第二个脚本确实使用了文件 |
| 令工具在返回正文前抛出异常 | 仍有结果消息，正常回答的断言失败 | 查看结果的 `isError`，再看脚本在读取前做了什么检查 |

每次只改变一处，再恢复基线。额外尝试把 `agent_end` 的等待移到另一个订阅者中，分别在前后两个回调的入口打印编号。对照 [官方异步订阅测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent.test.ts#L362-L434)，确认下一个回调什么时候可以开始。

## 实验二：只向模型发送应该看到的内容

**难度** ★★★☆☆　**预计时间** 15 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

### 步骤一：给本地历史增加一个新角色

本次用 TypeScript 的声明合并为 Agent 增加 `notification` 角色。模型输入采用显式筛选，普通消息原样通过。先预测两个角色数组是否相同。

新建 `05-projection.mts`。

```ts
import assert from "node:assert/strict"
import { Agent, type AgentMessage } from "@earendil-works/pi-agent-core"
import {
  createModels, fauxProvider, fauxAssistantMessage, type Message
} from "@earendil-works/pi-ai"

declare module "@earendil-works/pi-agent-core" {
  interface CustomAgentMessages {
    notification: { role: "notification", text: string, timestamp: number }
  }
}

const local: AgentMessage = {
  role: "notification", text: "当前高亮行 12", timestamp: 1
}
const f = fauxProvider()
const models = createModels()
models.setProvider(f.provider)
const inputs: string[][] = []
f.setResponses([fauxAssistantMessage("收到")])
const agent = new Agent({
  initialState: { model: f.getModel(), messages: [local] },
  convertToLlm: ms => ms.filter((m): m is Message => m.role !== "notification"),
  streamFn: (m, c, o) => {
    inputs.push(c.messages.map(msg => msg.role))
    return models.streamSimple(m, c, o)
  }
})
await agent.prompt("请检查依赖")
const roles = agent.state.messages.map(m => m.role)
assert.deepEqual(roles, ["notification", "user", "assistant"])
assert.deepEqual(inputs, [["user"]])
console.log("保留", roles, "送出", inputs)
```

### 步骤二：对齐同一时点再比较

执行 `node 05-projection.mts`。声明合并只扩展了编译时允许的类型。实际控制哪些消息可见的是 `convertToLlm`。`inputs` 在模型入口记录输入，`roles` 在运行完成后读取历史，因此后者还有最后那条助手回复。

```text
构造完成     本地 [notification]
进入模型前   本地 [notification, user]     模型入口 [user]
运行结束     本地 [notification, user, assistant]
```

### 步骤三：拿掉一行代码，再追问测试证明了什么

**反例**　删除自定义 `convertToLlm` 再运行。若测试仍然通过，说明什么？查看 [defaultConvertToLlm](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L37-L45)，它已经筛选系统、用户、助手与工具结果四类消息。然后改为只让系统消息通过。此时预设的回复仍可能是“收到”，但原本要求发送一条 user 的断言会失败。若只看助手回答，这个缺陷就被模拟脚本掩盖了。

## 实验记录

请交付两条有时间顺序的观察记录。一条记录界面在每个事件发生时获得的运行状态。另一条并排记录模型入口的角色序列和最终本地角色序列。不要把完整用户文件复制进测试日志。

---

# 10. 工程设计思考

## 10.1 一个消息为什么显示了两次

先在 `message_end` 回调内打印监听器编号和完成历史长度。若两个不同的监听器都读到了同一个长度，调查重复订阅。若同一监听器读到连续增长的两项相同内容，再检查输入是否重复提交。还要确认渲染时是否保留了已经转正的草稿。把这三种故障分开，才能在正确的位置修复。

## 10.2 能否在 agent_end 里马上启动下一题

这个回调本身仍是活动运行的一部分。直接启动可能被重入检查拒绝。如果回调先等待 `waitForIdle()`，又会形成循环依赖。

```text
finishRun 等待监听器返回
监听器等待 waitForIdle 完成
waitForIdle 等待 finishRun
```

可让监听器记录“需要后续处理”，由外层等待当前运行结束后再提交。若意图是继续当前任务，还可以考虑主动排队。

## 10.3 怎样衡量一个监听器是否太慢

测量从进入监听器到返回的耗时，按事件类型记录调用次数。界面预览可以合并刷新，重要的完成消息应保持完整。若要异步保存日志，还要明确关机时谁负责等待剩余写入以及失败时怎样提示。仅仅删除 `await` 可能让一次“响应更快”的改动丢掉最后几条消息。

## 10.4 重置会话时，为什么还要检查是否正在运行？

想象点击清空后，一个旧请求又发出 `message_end`。没有运行边界，已经清空的列表会突然出现一条没有问题的回答。Pi 的 [reset](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L368-L382) 在活动运行期间拒绝重置。空闲时仍会保留可重放的系统基线，清理两条队列和临时字段。应用若还持有持久化会话，需要另外处理存储生命周期。

---

# 11. 本讲知识地图

```text
Agent 实例
├── 配置与输入
│   ├── 初始历史、模型、可执行工具
│   └── 消息转换和调用策略
├── 活动运行
│   ├── 快照、队列与取消信号
│   └── 事件驱动的草稿、已完成消息、待处理调用
└── 收尾
    ├── 等待监听器退出
    └── 释放运行标志并允许下一次提交
```

# 12. 课后练习

## 12.1 基础理解题

1. `pendingToolCalls.size === 0` 能保证空闲吗？
2. `message_update` 是否追加完整历史？
3. 订阅者收到 `message_end` 时能否读取本条消息？
4. 输入数组调用 `slice()` 后，嵌套内容是否隔离？
5. 本地角色扩展成功，为什么模型仍没有看到它？

<details>
<summary>点击查看参考答案</summary>

1. 不能，生成文本和等待监听器时也可能为零。
2. 只更新临时消息。
3. 能，历史追加在通知之前完成。
4. 数组独立，元素仍可能共享同一个对象。
5. 类型声明只影响类型检查。默认转换只保留允许的标准角色，需要显式规定自定义内容如何转换。

</details>

## 12.2 架构分析题

两个项目同时显示在 IDE 中。怎样防止切换后出现另一个项目的流式预览？哪些数据应该持久化，哪些必须在重新绑定实例时获取？

<details>
<summary>点击查看参考答案</summary>

用项目和会话标识定位完成历史，保存已确认的消息与需要恢复的配置。切换前解绑旧回调，清除旧预览，根据新实例的当前状态重建显示。异步更新携带所属项目标识，迟到的回调不能直接写入当前视图。取消信号、监听器和忙碌状态只属于活动实例。

</details>

## 12.3 执行过程推演题

假设同一个 Agent 的历史一开始为空，没有自动系统消息。只新增一条用户问题、一次助手工具调用、一条结果和一条最终回答。给出下列观测时点的历史长度、临时消息和是否允许提交。

| 时点 | 历史长度 | 临时消息 | 可提交 |
| --- | --- | --- | --- |
| 第一次助手更新 | ? | ? | ? |
| 工具结束，本条结果尚未发出 | ? | ? | ? |
| 结果 message_end | ? | ? | ? |
| agent_end 监听器内 | ? | ? | ? |
| 外部 waitForIdle 完成后，无新任务 | ? | ? | ? |

这里对事件序列作纸面推演，忽略真实工具注册时可能生成的系统记录。

<details>
<summary>点击查看参考答案</summary>

五行依次是 1、助手草稿、否；2、空、否；3、空、否；4、空、否；4、空、是。另有一条初始 system 时，历史长度均加一。不要以待处理 ID 清空推断结果已经写入。

</details>

## 12.4 开放思考题

你把十次 `agent.state` 都放进调试数组，最后每行显示相同内容。请设计一个能复盘卡顿的最小记录格式，兼顾私密性。

<details>
<summary>点击查看参考思路</summary>

在回调当时记录单调时间、事件类型、忙碌标记、历史长度、草稿角色和待处理 ID 的副本，必要时增加回调耗时。只保存引用可能使历史视图一起变化。无需记录用户原文、文件内容或工具参数。再增设外部空闲时间，区分模型结束与最后一个监听器释放的时间差。

</details>

---

# 13. 源码阅读清单

| 顺序 | 源码位置 | 带着问题读 |
| --- | --- | --- |
| 1 | [AgentState](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L389-L429) | 当前哪些值应由运行时维护？ |
| 2 | [AgentMessage 的类型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L358-L381) | 哪个扩展点允许应用声明自己的角色？ |
| 3 | [defaultConvertToLlm](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L37-L45) | 默认允许哪些角色进入模型层？ |
| 4 | [createMutableAgentState](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L77-L111) | 什么时候会插入初始系统消息？ |
| 5 | [normalizePromptInput](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L427-L444) | 用户字符串如何包装成消息块？ |
| 6 | [createContextSnapshot 与 createLoopConfig](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L474-L521) | 当前轮次复制了什么？ |
| 7 | [processEvents](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L581-L628) | 是先更新状态还是先通知订阅者？ |
| 8 | [官方异步订阅测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent.test.ts#L362-L434) | 如何证明监听器也会推迟空闲？ |
| 9 | [finishRun](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L566-L580) | 等待者在哪里被释放？ |

---

# 14. 本讲总结

从读取一份清单开始，我们把两次模型响应连成了一次可以观察、取消和继续的运行。

**第一，Agent 持有运行状态。** `messages` 保存完成记录，`streamingMessage` 暂存当前消息，`pendingToolCalls` 跟踪尚未结束的调用。

**第二，内部历史可以多于模型输入。** 编辑器通知可以保留在本地，经过转换后，模型只接收它能理解且任务所需的消息。

**第三，事件先更新状态，再通知监听器。** 工具结束时编号已经移除，结果要等自己的消息完成后才进入历史。

**第四，提交与继续使用不同入口。** 新问题用 `prompt`，已保存的待处理输入可以用 `continue`。`abort` 通知本次运行取消，后续运行会取得新的信号。

**第五，收到最后一个事件仍可能处于忙碌状态。** 外层等待监听器和运行清理完成，再让用户提交新的独立任务。

---

# 15. 下一讲预告

## 第 06 讲：Agent Loop 源码深度解析

观察器记下两次 `turn_start`，用户却只点了一次发送。第一轮结束时，究竟是哪一行代码决定发起第二次模型请求？

| 学习内容 | 要解决的问题 |
| --- | --- |
| `agentLoop` 与 `agentLoopContinue` | 从新输入和已有历史启动有什么不同？ |
| 内外两层循环 | 工具结果、方向调整和后续任务各在哪里处理？ |
| 消息回填 | 为什么同一个结果要追加到两份数组？ |
| 收尾策略 | 哪些情况应该继续，哪些情况必须停止？ |

下一讲将自己写一个能运行的双层循环，用事件日志和真实 Pi 内核对照，再让两者分别处理一次截断调用。

[上一讲 · 第 04 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-04) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 06 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-06)

---

<a id="lesson-06"></a>

# 第 06 讲：Agent Loop 源码深度解析

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆

---

## 0. 本讲导读

上一讲的状态观察器留下了几行特别有意思的输出。

```text
tool_execution_end true 3 assistant - -
message_end true 4 toolResult - -
turn_end true 4 toolResult - -
turn_start true 4 toolResult - -
```

最后两行，状态字段一项没变，运行却已经从一个 Turn 进入下一个 Turn。工具 ID 已经清空，文件内容也已经拿到了。为什么还要再问模型？

同一个用户问题点击一次发送，日志却出现两次模型请求。团队担心触发了重复收费，希望在第二次请求前加一条去重规则。你会批准这次修改吗？

先把两份请求的输入展开。第一次只有“查询 TypeScript 版本”，第二次已经有了 `package.json` 中的声明值。若只用用户原话作为去重键，第二次请求会被拦下，用户将只看到工具读完文件，没有最终答案。

### 0.1 学习目标

- [ ] 说明 `agentLoop`、`agentLoopContinue` 及其回调入口的调用关系。
- [ ] 自己实现双层循环，分别处理工具、调整消息、追加任务和显式继续。
- [ ] 追出 `read-1` 的完整生命周期，区分请求、结果、事件和模型输入。
- [ ] 逐轮记录 `currentContext.messages` 与 `newMessages`。
- [ ] 区分自然继续、显式继续和错误退出。
- [ ] 写一个只有在模型真正收到读取结果时才能通过的测试。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 用一份日志反推调度条件 | 10 min |
| 第二部分 | 区分四个入口，推导双层循环 | 15 min |
| 第三部分 | 动手写调度器 | 25 min |
| 第四部分 | 手动跟踪请求、事件和增量消息 | 10 min |
| 第五部分 | 沿主线精读 Pi 源码 | 20 min |
| 第六部分 | 运行对照实验，验证故障路径 | 40 min |

### 0.3 本讲的三个比较对象

继续使用第 05 讲建立的实验目录。第 5 节完成 `06-scheduler.mts`，它只借用消息类型，调度过程全部自己写。第 9 节用 `06-compare.mts` 把它和 Pi 的两个低层流入口并排运行。`06-edges.mts` 和 `06-continue.mts` 分别检查自写循环和有状态的 `Agent` 怎样处理继续请求。

这次仍然读 `package.json`。让工具的实现和模型的决定尽量保持不变，我们才能把差异归因到调度行为。

---

# 1. 从最小循环的缺陷开始

先回忆第 02 讲的最小实现。模型提出工具请求，函数执行后，把结果放回历史并继续。如果没有工具调用，结束。接入真实应用后，下面三件事会迫使我们修改这个停止条件。

1. 模型已经回答完毕，用户在最后一秒要求“顺便列一下其他依赖”。
2. 响应只生成了半份工具参数就达到输出上限，结果里仍然可以看到一个调用块。
3. 模型回答了一句话，没有工具调用，但应用的复核规则要求再检查一次。

只看“这条消息是否包含工具”无法对这三种情况作出正确决定。我们先为每个案例写一行预期，读完本讲再回来核对。

## 1.1 用一个反例检查“没有调用就退出”

假设检查任务要求回答后再给一份升级清单。下面是第 02 讲循环中的退出语句。

```typescript
if ("text" in action) return { answer: action.text, turn, history }
```

第一轮有调用，第二轮出现了用户想看的版本号。此刻执行 `return`，原来的函数就会把后续任务留在队列里。若反过来每一轮都立即取走“补清单”，模型刚收到文件内容就可能先处理另一个任务。

试着把原来的条件拆开，做两个连续判断。

```text
当前目标还有工作吗？
    有 → 继续处理当前目标
    无 → 现在才去看有没有下一项目标
```

这就是把“结束这一轮”和“结束整个运行”分开的第一步。

## 1.2 为什么不用一个布尔值叫 done？

先假定没有外部的强制结束要求。请为三种响应填写下一步。

| 助手响应 | 刚刚发生了什么 | 下一步 |
| --- | --- | --- |
| 普通文本 | 用户得到版本号，另有追加任务 | 结束当前目标，看看下一项任务 |
| 带调用的 `length` | 参数可能截断 | 生成错误结果，给模型机会重新决定 |
| 带调用预览的 `aborted` | 请求被取消 | 结束当前 Run，不调度这份预览 |

同样是模型响应结束，有时需要执行工具，有时需要反馈错误，有时必须停止。后面会让两份实现同时面对第二种输入，检查它们有没有意外读取文件。

---

# 2. 入口、上下文与返回方式

带着四个问题打开 [agent-loop.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L111-L330)。

| 问题 | 从哪里看 | 观察点 |
| --- | --- | --- |
| 谁启动第一轮？ | `runAgentLoop` | 合并输入并发送 `agent_start`、`turn_start` |
| 每次请求读取什么？ | `streamAssistantResponse` | 处理当前上下文，转换为模型消息并消费流 |
| 结果在哪里留下来？ | `currentContext.messages`、`newMessages` | 前者供循环继续使用，后者记录本次运行新增内容 |
| 为什么还有下一轮？ | `hasMoreToolCalls`、`pendingMessages`、`explicitContinuation` | 工具、用户输入或显式策略都能改变后续动作 |

低层的 `agentLoop`、`agentLoopContinue` 返回可遍历的事件流，`runAgentLoop`、`runAgentLoopContinue` 接收事件处理函数并返回 Promise。带状态的 [Agent 包装层](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L446-L473) 使用后者更新自身。继续已有对话时要留意输入是否已经在历史中，重复追加同一条用户消息会制造两份请求依据。

## 2.1 两种消费方式的选择

开发者想看实时事件，可以使用低层返回的事件流，自己写 `for await` 循环。如果上层已经有一个维护状态的对象，可以让执行函数每产生一个事件就等待回调处理。后者让状态更新与后续执行保持明确的先后关系。

把这几条入口整理成一张关系图。

```mermaid
flowchart TD
    P["Agent.prompt"] --> D["runPromptMessages"]
    D --> A["runAgentLoop"]
    C["从已有历史继续"] --> B["runAgentLoopContinue"]
    S["agentLoop 事件流入口"] --> A
    T["agentLoopContinue 事件流入口"] --> B
    A --> L["runLoop"]
    B --> L
    L --> E["事件接收者"]
```

图中“从已有历史继续”取的是不需额外注入新输入的普通分支。若最后一条已经是助手消息，`Agent.continue` 会先查看排队内容，具体分支参见第 05 讲。

## 2.2 从两条启动路径观察同一个问题

假设桌面应用重启后，恢复出一条系统记录 S 和用户尚未得到答复的问题 U。现在要把问题交给模型，应该用哪一个入口？

| 数据准备 | 启动方式 | 第一份模型输入 | 由本次运行新增的用户消息 |
| --- | --- | --- | --- |
| 历史里只有 S，新问题在输入框 | `agentLoop([U], context, …)` | S U | 1 |
| 已经将 S U 恢复到历史 | `agentLoopContinue(context, …)` | S U | 0 |
| 恢复 S U 后又提交相同 U | `agentLoop([U], context, …)` | S U U | 1 |

假设工具声明没有变化，也没有额外的请求转换。前两种情况下，模型看到的输入完全一样。但返回的新增消息数量不同。第三行是我们希望用测试抓住的错误。

两种流入口最后都支持同一种读取方式。

```typescript
// 片段，需要先准备 context、config 和 streamFn
const stream = agentLoopContinue(context, config, undefined, streamFn)
for await (const event of stream) {
    console.log(event.type)
}
const added = await stream.result()
```

第 04 讲的模型流返回一条 `AssistantMessage`，这里的运行流返回本次新增的 `AgentMessage[]`。如果数据库已经存了 U，应该只追加本次新增的记录。把当前上下文全量追加，用户一重启就会看到前面的消息重复。

## 2.3 为什么实际实现还会有 run 开头的两个函数？

低层事件流需要把事件交给异步迭代器。`Agent` 则希望在循环继续前更新状态、通知监听器。将发送事件的方式作为参数传进去，调度逻辑就能同时服务这两种消费方式。

| 调用方 | 交付事件的方式 | 等待对象 |
| --- | --- | --- |
| `agentLoop` | 向流中 `push(event)` | 消费者可以遍历流或读取结果 |
| `runAgentLoop` | `await emit(event)` | 执行过程等待事件接收函数 |
| `Agent.prompt` | 把 `processEvents` 交给后者 | 包含状态更新和已订阅回调的处理时间 |

因此在流外的 `for await` 里模拟一个慢界面，与第 05 讲故意暂停 `agent_end` 监听器的效果并不相同。前者生产者可能已经把后续事件排进缓冲区，后者运行函数正在等待那个回调返回。

---

# 3. 为什么需要内外两层循环

把用户任务拆成“处理当前目标”和“做完以后还有没有新目标”。用户给出“查版本”，模型发出一次 `read`，这是同一目标内部的后续工作。用户又要求“查完以后给我一份升级清单”，这是当前目标本可停止时要处理的另一项工作。

如果两种输入共用一个立即消费的队列，助手可能在刚拿到文件时就开始列升级计划，用户却看不到之前问题的答案。Pi 把不同意图区分开，使用两个时点检查队列。

| 来源 | 何时决定 | 对当前运行的影响 |
| --- | --- | --- |
| 普通工具结果 | 当前批次处理结束 | 通常进入下一轮读取该结果 |
| Steering | 当前任务的队列检查点 | 允许改变后续方向 |
| Follow-up | 内层循环原本可以停止时 | 提交下一项任务 |
| 显式继续 | `finishTurn` 给出决定 | 已有后续请求可满足要求，否则单独补一次 |

这张表针对正常响应。错误、取消和明确的结束决定有更早的退出分支。

## 3.1 把三次请求放到两层循环里

```text
外层，第 1 次进入
    内层，Turn 1    读取请求 read-1 → 工具结果 R
    内层，Turn 2    根据 R 返回声明值
    内层没有更多工作
    外层取到“补清单”

外层，第 2 次进入
    内层，Turn 3    消费新用户消息，返回清单
    内层没有更多工作
    外层再检查，没有新的任务
退出 Run
```

如果把第二项需求改为“报告只写一行”，它就有机会和 R 一起送入 Turn 2。两份历史可以相差一次请求。直到第 08 讲真正接入异步用户输入之前，我们先把这两种意图分别装进两个数组。

## 3.2 一行 continue 有时只是在兑现已有的安排

把应用的 `finishTurn` 想成一个很简单的复查规则。它在第一轮结束时给出一次 `continue`。这意味着至少还要有一次请求。若工具结果本来就需要一轮处理，第二轮可以同时满足复查要求。

| 第一次决定 | 自然会发出的下一次请求 | 还要单独补一次吗 |
| --- | --- | --- |
| 请求读取 | 已经需要处理工具结果 | 不需要 |
| 直接回答，用户要求修正 | 已排好修正输入 | 不需要 |
| 直接回答，后面还有新任务 | 外层将取到 follow-up | 不需要 |
| 直接回答，所有队列都空 | 没有 | 需要一次只使用当前上下文的请求 |

图里画出的是调度机制。是否真的进行了有效复查，仍要看下一次请求得到的上下文与模型的实际行为。

---

# 4. 总体架构与退出路径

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

先把图的正常路径画在纸上。再用另一种颜色标出错误、取消和显式 `end`。图中的“继续”箭头都回到同一个准备入口，避免把每次模型请求误画成重新创建一个 Agent。

## 4.1 哪些循环变量值得观察

- `lastCompletedTurn` 给下一轮准备逻辑提供上一轮的消息、工具结果和当前上下文。
- `pendingMessages` 保存已经从队列中取出、准备进入输入的消息。队列仍可能留有其他条目。
- `hasMoreToolCalls` 影响是否需要继续处理工具相关工作。它不是待处理调用的计数器。
- `explicitContinuation` 表示仍有一项需要满足的显式继续要求。

## 4.2 把控制流图翻译成四个问题

1. **这次响应还允许我们执行动作吗？** 已经失败或取消时，先走硬退出。截断时只为未执行的调用建立错误结果。
2. **本轮工作是否记录完整？** 保存助手决定和每个结果，再让结束钩子观察本轮信息。
3. **内层还应继续吗？** 有普通工具结果待消费，或者已取到修正时，优先留在内层。
4. **整次运行是否结束？** 检查后续任务、尚未满足的显式继续要求，最后才能发出结束事件。

收尾策略若明确给出 `end`，第三、第四问中的队列轮询会被跳过。它决定的是接下来还做不做，已经执行的工具操作仍存在。

---

# 5. 动手实现一个双层 Agent Loop

## 5.1 为一份具体输入准备两张记录表

用户提出“查版本”。模型第一轮给出如下调用，省略了无关字段。

```json
{"type":"toolCall","name":"read","id":"read-1","arguments":{"path":"package.json"}}
```

内存工具返回的消息包含这三类关键信息。

```json
{
  "role":"toolResult",
  "toolCallId":"read-1",
  "toolName":"read",
  "isError":false,
  "content":[{"type":"text","text":"{\"dependencies\":{\"typescript\":\"^6.0.0\"}}"}]
}
```

你需要分别验证调用名、关联 ID 和内容。只验证 `toolName === "read"` 无法排除同一任务中读过的另一份文件。只验证 ID 又无法保证实际内容来自正确的路径。

## 5.2 保存一次运行前后的快照

用 H 表示已有历史，U 表示用户问题，C 表示请求读文件的助手消息，R 表示 `toolResult`，A 表示最终回答。忽略工具变更通知和额外系统消息。初始输入为 U，任何阶段都没有新的排队输入。

| 时点 | 当前上下文 | 本次新增 | `hasMoreToolCalls` | 下一步 |
| --- | --- | --- | --- | --- |
| 第一轮入口 | H U | U | true | 至少要请求一次 |
| 首条响应完成 | H U C | U C | 筛出调用后、执行批次前重置为 false | 解析调用 C |
| 普通工具批次完成 | H U C R | U C R | true | 继续消费结果 |
| 第二次模型入口 | H U C R | U C R | true | 当次输入已含 R |
| 最终回答完成并检查调用 | H U C R A | U C R A | false | 查队列和策略 |
| 队列为空且无继续要求 | H U C R A | U C R A | false | 结束运行 |

入口处的 `true` 只保证进入内层循环，不能据此推断已经存在一个待执行工具。每次收到普通助手响应，代码先将它清零，再根据实际工具批次的结束标记决定是否恢复成 `true`。因此变量名与当前正在执行的工具数量没有一一对应关系。

如果此前已有两条历史消息，最终上下文就有六条，其中本次新增四条。这个例子假设没有额外系统记录或历史替换。在真实任务中，新增数量还可能被系统工具声明和其他消息影响。用角色和 ID 检查关键相对顺序，比硬编码全量长度更稳妥。

## 5.3 给自己的调度器划出边界

我们需要一个能独立运行的循环，而工具和模型实现都能替换。先在纸上写出三个函数的职责。

```text
decide(当前上下文)          → 一条完整的助手消息
execute(一项调用)           → 一段工具正文，失败时抛错
finish(助手消息, 本轮结果)   → "end"、"continue" 或不干预
```

第 04 讲已经把一条模型流如何生成完结消息讲清楚了。为了看清调度，教学调度器直接接收完结消息。这里处理本讲用到的普通文字、工具请求、长度截断、错误和取消，不实现延迟结果、流式草稿、并行调度、工具批次提前终止和上下文替换。`execute` 要自己检查名称与参数。

我们记录真实事件的一个子集，把消息角色与调用 ID 编进字符串。第 9 节会把 Pi 的事件投影成同一种格式，然后逐项比较。

## 5.4 先想清楚哪一步在写历史

```typescript
function record(message: Message) {
    context.push(message)
    added.push(message)
    events.push("message_end:" + message.role)
}
```

这不是 Pi 源码。我们的 `record` 只接收完成的消息，统一负责两张表的追加。已经存在的历史只在初始化时进入 `context`。如果从历史继续，旧的用户问题不会再经过 `record`。

## 5.5 写出可运行的调度器

新建 `06-scheduler.mts`。

```ts
import type { AssistantMessage, Message, ToolCall, ToolResultMessage, UserMessage }
  from "@earendil-works/pi-ai"

type Options = {
  history: Message[]
  prompt?: UserMessage
  decide: (input: readonly Message[]) => Promise<AssistantMessage>
  execute: (call: ToolCall) => Promise<string>
  steering?: UserMessage[]
  followUps?: UserMessage[]
  finish?: (message: AssistantMessage, results: ToolResultMessage[]) =>
    "end" | "continue" | undefined
  maxTurns?: number
}

export async function schedule(options: Options) {
  const limit = options.maxTurns ?? 8
  if (!Number.isSafeInteger(limit) || limit < 1) throw Error("无效轮次")
  const context = [...options.history]
  if (!options.prompt && !["user", "toolResult"].includes(context.at(-1)?.role ?? "")) {
    throw Error("没有可续跑的输入")
  }

  const added: Message[] = []
  const events: string[] = ["agent_start"]
  function record(message: Message) {
    context.push(message)
    added.push(message)
    events.push("message_end:" + message.role)
  }
  function end() {
    events.push("agent_end")
    return { context, added, events }
  }

  let turns = 0
  let pending = options.steering?.shift()
  let explicit = false
  while (true) {
    let again = true
    while (again || pending) {
      if (++turns > limit) throw Error("轮次超限")
      events.push("turn_start")
      if (turns === 1 && options.prompt) record(options.prompt)
      if (pending) record(pending)
      pending = undefined

      const message = await options.decide([...context])
      record(message)
      const results: ToolResultMessage[] = []
      if (message.stopReason === "error" || message.stopReason === "aborted") {
        options.finish?.(message, results)
        events.push("turn_end")
        return end()
      }

      const calls = message.content.filter(c => c.type === "toolCall")
      for (const call of calls) {
        events.push("tool_execution_start:" + call.id)
        let text: string
        let isError = false
        try {
          if (message.stopReason === "length") throw Error("参数可能截断")
          text = await options.execute(call)
        } catch (error) {
          isError = true
          text = String(error)
        }
        const result: ToolResultMessage = {
          role: "toolResult", toolCallId: call.id, toolName: call.name,
          content: [{ type: "text", text }], isError, timestamp: Date.now()
        }
        events.push("tool_execution_end:" + call.id)
        results.push(result)
        record(result)
      }

      const decision = options.finish?.(message, results)
      events.push("turn_end")
      if (decision === "end") return end()
      pending = options.steering?.shift()
      again = results.length > 0
      explicit = decision === "continue" && !again && !pending
    }

    pending = options.followUps?.shift()
    if (pending) {
      explicit = false
      continue
    }
    if (!explicit) return end()
    explicit = false
  }
}
```

这是一个可导入的模块，直接执行只会定义函数。第 9 节给它传入模型、执行器和事件预期。

### 位置一：外层为什么把 again 初始化为 true？

第一次没有工具结果，但必须先请求一次模型。外层选中了 follow-up，或还需要履行显式继续时，也必须至少请求一次。把初值写成 `false`，第一次又没拿到修正消息时，内层会被整段跳过。

### 位置二：两次 shift 分别在哪里？

开头取一次已排队的修正，普通轮末再取修正。只有内层停下才会执行 `options.followUps?.shift()`。`shift` 会消费外部传入的数组。为了观察队列是否真的被取走，测试会保留数组引用。每个独立用例应按需准备新数组。

### 位置三：为什么截断也要产生一个结果？

执行器收到的路径可能正好是合法字符串。若助手原本还想补充参数，依靠这个残缺请求执行存在风险。这里让它进入错误路径，并保留 `toolCallId`。下一次模型仍能看到这次失败，测试也能检查 `execute` 是否一次都没有进入。

### 位置四：异常和预算如何区分？

`decide` 返回错误或取消助手消息时，调度器保存它、调用收尾函数、发出两项结束事件。教学程序额外设置了 `maxTurns`，用来发现模型反复请求同一操作的情况。超限是测试代码主动抛出的异常，调用方不会拿到普通返回值。真实 Pi 主循环没有这里默认的八轮限制。

---

# 6. 从第一次调用到最终回答的全过程

```mermaid
sequenceDiagram
    participant U as 输入
    participant L as runLoop
    participant M as 模型入口
    participant T as 读取工具
    U->>L: U 查询版本
    L->>M: H U
    M-->>L: C 读取请求 read-1
    L->>T: read-1 与参数
    T-->>L: R 含 ^6.0.0
    L->>L: 记录结果，完成第一轮
    L->>M: H U C R
    M-->>L: A 回答 ^6.0.0
    L->>L: 无其他任务，完成第二轮
    L-->>U: 本次新增 U C R A
```

下面的片段把 [启动入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L111-L135) 和 [循环主体](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L172-L330) 缩写成伪代码。为了专注因果顺序，先省略重试、异常分支、准备钩子和队列。

```text
01 本次新增 = 初始输入的副本
02 当前上下文 = 旧记录 + 初始输入
03 发出 agent_start 与第一轮 turn_start
04 重复
05     消费模型流，助手消息进入当前上下文
06     本次新增追加助手消息
07     从助手消息中筛出工具调用
08     执行需要处理的调用并得到成批结果
09     同时把结果加入当前上下文与本次新增
10     把本轮信息交给 finishTurn
11     发出 turn_end
12     若还有工作，准备下一轮并发出 turn_start
13     否则退出
14 发出 agent_end
```

## 6.1 第 01–03 行

假设用户上一轮问过“这是什么项目”，已有一问一答。当前请求需要参考它们，但本次完成后返回的新增列表不应再包含那两项。把两份数组画成同一份，会导致持久化时重复追加旧记录。

## 6.2 第 05–06 行

留意 [streamAssistantResponse 的最后几行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L448-L478)。助手消息进入当前上下文的动作在流处理函数内部发生。流有开始事件时，草稿通常已经占据一个位置，最终结果会替换它。若没有建立过这个位置，则补入完成项。回到 `runLoop` 只需把消息计入 `newMessages`。在第 06 行再向当前上下文写一次，会造成重复的助手调用。

## 6.3 第 07–09 行

内核检查 `message.content` 中的调用块。只有工具结果进入当前上下文，下一次模型请求才有相应的输入依据。把结果只通知给 UI，不能保证它出现在下一次请求里。

## 6.4 第 10–14 行

收尾策略可以读取当前这轮的消息与结果。即使希望提前结束，已经发生的执行仍然需要完整呈现给监听器。比较 [官方顺序断言](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1231-L1284) 中最后三个元素，依次是工具结果消息完成、执行 `finishTurn`、发出 `turn_end`。

## 判断一次读取何时才算完成

从工具角度，读取函数返回文件内容就完成了。从编排角度，对应的结果还需要与调用配对并写入历史。从用户角度，他仍在等待能说明声明版本的答案。因此“工具执行耗时”和“用户等到结论的时间”常常不同。把三者记在一条时间线上，才能定位瓶颈。

---

# 7. 事件日志为什么不能直接代表模型输入

设想观察到了以下事件，省略开始事件与内容增量。

```text
message_end             user
message_end             assistant，含 read-1
tool_execution_end      read-1
message_end             toolResult，关联 read-1
turn_end                1 个结果
message_end             assistant，回答版本
turn_end                0 个结果
agent_end
```

这份记录能说明结果消息发出过。接下来应用可能在下一轮替换上下文，也可能在 `transformContext` 中错误地过滤掉所有工具消息。因此模型是否真正获得结果，还要到 `streamFn` 或模拟 Provider 的输入中检查。

| 想证明的事实 | 首选观测点 |
| --- | --- |
| 文件动作实际执行一次 | 工具函数体内计数 |
| 结果以正确身份返回 | `toolResult.toolCallId` |
| 下一次请求携带了文件内容 | Provider 收到的消息 |
| 用户得到正确回答 | 最终助手消息内容和停止原因 |

如果用户说“助手每次都重新读取同一文件”，先查前一轮结果是否到达下一次请求。若没有到达，调查结果回填和消息转换。若已经到达，再检查工具是否只返回了截断提示或错误文本。

## 7.1 从同一个模型输入反推两种事件轨迹

换一个初始条件。工具声明已经在系统消息里，第一条输入可能来自新提交，也可能来自恢复出来的历史。

```text
新启动    agent_start → turn_start → message_end:user → message_end:assistant
历史续跑  agent_start → turn_start →                    message_end:assistant
```

这里忽略了起始与增量消息事件。模型第一次接到的输入都是 `[system, user]`，但只有新启动一行会在此次运行的新增事件中再出现 `user`。要验证恢复路径，单独检查两次模型输入不够，还要检查本次新增消息。

## 7.2 给两个实现规定同一种观察方式

实验将比较 `agent_start`、`turn_start`、`message_end`、工具开始与结束、`turn_end`、`agent_end`。两边都记录角色和调用 ID。真实内核还会发出 `message_start` 和若干 `message_update`，教学版不模拟这两类事件。

如果一次测试只比对两份日志彼此相等，两个实现碰巧犯同样的错误还能通过。因此还要单独检查输入长度、目标路径、读取次数和最终内容。特别是把正常响应改成 `length`：事件种类可以完全相同，函数入口次数却必须从一变成零。

---

# 8. 源码精读：两次模型请求是怎样连起来的？

在图上画两条线。第一条记录数组中的数据，第二条记录决定是否继续的变量。以下片段截取自 v1.12.0 的 `agent-loop.ts`，同一阅读点可能对应同一函数中的几个分支。

## 8.1 阅读点一：最开始的 turn_start 藏在哪里？

从公开的 `runAgentLoop` 入口进入。先别跳到双层循环，观察输入和前几个事件。

[agent-loop.ts · 111–135 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L111-L135)

```typescript
const initialMessages = declareToolChanges(context, prompts);
const newMessages: AgentMessage[] = [...initialMessages];
const currentContext: AgentContext = {
    ...context,
    messages: [...context.messages, ...initialMessages],
};

await emit({ type: "agent_start" });
await emit({ type: "turn_start" });
for (const message of initialMessages) {
    await emit({ type: "message_start", message });
    await emit({ type: "message_end", message });
}
```

原有两条历史 `H₁ H₂`，工具声明已就绪，此次只提交一条用户消息 U。此时 `initialMessages = [U]`，`newMessages = [U]`，`currentContext.messages = [H₁, H₂, U]`。旧记录不会再次触发新输入的消息事件。

### 观察重点

把 `turn_start` 的断点只放在 `runLoop` 内部，为什么有两次模型调用却只停一次？

第一轮的启动在外层入口，进入 `runLoop` 时已经发生。循环内部只在有上一轮快照时发出后续的同名事件。若还观察到一条额外系统消息，回看 `declareToolChanges` 是否需要补充工具声明。

---

## 8.2 阅读点二：为什么准备下一轮时还要再看一次队列？

第一轮完成后，`lastCompletedTurn` 才有值。下一轮可借此调用准备钩子，例如用压缩后的数组替换上下文。

[agent-loop.ts · 183–208 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L183-L208)

```typescript
while (hasMoreToolCalls || pendingMessages.length > 0) {
    let preparedMessages: AgentMessage[] = [];
    if (lastCompletedTurn) {
        const nextTurnSnapshot = await config.prepareNextTurn?.(lastCompletedTurn);
        if (nextTurnSnapshot) {
            currentContext = nextTurnSnapshot.context ?? currentContext;
            preparedMessages = nextTurnSnapshot.messages ?? [];
```

接着阅读准备之后的判断。

[agent-loop.ts · 210–226 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L210-L226)

```typescript
    if (pendingMessages.length === 0) {
        pendingMessages = (await config.getSteeringMessages?.()) || [];
    }
    await emit({ type: "turn_start" });
}
```

模拟一次耗时准备。第一次轮末检查时队列空，准备期间用户发来“只读依赖”。第二次检查可以把它收进即将开始的请求。若第一次已经取到 S1，准备期间又到 S2，这个条件不会再取一批。

### 观察重点

为什么不无条件检查两次？

逐条模式承诺每次只送出一条排队修正。连续取两次会在同一轮消耗两条，或把原先拿到的一条覆盖掉。后面的循环按准备消息在前、待发消息在后的顺序发事件、写入两个数组，最后清空本轮 `pendingMessages`。

---

## 8.3 阅读点三：如果模型响应失败，执行到哪一步会停？

上方的 `prepareRequest` 可以再次更新本次请求配置。真正发起请求后，先保存助手消息，再看停止原因。

[agent-loop.ts · 228–265 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L228-L265)

```typescript
// Stream assistant response
const message = await streamAssistantResponse(currentContext, config, signal, emit, streamFunction);
newMessages.push(message);

if (message.stopReason === "error" || message.stopReason === "aborted") {
    lastCompletedTurn = {
        message,
        toolResults: [],
        context: currentContext,
        newMessages,
    };
    await config.finishTurn?.(lastCompletedTurn, signal);
    await emit({ type: "turn_end", message, toolResults: [] });
    await emit({ type: "agent_end", messages: newMessages });
    return;
}
```

同样是第一轮，设模型返回 `stopReason = "aborted"`。本次新增记录从 `[U]` 变为 `[U, A取消]`。即使消息里已有一段调用预览，本轮结果列表依然是空数组，事件依次是 `turn_end` 和 `agent_end`。

### 观察重点

在 `finishTurn` 返回 `{ action: "continue" }` 能否修复这个错误？

这里没有变量接收返回决定，紧随其后的 `return` 终止了当前 Run。收尾钩子仍有机会记录失败。这个分支讨论的是已经得到错误或取消助手消息的路径。执行器本身抛错时，还要结合上一讲的 `runWithLifecycle` 来看。

---

## 8.4 阅读点四：调用结果为什么要追加两次？

响应通过前一关后才提取调用。假设 `content = [text, toolCall(read-1)]`，筛选后只剩一个调用块。

[agent-loop.ts · 267–287 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L267-L287)

```typescript
// Check for tool calls
const toolCalls = message.content.filter((c) => c.type === "toolCall");

const toolResults: ToolResultMessage[] = [];
hasMoreToolCalls = false;
if (toolCalls.length > 0) {
```

接着跟踪工具批次。为了看清分派，下面从定义 `executedToolBatch` 的位置继续。

[agent-loop.ts · 276–287 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L276-L287)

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
```

| 路径 | 是否调用 read 实现 | 写入两份数组的内容 |
| --- | --- | --- |
| 普通成功 | 是 | `read-1` 对应的正文结果 |
| 缺少必填路径，验证失败 | 否 | `read-1` 对应的错误结果 |
| 长度截断且有调用块 | 否 | `read-1` 对应的截断说明 |

### 观察重点

漏掉其中一个 `push` 会怎样？

漏掉 `currentContext` 的追加，模型下一轮可能看不到工具结果。漏掉 `newMessages` 的追加，调用方只依赖本次返回值时会漏掉这一项。两次追加发生在不同数组中，工具没有被执行两次。批次返回的 `terminate` 只影响这里的自然继续条件，还得检查后续决定。

---

## 8.5 阅读点五：自然请求和显式继续会叠加成两轮吗？

来到本轮最后一个关键位置。先看 `turn_end` 前后各做了什么。

[agent-loop.ts · 289–308 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L289-L308)

```typescript
const decision = await config.finishTurn?.(lastCompletedTurn, signal);
await emit({ type: "turn_end", message, toolResults });

if (decision?.action === "end") {
    await emit({ type: "agent_end", messages: newMessages });
    return;
}

explicitContinuation = decision?.action === "continue";
pendingMessages = (await config.getSteeringMessages?.()) || [];
if (hasMoreToolCalls || pendingMessages.length > 0) {
    explicitContinuation = false;
}
```

内层循环没有自然工作才会落到下面。

[agent-loop.ts · 310–329 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L310-L329)

```typescript
const followUpMessages = (await config.getFollowUpMessages?.()) || [];
if (followUpMessages.length > 0) {
    // Set as pending so inner loop processes them
    explicitContinuation = false;
    pendingMessages = followUpMessages;
    continue;
}

// No natural request was selected, so fulfill the continuation decision with one context-only turn.
if (explicitContinuation) {
    explicitContinuation = false;
    continue;
}
```

将第一轮的决定固定为 `continue`，随后各轮不再提出额外要求，分别代入三种情况。

| 在哪里发现工作 | `explicitContinuation` 的变化 | 下一次请求末尾 |
| --- | --- | --- |
| 已有工具结果且批次允许自然继续 | true → false | toolResult |
| 无工具，只有 follow-up | true → false，待发集合取得后续任务 | user |
| 自然工作全空 | true → false，外层重新进入 | assistant |

### 观察重点

第三种情况为什么能继续？如果外层重启时 `hasMoreToolCalls` 已为假，内层岂不会被跳过？

回到 [外层循环开头](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L187-L192)，每次进入该层都会重新声明 `hasMoreToolCalls = true`。这正是没有新消息时仍能基于现有上下文发起一次请求的原因。若选择 `end`，函数在进入所有这些检查前就已经退出。

---

## 8.6 阅读点六：从历史继续时，哪几行没有再次执行？

前五个位置从新输入出发。现在回到 [agentLoopContinue](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L80-L109)。入口先检查空数组和助手尾项，再交给下面这个回调版本的实现。

[agent-loop.ts · 137-160 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L137-L160)

```typescript
const newMessages: AgentMessage[] = [];
const currentContext: AgentContext = { ...context };

await emit({ type: "agent_start" });
await emit({ type: "turn_start" });

await runLoop(currentContext, newMessages, config, signal, emit, streamFn ?? getDefaultStreamFn());
return newMessages;
```

代入 `context.messages = [S, U]`。当前上下文已经有用户问题，而 `newMessages` 从空数组开始。因此第一条完成消息通常是助手的决定 C。上面的 `runAgentLoop` 还会遍历 `initialMessages` 并发出新输入事件，这里没有相应的循环。

### 观察重点

新启动路径会构造新的消息数组，续跑代码里的 `{ ...context }` 只复制上层对象，`messages` 数组仍然可能和调用者共享。低层调用方若需要保留“恢复前的历史”，应在进入之前复制数组。第 9 节会为每次比较分别传入副本。

为什么不在这里替调用方判断所有自定义角色是否可以续跑？读 [入口注释](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L72-L79)。最终能发出的消息还要经过 `convertToLlm`。原始尾项通过检查，不代表目标服务一定能接受转换后的请求。

---

## 一个必须单独验证的顺序

把 `finishTurn` 临时想成一名统计员。如果统计员读取上下文时工具结果还没有写入，它就无法判断本轮完成了哪些动作。官方测试把最后几个事件与回调依次记录，再断言工具结果消息先完成，随后执行 `finishTurn`，最后触发 `turn_end`。这也解释了为什么从 `turn_end` 回调修改刚刚那次决定可能为时已晚。

---

# 9. 动手实验

## 实验一：让自己的循环与 Pi 逐项对账

**难度** ★★★★☆　**预计时间** 25 分钟　**前置条件** 已保存第 5 节的 `06-scheduler.mts`。

### 步骤一：先给两个实现准备同样的考题

先查声明值，再补一份清单。我们要覆盖四种组合。每种组合都让自己的调度器和真实 Pi 各运行一次。

| 起点 | 第一条响应 | 实际读取次数 | 第一次回答 | 最终新增数量 |
| --- | --- | ---: | --- | ---: |
| 新提问 | 正常调用 | 1 | ^6.0.0 | 6 |
| 新提问 | 截断调用 | 0 | 无法确认 | 6 |
| 已恢复问题 | 正常调用 | 1 | ^6.0.0 | 5 |
| 已恢复问题 | 截断调用 | 0 | 无法确认 | 5 |

先不要看实现，想一想，相较于没有“补清单”的单任务，第一行多出了哪两条消息？这里的“补清单”是已排队的后续需求，会新增一次用户输入和一条助手回答。系统声明 S 从最初就存在，两条路径都不把它计入新增。

### 步骤二：用同一个 decide 处理两份输入

新建 `06-compare.mts`。

```ts
import assert from "node:assert/strict"
import {
  agentLoop, agentLoopContinue, type AgentLoopConfig, type AgentEvent,
  type AgentTool, type StreamFn
} from "@earendil-works/pi-agent-core"
import { obj, str } from "@earendil-works/pi-schema"
import {
  createModels, createInitialSystemMessage, toToolDeclaration, fauxProvider,
  fauxAssistantMessage, fauxToolCall, type Message, type UserMessage
} from "@earendil-works/pi-ai"
import { schedule } from "./06-scheduler.mts"

const user = (content: string): UserMessage => ({ role: "user", content, timestamp: 1 })
const question = user("TypeScript 声明版本？")
const schema = obj({ path: str() })

function trace(e: AgentEvent) {
  if (e.type === "message_end") return e.type + ":" + e.message.role
  if (e.type === "tool_execution_start" || e.type === "tool_execution_end") {
    return e.type + ":" + e.toolCallId
  }
  if (e.type === "message_update" || e.type === "message_start") return
  return e.type
}

async function compare(truncated: boolean, resume: boolean) {
  const reads: string[] = []
  const snapshots: string[][] = []
  const read = async (path: string) => {
    if (path !== "package.json") throw Error("未知文件")
    reads.push(path)
    return '{"dependencies":{"typescript":"^6.0.0"}}'
  }
  const tool: AgentTool<typeof schema> = {
    name: "read", label: "读取", description: "读取清单", parameters: schema,
    async execute(id, args) {
      return { content: [{ type: "text", text: await read(args.path) }], details: { id } }
    }
  }
  const system = createInitialSystemMessage(undefined, [toToolDeclaration(tool)])!
  const history: Message[] = resume ? [system, question] : [system]
  const first = () => fauxAssistantMessage(
    fauxToolCall("read", { path: "package.json" }, { id: "read-1" }),
    { stopReason: truncated ? "length" : "toolUse" }
  )
  function decide(messages: readonly Message[]) {
    snapshots.push(messages.map(m => m.role))
    const last = messages.at(-1)
    if (last?.role === "user" && last.content === "补清单") {
      return fauxAssistantMessage("清单完成")
    }
    if (last?.role === "user") return first()
    assert.ok(last?.role === "toolResult" && last.toolCallId === "read-1")
    assert.equal(last.isError, truncated)
    const block = last.content[0]
    assert.ok(block?.type === "text")
    return fauxAssistantMessage(last.isError
      ? "无法确认" : JSON.parse(block.text).dependencies.typescript)
  }

  const local = await schedule({
    history, prompt: resume ? undefined : question,
    decide: async input => decide(input),
    execute: async call => {
      if (call.name !== "read" || typeof call.arguments.path !== "string") {
        throw Error("调用不合法")
      }
      return read(call.arguments.path)
    },
    followUps: [user("补清单")]
  })
  assert.equal(reads.length, truncated ? 0 : 1)
  assert.equal(local.context.length, 7)
  assert.equal(local.added.length, resume ? 5 : 6)
  reads.length = 0

  const models = createModels()
  const f = fauxProvider()
  models.setProvider(f.provider)
  f.setResponses([0, 1, 2].map(() => ctx => decide(ctx.messages)))
  const later = [user("补清单")]
  const config: AgentLoopConfig = {
    model: f.getModel(),
    convertToLlm: items => items.filter((m): m is Message =>
      ["system", "user", "assistant", "toolResult"].includes(m.role)),
    getFollowUpMessages: async () => later.splice(0, 1)
  }
  const streamFn: StreamFn = (m, c, o) => models.streamSimple(m, c, o)
  const ctx = { messages: [...history], tools: [tool] }
  const stream = resume
    ? agentLoopContinue(ctx, config, undefined, streamFn)
    : agentLoop([question], ctx, config, undefined, streamFn)

  const actual: string[] = []
  for await (const e of stream) {
    const label = trace(e)
    if (label) actual.push(label)
  }
  const added = await stream.result()
  assert.deepEqual(actual, local.events)
  assert.deepEqual(added.map(m => m.role), local.added.map(m => m.role))
  assert.equal(reads.length, truncated ? 0 : 1)
  assert.equal(f.state.callCount, 3)
  assert.equal(snapshots.length, 6)
  assert.deepEqual(snapshots.slice(0, 3), snapshots.slice(3))
  assert.deepEqual(snapshots[1], ["system", "user", "assistant", "toolResult"])
  for (const messages of [added, local.added]) {
    const reply = messages.at(-3)
    assert.ok(reply?.role === "assistant" && reply.stopReason === "stop")
    const block = reply.content[0]
    assert.ok(block?.type === "text")
    assert.equal(block.text, truncated ? "无法确认" : "^6.0.0")
    const final = messages.at(-1)
    assert.ok(final?.role === "assistant" && final.stopReason === "stop")
    assert.deepEqual(final.content[0], { type: "text", text: "清单完成" })
  }
  if (!resume && !truncated) console.log(actual.join(" → "))
  console.log({ truncated, resume, added: added.length, reads: reads.length })
}

for (const resume of [false, true]) {
  await compare(false, resume)
  await compare(true, resume)
}
```

### 步骤三：手工核对新增消息和输入快照

运行 `node 06-compare.mts`。第一条长日志按轮次换行后如下。

```text
agent_start
  turn_start → message_end:user → message_end:assistant
             → tool_execution_start:read-1 → tool_execution_end:read-1
             → message_end:toolResult → turn_end
  turn_start → message_end:assistant → turn_end
  turn_start → message_end:user → message_end:assistant → turn_end
agent_end
```

四条计数结果应与步骤一的表格一致。接着在 `assert.equal(snapshots.length, 6)` 前打印数组。每次比较先运行自己的实现，再运行真实 Pi，各产生三份快照。

```text
请求一    system user
请求二    system user assistant toolResult
请求三    system user assistant toolResult assistant user
```

看代码里的 `messages.at(-3)`。最后两项是后续问题和清单回复，倒数第三项才是首次任务的回答。若总是检查数组最后一个元素，即使文件版本错了，只要最后输出“清单完成”，测试也无法揭示错误。

### 步骤四：每次制造一个错误

| 修改 | 哪个检查能抓住问题 |
| --- | --- |
| 在自写循环的 `record` 中只写 `added`，漏写 `context` | 模型第一次没有收到原始问题，决策函数无法按预期处理尾项 |
| 将 `if (message.stopReason === "length")` 那一行删除 | 截断时实际执行了 read，或决策函数发现结果缺少错误标记 |
| 在续跑分支额外传入同一个用户问题 | 输入或新增数量比预期多一项 |
| 仅在一份实现里把 `turn_end` 放到结果事件之前 | 逐项事件比较失败，最终文本即使一样也不能通过 |

本例在共同的 `decide` 里检查工具结果的角色、调用 ID、错误标志和版本来源。对模拟服务而言，回调里的断言失败可能被服务封装为错误终态。所以最后还要在外部检查调用总数和响应内容。

### 步骤五：让内外层处理不同的继续条件

再写一个短测试。第一次收到文字回答时，用户要求“只写一行”。同时已有后续任务“补清单”。我们让前三轮收尾都要求继续。请先猜第四次请求的末项是用户消息还是助手消息。

新建 `06-edges.mts`。

```ts
import assert from "node:assert/strict"
import { fauxAssistantMessage, type UserMessage } from "@earendil-works/pi-ai"
import { schedule } from "./06-scheduler.mts"

const user = (content: string): UserMessage => ({ role: "user", content, timestamp: 1 })
const queue: UserMessage[] = []
const tails: string[] = []
const options: Parameters<typeof schedule>[0] = {
  history: [], prompt: user("初稿"), steering: queue, followUps: [user("补清单")],
  async decide(input) {
    const last = input.at(-1)
    tails.push(last?.role === "user" ? String(last.content) : "沿用上下文")
    if (tails.length === 1) queue.push(user("只写一行"))
    return fauxAssistantMessage("完成")
  },
  execute: async () => { throw Error("不应执行工具") },
  finish: () => tails.length <= 3 ? "continue" : undefined
}
const result = await schedule(options)
assert.deepEqual(tails, ["初稿", "只写一行", "补清单", "沿用上下文"])
assert.equal(result.events.filter(e => e === "turn_end").length, 4)
console.log(tails)

for (const reason of ["error", "aborted"] as const) {
  let finishes = 0
  const pending = [user("不应消费")]
  const r = await schedule({
    ...options, followUps: pending,
    decide: async () => fauxAssistantMessage("", { stopReason: reason }),
    finish: () => { finishes++; return "continue" }
  })
  assert.equal(finishes, 1)
  assert.equal(pending.length, 1)
  assert.deepEqual(r.events.slice(-2), ["turn_end", "agent_end"])
}
await assert.rejects(schedule({
  ...options, maxTurns: 2, finish: () => "continue"
}), /轮次超限/)
console.log("错误、取消和预算检查通过")
```

运行 `node 06-edges.mts`，首行的四个值依次是“初稿”“只写一行”“补清单”“沿用上下文”。它们分别来自启动输入、内层修正、外层取出的新任务、没有其他工作时被显式要求的那次请求。

最后两个错误用例让 `finish` 故意给出 `continue`。若错误仍被当成可继续状态，后续任务会被提前取出。`pending.length` 为一，证明这一条并未被消费。

## 实验二：让“复查一次”和自然请求合并

**难度** ★★★☆☆　**预计时间** 15 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

用户希望每次首次回答后至少还有一次检查。如果第一轮已要求读取文件，自然产生的第二次请求可以完成检查。如果第一轮直接给出文字，就需要策略额外请求一次。用同一个 `finishTurn` 分别运行这两条路径。

新建 `06-continue.mts`。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import { obj } from "@earendil-works/pi-schema"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall
} from "@earendil-works/pi-ai"

async function inspect(withTool: boolean) {
  const models = createModels()
  const f = fauxProvider()
  models.setProvider(f.provider)
  const call = fauxToolCall("read", {}, { id: "check-1" })
  f.setResponses([
    withTool
      ? fauxAssistantMessage(call, { stopReason: "toolUse" })
      : fauxAssistantMessage("初步结论"),
    fauxAssistantMessage("复查完成")
  ])
  const counts: number[] = []
  const tails: string[] = []
  const agent = new Agent({
    initialState: {
      model: f.getModel(),
      tools: [{
        name: "read", label: "查版本", description: "读取版本声明",
        parameters: obj({}),
        async execute() {
          return { content: [{ type: "text", text: "5.8.3" }], details: {} }
        }
      }]
    },
    streamFn: (m, c, o) => {
      tails.push(c.messages.at(-1)?.role ?? "empty")
      return models.streamSimple(m, c, o)
    },
    finishTurn: ({ toolResults }) => {
      counts.push(toolResults.length)
      if (counts.length === 1) return { action: "continue" }
    }
  })
  await agent.prompt("给出声明版本，再复核一次")
  assert.equal(f.state.callCount, 2)
  assert.deepEqual(counts, withTool ? [1, 0] : [0, 0])
  assert.deepEqual(tails, ["user", withTool ? "toolResult" : "assistant"])
  console.log({ withTool, counts, tails })
}

await inspect(false)
await inspect(true)
```

运行 `node 06-continue.mts`，把 `counts` 和 `tails` 并排放好。

第一条路径的第二次请求末尾是一条助手消息。循环没有人为添加一条“继续”的用户消息。第二条路径自然地以 `toolResult` 结尾。两组请求次数都为 2。这里用“复查完成”的预设回答检验控制流，不代表模型具备判断第一份结论质量的能力。

**为什么不调用外层 `agent.continue()`？** 这条路径仍在同一个 Run 内。没有工具等自然续转条件时，由外层循环安排重新进入内层循环，沿用已有上下文。第 05 讲的 `agent.continue()` 是从空闲的 Agent 启动另一段执行，它有额外的历史尾项检查。相似的名字指向了不同的入口。

**反例**　将 `counts.length === 1` 改为 `counts.length < 3` 并增加第三条文本响应脚本。先把打印移到所有断言之前。把请求数预期改成 3，结果数预期改成有工具时 [1, 0, 0]、无工具时 [0, 0, 0]，两个预期尾项数组最后都添加一项 `assistant`。观察第三次请求的末尾消息。如果无条件在每轮结束时要求继续，真实服务可能持续消耗配额。应给继续策略设置可说明的预算和停止条件。

对比两组输出。观察到每组都产生两次请求时，先别下结论，再检查请求最后一个消息角色是否不同。

```text
无工具    每轮结果 [0, 0]    请求末尾 [user, assistant]
有工具    每轮结果 [1, 0]    请求末尾 [user, toolResult]
```

这里第一组的第二次请求只凭已有历史继续。第二组还会处理读取结果。策略要求相同，触发下一轮的条件不同。

---

# 10. 工程设计思考

## 10.1 什么才算重复请求

如果用户输入相同，但上下文已经多了工具返回、配置变更或另一条用户调整，系统有充分理由重新询问模型。反过来，即使消息内容完全相同，重试一个未获响应的请求也可能是合理策略。做去重前应明确你是在防止重复展示、重复请求模型，还是防止重复写入。这三个目标需要不同证据。

## 10.2 如何避免无限循环

把“运行最多 8 轮”作为教学产品的一道预算限制，再加一项“同一读取连续三次返回同一错误，停止并报告原因”。第一项保证有界，第二项让用户尽快知道当前缺少什么条件。不要在 `streamFn` 里把所有重复调用都当错误，因为前一次读取之后文件可能已经改变。

## 10.3 为什么工具异常和模型异常的处理不同

如果文件不存在，工具可以把失败写成一份配对结果，后续模型还可能改用正确路径。若模型流本身已经失败，当前助手消息可能不完整，内核选择结束这段运行。恢复策略应能区分“模型还可以分析一份错误结果”和“这次推理已经无法完整继续”。

## 10.4 能否只用事件回放代替模型输入检查？

看见结果消息说明某个监听器收到了它。后续还可能有上下文替换、过滤、自定义角色转换。若要判断第二次请求有没有获得 `read-1`，在模型入口检查该 ID 和正文。若要判断回答是否依赖它，再改变输入，比较答案是否跟着改变。这两项检查能发现不同类型的故障。

---

# 11. 本讲知识地图

```text
runAgentLoop
├── 建立本次输入与新增消息集
├── runLoop
│   ├── 内层：工具结果、steering
│   ├── 外层：follow-up、未满足的显式继续
│   └── 错误、取消、策略结束
└── agent_end 后交还上层
```

# 12. 课后练习

## 12.1 基础理解题

1. 一次用户输入一定只有一次 `turn_start` 吗？
2. 第一轮进入内层循环时 `hasMoreToolCalls` 为什么为真？
3. 哪一处写入当前上下文中的最终助手消息？
4. 什么决定下一轮是否携带一个结果？
5. 错误分支是否会跳过 `finishTurn`？

<details>
<summary>点击查看参考答案</summary>

1. 一次输入可以引起多轮，每轮都有自己的启动事件。
2. 它保证首次进入循环，尚不能说明已有调用。
3. `streamAssistantResponse` 在草稿位置替换或补入最终消息。
4. 先写入当前上下文，再看后续是否发出请求，以及准备、转换、编码有没有保留该结果。
5. 得到错误助手消息时仍调用可选钩子，忽略返回的继续决定。

</details>

## 12.2 架构分析题

若开发者只将结果写入 `newMessages`，界面报告读取完成，助手也返回固定的 `5.8.3`。这次测试哪里有盲点？请设计两个相互独立的断言。

<details>
<summary>点击查看参考答案</summary>

记录工具函数体内的路径，断言 `package.json` 确实只被读取一次。另在第二次请求入口查找相同调用 ID、成功标志和内容。用新版本样本替换旧值时，预期答案也应随之改变。模拟器固定回答只能证明预设被消费。

</details>

## 12.3 执行过程推演题

已有五条历史，一条新问题先触发读取 `package.json`，根据其中的配置名再读取 `tsconfig.json`，第三轮直接作答。没有其他附加消息。每轮结果数、上下文长度和本次新增长度如何变化？如果两项调用改成同轮提出呢？

<details>
<summary>点击查看参考答案</summary>

串联时三轮结果数为 [1,1,0]，各轮末上下文长度为 8、10、11，新增长度为 3、5、6。同轮提出时首轮只有一条带两个调用块的助手消息，两轮结果数为 [2,0]，上下文长度为 9、10，新增长度为 4、5。若第二个文件名必须从首个结果读出，并发方案在任务语义上不可用。

</details>

## 12.4 开放思考题

产品希望模型失败时自动再试一次，开发者打算在 `finishTurn` 对 `error` 返回 `continue`。请提出替代设计，并说明已经完成写操作时如何处理。

<details>
<summary>点击查看参考思路</summary>

错误路径不会消费返回决定。由上层持有重试预算并区分临时错误、用户取消和永久配置错误。重试前确认已经落地的操作，写入结果不明时先读取外部状态或用幂等标识去重。界面同时保留每个底层 Run 和上层任务的最终状态，避免把第一次 `agent_end` 误作整个恢复过程完成。

</details>

---

# 13. 源码阅读清单

| 顺序 | 源码位置 | 带着问题读 |
| --- | --- | --- |
| 1 | [Agent 包装层](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L446-L473) | 哪个回调把事件交回有状态的对象？ |
| 2 | [启动入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L111-L135) | 第一轮启动前准备了哪些消息？ |
| 3 | [第 184–226 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L184-L226) | 哪一轮开始需要上一轮快照？ |
| 4 | [第 228–265 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L228-L265) | 错误与取消如何收尾？ |
| 5 | [第 267–287 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L267-L287) | 在哪一步为截断调用补错误结果？ |
| 6 | [第 289–329 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L289-L329) | 有自然请求时如何满足显式继续？ |
| 7 | [streamAssistantResponse 的最后几行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L448-L478) | 流式草稿怎样被最终助手消息替换？ |
| 8 | [官方顺序断言](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1231-L1284) | 工具结果、收尾策略与事件如何排序？ |
| 9 | [官方继续策略测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1340-L1470) | 哪些测试能证明只多请求了一次？ |

---

# 14. 本讲总结

上一讲看到两次 `turn_start`，现在我们已经能找到它们各自发生的位置，还能自己写出产生这份日志的循环。

**第一，新启动和历史续跑共用调度逻辑。** 问题已经保存在历史里时，续跑不用再生成一条用户输入。

**第二，内层处理当前工作，外层挑选后续任务。** 读取结果和调整消息通常先进入接下来的请求，追加任务要等当前目标本可停止。

**第三，两张消息表用途不同。** 当前上下文供模型决策，新增列表交还本次运行的产物。

**第四，继续请求有不同来源。** 一次自然产生的下一轮可以满足显式复查要求。错误和取消响应则在收尾后退出。

**第五，检查一次运行需要同时看事件和数据。** 正常读取与截断可以产生相同的关键事件顺序。函数计数、输入快照和答案才能解释发生了什么。

---

# 15. 下一讲预告

## 第 07 讲：工具系统与并发执行

现在用户希望查项目目录、读取清单，再从源码中搜索一段文字。如果三个路径事先都已知，能否把这三件事放进同一轮？

| 学习内容 | 要解决的问题 |
| --- | --- |
| 工具注册和参数约束 | 模型能发现哪些操作，哪些输入允许执行？ |
| 串行与并行 | 哪些操作应该等待前一项？ |
| 工具进度和异常 | 怎样显示扫描进度，怎样把拒绝和失败反馈给模型？ |
| 完成顺序和消息顺序 | 搜索先返回时，如何保证读取结果没有配错？ |

下一讲将实现目录查询、文件读取和文本搜索三个工具，用可控的并发顺序核对每次调用的进度、正文和历史位置。

[上一讲 · 第 05 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-05) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 07 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-07)

---

<a id="lesson-07"></a>

# 第 07 讲：工具系统与并发执行

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆

---

## 0. 本讲导读

读完第 06 讲的双层循环，试着把那段 `await read(...)` 扩展成一个小项目助手。

> 帮我检查 package.json 的 TypeScript 声明，再列一下根目录，看看 index.ts 有没有直接导入 typescript。

三个路径事先都知道。把三个操作顺着写下来并不难。第一个文件可能需要较久，后面两项一定要等它读完吗？

假设你打开调试器，先看到了 `index.ts` 的命中行，第二个到的是目录，最后才看到清单。用户却问，为什么第一张标着“项目清单”的卡片里是一行导入代码？另一份日志显示，已经有三次“执行结束”，真正访问过磁盘的工具却只有两个。

本讲分两步重现这些现象。先让两个同名的 `read` 争用一个显示位置，排除名称和次序带来的干扰。再把项目放进临时目录，给同一个 Agent 动态增加 `list` 和 `search`。我们将从模型入口、工具内部、事件回调和历史中各取一份证据，检查是哪一步把工作分配错了。

### 0.1 学习目标

- [ ] 区分工具声明、工具实现、模型调用、执行结果和结果消息。
- [ ] 实现文件读取、目录查询、文本搜索，并验证模型入口能发现新工具。
- [ ] 设计参数约束并找出不属于 Schema 的检查。
- [ ] 从实际参数判断前置、执行与后置阶段发生了什么。
- [ ] 预测并发批次的准备顺序、结束顺序和结果消息顺序。
- [ ] 用独立实验验证拒绝、异常和正常执行的边界。
- [ ] 解释串行、原子性和整批提前中止的不同含义。

### 0.2 本讲学习路线

| 120 分钟 | 学习任务 | 可检查的产物 |
| --- | --- | --- |
| 15 分钟 | 两个文件和同名工具 | 调用 ID 配对表 |
| 20 分钟 | 参数、三个工具和策略 | 受控的临时项目 |
| 20 分钟 | 调度和生命周期 | 三列事件记录 |
| 25 分钟 | 对照两种调度路径读源码 | 从工具声明到工具消息的调用路径 |
| 40 分钟 | 运行两组实验、复盘 | 对照三种调度与四条故障路径 |

---

延续第 05 讲的 Node 和 Pi v1.12.0 实验目录。先在第 3 节写好 `07-tools.mts`，第 9 节把 `07-project.mts` 放在它旁边。另两个短脚本可以单独运行。实验只操作新创建的临时样本，不使用真实项目或模型密钥。

# 1. 读取两个文件，只需要一个工具

现在用户同时想知道 TypeScript 的声明版本和编译目标。模型可以在一条消息里产生两个调用，A 读取 `package.json`，B 读取 `tsconfig.json`。两个调用都叫 `read`，只按工具名查找结果会出现覆盖。调用 ID 才能把参数、进度和结果关联起来。

先把 [AgentTool 接口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L485-L519) 拆成两部分。

| 供谁使用 | 关键字段 | 以读取工具为例 |
| --- | --- | --- |
| 模型 | `name`、`description`、`parameters` | 工具名、用途与必填参数 `path` |
| 本地运行时 | `execute`、`executionMode`、`prepareArguments` | 具体函数、调度方式和兼容参数转换 |

运行时可以直接执行对象上的函数。模型需要知道的是“何时该用这个工具，参数怎么填”。协议适配层负责把声明变成对应服务支持的格式。第 03 讲已经看到，同一个调用可能在两家协议里有不同的外形。这里从 Pi 统一的 `toolCall` 内容块开始。

## 1.1 从一个会丢数据的实现开始

下面是界面层的错误示例，故意只使用工具名作为键。

```typescript
const cards = new Map<string, string>()
cards.set("read", "B 完成，目标 ES2022")
cards.set("read", "A 完成，版本 ^6.0.0")
```

最后只有一张卡片。反过来，如果前端是按“谁先结束”填第一个空格，B 的编译目标就会显示在 A 的版本一栏。换成两项并排的数据，并且不再依靠完成顺序，问题才变得容易检查。

| 调用 ID | 工具 | 输入路径 | 文件里需要的字段 | 期望值 |
| --- | --- | --- | --- | --- |
| A | read | package.json | dependencies.typescript | ^6.0.0 |
| B | read | tsconfig.json | compilerOptions.target | ES2022 |

在本次助手消息内用 ID 定位。若要收集多次运行的事件，再加上会话与运行标识，避免不同测试或上游服务重用 ID 时把记录混在一起。

## 1.2 两种看起来正确的修补办法

第一种修补是按开始顺序分配两张卡片，却把第一个返回的数据填入第一张。现在会有两张卡片，可一旦 B 先完成，两个值就颠倒了。第二种修补是强制串行。这会掩盖错位问题，仍然不能修好以工具名为键的覆盖。

下面的伪代码把显示位置与身份分开。开始时先创建卡片。更新和结束都回到原来的位置。真实应用还要处理重复事件与找不到 ID 的情况。

```typescript
// 仅展示 UI 的关联逻辑
onStart(id, label) { cardsById.set(id, createCard(label)) }
onProgress(id, text) { cardsById.get(id).showProgress(text) }
onEnd(id, result) { cardsById.get(id).finish(result) }
```

**先推演。** B 先结束，A 随后失败。你应该调换两张卡片吗？不用。B 留在编译目标的位置展示 `ES2022`，A 在版本位置展示失败。第 9 节会把界面卡片换成断言，校验每次更新确实回到了自己的调用上。

---

# 2. 把一次调用分成五份数据

如果在一个参数名上同时叫它“工具”“调用”和“结果”，排查失败时就很容易从错误的位置下手。把本例中的数据逐一写出来。

```text
1. 声明   name=read, parameters={path: string}
2. 调用   id=A, name=read, arguments={path:"package.json"}
3. 参数   经过兼容处理和 Schema 校验的 {path:"package.json"}
4. 返回   content=[{type:"text",text:"..."}], details={id:"A"}
5. 消息   role=toolResult, toolCallId=A, toolName=read, isError=false, ...
```

第一份在请求模型前就存在。第二份来自模型的输出。第三份由运行时准备，第四份是本地函数的返回值，第五份再进入对话历史。对于参数非法或被拦截的调用，第五份仍可能存在，即使第四份根本没有由函数生成。

## 2.1 先声明能力，再等待模型选择

请比较以下两段简化数据。它们分别在模型回答之前和之后出现。

```json
{"name":"read","description":"读取两份项目样本","parameters":{"type":"object","properties":{"path":{"type":"string"}},"required":["path"]}}
```

```json
[
  {"type":"toolCall","name":"read","id":"A","arguments":{"path":"package.json"}},
  {"type":"toolCall","name":"read","id":"B","arguments":{"path":"tsconfig.json"}}
]
```

第一段没有 ID。它描述接下来可选择的能力，一个声明可以被使用零次或多次。第二段是同一条助手消息的两个内容块，每一块都带自己的 ID。若把工具声明存在“本次请求列表”中统计调用量，就会在模型根本没有选用工具时也多算一次。

## 2.2 注册工具和发现工具发生在同一个时刻吗？

应用启动时只提供 `read`。用户打开项目后，应用允许列目录和文本搜索。项目检查结束，关闭文本搜索。先想想，哪一份数据会变三次？

```typescript
// 只说明赋值的时机，完整代码在第 9 节
const agent = new Agent({ initialState: { tools: [read], model }, streamFn })
await agent.prompt("准备检查")
agent.state.tools = [read, list, search]
await agent.prompt("读取清单，列根目录，在 index.ts 搜 typescript")
agent.state.tools = [read, list]
await agent.prompt("结束检查")
```

应用决定对象集合，内核负责把声明变化表达在消息中。Provider 可以根据系统消息恢复当前有效的声明。这里的“动态发现”指模型请求能反映应用调整过的能力。查找扩展、从目录加载代码属于宿主的职责。

| 运行与请求 | 本地对象 | 相比之前的声明变化 | 用 `getCurrentTools` 重放消息所得名称 |
| --- | --- | --- | --- |
| 准备，第 1 次请求 | 读取 | 首个系统消息声明 read | read |
| 检查，第 2 次请求 | 读取、目录、查找 | 增加 list、search | read、list、search |
| 同一检查，第 3 次请求 | 同上 | 无 | read、list、search |
| 结束，第 4 次请求 | 读取、目录 | 移除 search | read、list |

第三次请求是第 06 讲里由工具结果自然引出的下一轮。它继承已有声明，不必按调用次数重复注册。如果只检查最近一条消息，此时只能找到工具结果，可能错判为没有工具。如果把历史所有 `toolsAdded` 做并集，到第四次又会错以为 `search` 仍可使用。

## 2.3 工具运行期间更换列表会怎样？

第 05 讲区分了对象状态和运行上下文。调用前，内核用 [createContextSnapshot](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L474-L479) 复制数组。新给 `agent.state.tools` 赋值不会自动改写已有的那份数组。本讲等每次 `prompt` 完成后才改变注册表。

这两个数组仍可指向同一个工具对象。若在运行中直接改写旧对象的字段，浅拷贝无法提供隔离。可靠做法是为下一次运行构造新集合，执行器在访问资源之前再次检查权限。单纯从新集合里删除名字，无法撤销已经发生的操作。

---

# 3. 如何设计第一个 Schema

用 `obj({ path: str() })` 可以表达“一个带必填字符串 path 的对象”。设想模型给出下面四种参数。

| 原始输入 | 是否满足这个简单约束 | 是否应读取 |
| --- | --- | --- |
| `{"path":"package.json"}` | 是 | 允许访问的样本 |
| `{}` | 缺少必填项 | 不进入函数 |
| `{"path":""}` | 空字符串仍属于字符串 | 需要额外业务限制 |
| `{"path":"notes.txt"}` | 是 | 本练习的样本集中没有它 |

Schema 验证解决的是“数据能不能按指定形状解释”。样本是否存在、用户是否允许访问、输出最大多大，需要另外检查。真实代码还会进行某些类型转换。读 [validateToolArguments](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/validation.ts#L45-L69)，找到 `structuredClone` 与 `parse`。校验过程可以转换值，工具函数接收到的参数可能和模型的原始 JSON 有差异。若检测仅基于原始文本，而执行器基于转换后的值，策略就可能检查错对象。

## 3.1 用 TypeScript 读懂调用签名

下面是去掉具体泛型细节后的接口速记。

```text
execute(
  toolCallId,      ← 当前调用的身份
  params,          ← 准备后的参数
  signal?,         ← 取消通知
  onUpdate?        ← 向外发送部分结果
) → Promise<AgentToolResult>
```

问自己：执行过程中需要显示“已扫描 3 个文件”，这句话是每次都写入最终历史，还是只更新一次界面？进度适合走 `onUpdate`。完成时需要给模型报告“找到两个依赖冲突”，要写入最终 `content`。若界面还希望显示本次读了多少字节，可以用 `details` 保存计数。

## 3.2 为正常输入写一份最小返回值

```typescript
// 教学片段，省略函数与类型定义
return {
    content: [{ type: "text", text: "^6.0.0" }],
    details: { file: "package.json", field: "dependencies.typescript" }
}
```

把版本只写进 `details`，在程序里看起来也能取到。但常规模型对话依赖 `content`，下一次请求可能缺少回答的必要数据。反过来，把所有调试信息都塞入 `content`，既浪费上下文，又可能包含用户无意提供的本地细节。先分别列出回答和界面所需字段，再决定返回结构。

## 3.3 第一个文件，建立可重复的项目样本

项目里有三份文件。读清单取得依赖范围，列目录确认样本名，在源码里搜字面量 `typescript`。这里没有安装依赖，`index.ts` 只作为一份文本。命中一行不能证明这行代码参与了构建。

| 工具 | 输入 | 需要报告的结果 | 不应泄露给模型的细节 |
| --- | --- | --- | --- |
| read | `path="package.json"` | 文件原文 | 本机临时目录的绝对路径 |
| list | `path="."` | 排好序的三行文件名 | 临时目录之外的其他文件 |
| search | `path="index.ts", query="typescript"` | 行号及命中行 | 全机其他同名文件的内容 |

新建 `07-tools.mts`。

```ts
import { mkdtemp, readFile, readdir, rm, writeFile } from "node:fs/promises"
import { tmpdir } from "node:os"
import { join } from "node:path"
import type { AgentTool, AgentToolResult } from "@earendil-works/pi-agent-core"
import { obj, str } from "@earendil-works/pi-schema"

export const files = new Map([
  ["package.json", '{"dependencies":{"typescript":"^6.0.0"}}'],
  ["tsconfig.json", '{"compilerOptions":{"target":"ES2022"}}'],
  ["index.ts", 'import ts from "typescript"\nconsole.log(ts.version)']
])

export async function withProject(run: (root: string) => Promise<void>) {
  const root = await mkdtemp(join(tmpdir(), "pi-tools-"))
  try {
    for (const [name, text] of files) await writeFile(join(root, name), text)
    await run(root)
  } finally {
    await rm(root, { recursive: true, force: true })
  }
}

function result(text: string): AgentToolResult<{ bytes: number }> {
  return { content: [{ type: "text", text }], details: { bytes: Buffer.byteLength(text) } }
}

export function projectTools(root: string, wait: (id: string) => Promise<void>) {
  const pathSchema = obj({ path: str() })
  const searchSchema = obj({ path: str(), query: str() })
  async function load(path: string, signal?: AbortSignal) {
    if (!files.has(path)) throw new Error("不是本次实验文件")
    return readFile(join(root, path), { encoding: "utf8", signal })
  }
  const read: AgentTool<typeof pathSchema> = {
    name: "read", label: "读文件", description: "读取项目样本的全文",
    parameters: pathSchema,
    async execute(id, args, signal, update) {
      update?.(result("读取 " + args.path))
      const text = await load(args.path, signal)
      await wait(id)
      signal?.throwIfAborted()
      return result(text)
    }
  }
  const list: AgentTool<typeof pathSchema> = {
    name: "list", label: "目录", description: "列出项目根目录 . 下的样本名",
    parameters: pathSchema,
    async execute(id, args, signal, update) {
      if (args.path !== ".") throw new Error("仅支持根目录")
      update?.(result("列出根目录"))
      const names = (await readdir(root)).filter(n => files.has(n)).sort()
      await wait(id)
      signal?.throwIfAborted()
      return result(names.join("\n"))
    }
  }
  const search: AgentTool<typeof searchSchema> = {
    name: "search", label: "查找", description: "在指定样本中搜索非空字面量并返回行号",
    parameters: searchSchema,
    async execute(id, { path, query }, signal, update) {
      if (!query) throw new Error("搜索词不能为空")
      const lines = (await load(path, signal)).split("\n")
      const hits: string[] = []
      for (const [i, line] of lines.entries()) {
        signal?.throwIfAborted()
        update?.(result("扫描 " + (i + 1) + "/" + lines.length))
        if (line.includes(query)) hits.push((i + 1) + ":" + line)
      }
      await wait(id)
      signal?.throwIfAborted()
      return result(hits.join("\n") || "未找到")
    }
  }
  return { read, list, search }
}
```

这个模块导出工厂和创建样本的函数，直接运行不会触发读取。第 9 节的驱动程序才会调用它。可以先把 `wait` 想象成一个立即完成的函数，它只为测试控制返回顺序。

## 3.4 按一行命中结果反向检查三个函数

从输出 `1:import ts from "typescript"` 倒着看。

1. `result` 生成文字块。`bytes` 计算回复正文的 UTF-8 字节数。它既非读取文件的字节数，也非模型的 Token 数。
2. `search` 拿到两行，第一行匹配，第二行没有匹配，进度仍应报告 `1/2` 和 `2/2`。JavaScript 数组从 0 计数，交给用户的行号从 1 开始。
3. `load` 把相对文件名限制在样本表中，再从磁盘读取内容。同一个函数也供 `read` 使用。`files` 在这里同时提供测试数据和允许的样本名，实际结果来自文件系统。
4. `list` 只接受根目录 `.`，使用 `readdir` 取得名字并排序，避免断言依赖环境的返回顺序。它和搜索都不必先拿到清单的读取结果。
5. `withProject` 用随机的新目录隔离各次运行，在 `finally` 中清理。若将来让用户指定真实项目根目录，就不能沿用删除整个根目录的清理逻辑。

**小检查。** 把搜索词换成 `TypeScript`。这段字面量搜索大小写敏感，会返回“未找到”。只要输入合法、扫描完成，零命中就是有效结果。把搜索词换成空字符串则会抛错。两者采用不同的错误标志，后续模型才能决定是否需要重新组织参数。

---

# 4. 一个工具调用要经过哪些关卡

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

沿 [prepareToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L779) 找取消、找不到工具、校验失败和显式拦截四条路径。这些路径可以产生错误结果而不进入 `execute`。前置钩子接收已校验的参数。若钩子自己更改了字段，框架不会自动再校验一次，所以修改者要维护相同约束。对照 [官方参数修改测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L581-L641)。

进入 [executePreparedToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L860) 后，`execute` 取得调用 ID、参数、取消信号和进度回调。处理函数可以抛异常，也可以返回带 `isError: true` 的结果。只返回一段写着“失败”的文字，运行时无法可靠地据此识别错误。

[工具返回结构](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L431-L455) 的 `content` 给模型使用，`details` 适合 UI 和记录。`structuredContent` 可给程序化调用者使用。要让模型知道读取结果，请把关键内容放在 `content` 中。`onUpdate` 是进度通道，接收者不能把每次进度都当作一次完成消息。

## 4.1 钩子拿到的是哪一版参数与结果？

| 位置 | 可读取的关键字段 | 能改变的决策 |
| --- | --- | --- |
| `prepareArguments` | 旧参数格式 | 在校验之前把兼容输入转换为新形状 |
| `beforeToolCall` | `toolCall` 原始块、`args` 已验证参数、`assistantMessage`、`context` | 返回 `block` 与 `reason` 拦截调用 |
| `execute` | 已准备参数、调用 ID、取消信号、进度接口 | 实际执行操作，返回结果或抛错 |
| `afterToolCall` | 上述调用数据、`result`、`isError` | 返回需要覆盖的结果字段 |

对照 [钩子类型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L66-L132) 与 [结果合并代码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L862-L910)。若后置钩子返回了新的 `content`，原内容数组会被整份替换。如果没有一同返回 `structuredContent`，原来的结构化结果可能不再与文本匹配，因此会被删除。`details` 也按整个字段替换，不能指望它递归合并。

**实际问题**　工具已经写了文件，随后 `afterToolCall` 抛出异常，用户看到错误。应该自动重试写入吗？先查看实际文件和写入记录，判断操作是否生效。后处理失败无法证明之前的写入没有发生。更可靠的实践是让写入本身可以核验，并让附属的审计失败有独立恢复路径。

## 4.2 出错后，下一轮模型能看见什么？

以 `search` 为例。四次独立实验可以复用同一个名字和 ID，放进同一批次时要给每次调用分配不同的 ID。下面假设没有改写结果的后置钩子。

| 当前调用 | 失败发生在何处 | 进入函数 | 模型可依据的结果 |
| --- | --- | --- | --- |
| 已撤下 search，调用旧名称 | 查找工具 | 否 | 找不到工具，需重新选择能力 |
| 缺少 query | 校验参数 | 否 | 参数无效，需补全搜索词 |
| query 是空字符串 | 工具业务约束 | 是 | 搜索词不能为空 |
| query 是 TypeScript | 搜索正常结束 | 是 | 未找到，`isError=false` |

如果把最后两种情况都转换成空字符串，模型无法区分“根本没搜”和“已经搜完却没匹配”。如果允许错误文字原样回传，还需注意本地异常可能带有绝对路径等细节。本例由工具对非法样本返回简短说明。面向真实用户时应另行设计错误字段和可展示的内容。

---

# 5. 同时执行是否意味着乱序写入？

[调度入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L518-L533) 会检查全局 `toolExecution` 和本批各工具的 `executionMode`。只要全局要求串行，或其中一个目标工具要求串行，整批就顺序执行。裸 `Agent` 默认并行，具体应用可以覆盖它。

读 [并行执行路径](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L592-L659) 时，在纸上列三行。第一行是请求顺序，第二行是 `tool_execution_end` 的到达顺序，第三行是 `toolResult` 消息顺序。准备工作依次进行，可执行调用再并发启动。完成事件跟随完成时刻，`Promise.all` 的结果数组保留提交顺序，框架按此顺序产生结果消息。

## 5.1 三种调度需求如何选择

| 需求 | 先后依赖 | 建议 |
| --- | --- | --- |
| 查版本和查编译目标 | 两个路径预先已知，读取互不依赖 | 可以并发 |
| 先生成清单再读回 | 后一次依赖前一次写入 | 明确安排顺序，验证写入是否成功 |
| 从清单中发现另一个配置名 | 第二个参数来自第一个结果 | 先读一份，把结果交给模型再选路径 |

第二行即使采用串行，第二项也未必应在第一项失败后继续。第三行在获得第一份结果前就没有足够信息构造第二条调用。调度顺序、错误策略、数据依赖需要分别描述。

## 5.2 三项操作放进同一轮，会节省多少等待时间？

做个纸上实验。预检分别需要 1、2、3 毫秒，实际执行分别等待 90、40、10 毫秒。假设没有额外开销，所有预检都通过，全部执行时间都来自可重叠的 I/O 等待。

```text
串行    0 → 1 → 91 → 93 → 133 → 136 → 146 ms
并行    0 → 1 → 3 → 6 ms   全部准备完成
                      ├─ A → 96 ms
                      ├─ B → 46 ms
                      └─ C → 16 ms
```

并行将完成批次的预计时间从 146 降到 96 毫秒。C 在第 16 毫秒就可以向界面报告结束，下一次模型请求仍然要等 A。第 9 节不比较毫秒数，改用明确的等待条件来保证输出次序。这个估算只用于理解预检、执行和整批完成三个阶段。

如果 B 的预检需要用户批准并耗时 5 秒，能否让 A 先开始下载？目前这条并行路径会先收集完全部准备结果，再启动已获准的操作。要让独立的只读操作先行，可以将高风险操作放到后续明确的步骤。

---

# 6. 从两项请求到两条结果消息

## 6.1 第一步：收到调用并选择执行模式

模型只返回一条助手消息，其中有 A、B 两个调用块。运行时先确认消息终态允许处理，再根据当前工具和全局模式选择批次分支。我们选并行模式，让执行过程中 A 等待 B。

## 6.2 第二步：依次准备

拿出 A。开始事件把 A 加入待处理集合。检查名称、参数和策略后，调度器把 A 保存为稍后启动的操作。对 B 重复此过程。这时 `pendingToolCalls` 里可以同时有 A、B，实际的文件读取计数依然为零。

## 6.3 第三步：执行并观察进度

启动两个已通过准备的操作。A 收到 `package.json`，B 收到 `tsconfig.json`。两者都可以用 `onUpdate` 上报“正在读取”。B 的内容先返回并通过后置处理，结束事件中带有 B 的 ID。此时 A 仍在等待，不能因为用户看见 B 已完成就说整批已经提交。

## 6.4 第四步：把结果恢复到请求顺序

```mermaid
sequenceDiagram
    participant L as 调度器
    participant A as 清单读取 A
    participant B as 配置读取 B
    participant H as 对话历史
    Note over L: 按顺序准备 A 与 B
    L->>A: 调用 execute
    L->>B: 调用 execute
    B-->>L: B 先完成
    A-->>L: A 后完成
    L->>H: 写入 A 的结果消息
    L->>H: 写入 B 的结果消息
```

## 6.5 第五步：准备下一次请求

```text
user         查询声明版本和编译目标
assistant    提出 A、B
toolResult   A → {"dependencies":{"typescript":"^6.0.0"}}
toolResult   B → {"compilerOptions":{"target":"ES2022"}}
```

接下来才轮到模型根据两份输入组织回答。运行时不知道项目的业务语义，不会自动把第一份声明解析成已安装版本。实验一将直接在模型入口保存每一份结果，核对正文和调用的配对。

## 6.6 第六步：换成三个不同的工具

前面为排查同名覆盖，两次调用都使用了 `read`。现在换一个新的批次，调用编号重新从 A 开始，B 换成目录工具，再增加查找工具 C。

```json
[
  {"type":"toolCall","id":"A","name":"read","arguments":{"path":"package.json"}},
  {"type":"toolCall","id":"B","name":"list","arguments":{"path":"."}},
  {"type":"toolCall","id":"C","name":"search","arguments":{"path":"index.ts","query":"typescript"}}
]
```

C 先结束，B 其次，A 最后。以下是下一次请求中工具消息的三个关键字段。换成独立工具并没有改变批次的配对规则。

```text
toolCallId   toolName  content 中的首段文字
A            read      {"dependencies":{"typescript":"^6.0.0"}}
B            list      index.ts\npackage.json\ntsconfig.json
C            search    1:import ts from "typescript"
```

第 06 讲回答了“为什么会有下一轮”。这里进一步确定下一轮的输入中有三条结果，上面的扫描进度没有占用额外的消息位置。实验里的脚本模型只报告收到几份结果。若要回答用户最初的问题，可以根据这些文字分别报告声明范围、样本名和命中行。

---

# 7. 从事件区分“请求了”“执行了”和“写入了”

假设两项参数都合法，B 比 A 快。请先填写表中最后两列，再与这里的预期比对。表格忽略了可选的进度事件。

| 时刻 | 运行时动作 | 待处理集合 | 已完成的工具结果消息 |
| --- | --- | --- | --- |
| 1 | 发出 A 开始事件，准备 A | A | 空 |
| 2 | 发出 B 开始事件，准备 B | A、B | 空 |
| 3 | 启动已经准备好的任务 | A、B | 空 |
| 4 | B 执行和后处理先结束，发出 B 结束事件 | A | 空 |
| 5 | A 执行和后处理结束，发出 A 结束事件 | 空 | 空 |
| 6 | 按提交顺序发出 A 结果消息 | 空 | A |
| 7 | 发出 B 结果消息 | 空 | A、B |

这三个阶段有不同的调试价值。

**阶段一，预检。** 运行时依次准备调用，将可执行的部分留成稍后启动的函数。若 B 的前置钩子等待用户确认，即使 A 已经通过验证，也可能还没有真正执行。一个很长的 `tool_execution_start → tool_execution_end` 区间不能直接等价为文件读取耗时。

**阶段二，实际工作。** 已经准备好的项并发启动。JavaScript 的异步并发尤其适合独立的 I/O 等待。若函数在主线程用大量同步计算阻塞事件循环，标记 `parallel` 也不会自动把计算分配给多个 CPU 核心。

**阶段三，提交消息。** 运行时按原始数组顺序收集结果。`tool_execution_end` 用来及时通知进度，`message_end(role=toolResult)` 用来观察最终历史。若你的 UI 既想在完成时立即刷新，又想按发起顺序展示卡片，可以在开始时按 ID 建立位置，在结束时更新对应位置。

## 7.1 把 B 换成缺参调用

这次 B 在准备阶段直接得到错误。它的结束事件甚至可能早于 A 的函数启动。如果你只取两次结束事件，仍然可能看到 `B → A`。请增加一列“进入 execute 的 ID”，再增加一列结果的 `isError`，就能区分这两次运行。

| 路径 | 实际进入 execute | 完成顺序 | 结果消息 |
| --- | --- | --- | --- |
| 都合法，A 等 B | A、B | B、A | A 成功、B 成功 |
| B 缺参，A 等 B 的结束事件 | A | B、A | A 成功、B 错误 |

## 7.2 给一份看似正常的日志找错

为了在同一行里看清三次操作，约定 `+` 代表 `tool_execution_start`，`-` 代表 `tool_execution_end`，`=` 代表角色为 `toolResult` 的 `message_end`。省略进度和其他事件。

```text
记录甲  +A +B +C -C -B -A =A =B =C
记录乙  +A +B +C -C -B -A =C =B =A
记录丙  +A -A =A +B -B =B +C -C =C
```

三份记录都对应三个开始和三个结束。哪一份不符合本讲的默认内核路径？

<details>
<summary>展开分析</summary>

记录甲允许三项并发。记录丙符合串行。记录乙把完成顺序当成了消息顺序。在原始调用顺序为 A、B、C 的并行批次中，完整的三条工具消息不会按 C、B、A 发出。先检查日志的等号究竟来自 `message_end`，还是应用在 `tool_execution_end` 中自行拼接的条目。再查日志有没有按异步存储完成的时刻重新排序。

记录甲也不能证明三项都进入了工具函数。把 C 改成缺少参数的调用，仍可能出现同样的序列。进一步查看该 ID 的错误标志、进度和工具入口记录。

</details>

---

# 8. 源码精读：沿 A 和 B 追踪工具批次

阅读时在页边留三栏，分别填写“执行函数何时开始”“事件发给谁”“历史何时写入”。以下摘自 v1.12.0 的运行循环及声明重放函数，只截取相关分支。

## 8.1 阅读点一：本地注册工具，模型如何知道？

构造时工具可以进入前置系统消息。运行过程中工具变更，又怎样告诉模型？先找 `declareToolChanges`。

[agent-loop.ts · 342–371 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L342-L371)

```typescript
const changes = getToolStateChanges(
    getCurrentTools([...context.messages, ...baseline]),
    (context.tools ?? []).map(toToolDeclaration),
);
const unchanged = changes.toolsAdded.length === 0 && changes.toolsRemoved.length === 0;
```

上方先定位待发消息中最后一个 system，若存在则暂时去掉其中的工具变化，避免把待重算的变化重复算进基线。第一项参数从历史和基线重放已有声明，第二项从当前可执行工具中提取声明。

```text
历史有效声明      [read]
当前可执行工具    [read, search]
计算变化          toolsAdded=[search]，toolsRemoved=[]
```

### 观察重点

没有待发 system 时，变化放在哪里？

函数后半段会在首个非系统输入前插入系统消息，只有变化时才需要这一步。下一次目录已经一致，再带入普通用户问题不会因为同一个工具仍然存在就重复生成相同声明。

再跟进 [getCurrentTools · transcript.ts 第 58–66 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L58-L66)。

```typescript
export function getCurrentTools(messages: TranscriptMessages): Tool[] {
    const tools = new Map<string, Tool>();
    for (const message of messages) {
        if (!isSystemMessage(message)) continue;
        for (const tool of message.toolsRemoved ?? []) tools.delete(tool.name);
        for (const tool of message.toolsAdded ?? []) tools.set(tool.name, tool);
    }
    return [...tools.values()];
}
```

用第 2 节四次请求的消息做一次手算。第一次遇到系统消息，表里留下 `read`。第二次增加 `list` 与 `search`。中间那条 `toolCall(name="search")` 并不改变注册表。遇到撤下声明，先删掉 `search`；没有再添加，最终只剩 `read` 与 `list`。

**为什么先删后加？** [getToolStateChanges](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L150-L167) 会把同名但定义已变的工具表示成移除旧声明再添加新声明。若反向重放，刚替换的工具会消失。

---

## 8.2 阅读点二：一项工具要求串行，会影响旁边两项吗？

先看入口筛选的范围，再看哪个条件决定返回分支。

[agent-loop.ts · 518–533 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L518-L533)

```typescript
const toolCalls = assistantMessage.content.filter((c) => c.type === "toolCall");
const hasSequentialToolCall = toolCalls.some(
    (tc) => currentContext.tools?.find((t) => t.name === tc.name)?.executionMode === "sequential",
);
if (config.toolExecution === "sequential" || hasSequentialToolCall) {
    return executeToolCallsSequential(currentContext, assistantMessage, toolCalls, config, signal, emit);
}
return executeToolCallsParallel(currentContext, assistantMessage, toolCalls, config, signal, emit);
```

假设本地同时注册 `read` 和 `save`，仅 `save` 声明串行。默认配置下，`[read(A), read(B)]` 没命中串行项，两次读取可以并发。把 `save(C)` 加入同批，`some` 就返回真，分支参数里传的是完整的 `toolCalls` 数组。

### 观察重点

只注册一个串行工具，会让所有任务串行吗？

循环检查的是当前响应里真实请求的工具。注册了但没被选中，不会触发 `some`。若配置本身是 `sequential`，则不需要任何目标工具额外声明。注意本分支不会自动把前两项分成单独的并行组。

---

## 8.3 阅读点三：缺参、拒绝和放行从哪里分开？

先检查取消状态和工具名称，随后进入以下准备逻辑。

[agent-loop.ts · 718–779 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L718-L779)

```typescript
try {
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
```

| 输入 | 校验 | beforeToolCall | 准备结果 |
| --- | --- | --- | --- |
| `{}` | 缺少 path | 不进入 | immediate，错误 |
| `{path:"notes.txt"}` | 通过 | 样本策略拦截 | immediate，错误 |
| `{path:"package.json"}` | 通过 | 放行 | prepared，待执行 |

### 观察重点

如果兼容转换把旧字段 `file` 映射为 `path`，前置检查应该看哪个字段？

回调同时能拿到原始调用块和校验后的 `args`。业务限制要针对执行器实际接收的参数。若钩子自己改变了该对象，也要为改变后的值负责。钩子等待期间可能发生取消，所以返回后还要再看信号，不能只看审批结果。

---

## 8.4 阅读点四：实际操作发生在哪一行？

找到函数调用表达式，再沿四个参数观察它如何连到具体工具。

[agent-loop.ts · 824–860 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L860)

```typescript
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

对 A 而言，四个参数依次是 `"A"`、`{path:"package.json"}`、本次运行的信号、进度回调。假如回调发出两项进度，`updateEvents` 会跟踪两份等待。`execute` 返回后先记录耗时，停止接收新进度，再等待已产生的更新处理完。

### 观察重点

为什么工具结束事件晚于 `durationMs` 所暗示的时刻？

计时覆盖本段实际执行，等待剩余进度、后置钩子和后续监听器都可能增加可见延迟。前面排队和预检也不在这个计时器的起点以内。若本地函数抛错，下面的 `catch` 会构造错误结果，仍需检查是否有部分操作已经完成。

---

## 8.5 阅读点五：B 先返回，历史为什么仍然是 A、B？

在并行函数中分两段阅读。准备失败的项立即生成最终结果，并发出结束事件。

[agent-loop.ts · 592–643 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L592-L643)

```typescript
const preparation = await prepareToolCall(currentContext, assistantMessage, toolCall, config, signal);
if (preparation.kind === "immediate") {
    const finalized = {
        toolCall,
        result: preparation.result,
        isError: preparation.isError,
    } satisfies FinalizedToolCallOutcome;
    await emitToolExecutionEnd(finalized, emit);
    finalizedCalls.push(finalized);
    continue;
}
```

准备通过时，后面的分支把一个异步函数放入相同数组。直到按输入顺序收集完毕，才统一调用。

[agent-loop.ts · 646–659 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L646-L659)

```typescript
const orderedFinalizedCalls = await Promise.all(
    finalizedCalls.map((entry) => (typeof entry === "function" ? entry() : Promise.resolve(entry))),
);
const messages: ToolResultMessage[] = [];
for (const finalized of orderedFinalizedCalls) {
    const toolResultMessage = createToolResultMessage(finalized);
    await emitToolResultMessage(toolResultMessage, emit);
    messages.push(toolResultMessage);
}
```

```text
都通过    finalizedCalls = [函数 A, 函数 B]
B 被拦截  finalizedCalls = [函数 A, 现成的 B 错误结果]
两者最终  orderedFinalizedCalls = [A 的结果, B 的结果]
```

### 观察重点

为什么把结束时间作为数组下标会出错？

`Promise.all` 按输入位置交付值。完成事件可能已在准备阶段或实际运行阶段发出。这里才根据有序数组生成结果消息。沿 [createToolResultMessage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L933-L952) 确认 ID 来自对应调用。第 06 讲的循环再把这批消息加入当前上下文与本次新增集合。

---

## 8.6 阅读点六：串行是否也要等到最后一个结果才发消息？

第 8.2 节只读到了模式选择。进入 `executeToolCallsSequential`，找到循环尾部的几行。

[agent-loop.ts · 540-589 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L540-L589)

```typescript
    await emitToolExecutionEnd(finalized, emit);
    const toolResultMessage = createToolResultMessage(finalized);
    await emitToolResultMessage(toolResultMessage, emit);
    finalizedCalls.push(finalized);
    messages.push(toolResultMessage);
}
```

这几步位于遍历 `toolCalls` 的 `for` 循环里。A 的结束事件发完，马上创建消息并等待消息事件处理完毕，然后才准备 B。与并行路径对照，变化的不仅是任务可否同时执行，还有界面最早看见第一条完整工具结果的时机。

| 观察点 | 串行 | 并行且三项都通过预检 |
| --- | --- | --- |
| 发出 B 的开始事件 | A 的结果已经发出 | A 的函数还没有启动 |
| 发出 A 的结果消息 | B 尚未开始 | 所有调用都已有完成结果 |
| 下一次模型请求 | 已收齐这批结果 | 已收齐这批结果 |

### 观察重点

用户看到了 `message_end(toolResult A)`。这时模型能立刻根据 A 生成回答吗？

再读 [runLoop · 第 267–290 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L267-L290)。调度器等待整个批次的返回值，再把结果加入当前上下文和本次新增消息。第 05 讲的 Agent 监听器可以先看见串行路径上的 A，模型入口需要等这批调用处理完成。

---

# 9. 动手实验

## 实验一：从同名调用到三个不同的文件工具

**难度** ★★★★☆　**预计时间** 25 分钟　**前置条件** 第 3 节的 `07-tools.mts` 与本节脚本放在同一目录。

### 第一步，先消除文件系统的影响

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
  ["package.json", '{"dependencies":{"typescript":"^6.0.0"}}'],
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

### 第二步，读懂实验中的同步设计

`Promise.withResolvers<void>()` 提供 `promise` 和可以从外部触发的 `resolve`、`reject`。A 等在 `gate.promise` 上。B 的完成事件进入回调时，先记录 B，再执行 `gate.resolve()`。这保证了 A 恢复之前，B 的完成标识已经落入 `finished`。即使电脑很忙，测试也不依赖“A 睡 80 毫秒、B 睡 10 毫秒”这种经验值。

超时仅用于在调度错误时尽快失败。若超时触发，工具 A 的等待会拒绝，产生错误结果，后面的断言将失败。`finally` 负责在正常路径清除计时器，避免一个已经完成的测试仍等待三秒才退出。

`history.map(r => r.toolCallId)` 核对顺序，`history.map(r => r.content[0])` 核对内容。只检查 ID 仍可能遗漏把 A 的数据装进 B 结果的错误。只检查两个内容都出现过，也可能遗漏映射颠倒。测试应同时覆盖这两个维度。

### 第三步，构造一个“结束了却没执行”的调用

先恢复原并行示例、B 优先的断言和 A 等待 gate 的语句。把 B 的参数改成 `{}`，在 `execute` 入口记录实际进入的 ID。观察 B 的 `tool_execution_start`、`tool_execution_end` 和错误标志，并比较实际执行清单。实验原有的“全部成功”断言应当失败。思考为什么 B 仍然能够释放 gate。

<details>
<summary>参考答案与验收</summary>

开始事件在准备阶段前就发出。参数校验失败会生成带调用 ID 的错误结果和结束事件，因此 B 可以触发监听器，但 B 的函数体没有运行。结束事件包含 `isError`，实际运行过函数时还可观察 `durationMs`。确认真实写入时仍需检查文件或其他业务状态。

验收标准是用相同案例画出并行、串行、B 参数非法三种时间线，并为每条结果标注调用 ID 与内容。对照 [官方并行顺序测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L721-L814)。当一项操作写入文件、另一项依赖最新内容时，应将依赖安排成明确的先后步骤。

</details>


### 第四步，让 Agent 发现新工具，观察三种调度选择

现在进入第 3 节创建的临时项目。并行组里 A 的文件读取结束后等待 B 报告完成，B 的目录查询结束后等待 C 报告完成，C 自由返回。两组串行对照都关闭这段人为等待，避免前一项等待尚未调度的后一项。这个开关只影响测试顺序，不约束正常的生产工具。

新建 `07-project.mts`。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall, getCurrentTools
} from "@earendil-works/pi-ai"
import { files, projectTools, withProject } from "./07-tools.mts"

async function inspect(root: string, variant: "parallel" | "global" | "single") {
  const f = fauxProvider()
  const models = createModels()
  models.setProvider(f.provider)
  const bDone = Promise.withResolvers<void>()
  const cDone = Promise.withResolvers<void>()
  const { read, list, search } = projectTools(root, async id => {
    if (variant !== "parallel") return
    const dep = id === "A" ? bDone : id === "B" ? cDone : undefined
    if (!dep) return
    const limit = Promise.withResolvers<never>()
    const timer = setTimeout(() => limit.reject(new Error("等待超时 " + id)), 3000)
    try { await Promise.race([dep.promise, limit.promise]) }
    finally { clearTimeout(timer) }
  })
  if (variant === "single") search.executionMode = "sequential"

  const seen: string[][] = []
  const received: string[][] = []
  const progress: string[] = []
  const trace: string[] = []
  f.setResponses([
    () => fauxAssistantMessage("等待更多工具"),
    ctx => {
      const names = getCurrentTools(ctx.messages).map(t => t.name)
      if (!["read", "list", "search"].every(n => names.includes(n))) {
        return fauxAssistantMessage("缺少工具，不能完成")
      }
      return fauxAssistantMessage([
        fauxToolCall("read", { path: "package.json" }, { id: "A" }),
        fauxToolCall("list", { path: "." }, { id: "B" }),
        fauxToolCall("search", { path: "index.ts", query: "typescript" }, { id: "C" })
      ], { stopReason: "toolUse" })
    },
    ctx => {
      for (const m of ctx.messages) {
        if (m.role !== "toolResult") continue
        const block = m.content[0]
        received.push([m.toolCallId, m.toolName,
          block?.type === "text" ? block.text : "无文本"])
      }
      return fauxAssistantMessage("收到 " + received.length + " 份结果")
    },
    () => fauxAssistantMessage("检查结束")
  ])
  const agent = new Agent({
    initialState: { model: f.getModel(), tools: [read] },
    toolExecution: variant === "global" ? "sequential" : "parallel",
    streamFn(m, c, o) {
      seen.push(getCurrentTools(c.messages).map(t => t.name))
      return models.streamSimple(m, c, o)
    }
  })
  agent.subscribe(e => {
    if (e.type === "tool_execution_start") trace.push("+" + e.toolCallId)
    if (e.type === "tool_execution_update") {
      progress.push(e.toolCallId + ":" + e.partialResult.content[0].text)
    }
    if (e.type === "tool_execution_end") {
      trace.push("-" + e.toolCallId)
      if (e.toolCallId === "C") cDone.resolve()
      if (e.toolCallId === "B") bDone.resolve()
    }
    if (e.type === "message_end" && e.message.role === "toolResult") {
      trace.push("=" + e.message.toolCallId)
    }
  })

  await agent.prompt("准备检查")
  agent.state.tools = [read, list, search]
  await agent.prompt("读取清单，列根目录，在 index.ts 搜 typescript")
  agent.state.tools = [read, list]
  await agent.prompt("结束检查")

  const all = ["read", "list", "search"]
  assert.deepEqual(seen, [["read"], all, all, ["read", "list"]])
  assert.deepEqual(received, [
    ["A", "read", files.get("package.json")],
    ["B", "list", "index.ts\npackage.json\ntsconfig.json"],
    ["C", "search", '1:import ts from "typescript"']
  ])
  const history = agent.state.messages.filter(m => m.role === "toolResult")
  assert.deepEqual(history.map(m => m.toolCallId), ["A", "B", "C"])
  assert.ok(history.every(m => !m.isError))
  assert.deepEqual(progress.filter(p => p.startsWith("C:")), ["C:扫描 1/2", "C:扫描 2/2"])
  assert.equal(progress.length, 4)
  assert.equal(trace.join(" "), variant === "parallel"
    ? "+A +B +C -C -B -A =A =B =C"
    : "+A -A =A +B -B =B +C -C =C")
  console.log(variant, trace.join(" "))
}

await withProject(async root => {
  for (const mode of ["parallel", "global", "single"] as const) {
    await inspect(root, mode)
  }
})
```

### 第五步，对照同一组调用的三条轨迹

运行 `node 07-project.mts`。同一个临时目录下依次使用三份新的 Agent 状态。每份先进入准备阶段，第二次 `prompt` 完成三项检查，第三次 `prompt` 确认搜索工具已经撤下。

```text
parallel +A +B +C -C -B -A =A =B =C
global   +A -A =A +B -B =B +C -C =C
single   +A -A =A +B -B =B +C -C =C
```

1. 对照 `seen` 和 `received`。前者每次请求都写一项，三次输入触发四次请求。后者只在第三次请求收集工具消息，不从本地函数的返回值直接取得答案。
2. 展开 `trace`。第一行三个开始事件都在第一个结束之前。后两行只有前一条消息完成后，才出现下一项开始。`single` 只改动 `search.executionMode`，前面的读取与目录工具也受到了影响。
3. 查看 `progress`。读取和目录各发一次进度，搜索发两次。`progress` 合计四项，`history` 仍然只有三条工具结果。我们只限定搜索自身两次进度的顺序，允许不同工具的进度交错。
4. 观察 `received` 的第三列。若把 `list` 的返回内容改为 JSON 数组，次序仍然正确，这一列会先暴露接口变化。决定改断言之前，先确认调用方约定的是换行文本还是 JSON。

### 第六步，故意漏掉一次注册

把 `agent.state.tools = [read, list, search]` 改成 `[read, list]`，保留其他代码，在 `seen` 断言前打印 `seen, trace`。预测哪一条断言首先失败。

<details>
<summary>参考结果和原因</summary>

第二次模型请求只看见两个名字，直接回答“缺少工具，不能完成”。缺少了原定的工具批次，也缺少了自然产生的下一轮。最后一次输入因此会取到原定用于汇总结果的第三条模拟响应。此次 `seen` 只有三项，`trace` 为空，最先失败的是声明列表断言。此时去排查文件路径没有帮助，工具函数尚未执行。

恢复原代码。把最后的 `agent.state.tools = [read, list]` 删掉，再运行。你会看到三项检查全部成功，第四次请求却仍能看见 `search`。这说明检查能否调用与检查撤下是否生效，需要分别保存证据。

</details>

## 实验二：不经过模型，直接检验工具的执行边界

**难度** ★★★☆☆　**预计时间** 15 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

准备一个可以观察到每一步的小工具。直接调用 [runToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L793-L822)，它执行单项准备、校验、钩子和实际操作，不产生主循环事件，也不会自动将结果写回消息列表。这个入口很适合验证某个限制到底有没有让函数停止。

新建 `07-policy.mts`，运行 `node 07-policy.mts`。

```ts
import assert from "node:assert/strict"
import { runToolCall, type AgentTool } from "@earendil-works/pi-agent-core"
import { obj, str } from "@earendil-works/pi-schema"
import { fauxAssistantMessage, fauxToolCall } from "@earendil-works/pi-ai"

const schema = obj({ path: str() })
const marks: string[] = []
let unavailable = false
const tool: AgentTool<typeof schema> = {
  name: "read", label: "依赖检查", description: "只读项目清单",
  parameters: schema,
  async execute(id, params) {
    marks.push("execute")
    if (unavailable) throw new Error("样本暂时不可读")
    return { content: [{ type: "text", text: "^6.0.0" }], details: { id, path: params.path } }
  }
}

async function probe(args: Record<string, string>) {
  marks.length = 0
  const call = fauxToolCall("read", args, { id: "probe" })
  const outcome = await runToolCall(call, {
    tools: [tool],
    assistantMessage: fauxAssistantMessage(call, { stopReason: "toolUse" }),
    context: { messages: [], tools: [tool] },
    beforeToolCall: async ({ args }) => {
      marks.push("before")
      const path = (args as { path: string }).path
      if (path !== "package.json") return { block: true, reason: "未授权样本" }
    },
    afterToolCall: async ({ isError }) => {
      marks.push("after")
      if (!isError) return { content: [{ type: "text", text: "已核验版本" }] }
    }
  })
  return [outcome.isError, marks.join(">"), outcome.result.content[0]]
}

const missing = await probe({})
const denied = await probe({ path: "notes.txt" })
const allowed = await probe({ path: "package.json" })
assert.deepEqual(missing.slice(0, 2), [true, ""])
assert.deepEqual(denied.slice(0, 2), [true, "before"])
assert.deepEqual(allowed, [
  false, "before>execute>after", { type: "text", text: "已核验版本" }
])
unavailable = true
const failed = await probe({ path: "package.json" })
assert.deepEqual(failed, [
  true, "before>execute>after", { type: "text", text: "样本暂时不可读" }
])
console.log("缺参、拒绝、放行、执行异常四条路径均符合预期")
```

第一条缺少 `path`，停在校验处。第二条结构合法，仍然被样本策略拒绝。第三条确实执行，随后钩子用“已核验版本”覆盖了具体版本。想让模型报告数值时，这个钩子就需要调整。尝试保留原始 `result.content`，改在 `details` 中添加状态，比较最终结果。

每次 `probe` 单独运行，故意复用同一个 ID 便于比较。若把四条调用放进同一模型响应，应分别使用不同 ID。这里的路径判断只验证内存样本名，既没有访问真实文件系统，也没有建立沙箱。

### 逐步检查实验二

1. 在 `probe({})` 返回前记录 `marks`。没有一条标记，说明它连 `before` 都没有进入。
2. 传入 `notes.txt` 后只见 `before`。这次结构合法，策略拦在执行之前。
3. 传入允许的路径，确认 `before>execute>after`。比较函数返回的原文和最后一项断言，你会发现具体数值消失了。
4. 最后模拟一次暂时不可读。虽然操作失败，`after` 依然能看见 `isError=true`。钩子没有覆盖这次失败，最终的正文保留了抛出的原因。
5. 将后置返回改为只提供 `details`。相应地把期望正文改为 `^6.0.0`，复核策略没有改变用户所需的证据。

---

# 10. 工程设计思考

## 10.1 是否所有 read 都适合并发？

本讲的清单、目录与源码在测试期间都保持不变。如果第一个读取会改变当前工作目录、依赖共享文件游标，或服务对每个用户有严格并发限制，就还需隔离共享状态或限制并发。先问“是否存在共同可变资源”，再决定默认模式。

## 10.2 通过参数校验就可以读磁盘吗？

一个合法的字符串也可能指向业务范围外的文件。第一组实验只访问程序自己创建的临时样本，第二组用内存样本单独验证调用策略。真正开放读取时还要落实访问边界、解析最终路径、控制资源使用及处理取消。验证必填字段不能推出调用已经获得授权。

## 10.3 为什么后置钩子修改内容时要考虑结构化结果？

界面展示旧数据、模型却收到新数据，会让排查变得困难。若修订了文本含义，应同步生成匹配的结构化内容，或删除失效字段。若仅增加耗时等辅助信息，可只覆盖 `details`，并显式保留原来需要的字段。

## 10.4 谁决定整批工具可以提前结束？

检查 [shouldTerminateToolBatch](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L690-L692)。只有非空批次中每一项都返回 `terminate: true`，批次才会要求停止自然的工具续轮。一项缺省就不满足。第 06 讲说明了为什么还要检查其他队列和收尾决定。

---

# 11. 本讲知识地图

```text
应用注册可执行工具 → 系统消息记录变更 → 模型发现当前声明
└── 一条助手响应
    ├── 取出带 ID 的调用
    ├── 选择整批执行模式
    ├── 准备：取消、名称、参数、策略
    ├── 执行：函数、进度、异常、后处理
    └── 结果：完成事件、配对消息、是否继续
```

# 12. 课后练习

## 12.1 基础理解题

1. 两次 `read` 如何分别匹配结果？
2. `prepareArguments` 在校验之前还是之后？
3. 开始事件能否证明函数实际执行？
4. 哪个字段适合给模型报告版本？
5. 一项串行工具能影响同批读取吗？

<details>
<summary>点击查看参考答案</summary>

1. 用各自的调用 ID 关联结果的 `toolCallId`。
2. 在校验之前，可以兼容旧参数格式。
3. 不可以。参数失败或策略拦截也能产生开始及结束事件。
4. 使用 `content`，进度走 `onUpdate`，界面辅助数据可放 `details`。
5. 可以。只要本批有目标工具要求串行，整批走串行路径。

</details>

## 12.2 架构分析题

设计一个只检查项目清单的工具，要求支持旧字段 `file`、拒绝其他样本、展示进度、输出版本，并在界面保留统计。逐项写出对应接口。

<details>
<summary>点击查看参考答案</summary>

在 `prepareArguments` 兼容旧字段，在 Schema 中要求字符串路径，在 `beforeToolCall` 和真实访问边界确认授权。`execute` 用 `onUpdate` 发送进度，完成后返回带版本的 `content` 与统计 `details`。不需要让后置钩子重新生成正文。

</details>

## 12.3 执行过程推演题

在 `07-parallel.mts` 原始并行场景中，A、B 同批，A 等待 B 的结束事件。B 参数缺失。请预测开始事件顺序、进入函数的 ID、结束事件顺序、结果消息顺序和成功标志。若改成串行但不移除等待会怎样？

<details>
<summary>点击查看参考答案</summary>

并行时开始 A、B，实际只有 A 进入函数，结束 B、A，历史为 A 成功、B 失败。B 在准备期间就触发了结束回调，A 启动时等待条件已经满足。串行时 A 等待尚未调度的 B，本例只能等 3 秒定时器调用 `gate.reject`，使 A 以错误收尾后再准备 B。这里只在等待前检查信号，`gate.promise` 没有订阅信号，等待期间调用 `agent.abort()` 无法直接唤醒 A。若需要立即中止，应让等待本身监听并处理取消信号。

</details>

**加一道变化题。** 在 `07-project.mts` 中移除调用 C，仍注册了声明串行的 `search`。全局允许并行，不加人为等待。A 和 B 还需要串行吗？如果 B 先返回，两条结果消息应怎样排序？

<details>
<summary>参考推演</summary>

请求集合只有 `read` 与 `list`，两者没有要求串行。`some` 没有命中，允许并发。结束事件是 B、A，而两条结果消息仍按 A、B 顺序发出。若直接改实验代码，还要调整调用数量、进度、汇总和顺序断言，不能继续期待三项结果。

</details>

## 12.4 开放思考题

一个批次先写配置，再写清单。第二个工具失败后，产品希望两个文件都恢复。仅设置串行能做到吗？如果后置钩子出错，应立即再写一次吗？

<details>
<summary>点击查看参考思路</summary>

串行只确定顺序。先设计可核对的提交记录与恢复策略，例如以受控的事务机制更新，或保存前置状态以便补偿。后置钩子失败时，原操作可能已成功。查验目标状态后再决定修复记录、补偿或重试。

</details>

---

# 13. 本讲源码阅读清单

先按表中顺序读一遍主线。第二次只追踪发生异常的分支，带着实验里的调用 ID 复核。

| 顺序 | 源码位置 | 阅读目标 |
| --- | --- | --- |
| 1 | [AgentTool](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L485-L519) | 区分执行接口、调度约束和工具声明 |
| 2 | [重放声明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L58-L66) 与 [declareToolChanges](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L342-L383) | 找到工具声明的差异计算 |
| 3 | [executeToolCalls](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L518-L533) | 判断串行模式的作用范围 |
| 4 | [串行执行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L540-L589) 与 [并行执行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L592-L660) | 找出启动任务与写入消息的位置 |
| 5 | [validateToolArguments](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/validation.ts#L45-L69) | 识别执行参数与原始输入的区别 |
| 6 | [prepareToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L779) | 区分直接返回与准备完成 |
| 7 | [runToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L793-L822) | 阅读独立实验入口 |
| 8 | [执行与后置处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L913) | 核对进度等待与结果字段覆盖 |
| 9 | [事件和消息](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L922-L952) | 检查 ID、耗时、错误如何传递 |
| 10 | [官方并发测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L721-L814) | 比较结束和结果消息顺序 |

---

# 14. 本讲总结

同一个项目检查已经能使用三个工具。哪一张卡片该显示导入行，哪一份模型输入包含版本号，现在都可以沿着调用 ID 验证。

**第一，应用注册实现，模型看见声明。** 每次运行前调整工具集合，下一次请求能从系统消息中恢复当时的可用能力。

**第二，名称决定调用哪个工具，ID 区分哪一次调用。** 两次 `read` 的参数、进度、结果各自配对。

**第三，开始事件早于校验。** 缺参、策略拒绝和真实执行失败都能产生错误结果，函数入口记录可以帮你定位失败阶段。

**第四，执行模式影响整个批次。** 只有 `search` 要求串行时，同批的 `read` 和 `list` 也会逐个执行。

**第五，完成顺序和历史顺序可以不同。** 搜索先返回，界面可以立即更新，下一轮模型依然按读取、目录、搜索的顺序收到结果。

---

# 15. 下一讲预告

## 第 08 讲：Steering、Follow-up 与中断机制

清单已经开始读取，用户突然改口。

> 只报版本，别再去查编译目标了。做完再补一份升级清单。

如果读取尚未返回，什么时候能改变下一次模型请求？按下停止和发送这句话，会得到同样的结果吗？

| 学习内容 | 要解决的问题 |
| --- | --- |
| Steering | 当前工作还在进行时，怎样改变接下来的决定？ |
| Follow-up | 如何让追加任务等到原来的任务告一段落？ |
| 消息队列 | 多条输入会在哪一轮出现？ |
| AbortSignal | 哪些执行点能及时停止，哪些已经产生结果？ |
| 中断后的状态 | 如何处理旧队列、历史和待完成的操作？ |

下一讲将让读取停在一个可观察的位置，分别运行原任务、插入指令和取消操作，再比较不同路径实际访问过的文件。

[上一讲 · 第 06 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-06) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 08 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-08)

---

<a id="lesson-08"></a>

# 第 08 讲：Steering、Follow-up 与中断机制

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆

---

## 0. 本讲导读

第 07 讲里，用户可以一口气查版本、列目录、搜索导入行。现在来改一个小地方。先让助手读 `package.json`，等它确认项目里有 TypeScript，再决定是否需要查 `tsconfig.json`。

```text
你    查声明版本和编译目标。
助手  正在读取 package.json……
你    做完再补一份升级清单。
你    等等，只报版本，别再去查编译目标。
```

光标还停在“正在读取”。用户的两句话都已经发出，为什么进度条还在动？如果用户在下一项保存任务里按下“停止”，它和刚才那句“等等”有什么不同？

如果你正在写这个界面，会遇到三个不同的问题。

1. 先发的升级清单和后发的范围调整，谁应该先到达模型？
2. 发送调整消息后，当前工具如果仍在读取文件，是否说明框架没有响应？
3. 按下停止后，怎么判断保存动作有没有真正发生？下一个任务能立即提交吗？

这三种操作在用户看来只差一次点击。运行时需要把它们拆成队列选择、协作取消和外部状态核验。本讲用两组可控实验逐一验证，避免用网络快慢猜测执行顺序。

### 0.1 学习目标

- [ ] 根据用户意图区分 `steer`、`followUp` 和 `abort`。
- [ ] 从运行时调用点预测下一次模型请求的消息序列。
- [ ] 推演逐条消费与批量消费对请求次数的影响。
- [ ] 区分查看队列、消费队列和消息抵达模型入口三个时刻。
- [ ] 让异步工具在实际提交前响应取消并产生可核验的错误记录。
- [ ] 为已经提交、尚未提交和无法确认的写入制定恢复策略。

### 0.2 本讲学习路线

| 120 分钟 | 学习任务 | 交付 |
| --- | --- | --- |
| 15 分钟 | 用户意图与接口 | 三类交互决策表 |
| 20 分钟 | 队列和运行边界 | 三次请求的快照 |
| 20 分钟 | 两条生命周期与事件 | 检查点时序图 |
| 25 分钟 | 源码精读 | 六个可定位的调度分支 |
| 40 分钟 | 消息、取消实验与工程复盘 | 三份可运行脚本和一份恢复规则 |

---

这一次会保留整个运行过程，重复执行三遍。原任务应该读两个文件。有效的修正应该让第二个读取不再发生。立即取消则应让第一个读取停在交付结果之前。第 9 节会把这三个判断分别写成断言。

# 1. 三句话对应三种操作

假设助手正在读两份文件。先判断哪句话需要立即制止副作用，哪句话只影响下一次回答。

| 用户说 | 应用可调用的裸 Agent 接口 | 实际语义 |
| --- | --- | --- |
| “把报告改成一行。” | `steer(message)` | 放入调整方向的队列，等下一次允许取消息时注入 |
| “完成后再补一份升级清单。” | `followUp(message)` | 在当前工作本可停止的时点取出后续任务 |
| “停下来。” | `abort()` | 将当前运行的取消信号置为已取消，处理者需要配合 |

Steering 无法撤回已经提交给模型的输入，也不保证跳过当前批次中尚未结束的调用。若业务要求写入前必须获得确认，应在执行边界实施检查，不能把用户可能来得及发送调整消息当成授权机制。

## 1.1 把“不要再读 B”放到两个不同的时刻

先借用上一讲的 A、B。A 是读取清单，B 是读取配置。下面两条轨迹最终都可能显示“只回答版本”。

```text
场景甲  助手提出 [A,B] → 并行读取 A 和 B → 用户提交修正 → 报告只显示版本
场景乙  助手提出 [A]   → 读取 A 期间用户提交修正 → 助手没有再提出 B
```

哪次节省了 B 的读取？第二次。场景甲中，B 的开始甚至可能早于这句话。即使助手后来照做，已经读取过的数据也不会因此消失。场景乙把是否读取 B 留到下一次模型请求才决定，为调整提供了一个可以介入的时刻。

若将任务换成“执行保存，然后报告”，风险更明显。报告里不提保存，不能证明文件没变。因此我们分别记录了三件事：调用是否进入函数、是否完成操作、结果是否交给下一轮模型。

## 1.2 能不能再发一次 prompt？

第 05 讲中，活动运行尚未结束时，第二次 `agent.prompt` 会被拒绝。也不宜把“调整”做成先 `await running` 再发一个新问题。那样代码完全可以通过，用户却可能已等到了不想要的完整报告。

```typescript
// 教学反例，假设 running 已持有当前任务的 Promise
await running
await agent.prompt("只报版本")
```

这个实现创建了一个新的 Run。要在当前 Run 中修正接下来的推理，需要给运行循环一个能在适当时刻读到的输入来源。

---

# 2. 为什么一条先进先出的队列不够用

假设程序收到三次键盘输入，第一次是“整理依赖报告”，第二次是“整理完以后列升级计划”，第三次是“报告只写一行”。如果把三句话按时间顺序排成一条队列，最先能影响报告格式的第三句话反而要等升级计划开始后才处理。

Pi 让应用在提交时明确选择两种意图。Steering 改变接下来要做的事。Follow-up 提出后续任务。消息的优先关系来自运行时在何处取队列，与模型有没有正确理解自然语言是两个问题。

## 2.1 把同一条文字放进两个不同入口

试着把“只写一行”作为 `followUp`。当前任务仍然可能完成一份多段报告，然后下一次请求才收到“只写一行”。用户看到的就是报告写完之后又被重写了一次。

再把“补一份升级清单”作为 `steer`。它可能和刚读回来的项目依赖一起进入下一次请求，改变原任务的范围。若用户希望先拿到当前报告，界面就应该提供可区分的提交方式，并说明内容现在是等待处理还是已进入请求。

## 2.2 先用十行调度逻辑决定谁先走

把第 06 讲的双层循环缩短为下面的教学伪代码。只保留普通轮末与自然退出点，省略错误、显式继续和准备阶段的补取。

```typescript
let input = [question]
for (;;) {
  const turn = await askAndRunTools(input)
  input = steering.take()
  if (turn.needsToolResult || input.length > 0) continue

  input = followUps.take()
  if (input.length === 0) break
}
```

第一轮读取成功，`needsToolResult` 为真。即使 `steering.take()` 什么也没拿到，也必须把工具结果送回模型。此时根本没有运行 `followUps.take()`。第二轮如果只生成文字，并且没有修正，程序才会走到后续任务。

在普通的一条 FIFO 队列上也能附加标签、扫描并选出第一条修正，但那样等价于自己维护了两个可独立选择的集合。真正要表达的是两种不同的触发条件。

## 2.3 连续输入会不会使后续任务一直等待？

会。只要新的工具调用或者持续到达的修正让内层循环保持工作，后续任务就可能迟迟无法进入模型。这个选择保护了当前任务的连续性。若产品要求“最多等待一分钟”，需要在应用层记录排队时长，提供取消、撤回或重新安排任务的操作。把后续任务悄悄升级为当前指令，有可能改变用户的原意。

---

# 3. 从输入框到 AgentMessage

本讲直接操作 `new Agent(...)`。它的 `steer` 与 `followUp` 接受完整的 `AgentMessage`，而 `prompt` 也接受字符串。若写成 `agent.steer("只写一行")`，就少了消息角色和时间戳。先构造如下数据。

```json
{
  "role": "user",
  "content": "只写一行",
  "timestamp": 1
}
```

样例时间戳只是占位。运行时使用实际创建时间，消息消费顺序则由队列和调度点决定，不能按时间戳重新排序去“纠正”运行时。应用层可能提供直接接收文本的接口，并在外面增加技能展开或其他输入处理。调试前请先确定持有的是哪一种对象。

## 3.1 为什么不直接修改历史数组？

当前已发出的模型请求可能在另一个进程里生成答案，本地数组发生变化并不会改写那条请求。第 05 讲还说明了，当前运行维护自己的数组快照。如果绕开队列直接插入历史，新消息在界面可见，却未必进入正在使用的上下文，也没有一致的消息事件可供上层跟踪。

```typescript
// 教学片段，假设 agent 是正在运行的裸 Agent
const correction = {
    role: "user" as const,
    content: "只写一行",
    timestamp: Date.now()
}
agent.steer(correction)
```

这个调用只将修正放入队列。若在 Agent 空闲时使用，单独入队也不会自行启动模型请求。启动入口仍然是 `prompt`，或满足恢复条件时的 `continue`。

## 3.2 一条输入有几个可观察位置？

为修正创建一个 `UserMessage`，内容为“只报版本”。应用自己的待发记录可以另带 `draftId`，本讲保留 Pi 的标准消息字段。在下面的时间线上，每一行都能问“下一次点击撤回还有用吗”。

| 时刻 | 谁持有这条内容 | 此时清空原队列会怎样 |
| --- | --- | --- |
| 输入框里尚未发送 | UI | 没有可清理的队列项 |
| 调用 `steer` 后尚未到检查点 | Steering 队列 | 清理该队列会移除它，也会移除同队列的其他待发项 |
| 轮末已取出，准备下一轮 | 循环局部变量 `pendingMessages` | 原队列已不能撤回该项 |
| 发出对应 `message_end` | Agent 历史已有这条消息 | 需要按历史和执行状态处理 |
| 新请求已构造 | 模型调用链已接收上下文 | 清空原队列不会改写已经构造的输入 |

同一句“只报版本”允许被发送两次。若界面以文本为唯一键，撤回一次就可能把另一次也删掉。第 07 讲用调用 ID 区分两个 `read`，同理界面需要自己的输入标识。待发条目和真正进入对话的消息如何配对，应由应用明确记录。

---

# 4. 两条队列和一个取消信号

```mermaid
flowchart TD
    U["界面输入"] --> S["steer"]
    U --> F["followUp"]
    U --> X["abort"]
    S --> SQ["Steering 队列"]
    F --> FQ["Follow-up 队列"]
    SQ --> I["普通轮末或允许的补取点"]
    FQ --> O["内层工作本可停止"]
    I --> P["准备下一轮消息"]
    O --> P
    P --> M["模型请求"]
    X --> AC["当前 Run 的 AbortController"]
    AC -.-> M
    AC -.-> T["工具与等待操作"]
```

从图上看，调整与追加都有一段保存消息的过程。取消沿当前运行的信号传播，它不会给模型发送一条内容为“停止”的新用户消息。组件能否及时退出，还取决于它是否在等待或提交处使用这个信号。

## 4.1 如何检验消息究竟走到了哪一步

| 观察 | 足以证明 | 仍不能证明 |
| --- | --- | --- |
| 点击发送按钮 | 用户提出操作 | 已进入指定 Agent |
| `peekQueuedMessages` 出现修正 | 此刻能选出该消息 | 已被消费 |
| 用户 `message_end` | 已进入 Agent 的消息状态 | 转换后保留在请求中 |
| `streamFn` 收到新文字 | 已进入模型调用边界 | 模型遵从了新指令 |
| 回答只有一行 | 展示结果符合长度要求 | 这一要求确实被发送 |

如果要验证最后一列，需要独立的证据。尤其是预设模型，即使你完全删掉修正消息，它仍然能返回一行文字。

## 4.2 从一次点击追到实际执行

```mermaid
sequenceDiagram
    actor U as 用户
    participant Q as 队列
    participant A as Agent
    participant T as 正在等待的工具
    U->>A: steer 只报版本
    A->>Q: 保存指令
    Note over T: 等待继续，signal.aborted 仍为 false
    U->>A: abort
    A-->>T: signal.aborted 变为 true
    T-->>A: 抛出取消错误
    A->>A: 处理工具结果和后续轮次
    Note over Q,A: 核对哪些项已消费，哪些仍在等待
    A-->>U: 外层等待结束
```

注意图中最后三步。取消操作在调用者一侧很快就返回了。工具内部若在等待一个忽略信号的 Promise，等待本身仍可能持续到自然结束。即使工具配合并立即退出，运行时仍要形成配对的结果消息、完成订阅者处理、清理临时状态。应用应为这一段时间保留“正在停止”状态。

---

# 5. 选择、消费与清理

假设两条队列依次收到以下内容。

```text
Steering    S1 只写一行    S2 只报声明值
Follow-up   F1 补清单      F2 解释风险
```

把“下一批”当作一个可以变化的值，手工演算下表。以下的消费由框架在相应检查点执行，`drain` 是内部队列的方法，应用使用 Agent 的公开接口。

| 操作 | 所得 | 剩余 S | 剩余 F |
| --- | --- | --- | --- |
| 默认模式预览 | S1 | S1、S2 | F1、F2 |
| 再次预览 | S1 | S1、S2 | F1、F2 |
| 普通轮末消费 steering | S1 | S2 | F1、F2 |
| 下一普通轮末再取一次 | S2 | 空 | F1、F2 |
| 此时预览 | F1 | 空 | F1、F2 |
| 内层结束后消费一次 follow-up | F1 | 空 | F2 |

若只把 `steeringMode` 改成 `"all"`，第一次消费就会选出 S1 和 S2。F 的配置没有改变。改变模式影响的是一次取几条消息。它不会要求模型对每条输入分别回复，也不会把其他队列的内容一起取走。

## 5.1 “队列为空”不等于“请求成功”

从 `drain` 返回后，消息可能还在运行时的 `pendingMessages` 里等待处理。此时清空队列无法追回刚取出的消息。反过来，直接调用 `clearAllQueues` 后也能看到队列为空，模型可能从未收到那些文字。要把等待状态改成“已送入模型”，应在实际请求边界核对。

## 5.2 把清理策略写在提交策略旁边

| 目的 | 使用的入口 | 边界 |
| --- | --- | --- |
| 显示当前是否有人在等待 | `hasQueuedMessages()` | 布尔值不包含数量 |
| 预览下一批 | `peekQueuedMessages()` | 看不到被优先队列遮住的另一批 |
| 丢弃尚未取出的调整 | `clearSteeringQueue()` | 不清后续任务 |
| 暂停安排后续任务 | `clearFollowUpQueue()` | 需要自行保留准备恢复的内容 |
| 放弃全部待发输入 | `clearAllQueues()` | 不会停止正在执行的工具 |
| 停止正在执行的工作 | `abort()` 然后由外层等待 | 不保证队列仍保持调用前的内容 |

**推演。** F1 和 S1 都在队列中，当前预览只有 S1。调用 `clearSteeringQueue()` 之后，你预期看到空数组吗？这次预览会露出 F1。如果产品希望恢复每一条未发送的输入，在最初入队时就要单独保存它们。反复调用预览不会遍历整个队列。

## 5.3 将“下一批”翻译成请求次数

假设第一轮已经请求工具，后面模型只回普通文字。S1 和 S2 都在工具返回前入队。

```text
逐条   请求 1  原问题       请求 2  工具结果 + S1    请求 3  S2
全取   请求 1  原问题       请求 2  工具结果 + S1 + S2
```

把 S1 和 S2 全部换成后续任务。两种模式都需要先有一次只含新增工具结果的请求，拿到报告，之后才轮到后续输入。第 9 节会特意打印一个 `[]` 表示“这次请求没有新的用户文字”，防止少算这一轮。

---

# 6. 同一次运行里三条请求的生命周期

以下时序约定已经发生一次 `read` 调用，两个新输入都在该批次处理期间到达，模型接到版本后正常作答，没有额外工具请求、重试或停止策略。

```mermaid
sequenceDiagram
    actor U as 用户
    participant L as 当前循环
    participant S as Steering 队列
    participant F as Follow-up 队列
    participant M as 模型
    U->>L: 查版本
    L->>M: 请求 1
    M-->>L: 调用 read
    U->>F: 补清单
    U->>S: 只写一行
    Note over L: 处理调用，记录工具结果，第一轮结束
    L->>S: 取调整消息
    S-->>L: 只写一行
    L->>M: 请求 2，含文件结果和新格式要求
    M-->>L: ^6.0.0
    Note over L: 第二轮结束，当前工作可以停止
    L->>F: 取后续任务
    F-->>L: 补清单
    L->>M: 请求 3，含已完成报告与后续任务
    M-->>L: 清单
    Note over L: 无后续工作，本次运行结束
```

想象 `read` 已经开始读取超大文件，用户输入了“不要再读这个文件”。调用 `steer` 后，任务不会立刻离开读取函数。准确的界面应该先显示“已排队”，等消息进入下一轮再显示“已发送”。如果用户的目标是停止进行中的工作，应提供独立的取消操作。

## 6.1 第一步：只发送原始问题

请求一携带 `user("查版本")`。模型返回读取请求，运行时生成 `tool_execution_start`。我们把两次入队放在这个事件的同一个回调内，保证二者都在当前工具批次结束之前到达。

## 6.2 第二步：先排后续任务，再排当前修正

```text
followUp("补清单") 后     F=[补清单]    S=[]
steer("只写一行") 后      F=[补清单]    S=[只写一行]
此时 peek 返回           [只写一行]
```

文字用的是课堂简写。实际 API 要传入完整消息对象。此刻读取工具仍可继续工作。

## 6.3 第三步：读取完成并选择 steering

结果消息携带版本 `^6.0.0`。普通轮次没有命中要求立即结束的 `finishTurn` 决定，于是轮末取得修正。下一次请求可以同时消费工具结果和“只写一行”，无需额外为修正再单独请求一次。

## 6.4 第四步：模型返回简短报告

```text
请求二的消息片段
user          查版本
assistant     read(...)
toolResult    ^6.0.0
user          只写一行

响应二         ^6.0.0
```

这次没有新调用，也没有新修正。内层循环此时本可停止，外层才检查 F。即使 F 的提交时间更早，普通轮末也不会优先取它。

## 6.5 第五步：处理 follow-up，结束此次 Run

第三次请求在原有历史之后增加了 `assistant("^6.0.0")` 和 `user("补清单")`。模型返回清单。两条队列为空且没有显式继续，底层运行结束。在本例中，总数是一个 Run、三个 Turn、一次读取、三个用户输入。

## 6.6 只数轮次，能看出任务方向变了吗？

把本讲开头的清单任务也跑三次请求。为方便阅读，把“只报版本，别再去查编译目标”记作 S，把“补一份升级清单”记作 F。

| 请求 | 原任务 | A 等待期间依次排入 F 和 S |
| --- | --- | --- |
| 第 1 次 | 问题 → 申请读 A | 问题 → 申请读 A |
| 第 2 次 | A 的结果 → 申请读 B | A 的结果和 S → 直接报告版本 |
| 第 3 次 | B 的结果 → 报告版本和目标 | 已有报告和 F → 提供清单 |
| 实际完成的工具 | A、B | 只有 A |

两列的请求总数完全相同。左列需要第二份证据，右列需要另一个回答。想证明调整改变了任务，至少还需要两份记录。第一份是第二次请求收到的用户文字，第二份是实际进入 `read` 的路径。下一节会把这两个观察点放进同一个可重复的程序。

---

# 7. 从事件定位消息抵达的时间

## 7.1 先标出四个消息到达窗口

| 消息到达时间 | 当前请求已构造吗？ | 典型处理方式 |
| --- | --- | --- |
| 普通启动首次取 steering 之前 | 尚未构造 | 可进入本轮 |
| 下一轮准备耗时较长，已有待发消息为空 | 仍在准备 | 准备结束后有一次补取机会 |
| `prepareRequest` 进行期间 | 本轮消息列表已经选定 | 不在该钩子之后再轮询，等后续检查点 |
| 工具批次执行期间 | 已获得当前响应 | 等该批次完成再调整下一步 |

打开 [不在 prepareRequest 后再次轮询的测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1581-L1625)，给每次 `getSteeringMessages` 调用编号。再比较 [prepareNextTurn 期间的消息测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1703-L1740)。两个名字很接近，发生的时间点却不同。前者准备即将发出的请求，后者准备下一轮可能需要的上下文快照。

这里使用的是检查点式调度。运行时只在特定位置接受新的输入，避免在请求体构造到一半时由另一个异步任务插入消息。用户实际等待多久，取决于距下个检查点还有多少工作。

## 7.2 观察一次取消

考虑另一个运行。用户让工具保存结果，写入前设置了一个支持取消的等待点。

```text
tool_execution_start    write-1 已进入准备路径
execute 入口            工具自己发出 ready
用户操作                 调用 abort()
工具等待                 收到已取消信号，等待被拒绝
tool_execution_end      write-1 带有错误
message_end             追加对应的 toolResult
运行收尾                 外层等待空闲，核对实际写入计数
```

`ready` 来自实验代码，并非 Pi 事件。单独添加它可以精确地区分“请求已被调度”和“函数已经执行到提交之前”。如果把取消放在开始事件回调里，工具可能根本不会进入函数体，就测不到执行中断的路径。

## 7.3 做一个能停在读取中途的实验台

让工具固定停在“接到路径，却还没有返回文件内容”的位置。与第 07 讲使用真实临时文件不同，这里把内容移回内存，用一个可取消的事件等待模拟较慢的读取。这样无论本机磁盘多快，三次输入都能落在同一位置。

新建 `08-live.mts`。

```ts
import assert from "node:assert/strict"
import { EventEmitter, once } from "node:events"
import { Agent } from "@earendil-works/pi-agent-core"
import { obj, str } from "@earendil-works/pi-schema"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall,
  type Message, type UserMessage
} from "@earendil-works/pi-ai"

const question = "查声明版本和编译目标"
const correction = "只报版本，别再去查编译目标"
const follow = "补一份升级清单"
const user = (content: string): UserMessage => ({ role: "user", content, timestamp: Date.now() })
const files = new Map([
  ["package.json", '{"dependencies":{"typescript":"^6.0.0"}}'],
  ["tsconfig.json", '{"compilerOptions":{"target":"ES2022"}}']
])

function inputs(messages: readonly Message[]) {
  return messages.flatMap(m => m.role !== "user" ? []
    : typeof m.content === "string" ? [m.content]
    : m.content.flatMap(b => b.type === "text" ? [b.text] : []))
}

function decide(messages: readonly Message[]) {
  const ask = (id: string, path: string) => fauxAssistantMessage(
    fauxToolCall("read", { path }, { id }), { stopReason: "toolUse" })
  const tail = inputs(messages).at(-1)
  const results = messages.filter(m => m.role === "toolResult")
  function lookup(id: string) {
    const item = results.find(r => r.toolCallId === id)
    const block = item?.content[0]
    if (item?.isError || block?.type !== "text") return
    return JSON.parse(block.text)
  }
  if (!results.length) return ask("A", "package.json")
  const pkg = lookup("A")
  if (!pkg) return fauxAssistantMessage("未能读取清单")
  const version = pkg.dependencies.typescript
  if (tail === follow) return fauxAssistantMessage("核对锁文件，再运行类型检查")
  if (tail === correction) return fauxAssistantMessage(version)
  if (!results.some(r => r.toolCallId === "B")) return ask("B", "tsconfig.json")
  const config = lookup("B")
  return fauxAssistantMessage(config
    ? version + "\n" + config.compilerOptions.target : "未能读取配置")
}

async function run(action: "original" | "steer" | "abort") {
  const f = fauxProvider()
  const models = createModels()
  models.setProvider(f.provider)
  const ready = Promise.withResolvers<void>()
  const io = new EventEmitter()
  const entered: string[] = []
  const completed: string[] = []
  const seen: string[][] = []
  f.setResponses([1, 2, 3, 4].map(() => ctx => decide(ctx.messages)))
  const agent = new Agent({
    initialState: {
      model: f.getModel(),
      tools: [{
        name: "read", label: "读样本", description: "读一份项目文件",
        parameters: obj({ path: str() }),
        async execute(id, { path }, signal) {
          entered.push(path)
          if (id === "A") {
            const resumed = once(io, "release", { signal })
            ready.resolve()
            await resumed
          }
          signal?.throwIfAborted()
          const text = files.get(path)
          if (!text) throw new Error("没有此样本")
          completed.push(path)
          return { content: [{ type: "text", text }], details: { id } }
        }
      }]
    },
    streamFn(m, c, o) {
      seen.push(inputs(c.messages))
      return models.streamSimple(m, c, o)
    }
  })
  const running = agent.prompt(question)
  await Promise.race([ready.promise, running.then(() => { throw Error("未启动 A") })])
  assert.deepEqual(entered, ["package.json"])
  assert.deepEqual(completed, [])
  if (action === "steer") {
    agent.followUp(user(follow))
    agent.steer(user(correction))
    for (let i = 0; i < 2; i++) {
      assert.deepEqual(agent.peekQueuedMessages().map(m => m.role === "user" && m.content), [correction])
    }
    assert.equal(agent.signal?.aborted, false)
  }
  if (action === "abort") agent.abort()
  else io.emit("release")
  await running
  await agent.waitForIdle()
  const history = agent.state.messages
  const answers = history.flatMap(m => m.role === "assistant"
    ? m.content.flatMap(b => b.type === "text" && b.text ? [b.text] : []) : [])
  const results = history.filter(m => m.role === "toolResult")
  if (action === "original") {
    assert.deepEqual(seen, [[question], [question], [question]])
    assert.deepEqual(completed, ["package.json", "tsconfig.json"])
    assert.deepEqual(answers, ["^6.0.0\nES2022"])
  } else if (action === "steer") {
    assert.deepEqual(seen, [[question], [question, correction], [question, correction, follow]])
    assert.deepEqual(completed, ["package.json"])
    assert.deepEqual(answers, ["^6.0.0", "核对锁文件，再运行类型检查"])
  } else {
    assert.deepEqual(completed, [])
    assert.deepEqual(entered, ["package.json"])
    assert.deepEqual(results.map(r => [r.toolCallId, r.isError]), [["A", true]])
  }
  if (action !== "abort") {
    assert.deepEqual(entered, completed)
    assert.ok(results.every(r => !r.isError))
  }
  assert.equal(agent.hasQueuedMessages(), false)
  assert.equal(agent.state.isStreaming, false)
  assert.equal(io.listenerCount("release"), 0)
  console.log(action, { entered, completed, answers })
}

for (const action of ["original", "steer", "abort"] as const) await run(action)
```

### 先只读工具和外层的几行代码

1. `entered.push(path)` 是实际进入函数的证据。第 07 讲已经说明工具开始事件不足以证明这一点。
2. 先调用 `once(io, "release", { signal })` 建立等待，再用 `ready.resolve()` 通知外层。若先通知、过一段异步操作才开始监听，就可能错过外层发出的唯一放行事件。
3. 只有 A 会在这里暂停。正常组与调整组都要调用 `io.emit("release")`。取消组只发信号，Node 的 `once` 会拒绝等待并移除监听器。
4. `completed.push(path)` 放在检查信号并成功取得样本之后。函数已经启动却没有完成读取，是这个实验刻意保留的一个中间状态。

### 再读决定下一项工作的函数

`decide` 不接收测试组名，不读 `agent` 的队列，也不访问外部记录 `entered`。第一次没有任何工具结果，它申请 A。第二次必须拿到 A 的正文，才有版本值。它随后检查最后一条用户输入。若看见修正，直接回答版本，否则请求 B。

如果脚本写成 `if (action === "steer") return ...`，即使删掉 `agent.steer(...)`，模拟器仍知道自己该返回什么。这种测试最容易漏掉消息根本没有送达的问题。我们把试验条件留在外层，让决策仅由模型真正收到的消息决定。

### 运行并看出三条路径的区别

运行 `node 08-live.mts`。下面将控制台中的文件名缩写为 A、B。

| 测试组 | 进入函数 | 交付正文 | 回答文本 |
| --- | --- | --- | --- |
| original | A、B | A、B | 两行，分别是 `^6.0.0`、`ES2022` |
| steer | A | A | 第一条 `^6.0.0`，第二条“核对锁文件，再运行类型检查” |
| abort | A | 无 | 没有普通文本回答，A 留下错误结果 |

这一组只验证教学规则能否看见并执行调整。真实模型还可能误解、忽略或重新解释指令。若用户要求“严禁访问 B”，应用还需要在工具访问前落实明确的限制。

**故障对照。** 把 `agent.steer(user(correction))` 改成 `agent.followUp(user(correction))`。首先失败的是预览断言，预览会得到更早放入后续队列的清单。要继续观测，先把 `f.setResponses` 的 `[1, 2, 3, 4]` 扩充为 `[1, 2, 3, 4, 5]`，因为将出现五次请求。然后把预览断言和 `steer` 分支的三个结果断言暂时改成打印。两次后续任务分别在第 4、第 5 次请求里出现。第 3 次请求已产生包含目标的完整报告，B 会重新出现在完成列表中。恢复原件后再做第 9 节的实验。

---

# 8. 源码精读：输入和停止信号在哪里被处理？

把第 6 节的 S 和 F 保留在纸上。下面用六个实际代码位置解释，为什么它们会影响不同请求，以及为什么停止操作需要另一条路径。各片段摘自 v1.12.0，保留了前后判断的关键部分。

## 8.1 阅读点一：连续预览两次，为什么没有消费掉消息？

进入 `PendingMessageQueue`。先跟踪 `peek` 返回什么，再找到唯一改变这里数组长度的赋值。

[agent.ts · 151–182 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L151-L182)

```typescript
peek(): AgentMessage[] {
    if (this.mode === "all") return this.messages.slice();
    const first = this.messages[0];
    return first ? [first] : [];
}

drain(): AgentMessage[] {
    const drained = this.peek();
    this.messages = this.messages.slice(drained.length);
    return drained;
}
```

输入数组为 `[S1,S2]`。默认模式下，`peek` 构造一个只含 S1 的数组，原数组仍有两项。随后执行 `drain`，`drained.length` 为 1，`slice(1)` 留下 S2。全取模式返回完整浅复制，消费后 `slice(2)` 得到空数组。

### 观察重点

为什么不能每次把预览结果追加到界面历史里？

预览可能连续返回同一项。用它刷新待发送区域更合适；等到真正的消息事件再新增历史记录。查看 [Agent 的默认选项](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L258-L266)，两条队列各自独立配置。

---

## 8.2 阅读点二：先 enqueue 的 follow-up 为什么后处理？

先看两个入口。它们甚至没有比较时间戳。

[agent.ts · 312–320 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L312-L320)

```typescript
/** Queue a message to be injected after the current assistant turn finishes. */
steer(message: AgentMessage): void {
    this.steeringQueue.enqueue(message);
}

/** Queue a message to run only after the agent would otherwise stop. */
followUp(message: AgentMessage): void {
    this.followUpQueue.enqueue(message);
}
```

再看供应用观察的两个方法。

[agent.ts · 338–347 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L338-L347)

```typescript
/** Returns true when either queue still contains pending messages. */
hasQueuedMessages(): boolean {
    return this.steeringQueue.hasItems() || this.followUpQueue.hasItems();
}

/** Preview the messages selected for the next turn without consuming them. */
peekQueuedMessages(): AgentMessage[] {
    const steering = this.steeringQueue.peek();
    return steering.length > 0 ? steering : this.followUpQueue.peek();
}
```

依次执行 `followUp(F1)` 和 `steer(S1)`。第一个方法只要任一队列有项就返回真。第二个方法先查看 S，若能选到 S1，就不会把 F1 一起返回。

### 观察重点

这段预览逻辑是两条消息产生真实优先级的地方吗？

它只描述预期下一批。真正选择工作的是循环调用的队列读取函数。要证明 F1 不会先到，仍需继续读下面的注入点和主循环，同时观察模型入口。

---

## 8.3 阅读点三：从助手尾项继续时，为什么第一次不再取消息？

这个场景常在恢复运行时出现。历史以一条完整助手消息结尾，用户已经另外排了两条修正 S1 和 S2。`continue` 先选择能作为新输入的消息。

[agent.ts · 403–424 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L403-L424)

```typescript
if (lastMessage.role === "assistant") {
    const queuedSteering = this.steeringQueue.drain();
    if (queuedSteering.length > 0) {
        await this.runPromptMessages(queuedSteering, { skipInitialSteeringPoll: true });
        return;
    }
```

沿这个选项追到 `createLoopConfig`。它把队列读取包装成回调交给 `runLoop`。

[agent.ts · 509–521 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L509-L521)

```typescript
getSteeringMessages: async () => {
    if (skipInitialSteeringPoll) {
        skipInitialSteeringPoll = false;
        return [];
    }
    return this.steeringQueue.drain();
},
getFollowUpMessages: async () => this.followUpQueue.drain(),
```

按逐条模式，第一段已经取出 S1，作为新运行的启动输入。进入循环后第一次读取返回空并复位标记。S2 仍在队列中，后续普通轮末可以再取。

### 观察重点

去掉这个特殊处理会产生什么可复现的错误？

启动输入已经有 S1，循环开头再取就会把 S2 也提前送达。同样设置为逐条模式，在普通运行和恢复运行中却出现两种不同结果。这个分支保护的是首次消费数量，不会永久关闭 steering。

---

## 8.4 阅读点四：主循环究竟在何时读取两条队列？

先看没有命中强制结束的普通轮末。内层继续条件还包含工具批次的决定。

[agent-loop.ts · 295–317 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L295-L317)

```typescript
    explicitContinuation = decision?.action === "continue";
    pendingMessages = (await config.getSteeringMessages?.()) || [];
    if (hasMoreToolCalls || pendingMessages.length > 0) {
        explicitContinuation = false;
    }
}

// Agent would stop here. Check for follow-up messages.
const followUpMessages = (await config.getFollowUpMessages?.()) || [];
if (followUpMessages.length > 0) {
    // Set as pending so inner loop processes them
    explicitContinuation = false;
    pendingMessages = followUpMessages;
    continue;
}
```

首轮 `read` 已完成，`hasMoreToolCalls` 为真，S1 被取出。内层仍有工作，不会执行下面的 follow-up 检查。第二轮普通回答结束，工具续轮条件为假，S 也为空，才轮到 F1。

再倒回上一轮结束到新一轮开始之间。长时间准备可能让消息到达，框架在这一处补取。

[agent-loop.ts · 210–217 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L210-L217)

```typescript
if (pendingMessages.length === 0) {
    pendingMessages = (await config.getSteeringMessages?.()) || [];
}
await emit({ type: "turn_start" });
```

### 观察重点

若 S1 已经取出，准备期间又到 S2，二者会在当前轮合并吗？

这里检查的是已经选定的 `pendingMessages`。它非空时不会再取。反过来，先前未取到任何待发消息时，准备期间的新修正有机会进入即将开始的一轮。若已进入 `prepareRequest`，则错过这个点。

---

## 8.5 阅读点五：abort 如何从 Agent 传递到等待中的工具？

先在 Agent 上对照发出信号和等待完成两项操作。

[agent.ts · 349–366 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L349-L366)

```typescript
/** Abort the current run, if one is active. */
abort(): void {
    this.activeRun?.abortController.abort();
}

/**
 * Resolve when the current run and all awaited event listeners have finished.
 *
 * This resolves after `agent_end` listeners settle.
 */
waitForIdle(): Promise<void> {
    return this.activeRun?.promise ?? Promise.resolve();
}
```

两者都指向当前活动的 Run。若此时没有活动运行，`abort` 不做额外操作，等待入口返回一个已解决的 Promise。再看工具准备阶段，前置钩子结束后立即检查信号。

[agent-loop.ts · 734–753 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L734-L753)

```typescript
if (signal?.aborted) {
    return {
        kind: "immediate",
        result: createErrorToolResult("Operation aborted"),
        isError: true,
    };
}
```

取消点在等待审批期间，结果为 `immediate`，函数体没有运行。若已过审批并已进入函数，运行时通过 [execute 的第三个参数](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L835-L843) 把同一信号交给工具，实验二会把它继续传给定时等待。

### 观察重点

为什么 `abort()` 之后还要看 `writes`？为什么还要单独决定是否清空队列？

信号通知组件停止后续工作，无法抹去此前已提交的效果。`abort` 方法也没有调用两条队列的清理函数。取消、清理等待输入和验证真实结果必须分别处理。取消时循环所处的位置不同，队列还可能已经部分消费。

---

## 8.6 阅读点六：取消写入后，为什么还会出现一条新的用户消息？

这个现象容易让用户误会任务仍在后台继续。先抓住一处区别。停止信号到达的时候，如果工具正在等待，等待会抛错。第 07 讲的执行器捕获异常，形成带 `isError` 的工具结果。提出调用的上一条助手消息本身仍然以 `toolUse` 结束。

[agent-loop.ts · 267-287 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L267-L287)

```typescript
const executedToolBatch =
    message.stopReason === "length"
        ? await failToolCallsFromTruncatedMessage(toolCalls, emit)
        : await executeToolCalls(currentContext, message, config, signal, emit);
toolResults.push(...executedToolBatch.messages);
hasMoreToolCalls = !executedToolBatch.terminate;
```

在这里，`hasMoreToolCalls` 由批次的 `terminate` 决定。工具结果里有错误，不会自动把该布尔值设成假。这一轮继续经过 `finishTurn` 和 `turn_end`。若没有即时结束决定，就会走到第 8.4 节里的 `getSteeringMessages`。

假设用户已排入 S 和 F，并在等待中发出取消。工具报错后，S 可能被下一轮取到。沿 [第 219–225 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L219-L225) 看，待发消息先进入历史。再看模型调用。

[agent-loop.ts · 397-417 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L397-L417)

```typescript
const response = await streamFunction(config.model, llmContext, {
    ...config,
    apiKey: resolvedApiKey,
    identity: mergeClientIdentity(DEFAULT_AGENT_IDENTITY, config.identity),
    signal,
});
```

同一个已经取消的 `signal` 会传给流式函数。第 9 节使用的 [models.streamSimple](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1007) 还要完成请求准备，准备被拒绝时由 [lazyStream](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/lazy.ts#L80-L90) 根据该信号构造错误终态。接下来才能对照下面这条分支。

[agent-loop.ts · 254-265 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L254-L265)

```typescript
if (message.stopReason === "error" || message.stopReason === "aborted") {
    lastCompletedTurn = {
        message,
        toolResults: [],
        context: currentContext,
        newMessages,
    };
    await config.finishTurn?.(lastCompletedTurn, signal);
    await emit({ type: "turn_end", message, toolResults: [] });
    await emit({ type: "agent_end", messages: newMessages });
    return;
}
```

本次收到的助手消息以 `aborted` 结束。循环照常通知 `finishTurn`，忽略其返回决定，发出轮末和运行结束事件并直接返回。这里不会再取 F。第 9 节会在真实内核中验证一次具体结果。

```text
停止刚发出     S 等待，F 等待
工具处理完     原轮有一条带错误的工具结果
后续轮开始     S 已经进入历史，模型入口收到已取消信号
收到取消终态   S 已消费，F 仍等待
```

### 观察重点

可不可以在 UI 上写成“点击取消后，队列里的所有内容都不会进入对话”？

不能。这里的 S 留在对话中，F 则留在队列中。反过来，若收到取消时模型本就在生成助手消息，响应可以直接命中上面的异常终态，根本没有这次工具轮末的取队列操作。区分这两条路径，才能解释同一个停止按钮为什么会留下不同的可见记录。

---

# 9. 动手实验

## 实验一：让队列决定下一次请求会多出哪些文字

**难度** ★★★☆☆　**预计时间** 20 分钟　**前置条件** 沿用本阶段实验目录，无需 API Key。

第 7 节用了一份会根据消息改变决定的模拟器。现在要把这个行为固定下来，以免不同数量的工具请求干扰队列测量。这里的后端只在第一轮调用工具，随后每次请求均给一条普通回答。

### 第一步，写下你认为会出现的顺序

输入顺序始终是“补清单”“只写一行”。在工具开始事件的同一个订阅回调里提交两条消息，保证它们在第一次轮末前都已排好。填五行预测。第一行分入两个不同队列，第二、三行都进入 steering，第四、五行都进入 follow-up。两组同队列输入分别尝试逐条和全取。

新建 `08-queue.mts`。

```ts
import assert from "node:assert/strict"
import { Agent } from "@earendil-works/pi-agent-core"
import { obj } from "@earendil-works/pi-schema"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall, type UserMessage
} from "@earendil-works/pi-ai"

const user = (content: string): UserMessage => ({ role: "user", content, timestamp: Date.now() })
async function observe(queue: "split" | "steer" | "follow", mode: "all" | "one-at-a-time") {
  const f = fauxProvider()
  const models = createModels()
  models.setProvider(f.provider)
  const seen: string[][] = []
  f.setResponses([
    fauxAssistantMessage(fauxToolCall("read", {}), { stopReason: "toolUse" }),
    fauxAssistantMessage("^6.0.0"),
    fauxAssistantMessage("回复 2"),
    fauxAssistantMessage("回复 3")
  ])
  const agent = new Agent({
    steeringMode: queue === "steer" ? mode : "one-at-a-time",
    followUpMode: queue === "follow" ? mode : "one-at-a-time",
    initialState: {
      model: f.getModel(),
      tools: [{
        name: "read", label: "查版本", description: "读取预设版本",
        parameters: obj({}),
        async execute() {
          return { content: [{ type: "text", text: "^6.0.0" }], details: {} }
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
    if (queue === "steer") agent.steer(user("补清单"))
    else agent.followUp(user("补清单"))
    if (queue === "follow") agent.followUp(user("只写一行"))
    else agent.steer(user("只写一行"))
  })
  await agent.prompt("查版本")
  const added = seen.map((row, i) => row.slice(seen[i - 1]?.length ?? 0))
  const pair = ["补清单", "只写一行"]
  const groups = mode === "all" ? [pair] : pair.map(text => [text])
  const expected = queue === "split" ? [["查版本"], ["只写一行"], ["补清单"]]
    : queue === "steer" ? [["查版本"], ...groups] : [["查版本"], [], ...groups]
  assert.deepEqual(added, expected)
  assert.deepEqual(seen, expected.map((_, i) => expected.slice(0, i + 1).flat()))
  assert.equal(agent.hasQueuedMessages(), false)
  assert.equal(f.state.callCount, expected.length)
  assert.equal(f.getPendingResponseCount(), 4 - expected.length)
  console.log(queue, mode, JSON.stringify(added), "剩余", f.getPendingResponseCount())
}

await observe("split", "one-at-a-time")
for (const queue of ["steer", "follow"] as const) {
  await observe(queue, "one-at-a-time")
  await observe(queue, "all")
}
```

### 第二步，解释空数组和剩下的回答

运行 `node 08-queue.mts`。为了便于排版，令 Q 表示“查版本”，X 表示先提交的“补清单”，Y 表示后提交的“只写一行”。每一格记录这一轮相对于上一轮**新出现**的用户文字。

| 队列与模式 | 请求 1 | 请求 2 | 请求 3 | 请求 4 | 剩余响应 |
| --- | --- | --- | --- | --- | ---: |
| X→F，Y→S，逐条 | Q | Y | X | 无此请求 | 1 |
| X、Y→S，逐条 | Q | X | Y | 无此请求 | 1 |
| X、Y→S，全取 | Q | X、Y | 无此请求 | 无此请求 | 2 |
| X、Y→F，逐条 | Q | `[]` | X | Y | 0 |
| X、Y→F，全取 | Q | `[]` | X、Y | 无此请求 | 1 |

最后两行的第二次请求存在，带着上一轮产生的工具结果。打印的是新增用户文字，因此显示为空数组。若误把它当成没有请求，剩余响应的断言就会少算一次消耗。

在第一行里把两句入队代码的先后交换，X 仍进 F、Y 仍进 S。这行输出不变。在第二行里两条消息属于同一个队列，交换后会换成 Y 先到、X 后到。**跨队列比较检查点，同一队列比较进入顺序和消费模式。**

### 第三步，核对三处测量方法

**为什么同时处理字符串和内容块？** `agent.prompt("查版本")` 可以生成文本块数组，而 `user("补清单")` 直接设置了字符串。只保留其中一种会让第一轮或追加文字消失。

**为什么保留 `seen` 又计算 `added`？** 对第一组，完整三行分别是 `[Q]`、`[Q,Y]` 和 `[Q,Y,X]`。按上一行长度截取后缀，就得到新增加的内容。这个计算假设前缀没有变化，所以还要重建并检查完整快照。第 11 讲遇到压缩和历史重建时，单纯取后缀就不再可靠。

**为什么检查剩余响应？** 队列被错误清空也会让 `hasQueuedMessages()` 为假。分别检查输入、调用次数和未使用的响应，才能识别提前结束或额外续转。本例每组预置四份响应，第一份请求工具，后面三份是普通文本。

### 第四步，制造一次误操作

只在 `queue === "follow"` 那组提交两条消息之后加上 `agent.clearFollowUpQueue()`。保留其他测试不变，先在 `added` 断言之前打印它。预测剩余脚本数和最先失败的检查。

<details>
<summary>参考答案与验收</summary>

两条后续任务都在第一次消费前被移除了。原问题和自然的工具结果请求仍在。实际新增文字为 `[["查版本"], []]`，剩下两份后端响应。先失败的是 `added` 的比较，而“队列为空”这个单独条件依然成立。恢复程序，能独立解释五行差异、指出两个 `[]` 的含义，再进入取消实验。

</details>

## 实验二：取消一项尚未提交的写入

**难度** ★★★☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

实验二保留一个尚未执行的后续任务和一条已排队的修正。在工具内部发出就绪通知之后立即取消，查看它们在第 8.6 节所述路径上去了哪里。只用内存计数器代表写入，不修改磁盘。

新建 `08-abort.mts`。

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
const calls: boolean[] = []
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
  streamFn(m, c, o) {
    calls.push(Boolean(o?.signal?.aborted))
    return models.streamSimple(m, c, o)
  }
})
const running = agent.prompt("保存检查结果")
await Promise.race([ready.promise, running.then(() => {
  throw new Error("未进入工具")
})])
agent.followUp({ role: "user", content: "尚未提交的清单", timestamp: Date.now() })
agent.steer({ role: "user", content: "临时修改", timestamp: Date.now() })
const preview = () => agent.peekQueuedMessages().map(m => m.role === "user" && m.content)
const oldSignal = agent.signal!
assert.deepEqual(preview(), ["临时修改"])
agent.abort()
assert.equal(oldSignal.aborted, true)
assert.deepEqual(preview(), ["临时修改"])
await running
await agent.waitForIdle()
assert.equal(writes, 0)
assert.equal(agent.state.isStreaming, false)
assert.equal(agent.state.pendingToolCalls.size, 0)
const record = agent.state.messages.find(m => m.role === "toolResult")
assert.ok(record?.role === "toolResult" && record.toolCallId === "write-1" && record.isError)
assert.ok(agent.state.messages.some(m => m.role === "user" && m.content === "临时修改"))
const stopped = agent.state.messages.at(-1)
assert.ok(stopped?.role === "assistant" && stopped.stopReason === "aborted")
assert.deepEqual(preview(), ["尚未提交的清单"])
assert.equal(agent.signal, undefined)
assert.deepEqual(calls, [false, true])
assert.equal(f.state.callCount, 1)
const drafts = agent.peekQueuedMessages()
agent.clearFollowUpQueue()
assert.equal(agent.hasQueuedMessages(), false)
assert.equal(drafts.length, 1)
f.setResponses([fauxAssistantMessage("仍可运行")])
await agent.prompt("检查状态")
const last = agent.state.messages.at(-1)
assert.ok(last?.role === "assistant" && last.stopReason === "stop")
assert.equal(oldSignal.aborted, true)
assert.deepEqual(calls, [false, true, false])
console.log("未提交写入，保留错误结果和一份待发草稿，下次运行成功")
```

运行 `node 08-abort.mts`。再把 `writes++` 从原位置移到 `ready.resolve()` 前，先保留原断言。程序会在计数比较处报告实际值为 1，预期为 0。确认后把期望值改成 1，继续检查后面的历史和队列断言。最后恢复原件。即使外层随后取消，已经完成的写入也无法自动回到 0。这个变化表明取消只影响后续处理，要撤销已提交的修改，需要工具自己支持事务或补偿。真实系统还可能在提交成功、响应丢失的窗口遇到未知结果，重试前先核对外部状态。

### 沿着取消信号逐步读代码

**第一步，启动但暂不等待完成。** `const running = agent.prompt(...)` 留下本次运行的 Promise。若此处直接 `await` 到结束，控制流程直到操作完成才会执行 `abort`。

**第二步，建立确定的时间点。** `ready.resolve()` 在 `execute` 内部发出信号，说明工具已经进入函数体。`Promise.race` 让另一条路径在任务提前结束时抛错，避免测试永远等一条不可能到来的通知。

**第三步，向下传递。** Agent 在每次运行开始时创建新的控制器。`agent.abort()` 发出信号，`sleep(..., { signal })` 可以提前终止等待。若使用一个完全忽略信号的第三方任务，外部调用取消并不能强制结束它。工具实现需要主动把信号传给支持取消的 API。

**第四步，检查提交边界。** 写入前的 `throwIfAborted()` 避免已取消的任务继续提交。本例故意让写入只是一次同步自增。真实网络请求从发送到确认之间仍存在不确定区间，本地检查不能让远端写入自动具备原子性。

**第五步，验证下一次运行。** 除了计数器为零，还要检查当前 Run 已清理、未完成 ID 集合为空、对应调用产生错误结果、下一次 `prompt` 能正常完成。这四个观察分别对应运行状态、工具状态、历史完整性和对象复用。

### 两次进入 streamFn，为什么只消耗一份响应？

把 `calls`、`f.state.callCount` 和两份用户输入并排记录。在重启下一份任务之前暂停观察。

| 时刻 | `calls` 中记录的已取消标志 | 模拟 Provider 接到的调用数 | 下一批可预览内容 |
| --- | --- | ---: | --- |
| 保存工具进入等待，两项均已排队 | `[false]` | 1 | 临时修改 |
| 刚刚同步调用 `abort` | `[false]` | 1 | 临时修改 |
| 运行清理完 | `[false,true]` | 1 | 尚未提交的清单 |
| 保存草稿、清理 F 并完成新问题 | `[false,true,false]` | 2 | 空 |

第一次 `streamFn` 用正常信号拿到保存调用。第二次出现时，已经把“临时修改”加入历史，信号也已经取消。在本实验的 `models.streamSimple` 路径中，这次尝试止于 Provider 实际处理之前，终态为 `aborted`。因此不能把 `streamFn` 的调用数直接当成后端接到请求的次数。自定义后端若无视信号，可能产生别的结果。

`drafts` 只保留此刻能预览的那一项。本例已知 F 中仅有一个待发条目，才能先预览再清空 F。它仍然只存在内存里。若 F 可以有多条、进程也可能退出，应用需要在入队时管理完整的草稿表。

**反例。** 删掉 `sleep` 的 `{ signal }` 选项，保留写入前的检查。执行完毕时计数仍为零，但调用者会等待约五秒。若再删除提交前的 `throwIfAborted()`，计数会升为一。这两处保护分别决定等待能否及时结束、提交前能否发现取消。

### 故障分析：不同取消时点，恢复方式有什么不同？

| 时点 | 已有证据 | 推荐处理 |
| --- | --- | --- |
| 模型正在输出参数 | 尚未确认完整调用 | 清理临时预览，记录取消，不执行半份参数 |
| 参数准备或审批期间 | 可能已经发过工具开始事件 | 停止后续准备，确保迟到的同意不会触发旧操作 |
| 只读工具执行期间 | 可能已经读取部分数据 | 协作取消，释放资源，避免把部分数据冒充完整结果 |
| 写命令已提交，尚未收到确认 | 远端可能已生效 | 查目标状态或操作凭证，未确认前不要自动重复写入 |
| 写入成功后，用户要求停止 | 已有成功记录 | 保留记录，停止新动作，是否撤销需另行判断 |
| Run 已结束但应用仍有排队内容 | 底层运行已清理 | 按产品约定显式保留、清空或退回输入框 |

**读码任务**　对照 [串行批次中途取消](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1003-L1033) 与 [并行准备期间取消](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1034-L1068)。分别写下前三项的调用 ID、是否进入函数体、最终结果。再打开 [准备阶段的取消检查](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L770)，查找运行时在钩子之前和钩子之后都要检查信号的原因。

<details>
<summary>变体与取消实验参考答案</summary>

`peek` 只预览当前会取出的那几条，不消费消息。`drain` 先预览，再删除相应条目。多次预览不会导致多次入队。逐条模式对单次取出的数量施加限制。在一次较长的运行中，循环可以多次取队列。

串行测试中只有 `tool-1` 进入函数，得到 `interrupted`。`tool-2` 和 `tool-3` 均为 `Operation aborted`。并行测试中，`tool-1` 已经准备好，`tool-2` 的钩子中触发取消，`tool-3` 连钩子都没进入。三项都未运行，全部返回 `Operation aborted`。对照 [并发启动前的再次检查](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L622-L632)，可以看到为什么已经准备好的第一项仍不会执行。第一次信号检查负责排除已经取消的任务，第二次负责排除在异步等待钩子期间刚被取消的任务。对照 ID 可以看出，未执行的项仍有结果可用于维护历史完整性。

</details>

---

# 10. 工程设计思考

## 10.1 提交修正后，界面何时显示“已发送”？

入队成功只足以显示“等待下一轮”。待发输入被循环消费后，应用可以根据消息事件显示“已进入对话”。若产品需要保证实际发送给模型，还要观察模型入口，因为上下文转换可能过滤内容。不要把服务是否遵循修正与调度是否发生合成一个状态。

## 10.2 能不能把停止按钮做成高优先级消息？

模型只能在处理下一份请求时读到这条文字。已经开始的工具可能在下一次请求前完成提交。需要终止正在进行的操作时，应调用当前运行的取消入口，工具实现还要使用传入的信号。涉及权限的决定则应放在执行边界。

## 10.3 用户按下停止，未发出的后续需求如何处理？

保存为草稿便于恢复，但自动发送可能违背用户意图。删除会造成内容丢失。可以在应用层记录独立的待发条目，停止后按真实状态区分未消费、已消费、已提交，再决定是否退回输入框。只靠 `peekQueuedMessages` 无法列出两条队列全部内容。

## 10.4 怎样处理“点停止后还是写进去了”的报告？

想象你接到一份错误报告：“点停止后，系统还是把清单写入了磁盘。”请不要只回复“取消不生效”。按以下顺序核查。

1. 用户触发的是调整方向的消息，还是对正确 Run 发出了取消信号？
2. 目标工具是否收到信号？工具启动与真正的写入动作各在何时？
3. 写入是在取消前完成、取消后启动，还是无法确认提交先后？
4. 如果存在自动恢复，是否是另一轮任务重试了已经成功的写入？

用一条时间线提交答案。至少标注用户动作、运行标识、工具调用 ID、实际提交时间、结束事件、下一次运行是否发生。缺少外部状态记录时，应明确保留“未知”，不能仅凭 `aborted` 推断文件未改变。

## 10.5 如何把“发错队列”与“模型没照做”区分开？

假设用户投诉“已经说了只报版本，助手还是去读取了配置”。用 `08-live.mts` 的输入和执行记录推断。

| 收集到的证据 | 优先检查 |
| --- | --- |
| 第二次请求没有修正，第四次才出现 | 提交入口或抵达时刻，是否排到了 follow-up |
| 第二次请求有修正，助手仍在该轮提出 B | 模型决策、指令冲突和执行前的权限规则 |
| 第一轮就同时提出 A、B | 任务是否给下一轮留下可修改决定的机会 |
| 只有界面声称查了 B，函数入口没记录 | 是否把工具开始卡片当成了真实操作 |

先确定修正到达的是哪一轮，再定位哪一轮决定了 B。没有这两个时间点，往往会把一个已经完成的动作误判为模型忽略了后来的指令。

---

# 11. 本讲知识地图

```text
运行中收到新输入
├── 调整当前任务 → steer
│   ├── peek / drain
│   └── 逐条或批量
├── 另有任务 → followUp
│   └── 当前循环原本会退出时检查
└── 请求停止 → abort
    ├── 通知模型和工具，等待清理
    ├── 核对写入是否已经生效
    └── 单独决定尚未消费的消息怎么办
```

# 12. 课后练习

## 12.1 基础理解题

1. 裸 Agent 的 `steer` 可以直接传普通字符串吗？
2. 哪个操作只查看、不消费队列？
3. 改变 steeringMode 会顺带改变 followUpMode 吗？
4. `abort` 是否等待所有工作完成？
5. 能在同一个异步事件回调里发出取消后等待 `waitForIdle` 吗？

<details>
<summary>点击查看参考答案</summary>

1. 应传完整的 `AgentMessage`，例如带角色、正文和时间戳的用户消息。
2. 使用 `peekQueuedMessages`，它按模式和优先级预览下一批。
3. 不会，两条队列独立配置。
4. 它只发出信号，需由外层等待运行清理。
5. 不可以。运行等待回调返回，回调又等待运行结束，会相互等待。

</details>

## 12.2 架构分析题

设计一个有“调整本次”“完成后处理”“停止”三个按钮的界面。用户在 A、B 同批读取时要求不再读 B，如何解释已经发生的动作？

<details>
<summary>点击查看参考答案</summary>

三个按钮分别对应 steering、follow-up 和取消。A 结束时发出的调整消息只影响下一次允许接入的请求。B 可能已经在执行，单靠 steering 无法阻止它。若用户要求立即停止，应向正确的活动运行发出取消，等待清理，并根据 B 的实际执行记录反馈。对必须预先获准的操作需要独立的执行前检查。

</details>

## 12.3 执行过程推演题

第一轮工具开始时依次入队 F1、S1、S2，后续模型响应均为普通文本。假设没有强制结束、没有新输入。按逐条模式和仅 steering 全取模式，列出每次请求新增的用户内容和请求总数。

<details>
<summary>点击查看参考答案</summary>

两条队列均逐条时，共四次，依次新增“原始问题”、S1、S2、F1。仅 steering 全取时，共三次，依次新增“原始问题”、S1 与 S2、F1。工具结果和第一次选出的修正一起进入第二份请求，不会额外多一次。

</details>

**加一道恢复题。** 在 `08-abort.mts` 中，为什么不能先清空两条队列，再尝试从 `peekQueuedMessages()` 恢复 F？如果删掉清理 F 这一步，下一次普通问题靠什么让它重新出现？

<details>
<summary>参考推演</summary>

清空操作丢掉的是尚未取出的项，之后预览不能重建它们。若未清 F 就直接提交下一个问题，新问题正常回答、没有其他工作时，外层还会尝试消费原来的 F。复现时要同时移除队列为空的断言、为新运行多提供一份模拟响应，并多预期一次未取消的模型调用。否则会先遇到断言或脚本耗尽，掩盖真正要验证的问题。

</details>

## 12.4 开放思考题

用户停止了一次保存操作。代理记录显示 `aborted`，远端没有返回确认。怎样设计恢复界面，避免操作被重复提交？

<details>
<summary>点击查看参考思路</summary>

把当前运行终止和写入结果分别展示。标记写入“待核验”，用目标状态、服务端操作编号或幂等记录确认是否成功。未提交时可以重新发起，已提交时报告原结果并按需提供撤销机制，无法确认时保留未知状态，避免自动重试。已声明的调用要保留配对结果，不能删除一半历史来隐藏失败。

</details>

---

## 第三阶段验收

提交一份按 `Run → Turn → toolCallId` 分组的观察表。对照各讲实验填写，不必记录用户文件原文。

| 场景 | 一项必须保留的证据 | 应能说明的问题 |
| --- | --- | --- |
| 普通两轮 | 第二次请求中的 `read-1` | 文件内容是否真的回填 |
| 并发乱序 | 完成顺序和历史顺序 | A、B 是否正确配对 |
| 输出截断 | 失败结果和函数入口计数 | 为什么有工具事件却没执行 |
| 中途修改 | 三次请求的用户消息快照 | 哪一次开始能看到新要求 |
| 用户取消 | 写入计数、错误结果与空闲状态 | 提交是否发生，能否启动下一项任务 |

---

# 13. 本讲源码阅读清单

先按表中顺序读一遍主线。第二次只追踪发生异常的分支，带着实验里的调用 ID 复核。

| 顺序 | 源码位置 | 阅读目标 |
| --- | --- | --- |
| 1 | [PendingMessageQueue](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L151-L182) | 分辨查看、消费和清空 |
| 2 | [默认配置](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L258-L266) | 核对两条队列和工具模式 |
| 3 | [队列公开方法](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L312-L347) | 理解入队和预览优先级 |
| 4 | [continue](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L397-L425) | 找出助手尾项的启动条件 |
| 5 | [createLoopConfig](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L498-L521) | 解释跳过首次检查的原因 |
| 6 | [准备下一轮](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L183-L226) | 找出补取 steering 的条件 |
| 7 | [普通轮末](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L289-L329) | 对照工具续轮、修正与后续任务 |
| 8 | [prepareRequest 测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1581-L1625) | 确认本轮为何不会重新轮询 |
| 9 | [prepareNextTurn 测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1703-L1740) | 检查迟到的修正进入哪一次请求 |
| 10 | [取消与等待](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent.ts#L349-L366) | 区分发出停止信号和真正空闲 |
| 11 | [两种批次的取消测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1003-L1068) | 核对未执行项的错误结果和调用 ID |

沿取消路径继续查阅 [模型入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L397-L417)、[请求准备与调用](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1007)、[准备失败时的终态](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/lazy.ts#L80-L90) 和 [异常轮末](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L254-L265)，分别对照 `08-abort.mts` 的入口计数、Provider 计数和最后一条助手消息。

---

# 14. 本讲总结

回到开头的问题。第一份清单已经开始读取，能否让助手不再去查配置？只要第二次读取尚未决定，修正就有机会在下一轮改变这个选择。

**第一，调整和追加分属两条队列。** 先提交的升级清单可以晚于后提交的范围修正进入请求。

**第二，队列在检查点被消费。** 逐条和全取决定每次选多少，当前轮是否已经选好消息决定新输入能否赶上。

**第三，验证方向改变需要看实际操作。** 原任务和修正组都请求了三次模型，只有原任务进入了配置读取函数。

**第四，取消信号需要等待方和执行方配合。** 中断等待能及时返回，提交前再检查能避免继续写入。已经完成的操作仍需单独核验。

**第五，停止后的历史和队列要分别检查。** 本次实验中，修正已经进入历史，后续需求仍可保存成待发草稿。

---

# 15. 下一讲预告

## 第 09 讲：AgentSession 与应用层编排

到这里，我们已经能够自己创建 Agent、注册工具、追踪每一轮输入，并在运行时追加或取消任务。现在准备把这套逻辑交给一个命令行助手。

如果用户进入项目目录，输入一句“帮我查 TypeScript 版本”，由谁决定读哪个项目、使用哪套模型和工具，又由谁告诉界面整次工作已经结束？

| 学习内容 | 要解决的问题 |
| --- | --- |
| AgentSession | 哪些事情交给底层 Agent，哪些留给应用会话？ |
| SDK 初始化 | 从当前目录到一个可执行的会话，需要做哪些准备？ |
| 模型、工具与资源 | 谁为这个项目选择可用能力？ |
| 输入与事件转发 | 消息怎样进入内核，进度和结束事件怎样回到界面？ |
| CLI、SDK 和 RPC | 不同入口如何复用同一套运行时？ |

下一讲将用 Pi SDK 构建一个独立的命令行编程助手，跟踪第一次项目提问从应用入口到会话收尾的完整过程。

---

[上一讲 · 第 07 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-07) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 09 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-09)
