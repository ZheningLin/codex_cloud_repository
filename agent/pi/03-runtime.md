# 第三阶段 · 让模型、工具和用户输入协同工作

如果让运行时只记录一句“已读取文件”，你无法判断文件究竟读过没有，也无法知道模型是否收到了结果。本阶段用四讲、八个实验形成一条可以检查的证据链。

| 讲次 | 关键问题 | 动手产物 |
| --- | --- | --- |
| [05](#lesson-05) | 运行时现在在忙什么？ | 状态观察器 |
| [06](#lesson-06) | 为什么还有下一次模型请求？ | 带输入断言的两轮运行 |
| [07](#lesson-07) | 两个工具先后返回，如何保证结果没串？ | 可控制执行次序的并发测试 |
| [08](#lesson-08) | 用户改主意了，哪一步能响应？ | 队列与取消实验 |

继续使用[第二阶段的实验环境](02-models.md)。在同一目录新建下列 `.mts` 文件。示例可各自独立运行，使用 Pi v1.12.0 的真实内核、预设模型和内存工具。这样既无需登录，也可以逐条控制模型输出。这里不启动终端应用，因而不会出现应用层的 `agent_settled`。

<a id="lesson-05"></a>

# 第 05 讲：Agent 对象与状态管理

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★☆☆
---

## 0. 本讲导读

你正在实现一个 IDE 侧栏。上面显示“助手正在回复”，中间逐字显示内容，下面有一个“发送”按钮。测试同事报告了两个问题。

> 回答已经显示完了，立刻发送第二个问题却提示上一次还在执行。切换到另一个项目再回来，助手把一行消息显示了两次。

如果只看模型服务的日志，两个请求可能都很正常。我们需要找到是谁持有状态、谁更新状态，以及“忙碌”究竟持续到什么时候。

### 0.1 学习目标

- [ ] 给模型配置、完成历史、临时草稿和工具状态分别确定生命周期。
- [ ] 解释为什么 `AgentMessage` 与送给模型的 `Message` 可以不同。
- [ ] 在用户消息、工具和监听器的不同阶段预测 `AgentState` 的值。
- [ ] 根据历史最后一条消息选择 `prompt()` 或 `continue()`。
- [ ] 写出能区分“模型结束”和“Agent 空闲”的自动化测试。

### 0.2 本讲学习路线

| 120 分钟 | 学习环节 | 完成标准 |
| --- | --- | --- |
| 15 分钟 | 还原侧栏故障 | 给出两个可验证的假设 |
| 20 分钟 | 数据和职责 | 画出状态归属 |
| 30 分钟 | 生命周期与源码 | 逐个事件预测字段 |
| 40 分钟 | 两次实验 | 验证运行状态和模型输入 |
| 15 分钟 | 工程复盘 | 设计不重复订阅的界面 |

---

# 1. 用户看见最后一个字的那一刻

模型返回的最后一个文本增量抵达界面。用户看到了一句完整的话。如果你把“最后一个字已经出现”当作提交下一项工作的条件，就需要回答一个问题。你如何在那一刻知道后面不会再来一条工具调用？

即使已经看到 `message_end`，也只能确认一条消息结束。工具请求本身也是助手消息的一部分，工作可能才刚开始。

模型的最后一个字已经出现在终端，但一位订阅者仍在保存运行统计。此时用户又提交一个任务。如果界面将“收到最后一个字”理解成“可以接受新任务”，就可能在活动运行尚未结束时启动第二个 `prompt()`。

这里有三个不同的时间点。最后一个文本增量到达时，完整助手消息还可能包含工具调用。`agent_end` 发出时，监听器还可能在工作。待监听器完成、内核运行清理结束，才真正进入空闲状态。

从这里开始，我们给同一次任务画两张图。一张记录用户看见的进度，另一张记录内核持有的任务。两个进度条原则上可以不同步。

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

## 在同一项目里重试一次

假设第一次检查 `package.json` 时用户主动停止，第二次重新发起检查。历史中可能希望保留第一次取消的事实，但第二次工具不应该沿用第一次发出的取消信号。

| 状态 | 第二次运行时怎样处理 | 理由 |
| --- | --- | --- |
| 当前模型 | 可沿用，也可明确重新选择 | 配置具有跨轮意义 |
| 已完成的对话 | 按需要继续使用 | 记录先前目标和证据 |
| 正在显示的增量文字 | 为新消息重新建立 | 两个运行可能恰好都从第 0 块开始 |
| 取消控制器 | 创建新的实例 | 已取消的信号不能当作全新运行的信号 |
| 未完成的工具 ID | 由新运行重新维护 | 恢复时需要单独调查旧操作是否生效 |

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

## 为什么监听器获得的往往是更新后的状态

假设 `tool_execution_start` 对应的 ID 是 `read-1`。心里演算下面两个顺序。

```text
顺序 A    通知界面 → 把 read-1 放进 pendingToolCalls
顺序 B    把 read-1 放进 pendingToolCalls → 通知界面
```

顺序 A 要求每个界面自行记住“刚刚通知的调用尚未进入状态”。顺序 B 让界面拿到事件之后可以直接借助状态渲染。Pi 使用后者。代价是观察者如果想知道事件发生前的值，需要自己保存上一份快照。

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

## 实际输入从字符串到消息数组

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

---

# 9. 动手实验

## 实验一：捕捉最后一个监听器中的运行状态

**难度** ★★☆☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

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

验收时，再在事件表中加一列“上次完成消息的角色”。解释为何 UI 草稿和历史记录不应重复显示。

</details>

下面是空初始历史下的一次典型输出。

```text
message_end user 1
message_end assistant 2
监听器内 true
清理完毕 false
```

先只保留 `message_end` 日志，你将看不到末尾的忙碌区间。再恢复 `agent_end` 观察点，最后加上外层等待。两行布尔值同时出现，才说明这次测试覆盖了结束事件和清理后的状态。

## 实验二：只向模型发送应该看到的内容

**难度** ★★★☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

新建 `05-projection.mts`。本次用 TypeScript 的声明合并为 Agent 增加 `notification` 角色。模型输入采用显式筛选，普通消息原样通过。先预测两个角色数组是否相同。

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

执行 `node 05-projection.mts`。声明合并只扩展了编译时允许的类型。实际控制哪些消息可见的是 `convertToLlm`。`inputs` 在模型入口记录输入，`roles` 在运行完成后读取历史，因此后者还有最后那条助手回复。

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

运行结束有多个可观察到的时刻。阅读模型流可以判断一条响应的状态，观察 `message_end` 可以确认历史新增一条消息，等待 `Agent` 清理才能确定它可以重新接受工作。保留完整历史和构造模型输入也属于两个不同的环节。

验收时独立画出“提交任务 → 写入历史 → 通知界面 → 释放运行”的时间线，再把一个本地通知放到正确的位置。要求图上能看出它保留在哪里，以及为什么没进入模型请求。

最后核对两条不易察觉的状态变化。工具 ID 在结果消息写入历史之前就会从集合中删除。`agent_end` 在活动标记清除之前就可以发给监听器。任何需要重新提交或恢复历史的界面，都应针对这两个时间差做测试。

---

# 15. 下一讲预告

我们已经可以读出 Agent 正在忙，却还没有判断任务为什么会继续。下一讲把同一次运行拆成两个 Turn，用同一个 `read-1` 观察模型请求、工具执行、结果配对和下一次模型输入。

[继续学习第 06 讲](#lesson-06)

---

<a id="lesson-06"></a>

# 第 06 讲：Agent Loop 的内外两层循环

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆
---

## 0. 本讲导读

同一个用户问题点击一次发送，日志却出现两次模型请求。团队担心触发了重复收费，希望在第二次请求前加一条去重规则。你会批准这次修改吗？

先把两份请求的输入展开。第一次只有“查询 TypeScript 版本”，第二次已经有了 `package.json` 中的声明值。若只用用户原话作为去重键，第二次请求会被拦下，用户将只看到工具读完文件，没有最终答案。

### 0.1 学习目标

- [ ] 说明 `agentLoop`、`runAgentLoop` 和 `Agent.prompt` 的调用关系。
- [ ] 追出 `read-1` 的完整生命周期，区分请求、结果、事件和模型输入。
- [ ] 逐轮记录 `currentContext.messages` 与 `newMessages`。
- [ ] 区分自然继续、显式继续和错误退出。
- [ ] 写一个只有在模型真正收到读取结果时才能通过的测试。

### 0.2 本讲学习路线

| 120 分钟 | 核心活动 | 产出 |
| --- | --- | --- |
| 10 分钟 | 讨论“重复请求” | 判断假设 |
| 25 分钟 | 还原内外循环 | 控制流图 |
| 30 分钟 | 逐行跟踪消息 | 两份记录的时间线 |
| 40 分钟 | 正常回填与继续策略 | 两个可运行实验 |
| 15 分钟 | 停止与重试 | 评审意见 |

---

# 1. 从最小循环的缺陷开始

先回忆第 02 讲的最小实现。模型提出工具请求，函数执行后，把结果放回历史并继续。如果没有工具调用，结束。接入真实应用后，下面三件事会迫使我们修改这个停止条件。

1. 模型已经回答完毕，用户在最后一秒要求“顺便列一下其他依赖”。
2. 响应只生成了半份工具参数就达到输出上限，结果里仍然可以看到一个调用块。
3. 模型回答了一句话，没有工具调用，但应用的复核规则要求再检查一次。

只看“这条消息是否包含工具”无法对这三种情况作出正确决定。我们先为每个案例写一行预期，读完本讲再回来核对。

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

## 两种消费方式的选择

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

## 哪些循环变量值得观察

- `lastCompletedTurn` 给下一轮准备逻辑提供上一轮的消息、工具结果和当前上下文。
- `pendingMessages` 保存已经从队列中取出、准备进入输入的消息。队列仍可能留有其他条目。
- `hasMoreToolCalls` 影响是否需要继续处理工具相关工作。它不是待处理调用的计数器。
- `explicitContinuation` 表示仍有一项需要满足的显式继续要求。

---

# 5. 跟着一份实际数据走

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
  "content":[{"type":"text","text":"{\"dependencies\":{\"typescript\":\"5.8.3\"}}"}]
}
```

你需要分别验证调用名、关联 ID 和内容。只验证 `toolName === "read"` 无法排除同一任务中读过的另一份文件。只验证 ID 又无法保证实际内容来自正确的路径。

## 保存一次运行前后的快照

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
    T-->>L: R 含 5.8.3
    L->>L: 记录结果，完成第一轮
    L->>M: H U C R
    M-->>L: A 回答 5.8.3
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

## 一个必须单独验证的顺序

把 `finishTurn` 临时想成一名统计员。如果统计员读取上下文时工具结果还没有写入，它就无法判断本轮完成了哪些动作。官方测试把最后几个事件与回调依次记录，再断言工具结果消息先完成，随后执行 `finishTurn`，最后触发 `turn_end`。这也解释了为什么从 `turn_end` 回调修改刚刚那次决定可能为时已晚。

---

# 9. 动手实验

## 实验一：让答案依赖真实进入模型的输入

**难度** ★★☆☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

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

## 沿着 read-1 给实验一作批注

第一条 `fauxAssistantMessage` 提供指令，`fauxToolCall` 的第三个参数固定调用 ID。这样批改答案时无需猜测随机 ID。若你用第二条静态回答直接返回 `5.8.3`，所有这些工作都可能被一段预先写好的文字蒙混过去。

第二条响应选用回调形式。从 `ctx.messages` 里寻找 `toolResult`，依次检查角色、错误标记、关联 ID 和数据类型，再执行 `JSON.parse`。练习只有一次调用，所以只查找第一个结果就够了。若有旧的 `read` 结果，应该同时检查 `toolCallId`，避免把昨天读到的数据当作今天的结果。

工具的 `parameters` 只验证路径是字符串。函数里的 `assert.equal(args.path, "package.json")` 进一步约束了允许访问的样本。前者校验数据形状，后者执行本实验的访问规则。

最后看 `turns`。它在 `turn_end` 更新，每个数字表示该轮完成的工具结果数。若将两个读取调用放在同一条助手消息中，两轮可能记作 `[2, 0]`，这不会自动变成三轮。

## 实验一的三个破坏步骤

每次恢复到基线，再改变一个条件。先检查失败的断言对应哪一层。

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

## 实验二：让“复查一次”和自然请求合并

**难度** ★★★☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

用户希望每次首次回答后至少还有一次检查。如果第一轮已要求读取文件，自然产生的第二次请求可以完成检查。如果第一轮直接给出文字，就需要策略额外请求一次。用同一个 `finishTurn` 分别运行这两条路径。

新建 `06-continue.mts`，用 `node 06-continue.mts` 运行。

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

第一条路径的第二次请求末尾是一条助手消息。循环没有人为添加一条“继续”的用户消息。第二条路径自然地以 `toolResult` 结尾。两组请求次数都为 2。这里用“复查完成”的预设回答检验控制流，不代表模型具备判断第一份结论质量的能力。

**为什么不调用外层 `agent.continue()`？** 这条路径在当前 Run 中执行，由内层循环处理已有上下文。第 05 讲的 `agent.continue()` 是从空闲的 Agent 启动另一段执行，它有额外的历史尾项检查。相似的名字指向了不同的入口。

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

一条用户任务可以经过多次模型调用。决定下一次调用是否必要，需要同时检查工具结果、队列和显式策略。内核维护的当前上下文用来支持接下来的决策，本次新增列表用来报告这一段运行的产物。确认一条工具调用时，至少核对实际执行、历史配对与模型输入三份证据。

回到开头的评审。对这次“用户输入相同就去重”的提案，应要求补充包含一次工具调用的回归实验。只要去重后第二份输入无法获得 `read-1`，这项改动就破坏了任务本身。

还要区分三种同名或近似的“继续”。工具结果引发的是自然的下一轮。`finishTurn` 的 `continue` 在当前 Run 中表达一次追加请求。外部 `agent.continue()` 则从空闲状态启动另一段运行。三者的入口和前提不同。

---

# 15. 下一讲预告

现在用户同时要求版本号和编译目标。模型一次发出两项读取请求。若第二个读取更快，结果应该先显示，还是先写历史？第 07 讲会用一把可控的异步锁确定完成顺序，再对照历史顺序。

[继续学习第 07 讲](#lesson-07)

---

<a id="lesson-07"></a>

# 第 07 讲：工具的注册、验证与并发

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆
---

## 0. 本讲导读

一份依赖检查报告没有输出版本号，只显示了两次“读取完成”。排查时你在界面看到两张相同的卡片，日志里有两个 `read` 的结束事件，模型入口却只有一份配置文件。究竟是读错了、显示错了，还是两项结果互相覆盖了？

本讲把同名工具调用拆到最小。我们只注册一个 `read`，让模型一次提出两项请求。先让第二个读取更快，再将它改成缺少路径的非法请求。你将看到，同样的结束事件顺序可以对应完全不同的实际执行情况。

### 0.1 学习目标

- [ ] 区分工具声明、工具实现、模型调用、执行结果和结果消息。
- [ ] 设计参数约束并找出不属于 Schema 的检查。
- [ ] 从实际参数判断前置、执行与后置阶段发生了什么。
- [ ] 预测并发批次的准备顺序、结束顺序和结果消息顺序。
- [ ] 用独立实验验证拒绝、异常和正常执行的边界。
- [ ] 解释串行、原子性和整批提前中止的不同含义。

### 0.2 本讲学习路线

| 120 分钟 | 学习任务 | 可检查的产物 |
| --- | --- | --- |
| 15 分钟 | 两个文件和同名工具 | 调用 ID 配对表 |
| 20 分钟 | 注册、参数、策略 | 四组输入的检查结果 |
| 20 分钟 | 调度和生命周期 | 三列事件记录 |
| 25 分钟 | 沿五个位置读源码 | 从工具声明到工具消息的调用路径 |
| 40 分钟 | 并发与权限实验、复盘 | 两个可重复运行的测试 |

---

# 1. 读取两个文件，只需要一个工具

现在用户同时想知道 TypeScript 的声明版本和编译目标。模型可以在一条消息里产生两个调用，A 读取 `package.json`，B 读取 `tsconfig.json`。两个调用都叫 `read`，只按工具名查找结果会出现覆盖。调用 ID 才能把参数、进度和结果关联起来。

先把 [AgentTool 接口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L485-L519) 拆成两部分。

| 供谁使用 | 关键字段 | 以读取工具为例 |
| --- | --- | --- |
| 模型 | `name`、`description`、`parameters` | 工具名、用途与必填参数 `path` |
| 本地运行时 | `execute`、`executionMode`、`prepareArguments` | 具体函数、调度方式和兼容参数转换 |

把实现对象加入 `initialState.tools` 即可注册。运行期间可以重新给 `agent.state.tools` 赋值。[declareToolChanges](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L342-L388) 比较当前工具集与历史中声明的工具，必要时生成系统消息通知模型。调试时，将“当前工具列表”和“本次请求中模型能看到的声明”分别取证。历史里出现过某个工具，不保证后续每一轮它都还在。

## 1.1 从一个会丢数据的实现开始

下面是界面层的错误示例，故意只使用工具名作为键。

```typescript
const cards = new Map<string, string>()
cards.set("read", "B 完成，目标 ES2022")
cards.set("read", "A 完成，版本 5.8.3")
```

最后只有一张卡片。反过来，如果前端是按“谁先结束”填第一个空格，B 的编译目标就会显示在 A 的版本一栏。换成两项并排的数据，并且不再依靠完成顺序，问题才变得容易检查。

| 调用 ID | 工具 | 输入路径 | 文件里需要的字段 | 期望值 |
| --- | --- | --- | --- | --- |
| A | read | package.json | dependencies.typescript | 5.8.3 |
| B | read | tsconfig.json | compilerOptions.target | ES2022 |

在本次助手消息内用 ID 定位。若要收集多次运行的事件，再加上会话与运行标识，避免不同测试或上游服务重用 ID 时把记录混在一起。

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

## 用 TypeScript 读懂调用签名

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

## 3.1 为正常输入写一份最小返回值

```typescript
// 教学片段，省略函数与类型定义
return {
    content: [{ type: "text", text: "5.8.3" }],
    details: { file: "package.json", field: "dependencies.typescript" }
}
```

把版本只写进 `details`，在程序里看起来也能取到。但常规模型对话依赖 `content`，下一次请求可能缺少回答的必要数据。反过来，把所有调试信息都塞入 `content`，既浪费上下文，又可能包含用户无意提供的本地细节。先分别列出回答和界面所需字段，再决定返回结构。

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

## 钩子拿到的是哪一版参数与结果？

| 位置 | 可读取的关键字段 | 能改变的决策 |
| --- | --- | --- |
| `prepareArguments` | 旧参数格式 | 在校验之前把兼容输入转换为新形状 |
| `beforeToolCall` | `toolCall` 原始块、`args` 已验证参数、`assistantMessage`、`context` | 返回 `block` 与 `reason` 拦截调用 |
| `execute` | 已准备参数、调用 ID、取消信号、进度接口 | 实际执行操作，返回结果或抛错 |
| `afterToolCall` | 上述调用数据、`result`、`isError` | 返回需要覆盖的结果字段 |

对照 [钩子类型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/types.ts#L66-L132) 与 [结果合并代码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L862-L910)。若后置钩子返回了新的 `content`，原内容数组会被整份替换。如果没有一同返回 `structuredContent`，原来的结构化结果可能不再与文本匹配，因此会被删除。`details` 也按整个字段替换，不能指望它递归合并。

**实际问题**　工具已经写了文件，随后 `afterToolCall` 抛出异常，用户看到错误。应该自动重试写入吗？先查看实际文件和写入记录，判断操作是否生效。后处理失败无法证明之前的写入没有发生。更可靠的实践是让写入本身可以核验，并让附属的审计失败有独立恢复路径。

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
toolResult   A → {"dependencies":{"typescript":"5.8.3"}}
toolResult   B → {"compilerOptions":{"target":"ES2022"}}
```

接下来才轮到模型根据两份输入组织回答。运行时不知道项目的业务语义，不会自动把第一份声明解析成已安装版本。实验一只检查两份原文和调用配对，上一讲的办法可以用来进一步确认第二次请求。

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

---

# 8. 源码精读：沿 A 和 B 追踪工具批次

阅读时在页边留三栏，分别填写“执行函数何时开始”“事件发给谁”“历史何时写入”。以下来自 v1.12.0 的 `agent-loop.ts`，只截取相关分支。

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

# 9. 动手实验

## 实验一：让 B 确定地先完成

**难度** ★★☆☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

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

## 读懂实验中的同步设计

`Promise.withResolvers<void>()` 提供 `promise` 和可以从外部触发的 `resolve`、`reject`。A 等在 `gate.promise` 上。B 的完成事件进入回调时，先记录 B，再执行 `gate.resolve()`。这保证了 A 恢复之前，B 的完成标识已经落入 `finished`。即使电脑很忙，测试也不依赖“A 睡 80 毫秒、B 睡 10 毫秒”这种经验值。

超时仅用于在调度错误时尽快失败。若超时触发，工具 A 的等待会拒绝，产生错误结果，后面的断言将失败。`finally` 负责在正常路径清除计时器，避免一个已经完成的测试仍等待三秒才退出。

`history.map(r => r.toolCallId)` 核对顺序，`history.map(r => r.content[0])` 核对内容。只检查 ID 仍可能遗漏把 A 的数据装进 B 结果的错误。只检查两个内容都出现过，也可能遗漏映射颠倒。测试应同时覆盖这两个维度。

## 故障实验 · 事件不等于副作用

先恢复原并行示例、B 优先的断言和 A 等待 gate 的语句。把 B 的参数改成 `{}`，在 `execute` 入口记录实际进入的 ID。观察 B 的 `tool_execution_start`、`tool_execution_end` 和错误标志，并比较实际执行清单。实验原有的“全部成功”断言应当失败。思考为什么 B 仍然能够释放 gate。

<details>
<summary>参考答案与验收</summary>

开始事件在准备阶段前就发出。参数校验失败会生成带调用 ID 的错误结果和结束事件，因此 B 可以触发监听器，但 B 的函数体没有运行。结束事件包含 `isError`，实际运行过函数时还可观察 `durationMs`。确认真实写入时仍需检查文件或其他业务状态。

验收标准是用相同案例画出并行、串行、B 参数非法三种时间线，并为每条结果标注调用 ID 与内容。对照 [官方并行顺序测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L721-L814)。当一项操作写入文件、另一项依赖最新内容时，应将依赖安排成明确的先后步骤。

</details>


## 实验二：不经过模型，直接检验工具的执行边界

**难度** ★★★☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

准备一个可以观察到每一步的小工具。直接调用 [runToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L793-L822)，它执行单项准备、校验、钩子和实际操作，不产生主循环事件，也不会自动将结果写回消息列表。这个入口很适合验证某个限制到底有没有让函数停止。

新建 `07-policy.mts`，运行 `node 07-policy.mts`。

```ts
import assert from "node:assert/strict"
import { runToolCall, type AgentTool } from "@earendil-works/pi-agent-core"
import { obj, str } from "@earendil-works/pi-schema"
import { fauxAssistantMessage, fauxToolCall } from "@earendil-works/pi-ai"

const schema = obj({ path: str() })
const marks: string[] = []
const tool: AgentTool<typeof schema> = {
  name: "read", label: "依赖检查", description: "只读项目清单",
  parameters: schema,
  async execute(id, params) {
    marks.push("execute")
    return { content: [{ type: "text", text: "5.8.3" }], details: { id, path: params.path } }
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
console.log("缺参、拒绝、放行三条路径均符合预期")
```

第一条缺少 `path`，停在校验处。第二条结构合法，仍然被样本策略拒绝。第三条确实执行，随后钩子用“已核验版本”覆盖了具体版本。想让模型报告数值时，这个钩子就需要调整。尝试保留原始 `result.content`，改在 `details` 中添加状态，比较最终结果。

每次 `probe` 单独运行，故意复用同一个 ID 便于比较。若把三条调用放进同一模型响应，应分别使用不同 ID。这里的路径判断只验证内存样本名，既没有访问真实文件系统，也没有建立沙箱。

## 逐步检查实验二

1. 在 `probe({})` 返回前记录 `marks`。没有一条标记，说明它连 `before` 都没有进入。
2. 传入 `notes.txt` 后只见 `before`。这次结构合法，策略拦在执行之前。
3. 传入允许的路径，确认 `before>execute>after`。比较函数返回的原文和最后一项断言，你会发现具体数值消失了。
4. 将后置返回改为只提供 `details`。相应地把期望正文改为 `5.8.3`，复核策略没有改变用户所需的证据。

---

# 10. 工程设计思考

## 10.1 是否所有 read 都适合并发？

本讲的两个只读样本彼此独立。如果第一个读取会改变当前工作目录、依赖共享文件游标，或服务对每个用户有严格并发限制，就还需隔离共享状态或限制并发。先问“是否存在共同可变资源”，再决定默认模式。

## 10.2 通过参数校验就可以读磁盘吗？

一个合法的字符串也可能指向业务范围外的文件。本例用内存白名单避免真实文件访问。真正开放读取时还要落实访问边界、解析最终路径、控制资源使用及处理取消。验证必填字段不能推出调用已经获得授权。

## 10.3 为什么后置钩子修改内容时要考虑结构化结果？

界面展示旧数据、模型却收到新数据，会让排查变得困难。若修订了文本含义，应同步生成匹配的结构化内容，或删除失效字段。若仅增加耗时等辅助信息，可只覆盖 `details`，并显式保留原来需要的字段。

## 10.4 谁决定整批工具可以提前结束？

检查 [shouldTerminateToolBatch](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L690-L692)。只有非空批次中每一项都返回 `terminate: true`，批次才会要求停止自然的工具续轮。一项缺省就不满足。第 06 讲说明了为什么还要检查其他队列和收尾决定。

---

# 11. 本讲知识地图

```text
一条助手响应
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

A、B 同批，A 等待 B 的结束事件。B 参数缺失。请预测开始事件顺序、进入函数的 ID、结束事件顺序、结果消息顺序和成功标志。若改成串行但不移除等待会怎样？

<details>
<summary>点击查看参考答案</summary>

并行时开始 A、B，实际只有 A 进入函数，结束 B、A，历史为 A 成功、B 失败。B 在准备期间就触发了结束回调，A 启动时等待条件已经满足。串行时 A 等待尚未调度的 B，本例只能等 3 秒定时器调用 `gate.reject`，使 A 以错误收尾后再准备 B。这里只在等待前检查信号，`gate.promise` 没有订阅信号，等待期间调用 `agent.abort()` 无法直接唤醒 A。若需要立即中止，应让等待本身监听并处理取消信号。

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
| 2 | [declareToolChanges](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L342-L383) | 找到工具声明的差异计算 |
| 3 | [executeToolCalls](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L518-L533) | 判断串行模式的作用范围 |
| 4 | [并行执行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L592-L660) | 找出启动任务与写入消息的位置 |
| 5 | [validateToolArguments](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/validation.ts#L45-L69) | 识别执行参数与原始输入的区别 |
| 6 | [prepareToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L708-L779) | 区分直接返回与准备完成 |
| 7 | [runToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L793-L822) | 阅读独立实验入口 |
| 8 | [执行与后置处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L824-L913) | 核对进度等待与结果字段覆盖 |
| 9 | [事件和消息](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L922-L952) | 检查 ID、耗时、错误如何传递 |
| 10 | [官方并发测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L721-L814) | 比较结束和结果消息顺序 |

---

# 14. 本讲总结

回到开头的两张 `read` 卡片。先检查调用块里的 ID，确认模型确实给了两个不同路径。再看准备记录与函数入口，确认两项都进入执行。最后按 ID 对照结果正文与下一次模型输入。只要找出第一处与预期不符的记录，就能把问题缩小到对应环节。

请分别画一条“合法但被拒绝”和一条“允许且执行成功”的轨迹。在轨迹上标出以下四个事实。

- 工具名决定查找哪个实现，调用 ID 区分这一次操作。
- 结构正确和获得授权需要分别核实。
- 并行批次可以先结束 B，再按 A、B 发出结果消息。
- 错误结果、真实副作用和下一次请求看到的内容分别需要证据。

---

# 15. 下一讲预告

报告正在生成，用户先发来“完成后补一份升级清单”，随后又要求“现在只写一行”。哪条应先进入下一次请求？如果用户按下停止，B 还会执行吗？下一讲保持同样的工具场景，用两条队列和一个可控的写入点来验证答案。

[继续学习第 08 讲](#lesson-08)

---

<a id="lesson-08"></a>

# 第 08 讲：Steering、Follow-up 与中断

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第三阶段 · 让模型、工具和用户输入协同工作  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆
---

## 0. 本讲导读

助手正在生成项目依赖报告。你先追加一句“写完再给我升级清单”，随即发现报告太长，又发来“当前这份只写一行”。最后看到状态变成“正在保存”，于是按下停止。

如果你正在写这个界面，会遇到三个不同的问题。

1. 先发的升级清单和后发的格式要求，谁应该先到达模型？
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
| 25 分钟 | 源码精读 | 五个可定位的调度分支 |
| 40 分钟 | 消息、取消实验与工程复盘 | 两个可运行脚本和恢复规则 |

---

# 1. 三句话对应三种操作

假设助手正在读两份文件。先判断哪句话需要立即制止副作用，哪句话只影响下一次回答。

| 用户说 | 应用可调用的裸 Agent 接口 | 实际语义 |
| --- | --- | --- |
| “把报告改成一行。” | `steer(message)` | 放入调整方向的队列，等下一次允许取消息时注入 |
| “完成后再补一份升级清单。” | `followUp(message)` | 在当前工作本可停止的时点取出后续任务 |
| “停下来。” | `abort()` | 将当前运行的取消信号置为已取消，处理者需要配合 |

Steering 无法撤回已经提交给模型的输入，也不保证跳过当前批次中尚未结束的调用。若业务要求写入前必须获得确认，应在执行边界实施检查，不能把用户可能来得及发送调整消息当成授权机制。

---

# 2. 为什么一条先进先出的队列不够用

假设程序收到三次键盘输入，第一次是“整理依赖报告”，第二次是“整理完以后列升级计划”，第三次是“报告只写一行”。如果把三句话按时间顺序排成一条队列，最先能影响报告格式的第三句话反而要等升级计划开始后才处理。

Pi 让应用在提交时明确选择两种意图。Steering 改变接下来要做的事。Follow-up 提出后续任务。消息的优先关系来自运行时在何处取队列，与模型有没有正确理解自然语言是两个问题。

## 2.1 把同一条文字放进两个不同入口

试着把“只写一行”作为 `followUp`。当前任务仍然可能完成一份多段报告，然后下一次请求才收到“只写一行”。用户看到的就是报告写完之后又被重写了一次。

再把“补一份升级清单”作为 `steer`。它可能和刚读回来的项目依赖一起进入下一次请求，改变原任务的范围。若用户希望先拿到当前报告，界面就应该提供可区分的提交方式，并说明内容现在是等待处理还是已进入请求。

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
    M-->>L: 5.8.3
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

结果消息携带版本 `5.8.3`。普通轮次的 `finishTurn` 未要求立即结束，于是轮末取得修正。下一次请求可以同时消费工具结果和“只写一行”，无需额外为修正再单独请求一次。

## 6.4 第四步：模型返回简短报告

```text
请求二的消息片段
user          查版本
assistant     read(...)
toolResult    5.8.3
user          只写一行

响应二         5.8.3
```

这次没有新调用，也没有新修正。内层循环此时本可停止，外层才检查 F。即使 F 的提交时间更早，普通轮末也不会优先取它。

## 6.5 第五步：处理 follow-up，结束此次 Run

第三次请求在原有历史之后增加了 `assistant("5.8.3")` 和 `user("补清单")`。模型返回清单。两条队列为空且没有显式继续，底层运行结束。在本例中，总数是一个 Run、三个 Turn、一次读取、三个用户输入。

---

# 7. 从事件定位消息抵达的时间

## 7.1 先标出四个消息到达窗口

| 消息到达时间 | 当前请求已构造吗？ | 典型处理方式 |
| --- | --- | --- |
| 入口第一次取队列之前 | 尚未构造 | 可进入本轮 |
| 下一轮准备耗时较长，第一次未取到 steering | 仍在准备 | 准备结束后有一次补取机会 |
| `prepareRequest` 进行期间 | 本轮消息列表已经选定 | 不在该钩子之后再轮询，等后续检查点 |
| 工具批次执行期间 | 已获得当前响应 | 等该批次完成再调整下一步 |

打开 [不在 prepareRequest 后再次轮询的测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1581-L1625)，给每次 `getSteeringMessages` 调用编号。再比较 [prepareNextTurn 期间的消息测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L1703)。两个名字很接近，发生的时间点却不同。前者准备即将发出的请求，后者准备下一轮可能需要的上下文快照。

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

---

# 8. 源码精读：输入和停止信号在哪里被处理？

把第 6 节的 S 和 F 保留在纸上。下面用五个实际代码位置解释，为什么它们会影响不同请求，以及为什么停止操作需要另一条路径。各片段摘自 v1.12.0，保留了前后判断的关键部分。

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

# 9. 动手实验

## 实验一：精确定位队列生效的请求

**难度** ★★☆☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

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

## 检查测试究竟测量了什么

`seen` 在模型请求的入口记录所有用户消息。对每个 `item`，先检查角色，再处理字符串和内容块数组两种形式。如果只接受字符串，用户最初调用 `agent.prompt("查版本")` 时形成的文本块就可能被漏掉。

第二次请求的用户消息序列仍然从“查版本”开始，这是累积的历史快照。它不能说明用户又问了一次。要查看新加入的内容，应该比较前一份与当前这一份快照，前提是没有压缩、历史重建或分支切换。

最后的 `hasQueuedMessages()` 只能说明没有还在等待的输入，不能保证模型曾经见到每条消息。因此断言应分开检查“队列已空”和“提供了哪些输入”，防止实现错误地清空消息后，测试依然通过。

## 变体实验 · 批量消费与逐条消费

复制 `08-queue.mts`，只改订阅器中的两次调用，先保持默认队列配置。

```ts
agent.steer(user("补清单"))
agent.steer(user("只写一行"))
```

然后在 `new Agent({ ... })` 的顶层选项中显式设置 `steeringMode: "one-at-a-time"` 或 `steeringMode: "all"`。调整断言时，保留模型的三份回答脚本。

| 变体 | 第 1 次请求新增 | 第 2 次请求新增 | 第 3 次请求新增 | 剩余脚本 |
| --- | --- | --- | --- | ---: |
| 原始的两条不同队列 | 查版本 | 只写一行 | 补清单 | 0 |
| 两条 steering，逐条消费 | 查版本 | 补清单 | 只写一行 | 0 |
| 两条 steering，全部消费 | 查版本 | 补清单、只写一行 | 无此请求 | 1 |

在全取模式中，替换原来的 `seen` 断言为：

```ts
assert.deepEqual(seen, [
  ["查版本"],
  ["查版本", "补清单", "只写一行"]
])
assert.equal(f.state.callCount, 2)
assert.equal(f.getPendingResponseCount(), 1)
```

如果你在这里看到第二次回复仍然只有“5.8.3”，应该先检查测试后端。模拟器只按预置次序返回内容，并不阅读两条指令来重新组织答案。当前实验能验证消息调度，无法评价回答质量。

**额外问题**　在工具开始回调的两次入队之后连续调用两次 `agent.peekQueuedMessages()`。如果得到相同内容，是否说明消息重复入队？回到 `PendingMessageQueue.peek` 和 `drain` 的源代码找答案。

## 实验二：取消一项尚未提交的写入

**难度** ★★★☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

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

## 沿着取消信号逐步读代码

**第一步，启动但暂不等待完成。** `const running = agent.prompt(...)` 留下本次运行的 Promise。若此处直接 `await` 到结束，控制流程直到操作完成才会执行 `abort`。

**第二步，建立确定的时间点。** `ready.resolve()` 在 `execute` 内部发出信号，说明工具已经进入函数体。`Promise.race` 让另一条路径在任务提前结束时抛错，避免测试永远等一条不可能到来的通知。

**第三步，向下传递。** Agent 在每次运行开始时创建新的控制器。`agent.abort()` 发出信号，`sleep(..., { signal })` 可以提前终止等待。若使用一个完全忽略信号的第三方任务，外部调用取消并不能强制结束它。工具实现需要主动把信号传给支持取消的 API。

**第四步，检查提交边界。** 写入前的 `throwIfAborted()` 避免已取消的任务继续提交。本例故意让写入只是一次同步自增。真实网络请求从发送到确认之间仍存在不确定区间，本地检查不能让远端写入自动具备原子性。

**第五步，验证下一次运行。** 除了计数器为零，还要检查当前 Run 已清理、未完成 ID 集合为空、对应调用产生错误结果、下一次 `prompt` 能正常完成。这四个观察分别对应运行状态、工具状态、历史完整性和对象复用。

## 故障分析：不同取消时点，恢复方式有什么不同？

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

串行测试让第一项实际执行，后续两项获得取消错误。并行测试在准备期间收到取消，尚未开始的三项都获得取消结果。第一次信号检查负责排除已经取消的任务，第二次负责排除在异步等待钩子期间刚被取消的任务。对照 ID 可以看出，未执行的项仍有结果可用于维护历史完整性。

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

## 12.4 开放思考题

用户停止了一次保存操作。代理记录显示 `aborted`，远端没有返回确认。怎样设计恢复界面，避免操作被重复提交？

<details>
<summary>点击查看参考思路</summary>

把当前运行终止和写入结果分别展示。标记写入“待核验”，用目标状态、服务端操作编号或幂等记录确认是否成功。未提交时可以重新发起，已提交时报告原结果并按需提供撤销机制，无法确认时保留未知状态，避免自动重试。已声明的调用要保留配对结果，不能删除一半历史来隐藏失败。

</details>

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

---

# 14. 本讲总结

**第一，消息的到达顺序和被选中的顺序可能不同。** 调整当前任务和追加后续任务分属两条队列。同队列还要考虑逐条或批量选择。

**第二，输入只在明确的位置进入循环。** 观察用户事件、模型输入和最终文字，三者分别说明界面、运行时和模型做了什么。

**第三，发出取消信号和工具真正停止之间有一段过程。** 运行时会在准备和执行路径传递信号，工具还需要配合可取消的等待操作和提交前检查。

**第四，取消不保证恢复外部状态。** 已经发生的写入需要核验，未知的结果应当保留为未知。未消费的消息要按用户意图单独处理。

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

# 15. 下一讲预告

下一阶段会把视角从内存中的 Agent 扩大到完整应用。重新启动进程后，哪些记录应当恢复？哪些工具需要重新装配？应当用什么信息构造下一次模型请求？

---

[上一节 · 第 04 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-04) · [总览](README.md) · [下一节 · 第 09 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-09)
