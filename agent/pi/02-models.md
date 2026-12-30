# 第二阶段 · 模型如何接入 Pi

给同一个 Agent 换模型后，它还会请求 `read` 吗？这里其实有两个问题。模型有没有选择这个工具，取决于输入和模型。选择之后，运行时能否正确拿到工具名、参数和调用 ID，则有一套可以重复验证的工程机制。本阶段先把后一个问题做成测试。

- [第 03 讲 · 多模型统一抽象](#lesson-03) 从请求出发，切换两个 Provider。
- [第 04 讲 · 流式响应与事件驱动](#lesson-04) 从响应返回，复原工具调用并识别中断。

### 实验准备

第 03 至 08 讲使用 Pi **v1.12.0** 的公开 TypeScript 接口。准备 Node.js 22.19 或更高版本，在新的练习目录安装一次。下文的 `.mts` 文件都放在这个目录，用 `node 文件名.mts` 直接运行。Node 在这里擦除类型，不负责类型检查。

```bash
mkdir model-lab
cd model-lab
npm init -y
npm install --ignore-scripts --save-exact @earendil-works/pi-ai@1.12.0 @earendil-works/pi-agent-core@1.12.0 @earendil-works/pi-schema@1.12.0
```

首次安装需要网络。实验使用 Pi 自带的 [Faux Provider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/README.md#faux-provider-for-tests)，安装后可以离线运行，无需 API Key。它会按请求开始的顺序消费预设响应，你还能用回调查看它实际收到的上下文。这样就可以分别控制模型行为和运行时行为。例子中的文件内容均为内存样本。

<a id="lesson-03"></a>

## 第 03 讲 · 多模型统一抽象

**目标**　能画出一次请求从模型选择到协议适配的路径，能从失败现象定位哪一层需要修正。

**120 分钟**　案例推演 15 分钟，理解接口 25 分钟，源码精读 30 分钟，实验 35 分钟，复盘 15 分钟。

### 1. 先给模型一个它能直接回答的问题

用户问“这个项目声明的 TypeScript 版本是什么？”这次我们先将 `{"dependencies":{"typescript":"5.8.3"}}` 直接放在输入里。模型暂时不用访问文件。这样换了服务商后，即使请求失败，也可以先排除文件读取问题。

假设两个服务都提供名叫 `reader` 的模型。一个接受独立的系统指令字段，另一个把指令作为消息序列的一部分。如果调用方只传字符串 `reader`，它既没有指明向谁发请求，也没有说明如何编码消息。

先拆开四个概念。

| 名称 | 在 Pi 中看哪里 | 回答的问题 |
| --- | --- | --- |
| Models | `createModels()` 返回的集合 | 本应用当前配置了哪些服务？ |
| Provider | `model.provider` 对应的注册对象 | 谁提供模型目录、认证和请求入口？ |
| Model | `id`、`input`、`contextWindow`、`maxTokens` 等 | 这次使用哪个模型，它声明哪些能力和限制？ |
| API | `model.api` 以及 Provider 的实现表 | 使用哪种请求与响应协议？ |

同一个协议可以被多个服务采用。同一个服务也可以按模型分配不同的协议。切换服务时，即便输入文本完全相同，图片支持、工具参数约束、上下文窗口和停止原因都值得重新检查。

### 2. 请求在边界上发生什么变化

```mermaid
flowchart LR
    A["模型对象和 Context"] --> B["Models.streamSimple"]
    B --> C["normalizeContext"]
    C --> D["按 provider 查找并准备认证"]
    D --> E["Provider.streamSimple"]
    E --> F["协议实现"]
    F --> G["统一的响应事件"]
```

试着把下面三种信息分别交给正确的层。

- “请只报告依赖声明”是系统指令。
- “读取版本”是当前用户问题。
- “用哪一家服务、请求凭据从哪里来”属于调用配置。

混在一起会带来两个问题。第一，认证信息可能意外进入对话历史。第二，切换模型时业务层不得不理解具体服务协议。Pi 让调用者先构建 `Context`，其公开输入支持 `messages` 以及可选的 `systemPrompt`、`tools`。进入 Provider 前，`normalizeContext` 把便利字段统一进消息序列，生成 `TranscriptContext`。协议实现再按服务要求组织请求。

这一步很像编译器处理源程序。对外可以提供多种写法，越靠近后端，内部表示越需要一致。尤其在对话中途增减工具时，后续系统消息也能表达变化。调试“工具怎么不见了”时，先看送给 Provider 的消息序列。

### 3. 源码精读

**第一站，找到模型的身份。** 打开 [BaseModel 与 Model](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L879-L925)。圈出 `id`、`provider` 和 `api`。再看 [getModel](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L526)，解释为什么模型查询接受两个字符串。如果返回 `undefined`，调用方应当在这里处理，不要等到请求阶段才访问空值的属性。

**第二站，区分目录和协议。** 在 [createProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1140-L1198) 寻找 `single`、`byApi` 和 `apiFor`。传入单个聊天实现时，该实现服务于这个 Provider 的聊天模型。传入多项实现映射时，才按 `model.api` 分发。如果只是为兼容协议增加一个服务地址，通常可以复用实现。若传输格式不同，则需要新增编码和解码逻辑。

**第三站，理解两个入口。** 把 [streamSimple 与 completeSimple](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1016) 并排读一遍。前者返回可迭代事件流，后者返回同类流的 `result()`。只要最终结果时，用后者更直接。已经拿到流时，直接在原流上取 `result()`，再次调用 `completeSimple` 会发起另一条请求。顺着 [normalizeContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L30) 检查系统指令如何进入消息。

### 4. 实验 · 两个同名模型如何区分

新建 `03-routing.mts`。先预测最后两次调用分别会让哪一个服务的计数器加一。

```ts
import assert from "node:assert/strict"
import {
  createModels, fauxProvider, fauxAssistantMessage, type Context
} from "@earendil-works/pi-ai"

const models = createModels()
function register(provider: string) {
  const f = fauxProvider({ provider, models: [{ id: "reader" }] })
  models.setProvider(f.provider)
  f.setResponses([ctx => {
    const roles = ctx.messages.map(m => m.role)
    return fauxAssistantMessage(provider + " " + roles.join(">"))
  }])
  return f
}

const a = register("lab-a")
const b = register("lab-b")
const input: Context = {
  systemPrompt: "只报告声明值。",
  messages: [{
    role: "user", timestamp: Date.now(),
    content: '请看 {"dependencies":{"typescript":"5.8.3"}}'
  }]
}

async function ask(provider: string) {
  const model = models.getModel(provider, "reader")
  assert.ok(model, "未找到目标模型 " + provider)
  const result = await models.completeSimple(model, input)
  assert.equal(result.stopReason, "stop", result.errorMessage)
  const block = result.content[0]
  assert.ok(block?.type === "text")
  return block.text
}

assert.equal(await ask("lab-b"), "lab-b system>user")
assert.equal(await ask("lab-a"), "lab-a system>user")
assert.deepEqual([a.state.callCount, b.state.callCount], [1, 1])
await assert.rejects(ask("typo"), /未找到目标模型/)
console.log("两条路由正确，Provider 均收到 system 和 user")
```

运行 `node 03-routing.mts`。这里故意让模拟服务回显角色序列，以便观察输入形状。输出中的 `system` 来自便利字段 `systemPrompt`，你没有在 `messages` 数组中手写它。

**破坏实验**　把第二个 `ask("lab-a")` 换成 `ask("lab-b")`，保留所有断言。先判断是服务 A 的计数异常，还是服务 B 的预设队列耗尽先暴露问题。再把查询中的 `reader` 改成 `writer`，对照错误位置。

<details>
<summary>实验复盘与验收</summary>

第二次请求服务 B 时，其唯一的响应已被消费，先触发 `stopReason` 检查。把模型名改错则会在 `getModel` 返回后被 `assert.ok` 拦住，根本不用发请求。前者是测试数据准备问题，后者是目录查询问题。两者都没有调用真实模型。

判断是否学会本讲，可以尝试添加第三个服务 C。要求查询与断言仍然通过，`ask` 函数内部没有任何按厂商名称分支的判断。把结果换成固定字符串 `5.8.3` 后，再解释为什么这个测试还不能证明服务会分析依赖文件。

</details>

### 5. 工程练习与小结

如果要接入自有聊天服务，先画三列清单。第一列记录模型目录、端点和认证来源，第二列确定能否复用已有 API 实现，第三列列出需要通过的契约测试，包括文本、工具调用、取消、错误和用量。对照 [官方自定义 Provider 指南](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/README.md#custom-providers) 检查遗漏。旧文章中的全局注册接口另见 [兼容入口说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/README.md#migrating-from-the-old-global-api)。

到这里，你已经能确定请求交给了谁。下一个问题是，回复到达一半时，屏幕上的内容和运行时可以信任的数据有什么区别？

<a id="lesson-04"></a>

## 第 04 讲 · 流式响应与事件驱动

**目标**　能区分模型事件和工具事件，会消费异步事件流，能识别参数截断、请求错误与主动取消。

**120 分钟**　观察碎片 10 分钟，状态机 25 分钟，源码精读 25 分钟，编程实验 40 分钟，故障注入 20 分钟。

### 1. 收到一个右花括号时，能执行工具了吗？

想象界面正在显示模型生成的 `read` 调用。参数陆续到达，前三段分别是：

```text
{"pa
th":"pack
age.json"}
```

第一段无法通过 JSON 解析。第三段拼完后虽然语法完整，模型响应仍有可能因输出长度限制或连接错误结束。同一次助手响应还可能产生第二个调用。把每一段能解析的内容都交给工具会带来参数不全和重复执行的风险。

因此要把三件事分开处理。

| 层次 | 输入 | 用途 |
| --- | --- | --- |
| 实时预览 | `text_delta`、`toolcall_delta` | 让用户看见增长中的内容 |
| 完整内容块 | `text_end`、`toolcall_end` | 用协议适配器给出的完整块校正界面 |
| 响应终态 | `done` 或 `error` | 交给运行时判断是否继续、是否允许处理调用 |

工具执行还要经过运行时的参数验证和策略检查。即使拿到了 `toolcall_end`，也没有任何证据说明文件已被打开。

### 2. 两层状态机

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Streaming: start
    Waiting --> Failed: error
    Streaming --> Streaming: 内容块事件
    Streaming --> Finished: done
    Streaming --> Failed: error
    Finished --> [*]
    Failed --> [*]
```

外层是模型请求。准备失败时可以直接收到 `error`，无需等待 `start`。内层是内容块。一个响应可以先有一段文字，再有两个工具调用。使用 `contentIndex` 定位当前响应中的块，使用调用 `id` 在后续消息中关联工具结果。两个索引不能互换。

[事件类型定义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L843-L877) 中，`partial` 表示正在变化的响应对象。它可能被后续更新复用。若把同一对象引用反复存入日志，回头查看时可能所有记录都像最终状态。排查问题时保存事件名、索引、增量长度与当时的必要字段，避免记录完整文件内容。

### 3. 源码精读 · 为什么同一个流可以有两种消费方式

打开 [EventStream](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L25-L113)，先找三个动作。

1. **生产者执行 `push`**。如果已有等待的消费者，直接交付。否则把事件放进队列。
2. **消费者执行 `for await`**。先消耗已排队事件，还没有事件且流未结束时等待下一项。
3. **读取 `result()`**。终态触发最终结果的 Promise。读取结果不需要再次提交请求。

这里的队列由消费者共享。不要假设两个遍历同一流的循环都会收到完整事件序列。若界面和统计模块都需要事件，使用一个循环消费，再将必要信息分别交给两个模块。

接着看 [Faux Provider 的分片实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L360-L459)。定位文本、工具调用和最终消息如何产生。最后读 [Agent Core 的消费端](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L424-L486)，找到 `message_update`。这解释了为什么直接使用模型库时收到 `text_delta`，而订阅上层 Agent 时通常在 `message_update` 内看到该增量。

### 4. 实验 · 一次请求，两种视角

新建 `04-stream.mts`。这次故意将工具调用放在文本之后，避免把第一个块误当成唯一结果。

```ts
import assert from "node:assert/strict"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxText, fauxToolCall
} from "@earendil-works/pi-ai"

const models = createModels()
const f = fauxProvider()
models.setProvider(f.provider)
f.setResponses([fauxAssistantMessage([
  fauxText("先查依赖声明。"),
  fauxToolCall("read", { path: "package.json" }, { id: "read-1" })
], { stopReason: "toolUse" })])

const request = () => models.streamSimple(f.getModel(), {
  messages: [{ role: "user", content: "查版本", timestamp: Date.now() }]
})
const stream = request()
const previews = new Map<number, string>()
const events: string[] = []
for await (const e of stream) {
  events.push(e.type)
  if (e.type === "text_delta" || e.type === "toolcall_delta") {
    const old = previews.get(e.contentIndex) ?? ""
    previews.set(e.contentIndex, old + e.delta)
  }
  if (e.type === "text_end") previews.set(e.contentIndex, e.content)
  if (e.type === "toolcall_end") {
    console.log("完整调用块", e.contentIndex, e.toolCall.name)
  }
}
const result = await stream.result()
assert.equal(f.state.callCount, 1)
assert.equal(events.at(-1), "done")
assert.equal(result.stopReason, "toolUse")
assert.equal(previews.get(0), "先查依赖声明。")
const call = result.content[1]
assert.ok(call?.type === "toolCall")
assert.equal(call.id, "read-1")
assert.deepEqual(call.arguments, { path: "package.json" })
console.log(events.join(" "))

// 故意再次请求，模拟队列已空的失败路径。
const failed = request()
const failureEvents: string[] = []
for await (const e of failed) failureEvents.push(e.type)
assert.equal(failureEvents.at(-1), "error")
assert.equal((await failed.result()).stopReason, "error")
console.log("已捕捉第二次请求的错误终态")
```

运行 `node 04-stream.mts`。你应该看到索引 1 的 `read` 块、第一条请求的事件序列和第二条请求的错误提示。不要断言某个字符串一定被切成几个增量块，分片大小属于实现细节。模拟器允许直接预设调用，本例没有注册工具，也没有读磁盘。

### 5. 故障注入与用量核对

每次只注入一种故障。先记录原有断言怎样失败，再用表中的预期替换与故障直接冲突的正常路径断言。下一次实验前恢复原样。

| 做一次改变 | 先预测再核对 |
| --- | --- |
| 去掉 `fauxText(...)` | `read` 会移到哪个索引？如何改成按 `type`、`id` 查找？ |
| 把 `stopReason` 改成 `length` | 即使事件流以 `done` 结束，为什么仍不能执行工具？ |
| 在流创建前取消 `AbortController` 并把 `signal` 传入 `streamSimple` | 观察 `error` 事件与最终消息的 `stopReason` 是否相同 |
| 打印第一次结果的 `result.usage` | 哪些是 token 数，哪些是费用？能否据此预估真实账单？ |

<details>
<summary>参考答案与验收</summary>

去掉文本后可以用 `result.content.find(b => b.type === "toolCall" && b.id === "read-1")` 定位调用。`length` 表示输出被截断，Pi 的运行时会为这一条响应里的工具调用构造失败结果，详见 [官方回归测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/test/agent-loop.test.ts#L509-L580)。

取消通过模型流的 `error` 终态表达，最终消息可以带 `stopReason: "aborted"`。事件类型描述流如何结束，停止原因描述为何结束。接入真实服务还应处理创建流时的同步错误，详见 [错误语义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/README.md#error-handling)。

观察 [Usage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L485-L514) 的 `input`、`output`、`cacheRead`、`cacheWrite`、`totalTokens` 与 `cost`。`reasoning` 是输出的子集，不能再叠加一次。Faux Provider 使用估算值，不能据此预测真实账单。若每次 UI 刷新都累加同一份累计用量，结果也会偏大。按每次请求的最终用量记一次，再按任务汇总。

</details>

### 6. 阶段验收与下一步

提交两份证据。一份是路由测试，证明同名模型能命中正确服务。另一份是成功与失败两条事件轨迹，标出第一个可见文本、完整调用块、响应终态、调用 ID 和请求次数。用一句话解释为什么 `toolUse` 结束的响应仍然没有读取文件。

下一阶段接入 `Agent`。追踪同样的 `read-1`，观察它如何从模型的意图变成一次真正执行的函数调用，再进入下一次请求。

---

[上一节 · 第 02 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/01-architecture.md#lesson-02) · [总览](README.md) · [下一节 · 第 05 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-05)
