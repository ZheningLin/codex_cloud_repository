# 第四阶段 · 把运行时组装成编程助手

> Pi v1.12.0 · 第 09–12 讲 · 8 小时。读完主循环后，现在把注意力移到应用边界。一份配置改错了，如何判断当时用了哪个目录、什么工具、哪段历史？

本阶段贯穿同一个小项目。`package.json` 声明 TypeScript 5.8.3，`tsconfig.json` 指定 ES2020。你要先解释两者的区别，再评估能否把编译目标改为 ES2022。所有写入都限定在教学数据中，未经确认不修改真实项目。

本阶段把样例项目的编译目标设回 `ES2020`，用来演练升级至 `ES2022`。

**实验准备**　使用 Node.js 22.19+。在独立空目录执行一次以下命令，已有对应依赖可跳过。将每讲的完整代码保存为同目录下指定的 `.mts` 文件。安装需要访问 npm，四个必修实验都无需模型密钥。第 09 讲只创建会话，第 10 讲只改内存字符串，第 11 讲手工提供摘要，第 12 讲在新建的临时目录写入样例日志。

```bash
npm init -y
npm install --ignore-scripts --save-exact @earendil-works/pi-coding-agent@1.12.0
```

| 讲次 | 工程问题 | 可检查的产物 |
| --- | --- | --- |
| 09 | 谁将模型、配置、历史和工具装在一起？ | 一次干净的 SDK 启动与释放 |
| 10 | 为什么看似正确的替换也会被拒绝？ | 三次修改请求，只有一次写入 |
| 11 | 当历史放不进窗口时会发生什么？ | 一组阈值断言和压缩前后对照 |
| 12 | 为什么日志里最后出现的内容未必属于当前分支？ | 一份可重新打开的双分支会话 |

<a id="lesson-09"></a>

## 第 09 讲 · AgentSession 与应用层编排

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第四阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★★☆ · 120 分钟

### 0. 导读 · 点击一次检查，为什么出现两次结束通知？

假设你把 Pi 嵌入编辑器。用户刚收到「正在检查 TypeScript」，界面就停止转圈，两秒后答案才出现。这两秒里发生了什么？要定位这个错误，先把视线从模型调用移到负责整个会话的对象。

**学习目标**

- [ ] 选出适合终端、独立进程和编辑器插件的接入方式。
- [ ] 把模型、工具、历史和监听器分别放到正确的生命周期里。
- [ ] 分清一次底层运行结束、会话停止和业务成功，并通过两个 SDK 实验验证装配结果。

**时间安排**　需求与入口 15 分钟，架构和源码 35 分钟，两组实验 45 分钟，排错和复盘 25 分钟。真实模型请求为选做。

### 1. 给“检查 TypeScript”定义一份完成契约

用户选中了项目 A。面板应读取 A 的 `package.json`，展示 TypeScript 的声明值，并保留读过哪个文件的证据。执行期间用户可以取消，模型临时不可用时允许按照配置恢复。即使工具返回了 `5.8.3`，如果它读的是编辑器自己的依赖清单，结果仍然不符合要求。

先在纸上建立三个互相独立的状态。

| 问题 | 可以查到的证据 | 不能由它推断的事 |
| --- | --- | --- |
| 请求有没有被接受？ | 命令响应、输入处理结果 | 模型已经回答 |
| 还有没有自动工作？ | 会话级运行事件 | 文件读取正确 |
| 检查是否成功？ | 正确工作区的工具调用、结果与回答 | 实际安装版本和声明完全一致 |

从这张表出发，应用至少需要知道当前项目是谁、运行到哪一步、最终收到了什么。单独保存最后一段回复无法处理取消、恢复或项目切换。

### 2. 三种宿主怎样传递相同的问题？

假设用户既要在本地手工检查项目，也要在编辑器中查看进度和取消任务。如何决定用哪种入口？

- 终端用户可以在已配置模型的独立测试环境执行 `pi --mode json --no-session --no-extensions --tools read "读取 package.json 中的 TypeScript 声明"`。进程在本批输入处理结束后退出，宿主消费事件。
- Node.js 编辑器插件可以创建 SDK 会话，持有 `session` 引用。「检查」按钮调用 `session.prompt(...)`，「停止」按钮调用 `await session.abort()`。为接住第一条事件，先订阅再提交。
- 其他语言宿主可以启动 `pi --mode rpc --no-session`。按[协议文档](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/rpc.md#protocol-records)向标准输入写一行 `{"id":"panel-1","type":"get_state"}`。收到的 `response` 按 ID 对应命令。一般会话事件不带这个 ID，需要独立的状态机处理。

下面两条 RPC 记录，哪条能让「检查」按钮重新可用？

```jsonl
{"type":"response","id":"panel-1","command":"get_state","success":true,"data":{}}
{"type":"agent_settled","aborted":true}
```

这里省略了命令返回数据。第一条仅表明读取状态的命令成功。第二条说明本次活动已经停止，且以中止告终。如果编辑器只在一个项目里工作，此时可以解除等待，但界面应显示「已取消」。若用户刚从项目 A 切到 B，先核对事件属于哪个会话，否则 A 的迟到通知可能错误解锁 B。

#### 换一种接入方式，哪些东西保留？

工具定义、会话历史、模型配置仍然存在。变化的是传输边界。命令行需要区分标准输出与诊断输出，RPC 需要解析逐行记录，SDK 可直接持有 TypeScript 对象。若已有 Node.js 应用只想展示工具执行进度，先试 SDK 能省掉一层进程通信。若需要在另一种语言里管理隔离进程，就要处理进程退出和协议断连。

### 3. 总体架构 · 找到会话对象的上下游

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

### 4. 把资源寿命和界面寿命分开

| 实例或资源 | 谁持有 | 何时更新或释放 |
| --- | --- | --- |
| `AgentSession` | SDK 宿主 | 替换会话时释放旧绑定 |
| `Agent` | 会话封装底层执行对象 | 会话协调运行与中止，避免宿主绕过会话直接发第二个任务 |
| `SessionManager` | 工厂默认创建，也可由宿主传入 | 持久历史可跨实例恢复，内存实例要保留引用才能复用 |
| 事件订阅 | 调用 `subscribe` 的组件 | 面板卸载或更换会话时取消，重建时重新绑定 |
| 工作目录和磁盘文件 | 操作系统与宿主 | `dispose()` 不撤销文件写入或清除历史文件 |

**小练习**　面板关闭后任务还要继续，重新打开时仍能看到进度。哪一层持有会话合适？可由项目级服务持有会话和必要的运行快照，面板只持有展示订阅。关闭面板时释放订阅，关闭项目后再释放会话。

还有一种常见故障。切换项目后复用了上一项目缓存的最后答案。可让每个订阅回调携带创建时的项目标识和会话标识，只有两者仍对应当前视图时才更新界面。即使旧项目在后台正常完成，它也不能改写当前面板。

### 5. 一次请求的生命周期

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

把这条路径展开成五个观察时刻。

1. **提交前**。宿主选择 `cwd` 与管理器，建立订阅，显示当前项目。UI 提前禁用重复提交不等于运行时可以省掉状态检查。
2. **输入准备**。命令可能由扩展直接处理。一般问题则经过资源展开、状态与身份检查。只有真正进入运行的请求才应该等待对应运行事件。
3. **首个底层运行**。模型接口暂时报错，底层结束。界面此时能显示“上次尝试失败”，还不能断定任务已终止。
4. **会话后处理**。根据错误类别、重试条件和中止标识决定能否继续。新的底层运行可能调用工具，也可能再次失败。
5. **停止后**。收尾通知让宿主结束等待。宿主再根据取消标志、错误及文件证据给出最终业务状态。

### 6. 用四条记录回放一次界面故障

下列记录是经过裁剪的教学轨迹。假设宿主收到事件后只读取 `type`，在任何 `agent_end` 到来时把“完成”写进页面。

```jsonl
{"type":"agent_start"}
{"type":"agent_end","willRetry":true}
{"type":"agent_start"}
{"type":"agent_end","willRetry":false}
```

在第二行下方画一条横线。此处如果用户再次提交，可能看到任务仍在执行的提示。修改方案是把进度和最终状态分开。前一次结束时记录尝试信息，恢复时重新展示进度，收到 `agent_settled` 后才核实本次会话工作的结果。

**再做一个反例**　如果认证检查在运行开始前就抛错，你可能根本看不到 `agent_start`。在宿主中应同时处理 `prompt` 的异常分支。只等待一个永远不会到达的结束事件，会造成相反的故障，按钮一直不能再次点击。

### 7. 源码精读 · 从工厂到会话运行

#### 阅读点一和二 · 谁决定历史与模型？

打开 [sdk.ts 的工厂入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L192-L211)。先忽略各个默认值，只追 `cwd`、`agentDir`、`sessionManager` 三个变量。

| 变量 | 解决的问题 | 传错后的症状 |
| --- | --- | --- |
| `cwd` | 选择项目目录，影响相对文件路径和项目资源查找 | 读到了宿主自己的 package.json |
| `agentDir` | 选择 Pi 用户级配置所在目录 | 发现意料之外的设置或凭据配置 |
| `sessionManager` | 选择历史和当前叶节点 | 新任务看到了旧项目的消息 |

在 [创建 Agent 和 AgentSession 的代码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L396-L467) 中，找出 `existingSession.messages`、`streamFn` 和 `new AgentSession`。第一项来自管理器重建的会话上下文，第二项把实际的模型通信注入内核，第三项把内核与资源管理器等组合起来。此处初始化的 `tools: []` 只是一个中间状态。最终工具集合要看会话装配后的 `getActiveToolNames()`。

继续读 [模型选择](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L211-L240)。模型可以由宿主显式传递。否则工厂会结合已恢复的会话与默认配置寻找合适的模型。跟踪 `modelFallbackMessage`，思考“会话创建成功”与“已经可以向一个可用模型发起请求”的差别。

#### 阅读点三 · 选择工具

**工具是怎样被选中的？** 看 [sdk.ts 的名称过滤](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L274-L286)。设默认集合有 read、bash、edit、write，宿主传入 `tools: ["read", "ls"]` 再传入 `excludeTools: ["ls"]`。按普通名称选择后剩 read 和 ls，排除后只剩 read。若改传 `["+ls"]`，它表示在默认集合上增加工具，有可能保留写入能力。加减修饰符和普通名单不能混用。启动后记得验证激活集合。

#### 阅读点四 · 防止并发启动

最后看 [prompt 的前置检查](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2280-L2310) 和 [会话的运行与收尾](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082)。把下面三段用笔连起来。

1. `_preparePrompt` 会处理输入。扩展已经消费输入时，这条输入不一定会触发模型。
2. 模型与认证检查之间存在 `await`。等待期间另一个输入可能已经开始运行，所以这里再次检查 `isStreaming`。正在运行时，需要明确选择 steering 或 follow-up，否则输入可能被拒绝。
3. `_startRun` 交给 `agent.prompt`，在满足后续条件时调用 `agent.continue()`。收尾会发出 `agent_settled`。该事件说明没有自动后续工作，业务是否成功还要结合中止、错误和检查结果。

**读码问题**　为什么不能只在进入函数时判断一次空闲？想象请求 A 在等待认证，请求 B 先完成认证并启动。此时 A 恢复执行，进入函数时观察到的空闲状态已经过期。这是异步代码中的时序问题，即使没有两个操作系统线程，也会发生。可对照[并发提交测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-concurrent.test.ts)。

#### 阅读点五 · 错误恢复与继续

**运行结束后为什么还会继续？** 看 [会话的后处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2143-L2185)。检查取消请求，取出最近助手消息，判断错误可否重试，必要时检查压缩恢复。返回的布尔值影响外层是否调用 `agent.continue()`。

**离线回放**　打开 [临时错误重试测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-retry.test.ts#L125-L179)。遮住断言，先画两列时间线。一列只记 `agent_start` 和 `agent_end`，另一列在自动恢复后再记录 `agent_settled`。把第一次错误改成不可重试错误，检查哪个箭头应该消失。再假设第二次进入了工具调用，对照[等待后续工具的测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-retry.test.ts#L237)，回答等待到第一条助手消息会漏掉什么。

### 8. 实验一 · 启动一次最小只读会话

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

#### 逐行追踪和观察

`mkdtemp` 创建专属目录，`join(cwd, "agent-data")` 给它独立配置位置。`SessionManager.inMemory(cwd)` 保管样例历史。三者分开设置，能避免误用个人历史。

`await createAgentSession(...)` 返回对象中的 `session` 提供高层能力。`off` 接收的是取消订阅函数。即使断言抛错，`finally` 依然会调用它并释放会话。只在成功路径释放资源会给长期运行的宿主留下重复监听问题。

记录一次成功启动、一次工具筛选不符合预期的结果。要能指出失败出现在工厂之前、工厂之内还是宿主的断言中。这里由宿主对期望值作比较，配置与预期不匹配时不应启动真正的模型工作。

### 9. 实验二 · 固定项目，替换会话历史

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

#### 选做 · 接入真实模型

仅在已有可用模型和认证的环境中操作，会向所选模型服务发送样例内容。在本阶段已安装 SDK 的练习目录内新建可信的 `live/` 子目录，进入该子目录运行下面的 `09-live.mts`。在 `live/` 内放一份只含 `{"dependencies":{"typescript":"5.8.3"}}` 的 `package.json`。宿主会发现本机资源，使用之前确认其来源。

```typescript
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent"

const { session } = await createAgentSession({
  tools: ["read"], sessionManager: SessionManager.inMemory()
})
const off = session.subscribe(e => {
  if (e.type === "tool_execution_end") console.log(e.toolName, e.isError)
  if (e.type === "agent_end" || e.type === "agent_settled") console.log(e.type)
})
try {
  await session.prompt("读取 package.json，只报告 TypeScript 的声明版本。")
  console.log(session.getLastAssistantText())
} finally {
  off()
  session.dispose()
}
```

如果回复中出现 `5.8.3`，先核对是否出现过成功的 `read`，再核对读取的是哪个目录。即使声明值固定，也不能单据此认定磁盘中实际安装了该版本。对于 `^5.8.3`，还要区分版本范围、锁文件中的解析结果和安装目录中的版本。

### 10. 工程思考 · 可见性与操作权限

`getActiveToolNames()` 能验证当前激活的工具。实际文件访问权限取决于运行进程、工具后端和其他扩展。只启用了 read，仍要检查用户提供的路径是否应被允许访问。内存管理器能避免保存历史文件，但不能阻止模型请求发送文件内容。保密要求必须落实在数据进入请求之前。

**故障题**　切换项目后面板不再更新，但新请求在后台正常运行。先检查哪一层？

<details>
<summary>参考分析</summary>

若使用 AgentSessionRuntime 切换会话，运行时会替换活动 AgentSession。注册于旧实例的监听器不会自动订阅新实例。确认实例身份，释放旧订阅，再向新会话注册。可查阅 [SDK 生命周期说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/sdk.md#session-lifecycle)。另一个常见误判是把没有文本增量当作没有事件，应同时记录工具和运行事件。

</details>

### 11. 知识地图

```text
宿主生命周期
├── 建立会话 → 选目录 → 选择会话树 → 选择模型与工具
├── 提交输入 → 解析扩展命令 → 预处理 → 启动或排队
├── 运行中 → 观察消息与工具 → 自动恢复或结束 → 核实结果
└── 切换项目 → 解绑旧监听器 → 重建会话 → 绑定新监听器
```

### 12. 课后练习与参考答案

1. **基础题**　使用 `SessionManager.inMemory()` 是否允许工具读取文件？
2. **调试题**　收到两个 `agent_end`，用户只点了一次。如何区分自动恢复和 UI 重复提交？
3. **设计题**　用户输入「先别改，解释一下」。如果必须立即冻结副作用，使用 steering 足够吗？

<details>
<summary>参考答案</summary>

内存管理器不限制文件访问。第二题要记录宿主提交次数、会话身份、运行边界和重试事件，用同一条时间线关联。第三题中 steering 在合适的轮次边界进入，不会自动回滚已经执行或进行中的操作。应结合显式中止、写入授权检查和事后状态核验。

</details>

**项目作业**　画一张“切换项目 A → B”的状态图，同时标明用户主动取消 A 与让 A 后台继续运行两种行为。至少包含资源归属、解绑时机和错误归属三个维度。

### 13. 源码阅读清单

| 顺序 | 阅读入口 | 读完应能解释 |
| --- | --- | --- |
| 1 | [SDK 工厂](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L192-L240) | 工作目录、历史与模型的来源 |
| 2 | [初始工具](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L274-L286) | 普通名单与加减修饰符 |
| 3 | [输入处理](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2257-L2310) | 为什么两次检查流式状态 |
| 4 | [会话运行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082) | 一次请求为何可能启动多个底层运行 |
| 5 | [重试测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-retry.test.ts#L125-L179) | 怎样复现首次报错后的恢复 |

### 14. 本讲总结

会话工厂确定初始资源，AgentSession 协调任务和恢复，宿主掌握用户看到的界面状态。工程上应分别验证输入是否被受理、工作是否停止、结果是否有效。即使复用了同一个项目目录，也不能推断历史相同。

**过关标准**　画出实例所有权和事件方向，能说明为什么要在提示前订阅、为什么要在 finally 释放，以及只观察 `agent_end` 可能漏掉什么。

### 15. 下一讲预告 · 谁真正改了文件？

现在面板已能读取声明版本。接下来需要把编译目标从 ES2020 改到 ES2022，同时保留说明字段中的旧字符串。第 10 讲从一次会误伤其他字段的全文替换开始，逐步构建可验证的编辑流程。

---

<a id="lesson-10"></a>

## 第 10 讲 · Coding Tools 的读写边界

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第四阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★★☆ · 120 分钟

### 0. 导读 · 一份文件里的两个 ES2020

用户只想改变编译器设置，文档性字段也恰好包含同样的旧值。模型给出了正确的新目标，就能安全落盘吗？这一讲把“改对一行”拆成读取、定位、校验、执行和复核。

- [ ] 能预测 read 的分页边界，识别输出中的附加提示。
- [ ] 能为 edit、write、bash 选择适用场景并解释失败条件。
- [ ] 能用内存后端验证一次成功和两次失败，解释为什么操作次数与最终内容要分开检查。

**时间安排**　需求与风险 15 分钟，工具路径与源码 35 分钟，两个实验 50 分钟，异常推演与总结 20 分钟。

### 1. 先定义目标和不变量

项目的编译配置如下。产品希望提高编译目标，同时保留说明字段。

```json
{"compilerOptions":{"target":"ES2020"},"note":"ES2020"}
```

若直接替换所有 `ES2020`，说明字段也会变化。若猜测第一个匹配就是目标，字段顺序稍作调整就会出错。更稳妥的是先取得真实片段，选择能唯一定位的 `"target":"ES2020"`，检查目标后再改。

这次任务的不变量有三个。文档字段仍为 ES2020，目标字段必须变为 ES2022，任何无法确认匹配位置的请求都不得触发写入。先写下这些不变量，才能判断一个看似成功的替换是否满足需求。

### 2. 四种能力，四种完成条件

| 工具 | 输入和可观察结果 | 阅读问题 |
| --- | --- | --- |
| [read](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L232-L350) | 路径、行偏移、行数限制，返回文本或图片等内容 | 输出出现截断提示时，下一次从哪一行继续？ |
| [edit](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit.ts#L149-L221) | 单个路径与 `edits` 数组，返回修改信息和 diff | 两个替换能否覆盖同一段原文？ |
| [write](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/write.ts#L57-L87) | 路径和文件完整内容 | 若文件原先已有未纳入输入的字段，写完还在吗？ |
| [bash](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/bash.ts#L28-L43) | 命令与可选超时秒数 | 命令没有返回时谁限制持续时间？ |

`read` 的 `offset` 从 1 开始。先限定读取的区域，发现内容不完整时再继续。`write` 适合已知完整内容的场景。`bash` 的 `timeout` 以秒为单位，省略时没有默认超时时间。超时或取消也可能发生在某些外部操作已经生效之后。

操作的粒度决定应该验证什么。read 的关键是信息范围，edit 的关键是匹配依据，write 的关键是完整替换内容，bash 的关键是进程的结束状态和实际副作用。用 write 实现局部变更时，宿主需要自己承担保留文件中其他内容的责任。

### 3. 工具执行的分层架构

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

### 4. Read 的输出为什么不能直接写回？

考虑只有四行的 `fixture.json`。第一次读取前两行时，读工具可能在正文后附上“还有两行，请从 offset=3 继续”之类的操作提示。此时直接用 `JSON.parse` 解析第一次结果会失败，即使磁盘文件完全合法。

再假设文件只有一行，却包含一个巨大的编码对象。增加 `limit` 仍然没有用，因为限制来自字节数。查阅 [truncate.ts 的默认值](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/truncate.ts#L11-L12)，一般文本输出受 2,000 行和 50 KiB 两个上限约束。进一步看 [read.ts 的选择分支](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L310-L351)，分别找出单行超过字节预算、总输出被截断、用户主动限制行数三个分支。它们给下一步操作提供的线索不同。

| 看到的现象 | 首先判断 | 行动 |
| --- | --- | --- |
| 文件末尾缺少括号 | 是否只拿到部分内容 | 按提示继续取证，不立刻声称项目配置损坏 |
| 首行就超过上限 | 单行内容过大 | 使用已有授权的结构化提取能力，或请用户提供合适的样例 |
| 目标字段没有出现 | 是否已覆盖所有相关区域以及继承的配置 | 报告已读范围和未核实范围 |
| 读到了完整文本但解析失败 | 是否包含 JSONC 注释或尾逗号 | 使用项目匹配的解析器，切勿把文本提示写回原文件 |

还要区分“获得文件的一部分”和“获得另一个版本的一部分”。若用户在读取两页之间修改了文件，拼接结果可能从未在任何单一时刻存在。对稳定性要求高的业务，应在同一个快照上分页，或在开始和结束时核对可靠的文件版本。

### 5. 追踪一份编辑请求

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

### 6. 排队能保护什么？

阅读[同文件写入队列](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/file-mutation-queue.ts#L32-L85)。访问同一目标的变更要等待前面的操作释放，互不相交的目标仍可并行。队列使用进程内数据结构，其他程序写文件不受这张表约束。

假设两个操作都从版本 v1 开始准备。A 先修改目标生成 v2，B 在队列中等待。B 出队后如果按旧目标精确匹配，可能收到未找到。如果使用整文件写入 v1 派生的结果，就可能把 A 的变更覆盖掉。队列让实际执行有顺序，无法替代业务合并和版本校验。

### 7. 源码精读 · 匹配、差异与写入

#### 阅读点一至三 · 原文、唯一性与差异

在 [edit-diff.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit-diff.ts#L343-L405) 中注意，所有替换都基于同一份原文匹配。给定原文 `abc`，第一个替换把 `a` 变成 `x`，第二个替换若要求从 `xbc` 继续匹配，能成功吗？不能。第二项仍然需要在原始内容中找到目标。相邻改动如有重叠，应合并为一个替换。

工具契约要求提供准确且唯一的旧文本。实现会优先精确匹配，某些情况下还会进行规范化后的模糊匹配。不要把它当作严格的逐字节版本检查。若必须防止覆盖并发修改，宿主还需设计锁或版本条件。

再看 [edit.ts 的写入顺序](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit.ts#L190-L221)。为何先生成差异再写入？如果文件写完后才发现 diff 计算出错，模型可能误以为什么都没发生，继而重复提交。官方的[故障注入测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/edit-tool-diff-before-write.test.ts)让 diff 函数抛错，断言写入函数从未被调用。这个保障只覆盖该失败点，不能推导出任意写失败都能回滚。

#### 阅读点四和五 · 终止信号与后端收尾

假设从工程代码调用 `bash`，要求在两秒内完成编译检查。命令启动后可能产生多个输出块，程序也可能在退出前生成缓存文件。实际排查时先画这条时间线。

```text
0.0s  工具接收 command 与 timeout=2，检查参数
0.1s  本地进程启动
0.8s  收到第一段诊断信息
1.5s  编译器已写入部分产物
2.0s  达到超时阈值，触发停止流程
随后  收集退出状态、错误和剩余输出
```

以上数字是假设数据，停止流程有实际调度延迟。阅读 [bash.ts 的执行后端](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/bash.ts#L119-L192)，观察计时器和中止信号各从何处进入。普通非零退出、超时和用户取消具有不同含义。非零退出需要分析诊断，超时需要确认进程状态与产物，取消则应尊重用户意图。三个分支都不适合无条件重试带副作用的命令。

对照 [write.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/write.ts#L57-L87)。如果在文件系统操作进行中收到取消信号，过早释放队列可能让下一次写入与上次尚未返回的操作争用同一文件。等待进行中的调用收尾与防止新任务启动同样重要。

**读码任务**　分别标出调用写入函数前最后一个可能抛错的位置，以及写入函数返回后生成结果的位置。在这两个位置间引入一次进程崩溃，观察为什么外层仅凭“未收到成功响应”不能判断文件是否已改。先恢复只读核验能力，再决定如何继续。

### 8. 实验一 · 逐页读取并校验原文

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

### 9. 实验二 · 在内存中运行真实编辑算法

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

#### 从调用到返回的五个观察点

1. `operations` 替换了对目标内容的存取。`access` 始终成功，`readFile` 由当前内存字符串构造字节缓冲区。因此这里没有覆盖操作系统权限错误。
2. `edit.execute` 每次携带不同的调用 ID。ID 有助于关联日志，本实验真正阻止陈旧写入的是原文匹配。
3. 两处 `ES2020` 会让第一个请求因歧义失败。正规测试除了检查异常，还要在失败后断言写入次数没有增加。
4. 第二次使用包含字段名的片段消除歧义。断言比较解析后的整个对象，因此可以同时检查 `note` 没变。
5. 第三次提交的旧片段已经不存在。注意“旧值不匹配”和“第一次写入从未成功”含义不同。要知道原因，还需对照第一次操作记录和当前内容。

### 10. 工程思考 · 如何证明授权与结果一致？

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

### 11. 知识地图

```text
读 → 限定范围 → 分页或截断 → 确认是否取得完整证据
改 → 核实授权 → 排队 → 匹配原文 → 生成 diff → 写入 → 读回
写 → 明确全部目标内容 → 排队 → 覆盖或新建 → 校验
命令 → 参数与环境 → 启动 → 进度 → 退出 / 取消 / 超时 → 核实副作用
```

### 12. 课后练习与参考答案

**练习一**　A 正在编辑 `tsconfig.json`。B 申请写入相同文件，C 编辑无关的 `package.json`。按队列机制画出允许的并行关系。再加入来自 IDE 的第四个写入 D。

**练习二**　工具调用顺序是读 → 等审批 → 写。等待时有人只改动了 `note`，目标片段仍唯一。系统是否能保证写入前后的完整文件版本一致？

**练习三**　收到“命令执行超时”，又看到编译产物。若要验证本次变更确实能编译通过，还缺什么证据？

<details>
<summary>参考答案</summary>

B 等待 A，独立文件 C 可以并行，外部程序 D 不在这张进程内队列表中。唯一片段仍能匹配不保证文件整体未变。要保护审批的完整快照，应对版本做条件写入或采用适用的锁。已有产物可能是旧版本或部分输出，需确认本次输入版本、编译进程完整结束、退出码与诊断，并核实产物来自该次执行。

</details>

**加练**　在第 9 节将内存后端的写入函数改成“先修改字符串，再抛出错误”。捕获异常后检查计数和内容。你的状态机是否能表示“返回失败，副作用已经发生”？试着写出一份不误导用户的结果报告。

### 13. 源码阅读清单

| 阅读入口 | 观察重点 |
| --- | --- |
| [读取和截断](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L310-L351) | 如何计算下一次 offset |
| [变更队列](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/file-mutation-queue.ts#L32-L85) | 等待和释放位置 |
| [原文匹配](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit-diff.ts#L343-L405) | 重复目标和重叠区域在哪里被拒绝 |
| [写入后端](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/write.ts#L57-L87) | 为什么取消不能自动回滚 |
| [差异失败测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/edit-tool-diff-before-write.test.ts) | 如何验证副作用次数为零 |

### 14. 本讲总结

一次正确的修改需要同时满足输入完整、目标明确、权限有效和结果可核实。读取提示与文件正文混淆会导致错误输入。唯一匹配与排队有助于减少冲突，但仍需考虑外部写入和审批期间的版本变化。工具执行结果只是证据链的一环。

**过关标准**　能用调用次数和文件内容证明只有 b 写入，解释为何只检查工具成功文本不够，并区别工具注册、审批和系统隔离。

### 15. 下一讲预告 · 成功读取反而带来新问题

项目日志很长，工具一次次把结果加入历史。上下文装不下时，如何保留最初那句「先评估，禁止修改」？第 11 讲手算压缩阈值和合法切分点。

---

<a id="lesson-11"></a>

## 第 11 讲 · 系统指令、上下文预算与压缩

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第四阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★★☆ · 120 分钟

### 0. 导读 · Agent 为什么忘了第一句要求？

用户交代「先评估，暂时不写文件」，随后团队检查了依赖树、编译配置和一大段构建日志。到最后一步，助手却开始建议自动修改。是模型忘记了，最早的消息没有进入请求，还是它从未得到过这条约束？

- [ ] 区分系统指令、活动分支、上下文投影与实际模型请求。
- [ ] 手算一次压缩触发条件和切分点，理解工具调用与结果之间的关系。
- [ ] 通过两次压缩检验事实有没有遗失，说明压缩失败后的恢复边界。

**时间安排**　案例与指令来源 20 分钟，预算和源码 35 分钟，两个压缩实验 45 分钟，恢复与复盘 20 分钟。

### 1. 先把“记住”分成三个问题

| 位置 | 开发者要问的问题 |
| --- | --- |
| 持久会话条目 | 实际发生过什么？历史分支、摘要和原始记录还在吗？ |
| 活动分支的有效上下文 | 经过分支选择、压缩和上下文编辑后，下一次需要哪些信息？ |
| Provider 请求 | 经过指令组装、上下文转换和协议适配后，服务实际收到了什么？ |

请为每个位置写一个独立的检查动作。检查保存状态时看原始条目，检查分支时沿父指针回溯，检查实际请求时查看请求生成逻辑与脱敏后的测试样本。把某条历史消息在屏幕上搜索出来，只能回答第一个问题。

例如团队将“只读”写进规划文档，但实际操作人在另一目录启动了会话。若该文档没有进入任何项目资源，模型自然无从获得。此时追踪压缩算法只会浪费时间，应先检查资源发现。

### 2. 规则从哪里进入系统？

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

### 3. 架构 · 从原始条目到模型请求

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

### 4. 预算不是一个数字

打开[压缩设置](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L126-L142)和 [shouldCompact](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L267-L270)。该函数在自动压缩开启时使用严格大于判断。手动调用 `session.compact()` 会直接发起压缩，不等待自动阈值。 [手动压缩入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L3031-L3046)

```text
触发阈值 = contextWindow - reserveTokens
触发检查为真 ⇔ contextTokens > 触发阈值
```

教学例子取窗口 100、预留 20，当前用量 80 时返回假，到 81 时返回真。`keepRecentTokens` 用于选择保留的近期内容，改变它不会直接改变上述阈值。源码的默认设置是预留 16,384，近期预算 20,000，实际运行应检查有效配置和具体模型。

用量取值也很重要。读[估算逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L166-L227)，关注最近可用的模型用量和之后新增的消息估算。字符数只能作近似。一次阈值检查通过，也不等于已经产生了可用摘要。

#### 例题 · 默认参数下的触发位置

假设模型窗口为 128,000，预留 16,384，阈值就是 111,616。若当前估算用量等于 111,616，严格大于的条件仍不满足。增加一条估算为 30 个 token 的工具结果便越过了阈值。此时把近期预算从 20,000 调低到 10,000，并不能把触发阈值改成 118,000。两个参数分别解决“何时开始压缩”和“尽量保留多少近期内容”。

还要考虑摘要本身会消耗空间和模型调用额度。一个超长、重复复制原始日志的摘要，即使生成成功，也可能无法腾出期望的后续空间。

### 5. 选择能独立解释的历史片段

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

#### 逐项手算另一种预算

为上表的 `u1, a1, t1, a2, u2` 分别指定教学估值 `8, 10, 36, 12, 8`。假设 `keepRecentTokens = 30`，从后往前加。

1. 先取 `u2`，累计 8。继续向前看。
2. 加入 `a2`，累计 20，还没达到 30。
3. 再加入 `t1` 就达到 56，第一次跨过预算。该结果对应的调用在更早的 `a1`，不能从这里直接开头。
4. 参照 `findProjectedCutPoint` 的候选搜索，在 `t1` 及其后找到下一个合法切点 `a2`，保留 `a2, u2`。因此这里实际保留 20，预算并不保证恰好等于保留量。

这个例子按普通可见消息讨论，不包含上下文修复或特殊元数据。它与上一节手选 `u2` 的教学例子是两个不同的切分方案。`a2` 落在第一个用户任务中间，需要保留这次任务前半段的语义。若任务是“只检查版本，禁止安装”，丢掉前半段就可能丢掉关键约束。

**反例**　有人提出“只保留最后两行”作为通用方案。若最后两项正好是第二个工具的结果与一个自然语言回答，第一个结果可能被保留在摘要中，第二个结果却缺少对应调用。固定条数忽略了消息角色的依赖关系，压缩时应先找合法边界。

### 6. 一次压缩的完整生命周期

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

把流程分成可观察的五个步骤。

1. **选择材料**。从当前路径和有效投影出发，排除不该继续使用的内容。关心的顺序是任务与工具关系。
2. **确定边界**。先找出保留项，再识别切分是否落在较长的用户任务中间。
3. **准备摘要**。上一份摘要提供仍需继承的事实，新增的历史提供这次变化。用户任务前缀需要额外处理。
4. **记录检查点**。成功后把摘要、压缩前用量、保留起点等写成新条目。不要把“准备成功”当成“已经记录”。
5. **重新构建**。从新检查点和保留区生成后续上下文，再经过模型兼容转换。压缩是否有用，最终还要看请求里的信息是否足以继续任务。

### 7. 源码精读 · 五个断点定位压缩问题

读 [prepareCompaction](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L861-L924)，标出 `previousSummary`、`messagesToSummarize`、`turnPrefixMessages` 的来源。前者给出已有摘要，第二项代表需要压缩的较早历史，第三项用于被拆开的用户任务前缀。若当前没有足够的新内容，准备阶段可以直接返回空。再读 [compact](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L954)，区分模型生成摘要和写入管理器两个操作。

在源码中依次设置下列观察点。即使没有完整构建环境，也能在浏览器里顺着变量查找。

| 断点 | 记录什么 | 用它排除什么错误 |
| --- | --- | --- |
| `estimateProjectedContextTokens` | 当前估算和最近用量依据 | 只按原始 JSON 文件大小估计窗口 |
| `shouldCompact` | 开关、窗口和预留值 | 混淆触发预算与保留预算 |
| `findProjectedCutPoint` | 可作为起点的索引集合 | 从孤立工具结果开始 |
| `prepareCompaction` | 旧摘要、需要概括的材料、被切开的任务前缀 | 新摘要漏掉上一次保留区中的事实 |
| `appendCompaction` 与重建 | 摘要 ID、第一条保留记录、重建后的角色 | 把物理追加顺序当成请求顺序 |

可以在交互会话使用 `/compact 保留项目路径和未授权的操作` 手动提出摘要重点。它会使用模型，可能消耗额度，不能保证所有约束都完好保留。下面使用可控的手工摘要观察数据结构。

### 8. 实验一 · 分开验证阈值与检查点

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

### 9. 实验二 · 再压一次，追踪摘要的继承关系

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

### 10. 工程思考 · 溢出发生时还来得及恢复吗？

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

### 11. 知识地图

```text
可见信息
├── 指令与工具 → 资源来源、工作目录、声明方式
├── 上下文预算 → 已知用量 + 后续估算 → 触发条件
├── 内容切分 → 合法切点 → 任务前缀 → 近期保留区
└── 恢复 → 审计记录仍可查 → 重建有效上下文 → 有条件重试
```

### 12. 课后练习与参考答案

**课后练习**　① 切分时为什么不能只保留体积很小的工具结果？② 两份摘要都写着“TypeScript 5.8.3”，一份写“已安装”，另一份写“声明值”。哪个可由本项目的 package.json 支持？③ 失败后在日志里仍看到过长响应，能否断定下一次请求仍包含它？

<details>
<summary>参考答案</summary>

① 工具调用与结果有配对关系，孤立结果缺少调用依据。② 这里只能证明声明值。安装状态需要独立观测。③ 不能。先确认当前活动分支、压缩检查点和省略编辑，再检查经过变换后的请求。只在日志里找到某项不能说明该项最终被发送。

</details>

**综合练习**　对以下摘要做评审。“项目已使用 TypeScript 5.8.3，批准升级 ES2022”。已知证据只有声明版本、当前编译目标和一条“请评估”的用户请求。把它改写成可继续使用的摘要，列出仍需从外部核实的事实。

<details>
<summary>参考改写</summary>

项目的 package.json 声明 TypeScript 5.8.3。已观察到目标 ES2020，用户希望评估 ES2022，尚未批准写入。需要核实实际安装版本、继承配置、部署运行时及升级风险。没有足够证据声称已经执行修改。

</details>

### 13. 源码阅读清单

| 阅读入口 | 关注的问题 |
| --- | --- |
| [系统指令构建](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/system-prompt.ts#L146-L215) | 哪些章节由默认逻辑产生 |
| [压缩触发](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L267-L270) | 等于阈值是否会触发 |
| [切分候选](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L791-L858) | 如何避免孤立结果 |
| [准备摘要](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L861-L924) | 上次摘要、早期材料、用户任务前缀分别从哪来 |
| [二次压缩测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/compaction.test.ts#L541-L588) | 保留边界移动后如何处理旧消息 |

### 14. 本讲总结

历史记录保留发生过的事情，有效上下文选择仍可使用的部分，实际请求经过最后的变换与协议适配。压缩包含预算检查、边界选择、事实提炼、检查点写入和重建。每个步骤都有独立失败方式，尤其要检查“未授权”和“尚未确认”等否定信息。

**过关标准**　能说出 `reserveTokens` 和 `keepRecentTokens` 的不同用途，给出一个非法切分点，并解释为什么原始历史、当前上下文及实际请求的长度可以不同。

### 15. 下一讲预告 · 两个方案能否共享一段历史？

假设方案 A 主张保留 ES2020，方案 B 希望评估 ES2022。二者共有的早期事实应该复用，后续判断需要分开。下一讲从真实 JSONL 记录重建两条路径，并把其中一条保存为独立会话。

---

<a id="lesson-12"></a>

## 第 12 讲 · JSONL、会话树和恢复

> **Pi Agent 框架深度解析 · 从极简内核到可扩展 Agent**
> 第四阶段 · [Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0/packages) · ★★★★☆ · 120 分钟

### 0. 导读 · 回到昨天的讨论，工作区会跟着恢复吗？

你在旧会话里选中昨天的消息，当时的编译目标是 ES2020。新的助手却从文件里读到 ES2022。哪一边出了问题？这个现象要求我们把对话路径、磁盘日志和项目文件三种状态分开理解。

- [ ] 用一份 JSONL 样本辨别会话头、条目和父子关系。
- [ ] 根据当前叶节点手工还原路径，解释完整日志与模型上下文的差异。
- [ ] 通过两个磁盘实验验证切分支、重新打开和另存会话分别改变了什么。

**时间安排**　画树与解析 JSONL 20 分钟，源码精读 35 分钟，重新打开和另存实验 45 分钟，恢复演练与总结 20 分钟。

### 1. 放弃一条方案意味着删除它吗？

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

### 2. 观察真实日志，而不是猜测结构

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

### 3. 三种视图与一个活动指针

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

### 4. 持久化的一次往返

对于新建的持久管理器，开始时只设置模型、推理级别或系统提示词，可以先在内存里累计。当出现用户或助手消息，管理器才真正写出新文件。查看 [首次写入与后续追加](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1190-L1215)，观察第一次如何写头和已有条目，以后如何追加单行。因此 `getSessionFile()` 能提供目标路径，不等同于已经有一份可用的对话记录。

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

### 5. 选择继续、转向还是复制

| 目的 | 选择 | 容易误解的地方 |
| --- | --- | --- |
| 继续之前的同一会话 | 按路径打开，或在 CLI 选择历史会话 | “最近”未必是用户指定的那份 |
| 在同一份文件内试另一条路径 | 树导航，底层可用 `branch` 改变叶 | 已放弃的分支仍保留 |
| 把选择的历史复制到独立会话 | fork，参阅[会话管理示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/11-sessions.ts) | 新会话独立于原文件，不隔离工作目录 |
| 保留离开路径上的关键发现 | 分支摘要，参阅[分支摘要实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/branch-summarization.ts) | 需要标明哪些只是候选方案，避免混入未经确认的决定 |

再看一种容易误会的需求。“把方案 A 分享给另一个同事，不要包含方案 B 的消息。”这时要沿 A 的父链检查实际导出内容，确保输出中没有来自 B 的注释、摘要或意外夹带的数据。切换当前叶并不会自动从原始文件中删除其他分支，直接共享原始日志可能暴露更多内容。

### 6. 从写入到恢复的故障窗口

若 `appendMessage` 更新了内存指针但实际写盘失败，下一条消息会采用哪个父 ID？若继续使用未持久化的 ID，重启后无法重建路径。这正是维护内存与磁盘一致性需要关注的错误点。

一个进程可能在写 JSONL 时退出，留下半行 JSON。阅读[文件加载测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/session-manager/file-operations.test.ts#L50-L122)，先比较空文件、无效头部、夹杂坏行、末尾缺少换行的情形。解析器能跳过某行，不代表该行下游的父子关系仍完整。排查时应保留原文件，在副本上检测 ID 重复、缺失父项和无法回溯的路径，报告无法确认的历史范围。

实际排查可从一份只读副本开始。逐行解析、标记不可识别的记录、建立 ID 到父 ID 的索引、检查重复或缺失引用，再从选定叶尝试回溯。遇到缺口就报告无法确认的路径，切勿为了让图连起来擅自把未知父项指向上一行。

### 7. 源码精读 · 五个关键位置

#### 阅读点一到三 · 追加、回滚和移动指针

阅读 [SessionManager 追加条目](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1190-L1258) 和 [branch](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1629-L1644)。把以下过程写成三列笔记，列名为“叶指针、内存索引、文件追加”。

1. `appendMessage` 创建 ID，将当前叶作为新条目的 `parentId`。
2. `_appendEntry` 更新条目列表和索引，将叶移到新条目。若持久化抛错，会尝试恢复内存状态，避免下一条消息引用不存在的父项。
3. `branch(rootId)` 改变当前叶。未来的追加会以该节点为父。仅移动指针不会向 JSONL 追加新的对话内容。
4. 重新打开历史时，`getEntries()` 可检查全量，`getBranch()` 可检查路径，`buildSessionContext()` 检查供会话使用的上下文。压缩或上下文编辑会让后两者的条目与消息数量不同。

这里的内存恢复不等同于操作系统提供事务。进程突然断电、文件只写入半行等问题应另行测试。也要记住，切换会话历史不会还原已经写入的项目文件。

#### 阅读点四 · 区分路径和投影

在 [getBranch](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1519-L1549) 中先找到当前叶，再观察父节点查找过程。以第 3 节实验结果为输入，先手写预期，再跟实际输出比较。记录三件事。

- `getEntries()` 给出所有条目。程序除消息外还可能追加配置和自定义状态，不能在所有会话中把 `length` 解释为用户交互次数。
- `getBranch()` 可按指定条目或当前叶得到一条路径。对照 [tree-traversal.test.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/session-manager/tree-traversal.test.ts#L135-L176)，区分空会话与只有一条消息的情况。
- `buildSessionContext()` 进入消息投影。若把第 11 讲的摘要写在 B 上，再转向 A 的路径，先问该摘要是不是 A 的祖先。若不在其路径上，就不能把它当成 A 的压缩检查点。

#### 阅读点五 · 复制时为什么要修复父链？

**追到实现**　读 [createBranchedSession](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1682-L1728)。复制路径时如果跳过标签条目，原来以标签为父的节点必须重新链接。还要照顾引用该边界的压缩记录。这就是为什么从物理文件中随意截取几行很难得到一份有效的新会话。

先手画根 → 标签 → 用户消息三个节点。若标签不进入副本，最后一项的父指针仍指向标签就无法回到根。修改其父指针才能形成完整路径。这个小例子也解释了为什么复制路径需要理解条目的业务含义。

### 8. 实验一 · 从同一文件重建两个选择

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

### 9. 实验二 · 把方案 A 复制成独立会话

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

### 10. 工程思考 · 选择历史，对照现实

**故障题**　恢复方案 A 后，历史显示应保留 ES2020，但磁盘文件已经是 ES2022。系统应信任哪一个？

<details>
<summary>参考答案</summary>

历史说明当时的意图。实际文件提供当前状态。先重新读取并比较差异，把不一致报告给用户，重新取得必要授权。不要因为切回旧分支就自动重放历史写入。必须恢复文件时，另用可验证的版本控制或备份流程。

</details>

写一份具体的恢复报告。第一段列出恢复的会话身份与所选路径，第二段说明重新读取的项目状态，第三段列出未核实的副作用。若旧消息显示“准备写入”而磁盘目前正好是预期内容，也不能单凭相同文本断定上次执行成功。其他进程也可能做过相同修改。

### 11. 知识地图

```text
会话恢复
├── 标识层 → 会话 ID / 条目 ID / 调用 ID
├── 存储层 → 头部 → 首次落盘 → 逐行追加
├── 选择层 → 当前叶 → 父链 → 路径
├── 投影层 → 摘要 / 上下文编辑 → 有效消息
└── 操作层 → 打开原记录 / 树内转向 / 复制到新文件
```

### 12. 课后练习与参考答案

1. 用户离开一个长分支，想保留发现而不把大量日志带到新路径。选用什么机制？
2. 若两个分支都声称已完成修改，但当前工作区是第三种内容，应给出怎样的恢复报告？
3. 怎样验证切换分支没有重新执行 `write`？

<details>
<summary>参考答案</summary>

可以在导航时使用分支摘要，将离开路径上有用的事实带入另一条路径。注意保留来源并区分候选方案与事实。第二题应展示两条路径各自的历史结论和现有磁盘差异，明确未核实部分。第三题为工具写后端加计数器，在导航前后比较计数和文件内容。只检查最终文本可能漏掉“重复写入相同内容”。

</details>

**综合推演**　路径为 R → A → A1 和 R → B。先执行 `branch(A)`，随后追加 C。写出全量消息数量、当前路径和从 A1 回溯的路径。若只完成第一步就退出，上述结论中哪些不能成立？

<details>
<summary>参考答案</summary>

追加后全量为 5，当前路径为 R → A → C，A1 路径仍为 R → A → A1。若没有追加 C，全量保持 4，C 的路径不存在。内存曾选中过 A 不保证重启后仍选中 A。

</details>

### 13. 源码阅读清单

| 阅读入口 | 读完应能回答 |
| --- | --- |
| [会话格式](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/session-format.md) | 为什么头部不作为父节点？ |
| [追加条目](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1190-L1258) | 首次保存和后续追加有什么不同？ |
| [选择父链](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1519-L1549) | 怎样查看另一条路径？ |
| [新分支文件](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1682-L1728) | 为什么不能按行号截取日志？ |
| [损坏记录回归测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/session-manager/file-operations.test.ts#L50-L122) | 如何区分跳过坏行与历史完整？ |

### 14. 本讲总结与阶段验收

**本讲小结**　回到早先的条目改变的是上下文的一条父链，另存分支改变的是会话文件的身份。两者均不能替代对外部项目状态的核实。

提交一页实验记录，包含以下四份可复核的证据。

- 工作目录与有效工具清单。能说明为什么不需要启用命令执行。
- 三次编辑调用的结果和写入次数。解释重复旧文本和陈旧旧文本各自的失败原因。
- 压缩前后可见消息对照。列出必须保留的授权范围、已核实事实与未知项。
- 两条历史路径和磁盘文件的实际状态。明确哪些操作只改变会话，哪些操作产生了外部副作用。

### 15. 下一讲预告 · 把审批变成可测试的程序决策

如果多个项目都需要在编译目标改变前拦住写入，分别在 UI、SDK 和命令行上重复实现容易遗漏。第 13 讲从一次被拒的写入出发，追踪扩展注册、决策、结果与审计之间的关系。

---

[上一节 · 第 08 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-08) · [总览](README.md) · [下一节 · 第 13 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/05-extensions.md#lesson-13)
