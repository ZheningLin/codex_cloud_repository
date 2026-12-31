# 第二阶段 · 模型如何接入 Pi

给同一个 Agent 换模型后，它还会请求 `read` 吗？这里其实有两个问题。模型有没有选择这个工具，取决于输入和模型。选择之后，运行时能否正确拿到工具名、参数和调用 ID，则有一套可以重复验证的工程机制。本阶段先把后一个问题做成测试。

- [第 03 讲 · 多模型统一抽象](#lesson-03) 从请求出发，切换两个 Provider。
- [第 04 讲 · 流式响应与事件驱动](#lesson-04) 从响应返回，复原工具调用并识别中断。

**实验准备**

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

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第二阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★☆☆ · 120 分钟

### 0. 本讲导读

项目检查助手昨天运行正常。今天你加了一个便宜的模型，两个选项都叫 `reader`。测试环境仍能回答“TypeScript 版本是 5.8.3”，但调用费用全记到了旧服务上。到底是切换按钮没生效、模型选错了，还是两家服务恰好得出相同答案？

这一讲从一次看似正确的回答开始。我们要在三个位置留下证据，分别证明**选中了谁、送出了什么、由谁实际接收**。

#### 学习目标

- [ ] 不依靠模型显示名，定位一个特定服务的聊天模型。
- [ ] 手工把包含系统指令和工具的输入转成 Provider 收到的消息。
- [ ] 指认两个不同协议中配对的工具调用和结果。
- [ ] 装配一层自己的网关，验证请求的实际去向。
- [ ] 区分目录未命中、服务移除、协议错误和模型调用失败。

| 120 分钟 | 课堂任务 | 产物 |
| --- | --- | --- |
| 15 分钟 | 重现同名问题 | 候选目录 |
| 25 分钟 | 设计调用边界，转换一份工具记录 | 数据对照表 |
| 25 分钟 | 沿请求路径读源码 | 5 个定位点 |
| 40 分钟 | 路由实验与网关实验 | 2 个能独立运行的脚本 |
| 15 分钟 | 反例与验收 | 一份接入检查表 |

### 1. 同一个问题为什么能得到一个“正确的错误答案”

先把依赖声明放进用户问题，去掉文件权限和工具执行带来的变量。

```text
请阅读 {"dependencies":{"typescript":"5.8.3"}}，只报告声明的版本。
```

假如两家服务都回答 `5.8.3`，只验证这个字符串的测试永远发现不了路由错误。更糟的是，如果文档只能交给指定服务，输出完全正确也可能意味着请求发错了地方。

你会怎样改测试？先给每家服务各发一份带区别的响应脚本，再在服务端记一次命中。即使调用方把按钮文字渲染对了，实际收到请求的服务仍要单独验证。后面两个实验都遵循这个思路。

### 2. 先把四个名字分开

在 `pi-ai` 中，应用持有一个 `Models` 集合。你向它注册服务，再找到模型对象，最后带着对象和上下文调用模型。这四个名字对应不同的职责。

| 概念 | 入口 | 回答的问题 |
| --- | --- | --- |
| Models | `createModels()` 返回的集合 | 本应用当前配置了哪些服务？ |
| Provider | `model.provider` 对应的注册对象 | 谁提供模型目录、认证和请求入口？ |
| Model | `id`、`input`、`contextWindow`、`maxTokens` 等 | 这次使用哪个模型，它声明哪些能力和限制？ |
| API | `model.api` 以及 Provider 的实现表 | 使用哪种请求与响应协议？ |

同一个协议可以被多个服务采用。同一个服务也可以按模型分配不同的协议。切换服务时，即便输入文本完全相同，图片支持、工具参数约束、上下文窗口和停止原因都值得重新检查。

用一个具体的反例来检查理解。`lab-b` 的两种模型可以使用两套协议，`lab-a` 和 `lab-b` 又可能共同采用同一种协议。因此规则“看服务名就能推断 API”并不可靠。

#### 一份带歧义的目录

用三张便签代表本地模型目录。下面只写与选择有关的字段，模型和网关名称都是教学假设。

| provider | id | api | 可接收输入 |
| --- | --- | --- | --- |
| lab-a | reader | openai-responses | 文本、图片 |
| lab-b | reader | anthropic-messages | 文本 |
| lab-b | reader-plus | openai-responses | 文本、图片 |

先看左两列。应用指定 `lab-b/reader`，集合就能定位第二行。再看第三列。这个模型要走 `anthropic-messages` 协议，不能套用第三行的请求格式。最后看第四列。如果用户贴了一张含版本号的截图，第二行声明的输入类型不包含图片。即使网关能够成功认证，本次选择仍有问题。

假设你负责做一个“模型切换”按钮。你需要同时显示服务名与模型名，保存时也应保留这两个字段。只保存 `reader`，应用重启后按目录顺序寻找第一个匹配项，就有可能将项目文件交给错误的服务。目录功能还要处理模型下线和权限变化。上一次成功解析的名字不能代替本次检查。

#### 从需求做反向选择

假设产品要求“使用 lab-b，读取截图中的声明值”。先按业务授权缩小到 lab-b，再按输入能力排除纯文本模型，最后才比较剩余候选。若没有能处理图片的选项，向用户说明缺失能力。直接丢掉图片后再让模型猜版本，会把一次明确的输入错误变成一次难排查的质量问题。

### 3. 为什么模型层要保存统一的中间表示

上一讲的小程序把业务逻辑与模型回答分开了。现在再做一次拆分。设想程序里有三种应用入口和两种服务协议。如果每个入口都自己转换工具调用，那么一种参数格式发生变化时，需要逐个检查三个入口。统一中间表示以后，各入口提交相同的工具块，协议适配器集中处理特殊格式。

上一阶段，模型发出了一个请求。

```json
{"type":"toolCall","id":"call_001","name":"read","arguments":{"path":"package.json"}}
```

现在要把这一轮历史带给下一次模型请求。以下只保留对比所需的字段，省略模型名、消息外壳、ID 归一化及其他元数据。实际请求由适配器组装。

**Responses API 中的两项输入**

```json
[
  {"type":"function_call","call_id":"call_001","name":"read","arguments":"{\"path\":\"package.json\"}"},
  {"type":"function_call_output","call_id":"call_001","output":"5.8.3"}
]
```

**Anthropic Messages 中的两条消息**

```json
[
  {"role":"assistant","content":[{"type":"tool_use","id":"call_001","name":"read","input":{"path":"package.json"}}]},
  {"role":"user","content":[{"type":"tool_result","tool_use_id":"call_001","content":"5.8.3"}]}
]
```

请逐行圈出相同的调用 ID，再标出三个变化。

1. 一个协议用 `function_call`，另一个用 `tool_use`。
2. 前者的参数可以是序列化的 JSON 字符串，后者的 `input` 是对象。把字符串再序列化一次，会让对象变成字符串的字符串。
3. 后者把工具返回块放在用户角色的消息中。如果按角色粗略统计“人类发送了几条消息”，你可能把工具输出也算进去。

在 [Responses 历史编码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L420-L478) 和 [Anthropic 工具结果编码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L1525-L1574) 中找对应字段。两个协议的共同约束是调用与结果必须可配对。统一表示隔离了字段差异，保留了这层关系。

#### 用一个错误编码说明职责边界

如果工具名和 ID 都对，但调用结果被服务拒绝，可以先检查“参数”的类型。

```text
业务内存里的目标值                         { path: "package.json" }
序列化一次后，解码将得到                   对象
把上述字符串再序列化一次，解码将得到       字符串
```

两种值在日志里常常很相似。先看目标协议要求的类型，再检查一次解码后的实际类型。若让 Agent Loop 同时决定何时读取文件和参数字符串应该转义几次，接入新协议就更容易破坏已有工具路径。

### 4. 模型层的总体架构

```mermaid
flowchart LR
    A["模型对象和 Context"] --> B["Models.streamSimple"]
    B --> C["normalizeContext"]
    C --> D["按 provider 查找并准备认证"]
    D --> E["Provider.streamSimple"]
    E --> F["协议实现"]
    F --> G["统一的响应事件"]
```

用一条竖线把图分成两侧。左侧关心“怎样表达一次请求”，右侧关心“怎样把请求发给某个服务”。Provider 同时能访问目录信息和请求实现，还负责声明认证方式。工具函数的文件读写能力留在 Agent 运行时。

#### 三种常见的接入需求

| 变化 | 首先检查的地方 | 应当保留的调用方行为 |
| --- | --- | --- |
| 同一个服务上线新模型 | 模型目录与能力元数据 | 原有业务消息和工具结构继续可用 |
| 内部网关兼容已有协议 | Provider、认证、端点、配置项 | 通过一个入口选择目标并发送上下文 |
| 上游发明了新的事件格式 | 协议编码器和事件翻译 | 消费端依然收到统一事件 |

一次改动可能跨过多列。例如“兼容”网关只支持普通文本，却拒绝带工具调用 ID 的历史。应把工具往返加入测试，避免以文本连通代替整个接入验证。

### 5. 分清模型目录、请求配置和对话内容

让我们把下面六条信息放到对应位置。

| 输入 | 建议归属 | 理由 |
| --- | --- | --- |
| 模型 ID 与 Provider ID | 选择配置 | 重启后能恢复同一选择 |
| 可接受图片、最大上下文 | 模型能力 | 选择前即可检查基本兼容性 |
| 临时认证凭据 | 凭据处理 | 不进入对话、工具参数和截图 |
| “只报告声明值” | 系统指令 | 决定如何回答 |
| “查版本” | 用户消息 | 当前任务 |
| `read` 的说明与参数约束 | 工具声明 | 让模型知道能够请求什么操作 |

**思考**　把所有这些字段写进一段很长的系统提示会怎样？首先，那段文字无法自己配置网络端点。其次，模型可能在回答中复述其中的内部信息。最后，应用再也没有可靠的结构化依据来判断该模型是否支持图片。配置要由真正消费它的组件读取。

大模型的上下文窗口和单次输出上限也需要分开考虑。假设窗口允许 32 000 个 token，本次输入预估已占 30 500，模型声明单次最多输出 4 000。若当前服务要求输入与输出共同计入窗口，留给输出的空间最多约 1 500，还需考虑格式开销。单次输出上限并不能保证本次能够输出那么多。

### 6. 一次请求的完整生命周期

将目录中的第二行送入调用链。先只看函数之间传递什么，再考虑返回速度。

```mermaid
sequenceDiagram
    participant App as 调用程序
    participant C as Models
    participant P as Provider
    participant A as 协议实现
    App->>C: getModel(lab-b, reader)
    C-->>App: 返回 Model 描述
    App->>C: completeSimple(model, context)
    Note over C: 标准化消息，查找 Provider，准备认证
    C->>P: streamSimple(模型, 消息序列, 选项)
    P->>A: 选择协议并编码请求
    A-->>P: 统一事件流
    P-->>C: 事件与最终消息
    C-->>App: AssistantMessage
```

**检查点一，装配。** `createModels()` 创建服务集合。显式注册的对象存入这个集合。两个独立集合可以拥有不同配置，给一个集合注册服务不会自动配置另一个集合。

**检查点二，选型。** `getModel("lab-b", "reader")` 查找的是本地目录条目。这一步既未上传文件，也没有通过一次真实推理证明认证可用。运行时应当在查询失败时给出可理解的错误。

**检查点三，标准化。** 若输入有非空的 `systemPrompt` 或工具清单，`createInitialSystemMessage` 生成一条前置消息。用下列示意数据检查输入和输出。

```text
输入
  systemPrompt = 只报告声明值
  tools        = [read]
  messages     = [user("查版本")]

进入 Provider
  messages[0]  = system(content="只报告声明值", toolsAdded=[read])
  messages[1]  = user("查版本")
```

若已在 `messages` 中放了一条系统消息，又额外传入相同的 `systemPrompt`，就会再加一条。这里没有语义去重。排查重复系统提示词，应先确认调用层是否同时使用了两种表达。

**检查点四，凭据。** 服务对象描述认证方法，调用时由集合处理请求所需的凭据。离线示例选择不需要密钥的内存实现。真实集成应使用服务支持的凭据来源，避免把密钥写进 `systemPrompt`、模型日志或测试快照。

**检查点五，协议。** 下列是查找动作的概念伪代码，省略了异步认证、遥测和错误流封装。

```text
model ← 在当前目录用 (provider, id) 查找
若未找到，报告模型选择错误
providerObject ← 在注册表中用 model.provider 查找
若服务采用单一实现，使用该实现
否则按 model.api 找到该协议的编码器和流处理器
若该协议没有实现，返回配置错误
```

**检查点六，结果。** 收到 `AssistantMessage` 后先看 `stopReason`，再按类型取 `content` 中的块。即使只问一句“版本是多少”，返回内容也可能是工具请求、错误或截断的文本。读取 `content[0].text` 前应完成类型收窄。

#### 做一次逆向检查

如果第二张日志显示 `system → user`，第一张只显示 `user`，你可以沿着 `normalizeContext` 找系统消息的来源。当输入中存在 `tools` 却没有显式系统提示时，也要检查前置消息。它可以携带工具声明，即便文字内容为空。

### 7. 怎样观察请求，没有必要记录完整提示词

给一次路由实验设计下面这份最小观测表。它是课堂的调试格式，字段并非 Pi 自动产生的统一日志。

```text
请求 r1
  selected     lab-b / reader
  receiver     lab-b
  inputRoles   system → user
  stopReason   stop
  outputKinds  text
```

把 `receiver` 放在服务实现入口采集。若在点击按钮时把 `selected` 的内容再复制一份给 `receiver`，两列就永远相同，无法证明路由正确。

| 症状 | 首个未满足的条件 | 下一步证据 |
| --- | --- | --- |
| 服务没有计数，模型查询结果为空 | 候选目录存在目标模型 | 列出目标服务当前的模型 ID |
| 查询成功，随后服务对象找不到 | 发出请求时 Provider 仍注册 | 检查集合实例及是否刚刚替换或删除 |
| 已找到 Provider，请求未进入协议实现 | 已完成认证并匹配 API | 只记录错误类别、协议名和调用入口 |
| 目标服务和请求角色都正确，回答错误 | 发送内容与业务期望一致 | 在无敏感样本上核查遗漏的数据 |

在真实系统中，记录数量也可能被重试放大。先按逻辑请求区分目标服务，再按尝试次数排查重复实际调用。

### 8. 源码精读 · 追到五处能改变结果的分支

先打开 [统一输入与上下文类型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L825-L842)，把可选字段与运行时标准化后的消息数组并排写下。再逐站翻阅。

**第一站，找到模型的身份。** 打开 [BaseModel 与 Model](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L879-L925)。圈出 `id`、`provider` 和 `api`。再看 [getModel](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L526)，解释为什么模型查询接受两个字符串。如果返回 `undefined`，调用方应当在这里处理，不要等到请求阶段才访问空值的属性。

**第二站，区分目录和协议。** 在 [createProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1140-L1198) 寻找 `single`、`byApi` 和 `apiFor`。传入单个聊天实现时，该实现服务于这个 Provider 的聊天模型。传入多项实现映射时，才按 `model.api` 分发。如果只是为兼容协议增加一个服务地址，通常可以复用实现。若传输格式不同，则需要新增编码和解码逻辑。

**第三站，理解两个入口。** 把 [streamSimple 与 completeSimple](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1016) 并排读一遍。前者返回可迭代事件流，后者返回同类流的 `result()`。只要最终结果时，用后者更直接。已经拿到流时，直接在原流上取 `result()`，再次调用 `completeSimple` 会发起另一条请求。顺着 [normalizeContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L30) 检查系统指令如何进入消息。

**第四站，研究替换行为。** 在 [setProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L453-L475) 找到 `Map.set`。当一个服务重复注册同一个 ID 时，再次查询会得到后注册的对象。对照 [requireProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L908-L926)，它依赖请求模型上的 `provider` 字段。保留旧的模型对象不会使已移除的服务继续可用。

**第五站，拆开模拟器。** 阅读 [fauxProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L713-L736)。`createFauxCore` 提供脚本队列和协议执行函数，`createProvider` 将它们装配成可注册的对象。句柄上的 `setResponses` 控制“下次回答什么”，`state.callCount` 告诉你“实际收到了几次调用”。前者是控制条件，后者是观测证据。

#### 读码检验

如果你能在源码里解释下面两次操作的区别，就已经掌握了最常用的入口。

```text
操作 A   s = models.streamSimple(model, context)
         遍历 s
         读取 s.result()

操作 B   遍历 models.streamSimple(model, context)
         再等待 models.completeSimple(model, context)
```

A 读取同一个流。B 调用了两次模型入口，预设队列会消耗两份响应。下一讲会用计数器验证这件事。

### 9. 动手实验

#### 实验一 · 把路由错误变成一个失败断言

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

#### 逐行复盘第一次实验

| 到达的位置 | 服务 A 剩余脚本 | 服务 B 剩余脚本 | 可观察的数据 |
| --- | ---: | ---: | --- |
| 两次 `register` 结束 | 1 | 1 | 各自有名为 reader 的模型 |
| `getModel("lab-b", "reader")` 后 | 1 | 1 | 只拿到了模型描述 |
| `await ask("lab-b")` 后 | 1 | 0 | `lab-b system>user` |
| `await ask("lab-a")` 后 | 0 | 0 | `lab-a system>user` |
| `ask("typo")` 被拒绝后 | 0 | 0 | 不产生第三次服务调用 |

闭包中的 `provider` 来自注册动作，因此响应能标记真正命中的脚本。若只是回显 `ask` 的参数，即使分发错误，日志也可能和预期一致。要检验路由，观察点应放在接收请求的一侧。

#### 实验二 · 接入一个自定义 Provider

设想你需要支持内部网关。它已经有可用的协议实现，你只想验证在网关这一层收到的消息。我们使用模拟 provider 的流函数作为内存后端，另行创建自己的 `createProvider` 包装层。这个例子不连接外部端点。

新建 `03-provider.mts`，运行 `node 03-provider.mts`。

```ts
import assert from "node:assert/strict"
import {
  createModels, createProvider, fauxProvider, fauxAssistantMessage,
  type Context, type ProviderStreams
} from "@earendil-works/pi-ai"

const backend = fauxProvider({ provider: "course", models: [{ id: "reader" }] })
backend.setResponses([fauxAssistantMessage("第一次"), fauxAssistantMessage("第二次")])
const observed: string[][] = []
const api: ProviderStreams = {
  stream: (m, c, o) => backend.provider.stream(m, c, o),
  streamSimple: (m, c, o) => {
    observed.push(c.messages.map(x => x.role))
    return backend.provider.streamSimple(m, c, o)
  }
}
const gateway = createProvider({
  id: "course",
  models: backend.models,
  auth: { apiKey: { name: "内存样本", resolve: async () => ({ auth: {} }) } },
  api
})
const models = createModels()
models.setProvider(gateway)
const model = models.getModel("course", "reader")
assert.ok(model)
const input: Context = {
  messages: [{ role: "user", content: "查版本", timestamp: 1 }]
}
for (const request of [input, { ...input, systemPrompt: "只报版本" }]) {
  const answer = await models.completeSimple(model, request)
  assert.equal(answer.stopReason, "stop", answer.errorMessage)
}
assert.deepEqual(observed, [["user"], ["system", "user"]])
assert.equal(input.messages.length, 1)

models.deleteProvider("course")
const gone = await models.completeSimple(model, input)
assert.equal(gone.stopReason, "error")
assert.equal(backend.state.callCount, 2)
console.log(observed, gone.stopReason)
```

**步骤一**　区分两个对象。`backend` 保存预设的两条响应，`gateway` 是应用实际注册的服务。这里只有包装层拥有 `observed`。将 `models.setProvider(gateway)` 改成 `models.setProvider(backend.provider)`，判断两个响应是否仍能成功，观测列表会不会为空。

**步骤二**　比较有无 `systemPrompt` 时的数组。第一次只有用户消息，第二次在前面多了系统消息。`input.messages` 的长度仍然为 1，证明这条路径没有在原始数组上插入一项。这个断言不能证明消息内容被深拷贝。

**步骤三**　移除服务后继续使用原先的模型对象。查询时模型存在，发出最后一次请求时服务却已不存在。`completeSimple` 拿到失败终态，后端计数不变。不要把错误一律归因为网络连接失败。

**拓展**　将相同的只读统计放到 `stream` 上，改用 `complete` 再跑两次。比较 [两组入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L966-L1016)。当业务方可选择专用协议选项时，只包装 `streamSimple` 是否足够？

#### 交付检查

实验一交付两项证据，两个接收者的名字和各自的调用计数。实验二交付三项证据，有无 `systemPrompt` 时的两份输入、移除服务后的错误终态、后端计数保持在 2。若第三条调用仍然成功，先检查实际注册的集合是不是执行删除操作的那个集合。

### 10. 工程设计思考

#### 10.1 同名替换能完成热更新吗？

注册新 Provider 后，集合里的新查询可以得到更新的对象。但旧界面可能一直缓存一个描述旧能力和端点的模型对象。先给缓存明确的刷新时间点。修改模型配置后重新解析正在选用的模型，并在发送前用新的输入类型约束再检查一次。

#### 10.2 哪些行为应当复用，哪些行为必须隔离？

假设教育平台与内部审计程序都需要读取项目依赖。它们可以复用协议编码和事件消费代码，但允许的服务清单、凭据和日志保留规则可能不同。独立集合有助于测试和配置分离，仍需在部署层控制进程及其凭据能访问的资源。

#### 10.3 为什么不能收到一次错误就换服务？

调用可能失败在输入校验、用户取消、凭据解析或服务容量限制。前三类用另一家服务重试，未必能解决问题，甚至可能把原本受限的上下文发出。先分类，再检查是否允许将这个任务交给备用服务，以及备用服务能否接收同样的工具历史。

### 11. 本讲知识地图

```text
选择模型
├── Models 持有注册表
│   └── (provider, id) 定位同名模型
├── Context 转入 TranscriptContext
│   └── 便捷字段变为系统消息
├── Provider 准备请求
│   ├── 认证、端点与能力
│   └── 单协议实现或 api 映射
└── 请求的两种读取方式
    ├── stream / streamSimple 观察事件
    └── complete / completeSimple 获取最终结果
```

### 12. 课后练习与解答

**基础题**　同名模型一定支持相同的输入类型吗？`getModel` 查询成功是否可以宣布接入完成？

**读码题**　在第二个实验中，把 `systemPrompt` 换成空字符串。再传入一条已经写好的系统消息和非空 `systemPrompt`。各会有多少条系统消息？哪个函数决定了结果？

**设计题**　某个部署环境既支持文本也支持图片。切换到只支持文本的服务后，有人提出直接删掉输入中的图片。你会如何设计更可验证的行为？

<details>
<summary>答案与自查</summary>

同名不保证同能力，目录命中也无法证明服务可调用。需要分别核对能力字段和真实请求。空字符串且无工具时不会生成额外消息。已有一条系统消息，再补非空的便利字段时会出现两条。判断依据是 `createInitialSystemMessage` 和 `normalizeContext`。

若任务依赖图片，可在调用前阻止不兼容切换并说明原因，或让用户选择兼容模型。若明确支持退化，保留“哪些输入未发送”的记录，不能把纯文本回答描述为已经分析图片。测试应准备一条答案仅出现在图片中的样本，同时检查是否错误地调用了不兼容的服务。

</details>

#### 开放实验 · 给同一网关配两套协议

用纸面配置表示两个模型、两项 API 实现和同一套认证方式。轮流删除一个模型、删除一个协议实现、改错服务 ID。为每次失败写下第一处应该发现问题的位置。

<details>
<summary>参考检查点</summary>

删除模型会使目录查询失败。留下目录条目却漏配相应 API，说明目录与协议映射不一致，检查 Provider 构建与请求分发。改错服务 ID 时，如果使用的就是错误 ID 查询，最早会在查询阶段失败。如果旧对象仍指向已移除的服务，则在后续请求阶段暴露。测试既要验证失败，也要确保请求没有落到不该接收的另一个服务。

</details>

### 13. 源码阅读清单

| 顺序 | 源码位置 | 带着问题读 |
| --- | --- | --- |
| 1 | [BaseModel 与 Model](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L879-L925) | 哪些字段负责定位模型与检查能力？ |
| 2 | [setProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L453-L475) | 使用相同 ID 再次注册会怎样？ |
| 3 | [getModel](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L526) | 找不到模型时返回什么？ |
| 4 | [normalizeContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L30) | 系统指令与工具声明何时插入消息历史？ |
| 5 | [streamSimple 与 completeSimple](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1016) | 谁把完整结果入口接回事件流？ |
| 6 | [createProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1140-L1198) | 单实现和映射表的选择条件是什么？ |
| 7 | [fauxProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L713-L736) | 如何把一个纯内存实现装配成服务？ |
| 8 | [Responses 历史编码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L420-L478) | 哪些字段承担调用与结果的关联？ |
| 9 | [Anthropic 工具结果编码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L1525-L1574) | 哪些结果需要紧跟调用？ |

如果要接入自有聊天服务，先画三列清单。第一列记录模型目录、端点和认证来源，第二列确定能否复用已有 API 实现，第三列列出需要通过的契约测试，包括文本、工具调用、取消、错误和用量。对照 [官方自定义 Provider 指南](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/README.md#custom-providers) 检查遗漏。旧文章中的全局注册接口另见 [兼容入口说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/README.md#migrating-from-the-old-global-api)。

### 14. 本讲总结

目录查询解决“选谁”，Provider 解决“通过谁调用”，API 实现解决“用什么格式通信”。切换模型时应同时检查目标身份、输入能力和执行结果。仅凭一段看起来正确的文字，无法证明软件选对了服务。

请合上源码，从 `getModel` 开始重画一次成功调用，再在图上标出模型缺失与 Provider 被删除的两处差异。能够根据两份失败记录定位到不同的组件，才算完成本讲。

### 15. 下一讲预告

服务端开始返回数据后，界面可能很快就显示了一个完整的 JSON 参数对象。此时执行 `read` 是否安全？第 04 讲用同一份参数生成正常完成、长度截断和主动取消三种结果。你将自己编写一个能实时展示进度、又能识别最终状态的事件消费者。

[继续学习第 04 讲](#lesson-04)

---

<a id="lesson-04"></a>

## 第 04 讲 · 流式响应与事件驱动

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第二阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★☆☆ · 120 分钟

### 0. 本讲导读

你的终端已经显示出 `read({"path":"package.json"})`。网络在这一刻断开，用户却看见“文件读取成功”。检查调用计数器发现，读取函数一次都没有运行过。

这类错误通常出现在两个状态交界处。界面把“收到了一条完整工具请求”显示成“工具已经执行”。本讲将从流里第一个字节开始，画出哪些时刻可以展示、哪些时刻可以判断、哪些判断仍需等待下一层。

#### 学习目标

- [ ] 按请求和内容块区分输入，重建文本与工具调用预览。
- [ ] 解释异步迭代和最终结果如何共享同一次模型调用。
- [ ] 用不同事件序列重现普通完成、长度截断、失败与取消。
- [ ] 判断何时应该刷新界面，何时应该记录完整消息。
- [ ] 设计能检验重复请求、错误终态和重复统计的断言。

| 120 分钟 | 任务 | 交付 |
| --- | --- | --- |
| 15 分钟 | 手动拆分参数 | 一份预览表 |
| 25 分钟 | 梳理流的状态、事件与层次 | 两层状态图 |
| 25 分钟 | 精读队列实现 | 生产者和消费者时序 |
| 40 分钟 | 编写两个流消费实验 | 四种真实的测试终态 |
| 15 分钟 | 评估计量和恢复 | 一页故障分析 |

### 1. 参数已经能解析，可以执行了吗？

想象服务一次只传来几个字符。把下面三行依次拼在一起，每拼完一行，尝试回答“当前知道了什么”。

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

**换个角度**　如果你负责显示文件路径，等到整条回复结束才展示第一个字符会显得迟钝。可如果你负责真正在磁盘上执行操作，预览阶段又不应产生副作用。这两项需求可以共存。关键是让界面进度和可执行性各自拥有清晰的触发条件。

### 2. 从一次性函数到异步迭代

普通函数返回一个值。异步函数通常给调用方一个 Promise，最终交付结果或报告错误。流则需要按时间顺序交付多个中间值。以一个最小的消费循环为例，假设已经取得 `stream`。

```ts
for await (const event of stream) {
  if (event.type === "text_delta") {
    process.stdout.write(event.delta)
  }
}
const finalMessage = await stream.result()
```

这是演示片段，完整程序在第 9 节。可以逐行动笔标记。

1. `for await` 向异步迭代器要下一项，当前没有事件时允许其他异步工作继续。
2. 收到文本增量时立即展示。这里只输出文字，不能据此判断是否还有工具或错误事件。
3. 迭代结束后读取同一对象的 `result()`，取得整条助手消息。对错误流同样检查它的 `stopReason`。
4. 如果为了得到最后一行结果又调用了一次模型接口，你就会多发一个请求。

#### 两个方向的等待

```mermaid
sequenceDiagram
    participant P as 生产者
    participant S as EventStream
    participant C as 消费者
    P->>S: 放入 start
    P->>S: 放入第一个文本增量
    C->>S: 读取下一项
    S-->>C: start
    C->>S: 读取下一项
    S-->>C: 文本增量
    C->>S: 继续等待
    P->>S: 放入 done 并确定最终消息
    S-->>C: done
    C->>S: result()
    S-->>C: 返回同一条消息
```

注意最后两个动作的区别。`done` 事件本身仍要交给订阅者，而完整消息可以通过结果 Promise 取得。即使你的业务不需要绘制每一帧，也要决定是否记录最终失败原因。

### 3. 流式 API 的设计边界

你在屏幕上看到的一个汉字，未必对应一个 TCP 包、一次 HTTP 读取、一个协议事件或一个模型 token。假设请求走的是服务器发送事件（SSE）通道，进入应用之前至少经过下面几层。

```mermaid
flowchart TD
    N["HTTP 响应字节"] --> P["协议客户端解析帧和服务事件"]
    P --> A["pi-ai 适配器产生 AssistantMessageEvent"]
    A --> S["异步事件队列"]
    S --> L["Agent Core 维护消息"]
    L --> V["应用订阅 message_update 等事件"]
```

底层读取有可能恰好切在多字节字符中间。协议客户端需要保留未完成的输入，适配器再把服务自己的事件名称映射成统一类型。以 [Responses 工具参数事件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L755-L789) 为例，服务传来 `response.function_call_arguments.delta`，上层不需要为这个字符串编写专门分支。换一个供应商时，业务侧仍然消费 Pi 的事件。

再做一次反向定位。某个服务商的 SDK 把工具参数增量改了名字，但其他服务仍然正常，应该先查对应协议的转换。所有服务在终端都会重复输出最后一个词，则先检查应用是否把 `text_end` 又追加到已完成的预览后。相同症状只有在同一层都能复现时，才值得从共享实现开始排查。

### 4. 用两种状态机理解同一条响应

#### 4.1 外层管理请求终态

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

#### 4.2 内层管理不同内容块

一个块有自己的开始、增量与结束事件。对文字而言，预览的内容是已到达的文本。对工具而言，预览的内容可能只是参数片段。两者在 UI 都可以渐进呈现，但完整块的权威数据来自各自的结束事件。

| 问题 | 正确的查找键 | 容易被错误使用的键 |
| --- | --- | --- |
| 正在更新本次输出的哪一块？ | 当前请求加 `contentIndex` | 工具名 |
| 这份工具结果回答了哪次调用？ | 对应调用的 `id` 或 `toolCallId` | 内容块索引 |
| 两次模型请求是同一轮界面操作触发的吗？ | 应用记录的运行与请求标识 | 每次都会重用的块索引 0 |

如果两个请求并行，第一个请求的 0 号文字和第二个请求的 0 号文字可以交错到达。只用一张全局 `Map<number,string>` 会把两段文字拼在一起。第 9 节中的 `Map` 明确只服务于一条流。

### 5. 事件长什么样，应该保留什么

把一条消息想象成装有多个不同内容块的数组。下面是便于理解的事件投影，省略了现场的 `partial` 和时间信息。

```json
[
  {"type":"text_delta","contentIndex":0,"delta":"先查"},
  {"type":"text_delta","contentIndex":0,"delta":"版本"},
  {"type":"text_end","contentIndex":0,"content":"先查版本"},
  {"type":"toolcall_end","contentIndex":1,"toolCall":{
    "type":"toolCall","id":"read-1","name":"read",
    "arguments":{"path":"package.json"}
  }}
]
```

如果把这四项放进一张表，前三项都指向第一个块。第 3 项是完整内容，直接赋值即可。第 4 项提供的是另一个块，它的参数已经是对象。后来出现的 `toolResult` 可以通过 `read-1` 找到这次调用。

[事件类型定义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L843-L877) 中，`partial` 表示正在变化的响应对象。它可能被后续更新复用。若把同一对象引用反复存入日志，回头查看时可能所有记录都像最终状态。排查问题时保存事件名、索引、增量长度与当时的必要字段，避免记录完整文件内容。

#### 一个容易忽略的调试陷阱

如果你把每一帧引用都存进数组，等流结束后再展开查看，有可能发现第一帧里也出现了最后一段文字。调试时记录某一时刻的派生值，例如 `partial.content.length`、`contentIndex` 和 `delta.length`。对于必须回放完整内容的教学样本，再在当时复制对象。不要默认把用户文件或完整工具参数写进日志。

### 6. 从第一个片段到完整消息

假设同一条助手消息先提供说明，再发出一次调用。表中每个参数片段仅为示意，真实分片可以完全不同。

| 序号 | 事件 | contentIndex | 本次数据 | 处理后应保存的状态 |
| --- | --- | --- | --- | --- |
| 1 | `start` | 无 | 空响应 | 准备一张本次请求专属的块表 |
| 2 | `text_start` | 0 | 空文本 | 0 号块为空 |
| 3 | `text_delta` | 0 | 先查 | 0 号块为“先查” |
| 4 | `text_delta` | 0 | 版本 | 0 号块为“先查版本” |
| 5 | `text_end` | 0 | 先查版本 | 以完整文本为准，不能再拼一次 |
| 6 | `toolcall_start` | 1 | `partial.content` 中的 read | 建立 1 号预览区，保留 0 号文本 |
| 7 | `toolcall_delta` | 1 | `{"pa` | 只能用于预览 |
| 8 | `toolcall_delta` | 1 | `th":"package.json"}` | 预览看起来完整，仍待确认 |
| 9 | `toolcall_end` | 1 | 结构化调用 | 记录调用 ID 与参数对象 |
| 10 | `done` | 无 | `reason = toolUse` | 检查完成消息和停止原因 |

现在把第 10 行换成 `error`。界面依然可以保留已经显示的解释，但如果把第 9 行的参数发给工具，失败请求就能触发副作用。再把第 10 行换成 `done(reason = length)`。这次甚至连完成事件都到了，运行时仍需要阻止截断调用。

#### 再试一次，故意打断

停在第 4 行时，用户看到“先查版本”。此时没有任何工具请求证据。停在第 8 行时，参数可能刚好能解析，依然没有完整块。停在第 9 行可以展示候选工具名，此时你仍不能断言第 10 行会是正常的 `done`。

把每个停止点都用一句用户能理解的文字表示。第 4 行可以写“正在生成”，第 8、9 行可以显示“准备请求 read”，第 10 行才把候选交给运行时检查。你还需要等下一层真正完成操作，才能报告读取状态。

### 7. 生命周期里的三个终止条件

| 观察到的内容 | 可以确认 | 还需要检查 |
| --- | --- | --- |
| `text_end` | 当前文字块已完成 | 是否还有其他块 |
| `toolcall_end` | 当前工具调用块已构造 | 完整响应是否被截断或失败 |
| `done` | 模型流以完成事件结束 | 停止原因是普通回答、工具请求、长度等哪一种 |
| `error` | 模型流未正常完成 | 主动取消、准备失败或上游错误 |

用户取消和上游报错都可能以 `error` 收尾，显示文案和恢复方式不应完全相同。主动取消后，用户最不希望看到应用马上自动重发同一请求。另一个常见错误是写一个只接受 `start` 之后事件的状态机。准备阶段就失败时，它会永远停留在初始加载状态。

### 8. 源码精读 · 从队列追到最终消息

打开 [EventStream](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L25-L113)，先找三个动作。

1. **生产者执行 `push`**。如果已有等待的消费者，直接交付。否则把事件放进队列。
2. **消费者执行 `for await`**。先消耗已排队事件，还没有事件且流未结束时等待下一项。
3. **读取 `result()`**。终态触发最终结果的 Promise。读取结果不需要再次提交请求。

这里的队列由消费者共享。不要假设两个遍历同一流的循环都会收到完整事件序列。若界面和统计模块都需要事件，使用一个循环消费，再将必要信息分别交给两个模块。

接着看 [Faux Provider 的分片实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L360-L459)。定位文本、工具调用和最终消息如何产生。最后读 [Agent Core 的消费端](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L424-L486)，找到 `message_update`。这解释了为什么直接使用模型库时收到 `text_delta`，而订阅上层 Agent 时通常在 `message_update` 内看到该增量。

#### 再读五个具体位置

| 位置 | 阅读时动手画什么 | 是否需要记住服务商细节 |
| --- | --- | --- |
| [事件类型的联合定义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L843-L877) | 列出哪些变体有 `delta`，哪些有最终消息 | 不需要 |
| [队列和等待者](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L3-L55) | 画出生产快、消费慢时事件停在哪里 | 不需要 |
| [异步迭代器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L60-L90) | 标出没有事件可读时暂停的位置 | 不需要 |
| [最终结果提取器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L97-L125) | 比较 `done.message` 和 `error.error` | 不需要 |
| [Faux 的分片循环](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L360-L459) | 找到文本参数的增量和最终块 | 只看测试实现 |

**阅读提示**　进入 `EventStream` 时，把泛型 `T` 暂时替换成 `AssistantMessageEvent`，把 `R` 替换成 `AssistantMessage`。这样 `push(event: T)` 表示写入一条过程事件，`result(): Promise<R>` 表示等待这一条助手消息的最终状态。两者的职责就很清晰了。

假如生产者先送入 A、B 两个增量，消费者才开始遍历。队列会保留 A、B，读出两项后再等待。反过来，若消费者先等待，生产者可以直接把 A 交给等待者。最终事件在被消费前就可能已经使 `result()` 就绪。因此不要用 `result()` 的返回时间推断界面已经完成最后一次绘制。

一个工程取舍是该队列可以缓冲尚未处理的事件。若每次收到增量都等待一次慢速数据库提交，消费速度可能长期落后于生产速度。常见做法是每个内容块保留最新预览，按绘制周期刷新，完成事件则单独可靠处理。

#### 一个推演题

假设事件流先收到 `start`、两个增量和一个 `done`，然后调用方才开始遍历。此时 `result()` 可以已经就绪，而队列里仍有供迭代器读取的事件。在纸上检查异步迭代器先测试队列长度还是先测试完成标志。若倒置这两个条件，已经排队的增量就有可能被丢弃。

### 9. 动手实验

#### 实验一 · 对同一个请求观察两次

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

#### 如何复盘这段代码

- `request` 每调用一次就创建一个新流。`stream` 变量绑定第一条流，所以遍历后再调用 `stream.result()` 不会消耗第二份预设响应。
- `previews` 每个索引对应一个预览区。`?? ""` 处理刚出现、还没有历史片段的索引。`text_end` 使用赋值，避免把完整文本重复追加。
- `toolcall_end` 在屏幕上报告名称。进一步验证参数时读取完成消息的 `content[1]`。这里索引固定是因为脚本固定。真实应用应迭代完整的内容数组，允许零个或多个工具调用。
- `f.state.callCount` 在第一条流完成后是 1。若有人为了读取最终回复再次调用 `request`，这条断言会暴露重复请求。
- 第二次请求没有可用脚本。它的意义是检查失败路径是否正常结束，避免应用只处理正常的 `done`，遇到错误时一直停留在“正在生成”。

**预期输出**　以下是一种可能的切片，关注顺序和索引。实际增量数量可以变化。

```text
完整调用块 1 read
start text_start text_delta text_end toolcall_start toolcall_delta toolcall_delta toolcall_end done
已捕捉第二次请求的错误终态
```

#### 实验二 · 参数相同，改变停止原因

三个响应都可能让屏幕停止刷新。我们给它们设置相同的工具参数，只改变终态，验证应用能否区分这三种结果。下面的 `candidates` 表示进入后续验证环节的候选调用数。它只演示本实验支持的 `toolUse` 路径，不是对所有模型停止原因的完整分派。

新建 `04-terminal.mts`，执行 `node 04-terminal.mts`。

```ts
import assert from "node:assert/strict"
import {
  createModels, fauxProvider, fauxAssistantMessage, fauxToolCall
} from "@earendil-works/pi-ai"

async function sample(kind: "normal" | "length" | "cancel") {
  const models = createModels()
  const f = fauxProvider()
  models.setProvider(f.provider)
  f.setResponses([fauxAssistantMessage(
    fauxToolCall("read", { path: "package.json" }, { id: "r1" }),
    { stopReason: kind === "length" ? "length" : "toolUse" }
  )])
  const controller = new AbortController()
  if (kind === "cancel") controller.abort()
  const stream = models.streamSimple(f.getModel(), {
    messages: [{ role: "user", content: "查清单", timestamp: 1 }]
  }, { signal: controller.signal })

  const types: string[] = []
  for await (const e of stream) types.push(e.type)
  const message = await stream.result()
  const blocks = message.content.filter(c => c.type === "toolCall")
  const candidates = message.stopReason === "toolUse" ? blocks.length : 0
  return [types.at(-1), message.stopReason, candidates]
}

for (const kind of ["normal", "length", "cancel"] as const) {
  const observed = await sample(kind)
  const expected = {
    normal: ["done", "toolUse", 1],
    length: ["done", "length", 0],
    cancel: ["error", "aborted", 0]
  }
  assert.deepEqual(observed, expected[kind])
  console.log(kind, observed)
}
```

逐项解释结果。

1. `normal` 以 `done` 收尾，存在一个候选调用。工具是否注册、路径是否合法以及是否获准读取，留给运行时核验。
2. `length` 依然以 `done` 收尾。模拟参数看起来完整，仍然不能从语法合法推出模型已完成输出。真实 Pi 的 [截断分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L481-L512) 会为每项产生失败结果。
3. `cancel` 在调用前取消，第一条事件就可能是 `error`。如果监听代码必须见到 `start` 才接受终态，取消测试将暴露界面无法恢复的问题。

这三次各自创建模拟后端，是为了避免前一个测试消耗响应队列，进而污染下一个测试。若想观察生成期间取消，可以给 `fauxProvider` 传入 `tokensPerSecond: 10`，并在首次 `toolcall_delta` 到达时调用 `controller.abort()`。用足够长的参数保证多次分片，再检查取消前后已经收到哪些事件。不要把取消前必定有几个片段写入断言。

#### 故障对照表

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

### 10. 工程设计思考

#### 记录时间的正确位置

要衡量用户的等待体验，可以定义四个时间点。使用同一个单调时钟，例如 `performance.now()`，分别记录创建请求前、看到第一段非空文本、收到终态和完成本地渲染后的时间。

| 时间差 | 含义 | 不能据此推断 |
| --- | --- | --- |
| 首个可见文本减开始时间 | 用户等到第一段文字所需时间 | 请求一定已经完成 |
| 终态减开始时间 | 模型请求阶段的观测耗时 | 文件操作已执行 |
| 渲染结束减终态 | 客户端处理开销的一部分 | 服务端推理慢 |

若响应只有工具调用，没有可见文本，首个可见文本的时间应记录为缺失。写成零会使数字看起来异常优秀，掩盖“并未输出文字”的事实。

#### 10.1 进度记录与使用量能否共用一个计数器

若服务先显示已生成 8 个 token，随后更新成 13，最后成为 21，这些数字表示截至当前的累计值。直接相加会得到 42。若它们是三段增量，才应该相加。写计量代码前确认数据来源的定义，优先以每次请求最终返回的用量做一次核对。

#### 10.2 UI 断开后应该继续消费吗

在本地终端关闭与浏览器标签页暂时断线两种情况下，理想行为可能不同。后台任务如果允许继续，应有一个独立的消费端保存最终状态，界面恢复后再重新绑定。若产品要求随用户退出而终止，应传递取消信号，并核实工具和流分别怎样结束。关闭一个迭代器并不自动等于取消了远端工作。

#### 10.3 发生断流时要不要把文本接到下一条回复后面

只有在协议提供明确的续传身份和偏移时，才能可靠地把两段输出拼起来。普通重试可能从头生成，内容甚至不同。保留第一次的失败标记，给第二次尝试独立记录，能让用户看清哪一份是最终结果。

### 11. 本讲知识地图

```text
一次模型请求
├── 过程
│   ├── start 与增量事件
│   ├── contentIndex 分区
│   └── 完整内容块校正预览
├── 终态
│   ├── done → 继续检查 stopReason
│   └── error → 区分失败与取消
└── 消费
    ├── for await 观察变化
    ├── result() 读取完整消息
    └── usage 按请求记账
```

### 12. 课后练习与解答

**基础题**　两条连续请求都出现 `contentIndex = 0`，可以把它们拼成同一段吗？同一次请求出现两个 `toolcall_end`，能否推出发生了两次文件访问？

**追踪题**　某段日志记录为 `start → text_start → text_delta → error`。操作者看到了前半句，应用却没有任何失败提示。应该依次检查哪几处逻辑？

**设计题**　现在需要给界面和审计模块同时提供事件。一个消费者每 16 毫秒绘制一次，另一个每 500 毫秒批量提交记录。如何既避免数据丢失又避免将文件内容写入审计日志？

<details>
<summary>答案与工程判断</summary>

不同请求复用块索引很正常。用请求标识和块索引组合定位，工具则额外使用调用 ID。两个完成块只能证明产生了候选调用，需要另外核验执行记录或外部操作。

追踪错误时先检查流消费端是否处理 `error`，再检查 `(await stream.result()).stopReason` 和错误消息是否传给界面，最后检查界面在存在部分文本时是否错误地把它当作完整回答。已经显示的片段可以保留，但要明确标记未完成。

流由单个消费者读取，再向模块分发。界面可以合并同一索引的预览更新，终态需确保送达。审计模块保存序号、事件类型、耗时和状态等必要字段，避免复制原始消息和参数。若审计要求每一条都可靠保留，要给队列设限，定义积压时等待、持久化或明确报错的策略。不能简单丢弃终态事件。

</details>

**扩展练习**　将实验一中两个内容块的先后顺序对调，使用调用 ID 找到 `read-1`，再从所有文本块重建可见输出。记录旧断言在哪一行失败。

<details>
<summary>检查思路</summary>

原先预览表的 0 号键会对应工具参数，完整消息的第 1 块变成文字。修改后按块类型筛选，用调用 ID 识别工具，只把 `type === "text"` 的内容按原顺序拼接。还要断言没有重复提交模型请求。能在保持日志可读的同时让不同块顺序通过，说明展示逻辑已经不依赖固定索引。

</details>

### 13. 源码阅读清单

| 顺序 | 源码位置 | 带着问题读 |
| --- | --- | --- |
| 1 | [事件类型定义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L843-L877) | 事件字段中哪些值会被后续更新复用？ |
| 2 | [Responses 工具参数事件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L755-L789) | 一段服务事件怎样变成参数增量？ |
| 3 | [队列和等待者](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L3-L55) | 慢消费者前面的事件保存在何处？ |
| 4 | [异步迭代器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L60-L90) | 最后一项何时仍然可以读出？ |
| 5 | [最终结果提取器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L97-L125) | 完成事件与失败事件如何交付结果？ |
| 6 | [Faux 的分片循环](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L360-L459) | 预设工具参数如何分片？ |
| 7 | [Agent Core 的消费端](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L424-L486) | 哪一层开始把事件转换成 Agent 事件？ |
| 8 | [截断分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L481-L512) | 为什么截断时仍然可能看到工具错误结果？ |

### 14. 本讲总结

界面消费的是随时间变化的过程，运行时处理的是带停止原因的完整助手消息。一次模型请求可以产生多种内容块。先按请求和索引整理预览，再以完整消息为准，最后由运行时判断能否处理工具调用。结果与事件共享一次请求，额外调用一次模型入口才会多出一条请求。

提交两份证据。一份是路由测试，证明同名模型能命中正确服务。另一份是成功与失败两条事件轨迹，标出第一个可见文本、完整调用块、响应终态、调用 ID 和请求次数。用一句话解释为什么 `toolUse` 结束的响应仍然没有读取文件。

### 15. 下一讲预告

现在我们已经能判断单条模型流结束。可是用户看见助手显示出最后一个字时，界面为什么仍不能立即发第二个问题？下一讲会把实验接入 `Agent`，在监听器内外各读一次 `isStreaming`，用两个不同的布尔值找到真正空闲的时刻。

---

[上一节 · 第 02 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/01-architecture.md#lesson-02) · [总览](README.md) · [下一节 · 第 05 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-05)
