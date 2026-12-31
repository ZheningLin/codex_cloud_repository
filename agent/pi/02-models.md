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

# 第 03 讲：多模型统一抽象

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第二阶段 · 模型如何接入 Pi  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★☆☆

---

## 0. 本讲导读

上一讲结束时，我们已经写出了一个会自己读取 `package.json` 的小程序。还记得把工具表交给循环的那一行吗？

```typescript
const task = await run("查版本", inspectVersion, makeTools("^6.0.0"))
```

现在，同事给你两家模型服务，分别叫 `lab-a` 和 `lab-b`。巧的是，它们都提供一个叫 `reader` 的模型。

同事提了一个要求。

> 项目文件、读取工具和运行循环都不要改。今天用 B 检查依赖，明天切到 A。换完以后，还是只读一次文件。

你先改了模型选择框，试了两次。

```text
选择 lab-b/reader    →    ^6.0.0
选择 lab-a/reader    →    ^6.0.0
```

两次答案都正确。**你能证明第二次运行的两次模型请求都到了 A 吗？**

这个问题把上一讲的实验往前推了一步。上一讲改变文件内容，观察答案是否改变。本讲先保持文件内容不变，只改变服务选择，观察请求到底由谁接收。

请带着下面几个问题读代码。

- 上一讲只有一个 `Model` 函数，为什么 Pi 又需要 `Provider` 和 `Models`？
- 两个模型同名，程序应该保存哪个值来恢复用户的选择？
- 一个服务把参数放在 JSON 字符串里，另一个直接给出对象，`run` 要跟着改吗？
- 第二次请求怎样告诉模型，这份文件就是它刚才要求读取的那份？
- 服务已经返回完整的工具参数，为什么本地读取次数还可能为零？

### 0.1 学习目标

完成本讲后，你应该能够：

- [ ] 解释第 02 讲的模型函数和 pi-ai 的模型描述对象各自负责什么。
- [ ] 用 `provider` 和 `id` 找到目标模型，解释 `api` 在哪里参与分发。
- [ ] 将同一组调用及结果映射到两种协议，并追踪调用 ID。
- [ ] 把第 02 讲的上下文转换成 Pi 的消息与工具声明，保留原始助手消息。
- [ ] 用同一个调用接口切换两个模拟模型，以接收端记录验证选择。
- [ ] 通过 `createProvider` 装配自己的服务，区分目录查找失败、请求失败和截断。
- [ ] 证明模型切换时，原来的 `run`、`dispatch` 和 `read` 都能保持不变。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 回到最小 Agent，找出模型接入的位置 | 10 min |
| 第二部分 | 分清模型、服务、协议，对照两种工具消息 | 20 min |
| 第三部分 | 设计适配函数，把两轮请求接起来 | 20 min |
| 第四部分 | 手推生命周期和调用计数 | 10 min |
| 第五部分 | 沿五个阅读点核对 Pi 源码 | 20 min |
| 第六部分 | 两个实验、故障推演和复盘 | 40 min |

### 0.3 从上一讲带走三个文件

如果已经按本阶段开头的说明创建了 `model-lab`，直接在这个目录继续。单独阅读本讲时，可以按下面的方式准备。建议用 Node.js 24，最低 22.19。首次安装需要网络，之后主实验可以离线运行。

```bash
mkdir model-lab
cd model-lab
npm init -y
npm install --ignore-scripts --save-exact @earendil-works/pi-ai@1.12.0 @earendil-works/pi-schema@1.12.0 @earendil-works/pi-agent-core@1.12.0
```

从[第 02 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/01-architecture.md#lesson-02)的 `mini-pi` 复制下列三个文件。如果两个目录并排放置，可在 `model-lab` 中执行 `cp ../mini-pi/{types,tools,agent-loop}.mts .`（Bash）。后三个文件随本讲逐步写出。

```text
model-lab/
├── types.mts          原样保留消息和 Model 函数类型
├── tools.mts          原样保留 read、makeTools、dispatch
├── agent-loop.mts     原样保留 run
├── 03-adapter.mts     第 5 节，向循环提供可调用的模型函数
├── 03-routing.mts     第 9 节实验一，两个同名模型
└── 03-provider.mts    第 9 节实验二，装配自己的 Provider
```

**阅读建议**　先按第 1–2 节弄清楚要替换哪个函数。第 3 节第一次阅读时抓住工具 ID、参数和结果的对应关系即可，协议细节可在实验完成后回看。第 5 节和第 9 节给出需要保存的完整文件，其余片段用于推演和读源码。

本讲直接使用 pi-ai 和 pi-schema。pi-agent-core 供同目录后续实验使用。我们会复用自己写的循环，便于看清这一讲究竟替换了哪一层。

---

# 1. 从上一讲的一行代码开始

## 1.1 如果我只换模型，哪些代码会跟着变？

打开 `agent-loop.mts`。先把注意力放在下面这一小段。

```typescript
const context: Context = { history: [...history], names: [...tools.keys()] }
const action = await model(context.history, context.names)
history.push(action)
if ("text" in action) return { answer: action.text, turn, history }
const result = await dispatch(action, tools)
history.push(result)
```

试着在这里找下面四样东西。

1. 模型在哪台服务器上？
2. 请求应该发给哪个服务？
3. 工具参数用字符串还是对象传输？
4. 返回消息里的停止原因叫什么？

一项都找不到。循环只依赖一个约定。

```typescript
type Model = (
  history: Context["history"],
  names: Context["names"]
) => Promise<Call | Reply>
```

上一讲的 `inspectVersion` 实现了这个约定。现在我们需要另一个实现，里面可以使用 pi-ai，但交给 `run` 的结果仍然只有两种。

| 第几次决定 | 返回给 `run` 的值 | 循环接下来做什么 |
|---|---|---|
| 第一次 | `{ role: "assistant", id: "r1", name: "read", path: "package.json" }` | 调用本地工具，保存结果 |
| 第二次 | `{ role: "assistant", text: "^6.0.0" }` | 返回答案，停止 |

先画出我们想要的调用方式。此处只用于说明设计，第 5 节才会实现 `bindModel`。

```typescript
const task = await run("查版本", bindModel("lab-b"), makeTools("^6.0.0"))
```

从 B 切到 A，调用方只改 `"lab-b"` 这个值。模型 ID 在本例中固定为 `reader`。换服务发生在两次独立运行之间，同一次任务的两轮请求交给同一家。

## 1.2 为什么不把分支写进循环？

设想你先按下面的方式接入两家服务。这是一段故意省略实现的伪代码。

```typescript
if (provider === "lab-a") {
  const raw = await sendA(history)
  // 这里要判断工具调用、解析字符串参数、拼接回答
} else {
  const raw = await sendB(history)
  // 这里又要识别另一种消息结构
}
```

第一天，你只需要处理文本。第二天，两个分支都要支持工具。第三天，用户希望保留上次读取的结果，两个分支还得各自学会重建工具历史。等终端和编辑器都要使用这段逻辑时，同一个问题会出现好几次。

我们可以把变化隔离在一个函数里。`bindModel` 接收服务名，返回一个符合上一讲约定的函数。返回的函数会记住刚才选的是哪一家服务。

```mermaid
flowchart LR
    L[第 02 讲的 run] -->|history 和 names| F[bindModel 返回的函数]
    F -->|模型描述与上下文| P[pi-ai]
    P --> A[服务 A]
    P --> B[服务 B]
    A --> P
    B --> P
    P -->|统一助手消息| F
    F -->|Call 或 Reply| L
    L --> D[原来的 dispatch]
    D --> R[原来的 read]
    R -->|Result| L
```

图里有两个看起来都像回路的地方。右侧一来一回是**一次模型请求**，左侧 `run` 收到 `Call` 后执行工具，才有机会开始**下一轮决策**。按这里的参数设计，发请求的代码拿不到本地 `read` 的函数引用。这种职责划分无法提供进程级安全隔离。

## 1.3 如何证明我们换对了模型？

把上一讲的两份清单拿回来，做三次独立运行。用 `A/B` 表示两家服务从实验开始到现在分别收到多少次模型请求。

| 运行 | 服务 | 声明值 | 哪个条件改变了 | 应检查的事实 |
|---|---|---|---|---|
| 第一次 | B | `^6.0.0` | 建立基线 | B 收到两次请求，实际读取一次 |
| 第二次 | A | `^6.0.0` | 只换服务 | 内容不变，新增请求全到 A |
| 第三次 | B | `5.8.3` | 与第一次相比只换文件 | B 根据新结果给出新值 |

先别看答案，写出三次运行后的累计计数。许多路由错误只有在第二行才会暴露。如果所有请求都发给 B，用户看到的三个字符串依然可能全部正确。

---

# 2. Model、Provider、Models 和 API 分别是什么？

## 2.1 为什么同样是 Model，这次却不能直接调用？

先把两个同名概念分开。第 02 讲给 `Model` 取的是一个函数类型的名字，可以直接 `await model(history, names)`。pi-ai 的 `Model` 是描述某个模型的**数据对象**。找到它以后，还要把它交给集合上的请求方法。

```typescript
// 示意。假设集合已注册目标服务，input 是 Pi 的 Context。
const selected = models.getModel("lab-b", "reader")
if (!selected) throw Error("目录里没有这个模型")
const answer = await models.completeSimple(selected, input)
```

第一个调用同步查目录，最后一个调用才开始请求。第 5 节用 `MiniModel` 为上一讲的函数类型起别名，免得把描述对象当作函数。

在 `pi-ai` 中，应用持有一个 `Models` 集合。你向它注册服务，再找到模型对象，最后带着对象和上下文调用模型。这四个名字对应不同的职责。

| 概念 | 入口 | 回答的问题 |
| --- | --- | --- |
| Models | `createModels()` 返回的集合 | 本应用当前配置了哪些服务？ |
| Provider | `model.provider` 对应的注册对象 | 谁提供模型目录、认证和请求入口？ |
| Model | `id`、`input`、`contextWindow`、`maxTokens` 等 | 这次使用哪个模型，它声明哪些能力和限制？ |
| API | `model.api` 以及 Provider 的实现表 | 使用哪种请求与响应协议？ |

同一个协议可以被多个服务采用。同一个服务也可以按模型分配不同的协议。切换服务时，即便输入文本完全相同，图片支持、工具参数约束、上下文窗口和停止原因都值得重新检查。

用一个具体的反例来检查理解。`lab-b` 的两种模型可以使用两套协议，`lab-a` 和 `lab-b` 又可能共同采用同一种协议。因此规则“看服务名就能推断 API”并不可靠。

## 2.2 一份带歧义的目录

用三张便签代表本地模型目录。下面只写与选择有关的字段，模型和网关名称都是教学假设。

| provider | id | api | 可接收输入 |
| --- | --- | --- | --- |
| lab-a | reader | openai-responses | 文本、图片 |
| lab-b | reader | anthropic-messages | 文本 |
| lab-b | reader-plus | openai-responses | 文本、图片 |

先看左两列。应用指定 `lab-b/reader`，集合就能定位第二行。再看第三列。这个模型要走 `anthropic-messages` 协议，不能套用第三行的请求格式。最后看第四列。如果用户贴了一张含版本号的截图，第二行声明的输入类型不包含图片。即使网关能够成功认证，本次选择仍有问题。

假设你负责做一个“模型切换”按钮。你需要同时显示服务名与模型名，保存时也应保留这两个字段。只保存 `reader`，应用重启后按目录顺序寻找第一个匹配项，就有可能将项目文件交给错误的服务。目录功能还要处理模型下线和权限变化。上一次成功解析的名字不能代替本次检查。

## 2.3 从需求做反向选择

假设产品要求“使用 lab-b，读取截图中的声明值”。先按业务授权缩小到 lab-b，再按输入能力排除纯文本模型，最后才比较剩余候选。若没有能处理图片的选项，向用户说明缺失能力。直接丢掉图片后再让模型猜版本，会把一次明确的输入错误变成一次难排查的质量问题。

---

# 3. 同一次文件读取，为什么会有两种写法？

现在把第 02 讲的项目 B 拿回来。这里的项目 B 指声明值为 `^6.0.0` 的文件样本，与模拟服务 `lab-b` 是两个独立的选择。用户只问了一句话。

> TypeScript 声明版本？

模型请求读取 `package.json`，工具返回文件内容，模型回答 `^6.0.0`。

同事在调试第二次模型请求。使用 OpenAI Responses 时，他在请求里找到了一个叫 `function_call_output` 的条目。切换到 Anthropic Messages 后，这个条目消失了，取而代之的是第二条 `user` 消息。

用户只问了一次，为什么会出现两条 `user`？那个工具结果去了哪里？

要回答这两个问题，我们需要弄清楚**同一份数据在谁的手里，经历了哪些转换**。

## 3.1 先从第 02 讲的四条消息出发

上一讲的 `run` 结束时，`history` 里有四条消息。沿用当时的字段名，把数组完整展开。

```json
[
  {"role":"user","text":"TypeScript 声明版本？"},
  {"role":"assistant","id":"r1","name":"read","path":"package.json"},
  {
    "role":"toolResult",
    "toolCallId":"r1",
    "text":"{\"dependencies\":{\"typescript\":\"^6.0.0\"}}",
    "isError":false
  },
  {"role":"assistant","text":"^6.0.0"}
]
```

先用纸盖住最后一条回答。

剩下的三条消息，正是第二次请求需要的历史。第一条说明用户想知道什么，第二条说明助手请求了什么，第三条给出执行结果。

如果要替换模型服务，下面三件事都应该保留下来。

1. 请求的工具叫 `read`，传入的路径是 `package.json`。
2. 本地读取成功，返回的是这份清单的原文。
3. 这份结果属于调用 `r1`。

至于某个服务用什么字段表示路径、调用编号写在哪里、结果要放进哪种消息，可以由负责该协议的代码处理。我们把这部分代码称为**协议适配器**。

```mermaid
flowchart LR
    A["Agent Loop"] -->|"问题、工具声明、历史"| P["pi-ai 的统一类型"]
    P -->|"编码请求"| O["OpenAI Responses 适配器"]
    P -->|"编码请求"| C["Anthropic Messages 适配器"]
    O -->|"解读响应"| P
    C -->|"解读响应"| P
    P -->|"助手消息及内容块"| A
```

图中画了两条可选路径。下面做两次独立推演，每次从头到尾使用同一种协议，观察同一个任务如何完成。

## 3.2 从一条 Call 到一个 ToolCall 内容块

回忆上一讲的模型接口。

```typescript
type Model = (
    history: Context["history"],
    names: Context["names"]
) => Promise<Call | Reply>
```

这个教学接口规定，模型一次只能给出一个调用，或者一条回答。

假如模型想先说“我来检查清单”，紧接着请求读取文件，应该返回 `Call` 还是 `Reply`？

单选就有些不够用了。Pi 允许一条助手消息的 `content` 包含多个不同类型的块。下面是助手消息的**字段示意**，省略了模型身份、用量和时间戳等必填信息。

```json
{
  "role": "assistant",
  "content": [
    {"type":"text","text":"我来检查清单。"},
    {
      "type":"toolCall",
      "id":"r1",
      "name":"read",
      "arguments":{"path":"package.json"}
    }
  ],
  "stopReason": "toolUse"
}
```

沿着第二个块看三个变化。

- `id` 和 `name` 从助手消息顶层移到了调用块上。如果有两个调用，每个块都能保存自己的编号。
- `path` 移到了 `arguments` 对象里。换成搜索工具时，这个位置可以放 `query` 等参数，助手消息的结构仍然适用。
- 普通文字与工具请求可以同时出现。只取 `content[0].text` 会读到“我来检查清单”，漏掉后面的读取请求。

这时，上一讲的 `"text" in action` 应该如何改写？

下面是适用于 Pi 类型的 TypeScript 片段。它接收一条已经构造好的助手消息，提取其中的调用块。

```typescript
import type { AssistantMessage } from "@earendil-works/pi-ai"

function getCalls(message: AssistantMessage) {
    return message.content.filter(block => block.type === "toolCall")
}
```

对刚才的例子，函数会取到一个调用块。它只负责查找。响应是否完整、参数是否有效、工具是否允许执行，还需要运行时判断。

对照 [AssistantMessage 的 content 定义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L617-L641) 与 [ToolCall 的字段](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L470-L483)。前者说明一条消息能装什么，后者说明每次调用要保留什么。

## 3.3 第一次请求：怎样把问题和读取能力交给模型？

下面只保留一次纯文本读取，去掉刚才那句“我来检查清单”。

第 02 讲把 `["read"]` 交给 `inspectVersion` 就够了，因为我们自己写的函数已经知道该传入一个路径。通用模型还需要知道这个工具能做什么，以及怎样提供参数。

下面是一份完整的工具声明。它符合本例使用的 [pi-ai Tool 接口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L808-L813)。

```json
{
  "name": "read",
  "description": "读取指定文件",
  "parameters": {
    "type": "object",
    "properties": {"path": {"type": "string"}},
    "required": ["path"]
  }
}
```

试着在里面找出真正访问文件的函数。你会发现，模型只需要看到操作说明和参数约束。`read` 的实现仍然留在本地。

**第一次请求发出时，这两个协议怎样表示用户问题？**

下文的请求片段取自 Pi v1.12.0 对本地样本的编码结果。用模拟响应走通了两个适配器，没有连接真实服务。片段只展示相关的 JSON 字段，省略模型名、生成参数和其他选项，不能单独当作完整 HTTP 请求发送。

OpenAI Responses 将用户输入放入 `input` 数组。观察文本块的类型。

```json
{
  "input": [
    {
      "role": "user",
      "content": [{"type":"input_text","text":"TypeScript 声明版本？"}]
    }
  ]
}
```

Anthropic Messages 使用 `messages` 数组。本例传给 Pi 的用户正文是字符串，因此这条路径可以直接保留字符串。

```json
{
  "messages": [
    {"role":"user","content":"TypeScript 声明版本？"}
  ]
}
```

两份请求还会各自带上 `tools`。把工具声明的关键字段并排放好。

| 检查内容 | OpenAI Responses | Anthropic Messages |
| --- | --- | --- |
| 这项工具叫什么 | `tools[0].name = "read"` | `tools[0].name = "read"` |
| 工具有何用途 | `tools[0].description` | `tools[0].description` |
| 参数约束放在哪里 | `tools[0].parameters` | `tools[0].input_schema` |
| 哪个字段指定必填参数 | `parameters.required` | `input_schema.required` |

在 [Responses 的函数工具转换](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L502-L516) 中还能看到 `type: "function"`。再看 [Messages 的工具转换](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L1853-L1877)，找到 `input_schema`。

请注意时间顺序。此时两边都知道有一个 `read`，但调用编号还没有出现。我们只登记了一项能力，尚未发生读取。

## 3.4 第一次响应：模型怎样提出同一个工具请求？

接下来，两个模拟服务都决定调用 `read`。下面展示的是**完整调用所包含的关键字段**。为了方便对照，把流式传输的片段合并后再看。第 04 讲再讨论这些片段如何到达。

**OpenAI Responses 的函数调用项**

```json
{
  "type": "function_call",
  "id": "fc_r1",
  "call_id": "r1",
  "name": "read",
  "arguments": "{\"path\":\"package.json\"}",
  "status": "completed"
}
```

这里有两个很像的字段。

| 字段 | 本例的值 | 用途 |
| --- | --- | --- |
| `id` | `fc_r1` | 标识这一个输出项 |
| `call_id` | `r1` | 将函数调用与稍后返回的执行结果配对 |

另一个细节藏在 `arguments`。外层 JSON 解析完成后，它仍然是一个字符串。适配器需要取得字符串表示的参数对象，才能让运行时读取 `arguments.path`。

**Anthropic Messages 的工具调用块**

```json
{
  "type": "tool_use",
  "id": "r1",
  "name": "read",
  "input": {"path":"package.json"}
}
```

这里的 `id` 直接承担调用关联的作用，完成块的 `input` 已经是对象。若看原始事件，期间仍有可能收到分段的 JSON 字符串。

本例特意使用简短的模拟编号 `r1`、`fc_r1`，便于沿用上一讲的记录。真实集成应保留服务给出的标识。

**转换成 Pi 的 ToolCall 后，两个 ID 还一样吗？**

打开 [Responses 的调用块构造逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L600-L609)，其中有这样一行源码。

```typescript
id: `${item.call_id}|${item.id}`,
```

Pi 将两个标识一起保存在调用块里。本例得到 `r1|fc_r1`。当历史需要重新发给同一个模型时，适配器就有机会恢复这两个值。

再对照 [Messages 的调用块构造逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L912-L925)，对应的行是：

```typescript
id: event.content_block.id,
```

把两份结果各自的 `content[0]` 打开。下面是相同模拟任务经过两个适配器后得到的实际调用块，第一行为 Responses，第二行为 Messages。

```text
{ type: "toolCall", id: "r1|fc_r1", name: "read", arguments: { path: "package.json" } }
{ type: "toolCall", id: "r1",       name: "read", arguments: { path: "package.json" } }
```

两行都能通过 `call.arguments.path` 取得同一个文件名。它们的编号格式仍有差异。

**对运行时来说，最安全的做法是把整个 `call.id` 当作这次调用的编号，原样交给结果消息。** 只有了解协议的适配器才需要判断其中的各个部分如何使用。

## 3.5 本地执行：工具结果应该带哪个 ID？

回到上一讲的 `dispatch`。当时我们已经写过这个赋值。

```typescript
toolCallId: call.id
```

到了 Pi，还是同一个道理。执行完 `read("package.json")`，运行时生成一条独立的 [ToolResultMessage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L672-L687)。以下是 Responses 路径下的消息样本，`timestamp` 用示例值表示。

```json
{
  "role": "toolResult",
  "toolCallId": "r1|fc_r1",
  "toolName": "read",
  "content": [
    {
      "type": "text",
      "text": "{\"dependencies\":{\"typescript\":\"^6.0.0\"}}"
    }
  ],
  "isError": false,
  "timestamp": 2
}
```

如果换成刚才的 Messages 路径，`toolCallId` 就是 `"r1"`。

比较第 3.1 节的原型，原来 `result.text` 里的文件原文，现在放在一个文本块中。本例可以通过 `result.content[0].text` 取得它。

注意，读取函数返回的是整份样本。`^6.0.0` 只是其中一个字段。现在如果直接把整个 `text` 显示给用户，用户拿到的会是一段 JSON。我们还需要把它交给模型，让模型依据原始问题作答。

## 3.6 第二次请求：调用和结果如何重新配对？

这一节是两种协议最值得对照的地方。先保持原始问题不变，把刚刚完成的调用和工具结果都带上。来看两个适配器实际生成的历史字段。

**OpenAI Responses**

```json
{
  "input": [
    {
      "role": "user",
      "content": [{"type":"input_text","text":"TypeScript 声明版本？"}]
    },
    {
      "type": "function_call",
      "id": "fc_r1",
      "call_id": "r1",
      "name": "read",
      "status": "completed",
      "arguments": "{\"path\":\"package.json\"}"
    },
    {
      "type": "function_call_output",
      "call_id": "r1",
      "output": "{\"dependencies\":{\"typescript\":\"^6.0.0\"}}"
    }
  ]
}
```

先看第二项。在 [Responses 的历史编码逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L395-L440) 里，下面这行恰好与第一次接收调用时的拼接相对应。

```typescript
const [callId, itemIdRaw] = toolCall.id.split("|");
```

将 `"r1|fc_r1"` 代进去，`callId` 为 `"r1"`，`itemIdRaw` 为 `"fc_r1"`。本例回到同一个模型，输出项的标识也符合函数调用项的要求，因此两个字段都保留了。

接着看第三项。编码结果时，[适配器只取调用编号](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L452-L468)。

```typescript
const [callId] = msg.toolCallId.split("|");
const output = convertToolResultOutput(model, msg.content);
```

于是 `function_call.call_id` 和 `function_call_output.call_id` 都等于 `"r1"`，两项配对成功。`"fc_r1"` 标识的是第二项本身，不能拿来替代第三项里的 `call_id`。

**Anthropic Messages**

```json
{
  "messages": [
    {"role":"user","content":"TypeScript 声明版本？"},
    {
      "role": "assistant",
      "content": [
        {
          "type": "tool_use",
          "id": "r1",
          "name": "read",
          "input": {"path":"package.json"}
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "r1",
          "content": "{\"dependencies\":{\"typescript\":\"^6.0.0\"}}",
          "is_error": false
        }
      ]
    }
  ]
}
```

先看第二条消息中的 [tool_use 块](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L1680-L1695)。与上一份请求对应的位置相比，参数对象直接出现在 `input` 中。

再看第三条消息。打开 [convertToolResult](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L1538-L1545)，找到四个字段。

```typescript
return {
    type: "tool_result",
    tool_use_id: msg.toolCallId,
    content: convertContentBlocks(content),
    is_error: msg.isError,
};
```

`tool_use.id` 和 `tool_result.tool_use_id` 都是 `"r1"`。在这个纯文本样本里，[convertContentBlocks](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L176-L180) 把文本块整理成一个字符串。

最后，适配器将这些结果块[放进 user 角色的消息](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L1704-L1727)，紧接在包含调用的助手消息之后。

现在可以回答开头的问题了。第一次出现 `user`，里面是人提出的问题。第二次出现 `user`，里面是运行时交回的 `tool_result`。如果对这一份请求直接统计 `role === "user"`，会把用户的提问次数从一次算成两次。

## 3.7 第二次响应：两个协议怎样回到同一条回答？

假设第二次响应只包含版本声明值。下面把上游响应中与文字和结束原因有关的字段摘出来。这里展示的是汇总后的结构示意，实际适配器从事件中逐步取得这些信息。

| 观察位置 | OpenAI Responses | Anthropic Messages |
| --- | --- | --- |
| 包含回答的内容 | `message` 输出项中的 `output_text` 块 | 助手消息中的 `text` 块 |
| 正文 | `"^6.0.0"` | `"^6.0.0"` |
| 上游结束标志 | `status = "completed"` | `stop_reason = "end_turn"` |
| Pi 得到的停止原因 | `stop` | `stop` |

两种路径最终都能从 Pi 助手消息中取出下面这些字段。实际消息还保留各自的模型身份、用量等信息。

```json
{
  "role":"assistant",
  "content":[{"type":"text","text":"^6.0.0"}],
  "stopReason":"stop"
}
```

这里有一个容易忽略的问题。第一次 Responses 返回调用时，整个响应的 `status` 也是 `"completed"`。为什么第一次需要继续，第二次却可以回答用户？

先读 [Responses 的状态映射](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L934-L944)，再看[检查内容块的分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/openai-responses-shared.ts#L701-L711)。

```typescript
if (output.content.some((b) => b.type === "toolCall") && output.stopReason === "stop") {
    output.stopReason = "toolUse";
}
```

第一次响应正常完成，且包含工具调用块，适配器把 `stop` 调整成 `toolUse`。第二次只有文本，保留 `stop`。Anthropic 则在[停止原因映射](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/anthropic-messages.ts#L1881-L1891)中将 `tool_use` 映射为 `toolUse`，将 `end_turn` 映射为 `stop`。

到这里，两次独立推演得到了相同的过程。

```text
第一次请求    用户问题和工具声明
第一次响应    toolUse，含 read 调用块
本地执行      读取清单，生成与调用配对的 toolResult
第二次请求    用户问题、助手调用、工具结果，仍带工具声明
第二次响应    stop，含文本 ^6.0.0
```

## 3.8 三个容易写错的地方

先不看答案，尝试指出每个错误最早在哪一层可以被发现。

**问题一**

`read` 需要一个参数对象。某个适配器先把 `{path:"package.json"}` 序列化为字符串，随后又将这个字符串序列化一次，填入 Responses 的 `arguments`。接收方对该字段做一次 JSON 解析后，能直接访问 `path` 吗？

**问题二**

应用收到 `r1|fc_r1`，为了和上一讲的日志保持一致，决定在保存结果时只写 `toolCallId: "r1"`。这样做会有什么问题？

**问题三**

同一条助手消息里请求了两次 `read`，分别读取 `package.json` 与 `tsconfig.json`。两条工具结果连续出现。转换成 Anthropic Messages 请求时，一定会新增两条 `user` 消息吗？怎样判断两份结果有没有串？

<details>
<summary>点击查看推演过程</summary>

第一题，解析一次只能解除最外面那次序列化，得到的仍然是字符串。可以在协议转换处检查 `typeof JSON.parse(argumentsText)` 及解析后的实际字段。这个例子的正确结果应是带 `path` 的对象。进一步到运行时，还需要验证参数是否满足工具约束。

第二题，在 Pi 的历史中，调用记录的 ID 仍是 `r1|fc_r1`，而结果只剩 `r1`。两者已经无法按原值匹配。保存结果时采用 `toolCallId: call.id`，把拆分工作交给目标协议适配器。

第三题，查看前面的结果编码循环。连续两条 `toolResult` 可以放进同一条 `user` 消息，成为两个 `tool_result` 块。先按 `tool_use_id` 回查对应调用，再核对调用的 `input.path` 与结果正文。两个调用都叫 `read`，仅核对名称无法发现内容错配。

</details>

回到模型切换这个需求。Agent Loop 需要认识的是助手消息、调用块和配对结果。不同协议的参数表示、调用编号和消息排列由适配器处理。下一节把这些转换放回完整的模型调用路径，看看程序如何找到对应的适配器。

---

# 4. 模型层的总体架构

## 4.1 pi-ai 接手哪一段工作？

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

## 4.2 三种常见的接入需求

| 变化 | 首先检查的地方 | 应当保留的调用方行为 |
| --- | --- | --- |
| 同一个服务上线新模型 | 模型目录与能力元数据 | 原有业务消息和工具结构继续可用 |
| 内部网关兼容已有协议 | Provider、认证、端点、配置项 | 通过一个入口选择目标并发送上下文 |
| 上游发明了新的事件格式 | 协议编码器和事件翻译 | 消费端依然收到统一事件 |

一次改动可能跨过多列。例如“兼容”网关只支持普通文本，却拒绝带工具调用 ID 的历史。应把工具往返加入测试，避免以文本连通代替整个接入验证。

## 4.3 在两种接口之间，谁做翻译？

第 3 节的例子里，pi-ai 已经能为不同供应商转换请求。为什么我们还要写一个 `03-adapter.mts`？

把数据传递的边界拆成两层就容易理解了。

```text
第 02 讲的 Message、Context、Call、Reply
                ↕ 由本讲的 bindModel 转换
Pi 的 Context、Message、AssistantMessage
                ↕ 由特定 API 实现转换
上游协议规定的请求和响应
```

下面是一次读取在这两层之间的变化。假设使用的是本地模拟服务，调用编号为 `r1`。

| 时刻 | 表示 | 谁可以做下一步 |
|---|---|---|
| 用户刚提交问题 | `{ role: "user", text: "查版本" }` | 适配函数将 text 放进 Pi 的 content |
| 收到助手消息 | `content[0].type` 为 `toolCall`，停止原因为 `toolUse` | 适配函数核对参数，保留原始消息 |
| 决定交给循环 | `{ role: "assistant", id: "r1", name: "read", path: "package.json" }` | `run` 将它交给 `dispatch` |
| 读取完成 | `{ role: "toolResult", toolCallId: "r1", text: "...", isError: false }` | 下一次进入适配函数，转换成带内容块的工具结果 |
| 第二次请求结束 | `stopReason` 为 `stop`，唯一的块为 `text` | 返回 `Reply`，原循环结束 |

### 自测：新增一种服务，改哪一层？

假设新服务兼容现有协议，但需要一组新凭据。你会改 `run`、`bindModel`，还是增加 Provider 配置？

<details>
<summary>展开推演</summary>

先注册新的 Provider，配置目录、认证和端点。若它提供同名 reader，且支持相同的内容块组合，现有适配函数可以继续使用。若模型 ID 不同，要把固定的 reader 改成可传入的选项。若新模型可能一次返回两项工具调用，就连上一讲的 `Call | Reply` 也表达不了这份信息。要先决定怎样扩充消息与调度接口，不能简单丢掉第二个调用。

</details>

---

# 5. 动手实现：让上一讲的循环能调用 pi-ai

## 5.1 先决定哪些信息交给模型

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

## 5.2 先写出适配函数的骨架

如果把所有转换细节暂时藏起来，整个函数只做四件事。先读这段伪代码，无需保存。

```typescript
function bindModel(provider): MiniModel {
  let previous
  return async (history, names) => {
    const selected = 查找目标模型(provider, "reader")
    const input = 准备请求(history, names, previous)
    const answer = await models.completeSimple(selected, input)
    return 验证响应并交还决定(answer)
  }
}
```

**为什么存在两层函数？** 外层在任务开始时选定服务，内层在每轮被 `run` 调用。外层变量 `previous` 可以跨越这两轮，在下一次请求中复用第一轮收到的完整消息。这里会保存至多一条调用消息，每次运行都要重新调用 `bindModel`。

假设用一个全局变量保存 `previous`，任务 A 刚读完，任务 B 随即覆盖它。两个任务都叫 `r1`，仅比较 ID 很可能什么也发现不了。把记录放进各自的闭包，可以避免这次误配。

## 5.3 明确这个小程序能接受哪些响应

上一讲的脚本模型直接给出一个类型正确的决定。现在我们需要亲自检查返回值。先把判断条件写成一张表。

| 消息中的块 | 停止原因 | 本讲的处理 |
|---|---|---|
| 单个文本块 | `stop` | 返回 `Reply` |
| 单个工具块 | `toolUse` | 核对工具名、路径、调用 ID 和轮次后返回 `Call` |
| 看似完整的工具块 | `length` | 拒绝派发，不能把截断响应当作完整指令 |
| 文本与工具块并存 | `toolUse` | 当前原型无法无损表示，明确报错 |
| 任意内容 | `error` 或 `aborted` | 不再产生新动作，向上层报告失败 |

这里只为第二讲的查询任务写一个范围明确的实现。它接受一条用户输入和至多一次 `read("package.json")`，不负责多轮追问、并发或任意工具。这些限制来自本讲原型。Pi 的消息类型允许多个内容块，下一讲会用到这种能力。

## 5.4 写出完整的 `03-adapter.mts`

新建文件，把下面这段代码完整保存。先找到 `models.getModel` 与 `models.completeSimple`，然后读它们之间的消息转换，最后再看响应出口。

```ts
import { createModels, type AssistantMessage, type Context } from "@earendil-works/pi-ai"
import { obj, str } from "@earendil-works/pi-schema"
import type { Model as MiniModel } from "./types.mts"

export const models = createModels()
const readSpec = {
  name: "read",
  description: "读取项目清单",
  parameters: obj({ path: str() })
}

export function bindModel(provider: string): MiniModel {
  let previous: AssistantMessage | undefined
  return async (history, names) => {
    const model = models.getModel(provider, "reader")
    if (!model) throw Error("未找到模型 " + provider + "/reader")
    const user = history[0]
    if (user?.role !== "user") throw Error("缺少用户输入")
    const input: Context = {
      systemPrompt: "只报告声明值。",
      tools: names.includes("read") ? [readSpec] : [],
      messages: [{ role: "user", content: user.text, timestamp: 1 }]
    }

    if (history.length === 3) {
      const [, call, result] = history
      const saved = previous?.content[0]
      if (!previous || saved?.type !== "toolCall" ||
          call.role !== "assistant" || !("id" in call) ||
          call.id !== saved.id || call.name !== saved.name ||
          call.path !== saved.arguments.path ||
          result.role !== "toolResult" || result.toolCallId !== call.id) {
        throw Error("调用与结果不匹配")
      }
      input.messages.push(previous, {
        role: "toolResult", toolCallId: call.id, toolName: call.name,
        content: [{ type: "text", text: result.text }],
        isError: result.isError, timestamp: Date.now()
      })
    } else if (history.length !== 1) {
      throw Error("练习只支持一次读取")
    }

    const answer = await models.completeSimple(model, input)
    const part = answer.content[0]
    if (answer.content.length === 1) {
      if (answer.stopReason === "stop" && part?.type === "text") {
        return { role: "assistant", text: part.text }
      }
      if (answer.stopReason === "toolUse" && part?.type === "toolCall" &&
          history.length === 1 && part.id && part.name === "read" &&
          names.includes("read") && part.arguments.path === "package.json") {
        previous = answer
        return { role: "assistant", id: part.id, name: part.name, path: part.arguments.path }
      }
    }
    throw Error(answer.errorMessage ?? "不支持的响应：" + answer.stopReason)
  }
}
```

## 5.5 哪几行值得停下来？

### 位置一：`names.includes("read")`

上一讲把工具表的键交给脚本就够了。现在要把名字扩展成说明和参数约束。`obj({ path: str() })` 告诉服务需要一个含字符串路径的对象。它没有授予任何文件访问权限。

把 `read` 从注册表移除，输入里的 `tools` 会变成空数组。即使模拟响应仍然请求读取，出口的 `names.includes("read")` 也会阻止这次调用。真实应用还应在工具执行处实施自己的权限规则。

### 位置二：`input.messages.push(previous, …)`

第一次只有用户问题。第二次历史长度为 3，依次是问题、调用和结果。为什么不直接把 `history` 传给 Pi？

```text
Mini 调用记录     id / name / path
Pi 助手消息       content / stopReason / provider / model / api / usage / timestamp …
```

丢掉的字段无法从扁平调用记录中可靠推回。保存原始响应，再校验这一轮历史里记录的调用和结果，可以把完整的助手消息放回正确位置。示例固定用户消息的时间戳为 1，便于对照；实际会话应保留原始创建时间。

### 位置三：`answer.content.length === 1`

这行让不支持的消息形状可见。试想模型先返回一段“我先看看文件”，随后才提出工具调用。如果程序只看第一个文本块，用户可能只得到一句计划。这里全部拒绝，等待以后有足够丰富的数据结构再处理。

## 5.6 现在能直接运行了吗？

运行 `node 03-adapter.mts` 应当正常退出且没有输出。这个模块建立模型集合并导出函数，还没有调用 `run`。继续在当前目录执行下面的探针。

```bash
node --input-type=module <<'JS'
import { bindModel } from "./03-adapter.mts"
const decide = bindModel("lab-b")
console.log(typeof decide)
try {
  await decide([{ role: "user", text: "查版本" }], ["read"])
} catch (error) {
  console.log(error.message)
}
JS
```

```text
function
未找到模型 lab-b/reader
```

这正是当前步骤的预期结果。创建闭包成功，第一次真正调用闭包时，集合中还没有注册 B。下一节先手推注册后的执行过程，第 9 节再让程序完整跑起来。

---

# 6. 从一次用户提问到两次模型请求

第二讲的程序已经能查到 TypeScript 的声明值。今天只换掉传给 `run` 的模型函数。

假设我们选的是 B 服务的 `reader`。把下面这行当作第 9 节实验的调用示意，先不用新建文件。

```ts
const task = await run("查版本", bindModel("lab-b"), makeTools("^6.0.0"))
```

请先猜三个数。

- 调用了几次 `bindModel`？
- 调用了几次 `models.getModel`？
- 调用了几次读取文件的函数？

如果你的答案是“一次、一次、一次”，请注意第二个问题。传给 `run` 的函数只创建了一次，循环却可以多次调用它。关键在于**查找模型的代码写在了哪一层函数里**。

## 6.1 完整时序图

```mermaid
sequenceDiagram
    actor U as 用户
    participant R as 第二讲的 run
    participant B as bindModel 返回的函数
    participant M as pi-ai 的 Models
    participant P as lab-b 的模拟服务
    participant T as 本地 dispatch 与 read
    U->>R: 查版本
    R->>B: 第一轮，history 有 1 条，names 是 read
    B->>M: getModel(lab-b, reader)
    M-->>B: 模型描述
    B->>M: completeSimple(model, context)
    M->>P: req-1，system 与 user
    P-->>M: 包含工具调用 r1 的响应流
    M-->>B: AssistantMessage，stopReason 为 toolUse
    B-->>R: Call，读取 package.json
    R->>T: dispatch(r1, tools)
    T-->>R: Result，关联 r1，正文为文件内容
    R->>B: 第二轮，history 有 3 条，names 仍是 read
    B->>M: 再次查找 lab-b 的 reader
    M-->>B: 模型描述
    B->>M: completeSimple(model, context)
    M->>P: req-2，前置消息、问题、调用和结果
    P-->>M: 包含声明值的响应流
    M-->>B: AssistantMessage，stopReason 为 stop
    B-->>R: Reply，正文为 ^6.0.0
    R-->>U: 返回回答、轮次和历史
```

图里有两种编号。为了方便讲解，我们把两次模型请求分别记为 `req-1` 和 `req-2`。它们是课堂笔记里的编号。工具调用 ID `r1` 则确实出现在消息里。

为什么要区分它们？

第一次请求产生了 `r1`，第二次请求又带上了 `r1`。如果把第二次请求中工具结果的 ID 改成 `r2`，它就再也对不上第一次发出的调用。

下面沿着这张图走一遍。每次跨过一条箭头，都检查接收方真正拿到了什么。

## 6.2 第一步：把两个同名模型装进一个集合

在第一次提问之前，先做一次配置。两份模型都叫 `reader`，分别属于 `lab-a` 和 `lab-b`。

```ts
import { models } from "./03-adapter.mts"
import { fauxProvider } from "@earendil-works/pi-ai"

const a = fauxProvider({ provider: "lab-a", models: [{ id: "reader" }] })
const b = fauxProvider({ provider: "lab-b", models: [{ id: "reader" }] })

models.setProvider(a.provider)
models.setProvider(b.provider)
```

这几行只示意注册动作，不要追加到第 5 节的文件，也不需要在第 9 节重复注册。完整实验会把同一操作放进 register 函数，并为每个模拟服务准备响应脚本。结合 [fauxProvider 的返回值](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L713-L736)，注意两个看起来很像的值。

| 表达式 | 数据 | 谁需要它 |
|---|---|---|
| `b` | 带有状态、脚本设置方法等成员的测试对象 | 实验代码通过它安排响应、检查调用次数 |
| `b.provider` | 可以注册到集合里的服务对象 | `models.setProvider` |
| `b.provider.id` | 字符串 `"lab-b"` | 目录查找和服务选择 |

刚注册完，两个服务的 `state.callCount` 都是 0。把目录登记好并没有向任何模型提问。

为了让纸面推演与实验一致，先给 B 准备两步行为。第一次，提出读取请求。第二次，检查工具结果，从返回的 JSON 中取出声明值。第二步应当根据收到的参数计算答案。如果事先把答案也写进脚本，稍后就无法证明模型读到了工具结果。

## 6.3 第二步：把 Provider 的选择交给闭包

回忆第二讲的接口。这里的 `Model` 是一段可以执行的函数。

```ts
export type Model = (
  history: Context["history"],
  names: Context["names"]
) => Promise<Call | Reply>
```

而 `models.getModel("lab-b", "reader")` 返回的 Pi 模型描述包含 `provider`、`id`、`api` 等字段。把这个对象直接交给第二讲的 `run`，执行到 `await model(...)` 时就遇到了问题。一个描述对象怎么能被当作函数调用呢？

我们可以在两个接口之间写一个函数。下面是教学伪代码，省略了消息转换和校验的具体实现。这里用 `MiniModel` 代指第二讲的函数类型，`bindModel` 是本讲新增的应用代码。

```ts
function bindModel(provider: string): MiniModel {
  // 每次任务各自保存需要重放的原始助手消息
  return async (history, names) => {
    const model = models.getModel(provider, "reader")
    if (!model) throw Error("未找到模型 " + provider + "/reader")

    const context = 转成Pi上下文(history, names)
    const response = await models.completeSimple(model, context)
    return 保存必要的原始消息并解码(response)
  }
}
```

完整实现还在外层函数中声明了局部变量 `previous`，供内层函数在两轮之间保存和取回原始助手消息。

这里有两次容易混淆的调用。

1. `bindModel("lab-b")` 执行外层函数。它记住字符串 `"lab-b"`，返回一个函数给 `run`。此时还没有查询目录。
2. `run` 进入第一轮，执行刚才返回的函数。到这一刻才调用 [getModel](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L526-L528)，先取出指定服务的聊天模型，再按 ID 查找 `reader`。

假设把 `"reader"` 拼成了 `"redaer"`，这一步拿到的是 `undefined`。适配函数可以立刻报告选型错误。此时查看两个服务的计数，应该仍然都是 0。

### 思考：两轮都查询同一个名字，为什么不提前查一次？

这是本讲对查找时机的选择。写在内层，每次模型决策都会查看当前目录。写在外层，闭包保存的将是早先取得的那份模型描述。若两轮之间更换了注册对象，两种写法可能得到不同结果。

本次实验运行期间不变更注册表。即便把查找提前，仍然需要发起两次模型请求。查目录和请求模型是两种独立的动作。

## 6.4 第三步：同一个问题经过三种输入结构

第一轮进入适配函数时，第二讲的程序准备了如下数据。

```json
{
  "history": [{ "role": "user", "text": "查版本" }],
  "names": ["read"]
}
```

这里没有系统提示，也没有工具的参数说明。更重要的是，模型拿到的是名称数组，无法从中取得读取文件的 JavaScript 函数。

### 快照 A：适配函数构造 Pi Context

要进入 `pi-ai`，需要把用户消息的 `text` 放进 `content`，补充时间戳，并根据工具名查到对应的工具声明。下面把实验中的 `obj({ path: str() })` 展开为 JSON，方便检查参数定义。用户消息的时间戳取固定教学值。

```json
{
  "systemPrompt": "只报告声明值。",
  "messages": [
    { "role": "user", "content": "查版本", "timestamp": 1 }
  ],
  "tools": [
    {
      "name": "read",
      "description": "读取项目清单",
      "parameters": {
        "type": "object",
        "properties": { "path": { "type": "string" } },
        "required": ["path"],
        "additionalProperties": false
      }
    }
  ]
}
```

对照 [Tool 和 Context 的类型定义](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L808-L842)。`tools` 让接收者知道能请求一种什么操作、应当给出哪些参数。真正的 `read` 函数仍在 `run` 持有的注册表中。

### 快照 B：模拟服务真正收到的消息

`models.completeSimple` 内部调用 `streamSimple`。沿着 [normalizeContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L10-L34) 看下去，系统提示和工具声明会被放进一条前置消息中。这一步产生的对象在源码中称为 [TranscriptContext](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L831-L843)，运行时只传递 `messages` 字段。下面把工具声明简写为名称。

```text
messages[0]
    role          system
    content       只报告声明值。
    toolsAdded    [read 的完整声明]
    timestamp     0

messages[1]
    role          user
    content       查版本
    timestamp     1
```

现在能回答一个调试问题了。为什么在 `run` 入口观察到的初始历史长度为 1，模拟服务却说自己收到了两条消息？

多出来的是这次请求使用的系统消息。它没有被追加进 `run` 的历史。若你担心这条消息漏掉，手工再往 `messages` 里放一份相同的系统消息，同时保留 `systemPrompt`，反而会生成两份。

## 6.5 第四步：请求进入 B，拿到一项工具调用

在 [streamSimple 的请求准备逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1016) 中，先标准化上下文，再为这次请求找到当前服务、处理认证并调用服务实现。

这里选择的是 Faux Provider。它有自己的内存认证配置，不需要真实 API Key。服务开始处理请求时，从自己的队列中取出一个响应步骤。于是 B 的计数由 0 变为 1，A 仍为 0。

第一步响应可以用 Pi 自带的辅助函数表达。

```ts
fauxAssistantMessage(
  fauxToolCall("read", { path: "package.json" }, { id: "r1" }),
  { stopReason: "toolUse" }
)
```

注意显式传入的 `stopReason`。查看 [fauxToolCall 和 fauxAssistantMessage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L65-L103)，后者在省略这一选项时默认使用 `"stop"`。只放入工具块，不能指望辅助函数替你判断本轮为什么停止。

调用方等待响应结束，得到的原始助手消息中包含以下字段。这里省略了用量、协议标识和时间戳。

```json
{
  "role": "assistant",
  "provider": "lab-b",
  "model": "reader",
  "stopReason": "toolUse",
  "content": [
    {
      "type": "toolCall",
      "id": "r1",
      "name": "read",
      "arguments": { "path": "package.json" }
    }
  ]
}
```

此时请停一下。能否在任何一条消息里找到 `^6.0.0`？

还不能。模型提出了读取请求，文件内容仍然只存在于 `makeTools` 创建的内存样本中。

## 6.6 第五步：同一份助手消息为什么要保留两种表示？

`run` 需要的是第二讲定义的 `Call`。适配函数检查停止原因、内容块类型、工具名和路径后，把刚才的消息转换成：

```json
{"role":"assistant","id":"r1","name":"read","path":"package.json"}
```

逐项比较原始消息和转换后的对象。

| 原始助手消息 | Mini Agent 能取得什么 | 接下来谁用它 |
|---|---|---|
| `content[0].id` | `id` | 派发器据此关联结果 |
| `content[0].name` | `name` | 工具注册表查找函数 |
| `content[0].arguments.path` | `path` | 本地读取函数 |
| `api`、`provider`、`model`、其他响应元数据 | Mini 的 Call 没有对应字段 | 适配函数保留原始消息，供下一轮使用 |

本例的 `previous = answer` 保存了收到的完整助手消息。只有第一轮允许一次工具请求，还要求调用 ID 非空、`names` 中确有 `read`、请求的路径恰好是 `package.json`。如果模型要求改读另一个文件，适配函数就会拒绝该响应。这个限制来自教学程序。

这里的单个内容块是实验约定。[Pi 的 AssistantMessage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L617-L649) 可以包含多种块。面对多次调用、混合块或不完整参数，超出原型支持范围时要明确处理，不能只取第一项就宣称整条响应已被完整转换。

### 为什么不在第二轮把 Call 再反向拼回去？

假设一份消息从 A 来，另一份从 B 来，两者都要求以 `r1` 读取同一路径。转换后，两个 `Call` 完全一样。只靠这个扁平对象，已经无法判断原始响应来自哪家服务。

因此本讲让每个任务各自创建一次 `bindModel`。它保留第一轮 Pi 原始助手消息，供第二轮重放，同时把较小的 `Call` 交给原有循环。一旦跨任务共用同一份可变记录，两个任务都使用 `r1` 时就可能取错历史。

## 6.7 第六步：本地读取产生第一份文件证据

控制权回到第二讲的 `run` 后，还是原来的三步。

```ts
history.push(action)
// 此处已经确认 action 是 Call
const result = await dispatch(action, tools)
history.push(result)
```

`dispatch` 用 `"read"` 找到本地函数，把 `"package.json"` 交给它。第二讲的 `makeTools("^6.0.0")` 返回一份带有该声明值的模拟项目。读取成功后，历史中多了一条消息。

```json
{
  "role": "toolResult",
  "toolCallId": "r1",
  "text": "{\"dependencies\":{\"typescript\":\"^6.0.0\"}}",
  "isError": false
}
```

这是第一次在运行历史中出现文件证据。请注意 `text` 仍然是完整的 JSON 字符串。这里没有提前提取 TypeScript 字段，也没有去掉版本范围前面的 `^`。

**思考：工具读到了声明值，B 是否已经知道了结果？**

还没有。到现在为止，B 只收到了第一份请求。写入本地历史不会主动把内容同步给任何 Provider。下一轮是否真的带上结果，取决于适配函数如何转换新历史。

## 6.8 第七步：用原始调用和本地结果构造第二次请求

第二次调用 `bindModel` 返回的那个函数时，传入的历史长度变成了 3。它再次查询 `lab-b/reader`，再按顺序转换三条消息。

1. **用户问题**。把“查版本”转换为 Pi 用户消息。
2. **助手调用**。根据本次任务保存的调用记录，重放第一轮原始 `AssistantMessage`。
3. **工具结果**。保留 `toolCallId` 和 `isError`，从匹配的调用取得工具名，把 Mini 的 `text` 包装成文本内容块。

第三项的关键字段如下。这里把 `Date.now()` 产生的时间戳简写为 1001。完整类型见 [ToolResultMessage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/types.ts#L672-L699)。

```json
{
  "role": "toolResult",
  "toolCallId": "r1",
  "toolName": "read",
  "content": [
    {"type":"text","text":"{\"dependencies\":{\"typescript\":\"^6.0.0\"}}"}
  ],
  "isError": false,
  "timestamp": 1001
}
```

现在把请求在 B 入口处的两份快照并排放好。

| 位置 | req-1 | req-2 |
|---|---|---|
| 0 | system，要求只报告声明值，声明 read | 同样的系统指令和能力 |
| 1 | user，查版本 | user，查版本 |
| 2 | 无 | assistant，请求 r1 读取 package.json |
| 3 | 无 | toolResult，带有 r1 的结果和文件内容 |

第二次请求中出现了工具调用。**这是否意味着又要读一次文件？**

要先辨别这条调用来自哪一侧。表中的 `messages[2]` 是作为输入重放的旧决定。它后面已经跟着匹配的结果。只有适配函数交回一个新的 `Call`，`run` 才会再次进入工具派发。本讲的适配器只接受第一轮提出的工具调用，因此第二轮再要求读取会被它拒绝。

## 6.9 第八步：从结果中回答，回到原来的循环

第二个响应脚本现在可以检查最后两条消息。先核对工具名和调用 ID，确认结果成功，再解析文本，读取 `dependencies.typescript`。这次提取发生在模拟服务的脚本里，真实模型如何得出答案并不由这段测试证明。

返回的关键字段为：

```json
{
  "role": "assistant",
  "stopReason": "stop",
  "content": [{ "type": "text", "text": "^6.0.0" }]
}
```

适配函数把它解码成第二讲的 `Reply`。原来的 `run` 追加回答，看到 `"text" in action` 为真，直接返回。

```text
task.answer          ^6.0.0
task.turn            2
task.history.length  4
```

回到开头的三个问题。创建适配函数 **1 次**，在函数内部查找模型 **2 次**，真实进入这个内存读取函数 **1 次**。另外还有两次 `completeSimple`。若最终版本写成了 `6.0.0`，即使这些次数全对，回答也已经改变了原始声明的意思。

---

# 7. 怎样证明模型切换真的生效了？

同事把实验跑了两次，给你看两行输出。

```text
lab-b  ^6.0.0
lab-a  ^6.0.0
```

“两个 Provider 返回的答案都正确，可以合并代码了吗？”

先问一个问题：**左边的服务名是谁写上去的？**

如果输出来自 `console.log(provider, task.answer)`，左边只是调用者希望使用的服务名。哪怕适配函数里永远查询 `lab-b`，这两行仍然可能原样出现。要检查模型选择，得在接收请求的一端再观察一次。

## 7.1 在四个不同的位置留下证据

沿第 6 节的图，从左到右为同一个任务布置四个观察点。

```mermaid
flowchart LR
    R[调用者] -->|选择 lab-b| M[适配函数]
    M -->|查询 reader| P[Provider 回调]
    P -->|请求 r1| M
    M -->|Call| R
    R -->|派发| T[本地 read]
    T -->|结果| R
    R -.记录最终回答.-> A[验收断言]
```

| 位置 | 可以直接取得的值 | 它能证明什么 | 还不能证明什么 |
|---|---|---|---|
| 调用者 | `provider`、任务输入 | 计划把请求交给谁 | 实际命中了谁 |
| 适配函数 | 查到的 `model.provider`、`model.id`、`model.api` | 查到了哪份模型描述 | 服务已经开始处理 |
| 模拟服务回调 | 注册时捕获的服务名、收到的消息角色与调用 ID | 哪个脚本收到了怎样的输入 | 本地文件实际被读过几次 |
| 本地 `read` 包装函数 | 执行次数、请求的样例路径 | 本地函数确实被调用 | 结果进入了哪次后续请求 |

为什么把服务名记在回调里更可信？看第 9 节实验里两段代码的作用域。

```ts
function register(provider: string) {
  // 为这家服务创建自己的模拟实现
  // 它的第一个响应回调中执行：
  // visits.push(provider + ":1")
  // 它的第二个响应回调中执行：
  // visits.push(provider + ":2")
}
```

这是登记观察点的示意。两个回调使用的 `provider` 来自调用 `register` 时传入的值。选择 B 的任务如果被错误地送往 A，A 的脚本仍会留下 `lab-a:1`，不会因为调用者期望 B 就改变标记。

第 9 节的实验还会在脚本里验证输入角色序列、声明的工具名以及调用与结果的关联。这样可以区分“选对了服务，但服务收到了错误的历史”和“历史是正确的，却送到了错误的服务”。

## 7.2 从两份同样的答案推出不同的结论

把三个任务按顺序放进同一个进程。每次新建 `bindModel` 和本地工具表，复用已经注册好的两家模拟服务。先完成第一行，再填写下一行的预期值。

| 任务 | 选择 | 文件声明 | 此次新增的 visits | 本次读取次数 | 累计调用数 A / B |
|---|---|---|---|---:|---|
| 1 | lab-b | `^6.0.0` | lab-b:1，lab-b:2 | 1 | 0 / 2 |
| 2 | lab-a | `^6.0.0` | lab-a:1，lab-a:2 | 1 | 2 / 2 |
| 3 | lab-b | `5.8.3` | lab-b:1，lab-b:2 | 1 | 2 / 4 |

**对照一：固定文件，只换服务。** 比较任务 1 和任务 2。回答相同，两次新增的访问记录却来自不同服务。它检验原有循环能否复用，以及两家实现是否都理解同一种工具往返。

**对照二：固定服务，只换文件。** 比较任务 1 和任务 3。两组请求都命中 B，回答随声明从 `^6.0.0` 改为 `5.8.3`。若脚本直接返回上一次答案，第三个任务就会失败。

**对照三：选择不存在的服务。** 在这三个任务之后尝试 `bindModel("typo")` 并交给 `run`。适配函数第一次查询就会发现目标模型不存在。两家服务的计数仍为 2 和 4，本地读取函数也没有理由执行。

### 推演题：如果前两个任务恰好彼此选反呢？

假设第一次错误地交给 A，第二次错误地交给 B。两边都有完整脚本，文件也一样。

```text
预期    lab-b:1 → lab-b:2 → lab-a:1 → lab-a:2
实际    lab-a:1 → lab-a:2 → lab-b:1 → lab-b:2
```

两条路径都可以得到相同答案。等第二个任务结束再检查总量，也都是 `2 / 2`。因此要在每个任务结束后立即检查新增的接收记录和累计计数。若允许并发执行，单纯截取数组最后两项也会失效，应为每次任务和每次请求增加可关联的标识。本讲按顺序执行。

## 7.3 计数增加了，为什么回调里一条记录都没有？

第三个任务之前，实验再次执行了 `b.prepare()`。如果删除这一步，会看到什么？

打开 [faux.ts · 531–549 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L531-L549)，先看这两行的先后顺序。

```ts
const step = pendingResponses.shift()
state.callCount++
```

第一次请求 B 消耗了队列中的第一个脚本，第二次请求消耗了第二个脚本。运行任务 2 时使用的是 A，它不会替 B 补充脚本。

现在从任务 3 的第一轮开始推演。

1. `models.getModel("lab-b", "reader")` 仍能找到这份描述。
2. 请求进入 B 的模拟实现，空数组上的 `shift()` 得到 `undefined`。
3. 接下来仍会执行计数加一。B 的累计调用数从 2 变为 3。
4. 检测到没有可用响应步骤，模拟实现产生错误终态，错误信息为 `No more faux responses queued`。
5. 没有可调用的脚本，自然不会新增 `lab-b:1`。适配函数没有交回 `Call`，本次任务的本地读取次数仍为 0。

这里同时出现两个事实：**请求确实进入了 B，B 的业务脚本没有执行。** 两个观察点位于不同的语句，记录的范围也不同。

再看 [setResponses](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L691-L697)。调用它会替换待处理的响应队列，没有把累计计数清零。所以正常实验第三个任务执行完，B 的计数是 4。

## 7.4 用首个不符合预期的观察点定位故障

先不要修改任何代码。假设同事提供了下面四份独立的故障记录，哪一层值得先查？

| 现象 | 已经确认的事实 | 下一步检查 |
|---|---|---|
| `getModel` 返回 `undefined`，两边计数都没动 | 未取得目标模型描述 | 确认集合实例、Provider 名称和模型 ID |
| 找到了模型，调用时出现 `Unknown provider`，服务没有计数 | 曾经能查到描述 | 检查查找和调用之间是否移除了注册对象 |
| B 收到了两条系统消息，第一轮就报告角色不符 | 路由已到 B | 检查是否既传了 `systemPrompt`，又自行添加了系统消息 |
| 第一次读已发生，但第二个服务回调没有执行 | 本地读取已完成 | 先检查原始调用和工具结果是否匹配，再查第二次请求及脚本队列 |

最后一种尤其适合手推。假设调试时把 Mini 结果的 `toolCallId` 改成 `"r2"`，原始助手消息仍保存着 `r1`。第二轮进入适配函数后，目录查询可以成功，组装历史时的匹配检查却会失败。此时 B 只收到过一次请求。若误以为“第二轮开始”就代表“第二次请求已经发出”，会把时间花在检查并不存在的网络问题上。

### 思考：该把文件正文写进路由日志吗？

在本讲的内存样本里，展示 JSON 有助于学习。排查实际服务时，多数路由问题只需要服务标识、模型标识、协议标识、输入角色顺序、调用关联 ID、内容块类型和停止原因。完整文件可能包含项目内部信息，认证字段更不应该出现在这种记录里。

## 7.5 两次响应分别是怎样结束的？

前面一直使用 `await models.completeSimple(...)`。看起来它像一个只返回一次结果的普通函数。打开 [models.ts · 1010–1016 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1010-L1016)，里面真正执行的只有这样一行。

```ts
return this.streamSimple(model, context, options).result()
```

这表示同一次请求已经有一条响应流。调用方选择等待它的最终消息。我们不需要为了取得最终结果再发一次请求。

对照 [Faux Provider 的内容块与终态事件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L411-L458)，把两次成功响应内部的事件展开。下图省略不确定数量的增量，`read` 一行属于本地程序。

```text
req-1
  start
  toolcall_start → toolcall_delta … → toolcall_end
  done，reason = toolUse
         ↓
  适配函数交回 Call，run 派发 read，保存结果
         ↓
req-2
  start
  text_start → text_delta … → text_end
  done，reason = stop
         ↓
  适配函数交回 Reply，run 返回
```

### 有了完整的参数，为什么还要等响应终态？

仍以第一次请求为例。假设你看到了完整的 `{"path":"package.json"}`，随后收到的终态却是 `length`。工具块看上去和前面成功的例子一样，本轮响应却因长度限制停止。

本讲适配函数同时检查两件事。第一，收到的内容是否符合它支持的单一调用。第二，停止原因是否确实为 `toolUse`。只要第二项不满足，便不会把这个块转换成可执行的 `Call`。第 9 节的第二个实验会用读取计数检验这一点。

反过来，第一次响应即使以 `toolUse` 正常结束，用户的问题仍未得到回答。**内容块结束、一次模型响应结束、一次 Agent 任务结束，分别对应三个观察位置。**

第 04 讲将沿着这些事件研究增量、部分参数和取消。现在先回到请求发出之前，沿源码看清楚：我们选择了 `lab-b/reader`，`pi-ai` 究竟查了哪些表，才把这份上下文交给了正确的实现？

---

# 8. 源码精读：一次调用中要做几次查找？

先使用第 2 节假设的多协议目录，在纸上给这次请求写三个值。`provider = lab-b`、`id = reader`、`api = anthropic-messages`。前两个由用户选择，第三个来自目录中的模型描述。现在打开源码，每遇到一个查找动作，圈出它用了哪一个值。8.5 再换回实验用的模拟服务。

以下代码摘自 v1.12.0，部分只截取函数内部的相关行，保留变量名，调整缩进。运行实验请用第 9 节的完整文件。

## 8.1 阅读点一：第一次查找为什么需要两个名字？

先看目录是怎样填进去的。

[models.ts · 453–461 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L453-L461)

```typescript
setProvider(provider: Provider): void {
    this.supersedeProviderRefresh(provider.id);
    this.providers.set(provider.id, provider);
}
```

这里的 `provider` 是服务对象，`provider.id` 是字符串。依次注册 A 和 B，内部表里有两个键。再注册一个同名的 B，`Map.set` 会替换这个键对应的值。第一行还会让此前发起的该服务目录刷新过期，避免旧结果覆盖新配置。

接着回到调用方，看看它用什么条件选择模型。

[models.ts · 526–528 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L526-L528)

```typescript
getModel(provider: string, id: string): Model<Api> | undefined {
    return this.getModels(provider).find((model) => model.id === id);
}
```

把参数代入，调用发生了两次筛选。

| 时刻 | 数据 |
| --- | --- |
| 注册完成 | lab-a 有 reader，lab-b 有 reader、reader-plus |
| `getModels("lab-b")` | 只剩 lab-b 的两个聊天模型 |
| `find(model => model.id === "reader")` | 只剩一份 Model 描述 |
| 把 id 改成 writer | 返回 `undefined` |

### 观察重点

为什么 `reader` 明明存在，还需要给 `getModel` 的结果判空？

集合里可能只有 A 注册成功，也可能 B 的新目录刚下线了这个型号。此处找不到值说明指定组合不可用。把查询悄悄改成“全局第一个同名模型”会改变服务归属，违背开头的需求。

---

## 8.2 阅读点二：只有一条 user，接收方为什么看到了两条消息？

从实验使用的入口往里追。

[models.ts · 1010–1016 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1010-L1016)

```typescript
async completeSimple(
    model: Model<Api>,
    context: Context,
    options?: ModelsSimpleStreamOptions,
): Promise<AssistantMessage> {
    return this.streamSimple(model, context, options).result();
}
```

`completeSimple` 自己没有单独的消息编码器。进入 [streamSimple 的第一行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L998)，会看到 `normalizeContext(context)`。

[transcript.ts · 10–34 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/transcript.ts#L10-L34)

```typescript
export function normalizeContext(context: Context): TranscriptContext {
    const initialMessage = createInitialSystemMessage(context.systemPrompt, context.tools);
    const messages = initialMessage ? [initialMessage, ...context.messages] : context.messages;
    return { messages } as TranscriptContext;
}
```

拿一份完全相同的 `messages = [user]` 连算四次，观察 `initialMessage` 的来源。

| systemPrompt | tools | 第一项 | 总项数 |
| --- | --- | --- | ---: |
| 缺省 | 缺省 | user | 1 |
| 空字符串 | 空数组 | user | 1 |
| 只报版本 | 缺省 | system，正文为“只报版本” | 2 |
| 缺省 | [read] | system，正文为空，带 `toolsAdded` | 2 |

### 观察重点

如果调用方已经提供一条 system，会合并吗？

检查三元表达式。只要 `initialMessage` 存在，它就会放在所有原有消息之前。原来的数组中若有 system，仍会完整展开。反过来，两个便捷字段都为空时，结果可能直接复用原来的数组。调试包装层若想给某个请求临时加消息，应先创建新数组。

---

## 8.3 阅读点三：为什么拿到了 Model，请求还会报 Unknown provider？

沿着刚才的 `streamSimple` 往下，找回调里依次发生的三个动作。

[models.ts · 996–1008 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1008)

```typescript
async () => {
    const provider = this.requireChatProvider(model);
    const { requestModel, requestOptions } = await this.applyAuth(model, options);
    return provider.streamSimple(requestModel, transcript, requestOptions as SimpleStreamOptions);
},
```

先取出当前的服务，再为本次请求准备模型与选项，最后才把标准化的历史交给服务实现。`requireChatProvider` 会确认模型类型，随后调用下面的方法。

[models.ts · 909–920 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L909-L920)

```typescript
private requireProvider(model: AnyModel): Provider {
    const provider = this.providers.get(model.provider);
    if (!provider) {
        throw new ModelsError("provider", `Unknown provider: ${model.provider}`);
    }
    return provider;
}
```

请模拟一次配置更新。

```text
t0    model = getModel("lab-b", "reader")
t1    deleteProvider("lab-b")
t2    completeSimple(model, input)
t3    providers.get("lab-b") 得到 undefined
t4    未进入服务实现，调用方收到错误终态
```

### 观察重点

这里明明有 `throw`，实验二为什么还会拿到一条助手消息？

异常发生在 `lazyStream` 包装的异步回调内。这条路径会把准备失败转换成流错误，`result()` 可取得带 `stopReason = "error"` 的消息。若应用只等 Promise 成功返回就显示“调用成功”，会漏掉这个错误。若服务仍在而认证不可用，则应检查 [applyAuth](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L932-L945) 中的下一道检查。

再沿着 [lazy.ts · 第 80–90 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/api/lazy.ts#L80-L90) 读一遍异常路径。下面摘取关键步骤。

```typescript
const reason = signal?.aborted ? "aborted" : "error";
const message = createSetupErrorMessage(model, error, startedAt, reason);
const event: AssistantMessageEvent = { type: "error", reason, error: message };
outer.push(event);
observer?.onEvent?.(event);
outer.end(message);
```

流的消费者可以读到 `error` 事件，等待最终结果的调用者则能拿到那条失败消息。第 5 节适配函数检查停止原因后才决定是否返回动作。

---

## 8.4 阅读点四：什么时候才会用到 model.api？

现在保留 B，并假设认证已准备好。打开服务的装配函数，看它如何接受两种形状的配置。

[models.ts · 1148–1159 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1148-L1159)

```typescript
export function createProvider<TApi extends Api = Api>(input: CreateProviderOptions<TApi>): Provider<TApi> {
    const single =
        input.api && typeof (input.api as ProviderStreams).stream === "function"
            ? (input.api as ProviderStreams)
            : undefined;
    const byApi = single || !input.api ? undefined : (input.api as Partial<Record<string, ProviderStreams>>);
```

传入对象本身就有 `stream` 函数时，`single` 直接指向该对象。若传入的是按协议名组织的映射，`single` 为空，保留的是 `byApi`。在下面的分发函数中再看一次这两个变量。

[models.ts · 1195–1214 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L1195-L1214)

```typescript
const apiFor = (model: Model<Api>): ProviderStreams | undefined => single ?? byApi?.[model.api];
```

假设服务 B 有两款聊天模型。用同一张映射表做三次推演。

| 模型 | model.api | 实际结果 |
| --- | --- | --- |
| reader | anthropic-messages | 选中对应的 Messages 实现 |
| reader-plus | openai-responses | 选中对应的 Responses 实现 |
| reader-plus，删除第二项协议配置 | openai-responses | 查找落空，分发器返回错误流 |

### 观察重点

如果只给 `api` 传一个实现，另一款模型会自动得到另一种协议吗？

读 `??` 左边就知道了。单实现存在时，后面的查表不会发生。工厂没有根据模型名字猜测上游格式的能力。只有两款模型都能交给同一实现时，才适合直接传入这个对象。

---

## 8.5 阅读点五：怎样证明请求真的进入了指定服务？

最后从模型集合切换到测试工具。这里能看到前面四处逻辑如何组合成一个可以运行的服务。

[faux.ts · 713–736 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L713-L736)

```typescript
export function fauxProvider(options: RegisterFauxProviderOptions = {}): FauxProviderHandle {
    const core = createFauxCore(options);
    const provider = createProvider({
        id: core.provider,
        auth: { apiKey: { name: "Faux", resolve: async () => ({ auth: {} }) } },
        models: core.models,
        api: {
            stream: core.stream,
            streamSimple: core.streamSimple,
            fetchDeferred: core.fetchDeferred,
            cancelDeferred: core.cancelDeferred,
        },
    });
```

把 `core` 理解为保存脚本、模型和执行状态的对象。工厂把它的两个流函数注册为单实现，内存认证返回空认证对象。函数的返回值还暴露 `state` 和 `setResponses`，测试可以从外部操纵、观察这个实现。

继续打开 [createFauxCore · 服务计数](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L531-L548)。下面两行的顺序决定了我们该怎么理解实验输出。

```typescript
const step = pendingResponses.shift();
state.callCount++;
```

每次进入该模拟流函数时，从队列头部取出一个响应步骤，然后计数加一。即使队列已经为空，计数仍会增加，此后才返回错误。因此计数告诉我们请求到达过几次，不能证明每次都成功。

```text
为 A 和 B 各放入两步响应      累计调用数 (A, B) = (0, 0)
查找 B 的 reader             仍为 (0, 0)
B 第一次返回调用 r1           变为 (0, 1)
本地执行 read                仍为 (0, 1)
B 第二次根据结果回答           变为 (0, 2)
再让 A 完成同一任务            变为 (2, 2)
```

### 观察重点

为什么最后一行还不能证明第一次选择了 B？

如果两次选择的顺序完全反了，最终总数仍是 `(2, 2)`。第 9 节将为每个服务记录独立的到达顺序，每完成一个任务就验证一次计数。

最后看 [模拟协议标识的生成](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L461-L463)。默认生成的标识含随机部分。我们验证的是同一套 pi-ai 接口能够切换两个独立的模拟服务。第 3 节的两种外部协议用于理解字段差异，这个实验没有向外部服务发送请求。

---

## 读码检验

如果你能在源码里解释下面两次操作的区别，就已经掌握了最常用的入口。

```text
操作 A   s = models.streamSimple(model, context)
         遍历 s
         读取 s.result()

操作 B   遍历 models.streamSimple(model, context)
         再等待 models.completeSimple(model, context)
```

A 读取同一个流。B 调用了两次模型入口，预设队列会消耗两份响应。下一讲会用计数器验证这件事。

---

# 9. 动手实验

## 实验一：只换服务，仍让同一个 Agent 读取文件

**难度** ★★★☆☆　**预计时间** 20 分钟

### 步骤一：明确验收条件

打开第 5 节的 `03-adapter.mts`，本实验不要改动它。新文件只导入这个模块导出的 `models` 和 `bindModel`。如果又在实验脚本里调用一次 `createModels()`，就会注册到另一个集合中。

先写下三个必须同时成立的条件。

1. 两家服务必须各自收到用户问题和回填后的历史，不能靠打印用户选择的名字证明命中。
2. 每次任务恰好读一次，第一次决定不得包含答案。第二次必须从 `r1` 的正文取值。
3. 同一服务换样本后，最终答案跟着变化；输入不存在的服务名，两个计数器都不能增加。

### 步骤二：编写两家模拟服务和统一调用入口

新建 `03-routing.mts`。先从底部的三行 `await check` 向上读。`check` 用来做断言，实际统一调用入口仍是 `run("查版本", bindModel(provider), tools)`。

第 02 讲的模型从 `history` 中取出 `result.text`。这里的第二个响应回调要找到 `ctx.messages` 中的工具结果，再从 `result.content[0]` 的文本块中读取正文。两者都没有拿到工具内部的文件表。样本版本是 `check` 的局部参数，没有传给模拟服务。

```ts
import assert from "node:assert/strict"
import { fauxProvider, fauxAssistantMessage, fauxToolCall } from "@earendil-works/pi-ai"
import { run } from "./agent-loop.mts"
import { makeTools } from "./tools.mts"
import { bindModel, models } from "./03-adapter.mts"

const visits: string[] = []
function register(provider: string) {
  const f = fauxProvider({ provider, models: [{ id: "reader" }] })
  models.setProvider(f.provider)
  function prepare() {
    f.setResponses([
      ctx => {
        visits.push(provider + ":1")
        const [sys, user] = ctx.messages
        assert.deepEqual(ctx.messages.map(m => m.role), ["system", "user"])
        assert.ok(sys.role === "system" && sys.toolsAdded?.[0].name === "read")
        assert.equal(sys.content, "只报告声明值。")
        assert.ok(user.role === "user" && user.content === "查版本")
        return fauxAssistantMessage(
          fauxToolCall("read", { path: "package.json" }, { id: "r1" }),
          { stopReason: "toolUse" }
        )
      },
      ctx => {
        visits.push(provider + ":2")
        const roles = ctx.messages.map(m => m.role)
        assert.deepEqual(roles, ["system", "user", "assistant", "toolResult"])
        const [, , assistant, result] = ctx.messages
        assert.ok(assistant.role === "assistant")
        const call = assistant.content[0]
        assert.ok(call?.type === "toolCall" && call.id === "r1")
        assert.ok(result.role === "toolResult" && result.toolCallId === call.id)
        assert.equal(result.toolName, "read")
        if (result.isError) return fauxAssistantMessage("无法读取声明")
        const body = result.content[0]
        assert.ok(body?.type === "text")
        return fauxAssistantMessage(JSON.parse(body.text).dependencies.typescript)
      }
    ])
  }
  return { prepare, state: f.state }
}

const a = register("lab-a")
const b = register("lab-b")
const counts = () => [a.state.callCount, b.state.callCount]

async function check(provider: string, version: string, expected: number[]) {
  const tools = makeTools(version)
  const read = tools.get("read")!
  let reads = 0
  tools.set("read", async path => { reads++; return read(path) })
  const task = await run("查版本", bindModel(provider), tools)
  assert.equal(task.answer, version)
  assert.equal(task.turn, 2)
  assert.equal(reads, 1)
  assert.deepEqual(visits.slice(-2), [provider + ":1", provider + ":2"])
  assert.deepEqual(counts(), expected)
  console.log(provider, task.answer, "读取", reads, "累计请求", counts().join("/"))
}

a.prepare()
b.prepare()
await check("lab-b", "^6.0.0", [0, 2])
await check("lab-a", "^6.0.0", [2, 2])
b.prepare()
await check("lab-b", "5.8.3", [2, 4])
await assert.rejects(run("查版本", bindModel("typo"), makeTools()), /未找到模型/)
assert.deepEqual(counts(), [2, 4])
```

### 步骤三：运行并逐行对账

执行 `node 03-routing.mts`。预期看到：

```text
lab-b ^6.0.0 读取 1 累计请求 0/2
lab-a ^6.0.0 读取 1 累计请求 2/2
lab-b 5.8.3 读取 1 累计请求 2/4
```

从第一行开始核对。最后一列的顺序固定为 A/B，读取次数则在每次任务开始时重新计数。

| 时刻 | A 剩余步骤 | B 剩余步骤 | 这个时刻能够证明什么 |
|---|---:|---:|---|
| 首次调用前 | 2 | 2 | 双方都准备了两步脚本 |
| B 完成首轮 | 2 | 1 | 模型请求读取，未生成版本回答 |
| B 完成第二轮 | 2 | 0 | 两次请求都由 B 接收 |
| A 完成任务 | 0 | 0 | 相同问题切到 A，读取次数仍为 1 |
| 重新执行 `b.prepare()` | 0 | 2 | 补充脚本，累计计数不归零 |
| B 完成第二个任务 | 0 | 0 | 第三次任务使用新样本，答案变成 5.8.3 |
| 查找 `typo` | 0 | 0 | 查找失败，服务计数未增加 |

**回到开篇。** 如果答案正确，却错误地一直请求同一个服务，哪条证据能揭穿它？看 `visits`。它在实际响应回调中写入身份。若在 `check` 里直接写入参数 `provider`，就只能证明用户想选谁。

### 步骤四：每次只破坏一处

在练习副本里分别尝试以下改动，每次验证后还原。

| 改动 | 先做预测 | 怎样核对 |
|---|---|---|
| 把 `bindModel(provider)` 的调用改成 `bindModel("lab-a")` | 第一次仍能答对吗？ | 答案仍为 ^6.0.0，接收端访问顺序断言失败 |
| 删除第二次 `b.prepare()` | 最后一次 B 会读取文件吗？ | 没有脚本能返回调用，第一次请求就失败 |
| 把第二个回调的答案写死为 `"^6.0.0"` | 前两组能揭穿吗？ | 第三组才会因为样本变化而失败 |
| 把结果中的 `toolCallId` 换成 `"other"` | 影响第一轮吗？ | 第一轮已结束，第二轮接收侧的配对断言拒绝这份结果 |

第四项在 `03-adapter.mts` 中临时更改发给 Pi 的结果字段，保留本地 `history`。这样你可以区分“本地已经配对”和“服务接收到的消息仍然配对”。如果回调内部抛出的异常被包装成错误消息，先检查错误文本，再回到对应的断言。

## 实验二：接入自己的 Provider，拒绝截断的工具调用

**难度** ★★★★☆　**预计时间** 15 分钟

### 步骤一：为什么已经有了两个模拟服务，还要再做一个？

上一组实验使用 `fauxProvider` 提供的完整服务。现在我们需要在真正发送前观察消息，并为内部网关声明自己的目录和认证入口。我们复用模拟后端现有的流函数，用 `createProvider` 装配一个新的服务对象。协议层仍在内存中执行，暂时不用自己解析网络字节。

```mermaid
flowchart LR
    A[上一讲的 run] --> B[bindModel]
    B --> C[models]
    C --> D[新注册的 course 网关]
    D --> E[记录角色序列]
    E --> F[模拟后端的流函数]
    F -->|最终消息| B
```

先观察三项变化。

- `backend` 只负责响应脚本和底层计数。
- `gateway` 才是注册到 `models` 的 Provider。`observed` 记录经过它的 `streamSimple` 的请求。
- 前两个响应完成一个正常任务。第三个响应保留相同的 `read` 块和参数，只把停止原因变成 `length`。

### 步骤二：保持上层接口不变

把下面代码保存为 `03-provider.mts`，作为独立进程执行。它会重新导入适配模块，不依赖实验一在进程内留下的注册表。

```ts
import assert from "node:assert/strict"
import {
  createProvider, fauxProvider, fauxAssistantMessage, fauxToolCall,
  type ProviderStreams
} from "@earendil-works/pi-ai"
import { bindModel, models } from "./03-adapter.mts"
import { run } from "./agent-loop.mts"
import { makeTools } from "./tools.mts"

const backend = fauxProvider({ provider: "course", models: [{ id: "reader" }] })
const requestRead = () => fauxAssistantMessage(
  fauxToolCall("read", { path: "package.json" }, { id: "r1" }),
  { stopReason: "toolUse" }
)
backend.setResponses([
  requestRead(),
  ctx => {
    const result = ctx.messages.at(-1)
    assert.ok(result?.role === "toolResult" && result.toolCallId === "r1")
    assert.ok(!result.isError && result.content[0]?.type === "text")
    return fauxAssistantMessage(JSON.parse(result.content[0].text).dependencies.typescript)
  },
  { ...requestRead(), stopReason: "length" }
])

const observed: string[] = []
const api: ProviderStreams = {
  stream: (m, c, o) => backend.provider.stream(m, c, o),
  streamSimple: (m, c, o) => {
    observed.push(c.messages.map(x => x.role).join(">"))
    return backend.provider.streamSimple(m, c, o)
  }
}
const gateway = createProvider({
  id: "course",
  models: backend.models,
  auth: { apiKey: { name: "内存样本", resolve: async () => ({ auth: {} }) } },
  api
})
models.setProvider(gateway)
const selected = models.getModel("course", "reader")
assert.ok(selected)
const tools = makeTools("^6.0.0")
const read = tools.get("read")!
let reads = 0
tools.set("read", async path => { reads++; return read(path) })

const ok = await run("查版本", bindModel("course"), tools)
assert.equal(ok.answer, "^6.0.0")
assert.equal(reads, 1)
assert.deepEqual(observed, ["system>user", "system>user>assistant>toolResult"])
console.log(ok.answer, observed.join(" / "))

await assert.rejects(run("查版本", bindModel("course"), tools), /length/)
assert.equal(reads, 1)
assert.equal(backend.state.callCount, 3)
console.log("截断后的累计读取次数", reads)

models.deleteProvider("course")
const gone = await models.completeSimple(selected, {
  messages: [{ role: "user", content: "查版本", timestamp: 1 }]
})
assert.equal(gone.stopReason, "error")
assert.equal(backend.state.callCount, 3)
console.log("移除后", gone.stopReason, "累计请求", backend.state.callCount)
```

### 步骤三：核对成功、截断和移除三条路径

执行 `node 03-provider.mts`。

```text
^6.0.0 system>user / system>user>assistant>toolResult
截断后的累计读取次数 1
移除后 error 累计请求 3
```

第一行是同一个任务里两次进入网关时的角色序列。第二次任务仅产生一个截断响应。第三次操作使用之前缓存的模型对象，刻意绕过 `bindModel` 内的重新查找，验证第 8.3 节的问题。

| 操作完成后 | 网关入口累计次数 | 后端累计次数 | 本地累计读取 | 结果 |
|---|---:|---:|---:|---|
| 正常任务 | 2 | 2 | 1 | 得到声明值 |
| 同样的调用块，停止原因为 length | 3 | 3 | 1 | 适配函数拒绝返回 Call |
| 删除 Provider，再用旧模型描述请求 | 3 | 3 | 1 | 准备阶段返回错误终态 |

**为什么截断时没有第二次读取？**

一旦传给 `run` 一个合法的 `Call`，上一讲的循环就会派发它。循环没有收到供应商的停止原因。我们必须在把 `AssistantMessage` 缩减为 `Call` 之前检查终态。本讲选择直接抛错。回顾第 02 讲 8.5，Pi 内核对截断调用可以生成失败结果，这两种处理方式都不会直接执行截断的调用。

### 步骤四：证明自己写的网关确实参与了调用

将 `models.setProvider(gateway)` 临时改成 `models.setProvider(backend.provider)`。先猜三件事。版本能否答对？工具执行几次？`observed` 里有几条记录？

<details>
<summary>展开参考答案</summary>

同一后端仍能返回正确版本，本地读取一次。但请求绕过了我们定义的包装层，`observed` 为空。程序应当在比较角色序列时失败。把代码还原再跑一次。只检查最终文本无法发现这个错误。

</details>

**扩展练习**　`ProviderStreams` 还接收 `stream`。如果调用方改用 `complete`，只包装 `streamSimple` 能记录全部请求吗？回到 [models.ts 的两组入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L966-L1016) 对照。`complete` 使用 `stream`，要观察那条路径也得在相应入口记录。

### 两个实验的交付物

请留下三行 A/B 计数、一张第二次请求的消息表和一次截断时的读取计数。向同伴演示改错服务和改错停止原因分别会在哪一层暴露。

---

# 10. 工程设计思考

## 10.1 同名替换能完成热更新吗？

注册新 Provider 后，集合里的新查询可以得到更新的对象。但旧界面可能一直缓存一个描述旧能力和端点的模型对象。先给缓存明确的刷新时间点。修改模型配置后重新解析正在选用的模型，并在发送前用新的输入类型约束再检查一次。

## 10.2 哪些行为应当复用，哪些行为必须隔离？

假设教育平台与内部审计程序都需要读取项目依赖。它们可以复用协议编码和事件消费代码，但允许的服务清单、凭据和日志保留规则可能不同。独立集合有助于测试和配置分离，仍需在部署层控制进程及其凭据能访问的资源。

## 10.3 为什么不能收到一次错误就换服务？

调用可能失败在输入校验、用户取消、凭据解析或服务容量限制。前三类用另一家服务重试，未必能解决问题，甚至可能把原本受限的上下文发出。先分类，再检查是否允许将这个任务交给备用服务，以及备用服务能否接收同样的工具历史。

## 10.4 怎样发现协议看似兼容，工具却用不了？

把第 3 节的历史做成一份契约样本。第一次请求验证能否得到结构化调用，第二次请求带回同一 ID 的工具结果。给返回内容加一个只出现在样本中的标识，在接收侧检查这个标识和对应 ID 是否同时到达。只测普通问答会跳过两段最容易发生编码错误的转换。

---

# 11. 本讲知识地图

```mermaid
mindmap
  root((统一模型调用))
    保留第二讲
      run 和工具表
      Call 与 Reply
    选择模型
      Models 注册目录
      provider 与 id
      输入能力
    翻译消息
      Mini 历史
      Context
      TranscriptContext
    服务接入
      Provider 认证与请求
      单实现或 api 映射
    验收
      真实接收者
      调用结果配对
      停止原因与执行次数
```

---

# 12. 课后练习

## 12.1 基础理解题

1. `Model`、`Provider`、`api` 分别保存什么？
2. 两款同名模型能否共用同一份图片能力检查结果？
3. 目录查询成功可以证明认证可用吗？
4. 获取最后一条消息前必须遍历流吗？
5. 只有工具、没有系统文字时，接收方第一个角色是什么？
6. 为什么上一讲的 `Model` 可以直接调用，这一讲的 `selected` 却不能？
7. 为什么必须为每次运行单独创建适配函数？

<details>
<summary>点击查看参考答案</summary>

1. 模型条目描述身份与能力，服务对象提供目录、认证和请求实现，`api` 标识协议。
2. 要分别核对每个模型声明的输入类型。同名只是目录里的字符串相同。
3. 查询只访问本地目录。请求时还要按服务查找、解析认证并选择协议。
4. 可直接使用 `completeSimple` 或在已有流上等待 `result()`。
5. 非空工具列表会生成带 `toolsAdded` 的 system 消息。
6. 前者是函数类型，后者是描述对象，需由集合通过服务实现发出请求。
7. 本讲的闭包保存当前任务第一轮的原始消息。若并发任务共用它，即使 ID 相同也可能取错记录。

</details>

## 12.2 架构分析题

内部网关同时提供文本和图文两款模型。它们共享认证，但使用两种协议。请画出目录、认证解析、协议实现和 Agent Loop 的位置。若新增第三款使用原有协议的模型，要改哪里？如果允许图片的模型下线，谁向用户报告？

<details>
<summary>点击查看参考答案</summary>

网关作为一个 Provider，登记两个模型、共享认证来源和按 `api` 索引的实现映射。Agent Loop 传递统一上下文，协议层处理具体编码。新增同协议模型先更新目录与能力测试。选型层在发请求前发现没有合适输入类型，应提示无法处理图片，保留用户原始输入供重新选择。

</details>

## 12.3 执行过程推演题

假设 A、B 都有 `reader`。每次上下文均为一条 user，无工具。补全表格，三行连续执行。

| 操作 | 接收者的角色序列 | 累计调用数 (A,B) |
| --- | --- | --- |
| 对 B 只查询，不调用 | ? | ? |
| 对 B 调用，systemPrompt 为空串 | ? | ? |
| 对 A 调用，先在原数组前加一条 system，再传非空 systemPrompt | ? | ? |

进一步删除 B，继续用第一行的旧对象调用。

<details>
<summary>点击查看参考答案</summary>

第一行没有接收者，计数 (0,0)。第二行只有 user，计数 (0,1)。第三行是 system、system、user，计数 (1,1)。删除后，旧对象仍有 `provider`，但当前注册表查不到 B。模型调用进入错误终态，两个后端计数都不变。

</details>

## 12.4 开放思考题

负责人要求主服务超时后自动切换。请设计一条允许切换的用例、一条必须停止的用例，并说明如何证明没有误发用户文件。

<details>
<summary>点击查看参考思路</summary>

先建立任务允许使用的服务集合。公开样例经授权可切换，前提是备选模型兼容所需输入与工具历史。内部代码若只授权主服务，超时后保留失败信息，不能发往其他服务。测试用两个独立接收者记录尝试，受限用例断言备选入口调用数为零。超时还可能意味着上游已经收到请求，重试时需区分逻辑请求与实际尝试。

</details>

---

# 13. 源码阅读清单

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

---

# 14. 本讲总结

第 02 讲，我们让 Mini Agent 学会了读取 `package.json`。这一讲，我们保留原来的工具和运行循环，让它可以切换模型，完成同一个任务。

其中最重要的知识可以归纳为五点。

**第一，统一的模型接口让 Agent Loop 可以复用。**

无论选择哪家服务，`run` 收到的决定仍然只有两种。收到 `Call` 就执行工具，收到 `Reply` 就返回答案。

**第二，选择模型时，需要同时确定服务和模型 ID。**

两家服务都可以提供名为 `reader` 的模型。指定 `lab-b/reader`，才能在模型目录中找到我们想用的那一个。

**第三，统一的消息结构让运行循环不必关心协议差异。**

不同服务表达工具参数的方式可能不同。经过协议适配后，程序可以从 Pi 的 `toolCall` 内容块中取得工具名、参数和调用 ID。

**第四，调用 ID 把两轮模型请求连接起来。**

第一轮，模型提出读取请求 `r1`。第二轮，模型看到原来的调用和带有同一编号的工具结果，才有了回答版本问题的依据。

**第五，验证模型切换，既要看答案，也要看请求去了哪里。**

两家服务都能回答 `^6.0.0`。只有核对接收端的调用记录，才能确认切换后两轮请求都到了选定的服务。

---

# 15. 下一讲预告

## 第 04 讲：流式响应与事件驱动机制

本讲通过 `completeSimple` 等待完整的模型响应。下一讲，我们将换用 `streamSimple`，看看同一次读取请求是怎样逐步生成的。

```text
收到工具名 read → 收到参数片段 → 拼出完整路径 → 收到响应结束事件
```

如果路径已经拼好，连接却在最后一步断开，Agent 还能执行这次读取吗？

我们将围绕这个问题，依次学习以下内容。

| 学习内容 | 需要解决的问题 |
|---|---|
| Streaming API | 为什么回答还没生成完，界面就能显示文字？ |
| EventStream | 来不及处理的事件暂时存在哪里？ |
| 异步迭代器 | 如何按顺序读取事件并等待下一段内容？ |
| 文本增量与工具参数拼接 | 如何把片段还原成文字和工具调用？ |
| Token 用量统计 | 为什么事件数量不等于 Token 数量？ |
| 异常处理与取消 | 如何识别截断、断流和主动取消？ |

最终，我们将实现一个支持文本增量和工具调用事件的模拟模型服务，验证什么时候可以展示预览，什么时候才能把调用交给运行循环。

[继续学习第 04 讲](#lesson-04)

---

<a id="lesson-04"></a>

# 第 04 讲：流式响应与事件驱动机制

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第二阶段 · 模型如何接入 Pi  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：150 分钟<br>
> **难度等级**：★★★☆☆

---

## 0. 本讲导读

第 03 讲的 `bindModel` 等到整条响应返回，才把一次 `read` 交给 `run`。现在产品有了新要求。用户希望一边等，一边看清模型准备读哪个文件。我们还要保住上讲的约束，失败的请求不能触发读取。

假设你的终端已经显示出 `read({"path":"package.json"})`。网络在这一刻断开，用户却看见“文件读取成功”。检查调用计数器发现，读取函数一次都没有运行过。

这类错误通常出现在两个状态交界处。界面把“收到了一条完整工具请求”显示成“工具已经执行”。本讲将从流里第一个字节开始，画出哪些时刻可以展示、哪些时刻可以判断、哪些判断仍需等待下一层。

### 0.1 学习目标

- [ ] 按请求和内容块区分输入，重建文本与工具调用预览。
- [ ] 解释异步迭代和最终结果如何共享同一次模型调用。
- [ ] 用不同事件序列重现普通完成、长度截断、失败与取消。
- [ ] 判断何时应该刷新界面，何时应该记录完整消息。
- [ ] 设计能检验重复请求、错误终态和重复统计的断言。

### 0.2 本讲学习路线

| 150 分钟 | 任务 | 交付 |
| --- | --- | --- |
| 15 分钟 | 手动拆分参数 | 一份预览表 |
| 25 分钟 | 梳理流的状态、事件与层次 | 两层状态图 |
| 25 分钟 | 精读队列实现 | 生产者和消费者时序 |
| 70 分钟 | 从消费流到自己编写模拟服务 | 四种终态下的读取次数 |
| 15 分钟 | 评估计量和恢复 | 一页故障分析 |

---

# 1. 参数已经能解析，可以执行了吗？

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

---

# 2. 从一次性函数到异步迭代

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

## 2.1 第 03 讲已经用到流了吗？

先预测。如果把第三讲对 `completeSimple` 的调用换成 `streamSimple`，要不要重写 Provider？

打开 [models.ts 的两个入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/models.ts#L996-L1016)。在 `completeSimple` 的方法体里只有这一行。

```ts
return this.streamSimple(model, context, options).result();
```

因此上讲的调用也经过流。区别在于调用方只拿走了最后的消息。把这一行拆开，在 `result()` 前插入上面的读取循环，便能同时获得过程和结果。用纸盖住最后一行，再问自己，`text_delta` 中能找到费用、停止原因和最终工具参数吗？

还有一处需要调整。上讲练习要求 `answer.content.length === 1`。本讲故意在调用前加一段解释。原样套用那个条件会拒绝本讲的正常响应。实验四会保留“只能有一个调用”，同时允许一段说明文字。

## 2.2 两个方向的等待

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

---

# 3. 流式 API 的设计边界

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

---

## 3.1 在纸上拆开一次网络读取

假设一个教学服务用 SSE 传来两条数据。下面每行末尾的 `\n` 表示换行，空行将事件分开。这个格式用来说明分帧，真实服务的字段由各自的协议定义。

```text
读取 A    data: {"delta":"先
读取 B    查"}\n\ndata: {"delta":"版本"}\n
读取 C    \n
```

A 结束时连第一个 JSON 都不完整。B 结束时第一个事件已经可以交付，第二个 JSON 虽然能解析，却还缺一个空行。C 到来才分派第二个事件。将三次读取合在一起，依然是两个事件。把 A 和 B 的边界再向左移动一个字节，甚至可能切在“先”的编码内部。

| 层次 | 需要保留什么 | 正确交付的时机 |
|---|---|---|
| UTF-8 解码 | 上一段末尾未完整的字节 | 凑出字符后交给分帧器 |
| SSE 分帧 | 未终止的行与本事件的字段 | 读到空行，按协议合并数据行 |
| Provider 适配 | 事件所属的响应和块 | 根据服务事件种类生成 Pi 事件 |
| 业务代码 | 本次请求每一块的预览 | 更新界面，再等待响应终态 |

若你用现成 SDK，前两行通常已经由它处理。不要再对 Pi 的 `delta` 切 SSE 的空行，文本本来就可能包含两段自然段。

---

# 4. 用两种状态机理解同一条响应

## 4.1 外层管理请求终态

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

## 4.2 内层管理不同内容块

一个块有自己的开始、增量与结束事件。对文字而言，预览的内容是已到达的文本。对工具而言，预览的内容可能只是参数片段。两者在 UI 都可以渐进呈现，但完整块的权威数据来自各自的结束事件。

| 问题 | 正确的查找键 | 容易被错误使用的键 |
| --- | --- | --- |
| 正在更新本次输出的哪一块？ | 当前请求加 `contentIndex` | 工具名 |
| 这份工具结果回答了哪次调用？ | 对应调用的 `id` 或 `toolCallId` | 内容块索引 |
| 两次模型请求是同一轮界面操作触发的吗？ | 应用记录的运行与请求标识 | 每次都会重用的块索引 0 |

如果两个请求并行，第一个请求的 0 号文字和第二个请求的 0 号文字可以交错到达。只用一张全局 `Map<number,string>` 会把两段文字拼在一起。第 9 节中的 `Map` 明确只服务于一条流。

---

# 5. 事件长什么样，应该保留什么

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

## 5.1 一个容易忽略的调试陷阱

如果你把每一帧引用都存进数组，等流结束后再展开查看，有可能发现第一帧里也出现了最后一段文字。调试时记录某一时刻的派生值，例如 `partial.content.length`、`contentIndex` 和 `delta.length`。对于必须回放完整内容的教学样本，再在当时复制对象。不要默认把用户文件或完整工具参数写进日志。

---

# 6. 从第一个片段到完整消息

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

## 6.1 第一步：建立请求作用域

为此次调用分配应用自己的请求 ID，例如 `r7`。建立空表 `Map<number, string>`。即使另一个面板已经在展示 0 号块，`r7` 的 0 号块仍从空串开始。若请求一开始就失败，可以直接结束这张表。

## 6.2 第二步：重建可见文本

```text
r7[0] = ""
r7[0] += "先查"
r7[0] += "版本"
r7[0] = "先查版本"    ← text_end 给出完整值
```

最后一步是校准。若继续用加号，界面会出现两次相同内容。事件粒度可能是几个字或更长一段，不应用它反推精确的 token 数。

## 6.3 第三步：同一条响应再开一个块

`toolcall_start` 的索引变为 1，保留 `r7[0]`，另建 `r7[1]`。拼接参数是为了展示。真正关联下一轮的键应从完成块中取出，例如 `id = read-1`。索引 1 只在这条消息内有效，下一条响应完全可能也有一个 1 号块。

## 6.4 第四步：接收终态，决定预览去向

```mermaid
sequenceDiagram
    participant P as Provider
    participant S as EventStream
    participant UI as 唯一消费者
    participant R as 运行时
    P->>S: text_delta 和 toolcall_delta
    S-->>UI: 按块更新预览
    P->>S: toolcall_end
    S-->>UI: 展示候选 read
    P->>S: done 或 error
    S-->>UI: 最后一个事件
    UI->>S: result()
    S-->>UI: 最终 AssistantMessage
    UI->>R: 交付停止原因和完整消息
```

图中的消费者和运行时按职责分开，在 Pi 的 Agent 路径中，循环本身就是消费者，界面从上层事件观察。直接使用模型库时，调用者可以自己消费整条流，下一节的实验就采用这种方式。

## 6.5 第五步：故意在三个不同位置打断

停在第 4 行时，用户看到“先查版本”。此时没有任何工具请求证据。停在第 8 行时，参数可能刚好能解析，依然没有完整块。停在第 9 行可以展示候选工具名，此时你仍不能断言第 10 行会是正常的 `done`。

把每个停止点都用一句用户能理解的文字表示。第 4 行可以写“正在生成”，第 8、9 行可以显示“准备请求 read”，第 10 行才把候选交给运行时检查。你还需要等下一层真正完成操作，才能报告读取状态。

---

# 7. 观察块、响应和任务的结束

| 观察到的内容 | 可以确认 | 还需要检查 |
| --- | --- | --- |
| `text_end` | 当前文字块已完成 | 是否还有其他块 |
| `toolcall_end` | 当前工具调用块已构造 | 完整响应是否被截断或失败 |
| `done` | 模型流以完成事件结束 | 停止原因是普通回答、工具请求、长度等哪一种 |
| `error` | 模型流未正常完成 | 主动取消、准备失败或上游错误 |

用户取消和上游报错都可能以 `error` 收尾，显示文案和恢复方式不应完全相同。主动取消后，用户最不希望看到应用马上自动重发同一请求。另一个常见错误是写一个只接受 `start` 之后事件的状态机。准备阶段就失败时，它会永远停留在初始加载状态。

## 7.1 同一事件在上下两层怎样对应

| 模型事件 | Agent Core 通常发出的消息事件 | 用户现在能知道什么 |
| --- | --- | --- |
| start | message_start | 开始接收一条助手消息 |
| text_delta | message_update | 多了一段预览 |
| toolcall_end | message_update | 已出现候选工具，仍未确认执行 |
| done 或 error | message_end | 这一条助手消息结束，应读取原因 |

若用户看到“读取成功”，还需要从该调用 ID 对应的工具结果验证 `isError` 和结果内容。即使工具读取了文件，模型能否用这些内容正确回答，又取决于下一轮实际输入。

---

# 8. 源码精读：从增量的产生追到消息的提交

本节沿一段参数 `{"path":"package.json"}` 的旅程来读。大多数代码在 `pi-ai`，最后一步进入 `pi-agent-core`。阅读泛型时，把 `T` 换成 `AssistantMessageEvent`，把 `R` 换成 `AssistantMessage`。以下节选省略了相邻分支和类型外围，保留了 v1.12.0 中的判断顺序。

```text
Faux 产生一片参数
  → EventStream.push 分发
  → 异步迭代器读下一项
  → 终态提取器交付完整消息
  → Agent Loop 组合成 message 系列事件
```

## 8.1 阅读点一：工具参数何时从字符变成对象？

先找到这里上方的 `new ToolCallArgumentsStream()`。模拟器把预设对象序列化，再切成若干段。在循环中，每一段同时走两条路径。

[faux.ts · 429–445 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/providers/faux.ts#L429-L445)

```typescript
    (partial.content[index] as ToolCall).arguments = toolArguments.append(chunk);
    stream.push({ type: "toolcall_delta", contentIndex: index, delta: chunk, partial: { ...partial } });
}
(partial.content[index] as ToolCall).arguments = block.arguments;
stream.push({ type: "toolcall_end", contentIndex: index, toolCall: block, partial: { ...partial } });
```

请把四处容易混淆的数据写在纸上。

| 时刻 | 变量 | 例子 |
| --- | --- | --- |
| 第一次迭代 | `chunk` | `{"path":"pa` |
| 解析过程中 | `partial.content[index].arguments` | 容错解析得到的暂存对象，字段可能还会增长 |
| 第二次迭代 | `event.delta` | `ckage.json"}`，只含新增字符 |
| 循环结束 | `event.toolCall.arguments` | 完整参数对象 `{path: "package.json"}` |

### 观察重点

若第一次处理增量时 `arguments.path` 已是字符串，是否可以马上执行？

缺少的字符可能改变文件名。更重要的是，`toolcall_end` 之后才会发出整条响应的停止原因。预览展示允许逐步变化，真正操作需要等待响应结束和运行时检查。再看 `{ ...partial }`，它只复制外壳。若把旧帧的嵌套对象留作证据，下一次赋值可能影响旧帧。

---

## 8.2 阅读点二：生产者快了一步，事件去了哪里？

从 `stream.push(...)` 进入通用流。下面一段位于终态判断之后。

[event-stream.ts · 43–58 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L43-L58)

```typescript
    // Deliver to waiting consumer or queue it
    const waiter = this.waiting.dequeue();
    if (waiter) {
        waiter({ value: event, done: false });
    } else {
        this.queue.enqueue(event);
    }
}
```

现在假设只有一位消费者。画出两种速度下，谁先等待。

```text
生产者先到                    消费者先到
push(A) → queue=[A]            next() → waiting=[resolve]
push(B) → queue=[A,B]          push(A) → resolve(A)
next()  → 读 A，剩 B           此时 queue=[]，waiting=[]
```

### 观察重点

为什么 `waiter` 收到 `done: false`，即使传来的事件正好叫 `done`？

这里有两层协议。`IteratorResult.done` 表示“本次还有没有元素可读”。终态事件本身仍是一个有效元素，消费者应有机会读取它。`event.type === "done"` 表示“模型流正常给出了结束事件”。下一次取值且队列已空时，迭代器才可以宣布没有元素。

---

### 再往下一层，看队列为什么不需要每次移动所有元素

读 [FifoQueue 的两个数组](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L3-L23)。入队时向 `incoming` 追加。出队先看 `outgoing` 是否为空，只有空了才把前者逐项弹出，压到后者。两次栈操作让最早入队的元素回到最上面。

| 操作后 | incoming | outgoing（右端先出） | 本次取到 |
|---|---|---|---|
| 依次写 A、B | A B | 空 | 无 |
| 读一次 | 空 | B | A |
| 写入 C | C | B | 无 |
| 再读一次 | C | 空 | B |
| 最后读一次 | 空 | 空 | C |

若每次出队都把 `incoming` 倒过去，第四行就会先读到 C。这个实现保证了顺序，但没有在积压达到上限时阻塞生产者。慢速终端应考虑合并绘制，仍按顺序消费事件。

---

## 8.3 阅读点三：模型已经结束，为什么界面还能继续打印？

在异步迭代器里找到 `yield`，从每个 `yield` 倒推取值路径。

[event-stream.ts · 72–84 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L72-L84)

```typescript
async *[Symbol.asyncIterator](): AsyncIterator<T> {
    while (true) {
        if (this.queue.length > 0) {
            yield this.queue.dequeue()!;
        } else if (this.done) {
            return;
        } else {
            const result = await new Promise<IteratorResult<T>>((resolve) => this.waiting.enqueue(resolve));
            if (result.done) return;
            yield result.value;
        }
    }
}
```

设生产者已经把 `text_delta("5.")`、`text_delta("8.3")` 和 `done` 写入队列。此时流的 `done` 标志为真，队列长度为 3。依次调用 `next()` 四次，前两次拼出 `5.8.3`，第三次读出终态事件，第四次才停止。

### 观察重点

交换前两个条件会怎样？同时启动两个读取循环会怎样？

先判断结束标志会丢掉缓冲区里的三条事件。再看 `dequeue()`，每个元素弹出后就不在队列里。因此两个循环可能分走同一条请求的数据。界面和审计都要看完整序列时，应由一个循环读取，再分别分发。

---

## 8.4 阅读点四：为什么 result() 可以先于最后一次绘制完成？

返回 `push` 开头。先处理完成标志，之后才执行第 8.2 节的交付。

[event-stream.ts · 43–50 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L43-L50)

```typescript
push(event: T): void {
    if (this.done) return;

    if (this.isComplete(event)) {
        this.done = true;
        this.resolveFinalResult(this.extractResult(event));
    }
```

再把通用类中的两个回调具体化。`AssistantMessageEventStream` 在构造时传入的判断与提取逻辑如下。

[event-stream.ts · 101–113 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L101-L113)

```typescript
(event) => event.type === "done" || event.type === "error",
(event) => {
    if (event.type === "done") {
        return event.message;
    } else if (event.type === "error") {
        return event.error;
    }
```

将下列输入从左向右代入。

| 事件 | 是否结算 | 最终取出的值 |
| --- | --- | --- |
| toolcall_end | 否 | 等待 |
| done，reason 为 length | 是 | event.message，检查 stopReason |
| error，reason 为 aborted | 是 | event.error，仍是一条助手消息 |

### 观察重点

`await stream.result()` 正常返回时，可以把任务标绿吗？

不可以。这个 Promise 交付最终消息，包含错误路径。取走结果时，消费者也可能还在处理先前的文本增量。要区分“模型终态已知”和“界面已经处理完最后一个事件”，分别在取得结果和完成渲染后计时。

---

## 8.5 阅读点五：哪一层把 text_delta 变成了 message_update？

现在离开模型包，进入运行时的 `streamAssistantResponse`。在普通的 `start` 路径中，当前上下文尾部已经插入一个助手草稿。当 `text_delta` 或 `toolcall_end` 到达时，会执行以下分支。

[agent-loop.ts · 424–465 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L424-L465)

```typescript
if (partialMessage) {
    partialMessage = event.partial;
    context.messages[context.messages.length - 1] = partialMessage;
    await emit({
        type: "message_update",
        assistantMessageEvent: event,
        message: { ...partialMessage },
    });
}
```

观察 `assistantMessageEvent`。它保留了原始事件，界面不需要对两份完整消息做字符串差分。随后进入终态处理。

[agent-loop.ts · 453–466 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L453-L466)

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

跟踪列表长度。原有一条 user 时，`start` 后长度为 2。三个增量只替换尾项，长度仍为 2。最终消息再次替换尾项，随后产生 `message_end`。

### 观察重点

如果准备阶段直接失败，缺了 `start` 怎么办？

`addedPartial` 为假，终态代码会追加一条完整助手消息、补发 `message_start`，再发 `message_end`。模型库和 Agent 订阅者可能看到不同的事件序列。测试模型库时不要反过来要求所有失败都带有起始事件。

---

# 9. 动手实验

## 实验一：对同一个请求观察两次

**难度** ★★☆☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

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

## 如何复盘这段代码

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

## 实验二：参数相同，改变停止原因

**难度** ★★★☆☆　**预计时间** 20 分钟　**前置条件** 依照阶段开头配置本地实验目录，无需 API Key。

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

## 前两个实验的故障对照表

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

---

## 实验三：亲手实现流式模型服务

把两个现成模拟器实验里的生产端换成自己的实现。先写输入输出契约。输入是故障模式和取消信号，输出是 Pi 可直接迭代的 `AssistantMessageEventStream`。这次只实现本地响应生产，不开 HTTP 端口。上一讲已经练过注册，这里可以直接测试生产函数。

### 第一步，确定要在哪个时刻制造故障

对照第 6 节十行表。前九行完全一样，只有第十行改变。为保证消费者能在第九行按下停止键，我们用 Node 的 `setImmediate` 在最后一次推送之前交还控制权。设想连续同步推完十行，再让 UI 开始处理第一行，取消请求到来时还有机会改变响应吗？

新建 `04-service.mts`。这里借用 `fauxAssistantMessage([])` 得到一份空消息，所有内容块、增量和终态都由我们自己写入。

```ts
import { setImmediate as tick } from "node:timers/promises"
import {
  createAssistantMessageEventStream, fauxAssistantMessage,
  type ToolCall, type TextContent
} from "@earendil-works/pi-ai"

export function serve(mode: "ok" | "cut" | "lost", signal: AbortSignal) {
  const stream = createAssistantMessageEventStream()
  const m = fauxAssistantMessage([])
  const text: TextContent = { type: "text", text: "" }
  const call: ToolCall = { type: "toolCall", id: "r1", name: "read", arguments: {} }

  async function produce() {
    signal.throwIfAborted()
    stream.push({ type: "start", partial: m })
    m.content.push(text)
    stream.push({ type: "text_start", contentIndex: 0, partial: m })
    for (const delta of ["先查", "版本"]) {
      await tick(undefined, { signal })
      text.text += delta
      stream.push({ type: "text_delta", contentIndex: 0, delta, partial: m })
    }
    stream.push({ type: "text_end", contentIndex: 0, content: text.text, partial: m })

    m.content.push(call)
    stream.push({ type: "toolcall_start", contentIndex: 1, partial: m })
    let raw = ""
    for (const delta of ['{"pa', 'th":"package.json"}']) {
      await tick(undefined, { signal })
      raw += delta
      stream.push({ type: "toolcall_delta", contentIndex: 1, delta, partial: m })
    }
    call.arguments = JSON.parse(raw)
    stream.push({ type: "toolcall_end", contentIndex: 1, toolCall: call, partial: m })

    await tick(undefined, { signal })
    if (mode === "lost") throw Error("连接中断")
    m.stopReason = mode === "cut" ? "length" : "toolUse"
    m.usage = { ...m.usage, input: 12, output: 8, reasoning: 2, totalTokens: 20 }
    stream.push({ type: "done", reason: m.stopReason, message: m })
  }

  void produce().catch(err => {
    m.stopReason = signal.aborted ? "aborted" : "error"
    m.errorMessage = String(err)
    stream.push({ type: "error", reason: m.stopReason, error: m })
  }).finally(() => stream.end())
  return stream
}
```

### 第二步，逐段检查生产者

1. **立即返回流。** `serve` 是普通函数，`produce` 是异步函数。调用者可以马上进入读取循环。若改成等待生产完再返回，虽然队列依然保留内容，逐步显示的体验却消失了。
2. **更新块，再通知。** 第一段 `delta` 为“先查”，第二段为“版本”。读第二个事件的 `delta` 只得到“版本”，而此时 `text.text` 已经是“先查版本”。用完整文本做追加会得到“先查先查版本”。
3. **保留参数原文。** 第一次循环结束时 `raw` 等于 `{"pa`，此时直接解析会抛错。我们知道固定脚本只发两段，因此可以等到循环结束再解析。真实协议依靠块结束标记确定边界。第 8.1 节的 Faux 还支持部分对象预览。
4. **先结算，再清理。** 成功路径推送 `done`。异常路径把取消与上游失败分别编码到 `error`。最后调用 `end()` 唤醒剩下的等待者。只调用不带参数的 `end()` 可以结束迭代，却没有给 `result()` 提供最终消息，参看 [end 的实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/ai/src/utils/event-stream.ts#L60-L70)。
5. **只在收到统计时记账。** 这里的 12 和 8 是模拟服务事先约定的值，无法从汉字数推导出来。断流时我们没有拿到服务统计，记录为未知。真实供应商若随错误返回可用统计，应按其语义保留。

### 第三步，让消费者在同一个位置按下停止键

新建 `04-proof.mts`。先遮住 `expected`，独立填写四个结果。特别留意哪一行会有完整的参数、正常的完成事件，却没有候选调用。

```ts
import assert from "node:assert/strict"
import { serve } from "./04-service.mts"

const expected = {
  ok:     ["done",  "toolUse", 1, 20],
  cut:    ["done",  "length",  0, 20],
  lost:   ["error", "error",   0, null],
  cancel: ["error", "aborted", 0, null]
}
for (const mode of ["ok", "cut", "lost", "cancel"] as const) {
  const ctl = new AbortController()
  const s = serve(mode === "cancel" ? "ok" : mode, ctl.signal)
  const blocks = ["", ""]
  const events: string[] = []
  let reported: number | null = null
  for await (const e of s) {
    events.push(e.type)
    if (e.type === "text_delta" || e.type === "toolcall_delta")
      blocks[e.contentIndex] += e.delta
    if (e.type === "toolcall_end" && mode === "cancel") ctl.abort()
    if (e.type === "done") reported = e.message.usage.totalTokens
  }
  const m = await s.result()
  assert.deepEqual(blocks, ["先查版本", '{"path":"package.json"}'])
  assert.equal(events.at(-2), "toolcall_end")
  const calls = m.content.filter(b => b.type === "toolCall")
  assert.equal(calls.length, 1)
  assert.equal(calls[0].id, "r1")
  assert.deepEqual(calls[0].arguments, JSON.parse(blocks[1]))
  const count = m.stopReason === "toolUse" ? calls.length : 0
  const row = [events.at(-1), m.stopReason, count, reported]
  assert.deepEqual(row, expected[mode])
  console.log(mode, ...row)
}
```

运行 `node 04-proof.mts`。最后两列依次是候选调用数和报告的总 Token 数。

```text
ok done toolUse 1 20
cut done length 0 20
lost error error 0 null
cancel error aborted 0 null
```

这里用两条断言排除伪成功。倒数第二项必须是 `toolcall_end`，因此最后一行确实发生在生成期间。四次都要检查相同的参数和 ID，排除“因为缺少调用，所以没有执行”的另一种解释。

### 第四步，做一次用量核算

假设这是一次成功的两轮查版本任务。第一轮采用本实验的统计。第二轮服务另报输入 30、输出 6，无缓存。按请求建立账本。

| 请求 | 输入 | 输出 | 其中推理 | 总量 | 计入任务 |
|---|---:|---:|---:|---:|---:|
| 请求文件 | 12 | 8 | 2 | 20 | 20 |
| 根据工具结果回答 | 30 | 6 | 未提供 | 36 | 36 |

合计是 56。若你得到 58，检查是否把 `reasoning` 又加了一次。若得到 112，检查是否分别在 `done` 和 `result()` 各记了一笔。若第一轮断流，第二轮通常根本不会开始，不能把这个成功样本的 56 填到失败任务里。重试需要新的请求标识。

## 实验四：从候选计数走到实际读取

沿用第 02、03 讲的 `types.mts` 和 `tools.mts`。本次不需要把预览文字送回模型，只验证从响应到 `dispatch` 这一小段。将计数器放在 `read` 函数入口，能发现“虽然后来丢弃结果，文件其实已经读过”的错误。

新建 `04-run.mts`，执行 `node 04-run.mts`。

```ts
import assert from "node:assert/strict"
import { dispatch, makeTools } from "./tools.mts"
import { serve } from "./04-service.mts"

for (const mode of ["ok", "cut", "lost", "cancel"] as const) {
  const tools = makeTools("^6.0.0")
  const read = tools.get("read")!
  let reads = 0
  tools.set("read", async path => { reads++; return read(path) })
  const ctl = new AbortController()
  const s = serve(mode === "cancel" ? "ok" : mode, ctl.signal)
  for await (const e of s) {
    assert.equal(reads, 0)
    if (mode === "cancel" && e.type === "toolcall_end") ctl.abort()
  }
  const m = await s.result()
  const calls = m.content.filter(b => b.type === "toolCall")
  const c = calls[0]
  if (!ctl.signal.aborted && m.stopReason === "toolUse" && calls.length === 1 &&
      c.id && c.name === "read" && c.arguments.path === "package.json" &&
      Object.keys(c.arguments).length === 1) {
    const result = await dispatch({
      role: "assistant", id: c.id, name: c.name, path: c.arguments.path
    }, tools)
    assert.equal(result.toolCallId, "r1")
    assert.equal(result.isError, false)
    assert.equal(JSON.parse(result.text).dependencies.typescript, "^6.0.0")
  }
  assert.equal(reads, mode === "ok" ? 1 : 0)
  console.log(mode, reads)
}
```

应当依次看到 `ok 1`、`cut 0`、`lost 0`、`cancel 0`。这里故意只允许一次指定路径的调用，完整的 Schema 校验和多工具调度留到第 07 讲。

**反向验证**　暂时去掉 `m.stopReason === "toolUse"` 这一项，保留其余检查。在 `cut` 组里，参数、工具名、路径和调用数量全都正确，信号也没有取消。此时读取次数会从 0 变成 1，最后的断言就会失败。恢复条件，再把取消移到首个参数片段。此时参数预览只剩 `{"pa`，倒数第二项应改为 `toolcall_delta`，也要把 `JSON.parse` 的比较换成检查占位参数 `{}`。注意，`m.content` 里仍有一个未完成的工具块。仅凭块的数量无法判断是否完成。

至此可以回答开篇的问题。只有正常样本产生了一次匹配 `r1` 的成功结果。若要得到最终自然语言回复，还需要第 03 讲的第二次请求。

---

# 10. 工程设计思考

## 记录时间的正确位置

要衡量用户的等待体验，可以定义四个时间点。使用同一个单调时钟，例如 `performance.now()`，分别记录创建请求前、看到第一段非空文本、收到终态和完成本地渲染后的时间。

| 时间差 | 含义 | 不能据此推断 |
| --- | --- | --- |
| 首个可见文本减开始时间 | 用户等到第一段文字所需时间 | 请求一定已经完成 |
| 终态减开始时间 | 模型请求阶段的观测耗时 | 文件操作已执行 |
| 渲染结束减终态 | 客户端处理开销的一部分 | 服务端推理慢 |

若响应只有工具调用，没有可见文本，首个可见文本的时间应记录为缺失。写成零会使数字看起来异常优秀，掩盖“并未输出文字”的事实。

## 10.1 进度记录与使用量能否共用一个计数器

若服务先显示已生成 8 个 token，随后更新成 13，最后成为 21，这些数字表示截至当前的累计值。直接相加会得到 42。若它们是三段增量，才应该相加。写计量代码前确认数据来源的定义，优先以每次请求最终返回的用量做一次核对。

## 10.2 UI 断开后应该继续消费吗

在本地终端关闭与浏览器标签页暂时断线两种情况下，理想行为可能不同。后台任务如果允许继续，应有一个独立的消费端保存最终状态，界面恢复后再重新绑定。若产品要求随用户退出而终止，应传递取消信号，并核实工具和流分别怎样结束。关闭一个迭代器并不自动等于取消了远端工作。

## 10.3 发生断流时要不要把文本接到下一条回复后面

只有在协议提供明确的续传身份和偏移时，才能可靠地把两段输出拼起来。普通重试可能从头生成，内容甚至不同。保留第一次的失败标记，给第二次尝试独立记录，能让用户看清哪一份是最终结果。

## 10.4 取消时，哪些东西可以保留？

用户按停止时，预览区已经显示半个路径。保留屏幕上的草稿便于说明发生了什么，但要标为未完成。重试时重新建立索引表，并丢弃旧请求迟到的界面更新。若先前已有真正执行过的工具，需要另外核查外部操作记录。取消一条模型流不负责回滚此前发生的写入。

---

# 11. 本讲知识地图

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

# 12. 课后练习

## 12.1 基础理解题

1. 两条请求里都出现 `contentIndex = 0`，可以合并吗？
2. `text_delta` 和 `text_end` 应如何更新同一个预览区？
3. 两个 `toolcall_end` 是否说明读过两个文件？
4. 流产生 `error` 后，怎样区分用户取消和服务异常？
5. 在同一个流上调用两次 `result()` 会向模型提交几次额外请求？

<details>
<summary>点击查看参考答案</summary>

1. 不可以。块索引在请求内有意义，要先按请求区分。
2. 增量追加，末尾用完整内容覆盖或核对，避免文字重复。
3. 只证明构造了两个候选块，是否执行需要检查后续运行记录。
4. 同看事件的 `reason` 和 `(await stream.result()).stopReason`，再结合本地取消操作。
5. 零次。该方法返回同一个内部 Promise。重新调用 `streamSimple` 才会创建新请求。

</details>

## 12.2 架构分析题

界面每 16 毫秒刷新，审计服务每 500 毫秒写入。设计数据流，要求界面显示最新内容，审计保留可核对的事件序号，不保存工具原文。审计服务暂停十秒时怎么办？

<details>
<summary>点击查看参考答案</summary>

单个消费者按接收顺序编号。界面按请求和索引更新预览，只需在刷新时绘制最新值。审计另存序号、事件类型、时间与终态，参数只保留长度等必要信息。按可靠性要求设容量和积压策略，例如写入受限的本地持久队列，处理失败时明确报告缺口。把两条消费循环直接接到同一流会分走事件。

</details>

## 12.3 执行过程推演题

消息 A 先到 `text_delta("5.")`，再到 `text_delta("8.3")`、`text_end("5.8.3")`。接着收到一份完整 `toolcall_end`，最后 `done(reason = length)`。请填写下表，假设在该响应处理后立刻暂停，工具块只有一个。

| 项目 | 结果 |
| --- | --- |
| 文本预览 | ? |
| 正常结束事件数 | ? |
| 工具块数 | ? |
| 真实工具执行次数 | ? |
| Pi 对截断调用产生的失败结果数 | ? |

<details>
<summary>点击查看参考答案</summary>

依次为 `5.8.3`、1、1、0、1。完成的块不能排除整条响应被截断。运行时的截断处理会为调用产生失败结果，日志中仍可能出现工具开始与结束事件。若应用显示 `5.8.35.8.3`，检查 `text_end` 是否被当作增量追加。

</details>

## 12.4 开放思考题

你正在实现“继续生成”。用户收到 `start → text_start → text_delta → error`。下一次请求能否直接在旧文本后追加？如果用户主动点击了停止，策略有何变化？

<details>
<summary>点击查看参考思路</summary>

保留未完成标识和最后一次失败原因。新请求分配新的 ID，明确其上下文包含哪些已确认内容，允许用户核对或丢弃旧预览。将两次独立推理无条件拼在一起，可能得到重复前缀和相互矛盾的参数。用户主动停止后应等待新的明确操作，不应把取消自动解释为重试。

</details>

---

# 13. 源码阅读清单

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

---

# 14. 本讲总结

第 03 讲沿着两次请求追踪 `r1`。这一讲把第一次请求放慢，看到同一个文件名怎样从字符变成一次可以核验的读取。

**第一，一条请求可以同时提供过程和结果。**

遍历 `streamSimple` 返回的流，再取它的 `result()`，就能同时得到预览和最终消息。

**第二，队列让生产者和消费者按各自的速度工作。**

生产者先到就存事件，消费者先到就存等待者。已经入队的事件仍要按顺序取完。

**第三，预览按内容块拼接，结果按调用 ID 关联。**

索引 1 让我们把参数和文字分开，编号 `r1` 让下一轮能认出对应的工具结果。

**第四，完整的参数仍需等待响应终态。**

四个样本都拼出了同一路径。只有正常样本通过后续检查，真正读取了一次文件。

**第五，用量按请求核对。**

两段文本可以拆成更多增量。最终报告的 20 个 Token 只记一次，断流缺报则保留未知。

---

# 15. 下一讲预告

## 第 05 讲：Agent 对象与状态管理

当 `read` 已经返回，下一轮模型请求还没开始，谁记得这次运行仍在继续？下一讲把观察点从一条流移到管理整个任务的 `Agent`。

```text
prompt → 消息更新 → 工具执行 → 下一轮响应 → Agent 空闲
```

| 学习内容 | 需要解决的问题 |
|---|---|
| Agent 与 AgentState | 配置、历史和临时状态各由谁保存？ |
| AgentMessage | 界面里的消息都要发给模型吗？ |
| 事件订阅 | 在哪个时刻读取状态才能看到变化？ |
| prompt、continue、abort | 怎样开始、接续和停止一次运行？ |

我们将实现一个实时状态观察器，比较事件回调里和运行完成后的快照，判断什么时候可以接收下一个问题。

---

[上一讲 · 第 03 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/02-models.md#lesson-03) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 05 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-05)
