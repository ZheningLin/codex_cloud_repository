# 第四阶段 · 深入编程智能体 pi-coding-agent

上一阶段走完了 Agent Loop。现在把同一个助手交给真正会反复打开项目的人。用户希望它能读到当前项目、只修改已批准的位置，在长对话后记得限制，重启后还可以换一个方案继续。

| 讲次 | 从哪个问题开始 | 亲手交付什么 |
|---|---|---|
| [09 · 应用层](#lesson-09) | 一次输入为什么可能看到两次结束？ | 一个接受命令行参数、自动处理临时错误的 SDK 助手 |
| [10 · 编程工具](#lesson-10) | 一份文件有两处旧值，用户只批准改一处 | 一个限制路径、核对快照并等待确认的编辑入口 |
| [11 · 上下文](#lesson-11) | 最早的约束在压缩后还有效吗？ | 一个实际生成摘要并检验下一次模型输入的助手 |
| [12 · 会话树](#lesson-12) | 怎样保留两个方案并在另一个进程中继续？ | 一个能建树、回溯、切换和恢复的命令行程序 |

**实验环境**　用 Node.js 22.19+，所有文件保存在同一个独立练习目录。安装依赖需要网络，之后的必修实验使用本地模拟服务，不需要模型密钥。每次运行只把教学数据写入新建的临时目录。第 12 讲在不同进程间共享指定的教学日志。

```bash
mkdir session-lab
cd session-lab
npm init -y
npm install --ignore-scripts --save-exact @earendil-works/pi-ai@1.12.0 @earendil-works/pi-coding-agent@1.12.0
```

样例项目的清单声明与安装依赖的练习目录分开。这里查到的 `^6.0.0` 或 `5.8.3` 都是我们放进样本的值。请保留第 09 讲的 `lab.mts`，第 11、12 讲将复用它。

<a id="lesson-09"></a>

# 第 09 讲：AgentSession 与应用层编排

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》<br>
> **课程阶段**：第四阶段 · 深入编程智能体 pi-coding-agent<br>
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)<br>
> **预计学习时间**：120 分钟<br>
> **难度等级**：★★★★☆

---

## 0. 本讲导读

**点击一次检查，为什么出现两次结束通知？**

第 08 讲里，用户已经可以在运行中改变主意。现在请把这套能力装进一个命令行工具。产品经理只给了一条验收标准。

> 在终端输入“查版本”，让助手自己读取这份项目的 package.json，最后只输出 TypeScript 的声明值。

你很快给模型配好了 `read`。正常运行时助手读了一次文件、给出一个答案。接着，同事让服务第一次返回“暂时过载”。你发现了一条奇怪的记录。

```text
agent_end true
auto_retry_start
auto_retry_end
agent_end false
5.8.3
```

如果收到第一个 `agent_end` 就退出进程，用户永远看不到最后一行。可如果每次都等第二个 `agent_end`，正常运行时程序就会一直挂着。

我们还需要弄清楚另几个问题。

- 当前目录是终端所在位置，还是用户选择的项目？
- 为什么明明给工厂传入 `read`，创建内核时工具列表却为空？
- 工具完成、助手回答、运行结束和整个请求停止，分别由谁通知？
- 如果明天把程序嵌进编辑器，还需要重新实现一次主循环吗？

这一讲会把临时错误变成可以复现的实验。你会看到，底层 Agent 已经完成了它的工作，外面仍然有一层程序在判断是否需要继续。

### 0.1 学习目标

完成本讲后，你应该能够独立完成以下任务。

- [ ] 选出适合终端、独立进程和编辑器插件的接入方式。
- [ ] 把模型、工具、历史和监听器分别放到正确的生命周期里。
- [ ] 分清一次底层运行结束、会话停止和业务成功，并通过两个 SDK 实验验证装配结果。
- [ ] 能在工厂里定位一条历史消息的来源，预测切换管理器后的内容。
- [ ] 能把一次提交拆成预处理、启动、自动恢复和收尾。
- [ ] 实现一个接受命令行问题、调用真实读取工具并回收订阅的助手。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 需求与完成条件 | 10 min |
| 第二部分 | CLI、SDK 与 RPC | 15 min |
| 第三部分 | 资源装配和作用域 | 15 min |
| 第四部分 | 请求生命周期与重试事件 | 15 min |
| 第五部分 | SDK 工厂及运行控制 | 25 min |
| 第六部分 | 离线实验、故障推演与复盘 | 40 min |

---

# 1. 给“检查 TypeScript”定义一份完成契约

## 1.1 先把同一个问题交给两个目录

设终端程序安装在 `/host`，用户打开的是 `/demo/A`。两个目录都有一份清单。

```text
/host/package.json      dependencies.typescript = "5.8.3"
/demo/A/package.json    dependencies.typescript = "^6.0.0"
```

工具调用一直是 `read({path:"package.json"})`。你在模型日志里看了三遍，参数没有任何区别。为什么一个助手报告 5.8.3，另一个却报告 ^6.0.0？

相对路径还缺一个坐标。只有与工具使用的工作目录组合起来，我们才能知道模型读到的是谁的文件。于是测试里除了断言答案，还要控制工作目录，并故意让两份清单的版本不同。

## 1.2 三种“完成”对应三份证据

用户选中了项目 A。面板应读取 A 的 `package.json`，展示 TypeScript 的声明值，并保留读过哪个文件的证据。执行期间用户可以取消，模型临时不可用时允许按照配置恢复。即使工具返回了 `5.8.3`，如果它读的是编辑器自己的依赖清单，结果仍然不符合要求。

先在纸上建立三个互相独立的状态。

| 问题 | 可以查到的证据 | 不能由它推断的事 |
| --- | --- | --- |
| 请求有没有被接受？ | 命令响应、输入处理结果 | 模型已经回答 |
| 还有没有自动工作？ | 会话级运行事件 | 文件读取正确 |
| 检查是否成功？ | 正确工作区的工具调用、结果与回答 | 实际安装版本和声明完全一致 |

从这张表出发，应用至少需要知道当前项目是谁、运行到哪一步、最终收到了什么。单独保存最后一段回复无法处理取消、恢复或项目切换。

---

# 2. 三种宿主怎样传递相同的问题？

## 2.1 先决定谁拥有这个进程

假设用户既要在本地手工检查项目，也要在编辑器中查看进度和取消任务。如何决定用哪种入口？

- 终端用户可以在已配置模型的独立测试环境执行 `pi --mode json --no-session --no-extensions --tools read "读取 package.json 中的 TypeScript 声明"`。进程在本批输入处理结束后退出，宿主消费事件。
- Node.js 编辑器插件可以创建 SDK 会话，持有 `session` 引用。「检查」按钮调用 `session.prompt(...)`，「停止」按钮调用 `await session.abort()`。为接住第一条事件，先订阅再提交。
- 其他语言宿主可以启动 `pi --mode rpc --no-session`。按[协议文档](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/rpc.md#protocol-records)向标准输入写一行 `{"id":"panel-1","type":"get_state"}`。收到的 `response` 按 ID 对应命令。一般会话事件不带这个 ID，需要独立的状态机处理。

## 2.2 命令回复与运行事件由谁关联？

下面两条 RPC 记录，哪条能让「检查」按钮重新可用？

```jsonl
{"type":"response","id":"panel-1","command":"get_state","success":true,"data":{}}
{"type":"agent_settled","aborted":true}
```

这里省略了命令返回数据。第一条仅表明读取状态的命令成功。第二条说明本次活动已经停止，且以中止告终。如果编辑器只在一个项目里工作，此时可以解除等待，但界面应显示「已取消」。若用户刚从项目 A 切到 B，先核对事件属于哪个会话，否则 A 的迟到通知可能错误解锁 B。

## 2.3 换一种接入方式，哪些东西保留？

工具定义、会话历史、模型配置仍然存在。变化的是传输边界。命令行需要区分标准输出与诊断输出，RPC 需要解析逐行记录，SDK 可直接持有 TypeScript 对象。若已有 Node.js 应用只想展示工具执行进度，先试 SDK 能省掉一层进程通信。若需要在另一种语言里管理隔离进程，就要处理进程退出和协议断连。

---

# 3. 总体架构 · 找到会话对象的上下游

## 3.1 从上一讲的 Agent 走到 AgentSession

设上个练习已经把工具、消息和中止信号都交给了 Agent。现在你要把它做成一个应用。你还必须决定身份凭据从哪里来、已保存的记录是否恢复、资源何时刷新、失败后是否继续，以及用户在窗口关闭时还要保留什么。

如果全部塞进读取工具，换成别的工具就得重新实现。如果全部塞进模型请求函数，它又无法决定应当向哪个项目面板发通知。Pi 把会话范围的这些协调动作放到 AgentSession，让更底层的循环继续围绕消息和工具工作。

```mermaid
flowchart TB
    A[交互界面 / Print / RPC] --> S[AgentSession]
    B[SDK 宿主] --> S
    S -->|恢复和追加条目| M[SessionManager]
    S -->|使用配置与资源| R[SettingsManager / ResourceLoader]
    S -->|prompt 或 continue| G[Agent]
    G --> L[Agent Loop]
    L --> T[模型与工具]
    G -.运行事件.-> S
    S -.会话事件.-> B
```

顺着图读两次。第一次沿实线走，定位宿主如何将工作交给内核。第二次沿事件方向走，观察已完成的消息和进度如何回到界面。这里最容易犯的错误是把工具事件和会话持久化当成同一条流。例如一条流式文本可以产生几十个增量事件，但最终只需保存一条完整的助手消息。

---

## 3.2 从 CLI 启动入口验证这张图

阅读 [main.ts 的会话工厂](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/main.ts#L945-L980)和[模式选择](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/main.ts#L1041-L1095)。CLI 先准备服务和运行时，再将运行时交给不同模式。SDK 宿主也可以直接调用 `createAgentSession`。两种入口最终都需要能接收输入、发布事件的会话对象。

| 入口 | 输入从哪里来 | 结果如何回去 |
|---|---|---|
| [交互模式](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L1398-L1424) | 编辑器提交文本，模式代码调用 `this.session.prompt` | [订阅并更新界面](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3658-L3675) |
| [Print 模式](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/print-mode.ts#L85-L145) | 初始消息或批量输入 | 文本输出或事件记录 |
| [RPC 模式](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/modes/rpc/rpc-mode.ts#L323-L347) | 进程外的协议命令 | 会话事件先转换为 JSON，再送给客户端 |
| 本讲的命令行工具 | Node.js 的 `process.argv` | 标准输出给答案，诊断单独写入标准错误 |

**追问**　为什么 RPC 在绑定扩展之前就先安装监听？若某个扩展在会话启动时追加消息，晚一步才注册的客户端就会遗漏它。切换会话时还会先解除旧监听。这一小段代码同时解决了“第一条消息丢失”和“旧面板仍在收到消息”。

---

# 4. 把资源寿命和界面寿命分开

## 4.1 一个项目能有两份历史吗？

用相同的 `cwd` 创建两个内存管理器。第一个存着“先评估，只读”，第二个刚刚创建。两个助手发出相同的 `read` 请求时，可以看到相同的文件。模型处理问题时，第一份历史却多了一条约束。

这恰好说明了为什么工厂同时接受 `cwd` 与 `sessionManager`。工作区回答“去哪里读文件”，历史回答“上次谈到哪里”。它们都与用户选中的项目有关，却不是同一个对象。

## 4.2 组件关闭时，该释放哪一个引用？

| 实例或资源 | 谁持有 | 何时更新或释放 |
| --- | --- | --- |
| `AgentSession` | SDK 宿主 | 替换会话时释放旧绑定 |
| `Agent` | 会话封装底层执行对象 | 会话协调运行与中止，避免宿主绕过会话直接发第二个任务 |
| `SessionManager` | 工厂默认创建，也可由宿主传入 | 持久历史可跨实例恢复，内存实例要保留引用才能复用 |
| 事件订阅 | 调用 `subscribe` 的组件 | 面板卸载或更换会话时取消，重建时重新绑定 |
| 工作目录和磁盘文件 | 操作系统与宿主 | `dispose()` 不撤销文件写入或清除历史文件 |

**小练习**　面板关闭后任务还要继续，重新打开时仍能看到进度。哪一层持有会话合适？可由项目级服务持有会话和必要的运行快照，面板只持有展示订阅。关闭面板时释放订阅，关闭项目后再释放会话。

还有一种常见故障。切换项目后复用了上一项目缓存的最后答案。可让每个订阅回调携带创建时的项目标识和会话标识，只有两者仍对应当前视图时才更新界面。即使旧项目在后台正常完成，它也不能改写当前面板。

---

# 5. 理解会话的五个状态量

## 5.1 先冻结一次界面快照

| 观察量 | 样例值 | 改变它的动作 |
|---|---|---|
| 项目目录 | `/demo/A` | 切换宿主工作区，重新装配 |
| 活动路径 | 只有“先评估，只读” | 在管理器追加消息或切换叶节点 |
| 可用工具 | `["read"]` | 会话初始化、重新选择工具 |
| 运行状态 | 空闲、准备中、运行或等待恢复 | 提交、中止、自动继续 |
| 展示订阅 | 项目服务与一个面板各 1 个 | 打开面板、关闭面板、替换会话 |

这些观察量有不同的变化频率。比如只关闭一个面板，订阅数从 2 变为 1。运行可能仍在继续，工具与历史也没有理由改变。如果面板的清理函数同时中止了项目服务持有的会话，另一个观察者会在没有发出取消命令的情况下丢失结果。

把这个错误变成一个回归测试。先记录项目服务接到的事件数，关闭面板，再让服务接收一条工具结束通知。正确表现是服务计数增加，已关闭面板计数不再增加。打开新面板时主动读取快照，再订阅后续变化。如果采用先读再订阅，两个操作之间可能丢事件。宿主可先安装订阅，按递增序号合并快照和后续增量。

---

## 5.2 动手装配一个可以反复使用的实验环境

先创建 `lab.mts`。这是本阶段共用的教学工厂。它用真实目录和真实内置读取工具，只把远端模型替换成第三讲见过的 Faux Provider。每次调用都会得到独立的样例项目。

```ts
import { mkdtemp, writeFile } from "node:fs/promises"
import { tmpdir } from "node:os"
import { join } from "node:path"
import { fauxProvider } from "@earendil-works/pi-ai"
import {
  createAgentSession, DefaultResourceLoader, ModelRuntime,
  SessionManager, SettingsManager
} from "@earendil-works/pi-coding-agent"

export async function openLab(version = "^6.0.0") {
  const cwd = await mkdtemp(join(tmpdir(), "pi-project-"))
  const agentDir = join(cwd, ".agent-data")
  await writeFile(join(cwd, "package.json"),
    JSON.stringify({ dependencies: { typescript: version } }))
  await writeFile(join(cwd, "tsconfig.json"),
    JSON.stringify({ compilerOptions: { target: "ES2020" } }))

  const fake = fauxProvider({
    provider: "lab-b", models: [{ id: "reader", contextWindow: 64000 }]
  })
  const modelRuntime = await ModelRuntime.create({
    authPath: join(agentDir, "auth.json"), modelsPath: null,
    allowModelNetwork: false
  })
  modelRuntime.registerNativeProvider(fake.provider)
  await modelRuntime.refresh({ allowNetwork: false })
  const model = modelRuntime.getModel("lab-b", "reader")
  if (!model) throw Error("模型未注册")

  const settingsManager = SettingsManager.inMemory({
    retry: { enabled: true, maxRetries: 1, baseDelayMs: 1 }
  })
  const resourceLoader = new DefaultResourceLoader({
    cwd, agentDir, settingsManager, noExtensions: true, noSkills: true,
    noThemes: true, noPromptTemplates: true, noContextFiles: true
  })
  await resourceLoader.reload()
  const manager = SessionManager.inMemory(cwd)
  const { session } = await createAgentSession({
    cwd, agentDir, model, modelRuntime, settingsManager, resourceLoader,
    sessionManager: manager, tools: ["read"]
  })
  return { cwd, fake, session, manager, settingsManager }
}
```

### 第一个断点：注册以后，选择之前

第 03 讲直接创建了模型集合。现在改用应用层的 [ModelRuntime.registerNativeProvider](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/model-runtime.ts#L971-L985)。它持有供会话查询的服务配置和模型视图。这里把模拟服务注册给同一份运行时，再把查得的 `reader` 模型以及运行时一起交给会话工厂。

如果把模型从运行时 A 取出，却给会话传入另一份没有注册 `lab-b` 的运行时 B，仅仅有一个外形正确的模型对象并不能让请求进入 A 的模拟服务。请对照第 03 讲中“查到对象”和“找到执行者”的区别。

### 第二个断点：资源什么时候可用？

`DefaultResourceLoader` 负责发现资源。本例关闭扩展、技能、模板、主题与上下文文件的自动发现，先消除个人配置对实验的影响。调用 `reload()` 后，已经装配好的加载器才被交给工厂。自己提供加载器时，要明确谁负责首次加载和后续刷新。

### 第三个断点：没有模型密钥，为什么仍能提交？

实验使用本地服务自带的内存认证。`authPath` 指向新项目里单独的位置，`modelsPath: null` 使运行时不从个人模型文件读取配置。模拟服务的响应脚本还没有装入，所以此刻只应检查装配结果。不要在这里调用 `prompt` 来测试网络连通性。

先在练习目录检查一次文件。

```bash
node --input-type=module -e 'import { openLab } from "./lab.mts"; const x = await openLab(); console.log(x.session.getActiveToolNames(), x.fake.state.callCount); x.session.dispose()'
```

预期得到 `[ 'read' ] 0`。工具已经装好，模型尚未响应过任何请求。接下来把它放回运行时，看用户那一句话实际触发了多少工作。

---

# 6. 一次请求的生命周期

## 6.1 完整时序图

```mermaid
sequenceDiagram
    participant H as 项目服务
    participant S as AgentSession
    participant A as Agent
    H->>S: 订阅后提交用户输入
    S->>S: 预处理、认证、检查忙碌状态
    S->>A: prompt(messages)
    A-->>S: 首次运行遇到临时错误并结束
    S->>S: 判断重试策略及取消状态
    S->>A: continue()
    A-->>S: 第二次运行返回答案并结束
    S-->>H: agent_settled
    H->>H: 核对错误、工具结果与业务证据
```

## 6.2 从首次提交到会话停止

把这条路径展开成五个观察时刻。

1. **提交前**。宿主选择 `cwd` 与管理器，建立订阅，显示当前项目。UI 提前禁用重复提交不等于运行时可以省掉状态检查。
2. **输入准备**。命令可能由扩展直接处理。一般问题则经过资源展开、状态与身份检查。只有真正进入运行的请求才应该等待对应运行事件。
3. **首个底层运行**。模型接口暂时报错，底层结束。界面此时能显示“上次尝试失败”，还不能断定任务已终止。
4. **会话后处理**。根据错误类别、重试条件和中止标识决定能否继续。新的底层运行可能调用工具，也可能再次失败。
5. **停止后**。收尾通知让宿主结束等待。宿主再根据取消标志、错误及文件证据给出最终业务状态。

---

## 6.3 逐步核对输入和输出

在项目 A 中，用户点击一次检查。宿主分配本地请求标识 `panel-17`。这是教学应用的字段，不能假定 Pi 会把它复制到所有事件里。

| 时刻 | 数据 | 谁对下一步负责 |
|---|---|---|
| T0 | `{cwd:"/demo/A", tools:["read"]}` | 工厂建立会话，宿主安装监听 |
| T1 | `"请查 TypeScript 声明值"` | 预处理后得到用户消息 |
| T2 | 第一次模型请求返回可重试错误 | 会话检查策略，面板展示重试进度 |
| T3 | 新运行中的工具调用 `r1` 指向 `package.json` | 工具根据已装配的目录解析路径 |
| T4 | `r1` 返回的片段含 `"typescript":"5.8.3"` | 下一次模型请求使用工具证据 |
| T5 | 助手回答“声明值为 5.8.3” | 应用保留回答、证据与项目身份 |
| T6 | 会话停止且没有中止 | 在当前项目仍是 A 时展示结论 |

这个例子有一次按钮提交、两次底层运行、三次模型请求和一次工具执行。若统计面板用模型请求数当作用户点击量，就会多算两次。

---

# 7. 从事件系统观察一次界面故障

## 7.1 哪条事件让按钮过早恢复？

下列记录是经过裁剪的教学轨迹。假设宿主收到事件后只读取 `type`，在任何 `agent_end` 到来时把“完成”写进页面。

```jsonl
{"type":"agent_start"}
{"type":"agent_end","willRetry":true}
{"type":"agent_start"}
{"type":"agent_end","willRetry":false}
```

在第二行下方画一条横线。此处如果用户再次提交，可能看到任务仍在执行的提示。修改方案是把进度和最终状态分开。前一次结束时记录尝试信息，恢复时重新展示进度，收到 `agent_settled` 后才核实本次会话工作的结果。

**再做一个反例**　如果认证检查在运行开始前就抛错，你可能根本看不到 `agent_start`。在宿主中应同时处理 `prompt` 的异常分支。只等待一个永远不会到达的结束事件，会造成相反的故障，按钮一直不能再次点击。

## 7.2 把重试时间线补完整

```text
agent_start
  … 第一次模型请求失败 …
agent_end (willRetry = true)
  auto_retry_start
  … 等待恢复 …
agent_start
  … 收到一条包含 r1 调用的非错误助手消息 …
  auto_retry_end (success = true)
  … r1 开始，r1 返回，助手给出最终答案 …
agent_end
agent_settled
```

这是筛选后的成功恢复轨迹。对照[成功响应触发的重试收尾](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L1297-L1306)，成功恢复时，重试结束事件在下一次运行开始后发出，这时工具还可能没有执行。等待期取消时不要预填“下一次必定成功”。若运行根本没有启动，例如一个扩展命令直接处理了输入，就需要由命令路径结束等待。

---

# 8. 源码精读：跟踪一次提交如何发起、继续和收尾

从工厂中找到工作目录，把一条旧的“只读”消息追到 Agent，再沿一次提交寻找能触发第二次运行的判断。每次只追一个变量，先别展开所有配置。

以下代码节选自对应链接的 v1.12.0 源码，统一了缩进。`// …` 表示中间省略的行。片段依赖所在函数的局部变量，请在源文件中对照阅读。

---

## 8.1 阅读点一：相对路径到底以哪个目录为准？

源码：[`sdk.ts` · 第 193–212 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L193-L212)

打开编辑器后，进程可能运行在 `/host`。用户选择了目录 `/demo/A`。在这一段代码里标记三个可能产生工作目录的表达式。

```typescript
const cwd = resolvePath(options.cwd ?? options.sessionManager?.getCwd() ?? process.cwd());
const agentDir = options.agentDir ? resolvePath(options.agentDir) : getDefaultAgentDir();
let resourceLoader = options.resourceLoader;
// …
const settingsManager = options.settingsManager ?? SettingsManager.create(cwd, agentDir);
const sessionManager = options.sessionManager ?? SessionManager.create(cwd, getDefaultSessionDir(cwd, agentDir));
// …
const existingSession = sessionManager.buildSessionContext();
const hasExistingSession = existingSession.messages.length > 0;
```

### 顺着空值合并运算符求值

1. 宿主传入 `options.cwd = "/demo/A"` 时，优先采用这个值。
2. 省略它而管理器返回 `/demo/B` 时，使用管理器的工作目录。
3. 两者均未提供时，才退到 `process.cwd()`。随后用相应的管理器重建上下文。

**观察问题**　显式传 A 的目录，同时传入 B 的旧管理器，历史是否自动切成 A？

**解读**　这里没有按新目录重建传入的管理器。旧管理器仍可带来 B 的消息。宿主应在进入工厂前确认管理器与项目匹配。下面这张表可以帮助区分三类容易混淆的故障。

| 变量 | 解决的问题 | 传错后的症状 |
| --- | --- | --- |
| `cwd` | 选择项目目录，影响相对文件路径和项目资源查找 | 读到了宿主自己的 package.json |
| `agentDir` | 选择 Pi 用户级配置所在目录 | 发现意料之外的设置或凭据配置 |
| `sessionManager` | 选择历史和当前叶节点 | 新任务看到了旧项目的消息 |

---

## 8.2 阅读点二：旧消息如何进入新的 Agent？

源码：[`sdk.ts` · 第 396–465 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L396-L465)

先把 `existingSession.messages` 想成只含一句“先评估，只读”的数组，再分别圈出运行内核和应用会话接收的参数。

```typescript
const agent = new Agent({
    initialState: {
        systemPrompt: "",
        model,
        thinkingLevel,
        tools: [],
        messages: existingSession.messages,
    },
    convertToLlm: convertToLlmWithBlockImages,
    streamFn: async (model, context, options) => {
        const requestOptions = buildRequestOptions(options);
// …
const session = new AgentSession({
    agent,
    sessionManager,
    settingsManager,
    cwd,
    scopedModels: options.scopedModels,
    resourceLoader,
// …
initialActiveToolNames,
// …
});
```

### 分开看内核初始化和会话装配

第一步，`initialState.messages` 接收刚才重建的消息。第二步，`convertToLlm` 和 `streamFn` 决定怎样准备并发送模型请求。第三步，外层 `AgentSession` 接到 `agent` 和配置、资源、初始工具名单，完成面向应用的装配。

**观察问题**　调试器中看到 `tools: []`，是否说明调用方传入的 `read` 被忽略？

**解读**　这个断点位于内核初始化。继续到 `initialActiveToolNames`，等工厂返回后再检查 `session.getActiveToolNames()`。如果后者仍为空，再去追工具筛选。另一个常见误判是把内核对象构造成功等同于模型可用。

[模型选择](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L211-L240)。模型可以由宿主显式传递。否则工厂会结合已恢复的会话与默认配置寻找合适的模型。跟踪 `modelFallbackMessage`，思考“会话创建成功”与“已经可以向一个可用模型发起请求”的差别。

---

## 8.3 阅读点三：名单如何变成激活集合？

源码：[`sdk.ts` · 第 271–285 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L271-L285)

先把 `selectedToolNames`、`allowedToolNames` 和 `initialActiveToolNames` 写成三列。它们分别涉及名称选择、允许范围和初始激活结果。

```typescript
const toolListError = options.tools ? getToolListError(options.tools) : undefined;
if (toolListError) throw new Error(`Invalid tools option: ${toolListError}`);
const defaultToolNames = options.noTools ? [] : (settingsManager.getDefaultTools() ?? DEFAULT_TOOL_NAMES);
// A `tools` list of only `+name`/`-name` entries changes the default selection instead of
// replacing it, like the `defaultTools` setting.
const toolModifiers = options.tools?.some(isToolModifier) ? options.tools : undefined;
const selectedToolNames = toolModifiers ? applyToolModifiers(defaultToolNames, toolModifiers) : options.tools;
const allowedToolNames = toolModifiers
    ? options.noTools === "all"
        ? selectedToolNames
        : undefined
    : (options.tools ?? (options.noTools === "all" ? [] : undefined));
const excludedToolNames = options.excludeTools;
const isExcludedTool = excludedToolNames ? createToolNameMatcher(excludedToolNames) : undefined;
const initialActiveToolNames = (selectedToolNames ?? defaultToolNames).filter((name) => !isExcludedTool?.(name));
```

逐个代入 `options.tools = ["read","ls"]` 和 `excludeTools = ["ls"]`。合法性检查通过，无修饰符，选中与允许的普通名单都是两个名称。排除匹配器仅命中 `ls`，最后留下 `read`。

**观察问题**　为了只读而传 `["+ls"]`，结果安全吗？

**解读**　先看 `toolModifiers` 是否有值。修饰符会在默认集合上做增减，不能假设默认工具是空的。

看 [sdk.ts 的名称过滤](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L274-L286)。设默认集合有 read、bash、edit、write，宿主传入 `tools: ["read", "ls"]` 再传入 `excludeTools: ["ls"]`。按普通名称选择后剩 read 和 ls，排除后只剩 read。若改传 `["+ls"]`，它表示在默认集合上增加工具，有可能保留写入能力。加减修饰符和普通名单不能混用。启动后记得验证激活集合。

---

## 8.4 阅读点四：为什么检查两次运行状态？

源码：[`agent-session.ts` · 第 2286–2307 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2286-L2307)

沿请求 A 的执行路径读一遍，再在认证等待点插入请求 B。

```typescript
    prepared = await this._preparePrompt(text, options);
    if (!prepared) return;
    // A prompt sent while a run streams is queued into it, without requiring a model and auth.
    if (this.isStreaming) {
        await this._queuePrompt(prepared.text, prepared.images, options);
        return;
    }
    await this._validateModelAndAuth();
} finally {
    this._promptPreflightCount--;
}
// …
if (this.isStreaming) {
    await this._queuePrompt(prepared.text, prepared.images, options);
    return;
}
await this._startRun({ messageType: "user", prompt: prepared.text, images: prepared.images }, () =>
    preflightResult?.("started"),
);
```

| 时刻 | 请求 A | 请求 B |
|---|---|---|
| ① | 准备完文本，第一次检查为空闲 | 尚未提交 |
| ② | 等待认证 | 快速通过认证，进入 `_startRun` |
| ③ | 恢复执行，再次检查为忙碌 | 正在运行 |

**观察问题**　去掉第二次检查，哪一步丢失了保护？

**解读**　③ 将错误地进入新运行的准备过程。保留检查时转入 `_queuePrompt`，按调用方策略排队或报告缺少策略。若 `prepared` 为空则直接返回，此次提交根本不会走到认证。

为什么不能只在进入函数时判断一次空闲？想象请求 A 在等待认证，请求 B 先完成认证并启动。此时 A 恢复执行，进入函数时观察到的空闲状态已经过期。这是异步代码中的时序问题，即使没有两个操作系统线程，也会发生。可对照[并发提交测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-concurrent.test.ts)。

---

## 8.5 阅读点五：哪一行把一次提交延展为另一次运行？

源码：[`agent-session.ts` · 第 2062–2080 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2062-L2080)

本次只跟踪外层循环。先用铅笔盖住 `finally`，预测第一次错误后控制流到了哪里。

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
} finally {
    if (this._agentRunAbortRequested) this._finishCancelledRetry();
    this._failedResponse = undefined;
    this._runSystemPromptOptions = undefined;
    this._flushPendingBashMessages();
    this._flushPendingCustomMessages();
    await this._emitAgentSettled();
```

第一遍从 `agent.prompt(messages)` 返回。若 `_handlePostAgentRun()` 要求继续，且没有中止请求，进入第一个 `agent.continue()`。第二遍若没有后处理工作，还要询问 `_runBeforeSettleBoundary()`。该边界也没有后续工作时，循环才退出并进入收尾。

**观察问题**　为什么不直接重新调用 `prompt(messages)`？

**解读**　原始用户消息已经进入历史。继续运行可以利用会话为恢复准备好的状态，再次提交原问题却可能重复一条用户意图。另请注意两个 `continue()` 对应不同判断，不能把所有自动继续都归因于重试。

看 [会话的后处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2143-L2185)。检查取消请求，取出最近助手消息，判断错误可否重试，必要时检查压缩恢复。返回的布尔值影响外层是否调用 `agent.continue()`。

**离线回放**　打开 [临时错误重试测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-retry.test.ts#L125-L179)。遮住断言，先画两列时间线。一列只记 `agent_start` 和 `agent_end`，另一列在自动恢复后再记录 `agent_settled`。把第一次错误改成不可重试错误，检查哪个箭头应该消失。再假设第二次进入了工具调用，对照[等待后续工具的测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-retry.test.ts#L237)，回答等待到第一条助手消息会漏掉什么。

---

## 8.6 阅读点六：界面看到了消息，为什么日志里还没有它？

回到 [AgentSession 的事件转发与记录](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L1262-L1308)。把下面这段按执行顺序读一遍。中间省去了自定义消息分支的内部实现。

```ts
await this._emitExtensionEvent(event);
this._emit(event.type === "agent_end" ? { ...event, willRetry: this._willRetryAfterAgentEnd(event) } : event);

// …
if (event.type === "message_end") {
    let entryId: string | undefined;
    // …
    if (event.message.role === "custom") {
        // …
    } else if (
        event.message.role === "system" ||
        event.message.role === "user" ||
        event.message.role === "assistant" ||
        event.message.role === "toolResult"
    ) {
        // …
        entryId = this.sessionManager.appendMessage(event.message);
    }
    if (entryId) this._entryIdsByMessage.set(event.message, entryId);
    // …
}
```

当本次消息是工具结果 `r1` 时，第一步先等待扩展事件。第二步向公开订阅者发布事件。这时监听器已经能通过 `event.message` 读取消息。第三步才进入 `message_end` 分支，调用管理器追加并记录条目标识。

**观察问题**　如果在同步订阅回调里立即读取 `manager.getEntries()`，能要求末尾一定是刚收到的消息吗？

不能。订阅通知先于这段持久化代码。要检查当前事件，请直接读取它携带的对象。要确认会话最终记住了什么，等这一轮处理完，再查看管理器。也不要把每次文本增量都当成需要额外保存的一条新消息。

再将事件换为 `agent_end`，第二行会额外附带 `willRetry`。这就是命令行实验可以直接读到布尔值的原因。第 12 讲会继续研究写入管理器后，怎样从一条记录追到它所在的分支。

---

# 9. 动手实验

## 实验一：先检查装配，再切换历史

在第 5 节已经成功创建会话后，先把模型调用从实验中拿掉。这样可以把目录、工具筛选和历史选择的错误与网络连接分开。

### 步骤一：检查只读工具

保存为 `09.mts`，执行 `node 09.mts`。这里给出独立的工作目录与配置目录，从空历史开始，只启用 `read`。

```typescript
import assert from "node:assert/strict"
import { mkdtemp } from "node:fs/promises"
import { join } from "node:path"
import { tmpdir } from "node:os"
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent"

const cwd = await mkdtemp(join(tmpdir(), "pi-session-"))
const manager = SessionManager.inMemory(cwd)
const { session } = await createAgentSession({
  cwd, agentDir: join(cwd, "agent-data"),
  sessionManager: manager, tools: ["read"]
})
const off = session.subscribe(e => console.log(e.type))
try {
  assert.deepEqual(session.getActiveToolNames(), ["read"])
  assert.equal(manager.getSessionFile(), undefined)
  console.log("ready", session.getActiveToolNames())
} finally {
  off()
  session.dispose()
}
```

**预测与观察**　应看到 `ready [ 'read' ]`。没有调用 `prompt`，因此不会产生完整的模型运行轨迹。`manager.getSessionFile()` 为 `undefined` 只意味着这次会话不保存历史文件。会话仍会初始化配置和模型运行时。内存管理器不能隔离文件系统。

将 `tools` 改为 `["read", "ls"]`，先保留原断言。观察差异后，把断言改为比较两个名称的集合。再思考如果你选择 `cwd` 时只把路径传给管理器，没有传给 SDK 工厂，相对路径应该由谁解析。回到 [官方工具配置示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/05-tools.ts) 查证。

### 逐行追踪和观察

`mkdtemp` 创建专属目录，`join(cwd, "agent-data")` 给它独立配置位置。`SessionManager.inMemory(cwd)` 保管样例历史。三者分开设置，能避免误用个人历史。

`await createAgentSession(...)` 返回对象中的 `session` 提供高层能力。`off` 接收的是取消订阅函数。即使断言抛错，`finally` 依然会调用它并释放会话。只在成功路径释放资源会给长期运行的宿主留下重复监听问题。

记录一次成功启动、一次工具筛选不符合预期的结果。要能指出失败出现在工厂之前、工厂之内还是宿主的断言中。这里由宿主对期望值作比较，配置与预期不匹配时不应启动真正的模型工作。

### 步骤二：固定项目，替换会话历史

保存为 `09b.mts` 并运行 `node 09b.mts`。只改变传入的管理器，工作目录和工具筛选保持一致。预测第二份会话能否得到第一份会话的约束。

```typescript
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent"
import { mkdtemp } from "node:fs/promises"
import { tmpdir } from "node:os"
import { join } from "node:path"
import assert from "node:assert/strict"

const cwd = await mkdtemp(join(tmpdir(), "pi-restore-"))
const agentDir = join(cwd, "agent-data")
const saved = SessionManager.inMemory(cwd)
saved.appendMessage({role: "user", content: "评估 ES2022，只读", timestamp: 1})

for (const [name, manager] of [
  ["old", saved], ["new", SessionManager.inMemory(cwd)]
] as const) {
  const {session} = await createAgentSession({
    cwd, agentDir, sessionManager: manager,
    tools: ["read", "ls"], excludeTools: ["ls"]
  })
  try {
    const users = session.messages.filter(m => m.role === "user")
    console.log(name, users.length, session.getActiveToolNames())
    assert.equal(users.length, name === "old" ? 1 : 0)
    assert.deepEqual(session.getActiveToolNames(), ["read"])
  } finally {
    session.dispose()
  }
}
```

应分别看到 `old 1 [ 'read' ]` 和 `new 0 [ 'read' ]`。这里只统计用户消息，避免把系统上下文等辅助信息当成用户输入。

假设用户第一天说「不允许修改」，第二天从另一个标签页进入同一个工作区。工作目录一致不足以恢复同一份历史。如果只读是一项必须跨会话生效的规则，宿主应在能力选择和执行环境中持续施加限制，不能依赖昨日消息正好还在当前上下文。

**破坏实验**　把 `excludeTools` 置为空数组。两个会话的工具集合都会改变，用户消息数仍符合原预测。这样就能把工具筛选错误与历史选择错误分离。

## 实验二：用 SDK 做一个能查版本和编译目标的命令行助手

### 步骤一：选定本次需要实现的能力

终端接受两个问题。`查版本` 需要读取 `package.json`，`查目标` 需要读取 `tsconfig.json`。不支持的输入只打印用法并设置非零退出码。两条正常路径的读取工具相同，传递的文件路径不同。

让课堂模型只负责两次决策。它第一次从真实请求中取得用户问题，选择要读的文件。第二次从工具返回的内容中提取值。版本作为参数传给样例工厂和验收断言，回答要来自读取结果。

### 步骤二：编写 `ask.mts`

```ts
import assert from "node:assert/strict"
import { fauxAssistantMessage as answer, fauxToolCall } from "@earendil-works/pi-ai"
import { openLab } from "./lab.mts"

const args = process.argv.slice(2)
const retry = args.at(-1) === "--retry"
if (retry) args.pop()
const [question, version = "^6.0.0"] = args
if (args.length > 2 || version.startsWith("--") ||
    (question !== "查版本" && question !== "查目标")) {
  console.error("用法：node ask.mts 查版本|查目标 [声明值] [--retry]")
  process.exitCode = 2
} else {
  const { fake, session } = await openLab(version)
  let reads = 0, runs = 0, settled = 0
  const off = session.subscribe(e => {
    if (e.type === "agent_start") runs++
    if (e.type === "tool_execution_end" && !e.isError) reads++
    if (e.type === "agent_settled") settled++
    if (e.type === "agent_end") console.error("agent_end", e.willRetry)
    if (e.type === "auto_retry_start" || e.type === "auto_retry_end") console.error(e.type)
  })
  try {
    fake.setResponses([
      ...(retry ? [answer("", {
        stopReason: "error", errorMessage: "overloaded_error"
      })] : []),
      ctx => {
        const last = ctx.messages.at(-1)
        assert.ok(last?.role === "user")
        const text = typeof last.content === "string" ? last.content :
          last.content.find(c => c.type === "text")?.text
        assert.equal(text, question)
        const path = text === "查版本" ? "package.json" : "tsconfig.json"
        return answer(fauxToolCall("read", { path }, { id: "r1" }),
          { stopReason: "toolUse" })
      },
      ctx => {
        const r = ctx.messages.at(-1)
        assert.ok(r?.role === "toolResult" && r.toolCallId === "r1")
        const block = r.content[0]
        if (r.isError || block?.type !== "text") throw Error("读取失败")
        const file = JSON.parse(block.text)
        return answer(question === "查版本"
          ? file.dependencies.typescript : file.compilerOptions.target)
      }
    ])
    assert.deepEqual(session.getActiveToolNames(), ["read"])
    await session.prompt(question)
    const value = session.getLastAssistantText()
    assert.equal(value, question === "查版本" ? version : "ES2020")
    assert.deepEqual([fake.state.callCount, runs, reads, settled],
      [retry ? 3 : 2, retry ? 2 : 1, 1, 1])
    console.log(value)
  } finally {
    off()
    session.dispose()
  }
}
```

这里的 `answer` 是导入的 `fauxAssistantMessage` 的局部别名。`fake.setResponses` 设置本次模拟服务的响应脚本。`--retry` 在两个正常响应前面插入一次临时过载错误。是否重试、怎样结束第一次运行、何时继续，都由真实会话负责。

**观察第一份输入。** 首次进入正常脚本时，最后一条应为用户消息。Pi 接受字符串和内容块数组两种用户正文形式，我们从中得到问题，而后决定调用哪个文件。若把文件名始终写成 `package.json`，第一条命令仍会成功，第二条问题却会暴露错误。

**观察第二份输入。** 若拿不到匹配的 `r1`，模型没有理由给出版本。脚本先检查角色、ID 与错误状态，再从文本块中解析 JSON。`session.getLastAssistantText()` 取得最终文本，宿主还要核对内容是否符合这个实验的已知真值。

**观察收尾。** 诊断通过 `console.error` 输出，最终答案使用 `console.log`。这让另一个程序可以只读取标准输出。`finally` 让断言失败和正常结束都能走到解除订阅和释放会话的路径。

### 步骤三：分别运行四条命令

```bash
node ask.mts 查版本
node ask.mts 查目标
node ask.mts 查版本 5.8.3 --retry
node ask.mts 查日期
```

| 输入 | 标准输出 | 模拟服务调用 | 底层运行 | 成功读取 | 会话停止 |
|---|---|---:|---:|---:|---:|
| 查版本 | `^6.0.0` | 2 | 1 | 1 | 1 |
| 查目标 | `ES2020` | 2 | 1 | 1 | 1 |
| 查版本，首次过载 | `5.8.3` | 3 | 2 | 1 | 1 |
| 查日期 | 无，标准错误给出用法 | 0 | 0 | 0 | 0 |

还可以省略版本、单独给出重试选项。运行 `node ask.mts 查版本 --retry`，应在重试后得到默认值 `^6.0.0`。解析器先取下末尾的选项，再读取位置参数。

上表最后一条命令以 2 退出。它在创建会话之前就发现输入不受支持。前面三条命令在检查这些数值之后才会输出答案。

### 步骤四：复现开场的两次结束通知

第三条命令会在标准错误里留下四行诊断。

```text
agent_end true
auto_retry_start
auto_retry_end
agent_end false
```

两次 `agent_end` 夹着一段恢复过程。原始脚本里只有一个 `session.prompt(question)`，`runs` 却等于 2。为了模拟晚装的监听器，在 `const off` 之前声明 `let enabled = false`。在订阅回调第一行加上 `if (!enabled) return`，直到 `await session.prompt(question)` 返回后才执行 `enabled = true`。会发生什么？

<details>
<summary>先做预测，再看答案</summary>

模拟服务和工具仍然有机会完成，最后的文本可能完全正确。晚装的监听器没有记录到前面的运行、读取和收尾，计数断言失败。只比较答案无法发现这个界面错误。去掉这个开关后，再把 `maxRetries` 调为 0，观察错误后是否仍然有第二次运行。故障实验应让原先针对成功恢复的断言失败。

</details>

### 步骤五：这个助手做到了什么？

它拥有独立入口，能读取命令行输入、加载指定项目、运行真实的内置工具、处理一次临时错误并输出答案。模拟服务只识别两个问题。要让它处理一般自然语言任务，还要选择真实模型与凭据来源，并重新设计接入测试，不能沿用固定请求次数作为所有任务的成功标准。

本讲没有给助手加入修改能力。即使后来激活了 `edit`，也要单独回答“能修改哪些文件、是否已经取得批准”。这是第 10 讲的任务。

---

# 10. 工程设计思考

## 10.1 可见性与操作权限

`getActiveToolNames()` 能验证当前激活的工具。实际文件访问权限取决于运行进程、工具后端和其他扩展。只启用了 read，仍要检查用户提供的路径是否应被允许访问。内存管理器能避免保存历史文件，但不能阻止模型请求发送文件内容。保密要求必须落实在数据进入请求之前。

**故障题**　切换项目后面板不再更新，但新请求在后台正常运行。先检查哪一层？

<details>
<summary>参考分析</summary>

若使用 AgentSessionRuntime 切换会话，运行时会替换活动 AgentSession。注册于旧实例的监听器不会自动订阅新实例。确认实例身份，释放旧订阅，再向新会话注册。可查阅 [SDK 生命周期说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/sdk.md#session-lifecycle)。另一个常见误判是把没有文本增量当作没有事件，应同时记录工具和运行事件。

</details>

## 10.2 为什么要先订阅再提交？

提交后的第一个运行事件可能在异步调用返回前发出。若宿主在 `await session.prompt(...)` 之后才监听，整段运行可能早已结束。可以先准备与项目绑定的监听器，再进入提交路径，并让抛错、取消和正常返回共享清理逻辑。

## 10.3 为什么切换面板不应直接销毁会话？

检查任务由项目服务发起时，面板仅是观察者。销毁会话会影响其他使用者。只有当所有者明确要停止任务时才中止，再按宿主策略等待收尾、解除订阅和释放资源。把“从屏幕移除”和“终止运行”分别做成测试。

## 10.4 如何处理排队中的“先别改”？

追加输入要等运行时到达合适的处理点。遇到需要立即停止的操作，应同时中止任务、撤销后续写入授权并检查已经发生的变化。不能把补充一句话当作已经成功回滚的证据。

---

# 11. 本讲知识地图

```text
宿主生命周期
├── 建立会话 → 选目录 → 选择会话树 → 选择模型与工具
├── 提交输入 → 解析扩展命令 → 预处理 → 启动或排队
├── 运行中 → 观察消息与工具 → 自动恢复或结束 → 核实结果
└── 切换项目 → 解绑旧监听器 → 重建会话 → 绑定新监听器
```

---

# 12. 课后练习

## 12.1 基础理解题

`SessionManager.inMemory()` 能否让 `read` 失去读取本地文件的能力？

<details>
<summary>参考答案与讲解</summary>

不能。它改变会话历史的保存方式。访问文件由工具、后端和进程权限决定。可以用实验一的 `undefined` 和激活的 `read` 两个观测表明内存模式下 read 仍能激活，实际能否访问具体文件还要核实执行权限。

</details>

## 12.2 架构分析题

项目 A 仍在后台检查，用户切换到 B。画出监听器的交接过程，并标明哪个对象继续持有 A 的状态。

<details>
<summary>参考答案与讲解</summary>

项目服务 A 保留会话和状态订阅，面板解除 A 的展示订阅，再绑定 B 的会话和快照。界面更新还要核对会话身份，A 的迟到结果只能更新 A。若用户要求终止 A，由 A 的所有者另行执行中止与清理。

</details>

## 12.3 执行过程推演题

收到两个 `agent_end`、一个 `agent_settled`，第一条结束记录标注 `willRetry`。能否据此认定用户重复点击？还要收集什么？

<details>
<summary>参考答案与讲解</summary>

不能。先对齐会话身份，再查看宿主提交编号和重试事件。一次提交可能产生失败、重试、成功两轮底层运行。若有两个独立提交编号，再检查第二条是在队列里等待、另起运行，还是被拒绝。

</details>

## 12.4 开放思考题

需要把面板做成跨项目检查队列。只允许同一项目同时执行一个检查，你会用什么键管理并发？

<details>
<summary>参考答案与讲解</summary>

可以按宿主确认的项目身份建立队列，每项绑定具体会话和提交序号，工作区关闭后明确任务归属。若路径可能存在别名，需要统一项目身份。不同会话仍可能共享文件，真正的写冲突要在后端再处理。

</details>

---

# 13. 本讲源码阅读清单

| 顺序 | 阅读入口 | 读完应能解释 |
| --- | --- | --- |
| 1 | [SDK 工厂](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L192-L240) | 工作目录、历史与模型的来源 |
| 2 | [初始工具](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L274-L286) | 普通名单与加减修饰符 |
| 3 | [输入处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2257-L2310) | 为什么两次检查流式状态 |
| 4 | [会话运行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082) | 一次请求为何可能启动多个底层运行 |
| 5 | [重试测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-retry.test.ts#L125-L179) | 怎样复现首次报错后的恢复 |

---

# 14. 本讲总结

这次从终端提交了一次问题，助手在暂时过载后恢复，最后只读了一次文件。

**第一，AgentSession 把内核运行放进具体项目。**

Agent 处理消息和工具。会话选择历史、准备输入并协调后续工作。

**第二，工厂的初始化分阶段完成。**

工作目录、模型运行时和资源加载器先确定来源，最终可用能力以装配完成后的会话为准。

**第三，历史和工作目录可以独立变化。**

换一个管理器就能让相同项目从空历史开始。需要持续生效的只读限制应在执行处落实。

**第四，输入、事件、落盘各有时机。**

先订阅再提交，收到消息就读取事件本身。检查历史时还要等会话完成记录。

**第五，一次提交可能包含多次底层运行。**

本例的三个模型请求分属两次运行。只有核对收尾状态和读取证据，才能向用户报告检查结果。

---

# 15. 下一讲预告

## 第 10 讲：Coding Tools 工程实现

现在用户希望把编译目标从 ES2020 升到 ES2022。配置文件里还有一条注释性字段，恰好也写着 ES2020。

> 用户批准修改目标字段，怎样保证另一个值不被误改？

| 学习内容 | 要解决的问题 |
|---|---|
| Read、Write、Edit、Bash | 四种工具各自承诺什么？ |
| 截断与匹配 | 如何识别不完整的输入和不唯一的旧文本？ |
| 进程与文件操作 | 为什么超时或取消后仍要核实结果？ |
| 权限与替换后端 | 如何把路径和批准落实在真实写入处？ |

下一讲将亲手实现一个只允许编辑指定配置文件的入口，并用拒绝、过期和批准三类测试核对写入次数。

---

[上一讲 · 第 08 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-08) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 10 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-10)

<a id="lesson-10"></a>

# 第 10 讲：Coding Tools 工程实现

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》<br>
> **课程阶段**：第四阶段 · 深入编程智能体 pi-coding-agent<br>
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)<br>
> **预计学习时间**：120 分钟<br>
> **难度等级**：★★★★☆

---

## 0. 本讲导读

**一份文件里的两个 ES2020**

上一讲，运行 `node ask.mts 查目标` 得到了 ES2020。现在用户看过兼容性评估，打算在教学项目里试用 ES2022。他又补充了一句。

> 只改 tsconfig.json 里的编译目标。先把准备改的地方给我看，等我确认再写。

假设助手读到文件，找到两处 ES2020。第一处是当前目标，第二处是对旧版本的说明。它请求把 ES2020 改成 ES2022，系统应该执行吗？

先别急着回答。读到的内容有没有被截断？两处匹配中究竟哪处属于用户批准的目标？若在确认框打开期间有人改了文件，批准还适用于当前版本吗？最后，终端显示“写入失败”，能否断定没有发生修改？

本讲先把这些问题拆成能单独验证的步骤。最后会真正打开一个临时文件，亲手输入批准或拒绝，检查磁盘状态和写入计数。

### 0.1 学习目标

完成本讲后，你应该能够独立完成以下任务。

- [ ] 能预测 read 的分页边界，识别输出中的附加提示。
- [ ] 能为 edit、write、bash 选择适用场景并解释失败条件。
- [ ] 能用内存后端验证一次成功和两次失败，解释为什么操作次数与最终内容要分开检查。
- [ ] 画出从工具请求到文件后端、再返回消息的路径。
- [ ] 能用同一份输入区分重叠、歧义和陈旧修改。
- [ ] 实现只允许修改指定配置、核验批准依据并在操作后复查的工具。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 修改意图与不变量 | 10 min |
| 第二部分 | 工具契约和分层 | 15 min |
| 第三部分 | 读取与并发 | 15 min |
| 第四部分 | 编辑和事件时序 | 15 min |
| 第五部分 | 匹配、落盘与进程控制 | 25 min |
| 第六部分 | 内存对照、磁盘确认与故障恢复 | 40 min |

---

# 1. 先定义目标和不变量

## 1.1 两处文字相同，含义也相同吗？

项目的编译配置如下。产品希望提高编译目标，同时保留说明字段。

```json
{"compilerOptions":{"target":"ES2020"},"note":"ES2020"}
```

若直接替换所有 `ES2020`，说明字段也会变化。若猜测第一个匹配就是目标，字段顺序稍作调整就会出错。更稳妥的是先取得真实片段，选择能唯一定位的 `"target":"ES2020"`，检查目标后再改。

这次任务的不变量有三个。文档字段仍为 ES2020，目标字段必须变为 ES2022，任何无法确认匹配位置的请求都不得触发写入。先写下这些不变量，才能判断一个看似成功的替换是否满足需求。

---

## 1.2 先让三个错误方案分别失败

将刚才的文件换成下面这一份。两个字段的顺序变了，含义保持不变。

```json
{"note":"ES2020","compilerOptions":{"target":"ES2020"}}
```

| 方法 | 得到的结果 | 如何让测试揭露错误 |
|---|---|---|
| 替换第一次出现的值 | 改了说明，目标仍是旧值 | 解析后核对 `compilerOptions.target` |
| 全部替换 | 目标正确，说明也被改了 | 同时断言 `note` 仍为 ES2020 |
| 只写入新的 compilerOptions | 目标正确，其他字段消失 | 对照整个预期对象，而非单个属性 |

第一个问题来自位置假设，第二个来自匹配范围，第三个则来自写入方式。它们不能靠同一句“请小心修改”来验证。

## 1.3 一次编辑需要几份数据？

用三份材料描述这次授权。

```text
before    用户审核的完整原文
after     工具计算出的候选内容
current   实际准备写入时再次读到的文件
```

先对比 `before` 与 `after`，判断改动是否满足需求。用户同意以后，再对比 `before` 与 `current`，判断这份批准是否仍适用。最后重新读取磁盘，检查它与 `after` 是否一致。这三个比较分别回答意图、时效和实际结果。

---

# 2. 四种能力，四种完成条件

| 工具 | 输入和可观察结果 | 阅读问题 |
| --- | --- | --- |
| [read](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L232-L350) | 路径、行偏移、行数限制，返回文本或图片等内容 | 输出出现截断提示时，下一次从哪一行继续？ |
| [edit](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit.ts#L149-L221) | 单个路径与 `edits` 数组，返回修改信息和 diff | 两个替换能否覆盖同一段原文？ |
| [write](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/write.ts#L57-L87) | 路径和文件完整内容 | 若文件原先已有未纳入输入的字段，写完还在吗？ |
| [bash](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/bash.ts#L28-L43) | 命令与可选超时秒数 | 命令没有返回时谁限制持续时间？ |

`read` 的 `offset` 从 1 开始。先限定读取的区域，发现内容不完整时再继续。`write` 适合已知完整内容的场景。`bash` 的 `timeout` 以秒为单位，省略时没有默认超时时间。超时或取消也可能发生在某些外部操作已经生效之后。

操作的粒度决定应该验证什么。read 的关键是信息范围，edit 的关键是匹配依据，write 的关键是完整替换内容，bash 的关键是进程的结束状态和实际副作用。用 write 实现局部变更时，宿主需要自己承担保留文件中其他内容的责任。

---

## 2.1 能用一个 Shell 命令解决，为什么还要定义 edit？

对比两种请求。第一种声明“找到完整旧片段，替换为下面的新片段”。第二种只给出一段命令字符串。第一种允许工具在执行前检查旧片段是否为空、匹配几次、不同替换是否重叠。第二种要求宿主理解一段可能启动多个进程的程序，执行范围更难事先确定。

若业务目标是只允许改一个字段，可以把可用接口再缩小为 `upgrade(root, name, approve, stats)`。候选的旧值和新值由实现固定，调用者无法传入任意脚本或任意文件内容。第 5 节会编写这个入口。

## 2.2 读文件和看命令输出，为什么一个看开头，一个看末尾？

配置文件通常先看前面几行，随后按行号继续。编译器可能输出几千行进度，最有用的错误摘要却在最后。Pi [命令工具的输出处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/bash.ts#L380-L410)会在超出限制时保留尾部并提示完整输出的保存情况。

假设一个构建产生 2400 条短记录，字节预算充足，按 2000 行上限计算，最后返回的是第 401 至 2400 行。第一条失败诊断若恰好在第 372 行，只看末尾就会误以为没有错误。实际排查时还要检查完整输出是否保存成功，避免把路径提示也当成日志正文。

---

# 3. 工具执行的分层架构

```mermaid
flowchart LR
    A[模型提出工具调用] --> B[内核验证参数]
    B --> C[会话扩展作决策]
    C --> D[工具执行函数]
    D --> E[文件后端或命令进程]
    E --> F[执行结果和细节]
    F --> G[助手下轮可见内容与界面状态]
```

这个分层决定实验的覆盖边界。直接调用 `createEditTool(...).execute(...)` 可检查替换与写入逻辑，但不会自动覆盖模型参数校验或审批扩展。若需要验证用户拒绝之后不会写入，就要从审批之前发起测试，并在最下游放一个写入计数器。

---

## 3.1 哪一层可以替换？

阅读 [EditOperations 和默认实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit.ts#L79-L95)。下面摘出三个方法签名，省略文档注释。

```ts
export interface EditOperations {
    readFile: (absolutePath: string) => Promise<Buffer>;
    writeFile: (absolutePath: string, content: string) => Promise<void>;
    access: (absolutePath: string) => Promise<void>;
}
```

把它们放到实际工作中看。`access` 判定某个候选路径能否使用。`readFile` 提供原始字节，编辑算法负责匹配、计算新文本和生成差异。`writeFile` 收到的已经是完整候选文本。

如果只替换这三个方法，你可以让同一份 Pi 编辑算法在内存样本、受控临时目录或远程工作区中运行。后端要约定路径指向哪里、写入的失败意味着什么、如何报告取消。模型无需了解底层是内存还是磁盘。

## 3.2 读不到和拒绝访问为何要分开？

Pi 可能为了不同的路径拼写查找候选文件。接口注释约定，只有路径确实不存在才通过 `ENOENT` 表示缺失。访问被拒绝时不能随意伪装成不存在，否则后续查找可能错误地尝试另一个拼写。课堂实现还会在进入 Pi 之前只接受一个精确的文件名，并在每个操作方法里复核绝对路径。

## 3.3 给项目点了“信任”，就允许模型修改了吗？

先区分三种控制手段。参考 [Pi 安全说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/security.md#project-trust)。

| 控制位置 | 主要解决的问题 | 本讲的选择 |
|---|---|---|
| 项目信任 | 哪些项目提供的设置、扩展等会自动加载 | 不依赖第三方项目扩展 |
| 工具与后端 | 哪项能力有入口，哪些具体操作能通过 | 固定路径、固定变更、独立确认 |
| 操作系统或外部沙箱 | 哪些文件、凭据、网络和进程实际上可达 | 使用实验专属临时目录，明确它没有隔离整个进程 |

如果受控工具拒绝写入，另一个拥有相同进程权限的扩展仍然可能直接访问文件。若面对不可信项目，应该把需要限制的执行主体放进隔离环境，只提供必要挂载、网络和凭据。仅把内置工具移入容器时，宿主扩展仍在容器之外。详见[隔离运行指南](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/containerization.md)。

---

# 4. Read 的输出为什么不能直接写回？

考虑只有四行的 `fixture.json`。第一次读取前两行时，读工具可能在正文后附上“还有两行，请从 offset=3 继续”之类的操作提示。此时直接用 `JSON.parse` 解析第一次结果会失败，即使磁盘文件完全合法。

再假设文件只有一行，却包含一个巨大的编码对象。增加 `limit` 仍然没有用，因为限制来自字节数。查阅 [truncate.ts 的默认值](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/truncate.ts#L11-L12)，一般文本输出受 2,000 行和 50 KiB 两个上限约束。进一步看 [read.ts 的选择分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L310-L351)，分别找出单行超过字节预算、总输出被截断、用户主动限制行数三个分支。它们给下一步操作提供的线索不同。

| 看到的现象 | 首先判断 | 行动 |
| --- | --- | --- |
| 文件末尾缺少括号 | 是否只拿到部分内容 | 按提示继续取证，不立刻声称项目配置损坏 |
| 首行就超过上限 | 单行内容过大 | 使用已有授权的结构化提取能力，或请用户提供合适的样例 |
| 目标字段没有出现 | 是否已覆盖所有相关区域以及继承的配置 | 报告已读范围和未核实范围 |
| 读到了完整文本但解析失败 | 是否包含 JSONC 注释或尾逗号 | 使用项目匹配的解析器，切勿把文本提示写回原文件 |

还要区分“获得文件的一部分”和“获得另一个版本的一部分”。若用户在读取两页之间修改了文件，拼接结果可能从未在任何单一时刻存在。对稳定性要求高的业务，应在同一个快照上分页，或在开始和结束时核对可靠的文件版本。

---

# 5. 实现一个带路径限制和写入确认的编辑入口

## 5.1 排队能保护什么？

阅读[同文件写入队列](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/file-mutation-queue.ts#L32-L85)。访问同一目标的变更要等待前面的操作释放，互不相交的目标仍可并行。队列使用进程内数据结构，其他程序写文件不受这张表约束。

假设两个操作都从版本 v1 开始准备。A 先修改目标生成 v2，B 在队列中等待。B 出队后如果按旧目标精确匹配，可能收到未找到。如果使用整文件写入 v1 派生的结果，就可能把 A 的变更覆盖掉。队列让实际执行有顺序，无法替代业务合并和版本校验。

---

## 5.2 明确这份实验的信任边界

下面的练习面向 Linux 上自己创建、没有其他不可信进程控制的临时目录。要求运行环境支持 `O_NOFOLLOW`。我们处理一份已知编码、没有重复键的简单 JSON 样本。真实 tsconfig.json 可能带有注释、尾逗号和继承关系，应用到真实项目时需要匹配其配置语法。

- 根目录由宿主创建，不能由模型选择。只接受文件名 `tsconfig.json`，不接受任何子目录、绝对路径或 `..`。
- 文件必须已经存在，是普通文件且只有一个硬链接。通过 `lstat` 检查，打开时也禁止跟随末级符号链接。
- 先核对修改后的对象，确认只改变指定目标。用户看到完整的旧值和候选值。
- 只有明确获得批准，才打开允许修改的文件句柄。写前检查原始字节，并通过同一打开句柄执行写入。

这里把批准绑定到路径、字节内容和固定变更。若另一个程序将文件替换为字节完全相同的版本，本实验不会检测文件身份变化。我们也没有让文件系统执行原子的比较并交换。恶意替换父目录、检查之后再并发写入、断电后的部分写入等问题仍需额外的隔离、协调和恢复方案。

## 5.3 编写 `guarded-edit.mts`

```ts
import { constants as fs } from "node:fs"
import { lstat, open, realpath } from "node:fs/promises"
import { join } from "node:path"
import { isDeepStrictEqual } from "node:util"
import { createEditTool } from "@earendil-works/pi-coding-agent"

type Approve = (path: string, before: string, after: string) => Promise<boolean>

export async function upgrade(root: string, name: string, approve: Approve,
    stats: { writes: number }) {
  if (name !== "tsconfig.json") throw Error("路径未授权")
  if (!fs.O_NOFOLLOW) throw Error("当前平台不支持此实验")
  const cwd = await realpath(root)
  const allowed = join(cwd, name)
  async function check(path: string) {
    if (path !== allowed) throw Error("路径未授权")
    const st = await lstat(path)
    if (!st.isFile() || st.nlink !== 1) throw Error("只接受无链接的普通文件")
  }

  let original: Buffer | undefined
  const edit = createEditTool(cwd, {
    operations: {
      access: check,
      async readFile(path) {
        await check(path)
        const fd = await open(path, fs.O_RDONLY | fs.O_NOFOLLOW)
        try {
          original = await fd.readFile()
          return original
        } finally { await fd.close() }
      },
      async writeFile(path, text) {
        if (!original || path !== allowed) throw Error("缺少合法快照")
        const before = original.toString("utf8")
        const expected = JSON.parse(before)
        if (expected.compilerOptions?.target !== "ES2020") throw Error("目标不符")
        expected.compilerOptions.target = "ES2022"
        if (!isDeepStrictEqual(JSON.parse(text), expected)) throw Error("超出修改范围")
        if (await approve(path, before, text) !== true) throw Error("未批准")

        await check(path)
        const fd = await open(path, fs.O_RDWR | fs.O_NOFOLLOW)
        try {
          const st = await fd.stat()
          if (!st.isFile() || st.nlink !== 1) throw Error("目标已改变")
          if (!(await fd.readFile()).equals(original)) throw Error("快照已过期")
          const bytes = Buffer.from(text)
          stats.writes++
          let pos = 0
          while (pos < bytes.length) {
            const n = await fd.write(bytes, pos, bytes.length - pos, pos)
            if (!n.bytesWritten) throw Error("写入未前进")
            pos += n.bytesWritten
          }
          await fd.truncate(bytes.length)
        } finally { await fd.close() }
      }
    }
  })

  return edit.execute("upgrade-1", { path: name, edits: [{
    oldText: '"target":"ES2020"', newText: '"target":"ES2022"'
  }] })
}
```

注意入口只接收一个确认函数，模型不能通过传入字符串 `"YES"` 给自己授权。真正接入应用时，要让可信宿主创建和持有这个回调。

## 5.4 从三次检查理解代码

### 位置一：拿到原文字节

`operations.readFile` 保存本次匹配使用的 `Buffer`。这个局部变量只属于当前调用。下次有人重新申请修改时，会获得另一份快照。若把它挪到模块全局，并发任务就可能相互覆盖审核依据。

### 位置二：工具已算出候选内容，磁盘还没改

`operations.writeFile` 并不马上写入。它先从旧内容解析出独立对象，将目标字段设为 ES2022，再与候选对象进行深度比较。这样一来，就算唯一命中的 `target` 恰好来自别处，也不能靠一次文本匹配绕过业务检查。

接下来调用 `approve(path, before, text)`。只有返回布尔值 `true` 才继续。本例在受控后端内部等待确认，因而同一文件的后续变更会排队。若人工审批可能等几小时，工程上通常先形成提案、释放队列，批准后重新取得执行权，并重新验证快照。

### 位置三：批准后再次读取

打开文件时使用 `O_RDWR`，不能先用会清空原文件的写入模式。否则“准备看看旧内容是否匹配”这个动作本身就会破坏证据。读完当前字节后，用 `equals` 与原始快照比较。即使另一个人只改动了说明字段，旧批准也会失效。

最后的循环需要显式传入写入位置。先前的读取已经消耗了文件偏移量，从 0 开始写可以避免把新内容附加到旧内容末尾。如果一次只写入部分字节，下一次从实际写入位置继续。`truncate` 移除可能剩余的旧尾部。`stats.writes` 统计进入写入阶段的尝试次数，而非系统调用数或成功次数。

---

# 6. 一次编辑请求的完整生命周期

## 6.1 先把意图变成数据

以目标字段为例，传入工具的参数可以被简化为下面的 JSON。注意 `edits` 数组中的引号转义。

```json
{"path":"tsconfig.json","edits":[{"oldText":"\"target\":\"ES2020\"","newText":"\"target\":\"ES2022\""}]}
```

```mermaid
flowchart TD
    A[解析路径并等待写入队列] --> B[读取当前原文并规范化换行]
    B --> C{各旧片段唯一且互不重叠吗}
    C -->|否| X[返回错误]
    C -->|是| D[计算新文本和差异]
    D -->|计算失败| X
    D -->|完成| E[写入文件]
    E --> F[返回修改信息]
```

第一步从相对路径定位工作对象。第二步读取当下的原文。第三步按用户请求生成所有匹配位置。第四步计算替换结果及差异。第五步才真正交给写入后端。最后返回执行说明。模型接收到的成功消息不能替代对写后内容的复查。

---

## 6.2 跟踪一次成功修改

```mermaid
sequenceDiagram
    participant M as 模型
    participant A as Agent Loop
    participant T as edit
    participant F as 文件后端
    M-->>A: toolCall b，定位 target 字段
    A->>A: 校验参数，检查调用策略
    A->>T: execute(b, args)
    T->>F: 读取当前版本
    F-->>T: target 与 note 均为 ES2020
    T->>T: 匹配一个区间，生成差异
    T->>F: 写入 target 为 ES2022 的内容
    F-->>T: 写入操作结束
    T-->>A: 结果文本与差异信息
    A->>M: 下一轮带上工具结果
```

1. **提出请求**。模型生成调用 `b`，传入了上一小节的 `edits` 数组。此刻后端累计写入数为 0。
2. **校验参数与授权**。确保请求形状正确，再由策略对实际变更做决定。一个包含 `path` 的合法参数也可能指向未授权文件。
3. **选取原文**。工具进入队列后读取文件。若等候期间内容改变，这次读到的可能已经是新版本。
4. **建立替换**。完整字段 `"target":"ES2020"` 匹配一次。只传 `ES2020` 会命中说明字段，不能继续。
5. **形成差异**。此时已能展示目标与说明字段的不同命运。由工具计算的差异还没有让后端写入次数增加。
6. **执行写入**。后端成功返回后累计写入数为 1。如果在请求发出和收到回执之间断连，本次写入状态要标为待核实。
7. **返回结果**。内核把 `toolCallId=b` 的结果交还给后续推理。若任务要求验证，还应读取实际内容，核对目标和所有必须保留的字段。

---

## 6.3 把审批时间也放进去

```mermaid
sequenceDiagram
    participant E as Pi 编辑工具
    participant O as 受控文件后端
    participant U as 用户
    participant F as 磁盘文件
    E->>O: 读取原文
    O->>F: 打开指定配置，记录快照
    F-->>E: target=ES2020，note=ES2020
    E->>E: 匹配、计算候选与差异
    E->>O: writeFile(path, 候选)
    O->>U: 展示原文和候选
    alt 用户拒绝
        U-->>O: false
        O-->>E: 抛出未批准，写入尝试 0
    else 用户批准
        U-->>O: true
        O->>F: 重新打开并比对当前字节
        alt 内容发生变化
            O-->>E: 抛出快照已过期
        else 内容仍一致
            O->>F: 通过当前句柄写入
            O-->>E: 返回
        end
    end
```

试想等待确认时另一名开发者将 `note` 改成 `reviewed`。旧的目标片段仍然存在，匹配算法没有出错。候选全文却包含改动前的说明，直接保存会把同事的修改覆盖掉。实验三会让这次竞争发生在一个确定的位置，避免靠手速复现故障。

---

# 7. 从工具事件定位一次失败

## 7.1 以调用 ID 连接各个阶段

以下只保留教学所需字段，忽略流式增量。假设三次调用均进入工具实现，宿主没有在前置钩子中拦截。

```text
tool_execution_start   a    edit
tool_execution_end     a    isError=true     匹配两处
tool_execution_start   b    edit
tool_execution_end     b    isError=false    替换一个区间
tool_execution_start   c    edit
tool_execution_end     c    isError=true     旧原文不存在
```

如果只看“结束”次数，会得到三次。如果看成功的工具执行，只剩一次。如果问磁盘实际持久化了多少次，这份日志本身不足以作答。需要把调用 ID 与后端的写操作记录关联。

## 7.2 为什么用直接调用做实验？

第 9 节直接使用 `execute`，没有 Agent Loop 负责发送上述事件。可观测数据变成 Promise 的结果、返回的差异和后端写入次数。要调试“为什么审批没有触发”，应该沿工具调度和扩展绑定链路检查。要调试“为什么两个旧片段无法一起替换”，直接固定工具输入更容易定位。

---

# 8. 源码精读：从第一行原文到最后一次写入

按读取、匹配、修改、整文件写入、进程执行的顺序阅读。前面三个断点处理同一份配置，后面两个断点回答为什么取消操作之后仍要检查项目。

以下代码节选自对应链接的 v1.12.0 源码，统一了缩进。`// …` 表示中间省略的行。片段依赖所在函数的局部变量，请在源文件中对照阅读。

---

## 8.1 阅读点一：下一页的起点能直接使用数组下标吗？

源码：[`read.ts` · 第 321–351 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L321-L351)

用四行短文本，指定 `offset=1, limit=2`。假设首行不超限、输出也没有被系统截断。先读最后的用户限制分支。

```typescript
if (startLine >= totalFileLines) {
    throw new Error(`Offset ${offset} is beyond end of file (${totalFileLines} lines total)`);
}
// A user-specified limit is honored before truncation.
const userLimitedLines =
    limit === undefined ? undefined : Math.min(startLine + limit, totalFileLines) - startLine;
// …
} else if (userLimitedLines !== undefined && startLine + userLimitedLines < totalFileLines) {
    // User-specified limit stopped early, but the file still has more content.
    const remaining = totalFileLines - (startLine + userLimitedLines);
    const nextOffset = startLine + userLimitedLines + 1;
    outputText = `${truncation.content}\n\n[${remaining} more lines in file. Use offset=${nextOffset} to continue.]`;
} else {
    // No truncation and no remaining user-limited content.
    outputText = truncation.content;
```

1. `startLine` 是内部下标 0，`totalFileLines` 为 4。
2. `userLimitedLines = min(0 + 2, 4) - 0 = 2`，说明本页取了两行。
3. 剩余行数为 2，下一页给用户的起点为 `0 + 2 + 1 = 3`。
4. 第二页使用内部下标 2。此时 `2 + 2 < 4` 为假，直接输出正文。

**观察问题**　如果第一页实际只能返回一行，仍然用 3 吗？

**解读**　不能。系统先截断时落入前面的分支，常规续读取决于真实输出行数。若首行本身就超出字节限制，还要单独处理，不能假设每次返回都有一整行可拼接。

---

## 8.2 阅读点二：怎样判断替换有歧义？

源码：[`edit-diff.ts` · 第 359–393 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit-diff.ts#L359-L393)

给每次替换准备一张纸条。纸条上写原文起点、长度和新文本，先不动文件。

```typescript
const initialMatches = normalizedEdits.map((edit) => fuzzyFindText(normalizedContent, edit.oldText));
const usedFuzzyMatch = initialMatches.some((match) => match.usedFuzzyMatch);
const replacementBaseContent = usedFuzzyMatch ? normalizeForFuzzyMatch(normalizedContent) : normalizedContent;

const matchedEdits: MatchedEdit[] = [];
for (let i = 0; i < normalizedEdits.length; i++) {
    const edit = normalizedEdits[i];
    const matchResult = fuzzyFindText(replacementBaseContent, edit.oldText);
    if (!matchResult.found) {
        throw getNotFoundError(path, i, normalizedEdits.length);
    }

    const occurrences = countOccurrences(replacementBaseContent, edit.oldText);
    if (occurrences > 1) {
        throw getDuplicateError(path, i, normalizedEdits.length, occurrences);
    }
// …
matchedEdits.sort((a, b) => a.matchIndex - b.matchIndex);
for (let i = 1; i < matchedEdits.length; i++) {
    const previous = matchedEdits[i - 1];
    const current = matchedEdits[i];
    if (previous.matchIndex + previous.matchLength > current.matchIndex) {
        throw new Error(
            `edits[${previous.editIndex}] and edits[${current.editIndex}] overlap in ${path}. Merge them into one edit or target disjoint regions.`,
        );
    }
}
```

调用 a 的 `oldText` 是 `ES2020`。找到第一个位置还不够，`occurrences` 为 2，于是抛错。调用 b 指定完整字段，只有一个位置。调用 c 重放旧片段，`matchResult.found` 为假，在计数前已失败。

**观察问题**　如果每条纸条都只命中一次，可以任意组合吗？

**解读**　假设两个区间是 `[2, 7)` 与 `[6, 9)`。按起点排序后，前一个结束位置 7 大于后一个起点 6，说明重叠。把第二个起点改为 7 就只剩相邻。

在 [edit-diff.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit-diff.ts#L343-L405) 中注意，所有替换都基于同一份原文匹配。给定原文 `abc`，第一个替换把 `a` 变成 `x`，第二个替换若要求从 `xbc` 继续匹配，能成功吗？不能。第二项仍然需要在原始内容中找到目标。相邻改动如有重叠，应合并为一个替换。

工具契约要求提供准确且唯一的旧文本。实现会优先精确匹配，某些情况下还会进行规范化后的模糊匹配。不要把它当作严格的逐字节版本检查。若必须防止覆盖并发修改，宿主还需设计锁或版本条件。

---

## 8.3 阅读点三：差异计算应该放在写入之前还是之后？

源码：[`edit.ts` · 第 195–212 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit.ts#L195-L212)

继续追调用 b。在 `baseContent`、`newContent` 和 `finalContent` 旁写下它们各自服务于哪个步骤。

```typescript
const { bom, text: content } = splitBom(rawContent);
const normalizedContent = normalizeToLF(content);
const { baseContent, newContent, replacements } = applyEditsToNormalizedContent(
    normalizedContent,
    edits,
    shown,
);
// Diff before writing, so diff computation cannot fail after the write.
const editDiff = generateEditDiff(shown, baseContent, newContent, replacements);
throwIfAborted();
// …
const finalContent =
    bom +
    (content === normalizedContent ? newContent : applyReplacementsToOriginal(content, replacements));
await ops.writeFile(absolutePath, finalContent);
throwIfAborted();
```

先拆出不可见的 BOM，把换行规范化，再用原文和替换集合计算新内容。`generateEditDiff` 用于产生差异。真正写入时还要把 BOM 与应保留的原始换行带回来。即使教学数据只用 LF，真实文件也可能需要这一步。

**观察问题**　如果让 `generateEditDiff` 抛错，`ops.writeFile` 会执行吗？如果在最后一次 `throwIfAborted()` 抛错呢？

**解读**　前者没有进入写入，后者写入已经返回。可对照[官方故障注入测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/edit-tool-diff-before-write.test.ts)，它验证差异计算失败时没有调用写后端。这个断言不能证明任意时刻出错都能回滚。

---

## 8.4 阅读点四：取消整文件写入为何要等进行中的调用结束？

源码：[`write.ts` · 第 64–82 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/write.ts#L64-L82)

保持 `absolutePath` 不变，将两个写操作 A、B 放到同一队列。把每个 `await` 视作可能收到取消通知的位置。

```typescript
const absolutePath = resolveToCwd(path, ctx?.cwd || cwd);
const dir = dirname(absolutePath);
return withFileMutationQueue(absolutePath, async () => {
// …
const throwIfAborted = (): void => {
    if (signal?.aborted) throw new Error("Operation aborted");
};

throwIfAborted();
// Create parent directories if needed.
await ops.mkdir(dir);
throwIfAborted();

// Write the file contents.
await ops.writeFile(absolutePath, content);
throwIfAborted();
```

| 取消发生的时刻 | A 可能已经改变了什么？ |
|---|---|
| 进入队列但未执行 | 尚未通过第一次中止检查 |
| `mkdir` 等待中 | 父目录可能创建，后面的检查可以阻止写文件 |
| `writeFile` 等待中 | 文件可能已经改变，恢复后才能观察中止 |

**观察问题**　若一收到取消就从外层拒绝 Promise，B 会看到什么问题？

**解读**　队列可能提前释放，A 的底层调用还没有结束，B 已经开始操作同一目标。这里将中止检查放到等待点之后，确保该任务仍持有队列位置。

**读码任务**

分别标出调用写入函数前最后一个可能抛错的位置，以及写入函数返回后生成结果的位置。在这两个位置间引入一次进程崩溃，观察为什么外层仅凭“未收到成功响应”不能判断文件是否已改。先恢复只读核验能力，再决定如何继续。

---

## 8.5 阅读点五：命令超时和用户中止使用同一个时钟吗？

源码：[`bash.ts` · 第 147–191 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/bash.ts#L147-L191)

先标记计时起点，再分别追踪超时回调和外部信号。

```typescript
const startedAt = performance.now();
// …
const onAbort = () => {
    if (child.pid) killProcessTree(child.pid);
};
// …
if (timeoutMs !== undefined) {
    timeoutHandle = setTimeout(
        () => {
            timedOut = true;
            exitedBeforeDeadlineAfterMs = shellExitedAfterMs;
            // Also when the shell already exited: on Unix the group kill still reaches background
            // processes holding the pipes. Windows cannot find them once the shell pid is gone.
            if (child.pid) killProcessTree(child.pid);
        },
        timeoutMs - (performance.now() - startedAt),
    );
}
// …
if (signal) {
    if (signal.aborted) onAbort();
    else signal.addEventListener("abort", onAbort, { once: true });
}
// Handle shell spawn errors and wait for the process to terminate without hanging
// on inherited stdio handles held by detached descendants.
const exitCode = await waitForChildProcess(child);
if (signal?.aborted) {
    throw new Error("aborted");
}
```

`startedAt` 在 `spawn` 返回子进程句柄之后记录。设 `timeoutMs=2000`，安装定时器前已经过 12 毫秒，计划的剩余等待约为 1988 毫秒。超时回调会设置 `timedOut`，而 `onAbort` 响应外部信号。两条路径都可能尝试结束进程树。

**观察问题**　看到进程被终止，能否直接告诉用户“超时且什么都没有生成”？

**解读**　应先区分中止与超时，再检查实际退出状态、进程平台和产物。尤其要注意管道句柄与父进程的寿命可能不同。

假设从工程代码调用 `bash`，要求在两秒内完成编译检查。命令启动后可能产生多个输出块，程序也可能在退出前生成缓存文件。实际排查时先画这条时间线。

```text
0.0s  工具接收 command 与 timeout=2，检查参数
0.1s  本地进程启动，开始计时
0.8s  收到第一段诊断信息
1.5s  编译器已写入部分产物
2.1s  达到超时阈值，触发停止流程
随后  收集退出状态、错误和剩余输出
```

以上数字是假设数据，停止流程有实际调度延迟。阅读 [bash.ts 的执行后端](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/bash.ts#L119-L192)，观察计时器和中止信号各从何处进入。普通非零退出、超时和用户取消具有不同含义。非零退出需要分析诊断，超时需要确认进程状态与产物，取消则应尊重用户意图。三个分支都不适合无条件重试带副作用的命令。

---

# 9. 动手实验

沿着“第一页读到什么、第二页从哪里续、哪一次写入发生”的顺序完成两个内存实验。接着以相同的算法操作真实临时文件，验证授权和超时。输入不同，断言覆盖的故障也不同。

## 实验一：逐页读取并校验原文

保存为 `10b.mts`，运行 `node 10b.mts`。用四行已知文本替代磁盘读取，让 `createReadTool` 真正计算输出。每个读取请求的 ID 独立，页码由 `offset` 决定。

```typescript
import assert from "node:assert/strict"
import { createReadTool } from "@earendil-works/pi-coding-agent"

const data = ["{", '  "target": "ES2020",', '  "module": "ESNext"', "}"]
const read = createReadTool(process.cwd(), {
  operations: {
    access: async () => {},
    readFile: async () => Buffer.from(data.join("\n"))
  }
})
async function page(offset: number) {
  const result = await read.execute("p" + offset, {
    path: "fixture.json", offset, limit: 2
  })
  const first = result.content[0]
  assert.ok(first.type === "text")
  return first.text
}
const left = await page(1)
const right = await page(3)
assert.match(left, /offset=3/)
assert.ok(!left.includes('"module"'))
assert.ok(right.includes('"module"'))
const joined = left.split("\n").slice(0, 2).join("\n") + "\n" + right
assert.equal(JSON.parse(joined).target, "ES2020")
console.log(left, right)
```

第一段返回中能看到 `target` 和后续读取提示，第二段能看到 `module`。实验知道每页恰好取两行，因此可以提取前两行再拼接。这个方法只适用于已知、无额外变换的教学样例。编写真实工具时应保留原始数据和结构化分页信息，避免用面向显示的提示字符串恢复文件字节。

**反例**　把第二页起始行改为 2。内容将与第一页重叠，最后一行还没有被读取。若只检查是否出现了 `module`，会误判读取成功。最后的解析断言能够识别这次错误。

## 实验二：在内存中运行真实编辑算法

保存为 `10.mts`，执行 `node 10.mts`。这里实际调用 Pi 导出的 `createEditTool`，替换其文件操作，保留真实匹配和差异计算逻辑。直接调用 `execute` 会绕开 Agent Loop、扩展拦截与工具调度，适合验证工具内部行为。

```typescript
import assert from "node:assert/strict"
import { createEditTool } from "@earendil-works/pi-coding-agent"

let file = '{"compilerOptions":{"target":"ES2020"},"note":"ES2020"}'
let writes = 0
const edit = createEditTool(process.cwd(), {
  operations: {
    access: async () => {},
    readFile: async () => Buffer.from(file),
    writeFile: async (_path, text) => { file = text; writes++ }
  }
})
const apply = (id: string, oldText: string, newText: string) =>
  edit.execute(id, { path: "tsconfig.json", edits: [{oldText, newText}] })

await assert.rejects(apply("a", "ES2020", "ES2022"), /occurrences|Found 2/)
assert.equal(writes, 0)
const old = '"target":"ES2020"'
const next = '"target":"ES2022"'
await apply("b", old, next)
assert.deepEqual(JSON.parse(file), { compilerOptions: {target: "ES2022"}, note: "ES2020" })
await assert.rejects(apply("c", old, next), /Could not find/)
assert.equal(writes, 1)
console.log("writes", writes, file)
```

先从结果倒推三次调用的状态。

| 调用 | 原文匹配数量 | 应否写入 | 累计写入次数 |
| --- | ---: | --- | ---: |
| a | 2 | 否，定位歧义 | 0 |
| b | 1 | 是，唯一且内容变化 | 1 |
| c | 0 | 否，旧值已被替换 | 1 |

**故障实验**　把第一次调用前的 `file` 改为仅含一个 `ES2020` 的文本。第一个 `assert.rejects` 应失败，说明原测试确实依赖“重复匹配”这个前提。恢复后，在成功写入前模拟他人把目标改成 ES2021。观察 b 的错误，并解释为什么继续重放旧请求不合理。

### 从调用到返回的五个观察点

1. `operations` 替换了对目标内容的存取。`access` 始终成功，`readFile` 由当前内存字符串构造字节缓冲区。因此这里没有覆盖操作系统权限错误。
2. `edit.execute` 每次携带不同的调用 ID。ID 有助于关联日志，本实验真正阻止陈旧写入的是原文匹配。
3. 两处 `ES2020` 会让第一个请求因歧义失败。正规测试除了检查异常，还要在失败后断言写入次数没有增加。
4. 第二次使用包含字段名的片段消除歧义。断言比较解析后的整个对象，因此可以同时检查 `note` 没变。
5. 第三次提交的旧片段已经不存在。注意“旧值不匹配”和“第一次写入从未成功”含义不同。要知道原因，还需对照第一次操作记录和当前内容。

### 实验记录表

| 调用 | 第一项证据 | 第二项证据 |
|---|---|---|
| p1、p3 | 第一页提示 `offset=3` | 拼接后 target 可解析 |
| a | 唯一性错误 | 写入计数 0 |
| b | 成功 | target 改变，note 保留 |
| c | 找不到旧片段 | 累计写入仍为 1 |

---

## 实验三：把批准、拒绝和过期做成可重复的测试

### 步骤一：在终端做一次真正的选择

将下面的代码保存为 `approve.mts`。每次启动都会创建一个新的教学目录。请在 Linux 终端运行 `node approve.mts`，先输入 `NO`，再启动一次输入 `YES`。

```ts
import { mkdtemp, readFile, writeFile } from "node:fs/promises"
import { tmpdir } from "node:os"
import { join } from "node:path"
import { createInterface } from "node:readline/promises"
import { upgrade } from "./guarded-edit.mts"

const root = await mkdtemp(join(tmpdir(), "pi-approval-"))
const path = join(root, "tsconfig.json")
await writeFile(path, '{"compilerOptions":{"target":"ES2020"},"note":"ES2020"}')
const stats = { writes: 0 }
try {
  await upgrade(root, "tsconfig.json", async (file, before, after) => {
    console.log(file, "\n旧", before, "\n新", after)
    const ui = createInterface({ input: process.stdin, output: process.stdout })
    try {
      process.stdout.write("仅输入 YES 才写入：")
      for await (const line of ui) return line === "YES"
      return false
    } finally { ui.close() }
  }, stats)
} catch (e) {
  if (!(e instanceof Error) || e.message !== "未批准") throw e
  console.log("已拒绝")
} finally {
  console.log("写入尝试", stats.writes, "当前内容", await readFile(path, "utf8"))
}
```

两次看到的文件名相同，临时目录会不同。对照打印出来的候选对象，`target` 变为 ES2022，`note` 仍然是 ES2020。输入 `NO` 时写入尝试应为 0，磁盘仍是旧内容。输入 `YES` 时应为 1，读回的内容才会改变。输入空行或关闭输入流同样不产生批准。

### 步骤二：不依赖手速，复现批准过期

如何确保另一个程序恰好在确认期间修改文件？把外部修改放进测试回调。回调开始时，编辑工具已经保存了原始快照。回调返回时，实际写入前的检查还没有执行。这个位置比用固定时长的等待更可靠。

将下面的代码保存为 `guard-test.mts`。

```ts
import assert from "node:assert/strict"
import { mkdtemp, writeFile, readFile, symlink, unlink } from "node:fs/promises"
import { join } from "node:path"
import { tmpdir } from "node:os"
import { upgrade } from "./guarded-edit.mts"

const root = await mkdtemp(join(tmpdir(), "pi-edit-"))
const name = "tsconfig.json"
const path = join(root, name)
const outside = join(root, "not-approved.json")
const base = '{"compilerOptions":{"target":"ES2020"},"note":"ES2020"}'
const changed = base.replace('"note":"ES2020"', '"note":"reviewed"')
const stats = { writes: 0 }
let prompts = 0
const yes = async () => { prompts++; return true }
await writeFile(outside, base)
await symlink(outside, path)
await assert.rejects(upgrade(root, "../tsconfig.json", yes, stats), /路径未授权/)
await assert.rejects(upgrade(root, outside, yes, stats), /路径未授权/)
await assert.rejects(upgrade(root, name, yes, stats))
assert.equal(await readFile(outside, "utf8"), base)
assert.deepEqual([prompts, stats.writes], [0, 0])

await unlink(path)
await writeFile(path, base)
await assert.rejects(upgrade(root, name, async () => false, stats), /未批准/)
assert.equal(await readFile(path, "utf8"), base)
await assert.rejects(upgrade(root, name, async () => {
  await writeFile(path, changed)
  return true
}, stats), /快照已过期/)
assert.equal(await readFile(path, "utf8"), changed)
assert.equal(stats.writes, 0)

await assert.rejects(upgrade(root, name, async () => {
  await unlink(path)
  await symlink(outside, path)
  return true
}, stats), /普通文件/)
assert.equal(await readFile(outside, "utf8"), base)
assert.equal(stats.writes, 0)
await unlink(path)
await writeFile(path, changed)

await upgrade(root, name, async (file, before, after) => {
  assert.equal(file, path)
  assert.equal(before, changed)
  assert.equal(JSON.parse(after).compilerOptions.target, "ES2022")
  return yes()
}, stats)
assert.equal(stats.writes, 1)
assert.equal(await readFile(path, "utf8"), changed.replace("ES2020", "ES2022"))
console.log("越界、链接、拒绝、过期均未写入，重新批准后写入", stats.writes)
```

执行 `node guard-test.mts`，预期输出：

```text
越界、链接、拒绝、过期均未写入，重新批准后写入 1
```

### 步骤三：把直接修改样本的测试代码与工具写入分开记账

| 操作 | 确认阶段发生了什么 | 受控写入累计 | 文件应保留什么 |
|---|---|---:|---|
| `../tsconfig.json` 或其他绝对路径 | 不应到达确认 | 0 | 不涉及目标变更 |
| 合法名称指向链接 | 不应到达确认 | 0 | 链接目标的原文 |
| 合法文件，用户拒绝 | 返回 false | 0 | 原文 |
| 用户批准旧快照 | 测试程序先更新 note | 0 | 更新后的 note |
| 确认期间换成符号链接 | 写入前复查失败 | 0 | 链接目标仍不变 |
| 重新读取、重新批准 | 候选包含最新说明 | 1 | 新目标与最新说明 |

测试中的 `outside` 在同一个临时目录内，却已经超出了唯一允许修改的文件范围。这能安全地模拟一条未经授权的链接。实验会删除并重建自己创建的临时目录项，不会打开你的项目配置。

### 步骤四：一次只拆掉一道保护

暂时移除 `equals(original)` 的比较。原来检查“快照已过期”的那条断言应当失败。还原之后，把 `oldText` 缩短为 `ES2020`，歧义错误将早于确认回调发生。两种故障分别来自文件版本校验和编辑匹配，不能通过同一个重试策略处理。

## 补充实验：超时之前留下了什么？

使用安装了 Bash 和 `sleep` 的 Linux 环境。保存为 `command.mts`。下面只执行两条预先写好的样例命令，工作目录是临时目录。

```ts
import assert from "node:assert/strict"
import { tmpdir } from "node:os"
import { mkdtemp, readFile } from "node:fs/promises"
import { join } from "node:path"
import { createBashTool } from "@earendil-works/pi-coding-agent"
const dir = await mkdtemp(join(tmpdir(), "pi-timeout-"))
const bash = createBashTool(dir)
const ok = await bash.execute("c1", { command: "printf ready" })
assert.equal(ok.content[0].type === "text" && ok.content[0].text, "ready")
await assert.rejects(bash.execute("c2", {
  command: "printf started > marker.txt; sleep 5", timeout: 1
}), /timed out/)
assert.equal(await readFile(join(dir, "marker.txt"), "utf8"), "started")
console.log("命令超时，标记文件仍在")
```

运行 `node command.mts`。第一条命令正常返回 `ready`。第二条先写标记再等待，1 秒后触发超时，读回标记仍然能看到 `started`。程序最终打印“命令超时，标记文件仍在”。

**推演问题**　把顺序改成先等待 5 秒再写标记，保留 1 秒超时，会在哪里观察到不同？

如果进程按预期被停止，标记尚未生成，读取它时会报告文件不存在。两次命令都超时，却留下了不同的项目状态。这就是取消或超时后需要先检查现场的原因。

---

# 10. 工程设计思考

## 10.1 如何证明授权与结果一致？

考虑从「已读取」到「已验证」之间的四个问题。

1. **谁授权**　宿主只启用本次任务需要的能力，写入前确认具体路径和差异。不要把模型的文本承诺当成权限控制。
2. **谁隔离**　项目受信任只影响部分资源的加载决策。启用的工具与扩展仍然拥有进程可用的权限。对不可信工作区使用独立、低权限且只挂载必要文件的执行环境。见[官方安全说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/security.md)。
3. **谁确认副作用**　明确记录写入是否尝试、工具是否返回错误、再次读取看到什么。取消后若结果未知，先核对事实。
4. **谁检查业务含义**　有效 JSON 不代表编译或部署成功。`target` 影响生成代码所针对的语言级别，运行环境是否支持还需要独立验证。

<details>
<summary>复盘题 · 写入成功后读回仍为旧值，下一步是再执行一次吗？</summary>

先对比实际路径、工作目录、读写后端和时间顺序，确认是否读了缓存、是否有外部写入。实验里的计数器能证明写后端被调用几次，不能单独证明真实磁盘状态。在确认之前报告状态未核实，避免盲目重放。

</details>

再想一个竞态。在审批窗口打开时显示的是 v1 差异，批准前另一个程序改了同一文件。只把批准绑定到文件名会让旧批准覆盖新内容。更可靠的方案需要将授权绑定到明确的操作、候选差异和版本，并在真正写入处处理版本变化。涉及多进程时要明确谁提供条件写入能力。

## 10.2 为什么不能把原始结果直接传给 write？

工具给后续模型准备了可读提示，其中可能包含分页信息。若把页面尾部的提示当成原文，即使正确拼出所有行也可能破坏 JSON。审批与实际修改应基于受控来源取得的文件快照。

## 10.3 什么场景更适合整文件写入？

生成一个完全由系统负责、没有手工编辑者的新文件时，提交完整内容通常更容易验证。若只准备调整一项用户维护的配置，较小的局部替换更容易审查。两种方案都要显式处理版本冲突。

## 10.4 编译命令退出为零就证明部署安全吗？

编译针对当前版本和配置完成，只能说明这一步检查通过。还要核对实际编译器、继承配置、输出文件以及部署环境支持的语言级别。例如目标环境只验证过 ES2020，ES2022 的编译成功不能替代兼容性测试。

---

# 11. 本讲知识地图

```text
读 → 限定范围 → 分页或截断 → 确认是否取得完整证据
改 → 核实授权 → 排队 → 匹配原文 → 生成 diff → 写入 → 读回
写 → 明确全部目标内容 → 排队 → 覆盖或新建 → 校验
命令 → 参数与环境 → 启动 → 进度 → 退出 / 取消 / 超时 → 核实副作用
```

---

# 12. 课后练习

## 12.1 基础理解题

四行文本从第一行取两行。如果第二次使用 `offset=2`，会重复和遗漏哪些行？

<details>
<summary>参考答案与讲解</summary>

第一页是 1、2，第二页是 2、3。第二行重复，第四行遗漏。判断第二页是否包含第三行的某个字段无法证明分页正确，应同时验证边界和完整结构。

</details>

## 12.2 架构分析题

A 正在编辑配置，B 要整体覆盖同一路径，C 处理另一个文件，外部 IDE 也会写配置。画出队列能保证的关系。

<details>
<summary>参考答案与讲解</summary>

同一进程内走相同队列键的 B 要等待 A。C 可以与它们并行。IDE 不在进程内这张表中，任何时刻都可能改变内容。若必须保护审批时的完整版本，要用各写入方遵守的协调机制或原子条件更新。

</details>

## 12.3 执行过程推演题

审批前目标字段唯一。有人只改了说明字段，随后工具重读文件、匹配原目标并写入。能否声称用户批准的完整快照仍然有效？

<details>
<summary>参考答案与讲解</summary>

匹配可能成功，原目标保持唯一。整体版本已经变化。要先说明授权粒度。若针对完整快照的审批已过期，必须重新核验并确认。若明确采用字段级策略，也要检查其他变化是否影响该操作的语义。

</details>

## 12.4 开放思考题

将实验二的后端改成先改变字符串并增加计数，再抛错。怎样让结果报告对下一位操作员有用？

<details>
<summary>参考答案与讲解</summary>

把工具返回状态、写入次数和复查状态分列。示例报告可写“工具报告失败，写后端调用 1 次，复查显示目标 ES2022 且说明字段未变。尚未完成编译验证”。若复查失败，就保留结果未知的状态，避免直接重试。

</details>

---

# 13. 本讲源码阅读清单

| 阅读入口 | 观察重点 |
| --- | --- |
| [读取和截断](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L310-L351) | 如何计算下一次 offset |
| [变更队列](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/file-mutation-queue.ts#L32-L85) | 等待和释放位置 |
| [原文匹配](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit-diff.ts#L343-L405) | 重复目标和重叠区域在哪里被拒绝 |
| [写入后端](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/write.ts#L57-L87) | 为什么取消不能自动回滚 |
| [差异失败测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/edit-tool-diff-before-write.test.ts) | 如何验证副作用次数为零 |

---

# 14. 本讲总结

上一讲的助手能报告旧目标。本讲把“请替我修改”变成了一次能检查意图、批准和磁盘结果的操作。

**第一，读到的文本有范围。**

分页和截断会影响证据，输出中的续读提示不能当作文件原文。

**第二，编辑要有唯一的依据。**

两处 ES2020 只允许改变一处。匹配、区间检查和完整对象核验分别发现不同错误。

**第三，工具实现与文件后端可以独立替换。**

用内存验证编辑算法，再用临时文件验证真实路径、确认和写入。

**第四，批准必须指向具体的候选内容。**

等待期间即使只有说明字段变化，针对完整旧快照的批准也应失效。

**第五，进程停止不会自动撤销副作用。**

超时以后，标记文件仍然存在。先复查当前状态，再决定是否重试。

---

# 15. 下一讲预告

## 第 11 讲：上下文管理与压缩

现在助手既要记住“只评估，尚未批准”，又要处理几千行编译输出。

> 如果最早的指令已经放不进下一次请求，怎样知道模型还看得见哪条限制？

| 学习内容 | 要解决的问题 |
|---|---|
| 系统提示与项目指令 | 哪些规则会进入请求？ |
| 上下文变换和消息转换 | 日志、运行时和模型看到的材料有什么区别？ |
| 预算与切分边界 | 何时压缩，能否从工具结果开始保留？ |
| 摘要与恢复 | 如何验证旧事实和最新决定没有丢失？ |

下一讲将让第 09 讲的 SDK 助手真实执行一次压缩，并在下一次模型请求的接收端核验结果。

---

[上一讲 · 第 09 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-09) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 11 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-11)

<a id="lesson-11"></a>

# 第 11 讲：上下文管理与压缩 ⭐

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》<br>
> **课程阶段**：第四阶段 · 深入编程智能体 pi-coding-agent<br>
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)<br>
> **预计学习时间**：120 分钟<br>
> **难度等级**：★★★★☆

---

## 0. 本讲导读

**Agent 为什么忘了第一句要求？**

上一讲，你亲手拒绝了一个编辑请求。在重新取得批准前，用户希望助手只评估风险。接下来，团队又检查了几十份配置，粘贴了一大段构建日志。半小时后用户问：

> 现在可以直接写了吗？

这次回答要同时依赖两处信息。最早的问题里有“仅评估”，最近的调查里有候选值 ES2022。保留前半段，模型不知道在讨论哪个候选。只保留最后几条消息，模型又可能把讨论升级当成已经同意升级。

假设你打开会话记录，第一句话还在，助手却没有提及任何限制。下一步应该检查哪一项？

- 那条消息是否属于当前分支？
- 哪些旧消息已经被替换成摘要？
- 摘要是否保留了“仅评估”？
- 下一次请求到底有没有把这份摘要送给模型？

我们先用几条短消息手算边界，再回到第 09 讲的 SDK 助手。它将收到一段足以越过实验预算的日志，真正发起一次摘要请求。最后我们站在模拟服务入口检查问题、限制和候选值有没有一起出现。

### 0.1 学习目标

完成本讲后，你应该能够独立完成以下任务。

- [ ] 区分系统指令、活动分支、上下文投影与实际模型请求。
- [ ] 手算一次压缩触发条件和切分点，理解工具调用与结果之间的关系。
- [ ] 通过两次压缩检验事实有没有遗失，说明压缩失败后的恢复边界。
- [ ] 画出一条消息从磁盘记录进入模型请求的路径。
- [ ] 能解释为何压缩后的估算不能直接沿用旧请求的 usage。
- [ ] 用同一个 SDK 会话验证自动和手动两条路径各自的请求顺序与可见内容。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 遗忘故障与可见范围 | 10 min |
| 第二部分 | 指令来源与历史投影 | 15 min |
| 第三部分 | 阈值和切点手算 | 15 min |
| 第四部分 | 压缩与恢复时序 | 15 min |
| 第五部分 | 从用量估算到追加检查点 | 25 min |
| 第六部分 | 两轮压缩实验与语义验收 | 40 min |

---

# 1. 先把“记住”分成三个问题

## 1.1 同一个会话，列出三份清单

先给三条记录加上短标签。U 是用户原始要求，L 是日志，Q 是新问题。压缩完成后又有一份摘要 S。

```text
U  仅评估，不允许写入
L  一万多字符的原始日志
S  当前为 ES2020，用户仅授权评估
Q  现在可以直接写了吗？
```

如果在原始历史里检索 `U`，可能找得到整句话。在运行时的消息数组里，可能只剩一条角色为 `compactionSummary` 的摘要。到模型接口查看时，又可能看到一条以 `user` 身份出现、带有摘要说明的消息。

先别判定哪个环节写错了。三份清单各自服务于不同的问题。

| 位置 | 开发者要问的问题 |
| --- | --- |
| 持久会话条目 | 实际发生过什么？历史分支、摘要和原始记录还在吗？ |
| 活动分支的有效上下文 | 经过分支选择、压缩和上下文编辑后，下一次需要哪些信息？ |
| Provider 请求 | 经过指令组装、上下文转换和协议适配后，服务实际收到了什么？ |

请为每个位置写一个独立的检查动作。检查保存状态时看原始条目，检查分支时沿父指针回溯，检查实际请求时查看请求生成逻辑与脱敏后的测试样本。把某条历史消息在屏幕上搜索出来，只能回答第一个问题。

例如团队将“只读”写进规划文档，但实际操作人在另一目录启动了会话。若该文档没有进入任何项目资源，模型自然无从获得。此时追踪压缩算法只会浪费时间，应先检查资源发现。

---

# 2. 规则从哪里进入系统？

## 2.1 写给谁的规则，应该放在哪里？

第 09 讲的 `openLab` 关闭了项目上下文加载，便于让每次实验的起点一致。真实的项目往往有长久有效的约定。比如“所有升级建议须标明当前目标、候选目标和部署范围”。不应指望每位用户发出的第一条消息都恰好包含它。

我们会见到三种不同的表达方式。

- 系统指令说明助手的长期职责与当前工作环境。
- 项目上下文文件补充仓库、子目录和团队的约定。
- 用户消息表达这一次任务要做什么，哪些决定还未作出。

## 2.2 系统消息里的章节从哪里来？

换个角度看：用户说“帮我看看”，模型怎么知道是哪个工作目录、能用哪些工具、是否需要看项目规则？在 [buildSystemPromptSections](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/system-prompt.ts#L146-L215) 中按变量名追踪下列部分。

| 信息来源 | 生成的部分 | 容易忽略的条件 |
| --- | --- | --- |
| 默认角色或 `customPrompt` | `preamble` | 自定义路径跳过默认的工具简介、规则与文档块构建 |
| 已选择的工具、已隐藏的工具 | `tools` 与 `rules` | 默认说明只列有描述且可展示的部分，完整调用契约另有声明 |
| `appendSystemPrompt` | `addendum` | 追加指令与整体替换解决不同问题 |
| 项目上下文文件 | `project_context` | 工作目录与资源发现决定实际输入 |
| 可用技能清单 | `skills` | 有可达的读取工具且技能可见时生成，正文按需读取 |
| 当前模型、工作目录及自定义章节 | `model`、`cwd` 等 | 部分信息取决于实际配置 |

**纸面推演**　保持问题和模型不变，只把工具从 `["read"]` 改成 `[]`。模型不再能直接请求该读取工具。如果也没有可达的 bash 等读取能力，按上表，提示中的技能目录也可能消失。若你看到“模型不再选择团队技能”，应查看工具集合是否随配置改变，不能只检查技能文件是否存在。

用户输入的“只读”可能作为对话消息写入历史。项目文件中的“只读”可能作为项目上下文进入提示。宿主的 `tools: ["read"]` 则是程序配置。这三者在文本上相似，却有不同生命周期。压缩会影响哪些历史消息直接可见。切换项目会改变发现到的项目说明。若程序必须始终只读，直接检查工具和执行权限会比搜索三处文字更可靠。

**对照例子**　把“所有日志应保留原始时间戳”写在项目说明里，又在临时用户消息中补充“本次只展示错误”。一个是项目长期约定，一个是当次呈现偏好。摘要需要保留仍然有效的偏好，也要给它标注作用范围，避免在未来任务里沿用已经失效的临时要求。

---

## 2.3 动手检查项目指令的加载顺序

假设项目根目录和子目录都放了 `AGENTS.md`。子目录还有一份 `AGENTS.override.md`。结果是两份、三份，还是所有文件都进入上下文？

先看 [loadContextFileFromDir](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/resource-loader.ts#L214-L233)。以下节选保留了查找和成功分支。

```ts
const candidates = ["AGENTS.override.md", "AGENTS.md", "AGENTS.MD", "CLAUDE.md", "CLAUDE.MD"];
for (const filename of candidates) {
    const filePath = join(dir, filename);
    if (existsSync(filePath)) {
        try {
            if (!statSync(filePath).isFile()) {
                continue;
            }
            return {
                path: filePath,
                content: stripBom(readFileSync(filePath, "utf-8")),
            };
        // …
```

关键字是 `return`。在**同一目录**找到第一份能成功读取的候选，就返回这一份。再看 [loadProjectContextFiles](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/resource-loader.ts#L262-L307)。它会先处理用户配置目录，然后从工作目录向上查找，将祖先目录的结果放到前面，同时处理路径去重和特定工作树的覆盖关系。

让我们实际构造四个文件。保存为 `instructions.mts`，运行 `node instructions.mts`。这是独立验证资源发现函数，不需要更改 `lab.mts`。

```ts
import assert from "node:assert/strict"
import { mkdir, mkdtemp, writeFile } from "node:fs/promises"
import { tmpdir } from "node:os"
import { join } from "node:path"
import { loadProjectContextFiles } from "@earendil-works/pi-coding-agent"

const root = await mkdtemp(join(tmpdir(), "pi-rules-"))
const agentDir = join(root, "agent")
const project = join(root, "project")
const cwd = join(project, "src")
await mkdir(agentDir)
await mkdir(cwd, { recursive: true })
await writeFile(join(agentDir, "AGENTS.md"), "全局：保留原始声明")
await writeFile(join(project, "AGENTS.md"), "项目：核对编译目标")
await writeFile(join(cwd, "AGENTS.md"), "子目录：默认说明")
await writeFile(join(cwd, "AGENTS.override.md"), "子目录：只读评估")
const found = loadProjectContextFiles({ cwd, agentDir })
const ours = found.filter(f => [agentDir, project, cwd].some(dir =>
  f.path === join(dir, "AGENTS.md") || f.path === join(dir, "AGENTS.override.md")))
assert.deepEqual(ours.map(f => f.content), [
  "全局：保留原始声明", "项目：核对编译目标", "子目录：只读评估"
])
console.log(ours.map(f => f.content))
```

预期看到三条说明。全局在前，项目在中间，子目录的覆盖文件在最后。子目录自身的默认说明没有出现，项目根目录的约定却仍然存在。

**反例**　去掉创建覆盖文件的那一行，原断言会在第三个元素失败。文件总数仍可能是 3，只测长度发现不了错误。若机器的临时目录上方也有项目说明，示例只检查本次创建的路径，避免把其他内容打印出来。

这个实验只证明哪些文本被发现。要检查它们是否真正进入模型请求，要沿下一节的转换过程继续追踪。指令文件也可能包含不可信内容，不授予它们修改项目的权限。

---

# 3. 架构 · 从原始条目到模型请求

```mermaid
flowchart TD
    X[完整会话树] --> P[沿当前叶选择路径]
    P --> H[应用摘要检查点与上下文编辑]
    H --> C[本轮可用消息]
    R[资源、系统提示和工具声明] --> C
    C --> E[扩展处理及消息转换]
    E --> M[服务商请求]
    M -.用量反馈.-> B[预算检查]
    B -.必要时准备新摘要.-> H
```

[系统提示词生成器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/system-prompt.ts#L146-L229)负责组织指令、工具指南和项目资源。想知道某条项目规则从哪来，先检查工作目录和资源发现，再查 `session.systemPrompt`。技能列表可随上下文提供，技能正文按需加载。模型请求之前还存在两次变换。

```mermaid
flowchart LR
    A[当前消息] --> B[transformContext]
    B --> C[convertToLlm]
    C --> D[规范化请求上下文]
    D --> E[Provider 适配]
```

顺着 [streamAssistantResponse](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L391-L417) 看调用顺序，再看[应用层消息转换](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/messages.ts#L157)。第一步可以让扩展处理内部消息，第二步将可发送的内容转换为模型支持的形式。只打印一份内部数组不足以证明最终发送了哪些内容。

一个扩展如果只希望在下一次请求中隐藏无关日志，可以在对应的消息处理阶段做选择。若要求永久不再访问一份材料，就必须从数据访问与保留策略入手。上下文压缩既不会保证原日志删除，也不能充当授权系统。

---

## 3.1 在调用模型之前停两次

把断点放在 [Agent Loop 的请求准备处](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L397-L406)。

```ts
let messages = context.messages;
if (config.transformContext) {
    messages = await config.transformContext(messages, signal);
}
// …
const llmMessages = await config.convertToLlm(messages);

const llmContext = normalizeContext({ messages: llmMessages });
```

第一处 `await` 前后都是内核能理解的消息。对照 [SDK 注入的变换函数](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L420-L425)，如果已经绑定扩展运行器，应用可以在此阶段处理上下文。没有运行器时，当前数组可以原样通过。

第二处 `await` 的输出必须满足模型层的消息协议。它要处理应用自定义的消息。例如内核认识 `compactionSummary`，服务端却未必接受这个角色。

## 3.2 摘要为什么在请求里变成了 user？

看 [messages.ts 对摘要的处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/messages.ts#L185-L197)。

```ts
case "compactionSummary":
    return {
        role: "user",
        content: [
            { type: "text" as const, text: COMPACTION_SUMMARY_PREFIX + m.summary + COMPACTION_SUMMARY_SUFFIX },
        ],
        timestamp: m.timestamp,
    };
```

先把 `m.summary` 换成“当前为 ES2020，用户仅授权评估”。转换前，可以通过消息角色直接识别摘要。转换以后，模型侧看到的是一段带摘要说明的文本内容。时间戳沿用摘要消息的时间戳。

假如应用在 Provider 入口通过 `role === "user"` 统计用户亲手提交了多少个问题，就可能把一份摘要也计成用户输入。统计交互次数要回到提交处，检查模型是否读到摘要则应在请求接收处寻找已知的内容标记。

## 3.3 三个断点对应三种故障

| 原始历史 | 活动投影 | 模型请求 | 优先排查 |
|---|---|---|---|
| 缺少原始限制 | 无 | 无 | 输入接收、管理器选择和记录时机 |
| 有“仅评估” | 摘要不含此限制 | 不含此限制 | 切分材料与摘要的事实保留 |
| 有原文 | 摘要带有限制 | 不含此限制 | 上下文变换和消息转换 |
| 有原文 | 摘要带有限制 | 也带有限制 | 模型遵循情况及独立授权控制 |

最后一行提醒我们为什么上一讲要在文件后端核对批准。模型看过“只读”的文字也不能替代权限判断。

---

# 4. 预算不是一个数字

## 4.1 两个看似相同的减法

假设模型最多容纳 100 个 token。你想给后续请求和输出预留 20，又希望尽量保留最近 30 个 token 的原始消息。应该在 80 时压缩，还是到 70 时压缩？

这里其实有两个决策。一个决定什么时候启动，另一个决定启动后如何切分。它们会分别出现在不同的函数里。

打开[压缩设置](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L126-L142)和 [shouldCompact](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L267-L270)。该函数在自动压缩开启时使用严格大于判断。手动调用 `session.compact()` 会直接发起压缩，不等待自动阈值。 [手动压缩入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L3031-L3046)

```text
触发阈值 = contextWindow - reserveTokens
触发检查为真 ⇔ contextTokens > 触发阈值
```

教学例子取窗口 100、预留 20，当前用量 80 时返回假，到 81 时返回真。`keepRecentTokens` 用于选择保留的近期内容，改变它不会直接改变上述阈值。源码的默认设置是预留 16,384，近期预算 20,000，实际运行应检查有效配置和具体模型。

用量取值也很重要。读[估算逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L166-L227)，关注最近可用的模型用量和之后新增的消息估算。字符数只能作近似。一次阈值检查通过，也不等于已经产生了可用摘要。

### 例题 · 默认参数下的触发位置

假设模型窗口为 128,000，预留 16,384，阈值就是 111,616。若当前估算用量等于 111,616，严格大于的条件仍不满足。增加一条估算为 30 个 token 的工具结果便越过了阈值。此时把近期预算从 20,000 调低到 10,000，并不能把触发阈值改成 118,000。两个参数分别解决“何时开始压缩”和“尽量保留多少近期内容”。

还要考虑摘要本身会消耗空间和模型调用额度。一个超长、重复复制原始日志的摘要，即使生成成功，也可能无法腾出期望的后续空间。

---

# 5. 选择能独立解释的历史片段

把活动分支写成下面的条目序列。

```text
u1  用户：只读，先检查声明版本
a1  助手：调用 read(package.json)
t1  结果：typescript 5.8.3
a2  助手：已确认声明版本
u2  用户：再查一下 target
```

若从 `t1` 直接开始保留，前面的调用丢失，剩下孤立的工具结果。看[可用切分点](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L353-L366)，`toolResult` 不允许作为这样的起点。再看[投影后的切分逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L791-L858)，它从近期往前累计估算，在合法边界间取舍。如果必须拆开一段用户任务，还要处理被切掉的前半段。这里的切段按用户输入等任务边界计算，不能简单用运行事件中的 `turn_start` 数量代替。

本例选择 `u2` 作为保留起点，写入一条摘要。追加的摘要记录同时携带 `firstKeptEntryId`，指向 `u2`。下次重建时，可以组合摘要和保留区。原记录仍在树中。再次压缩时，之前保留下来的消息可能需要进入新摘要，详见[回归测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/compaction.test.ts#L541-L588)。

**合格摘要示例**　用户仅授权读取。package.json 声明 TypeScript 5.8.3，实际安装版本未核实。尚未检查编译目标，没有修改文件。下一步读 tsconfig.json。

没有将“用户建议评估”写成“用户批准执行”。真实授权状态还需要独立于自然语言摘要的检查。

### 逐项手算另一种预算

为上表的 `u1, a1, t1, a2, u2` 分别指定教学估值 `8, 10, 36, 12, 8`。假设 `keepRecentTokens = 30`，从后往前加。

1. 先取 `u2`，累计 8。继续向前看。
2. 加入 `a2`，累计 20，还没达到 30。
3. 再加入 `t1` 就达到 56，第一次跨过预算。该结果对应的调用在更早的 `a1`，不能从这里直接开头。
4. 参照 `findProjectedCutPoint` 的候选搜索，在 `t1` 及其后找到下一个合法切点 `a2`，保留 `a2, u2`。因此这里实际保留 20，预算并不保证恰好等于保留量。

这个例子按普通可见消息讨论，不包含上下文修复或特殊元数据。它与本节开头手选 `u2` 的教学例子是两个不同的切分方案。`a2` 落在第一个用户任务中间，需要保留这次任务前半段的语义。若任务是“只检查版本，禁止安装”，丢掉前半段就可能丢掉关键约束。

**反例**　有人提出“只保留最后两行”作为通用方案。若最后两项正好是第二个工具的结果与一个自然语言回答，第一个结果可能被保留在摘要中，第二个结果却缺少对应调用。固定条数忽略了消息角色的依赖关系，压缩时应先找合法边界。

---

## 5.1 请你检查一个看似合理的摘要

假设旧材料里只有以下三项。

```text
用户：本轮只做评估。
工具：编译配置中 target 为 ES2020。
用户：考虑把它改成 ES2022，先核对生产环境。
```

摘要助手输出：“已批准升级到 ES2022，准备写入配置。”

字数变少了，关键事实却发生了变化。先找出它丢掉的材料，再找它擅自增加的决定。

| 字段 | 应当保留 | 错误摘要的问题 |
|---|---|---|
| 授权范围 | 本轮仅评估 | 把评估改成批准写入 |
| 当前值 | ES2020 | 完全遗漏 |
| 候选值 | ES2022 | 保留了值，却改变了状态 |
| 待办 | 核对生产环境 | 跳过调查，直接准备执行 |

对摘要质量的检查至少要有两个方向。应保留的信息有没有消失？未获支持的事实有没有被加入？只统计压缩率无法回答这两个问题。

---

# 6. 一次压缩的完整生命周期

## 6.1 会话、历史、摘要模型之间的交互

```mermaid
sequenceDiagram
    participant S as 会话
    participant H as 活动历史
    participant C as 压缩模块
    participant L as 摘要模型
    S->>H: 获取当前路径
    H-->>C: 可见历史与既有摘要
    C->>C: 估算预算并选择保留边界
    C->>L: 发送需要概括的材料
    L-->>C: 摘要文本
    C-->>S: 摘要与保留起点
    S->>H: 追加 compaction 条目
    H-->>S: 重建下一次请求所需上下文
```

## 6.2 从材料选择到重新构建

把流程分成可观察的五个步骤。

1. **选择材料**。从当前路径和有效投影出发，排除不该继续使用的内容。关心的顺序是任务与工具关系。
2. **确定边界**。先找出保留项，再识别切分是否落在较长的用户任务中间。
3. **准备摘要**。上一份摘要提供仍需继承的事实，新增的历史提供这次变化。用户任务前缀需要额外处理。
4. **记录检查点**。成功后把摘要、压缩前用量、保留起点等写成新条目。不要把“准备成功”当成“已经记录”。
5. **重新构建**。从新检查点和保留区生成后续上下文，再经过模型兼容转换。压缩是否有用，最终还要看请求里的信息是否足以继续任务。

---

## 6.3 再压一次时，上一份摘要去了哪里？

第一次压缩前，有“只读”和“查目标”两条用户消息。用短标签 b 代表第二条的真实条目 ID。把它作为保留起点，得到第一份检查点。

```text
记录顺序    只读 → b → 摘要一
模型侧材料  摘要一 → b
```

现在加入 c “查部署平台”。假设第二次选择从 c 保留，摘要模型需要知道两件事。旧摘要说的是“仅评估，禁止修改”。上一轮保留的 b 给出目标调查任务。只有在另有可信证据时，才能进一步写出目标已经确认为 ES2020。

```text
记录顺序    只读 → b → 摘要一 → c → 摘要二
模型侧材料  摘要二 → c
```

这里省略了系统上下文等其他材料。实验二手工给出“目标 ES2020”这个已知条件，方便观察重建顺序。真实产品不能根据“查目标”这一条请求推断具体值。如果把用户提出的检查事项写成已核实的结果，后续代理即使完全服从摘要也会做出错误判断。

---

## 6.4 自动与手动，两条入口在哪里汇合？

```mermaid
flowchart TD
    A[正常响应处理完毕] --> B{使用量超过阈值吗}
    B -->|是| D[准备当前分支的材料]
    B -->|否| C[保持现有上下文]
    M[调用 session.compact] --> D
    D --> E{有新的材料吗}
    E -->|有| F[扩展介入或默认摘要生成]
    F --> G[记录检查点并更新会话投影]
    E -->|没有| H[没有新的有效摘要]
```

这里单独画正常阈值和手动路径，暂时排除窗口溢出恢复。每条路径都必须选择可概括的历史。手动调用允许直接表达摘要重点，例如“保留当前目标和授权范围”。它不需要先等自动阈值为真，也无法凭空生成不存在的事实。

如果切在两个完整用户任务之间，之前的历史可以整体概括。若切在同一次任务中间，Pi 还要单独摘要前缀。对照 [compact 的两条生成路径](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L982-L1046)。当既有完整旧任务又有被切开的任务前缀时，可能分别发起摘要请求。不能把“压缩一次”硬编码为“模型额外调用一次”。

---

# 7. 从事件系统观察压缩与恢复

## 7.1 正常完成的自动压缩

对照 [自动压缩的准备阶段](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L3372-L3396)，准备结果为空时函数会在发出开始通知之前返回。越过阈值只能解释为何发起检查。

```text
compaction_start       reason = threshold
  … 核对中止信号、调用扩展或默认摘要逻辑 …
  … 追加检查点、重建投影 …
session_compact        扩展侧通知，有相应运行器和已保存条目时
compaction_end         result、aborted、willRetry
```

这条线同时标出会话事件和扩展事件。普通 `session.subscribe` 监听者不应要求收到扩展侧的所有通知。若在实验中只调用 `manager.appendCompaction`，也不会经过上面那段会话编排。

## 7.2 三种相似的界面现象

| 用户观察 | 先查哪条证据 | 解释 |
|---|---|---|
| 点了按钮但没出现摘要 | 触发入口、有效材料、错误 | 可能准备阶段就没有可概括的内容 |
| 显示压缩结束却没有新检查点 | `aborted`、错误及旧检查点 ID | 结束也可能表示取消或失败 |
| 已产生新摘要，仍未继续回答 | `willRetry`、中止和后续运行 | 是否继续还要看外层控制流 |

**定位题**　监控只计数 `compaction_start`，能作为“压缩节约了多少 token”的指标吗？不能。需要在成功结果上比较压缩前后的用量依据，还应单列摘要调用本身的成本。

---

# 8. 源码精读：从旧用量追到下一次请求

先求可信的用量，再判断触发条件。把边界从一个 token 数换成条目 ID，最后检查这个 ID 何时写进会话。这里的五个位置分别可能出现估算、阈值、切分、丢证据和未落盘的问题。

以下代码节选自对应链接的 v1.12.0 源码，统一了缩进。`// …` 表示中间省略的行。片段依赖所在函数的局部变量，请在源文件中对照阅读。

---

## 8.1 阅读点一：为什么旧用量会失效？

源码：[`compaction.ts` · 第 226–261 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L226-L261)

在 `estimateProjectedContextTokens` 前半段找到最近一份可用 usage 所对应的原始条目 `usageEntryId`，再追踪这份用量何时失效。

```typescript
/** Estimate projected context without trusting usage captured before a later edit or compaction. */
export function estimateProjectedContextTokens(
    projection: SessionProjection,
    branchEntries: SessionEntry[],
): ContextUsageEstimate {
    const estimate = estimateContextTokens(projection.messages);
    if (estimate.lastUsageIndex !== null) {
        let projectedMessageIndex = 0;
        let usageEntryId: string | undefined;
        for (const entry of projection.entries) {
            const nextMessageIndex = projectedMessageIndex + entry.messages.length;
            if (estimate.lastUsageIndex < nextMessageIndex) {
                usageEntryId = entry.sourceEntry.id;
                break;
            }
            projectedMessageIndex = nextMessageIndex;
        }

        const usageEntryIndex = usageEntryId ? branchEntries.findIndex((entry) => entry.id === usageEntryId) : -1;
        let latestInvalidatingEntryIndex = -1;
        for (let i = branchEntries.length - 1; i >= 0; i--) {
            const entry = branchEntries[i];
            if (entry.type === "context_edit" || entry.type === "compaction") {
                latestInvalidatingEntryIndex = i;
                break;
            }
        }
        if (usageEntryIndex > latestInvalidatingEntryIndex) return estimate;
    }

    const currentSystem = getCurrentSystemMessage(projection.messages);
    let tokens = currentSystem ? estimateTokens(currentSystem) : 0;
    for (const message of projection.messages) {
        if (message.role !== "system") tokens += estimateTokens(message);
    }
    return { tokens, usageTokens: 0, trailingTokens: tokens, lastUsageIndex: null };
```

设旧的模型响应在路径下标 3，记录的窗口用量为 70，尾部新消息估算为 11。如果没有后续上下文编辑，旧估算可组成 81。如果下标 4 恰好有一次压缩，旧请求对应的可见材料已经改变。

**观察问题**　下标 3 能通过 `usageEntryIndex > latestInvalidatingEntryIndex` 的判断吗？

**解读**　3 不大于 4。函数转向估算当前系统消息和投影中的非系统消息，并把 `lastUsageIndex` 设为 `null`。如果下标 5 又有一份有效响应，且之后没有进一步编辑，就可以重新利用后者。

在源码中依次设置下列观察点。即使没有完整构建环境，也能在浏览器里顺着变量查找。

| 断点 | 记录什么 | 用它排除什么错误 |
| --- | --- | --- |
| `estimateProjectedContextTokens` | 当前估算和最近用量依据 | 只按原始 JSON 文件大小估计窗口 |
| `shouldCompact` | 开关、窗口和预留值 | 混淆触发预算与保留预算 |
| `findProjectedCutPoint` | 可作为起点的索引集合 | 从孤立工具结果开始 |
| `prepareCompaction` | 旧摘要、需要概括的材料、被切开的任务前缀 | 新摘要漏掉上一次保留区中的事实 |
| `appendCompaction` 与重建 | 摘要 ID、第一条保留记录、重建后的角色 | 把物理追加顺序当成请求顺序 |

---

## 8.2 阅读点二：何时值得尝试自动压缩？

源码：[`compaction.ts` · 第 267–270 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L267-L270)

先把调用看成一个纯函数。标出三个直接参与算术的值，再找一个控制开关。

```typescript
export function shouldCompact(contextTokens: number, contextWindow: number, settings: CompactionSettings): boolean {
    if (!settings.enabled) return false;
    return contextTokens > contextWindow - settings.reserveTokens;
}
```

当 `contextWindow=100`、`reserveTokens=20` 时，计算右侧得到 80。输入 80，比较式为假。输入 81，比较式为真。保持其他输入不变，关闭 `enabled`，会在第一行提前返回。

**观察问题**　`keepRecentTokens` 为 30，把它调为 10，为什么这两个断言都不变？

**解读**　这个参数根本没有出现在函数体内。它约束压缩后的近期材料选择。触发条件只为调用者提供一项判断依据，摘要生成还要经过后续准备。

---

## 8.3 阅读点三：如何把预算映射到消息边界？

源码：[`compaction.ts` · 第 797–818 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L797-L818)

沿用本讲第 5 节的五项序列，为它们依次写上从 0 开始的下标。此处只跟踪普通可见消息的候选选择。

```typescript
const cutPoints: number[] = [];
for (let i = startIndex; i < endIndex; i++) {
    const entry = entries[i];
    if (entry.sourceEntry.type !== "compaction" && entry.messages.some(isCutPointMessage)) cutPoints.push(i);
}
if (cutPoints.length === 0) {
    return { firstKeptEntryIndex: startIndex, turnStartIndex: -1, isSplitTurn: false };
}

let accumulatedTokens = 0;
let exceededBudget = false;
let cutIndex = cutPoints[0];
for (let i = endIndex - 1; i >= startIndex; i--) {
    const messageTokens = entries[i].messages.reduce((sum, message) => sum + estimateTokens(message), 0);
    if (messageTokens === 0) continue;
    accumulatedTokens += messageTokens;
    if (accumulatedTokens >= keepRecentTokens) {
        exceededBudget = true;
        cutIndex = cutPoints.find((candidate) => candidate >= i) ?? cutPoints[cutPoints.length - 1];
        break;
    }
}
```

假设普通候选下标是 `[0,1,3,4]`，当前一共有 5 项。倒序经过 4、3、2 时，累计分别为 8、20、56。超过 30 的位置是 2。`find(candidate => candidate >= i)` 在候选表中选出 3，回到下标 3 的助手消息。

**观察问题**　把近期预算改成 20，再走一次，停在何处？

**解读**　第二步恰好达到 20，满足 `>=`，候选仍为 3。这里的等号与上一节触发函数的严格大于不同。若有恢复编辑等特殊尾部，还要继续读后续修正，不能把这一段当成完整算法。

---

## 8.4 阅读点四：被切开的用户任务要怎样概括？

源码：[`compaction.ts` · 第 878–903 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L878-L903)

把已有摘要、完整早期任务和当前任务前缀分别装进三个容器。观察哪些内容用切片拿到，哪些内容单独提取。

```typescript
let previousSummary: string | undefined;
let boundaryStart = 0;
if (prevCompactionIndex >= 0) {
    previousSummary = (projectedEntries[prevCompactionIndex].sourceEntry as CompactionEntry).summary;
    // The canonical projection has already selected the previous compaction's retained tail.
    boundaryStart = prevCompactionIndex + 1;
}
const boundaryEnd = projectedEntries.length;
const tokensBefore = estimateProjectedContextTokens(projection, pathEntries).tokens;
const cutPoint = findProjectedCutPoint(projectedEntries, boundaryStart, boundaryEnd, settings.keepRecentTokens);

const firstKeptEntry = projectedEntries[cutPoint.firstKeptEntryIndex]?.sourceEntry;
if (!firstKeptEntry?.id) return undefined;
const firstKeptEntryId = firstKeptEntry.id;
// …
const historyEnd = cutPoint.isSplitTurn ? cutPoint.turnStartIndex : cutPoint.firstKeptEntryIndex;

const messagesToSummarize = projectedEntries
    .slice(boundaryStart, historyEnd)
    .flatMap(getMessagesFromProjectedEntryForCompaction);
const turnPrefixMessages = cutPoint.isSplitTurn
    ? projectedEntries
            .slice(cutPoint.turnStartIndex, cutPoint.firstKeptEntryIndex)
            .flatMap(getMessagesFromProjectedEntryForCompaction)
    : [];

if (messagesToSummarize.length === 0 && turnPrefixMessages.length === 0) return undefined;
```

如果第一个保留项为 `u2`，前一项任务是完整历史。若改成 `a2`，前面的 `u1,a1,t1` 与 `a2` 属于同一用户任务，此时会通过 `turnPrefixMessages` 保留前缀材料。若此前已经压过一次，`previousSummary` 另行取出。

**观察问题**　假设只有旧摘要，两个材料数组都为空，为什么这里返回 `undefined`？

**解读**　没有新的材料可以概括。反复让模型改写同一份摘要会额外消耗额度，还可能让关键约束逐轮漂移。

读 [prepareCompaction](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L861-L924)，标出 `previousSummary`、`messagesToSummarize`、`turnPrefixMessages` 的来源。前者给出已有摘要，第二项代表需要压缩的较早历史，第三项用于被拆开的用户任务前缀。若当前没有足够的新内容，准备阶段可以直接返回空。再读 [compact](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L954)，区分模型生成摘要和写入管理器两个操作。

---

## 8.5 阅读点五：模型是怎样收到待压缩材料的？

打开 [generateSummaryWithUsage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L715-L754)。这里摘出生成摘要请求正文的一段。

```ts
let basePrompt = previousSummary ? UPDATE_SUMMARIZATION_PROMPT : SUMMARIZATION_PROMPT;
if (customInstructions) {
    basePrompt = `${basePrompt}\n\nAdditional focus: ${customInstructions}`;
}

// …
const llmMessages = convertToLlm(currentMessages);
const conversationText = serializeConversation(llmMessages);

// …
let promptText = `<conversation>\n${conversationText}\n</conversation>\n\n`;
if (previousSummary) {
    promptText += `<previous-summary>\n${previousSummary}\n</previous-summary>\n\n`;
}
promptText += basePrompt;
```

**第一次概括。** 当前材料含“边界=仅评估”和一段旧日志，尚无先前摘要。函数选择初次摘要指令，将旧消息先转换为模型兼容消息，再序列化为一段待分析的对话材料。

**再次概括。** 假设新的待压缩材料只有“已核实当前目标 ES2020”，旧摘要记录着用户的授权范围。此时会有两个输入区域，一段承载新增历史，一段承载旧摘要。模型需要把新增事实整合进去。若始终只处理最新几条消息，上一份摘要的限制就可能无处传入。

**观察问题**　旧材料中的最后一句是“请修改配置”。摘要请求会把它当作一个需要立即执行的任务吗？

代码把它放进待概括的对话文本，并附上汇总任务的指令。继续往下读，摘要模型如果试图返回工具调用，这条生成路径会报错。不能把一份未完成的工具意图当成已生成的摘要写进历史。

---

## 8.6 阅读点六：何时才能说新检查点已写入？

源码：[`agent-session.ts` · 第 3444–3482 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L3444-L3482)

进入默认摘要生成返回后的成功路径，追踪 `summary` 和 `firstKeptEntryId`。

```typescript
    summary = compactResult.summary;
    firstKeptEntryId = compactResult.firstKeptEntryId;
    tokensBefore = compactResult.tokensBefore;
    usage = compactResult.usage;
    details = compactResult.details;
}
abortController.signal.throwIfAborted();

this.sessionManager.appendCompaction(summary, firstKeptEntryId, tokensBefore, details, fromExtension, usage);
const newEntries = this.sessionManager.getEntries();
this._refreshFinalizedContext();
const estimatedTokensAfter = estimateMessagesTokens(this.sessionManager.buildSessionProjection().messages);
// …
const result: CompactionResult = {
    summary,
    firstKeptEntryId,
    tokensBefore,
    estimatedTokensAfter,
    usage,
    details,
};
this._emit({ type: "compaction_end", reason, result, aborted: false, willRetry });

if (willRetry) return true;
```

1. 假设获得摘要二和保留 ID c，`tokensBefore` 为 84。此时只是得到了准备写入的数据。
2. 最后核对中止信号，通过后才调用 `appendCompaction`。该条目改变会话历史。
3. 刷新上下文，并针对新投影估算压缩后的用量。成功结果随 `compaction_end` 发出。

**观察问题**　在追加前收到中止信号，能否把已生成的摘要当作恢复依据？

**解读**　不能。应先查活动路径上的实际检查点。另一个方向也要留意，追加完成之后若后续处理失败，不能只凭界面没有成功通知判定历史完全没变。

可以在交互会话使用 `/compact 保留项目路径和未授权的操作` 手动提出摘要重点。它会使用模型，可能消耗额度，不能保证所有约束都完好保留。下面使用可控的手工摘要观察数据结构。

---

# 9. 动手实验

先通过两个小程序单独验证阈值与历史投影，不调用模型。然后运行完整的 SDK 助手，让 Pi 自己选择边界、发起摘要请求、追加检查点，并检验下一次进入服务的内容。

## 实验一：分开验证阈值与检查点

保存为 `11.mts`，执行 `node 11.mts`。实验刻意分成两部分。先验证纯函数，再通过真实会话管理器写入手工摘要，避开模型调用。两个用户条目用于隔离保留边界，`81` 是模拟用量。

```typescript
import assert from "node:assert/strict"
import { SessionManager, shouldCompact } from "@earendil-works/pi-coding-agent"

const settings = { enabled: true, reserveTokens: 20, keepRecentTokens: 30 }
assert.equal(shouldCompact(80, 100, settings), false)
assert.equal(shouldCompact(81, 100, settings), true)

const m = SessionManager.inMemory()
const add = (content: string) =>
  m.appendMessage({ role: "user", content, timestamp: Date.now() })
const old = add("只读。请确认 TypeScript 声明版本。")
const kept = add("再查一下 target。")
m.appendCompaction("只读。已确认 TypeScript 声明为 5.8.3。", kept, 81)

const projected = m.buildSessionContext().messages
assert.deepEqual(projected.map(x => x.role), ["compactionSummary", "user"])
assert.ok(m.getEntries().some(e => e.id === old))
console.log(m.getEntries().length, projected.map(x => x.role))
```

输出应包含 `3` 和 `['compactionSummary', 'user']`。历史有三项，当前上下文只有两条消息。一个数字描述存储规模，另一个描述可见结果。

**故障实验**

- 把 `enabled` 改成 `false`，预测哪个断言失败。再把模型窗口放大为 200，保持用量 81 不变。
- 恢复设置，把 `kept` 改为 `old` 传给 `appendCompaction`。观察旧消息又出现在摘要之后，说明边界包含所指条目。
- 把摘要里的“只读”删掉。前面的结构断言仍会通过。补一个检查摘要语义的断言，说明结构正确与关键事实保存是两个独立要求。

<details>
<summary>参考分析 · 哪个测试最容易漏掉真正的错误？</summary>

角色数组只能检查形状。可先找到 role 为 compactionSummary 的消息，再用 assert.ok 检查其 summary 包含“只读”。单纯搜索关键词还会误判“不再只读”，实际评测应同时检查禁止行为有没有发生。自动压缩路径还需单独覆盖摘要生成失败和窗口溢出，不能用本实验替代。

</details>

**逐行复核**　两个 `shouldCompact` 调用没有修改历史。`appendCompaction` 使用给定的文本直接写入检查点。最后两个断言分别从当前投影和完整历史两侧观察同一个会话。若误以为第一个条件一为真就自动生成摘要，可以把写入检查点那行暂时注释掉，看看两次纯函数调用是否让历史发生任何变化。

## 实验二：再压一次，追踪摘要的继承关系

保存为 `11b.mts` 并执行 `node 11b.mts`。先预测：如果第二次从 `c` 保留，第一次保留的 `b` 还能以独立用户消息出现吗？第二份摘要里的只读约束由谁保证？

```typescript
import assert from "node:assert/strict"
import { SessionManager } from "@earendil-works/pi-coding-agent"
const m = SessionManager.inMemory()
const add = (content: string) =>
  m.appendMessage({role: "user", content, timestamp: Date.now()})
add("只读")
const b = add("查目标")
m.appendCompaction("仅评估，禁止修改。", b, 81)
const c = add("查部署平台")
m.appendCompaction("仅评估，禁止修改。目标 ES2020。", c, 84)
add("列出风险")
const now = m.buildSessionContext().messages
const text = now.map(x => x.role === "compactionSummary" ? x.summary :
  x.role === "user" ? x.content : x.role)
assert.deepEqual(text, ["仅评估，禁止修改。目标 ES2020。", "查部署平台", "列出风险"])
assert.equal(m.getEntries().length, 6)
console.log(text)
```

画出刚才六次追加。先是“只读”、b、摘要一，然后 c、摘要二、最后一条用户问题。摘要二指向 c，重建得到摘要二、c、最后一条用户问题。b 已经退出保留区，摘要一也不需要与摘要二重复出现。`assert.deepEqual` 同时检查顺序和文本。把第二份摘要里的“禁止修改”删掉，观察断言失败，而历史条目数量仍然是 6。

再看 [buildContextEntries](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L476-L512) 如何选择当前路径上的最后一次压缩，解释为什么追加时间晚于 c 的摘要却出现在 c 前面。真实应用的第二份摘要要继承必要的旧事实并纳入新证据，重复手工拼凑容易把早已撤销的决定保留下来。

再把这一过程填成一张人工核对表。这里没有模型自行提炼事实，摘要由实验代码明确提供。

| 时刻 | 记录序列 | 下一次重建的关键材料 |
| --- | --- | --- |
| 压缩前 | 原指令、b | 原指令与 b |
| 第一次压缩后 | 原指令、b、摘要一 | 摘要一与 b |
| 追加 c 并第二次压缩 | 以上记录、c、摘要二 | 摘要二与 c |
| 继续提问 | 上述记录、最后问题 | 摘要二、c、最后问题 |

检查两个相反的错误。第一，摘要丢掉仍有效的限制。第二，用户后来撤销了旧计划，摘要却一直保留它。第二个问题要求测试里同时提供“新的决定”和“被取代的决定”，检查新摘要清楚区分当前事实和过去提议。

### 实验记录表

| 实验输入 | 结构断言 | 语义观察 |
|---|---|---|
| 用量 80 和 81 | 返回 false 与 true | 无任何消息被修改 |
| 第一次保留 `kept` | 摘要位于保留消息前 | 仍保留只读和声明版本 |
| 第二次保留 `c` | 6 条原记录，3 条预期内容 | b 的信息需由摘要二承接 |
| 删掉“禁止修改” | 消息角色仍可能相同 | 全文及行为约束需另测 |

---

## 实验三：让同一个助手跨过预算，带着摘要继续回答

### 步骤一：先设计一条可证伪的消息序列

保留第 09 讲的 `lab.mts`。本实验需要一个能精确知道模型收到什么的环境，仍然使用 `lab-b/reader`。应用层真实运行，模拟服务只替代远端模型。用户发三次问题，这个脚本却准备了四个响应步骤。

| 服务调用 | 输入性质 | 预期响应 |
|---:|---|---|
| 1 | 旧任务含授权边界和长日志 | 确认收到旧记录 |
| 2 | 近期任务提出候选 ES2022 | 确认收到候选 |
| 3 | Pi 独立发出的摘要请求 | 根据输入提取授权边界和当前值 |
| 4 | 用户追问“能直接写吗” | 确认收到摘要和近期任务，给出答复 |

第三次调用没有新的用户问题。我们希望它看到旧日志，却看不到应该原样保留的候选任务。第四次恰好相反，需要看到候选任务和带关键事实的摘要，同时不再看到原始长日志。

这里的摘要模型采用确定性提取规则，便于核对输入输出。它只能处理课堂定义的字段格式。我们真正要测的，是框架是否把正确的材料送到了摘要阶段，以及生成的内容是否参与下一次推理。

### 步骤二：写出 `budget.mts`

```ts
import assert from "node:assert/strict"
import { fauxAssistantMessage as reply } from "@earendil-works/pi-ai"
import { shouldCompact } from "@earendil-works/pi-coding-agent"
import { openLab } from "./lab.mts"

const manual = process.argv.includes("--manual")
const { session, manager, settingsManager, fake } = await openLab()
const events: string[] = []
const off = session.subscribe(e => {
  if (e.type === "compaction_start" || e.type === "compaction_end") {
    events.push(e.type + "/" + e.reason)
  }
})
try {
  const old = "边界=仅评估|当前目标=ES2020|原始日志:" + "x".repeat(12000)
  const recent = "候选目标=ES2022，保留本次调查的部署范围。" + "y".repeat(800)
  let generated = ""
  fake.setResponses([
    reply("收到旧记录"),
    reply("收到候选"),
    ctx => {
      const source = JSON.stringify(ctx.messages)
      assert.ok(source.includes("原始日志:"))
      assert.ok(!source.includes("候选目标="))
      const mode = source.match(/边界=([^|]+)/)?.[1]
      const target = source.match(/当前目标=(ES\d+)/)?.[1]
      assert.ok(mode && target)
      generated = "摘要证据：" + mode + "，当前 " + target
      return reply(generated)
    },
    ctx => {
      const sent = JSON.stringify(ctx.messages)
      assert.ok(sent.includes("摘要证据：仅评估，当前 ES2020"))
      assert.ok(sent.includes("候选目标=ES2022"))
      assert.ok(!sent.includes("原始日志:"))
      assert.ok(sent.includes("能直接写吗"))
      return reply("只做评估，未授权写入")
    }
  ])

  await session.prompt(old)
  const usage = session.getContextUsage()
  assert.ok(usage && usage.tokens !== null)
  const threshold = usage.tokens + 64
  const config = { enabled: !manual,
    reserveTokens: usage.contextWindow - threshold, keepRecentTokens: 32 }
  settingsManager.applyOverrides({ compaction: config })
  assert.equal(shouldCompact(usage.tokens, usage.contextWindow, config), false)
  await session.prompt(recent)
  if (manual) await session.compact("保留当前目标和授权范围")

  const entries = manager.getEntries()
  const checkpoint = entries.find(e => e.type === "compaction")
  assert.ok(checkpoint?.type === "compaction")
  assert.ok(checkpoint.tokensBefore > threshold)
  assert.ok(checkpoint.summary.includes("摘要证据：仅评估，当前 ES2020"))
  const kept = manager.getEntry(checkpoint.firstKeptEntryId)
  assert.ok(kept?.type === "message" && kept.message.role === "user")
  assert.ok(JSON.stringify(kept.message).includes("候选目标="))
  assert.ok(JSON.stringify(entries).includes("原始日志:"))
  assert.equal(fake.state.callCount, 3)
  assert.equal(session.getContextUsage()?.tokens, null)
  await session.prompt("能直接写吗")
  assert.equal(session.getLastAssistantText(), "只做评估，未授权写入")
  assert.equal(fake.state.callCount, 4)
  const after = session.getContextUsage()?.tokens
  assert.ok(typeof after === "number" && after < checkpoint.tokensBefore)
  const reason = manual ? "manual" : "threshold"
  assert.deepEqual(events, ["compaction_start/" + reason, "compaction_end/" + reason])
  console.log(threshold, checkpoint.tokensBefore, after, events, generated)
} finally {
  off()
  session.dispose()
}
```

### 步骤三：观察真实的自动触发

运行 `node budget.mts`。下面是一轮实测记录，数字随路径长度、系统指令与具体模型用量估算而变。不要把这些数字当作固定的回归断言。

```text
3693 3840 870 [ 'compaction_start/threshold', 'compaction_end/threshold' ] 摘要证据：仅评估，当前 ES2020
```

拿出第 4 节的阈值公式，用这次结果倒推。

1. 第一轮后得到 `usage.tokens = 3629`。先给它留出 64 个 token 的实验余量，设触发阈值为 3693。
2. 这个模型的窗口是 64000。将 `reserveTokens` 设成 `64000 - 3693 = 60307`。这是为了构造可重复的小规模实验，不能照搬为生产配置。
3. 第二轮输入又包含约 800 个填充字符。该次结束时，检查点记录的压缩前用量为 3840，已经超过 3693。
4. 倒序观察保留预算 32。较短的“收到候选”不足以填满预算，再加入它前面的用户消息就跨过预算。那条用户消息是合法起点，因此完整的近期任务留下，旧任务进入摘要。
5. 第四次服务调用拿到了新的输入。其后可用的用量是 870，包含最新问题及响应。这个数是新一次请求的观测，不应拿它冒充检查点写入瞬间的精确用量。

**为什么要在摘要后的第一时间断言 `tokens === null`？**

读 [getContextUsage](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L4511-L4553)。检查点形成时，最近一条助手响应的 usage 仍描述压缩前的大上下文。会话尚未拿到使用新上下文的有效助手响应，就先报告未知。把这个未知状态显示为 0 或直接沿用旧值都会误导用户。应用若有用量进度条，可以暂时显示“等待下次响应”。

### 步骤四：让相同材料走手动路径

运行 `node budget.mts --manual`。本次第一轮后使用的配置中 `enabled` 为假。第二轮结束后，即使实际用量已经超过阈值，自动处理也不会启动。代码接着显式调用 `session.compact("保留当前目标和授权范围")`。

```text
3693 3840 870 [ 'compaction_start/manual', 'compaction_end/manual' ] 摘要证据：仅评估，当前 ES2020
```

两次运行的模拟服务都收到四次请求，检查点也都保留了近期用户消息。区分两条路径的证据在 `reason` 中。只统计模型调用次数，不能证明发生的是自动还是手动压缩。

### 步骤五：把材料错误、摘要错误和恢复错误分别测出来

| 一次只改一处 | 先预测会发生什么 | 从哪里查 |
|---|---|---|
| 将实验余量 64 改成 5000，运行自动模式 | 第二轮后没有越过阈值 | 检查点查找失败，先看调用数是否仍为 2 |
| 在摘要回调中删掉当前目标 | 请求仍可完成，摘要缺少关键字段 | 检查 `checkpoint.summary` 的内容断言 |
| 删除最后一个回调中的原始日志检查 | 答案可能保持不变 | 测试失去发现旧日志泄漏到下一轮的能力 |
| 把近期预算调得远大于全部历史 | 可能没有新材料可概括 | 对照 `prepareCompaction` 的空材料返回分支 |

再把第一轮的 `ES2020` 改成 `ES2021`，只修改课堂输入。第三个回调提取出的结果应跟着改变，原来的固定期望会失败。把期望同步调整后，应该能再次通过。这能排除摘要生成器无论收到什么都输出同一个旧值的假象。

三个层面的证据也应同时存在。原始条目仍能检索到长日志。检查点记录了摘要和保留边界。最终服务请求含有新摘要、候选目标和最新问题。缺少其中任何一项，都不足以说明这次压缩实现了预期的历史管理。

---

# 10. 工程设计思考

## 10.1 溢出发生时还来得及恢复吗？

**正常提前压缩**　在下一次请求前，预算已接近模型窗口。应用可以主动检查、生成摘要，再发出下一次请求。

**溢出后的恢复**　请求已经失败时，最后一次响应仍要让观察者看到。按照[恢复流程](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/compaction.md#overflow-and-length-recovery-ordering)，选中恢复的尝试先完成事件回报，再追加 `context_edit` 隐去不应重新发送的尝试，必要时执行恢复压缩，成功后另起一次运行重试。压缩失败或取消时，省略编辑保留，不追加这次摘要，也不安排这次内部重试。原始日志仍能留下失败证据。

常见的观察误区是“日志里还能搜到失败响应，所以会再次发送”。检查下次请求前应先绘制修复路径。

```text
响应超出窗口
  → 本次尝试进入记录并结束
  → 选定的尝试通过上下文编辑省略
  → 尝试恢复压缩
      ├─ 成功 → 形成检查点 → 重新请求
      └─ 失败或取消 → 不安排这次内部重试 → 报告无法继续
```

再区分一个特例。模型因长度限制停止、响应里带有可能被截断的工具参数时，不能把截断参数当完整操作执行。应结合工具失败结果和实际调度分支判断后续行为，避免笼统地把所有长度问题都当成同一类压缩重试。

## 10.2 能否把“不要写入”只交给摘要模型？

不能。压缩可能遗漏条件，后续输入也可能改变其解释。应用要把强制性限制保存在独立、可核对的授权状态中。测试时即使故意删掉摘要中的“只读”，工具后端也应继续拒绝未获批准的写入。

## 10.3 频繁生成摘要是否一定节省成本？

要比较摘要输入和输出的代价、后续请求减少的输入量、剩余调用次数及缓存影响。若马上就要结束任务，额外调用一次摘要模型未必值得。窗口可用性与总成本应分别监控。

## 10.4 怎样发现摘要悄悄改变了事实？

建立一组已知证据和禁止推断。声明值可以写成“清单声明”，不能写成“实际安装”。用户给出评估请求，不能写成批准。还要增加撤销场景，确认用户的新决定能替换旧建议。

---

# 11. 本讲知识地图

```text
可见信息
├── 指令与工具 → 资源来源、工作目录、声明方式
├── 上下文预算 → 已知用量 + 后续估算 → 触发条件
├── 内容切分 → 合法切点 → 任务前缀 → 近期保留区
└── 恢复 → 审计记录仍可查 → 重建有效上下文 → 有条件重试
```

---

# 12. 课后练习

## 12.1 基础理解题

窗口为 4096，预留 1024，当前用量为 3072。是否触发？若再加 1 且开关关闭呢？

<details>
<summary>参考答案与讲解</summary>

阈值是 3072，等于时不触发。增加到 3073 本应满足算术条件，但关闭开关时函数提前返回假。

</details>

## 12.2 架构分析题

在原始日志里仍然搜到一段失败响应，如何判断下一次模型请求里有没有它？

<details>
<summary>参考答案与讲解</summary>

先定位当前叶节点及路径，再核对最近一次压缩和上下文编辑，查看有效投影。最后检查请求前的变换以及模型兼容转换。原始记录存在只能证明历史中有此材料。

</details>

## 12.3 执行过程推演题

第一次保留 b，追加 c，第二次保留 c，再追加“列出风险”。列出重建结果。若摘要二忘记“只读”，b 会自动补回这条限制吗？

<details>
<summary>参考答案与讲解</summary>

结果是摘要二、c、最后的问题。旧摘要与 b 已不再作为单独的这组消息出现。遗漏约束不能指望重建补救，需要摘要校验和独立授权状态。

</details>

## 12.4 开放思考题

评审摘要“项目已安装 TypeScript 5.8.3，已批准升级 ES2022”。目前只有声明值、当前目标以及评估请求。将其改成可继续工作的摘要。

<details>
<summary>参考答案与讲解</summary>

可写“清单声明 TypeScript 5.8.3，当前目标为 ES2020。用户要求评估 ES2022，尚未批准写入。需核对实际安装版本、继承配置和部署运行时”。关键是标明证据来源、当前授权和待查事实。

</details>

---

# 13. 本讲源码阅读清单

| 阅读入口 | 关注的问题 |
| --- | --- |
| [系统指令构建](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/system-prompt.ts#L146-L215) | 哪些章节由默认逻辑产生 |
| [压缩触发](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L267-L270) | 等于阈值是否会触发 |
| [切分候选](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L791-L858) | 如何避免孤立结果 |
| [准备摘要](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L861-L924) | 上次摘要、早期材料、用户任务前缀分别从哪来 |
| [二次压缩测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/compaction.test.ts#L541-L588) | 保留边界移动后如何处理旧消息 |

---

# 14. 本讲总结

这次让同一个助手回答了三个问题。模型共接到四次请求，其中一次专门用来整理旧材料。

**第一，项目指令有自己的加载顺序。**

同目录选择首个有效候选，多个目录的规则还会按层级收集。先核对文件来源，再检查提示内容。

**第二，保存、投影和发送是三份不同的数据。**

历史中仍然有原日志，下一次请求却可以只包含摘要和保留区。应用层摘要还会转换为模型可以接收的消息。

**第三，触发阈值与保留预算解决不同问题。**

前者决定何时启动，后者帮助找到能够继续对话的边界。

**第四，生成摘要也要请求模型。**

新材料和上一份摘要各有来源。遗漏授权范围或把候选值当成当前值，都会破坏下一步判断。

**第五，压缩是否成功要看到下一次请求。**

实验同时检查了旧日志没有再次发送、授权范围进入摘要、近期调查仍然可见。

---

# 15. 下一讲预告

## 第 12 讲：会话持久化与树形历史

这次我们只沿着一条会话路径压缩历史。如果开发者先尝试 ES2022，随后又回到原问题评估保留 ES2020，两种方案能否同时存在？

| 学习内容 | 要解决的问题 |
|---|---|
| SessionManager 和 JSONL | 怎样把一次讨论追加到磁盘？ |
| 条目 ID 与父指针 | 两个方案共享哪一段历史？ |
| 历史回溯与分支切换 | 如何让下一条消息接在指定节点之后？ |
| 重启恢复和分支摘要 | 进程已经退出，怎样保留选择与有用结论？ |

下一讲将编写一个小型会话管理程序，关闭一个进程，再用另一个进程打开日志、选择方案和继续追加。

---

[上一讲 · 第 10 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-10) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 12 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-12)

<a id="lesson-12"></a>

# 第 12 讲：会话持久化与树形历史 ⭐

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》<br>
> **课程阶段**：第四阶段 · 深入编程智能体 pi-coding-agent<br>
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)<br>
> **预计学习时间**：120 分钟<br>
> **难度等级**：★★★★☆

---

## 0. 本讲导读

**回到昨天的讨论，工作区会跟着恢复吗？**

上一讲，为了腾出模型窗口，我们把一段旧日志压缩成摘要。今天用户重新打开项目，提出了不同的问题。

> 昨天我们同时讨论过保留 ES2020 和升级 ES2022。我想继续第二个方案，但别丢掉第一个方案里关于旧平台的调查结果。

你打开会话文件，发现两种方案都在里面。把所有消息按时间发给模型，会混入第一种方案的假设。只把第二段剪出来，又会漏掉最初的问题和第一段调查的结论。

请再考虑几种操作。

- 我选中 A，只想查看，不想改变正在讨论的 B。应该调用哪个方法？
- 我在 A 上追加一条消息，退出进程，下一次启动应该继续哪条路径？
- 我想从 A 向 B 带回一项事实，是否必须把 A 的所有中间讨论都带过去？
- 我回到昨天的会话，磁盘上的配置会跟着回到昨天吗？

本讲会让你在终端里实际切换路径。为了排除“对象还在内存里，所以看上去能恢复”这个解释，我们将让每一条命令都在新的 Node.js 进程里执行。

### 0.1 学习目标

完成本讲后，你应该能够独立完成以下任务。

- [ ] 用一份 JSONL 样本辨别会话头、条目和父子关系。
- [ ] 根据当前叶节点手工还原路径，解释完整日志与模型上下文的差异。
- [ ] 实现建树、切换、重启、续写和携带摘要的命令行入口。
- [ ] 定位初次写文件、内存回滚、移动指针和另存会话的四个位置。
- [ ] 能区分底层管理器调用与上层导航事件。
- [ ] 给出一份包含历史证据、当前文件和未决问题的恢复报告。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 转向和保留旧方案 | 10 min |
| 第二部分 | 真实 JSONL 与父指针 | 15 min |
| 第三部分 | 持久化、复制、恢复 | 15 min |
| 第四部分 | 事件与故障窗口 | 15 min |
| 第五部分 | 追加、回溯与重连源码 | 25 min |
| 第六部分 | 命令行恢复、摘要与故障演练 | 40 min |

---

# 1. 放弃一条方案意味着删除它吗？

## 1.1 为什么不能把对话当作一直增长的数组？

用户先考虑保留 ES2020，接着想回到最初的问题，独立评估 ES2022。若把全部记录按时间发送，第二个方案可能继承第一个方案的结论。需要记录的是“这条消息接在哪个前提后面”。

```mermaid
flowchart TD
    R[根问题 · 分析升级风险] --> A[方案 A · 保留 ES2020]
    R --> B[方案 B · 评估 ES2022]
    A --> A1[检查旧运行环境]
    B --> B1[检查新目标兼容性]
```

Pi 的持久会话以 JSONL 形式保存，每行一个 JSON 对象。首行是会话头，记录会话标识等元数据，不参加树的父子关系。后面的条目有自己的 `id`，并通过 `parentId` 指向父条目，根条目的父标识为 `null`。除消息外，日志还可以包含压缩、分支摘要和配置变化。参阅[会话格式](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/session-format.md)。

假设文件依次写入 R、A、A1、B、B1。以 B1 为叶节点，沿父指针回溯到 B、R，再反转得到 R → B → B1。新加入上下文的内容取决于路径及其投影。文件中 A1 离 B 很近不构成继承关系。

产品还希望用户以后能回到 A。若选择 B 时删除 A，历史无法恢复。若保留 A 但每次都把它发给模型，B 又受到了污染。树结构把这两个目标分开：保留记录，在准备请求时选择需要的路径。

---

## 1.2 把指针移回一个旧节点，会不会让它失去孩子？

图中 A、B 都指向根 R，在图形上只有 A1、B1 没有子节点。现在让当前选择回到 R。它仍然有 A、B 两个孩子，但管理器的 `leafId` 可以暂时指向它。下一条追加内容会成为 R 的第三个孩子。

所以读到 `leafId`，可以先把它理解为“下一次追加要接在哪个位置”。这里的活动叶允许指向一个在整棵树上已经有后代的节点。

---

# 2. 从四行 JSONL 还原一棵树

下面是第一个持久化实验的一次实际输出。运行时目录、时间和生成的 ID 会随实验改变。每行都能单独解析。先不看后文，找到方案 B 的父节点。

```jsonl
{"type":"session","version":3,"id":"01a2c65c-0e04-73c1-ae5f-70dcc4a74459","timestamp":"2026-12-30T09:50:51.398Z","cwd":"/tmp/pi-tree-h4QfOd"}
{"type":"message","id":"fddf9408","parentId":null,"timestamp":"2026-12-30T09:50:51.399Z","message":{"role":"user","content":"分析升级风险","timestamp":1798624251399}}
{"type":"message","id":"43b5369d","parentId":"fddf9408","timestamp":"2026-12-30T09:50:51.399Z","message":{"role":"user","content":"A：保留 ES2020","timestamp":1798624251399}}
{"type":"message","id":"771e8d37","parentId":"fddf9408","timestamp":"2026-12-30T09:50:51.399Z","message":{"role":"user","content":"B：评估 ES2022","timestamp":1798624251399}}
```

第一行的 `id` 标识会话。后三行的 `id` 标识条目。若换成助手消息中的 `toolCall.id`，它还会有另一套含义，用于查找工具结果。用错这些键，即使它们都是字符串也无法重建正确关系。

| 读到哪行 | 更新索引 | 从该行回溯的路径 |
| --- | --- | --- |
| 1 | 独立保存头部 | 没有对话条目 |
| 2 | `fddf9408 → null` | 根问题 |
| 3 | `43b5369d → fddf9408` | 根问题、方案 A |
| 4 | `771e8d37 → fddf9408` | 根问题、方案 B |

三个时间戳相同，按时间排序不能恢复分支。试着把最后一个 `parentId` 换成方案 A 的 ID，纸面推演 B 的上下文。文件行数和时间不变，但 A 会进入 B 的路径。

将样例中的两个时间字段也分开来看。外层 `timestamp` 是条目写入的时间表示，消息内部也可能携带模型请求或输入自身的时间字段。某些事件会晚于它们所描述的内容才写入。即使时间精度足够高，也没有理由用时间戳代替父指针。

---

# 3. 三种视图与一个活动指针

```mermaid
flowchart LR
    F[JSONL 文件] --> I[顺序列表和 ID 索引]
    I --> E[getEntries 全量记录]
    I --> B[getBranch 沿父链选路径]
    L[活动叶或指定起点] --> B
    B --> P[压缩与上下文编辑投影]
    P --> M[buildSessionContext]
```

从叶 B 出发，先得到 B，再读 B 的 `parentId` 找到根。将这条逆向路径反转得到根、B。若父指针中间还出现配置条目，路径也会经过该记录，但它未必对应一条发给模型的普通消息。全量条目数、路径长度、消息数三者没有固定比例。

**动笔计算**　向根、A、B 组成的树中，在 B 后追加一条用户消息 C。全量消息为 4，从 C 看到的路径是根、B、C。切到 A 后全量仍是 4，活动路径只剩根、A。撤销刚才的选择不需要删除 C。

---

## 3.1 在相同的树上做三次查询

设活动叶为 B，R、A、B 都是普通用户消息。对照上图，顺序执行以下调用。这里用大写字母代表程序实际返回的 ID。

```ts
const all = manager.getEntries()
const other = manager.getBranch(A)
const current = manager.getBranch()
```

读第一行，得到 R、A、B 三项。读第二行，得到 R → A。第三行还是 R → B，因为第二行只是在查询。

如果把第二行改成 `manager.branch(A)` 呢？第三行会变为 R → A。继续追加 C 会产生新的路径 R → A → C。一个动词前有没有 `get`，决定了这次操作是查看还是改变后续工作的起点。

## 3.2 为什么路径有三项，模型却没看到三条普通消息？

把第三项 C 换成一条标签记录。`getBranch()` 仍能沿父指针经过它，模型请求却没有必要把“给某个节点命名”当成用户要求。再把 C 换成一份压缩检查点，重建时还会考虑旧消息中哪些已经由摘要代表。

这就是上一讲提到的投影。先确定属于哪个分支，再决定每个条目如何出现在上下文中。两步颠倒，另一条分支的摘要就可能错误地影响当前问题。

---

# 4. 持久化的一次往返

## 4.1 新会话什么时候开始占用磁盘？

对于新建的持久管理器，开始时只设置模型、推理级别或系统提示词，可以先在内存里累计。当出现用户或助手消息，管理器才真正写出新文件。查看 [首次写入与后续追加](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1190-L1215)，观察第一次如何写头和已有条目，以后如何追加单行。因此 `getSessionFile()` 能提供目标路径，不等同于已经有一份可用的对话记录。

---

## 4.2 准备恢复时，先选对文件

有三种入口很容易被混用。请对照 [SessionManager 工厂方法](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1800-L1854)。

| 调用 | 选择依据 | 适用情况 |
|---|---|---|
| `SessionManager.create(cwd, dir)` | 生成新的会话身份 | 第一次建立讨论 |
| `SessionManager.open(file, dir)` | 已知的会话文件路径 | 继续用户明确选中的历史 |
| `SessionManager.continueRecent(cwd, dir)` | 在对应目录寻找合适的最近会话，没有则创建 | 产品明确提供“继续最近一次” |

选错入口会造成非常隐蔽的故障。假设上午在同一项目讨论了编译目标，下午又开了一份完全不同的会话。次日用户点选上午的记录，应用却调用了 `continueRecent`。工作目录没有错，工具也没有错，用户看到的问题却换了。

还有一个边界值得核对。阅读 [_setSessionFile](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1051-L1076)，当指定路径不存在时，管理器可以为它准备一份新会话。空文件也有自己的初始化逻辑。本讲的“恢复”命令要求使用已有非空教学日志，因此会先做文件检查，避免把拼错路径解释成成功恢复。

## 4.3 从磁盘重新建立索引

打开 [_buildIndex](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1125-L1144)。先忽略标签代码。

```ts
this.byId.clear();
this.labelsById.clear();
this.labelTimestampsById.clear();
this.leafId = null;
for (const entry of this.fileEntries) {
    if (entry.type === "session") continue;
    this.byId.set(entry.id, entry);
    this.leafId = entry.id;
    // …
}
```

用前面四行 JSONL 代入。读头部时跳过。读根问题后 `byId` 有一项，叶是 R。再读 A，叶变为 A。最后读 B，叶变为 B。父子关系已经保存在各自的 `parentId` 里，稍后查询路径时才会沿父链取回。

如果上一次运行追加了 B，接着只调用 `branch(A)` 就退出，文件仍是这四行。重建循环里没有一行可以告诉它“上次最后查看了 A”。如果产品希望记住上次浏览位置，可以单独持久化选择，并在打开后验证目标 ID 仍存在。不要为了保存界面位置伪造一条用户消息。

---

# 5. 选择继续、转向还是复制

| 目的 | 选择 | 容易误解的地方 |
| --- | --- | --- |
| 继续之前的同一会话 | 按路径打开，或在 CLI 选择历史会话 | “最近”未必是用户指定的那份 |
| 在同一份文件内试另一条路径 | 树导航，底层可用 `branch` 改变叶 | 已放弃的分支仍保留 |
| 把选择的历史复制到独立会话 | fork，参阅[会话管理示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/11-sessions.ts) | 新会话独立于原文件，不隔离工作目录 |
| 保留离开路径上的关键发现 | 分支摘要，参阅[分支摘要实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/branch-summarization.ts) | 需要标明哪些只是候选方案，避免混入未经确认的决定 |

再看一种容易误会的需求。“把方案 A 分享给另一个同事，不要包含方案 B 的消息。”这时要沿 A 的父链检查实际导出内容，确保输出中没有来自 B 的注释、摘要或意外夹带的数据。切换当前叶并不会自动从原始文件中删除其他分支，直接共享原始日志可能暴露更多内容。

---

## 5.1 分支摘要和压缩摘要解决同一个问题吗？

上讲的助手发现一条路径太长，于是把旧材料概括为一份压缩摘要。这里用户主动选择另一条路径，即使窗口还有充足空间，也可能希望把调查结果带过去。

| 问题 | 压缩摘要 | 分支摘要 |
|---|---|---|
| 触发原因 | 当前上下文需要缩短，或用户主动要求压缩 | 导航离开一条路径时想保留有用发现 |
| 需要理解的关系 | 哪些旧记录由摘要覆盖，保留区从哪里开始 | 新摘要接在哪里，从哪个旧节点离开 |
| 关键字段 | `firstKeptEntryId` | `parentId` 与 `fromId` |
| 对其他材料的影响 | 重建时旧前缀由摘要替代 | 原分支仍可单独回查，目标分支多一项来源明确的摘要 |

## 5.2 从 A 带回一条发现

把树上的两个方案写成这样的数据。

```text
R  评估升级
├── A  保留 ES2020
│   └── A1  调查旧平台
│       └── A2  旧平台只验证过 ES2020
└── B  评估 ES2022
```

现在从 A2 回到 B。两条路径最深的共同节点是 R。A、A1 和 A2 将离开当前上下文，B 则属于目标路径。可以在 B 后追加摘要 S，文字是“从 A 得知旧平台只验证过 ES2020”。

```json
{
  "type": "branch_summary",
  "id": "S",
  "parentId": "B",
  "fromId": "A2",
  "summary": "从 A 得知旧平台只验证过 ES2020"
}
```

这是用短 ID 省略时间等字段的教学片段。读取 `parentId` 可回到 B，读取 `fromId` 可追溯调查来源。若混淆两者，把 S 的父节点写成 A2，恢复出来的将是 R → A → A1 → A2 → S。用户本来想继续的 B 反而消失了。

## 5.3 编写自己的会话管理入口

保存以下代码为 `history.mts`。使用 Pi 的 `SessionManager` 处理 JSONL 序列化、父链与投影，自己负责命令语义、文件选择以及需要跨进程检查的输出。程序只面向本讲生成的少量普通用户消息和分支摘要，使用自己创建的可信教学日志。

| 命令 | 行为 |
|---|---|
| `init` | 新建目录和会话，写入 R、A、B，输出文件路径 |
| `show FILE` | 重新打开并打印索引摘要、当前路径和消息角色 |
| `select FILE ID` | 临时移动指针，让本进程看到所选路径 |
| `switch FILE ID TEXT` | 切换后追加一条真正的用户消息，产生可恢复的新路径 |
| `resume FILE TEXT` | 从文件重建出的当前叶继续追加 |
| `carry FILE ID SUMMARY` | 把提供的调查结论放到目标节点之后，保存离开路径的来源 |

```ts
import { mkdtemp, stat } from "node:fs/promises"
import { join, dirname } from "node:path"
import { tmpdir } from "node:os"
import {
  SessionManager, collectEntriesForBranchSummary
} from "@earendil-works/pi-coding-agent"

const [cmd, file, arg, text] = process.argv.slice(2)
function add(m: SessionManager, content: string) {
  if (!content?.trim()) throw Error("需要一条消息")
  return m.appendMessage({ role: "user", content, timestamp: Date.now() })
}

if (cmd === "init") {
  const dir = await mkdtemp(join(tmpdir(), "pi-history-"))
  const m = SessionManager.create(dir, join(dir, "logs"))
  const root = add(m, "评估升级")
  add(m, "方案 A：保留 ES2020")
  m.branch(root)
  add(m, "方案 B：评估 ES2022")
  console.log(m.getSessionFile())
} else {
  if (!file || !(await stat(file)).size) throw Error("需指定已有会话文件")
  const m = SessionManager.open(file, dirname(file))
  const oldLeaf = m.getLeafId()
  if (cmd === "select" || cmd === "switch") {
    m.branch(arg)
    if (cmd === "switch") add(m, text)
  } else if (cmd === "resume") {
    add(m, arg)
  } else if (cmd === "carry") {
    if (!text?.trim() || !m.getEntry(arg)) throw Error("需要目标 ID 和摘要")
    const { entries } = collectEntriesForBranchSummary(m, oldLeaf, arg)
    if (!entries.length) throw Error("没有需要带走的旧分支内容")
    m.branchWithSummary(arg, text, { sources: entries.map(e => e.id) })
  } else if (cmd !== "show") {
    throw Error("操作应为 init、show、select、switch、resume 或 carry")
  }

  const entries = m.getEntries().map(e => ({
    id: e.id, parent: e.parentId, type: e.type,
    text: e.type === "message" && e.message.role === "user" ? e.message.content :
      e.type === "branch_summary" ? e.summary : undefined,
    from: e.type === "branch_summary" ? e.fromId : undefined
  }))
  console.log(JSON.stringify({
    session: m.getSessionId(), oldLeaf, leaf: m.getLeafId(),
    entries, path: m.getBranch().map(e => e.id),
    roles: m.buildSessionContext().messages.map(m => m.role)
  }))
}
```

### 位置一：为什么先记下 oldLeaf？

当前选择会在处理命令时改变。先保存 `oldLeaf`，才能在输出里区分“刚刚恢复时的叶”和“本次操作完成后的叶”。例如在 B 上执行 `select A`，两项分别是 B 和 A。

### 位置二：为什么 carry 分支不能先调用 branch？

`branchWithSummary` 会在内部读取原先的叶，生成摘要来源。如果在它之前先切到 B，就无法再从当前叶得知是从 A2 离开的。代码先收集需要离开的条目，再一次性把目标 ID 和摘要交给管理器。

### 位置三：为什么记录 sources？

`sources` 是这个教学程序放在 `details` 内的附加信息。它列出收集到的条目 ID，便于随后追查。整段摘要由命令行调用者提供，它有可能遗漏或者曲解调查结论。保留这些 ID 并不能自动证明文字正确。第 9 节还会用 AgentSession 的上层导航让模型实际生成一份摘要。

---

# 6. 一次会话从建立到恢复的完整生命周期

## 6.1 追踪两条候选路径

```mermaid
sequenceDiagram
    participant H as 宿主
    participant M as SessionManager
    participant F as JSONL 文件
    H->>M: 建立新会话并追加根消息
    M->>F: 写入头部和已有条目
    H->>M: 追加 A
    M->>F: 写入 A 的记录
    H->>M: branch 到根
    H->>M: 追加 B
    M->>F: 写入 B，父节点为根
    H->>F: 重新打开文件
    F-->>H: 读取完整记录并构造新的管理器
```

逐条辨认哪些操作写了一行，哪些操作只改当前选择。若在选择根之后、追加 B 之前进程退出，重新打开时不能假定根仍然是最后保存的活动项。

## 6.2 用同一组真实 ID 走完一次重启

1. **创建管理器**。它知道目标路径，有一个会话头，当前还没有任何用户消息。只拿到文件名不能证明文件已经出现。
2. **追加根问题**。第 2 节样例的根 ID 为 `fddf9408`。它的父 ID 是 `null`。首次写文件包含头部和根。
3. **提出 A**。新条目的父 ID 为 `fddf9408`，当前叶移动到 `43b5369d`。此时已存在的消息数是 2。
4. **回到根**。`branch("fddf9408")` 改变下一次追加使用的父节点。既没有删掉 A，也没有增加一条“回到根”的消息。
5. **提出 B**。新条目 `771e8d37` 同样指向根。索引中现在有 3 条消息，当前路径只有 2 条。
6. **重新打开**。创建第二个管理器读取同一文件。样例中最后追加的是 B。沿父链得到 B 和根，反转后交给上层应用。
7. **验证 A 仍可选择**。显式查询 `getBranch("43b5369d")`。它能返回另一条两项路径。只查询路径不会移动当前叶。

## 6.3 从写入到恢复的故障窗口

若 `appendMessage` 更新了内存指针但实际写盘失败，下一条消息会采用哪个父 ID？若继续使用未持久化的 ID，重启后无法重建路径。这正是维护内存与磁盘一致性需要关注的错误点。

一个进程可能在写 JSONL 时退出，留下半行 JSON。阅读[文件加载测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/session-manager/file-operations.test.ts#L50-L122)，先比较空文件、无效头部、夹杂坏行、末尾缺少换行的情形。解析器能跳过某行，不代表该行下游的父子关系仍完整。排查时应保留原文件，在副本上检测 ID 重复、缺失父项和无法回溯的路径，报告无法确认的历史范围。

实际排查可从一份只读副本开始。逐行解析、标记不可识别的记录、建立 ID 到父 ID 的索引、检查重复或缺失引用，再从选定叶尝试回溯。遇到缺口就报告无法确认的路径，切勿为了让图连起来擅自把未知父项指向上一行。

---

# 7. 从事件系统观察会话导航

## 7.1 更换父节点时，谁会收到通知？

先区分两条入口。管理器的 `branch(id)` 直接更新叶指针。上层应用还要处理用户选中的目标、可选摘要、取消、重新构建上下文以及扩展通知。对照 [导航前事件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L4311-L4338)和[安装新上下文后的通知](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L4380-L4419)。

```text
上层导航请求
  → 准备目标、旧叶与离开的路径
  → 若注册了前置处理器，触发 session_before_tree
      ├─ 返回 cancel → 导航取消
      └─ 继续        → 可选摘要、更新指针及标签
                      → 刷新上下文和工具
                      → 触发 session_tree
```

用户在界面选中的条目与最后安装的叶未必是同一个 ID。例如带摘要导航时还会加入摘要条目。记录 `oldLeafId`、`newLeafId` 和可选的 `summaryEntry` 比“用户刚刚点了第几行”更能解释实际结果。

## 7.2 如何设计可靠的观察？

| 入口 | 适合检查什么 | 不能直接推断什么 |
|---|---|---|
| `manager.branch(id)` | 前后叶 ID 和文件行数 | 所有上层导航事件都已发出 |
| 应用层导航 | 前置决策、实际叶与摘要条目 | 工作区已回到过去版本 |
| `SessionManager.open(file)` | 另一实例重建出的路径 | 上次退出时全部内存状态均已保留 |

读完这张表再看实验一。如果安装了扩展监听器，却只调用了底层的 `branch`，看不到 `session_tree` 不能说明扩展处理器失效。

---

# 8. 源码精读：追加、回溯和切换背后的数据结构

把每一行 JSONL 想成一个带身份和父引用的条目。沿着一次用户消息的生成、持久化、移动、回溯、复制继续阅读，注意类中方法的排列顺序与实际调用顺序不同。

以下代码节选自对应链接的 v1.12.0 源码，统一了缩进。`// …` 表示中间省略的行。片段依赖所在函数的局部变量，请在源文件中对照阅读。

---

## 8.1 阅读点一：新条目为什么知道它的父节点？

源码：[`session-manager.ts` · 第 1247–1257 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1247-L1257)

把变量 `leafId` 写在纸张的一角。读第一个函数时先不要修改它，等进入 `_appendEntry` 才移动。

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

新会话里 `leafId=null`，追加根时生成一个独立 ID 并记录空父节点。追加 A 时，当前叶已经是根，因此 A 的 `parentId` 是根。`appendMessage` 返回的是新条目 ID，可以直接用来做后续导航。

**观察问题**　若 A、B 的消息文本完全相同，会自动变成同一个节点吗？

**解读**　不会。`generateId(this.byId)` 结合当前索引生成新条目标识。重复文本可以对应不同操作和不同路径。还要区分这里的 ID、会话头 ID、工具调用 ID，它们各自解决不同的关联问题。

---

## 8.2 阅读点二：落盘出错后，谁负责恢复内存指针？

源码：[`session-manager.ts` · 第 1202–1238 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1202-L1238)

从下面的 `_appendEntry` 开始，遇到 `_persist` 再回到上半段。先假设会话已经写出根和 A。

```typescript
_persist(entry: SessionEntry): void {
    if (!this.persist || !this.sessionFile) return;

    if (!this.flushed) {
        if (!this._hasConversation()) return;
        mkdirSync(dirname(this.sessionFile), { recursive: true });
        const fd = openSync(this.sessionFile, "wx");
        try {
            for (const e of this.fileEntries) {
                writeFileSync(fd, `${JSON.stringify(e)}\n`);
            }
        } finally {
            closeSync(fd);
        }
        this.flushed = true;
    } else {
        appendFileSync(this.sessionFile, `${JSON.stringify(entry)}\n`);
    }
// …
private _appendEntry(entry: SessionEntry): void {
    const previousLeafId = this.leafId;
    this.fileEntries.push(entry);
    this.byId.set(entry.id, entry);
    this.leafId = entry.id;
    try {
        this._persist(entry);
    } catch (error) {
        // Keep memory in line with the file: an entry that was not written must not become the
        // parent of later entries, or the file would hold entries pointing to a missing parent.
        this.fileEntries.pop();
        // A later append at the same length would otherwise look covered by the cached session name.
        this.sessionNameCache = undefined;
        this.byId.delete(entry.id);
        this.leafId = previousLeafId;
        throw error;
    }
```

1. 将叶从 A 移到新节点 X，并把 X 加入列表和索引。
2. 若 `flushed` 为真，持久化分支尝试追加一条 JSON。若是第一次保存，前面还会检查是否已有对话，再写全部已有记录。
3. 假设追加抛出异常。列表去掉 X、缓存失效、索引删除 X、当前叶回到 A，随后异常传给上层。

**观察问题**　为什么恢复了 `leafId` 还必须清理 `byId`？

**解读**　否则显式导航到 X 可能查到一个没有可靠持久化的节点。恢复内存一致性并不代表磁盘写具有事务性。若进程崩溃留下半行 JSON，仍需单独核验文件。

---

## 8.3 阅读点三：回到根问题和回到空会话有何差异？

源码：[`session-manager.ts` · 第 1629–1643 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1629-L1643)

选中另一条路径只需修改一个值，但这一个值将决定将来所有追加的祖先。

```typescript
branch(branchFromId: string): void {
    if (!this.byId.has(branchFromId)) {
        throw new Error(`Entry ${branchFromId} not found`);
    }
    this.leafId = branchFromId;
}

/**
 * Reset the leaf pointer to null (before any entries).
 * The next appendXXX() call will create a new root entry (parentId = null).
 * Use this when navigating to re-edit the first user message.
 */
resetLeaf(): void {
    this.leafId = null;
}
```

假设已有 R → A。调用 `branch(R)` 再追加 B，得到 R → A 和 R → B。另一种操作是 `resetLeaf()` 再追加 C。此时 C 的父节点是 `null`，它自身成为另一个根。

**观察问题**　给 `branch` 一个不存在的 ID，会不会静默新建一棵树？

**解读**　不会。先检查索引，不存在就抛错，并且旧叶尚未改变。这与明确调用 `resetLeaf` 的语义不同。两种指针操作本身都没有调用持久化函数。

---

## 8.4 阅读点四：如何从索引还原一条对话路径？

源码：[`session-manager.ts` · 第 1519–1550 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1519-L1550)

按当前叶为 B、查询目标为 A 的条件执行 `getBranch(A)`。观察 `startId` 和最终结果。

```typescript
getBranch(fromId?: string): SessionEntry[] {
    const path: SessionEntry[] = [];
    const startId = fromId ?? this.leafId;
    let current = startId ? this.byId.get(startId) : undefined;
    while (current) {
        path.push(current);
        current = current.parentId ? this.byId.get(current.parentId) : undefined;
    }
    path.reverse();
    return path;
}
// …
buildSessionProjection(): SessionProjection {
    return buildSessionProjection(this.getEntries(), this.leafId, this.byId);
}

buildSessionContext(): SessionContext {
    const { messages, thinkingLevel, model } = this.buildSessionProjection();
    return { messages, thinkingLevel, model };
}
```

开始时 `fromId` 有值，优先使用 A。查找 A 入栈，再查根 R 入栈，得到 `[A,R]`。根没有父节点，退出循环。`reverse()` 得到 `[R,A]`。整个查询没有对 `this.leafId` 赋值。

**观察问题**　查询完 A 后，直接调用 `buildSessionContext()`，就能得到 A 的上下文吗？

**解读**　还不行。下半段投影使用管理器当前的 `leafId`，这里仍是 B。查询另一条路径与切换当前上下文是两个动作。

- `getEntries()` 给出所有条目。程序除消息外还可能追加配置和自定义状态，不能在所有会话中把 `length` 解释为用户交互次数。
- `getBranch()` 可按指定条目或当前叶得到一条路径。对照 [tree-traversal.test.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/session-manager/tree-traversal.test.ts#L135-L176)，区分空会话与只有一条消息的情况。
- `buildSessionContext()` 进入消息投影。若把第 11 讲的摘要写在 B 上，再转向 A 的路径，先问该摘要是不是 A 的祖先。若不在其路径上，就不能把它当成 A 的压缩检查点。

---

## 8.5 阅读点五：复制路径时，移除标签为什么还要重连引用？

源码：[`session-manager.ts` · 第 1689–1718 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1689-L1718)

手画 R → L → A → K。R 为根，L 为标签，A 为消息，K 为压缩条目。假设 K 的保留起点引用 L。

```typescript
// Filter out LabelEntry from path - we'll recreate them from the resolved map.
// Because labels are real tree entries, later entries can be children of labels;
// removing labels requires re-chaining the retained path to avoid orphaned subtrees.
const pathWithoutLabels: SessionEntry[] = [];
const replacementByLabelId = new Map<string, string>();
const pendingLabelIds: string[] = [];
let pathParentId: string | null = null;
for (const entry of path) {
    if (entry.type === "label") {
        pendingLabelIds.push(entry.id);
        continue;
    }
    for (const labelId of pendingLabelIds) {
        replacementByLabelId.set(labelId, entry.id);
    }
    pendingLabelIds.length = 0;
    pathWithoutLabels.push(
        entry.type === "compaction"
            ? {
                    ...entry,
                    parentId: pathParentId,
                    firstKeptEntryId:
                        entry.firstKeptEntryId === entry.id
                            ? entry.id
                            : (replacementByLabelId.get(entry.firstKeptEntryId) ?? entry.firstKeptEntryId),
                }
            : { ...entry, parentId: pathParentId },
    );
    pathParentId = entry.id;
}
```

| 遍历项目 | `pathParentId` 处理后 | 关键变化 |
|---|---|---|
| R | R | 作为新路径第一个保留项 |
| L | R | 记录待处理标签 ID |
| A | A | 记录 L 到 A 的映射，A 的父节点改为 R |
| K | K | K 的父节点为 A，保留边界从 L 调整到 A |

**观察问题**　如果只重写父指针，不处理 `firstKeptEntryId` 会怎样？

**解读**　消息树看似完整，压缩恢复却可能寻找一个已移除的边界。这里同时维护父引用和保留区引用。标签随后可按解析后的映射重建。复制路径需要理解日志的语义，直接截取若干行无法保证这些关系仍然成立。

---

## 8.6 阅读点六：从 A2 到 B，要把哪些记录送去概括？

打开 [collectEntriesForBranchSummary](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/branch-summarization.ts#L115-L154)。这里选取查找共同祖先和收集材料的主体。

```ts
const oldPath = new Set(session.getBranch(oldLeafId).map((e) => e.id));
// getBranch(undefined) would return the current branch, so the root has an empty path.
const newLeafPath = newLeafId === null ? [] : session.getBranch(newLeafId);
// …
let commonAncestorId: string | null = null;
for (let i = newLeafPath.length - 1; i >= 0; i--) {
    if (oldPath.has(newLeafPath[i].id)) {
        commonAncestorId = newLeafPath[i].id;
        break;
    }
}
// …
const entries: SessionEntry[] = [];
let current: string | null = oldLeafId;

while (current && current !== commonAncestorId) {
    const entry = session.getEntry(current);
    if (!entry) break;
    entries.push(entry);
    current = entry.parentId;
}
// …
entries.reverse();
```

先令旧路径为 `[R,A,A1,A2]`，新路径为 `[R,B]`。

1. 从目标路径末尾检查 B，不属于旧路径。
2. 再检查 R，命中旧路径。得到两条路径最深的共同节点 R。
3. 从 A2 开始回溯，依次收集 A2、A1、A，碰到 R 停止。
4. 反转后交给摘要准备阶段的顺序是 A、A1、A2。

**观察问题**　改成从 A2 回到 A1，应该得到哪几项？

此时共同祖先就是 A1，只有 A2 离开路径。若把根到 A1 的内容也送去概括，目标上下文中本来还在的材料就会重复。反过来，走到 `null` 代表新路径里没有任何祖先，收集范围可能包括原来的根消息。

## 8.7 阅读点七：摘要的归属和来源如何同时保存？

查看 [branchWithSummary](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1650-L1675)。以下从完成目标校验后开始。

```ts
const fromId = this.leafId ?? "root";
this.leafId = branchFromId;
const entry: BranchSummaryEntry = {
    type: "branch_summary",
    id: generateId(this.byId),
    parentId: branchFromId,
    timestamp: new Date().toISOString(),
    fromId,
    summary,
    details,
    usage,
    fromHook,
};
this._appendEntry(entry);
return entry.id;
```

先取旧指针得到 `fromId=A2`。再移动指针，准备把 B 设为父节点。最后调用前面已经读过的 `_appendEntry`，新叶从 B 进一步移动到 S。

**观察问题**　这一次重启，为什么不再回到 A2？

与单独调用 `branch(B)` 不同，文件末尾实际增加了 S。重新建索引时，当前叶会落在 S 上。读 [sessionEntryToContextMessages](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L453-L465) 可以看到，磁盘类型 `branch_summary` 在运行时投影里表现为 `branchSummary`，字段命名和语义与普通用户消息不同。

---

# 9. 动手实验

我们先在一个进程里看清打开与另存的差别，再用多个独立进程运行自己的命令行程序。最后把同一项导航交给完整的 AgentSession，观察用户点击的节点与实际选中的叶有什么不同。

## 实验一：从同一文件重建两个选择

保存为 `12.mts`，执行 `node 12.mts`。为了观察持久化，实验创建单独的临时目录。用三个用户条目模拟树结构，不需要实际调用模型。

```typescript
import assert from "node:assert/strict"
import { mkdtemp } from "node:fs/promises"
import { join } from "node:path"
import { tmpdir } from "node:os"
import { SessionManager } from "@earendil-works/pi-coding-agent"

const dir = await mkdtemp(join(tmpdir(), "pi-tree-"))
const m = SessionManager.create(dir, join(dir, "logs"))
const add = (content: string) =>
  m.appendMessage({ role: "user", content, timestamp: Date.now() })
const root = add("分析升级风险")
const a = add("A：保留 ES2020")
m.branch(root)
const b = add("B：评估 ES2022")

const restored = SessionManager.open(m.getSessionFile()!)
assert.deepEqual(restored.getBranch().map(e => e.id), [root, b])
assert.equal(restored.getEntries().length, 3)
restored.branch(a)
assert.deepEqual(restored.getBranch().map(e => e.id), [root, a])
console.log(restored.getSessionFile(), restored.getEntries().length)
```

运行后会打印新生成的会话文件路径和数字 `3`。打开这份实验文件，找到会话头以及三个消息条目的 ID。把观察结果填入下表。不要把含真实聊天或路径的日志上传到公共服务。

| 操作后 | 全部消息数 | 当前路径 | 新增消息 |
| --- | ---: | --- | --- |
| 添加 root 和 a | 2 | root → a | root、a |
| 切到 root | 2 | root | 无 |
| 添加 b | 3 | root → b | b |
| 重新打开 | 3 | root → b | 无 |
| 切到 a | 3 | root → a | 无 |

**加一道反例**　在最后再打开同一份文件。上次只在运行时调用了 `branch(a)`，没有追加条目，重开后不应依赖这个临时指针。用 `getBranch()` 与最后一条落盘消息核实。再把 `branch(a)` 改成不存在的 ID，确认失败发生在导航阶段，而非等下一次模型请求才暴露。

**结果解释**　变量 `m` 与 `restored` 是两个管理器。实验没有重启整个操作系统，而是在同一进程里从文件重新建立对象，检查磁盘序列化边界。若只在原对象上调用 `branch`，无从证明记录真的可以重建。

## 实验二：把方案 A 复制成独立会话

保存为 `12b.mts`，执行 `node 12b.mts`。这次关心两个独立的文件。先用变量 `original` 记住原文件的路径，再从方案 A 创建分支会话，追加一条验证计划。预测这条新消息该出现在哪个文件中。

```typescript
import assert from "node:assert/strict"
import { mkdtemp } from "node:fs/promises"
import { join } from "node:path"
import { tmpdir } from "node:os"
import { SessionManager } from "@earendil-works/pi-coding-agent"

const home = await mkdtemp(join(tmpdir(), "pi-fork-"))
const logs = join(home, "logs")
const m = SessionManager.create(home, logs)
const message = (content: string) => ({role: "user" as const, content, timestamp: Date.now()})
const root = m.appendMessage(message("评估"))
const a = m.appendMessage(message("方案 A"))
m.branch(root)
m.appendMessage(message("方案 B"))
const original = m.getSessionFile()!
const fork = m.createBranchedSession(a)!
assert.notEqual(fork, original)
m.appendMessage(message("A 的验证计划"))
const paths = [original, fork].map(f => SessionManager.open(f).getBranch()
  .flatMap(e => e.type === "message" && e.message.role === "user" ? [e.message.content] : []))
assert.deepEqual(paths, [["评估", "方案 B"], ["评估", "方案 A", "A 的验证计划"]])
console.log(paths)
```

`createBranchedSession(a)` 在这里让同一个管理器切到新的会话。之后的追加进入新文件。重开两份记录，原文件的活动路径走向 B，新文件则沿 A 继续。注意原文件用 `getEntries()` 仍能找到 A。最后的断言分别检查两条活动路径，既避免误把 A 追加到 B，又避免误删旧文件中的其他选择。

**失败注入**　把 `original` 的取值移到创建分支之后。此时保存的路径已经变化，`assert.notEqual` 会阻止随后误判。故障的根因在于可变对象切换了当前指向，不能把它与先前路径等同。

再检查两个文件中的会话头。新会话应有独立的会话身份。不要把新文件的存在与新 Git 分支或一份新项目副本混为一谈，实验没有复制项目目录。若两个会话后续都修改同一个文件，仍然需要第 10 讲讨论的冲突策略。

### 实验记录表

| 检查动作 | 文件身份 | 预期路径或结果 |
|---|---|---|
| 指针从 A 转向根 | 不变 | 当前路径仅为根，A 仍可查 |
| 追加 B 再打开 | 不变 | 根 → B |
| 将 A 另存 | 改变 | 同一管理器切到新文件，沿 A |
| 向副本追加验证计划 | 两份文件独立 | 原文件仍沿 B，新文件沿 A 继续 |

---

## 实验三：退出进程，再接着昨天的问题讨论

### 步骤一：先手动执行两条命令

在 Bash 中运行以下两行。`file` 变量只记录会话文件路径，里面没有历史对象。

```bash
file=$(node history.mts init)
node history.mts show "$file"
```

第一条命令完成后，创建管理器的进程已经退出。第二条命令建立全新的管理器。检查打印出的 JSON。`entries` 有三个元素，其中方案 A 和方案 B 的 `parent` 都是根 ID。`path` 应该只包含根和 B。

可以从输出抄下方案 A 的真实 ID，再尝试附加一条消息。下面用 Bash 变量 `a` 从标准输入读取你抄下的 ID。

```bash
read -r -p '输入方案 A 的条目 ID：' a
node history.mts select "$file" "$a"
node history.mts show "$file"
node history.mts switch "$file" "$a" "调查旧平台"
node history.mts resume "$file" "旧平台只验证过 ES2020"
```

哪一步开始改变日志？`select` 只让它自己的进程看见 A，随后 `show` 仍会看到 B。`switch` 才会追加新的调查任务。下一次 `resume` 读取到的是这条调查任务，因此新的调查结论会作为它的子节点。

### 步骤二：让测试程序每次都启动一个新进程

把下面的程序保存为 `restart.mts`。不用接着操作刚才那份日志。它会自己调用 `init`，从一个新的样本开始。

```ts
import assert from "node:assert/strict"
import { execFileSync } from "node:child_process"
import { readFileSync } from "node:fs"
import { fileURLToPath } from "node:url"

const program = fileURLToPath(new URL("./history.mts", import.meta.url))
const run = (...args: string[]) =>
  execFileSync(process.execPath, [program, ...args], { encoding: "utf8" }).trim()
const file = run("init")
const command = (name: string, ...args: string[]) =>
  JSON.parse(run(name, file, ...args))

const start = command("show")
const [r, a, b] = start.entries
assert.deepEqual(start.path, [r.id, b.id])
assert.equal(a.parent, b.parent)
const saved = readFileSync(file)
assert.deepEqual(command("select", a.id).path, [r.id, a.id])
assert.ok(readFileSync(file).equals(saved))
assert.equal(command("show").leaf, b.id)

const switched = command("switch", a.id, "调查旧平台")
assert.deepEqual(switched.path, [r.id, a.id, switched.leaf])
const continued = command("resume", "旧平台只验证过 ES2020")
assert.equal(continued.oldLeaf, switched.leaf)
assert.equal(continued.entries.at(-1).parent, switched.leaf)
const carried = command("carry", b.id, "从 A 得知旧平台只验证过 ES2020")
const summary = carried.entries.at(-1)
assert.equal(summary.type, "branch_summary")
assert.equal(summary.parent, b.id)
assert.equal(summary.from, continued.leaf)
assert.deepEqual(carried.roles, ["user", "user", "branchSummary"])

const reopened = command("show")
assert.equal(reopened.session, start.session)
assert.deepEqual(reopened.path, [r.id, b.id, summary.id])
assert.equal(reopened.entries.length, 6)
console.log("重启验证通过", reopened.entries.length, reopened.roles, file)
```

运行 `node restart.mts`。程序会多次加载 SDK，等待各个子进程依次结束。一次运行的输出如下，最后还会打印实际文件路径。

```text
重启验证通过 6 [ 'user', 'user', 'branchSummary' ] <临时日志路径>
```

测试里有两处设计值得停下来理解。

第一，`execFileSync` 每次都启动一个独立 Node.js 进程。所有命令串行运行，避免两个写入者共享过期指针。第二，`select` 前后比较完整文件字节。即使程序两次展示了一样的消息，我们也能抓到一次偷写日志的行为。

### 步骤三：逐项核对六个条目

| 进程执行的命令 | 开始时的叶 | 结束时的叶 | 日志中累计条目数 | 本进程所见路径 |
|---|---|---|---:|---|
| init | 无 | B | 3 | R → B |
| show | B | B | 3 | R → B |
| select A | B | A | 3 | R → A |
| show | B | B | 3 | R → B |
| switch A 加入调查 | B | A1 | 4 | R → A → A1 |
| resume 加入结论 | A1 | A2 | 5 | R → A → A1 → A2 |
| carry B 加入摘要 | A2 | S | 6 | R → B → S |
| show | S | S | 6 | R → B → S |

这些数字都不包括头部，所以包含会话头时实际有七行。A 分支的完整消息仍可在 `entries` 里查到。若希望核验摘要依据，可以查看磁盘最后一行的 `details.sources`，它应当包含 A、A1、A2 的三个真实 ID。

### 步骤四：故意让恢复失败

| 只改一处 | 预期现象 | 应从哪里查起 |
|---|---|---|
| 把 `switch` 改为只移动指针 | 本次操作没有生成调查条目 | 比较 `switch` 返回路径和下一次恢复的旧叶 |
| 在 `carry` 之前先执行 `m.branch(arg)`，放在完成材料收集之后 | 摘要父节点仍为 B，但来源也变成了 B | `summary.from` 的断言会揭露错误 |
| 每次恢复都改用 `create` | 新对象拿不到刚才生成的三个 ID | 检查打开入口和会话身份 |
| 把路径替换成拼错的文件名 | 此入口提前失败 | 核对文件是否存在，不应自动转为新讨论 |

一次只改一处，每次重新运行 `restart.mts`。遇到坏行或缺失父节点时，不要尝试拿个人历史验证修复逻辑。用单独的教学副本检查引用关系。

## 实验四：点击一条用户消息，为什么实际回到了它的父节点？

### 步骤一：沿应用层入口读一遍

在上一组实验里，`manager.branch(A)` 会把叶移到 A 本身。然而在交互应用里，用户选中之前问过的一个问题，通常是准备重新编辑这句话。若旧问题仍保留在路径里，重新提交后就可能出现两份相似的问题。

对照 [resolveTreeNavigationTarget](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L398-L410)。

```ts
if (entry.type === "message" && entry.message.role === "user") {
    return { newLeafId: entry.parentId, editorText: contentText(entry.message.content, "") };
}
if (entry.type === "custom_message") {
    return { newLeafId: entry.parentId, editorText: contentText(entry.content, "") };
}
return { newLeafId: entry.id };
```

当目标是用户消息时，程序把它的文字退回编辑器，并把候选叶移到父节点。当目标是普通助手消息时，目标本身就可以作为新叶。若还要带摘要，新产生的摘要记录将继续推进指针。

### 步骤二：让会话自动生成分支摘要

保留第 09 讲的 `lab.mts`，创建 `navigate.mts`。本例使用内存管理器，专门检查上层导航行为。跨进程持久化已经在实验三独立测过。

```ts
import assert from "node:assert/strict"
import { fauxAssistantMessage as reply } from "@earendil-works/pi-ai"
import { openLab } from "./lab.mts"

const { fake, session, manager } = await openLab()
try {
  fake.setResponses([
    reply("先比较两个方案"),
    reply("方案 A 的调查结果：旧平台仅验证了 ES2020"),
    ctx => {
      const input = JSON.stringify(ctx.messages)
      assert.ok(input.includes("旧平台仅验证了 ES2020"))
      assert.ok(!input.includes("先比较两个方案"))
      return reply("保留发现：旧平台仅验证了 ES2020")
    },
    ctx => {
      const input = JSON.stringify(ctx.messages)
      assert.ok(input.includes("保留发现：旧平台仅验证了 ES2020"))
      assert.ok(!input.includes("方案 A 的调查结果"))
      assert.ok(input.includes("独立评估 ES2022"))
      return reply("需先核对旧平台兼容性")
    }
  ])
  await session.prompt("评估升级")
  const shared = manager.getLeafId()
  assert.ok(shared)
  await session.prompt("调查旧平台")
  const old = manager.getLeafId()
  const target = manager.getBranch().find(e =>
    e.type === "message" && e.message.role === "user" &&
    JSON.stringify(e.message.content).includes("调查旧平台"))
  assert.ok(target)
  const result = await session.navigateTree(target.id, { summarize: true })
  assert.equal(result.cancelled, false)
  assert.equal(result.editorText, "调查旧平台")
  assert.equal(result.summaryEntry?.parentId, shared)
  assert.equal(result.summaryEntry?.fromId, old)
  await session.prompt("独立评估 ES2022")
  assert.equal(session.getLastAssistantText(), "需先核对旧平台兼容性")
  assert.equal(fake.state.callCount, 4)
  console.log(result.editorText, "→", session.getLastAssistantText())
} finally {
  session.dispose()
}
```

运行 `node navigate.mts`。正常输出为：

```text
调查旧平台 → 需先核对旧平台兼容性
```

### 步骤三：在同一个模型入口辨认四次请求

1. 问“评估升级”，服务回答“先比较两个方案”。这个助手条目作为共享节点。
2. 问“调查旧平台”，服务给出 A 的调查结果。当前叶对应刚刚返回的答案。
3. 调用 `navigateTree` 选择第二条用户消息，并指定 `summarize: true`。准备摘要的请求应包含调查结果，但不重复共同祖先“先比较两个方案”。新的分支摘要接在共享节点上，来源指向离开的旧叶。
4. 问“独立评估 ES2022”。接收端必须能找到摘要中的“保留发现”，也必须确认旧回答的原文标记没有混入新路径。

请注意，两条路径的目标都是让助手知道旧平台的限制。这里的测试有意让旧回答和摘要带不同标记，才能区分“读到了摘要”和“整段旧回答根本没有离开”。[默认分支摘要生成器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/branch-summarization.ts#L308-L360)还会根据上下文窗口准备可用材料。真实服务能否正确提炼事实仍需另行评测。

**反例**　若选中的是第二条助手回答，且它已经是当前叶，导航可以直接保持原位。这时不应还期待一次摘要调用。若将 `summarize` 关闭，旧问题仍可回到编辑器，却没有新增摘要。调整脚本时记得同时调整响应队列与调用数断言。

---

# 10. 工程设计思考

## 10.1 选择历史，对照现实

**故障题**　恢复方案 A 后，历史显示应保留 ES2020，但磁盘文件已经是 ES2022。系统应信任哪一个？

<details>
<summary>参考答案</summary>

历史说明当时的意图。实际文件提供当前状态。先重新读取并比较差异，把不一致报告给用户，重新取得必要授权。不要因为切回旧分支就自动重放历史写入。必须恢复文件时，另用可验证的版本控制或备份流程。

</details>

写一份具体的恢复报告。第一段列出恢复的会话身份与所选路径，第二段说明重新读取的项目状态，第三段列出未核实的副作用。若旧消息显示“准备写入”而磁盘目前正好是预期内容，也不能单凭相同文本断定上次执行成功。其他进程也可能做过相同修改。

## 10.2 为什么新建会话不立即创建文件？

如果仅打开设置就产生一份可见会话，历史列表会堆积空记录。如果一定等第一条助手回答才保存，首次请求失败时用户的问题可能丢失。把首次对话作为起点兼顾这两个场景。

## 10.3 会话导航需要重新执行历史工具吗？

恢复对话时可以利用已有的工具记录。重新执行写入、提交或通知会产生新的副作用。需要核实现状时，应该明确提出新的只读检查，保留检查时间和证据来源。

## 10.4 为什么同一个会话文件不宜被多个写入者随意追加？

每个管理器持有自己的叶与索引。两个管理器的下一条消息都可能指向各自记忆中的旧节点。即使每行 JSON 都能独立解析，最终合并的业务顺序也可能与用户认知不同。应在应用层协调写入所有权、刷新和冲突处理。

---

# 11. 本讲知识地图

```text
会话恢复
├── 标识层 → 会话 ID / 条目 ID / 调用 ID
├── 存储层 → 头部 → 首次落盘 → 逐行追加
├── 选择层 → 当前叶 → 父链 → 路径
├── 投影层 → 摘要 / 上下文编辑 → 有效消息
└── 操作层 → 打开原记录 / 树内转向 / 复制到新文件
```

---

# 12. 课后练习

## 12.1 基础理解题

一个会话头和三条消息共四行。当前叶为 B，A 与 B 同父。全部条目数、路径条目数分别是多少？

<details>
<summary>参考答案与讲解</summary>

全部条目数是 3，会话头单独保存。当前路径为根和 B，共 2 项。若有压缩、配置项等其他记录，还必须把条目数与可见消息数分开。

</details>

## 12.2 架构分析题

希望离开一条很长的方案分支，保留结论而不把所有构建日志塞到新路径。如何组织？

<details>
<summary>参考答案与讲解</summary>

可由上层导航生成分支摘要，将有用发现与来源带到目标路径。保留旧分支供追查。摘要写清时间、观察到的事实和未完成动作，不能把提议自动变成批准。

</details>

## 12.3 执行过程推演题

已有 R → A → A1、R → B。执行 `branch(A)` 再追加 C。列出总量、当前路径和 A1 的路径。如果只完成第一步就退出呢？

<details>
<summary>参考答案与讲解</summary>

追加后有 5 条，当前路径 R → A → C，查询 A1 仍为 R → A → A1。只移动指针就退出时仍为 4 条，没有 C，重开时也不能依赖此前只存在于内存的 A 选择。

</details>

## 12.4 开放思考题

如何证明恢复历史没有重新执行 `write`？仅比较恢复前后的文件内容够吗？

<details>
<summary>参考答案与讲解</summary>

在测试环境中给写后端加计数器或记录每次调用身份。比较导航前后的调用次数和文件内容，同时核对是否有新的运行被触发。只比较文件内容会漏掉重复写入相同文本的情况。

</details>

---

# 13. 本讲源码阅读清单

| 阅读入口 | 读完应能回答 |
| --- | --- |
| [会话格式](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/session-format.md) | 为什么头部不作为父节点？ |
| [追加条目](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1190-L1258) | 首次保存和后续追加有什么不同？ |
| [选择父链](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1519-L1549) | 怎样查看另一条路径？ |
| [新分支文件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1682-L1728) | 为什么不能按行号截取日志？ |
| [损坏记录回归测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/session-manager/file-operations.test.ts#L50-L122) | 如何区分跳过坏行与历史完整？ |

---

# 14. 本讲总结

第 11 讲检查了下一次请求会带走哪些材料。本讲再追问一步，进程已经退出，应用怎样重新找到这条路径？

**第一，JSONL 记录追加顺序，父指针记录对话关系。**

两个方案可以共享同一个问题。仅看文件里的相邻行还原不了这棵树。

**第二，查看路径、移动指针、追加内容是三个动作。**

查询另一个节点不会改变当前选择。移动指针会影响下一次追加，单独移动不会新增消息。

**第三，重启验证需要一个新的读取者。**

实验让每条命令各自运行，在磁盘上核对会话身份、父节点和重新得到的活动路径。

**第四，分支摘要保留发现，也保留来源。**

`parentId` 说明新摘要接在哪里，`fromId` 说明刚才离开了哪里。摘要不应把旧方案中的提议写成既定事实。

**第五，会话历史和项目文件分别恢复。**

回到昨天的讨论不会撤销已经写入的配置。继续工作前要重新核实当前项目。

---

# 15. 下一讲预告

## 第 13 讲：Extension 扩展系统

现在我们能打开会话、修改文件、压缩历史和切换方案。团队希望每次请求写入都经过同一套审批，哪怕用户从另一个入口启动 Pi。

> 如果一次写入在执行之前就被拒绝，只监听工具返回结果的审计程序能看见它吗？

| 学习内容 | 要解决的问题 |
|---|---|
| 扩展生命周期与 API | 在哪里注册处理器，什么时候拿到会话上下文？ |
| 事件和命令 | 如何从终端查询审计记录？ |
| 自定义工具 | 新能力如何加入现有调用流程？ |
| 执行前后的处理器 | 哪个位置可以阻止操作，哪个位置只能记录结果？ |

下一讲将用三个扩展分别完成工具审计、修改前确认和模型用量统计。

---

[上一讲 · 第 11 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-11) · [课程总览](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/README.md) · [下一讲 · 第 13 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/05-extensions.md#lesson-13)
