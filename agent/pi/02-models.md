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

#### 在图上写出一个真实的选择过程

用三张便签代表本地模型目录。下面只写与选择有关的字段，模型和网关名称都是教学假设。

| provider | id | api | 可接收输入 |
| --- | --- | --- | --- |
| lab-a | reader | openai-responses | 文本、图片 |
| lab-b | reader | anthropic-messages | 文本 |
| lab-b | reader-plus | openai-responses | 文本、图片 |

先看左两列。应用指定 `lab-b/reader`，集合就能定位第二行。再看第三列。这个模型要走 `anthropic-messages` 协议，不能套用第三行的请求格式。最后看第四列。如果用户贴了一张含版本号的截图，第二行声明的输入类型不包含图片。即使网关能够成功认证，本次选择仍有问题。

假设你负责做一个“模型切换”按钮。你需要同时显示服务名与模型名，保存时也应保留这两个字段。只保存 `reader`，应用重启后按目录顺序寻找第一个匹配项，就有可能将项目文件交给错误的服务。目录功能还要处理模型下线和权限变化。上一次成功解析的名字不能代替本次检查。

#### 同一个工具调用在两个协议中长什么样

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

#### 把一次请求拆成六个检查点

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

### 3. 源码精读

**第一站，找到模型的身份。** 打开 [BaseModel 与 Model](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L879-L925)。圈出 `id`、`provider` 和 `api`。再看 [getModel](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L526)，解释为什么模型查询接受两个字符串。如果返回 `undefined`，调用方应当在这里处理，不要等到请求阶段才访问空值的属性。

**第二站，区分目录和协议。** 在 [createProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1140-L1198) 寻找 `single`、`byApi` 和 `apiFor`。传入单个聊天实现时，该实现服务于这个 Provider 的聊天模型。传入多项实现映射时，才按 `model.api` 分发。如果只是为兼容协议增加一个服务地址，通常可以复用实现。若传输格式不同，则需要新增编码和解码逻辑。

**第三站，理解两个入口。** 把 [streamSimple 与 completeSimple](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1016) 并排读一遍。前者返回可迭代事件流，后者返回同类流的 `result()`。只要最终结果时，用后者更直接。已经拿到流时，直接在原流上取 `result()`，再次调用 `completeSimple` 会发起另一条请求。顺着 [normalizeContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L30) 检查系统指令如何进入消息。

**第四站，研究替换行为。** 在 [setProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L453-L475) 找到 `Map.set`。当一个服务重复注册同一个 ID 时，再次查询会得到后注册的对象。对照 [requireProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L908-L926)，它依赖请求模型上的 `provider` 字段。保留旧的模型对象不会使已移除的服务继续可用。

**第五站，拆开模拟器。** 阅读 [fauxProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L713-L736)。`createFauxCore` 提供脚本队列和协议执行函数，`createProvider` 将它们装配成可注册的对象。句柄上的 `setResponses` 控制“下次回答什么”，`state.callCount` 告诉你“实际收到了几次调用”。前者是控制条件，后者是观测证据。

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

#### 逐行复盘第一次实验

| 到达的位置 | 服务 A 剩余脚本 | 服务 B 剩余脚本 | 可观察的数据 |
| --- | ---: | ---: | --- |
| 两次 `register` 结束 | 1 | 1 | 各自有名为 reader 的模型 |
| `getModel("lab-b", "reader")` 后 | 1 | 1 | 只拿到了模型描述 |
| `await ask("lab-b")` 后 | 1 | 0 | `lab-b system>user` |
| `await ask("lab-a")` 后 | 0 | 0 | `lab-a system>user` |
| `ask("typo")` 被拒绝后 | 0 | 0 | 不产生第三次服务调用 |

闭包中的 `provider` 来自注册动作，因此响应能标记真正命中的脚本。若只是回显 `ask` 的参数，即使分发错误，日志也可能和预期一致。要检验路由，观察点应放在接收请求的一侧。

### 4.1 第二个实验 · 接入一个自定义 Provider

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

### 4.2 故障排查与知识地图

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

**基础题**　同名模型一定支持相同的输入类型吗？`getModel` 查询成功是否可以宣布接入完成？

**读码题**　在第二个实验中，把 `systemPrompt` 换成空字符串。再传入一条已经写好的系统消息和非空 `systemPrompt`。各会有多少条系统消息？哪个函数决定了结果？

**设计题**　某个部署环境既支持文本也支持图片。切换到只支持文本的服务后，有人提出直接删掉输入中的图片。你会如何设计更可验证的行为？

<details>
<summary>答案与自查</summary>

同名不保证同能力，目录命中也无法证明服务可调用。需要分别核对能力字段和真实请求。空字符串且无工具时不会生成额外消息。已有一条系统消息，再补非空的便利字段时会出现两条。判断依据是 `createInitialSystemMessage` 和 `normalizeContext`。

若任务依赖图片，可在调用前阻止不兼容切换并说明原因，或让用户选择兼容模型。若明确支持退化，保留“哪些输入未发送”的记录，不能把纯文本回答描述为已经分析图片。测试应准备一条答案仅出现在图片中的样本，同时检查是否错误地调用了不兼容的服务。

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

#### 把字节流、协议事件和应用事件分开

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

**最容易犯的错误**　写 UI 时为“新的一段内容”只维护一个字符串变量。下面的事件表可以帮你复现为什么它会出错。

#### 纸上调试 · 跟踪两个内容块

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

#### 如何复盘这段代码

- `request` 每调用一次就创建一个新流。`stream` 变量绑定第一条流，所以遍历后再调用 `stream.result()` 不会消耗第二份预设响应。
- `previews` 每个索引对应一个预览区。`?? ""` 处理刚出现、还没有历史片段的索引。`text_end` 使用赋值，避免把完整文本重复追加。
- `toolcall_end` 在屏幕上报告名称。进一步验证参数时读取完成消息的 `content[1]`。这里索引固定是因为脚本固定。真实应用应迭代完整的内容数组，允许零个或多个工具调用。
- `f.state.callCount` 在第一条流完成后是 1。若有人为了读取最终回复再次调用 `request`，这条断言会暴露重复请求。
- 第二次请求没有可用脚本。它的意义是检查失败路径是否正常结束，避免应用只处理正常的 `done`，遇到错误时一直停留在“正在生成”。

#### 记录时间的正确位置

要衡量用户的等待体验，可以定义四个时间点。使用同一个单调时钟，例如 `performance.now()`，分别记录创建请求前、看到第一段非空文本、收到终态和完成本地渲染后的时间。

| 时间差 | 含义 | 不能据此推断 |
| --- | --- | --- |
| 首个可见文本减开始时间 | 用户等到第一段文字所需时间 | 请求一定已经完成 |
| 终态减开始时间 | 模型请求阶段的观测耗时 | 文件操作已执行 |
| 渲染结束减终态 | 客户端处理开销的一部分 | 服务端推理慢 |

若响应只有工具调用，没有可见文本，首个可见文本的时间应记录为缺失。写成零会使数字看起来异常优秀，掩盖“并未输出文字”的事实。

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

### 5.1 第二个实验 · 对照截断、用户取消和正常结束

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

### 5.2 知识地图与分层练习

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

**基础题**　两条连续请求都出现 `contentIndex = 0`，可以把它们拼成同一段吗？同一次请求出现两个 `toolcall_end`，能否推出发生了两次文件访问？

**追踪题**　某段日志记录为 `start → text_start → text_delta → error`。操作者看到了前半句，应用却没有任何失败提示。应该依次检查哪几处逻辑？

**设计题**　现在需要给界面和审计模块同时提供事件。一个消费者每 16 毫秒绘制一次，另一个每 500 毫秒批量提交记录。如何既避免数据丢失又避免将文件内容写入审计日志？

<details>
<summary>答案与工程判断</summary>

不同请求复用块索引很正常。用请求标识和块索引组合定位，工具则额外使用调用 ID。两个完成块只能证明产生了候选调用，需要另外核验执行记录或外部操作。

追踪错误时先检查流消费端是否处理 `error`，再检查 `result().stopReason` 和错误消息是否传给界面，最后检查界面在存在部分文本时是否错误地把它当作完整回答。已经显示的片段可以保留，但要明确标记未完成。

流由单个消费者读取，再向模块分发。界面可以合并同一索引的预览更新，终态需确保送达。审计模块保存序号、事件类型、耗时和状态等必要字段，避免复制原始消息和参数。若审计要求每一条都可靠保留，要给队列设限，定义积压时等待、持久化或明确报错的策略。不能简单丢弃终态事件。

</details>

### 6. 阶段验收与下一步

提交两份证据。一份是路由测试，证明同名模型能命中正确服务。另一份是成功与失败两条事件轨迹，标出第一个可见文本、完整调用块、响应终态、调用 ID 和请求次数。用一句话解释为什么 `toolUse` 结束的响应仍然没有读取文件。

下一阶段接入 `Agent`。追踪同样的 `read-1`，观察它如何从模型的意图变成一次真正执行的函数调用，再进入下一次请求。

---

[上一节 · 第 02 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/01-architecture.md#lesson-02) · [总览](README.md) · [下一节 · 第 05 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-05)
