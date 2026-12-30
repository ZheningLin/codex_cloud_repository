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

**本讲目标**　能从 CLI 或 SDK 追踪到同一条运行路径，指出从哪里恢复消息、从哪里装入工具，以及宿主何时可以结束等待。安排 15 分钟画边界、35 分钟读源码、50 分钟实验、20 分钟复盘。

### 1. 从一个产品需求开始

你正在写一个项目检查面板。用户选中工作区，点击「检查 TypeScript」，面板开始显示进度。第一次请求遇到临时错误，随后自动恢复。面板却在第一次错误时就停止转动，用户又点了一次。

这里有两个生命周期。底层 `Agent` 完成一次运行时，应用仍可能处理恢复工作。`AgentSession` 协调用户输入、配置、历史、工具、扩展和恢复过程，宿主需要观察这一层才能决定何时结束等待。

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

从宿主角度看，`createAgentSession` 是装配入口。通过它创建的会话可以在进程内直接调用。需要另一个进程来控制时，RPC 可以通过标准输入输出交换命令与事件。只想在流水线里消费一次执行记录，可以用 JSON 模式。三种方式主要改变的是控制与数据传递方式。

### 2. 精读初始化的三个时刻

打开 [sdk.ts 的工厂入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L192-L211)。先忽略各个默认值，只追 `cwd`、`agentDir`、`sessionManager` 三个变量。

| 变量 | 解决的问题 | 传错后的症状 |
| --- | --- | --- |
| `cwd` | 选择项目目录，影响相对文件路径和项目资源查找 | 读到了宿主自己的 package.json |
| `agentDir` | 选择 Pi 用户级配置所在目录 | 发现意料之外的设置或凭据配置 |
| `sessionManager` | 选择历史和当前叶节点 | 新任务看到了旧项目的消息 |

在 [创建 Agent 和 AgentSession 的代码](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/sdk.ts#L396-L467) 中，找出 `existingSession.messages`、`streamFn` 和 `new AgentSession`。第一项来自管理器重建的会话上下文，第二项把实际的模型通信注入内核，第三项把内核与资源管理器等组合起来。此处初始化的 `tools: []` 只是一个中间状态。最终工具集合要看会话装配后的 `getActiveToolNames()`。

最后看 [prompt 的前置检查](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2280-L2310) 和 [会话的运行与收尾](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L2037-L2082)。把下面三段用笔连起来。

1. `_preparePrompt` 会处理输入。扩展已经消费输入时，这条输入不一定会触发模型。
2. 模型与认证检查之间存在 `await`。等待期间另一个输入可能已经开始运行，所以这里再次检查 `isStreaming`。正在运行时，需要明确选择 steering 或 follow-up，否则输入可能被拒绝。
3. `_startRun` 交给 `agent.prompt`，在满足后续条件时调用 `agent.continue()`。收尾会发出 `agent_settled`。该事件说明没有自动后续工作，业务是否成功还要结合中止、错误和检查结果。

**读码问题**　为什么不能只在进入函数时判断一次空闲？想象请求 A 在等待认证，请求 B 先完成认证并启动。此时 A 恢复执行，进入函数时观察到的空闲状态已经过期。这是异步代码中的时序问题，即使没有两个操作系统线程，也会发生。可对照[并发提交测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/agent-session-concurrent.test.ts)。

### 3. 动手创建一次可检查的会话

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

**预测与观察**　应看到 `ready [ 'read' ]`。没有调用 `prompt`，因此不会产生完整的模型运行轨迹。`manager.getSessionFile()` 为 `undefined` 只意味着这次会话不保存历史文件。会话仍会初始化配置和模型运行时；内存管理器不能隔离文件系统。

将 `tools` 改为 `["read", "ls"]`，先保留原断言。观察差异后，把断言改为比较两个名称的集合。再思考如果你选择 `cwd` 时只把路径传给管理器，没有传给 SDK 工厂，相对路径应该由谁解析。回到 [官方工具配置示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/05-tools.ts) 查证。

### 4. 选做一次真实请求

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

### 5. 课后检查

**故障题**　切换项目后面板不再更新，但新请求在后台正常运行。先检查哪一层？

<details>
<summary>参考分析</summary>

若使用 AgentSessionRuntime 切换会话，运行时会替换活动 AgentSession。注册于旧实例的监听器不会自动订阅新实例。确认实例身份，释放旧订阅，再向新会话注册。可查阅 [SDK 生命周期说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/sdk.md#session-lifecycle)。另一个常见误判是把没有文本增量当作没有事件，应同时记录工具和运行事件。

</details>

**过关标准**　画出实例所有权和事件方向，能说明为什么要在提示前订阅、为什么要在 finally 释放，以及只观察 `agent_end` 可能漏掉什么。

**小结与下一讲**　现在知道工具是怎样进入会话的了。下一步进入工具内部，研究一行文字怎样变成对磁盘的修改。

<a id="lesson-10"></a>

## 第 10 讲 · Coding Tools 的读写边界

**本讲目标**　理解读写工具的不同契约，追到一次真实的 edit 算法，设计能证明写入次数和最终内容的实验。用 15 分钟预测风险、35 分钟跟踪源码、50 分钟写测试、20 分钟分析异常。

### 1. 为什么替换一段文本会很危险？

项目的编译配置如下。产品希望提高编译目标，同时保留说明字段。

```json
{"compilerOptions":{"target":"ES2020"},"note":"ES2020"}
```

若直接替换所有 `ES2020`，说明字段也会变化。若猜测第一个匹配就是目标，字段顺序稍作调整就会出错。更稳妥的是先取得真实片段，选择能唯一定位的 `"target":"ES2020"`，检查目标后再改。

| 工具 | 输入和可观察结果 | 阅读问题 |
| --- | --- | --- |
| [read](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/read.ts#L232-L350) | 路径、行偏移、行数限制，返回文本或图片等内容 | 输出出现截断提示时，下一次从哪一行继续？ |
| [edit](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit.ts#L149-L221) | 单个路径与 `edits` 数组，返回修改信息和 diff | 两个替换能否覆盖同一段原文？ |
| [write](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/write.ts#L57-L87) | 路径和文件完整内容 | 若文件原先已有未纳入输入的字段，写完还在吗？ |
| [bash](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/bash.ts#L28-L43) | 命令与可选超时秒数 | 命令没有返回时谁限制持续时间？ |

`read` 的 `offset` 从 1 开始。先限定读取的区域，发现内容不完整时再继续。`write` 适合已知完整内容的场景。`bash` 的 `timeout` 以秒为单位，省略时没有默认超时时间。超时或取消也可能发生在某些外部操作已经生效之后。

### 2. 把一次 edit 拆成六步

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

在 [edit-diff.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit-diff.ts#L343-L405) 中注意，所有替换都基于同一份原文匹配。给定原文 `abc`，第一个替换把 `a` 变成 `x`，第二个替换若要求从 `xbc` 继续匹配，能成功吗？不能。第二项仍然需要在原始内容中找到目标。相邻改动如有重叠，应合并为一个替换。

工具契约要求提供准确且唯一的旧文本。实现会优先精确匹配，某些情况下还会进行规范化后的模糊匹配。不要把它当作严格的逐字节版本检查。若必须防止覆盖并发修改，宿主还需设计锁或版本条件。

再看 [edit.ts 的写入顺序](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/edit.ts#L190-L221)。为何先生成差异再写入？如果文件写完后才发现 diff 计算出错，模型可能误以为什么都没发生，继而重复提交。官方的[故障注入测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/edit-tool-diff-before-write.test.ts)让 diff 函数抛错，断言写入函数从未被调用。这个保障只覆盖该失败点，不能推导出任意写失败都能回滚。

### 3. 动手跑真实编辑器，替换文件后端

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

### 4. 并发、权限和成功判据

阅读[同文件写入队列](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/tools/file-mutation-queue.ts#L32-L85)。访问同一目标的变更要等待前面的操作释放，互不相交的目标仍可并行。队列使用进程内数据结构，其他程序写文件不受这张表约束。

考虑从「已读取」到「已验证」之间的四个问题。

1. **谁授权**　宿主只启用本次任务需要的能力，写入前确认具体路径和差异。不要把模型的文本承诺当成权限控制。
2. **谁隔离**　项目受信任只影响部分资源的加载决策。启用的工具与扩展仍然拥有进程可用的权限。对不可信工作区使用独立、低权限且只挂载必要文件的执行环境。见[官方安全说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/security.md)。
3. **谁确认副作用**　明确记录写入是否尝试、工具是否返回错误、再次读取看到什么。取消后若结果未知，先核对事实。
4. **谁检查业务含义**　有效 JSON 不代表编译或部署成功。`target` 影响生成代码所针对的语言级别，运行环境是否支持还需要独立验证。

<details>
<summary>复盘题 · 写入成功后读回仍为旧值，下一步是再执行一次吗？</summary>

先对比实际路径、工作目录、读写后端和时间顺序，确认是否读了缓存、是否有外部写入。实验里的计数器能证明写后端被调用几次，不能单独证明真实磁盘状态。在确认之前报告状态未核实，避免盲目重放。

</details>

**过关标准**　能用调用次数和文件内容证明只有 b 写入，解释为何只检查工具成功文本不够，并区别工具注册、审批和系统隔离。

**小结与下一讲**　现在工具能够产出证据了。若一次 `read` 返回几万字，下一轮究竟还应保留多少证据？

<a id="lesson-11"></a>

## 第 11 讲 · 系统指令、上下文预算与压缩

**本讲目标**　区分持久历史、有效上下文和模型请求，手算一次触发条件，验证压缩前后哪些事实仍可见。分配 20 分钟建模、35 分钟源码、45 分钟实验、20 分钟复盘。

### 1. 一个长会话里的短问题

第一个请求明确「只读，先评估」。接下来读了几份巨大的构建日志。用户最后问「现在可以直接改了吗？」如果我们只保留最近几条消息，早先的约束可能正好被裁掉。反过来，把日志全部发送又可能超过模型窗口。

先把三个观察位置分开。

| 位置 | 开发者要问的问题 |
| --- | --- |
| 持久会话条目 | 实际发生过什么？历史分支、摘要和原始记录还在吗？ |
| 活动分支的有效上下文 | 经过分支选择、压缩和上下文编辑后，下一次需要哪些信息？ |
| Provider 请求 | 经过指令组装、上下文转换和协议适配后，服务实际收到了什么？ |

[系统提示词生成器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/system-prompt.ts#L146-L229)负责组织指令、工具指南和项目资源。想知道某条项目规则从哪来，先检查工作目录和资源发现，再查 `session.systemPrompt`。技能列表可随上下文提供，技能正文按需加载。模型请求之前还存在两次变换。

```mermaid
flowchart LR
    A[当前消息] --> B[transformContext]
    B --> C[convertToLlm]
    C --> D[规范化请求上下文]
    D --> E[Provider 适配]
```

顺着 [streamAssistantResponse](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L391-L417) 看调用顺序，再看[应用层消息转换](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/messages.ts#L157)。第一步可以让扩展处理内部消息，第二步将可发送的内容转换为模型支持的形式。只打印一份内部数组不足以证明最终发送了哪些内容。

### 2. 手算一次触发条件

打开[压缩设置](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L126-L142)和 [shouldCompact](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L267-L270)。该函数在自动压缩开启时使用严格大于判断。手动调用 `session.compact()` 会直接发起压缩，不等待自动阈值。 [手动压缩入口](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L3031-L3046)

```text
触发阈值 = contextWindow - reserveTokens
触发检查为真 ⇔ contextTokens > 触发阈值
```

教学例子取窗口 100、预留 20，当前用量 80 时返回假，到 81 时返回真。`keepRecentTokens` 用于选择保留的近期内容，改变它不会直接改变上述阈值。源码的默认设置是预留 16,384，近期预算 20,000，实际运行应检查有效配置和具体模型。

用量取值也很重要。读[估算逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/compaction.ts#L166-L227)，关注最近可用的模型用量和之后新增的消息估算。字符数只能作近似。一次阈值检查通过，也不等于已经产生了可用摘要。

### 3. 为什么切分点不能任取？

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

### 4. 动手验证阈值和保留边界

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

**过关标准**　能说出 `reserveTokens` 和 `keepRecentTokens` 的不同用途，给出一个非法切分点，并解释为什么原始历史、当前上下文及实际请求的长度可以不同。

**小结与下一讲**　压缩改变了历史的使用方法。下一讲再改变历史的选择路径，看同一份文件如何支持两个方案并存。

<a id="lesson-12"></a>

## 第 12 讲 · JSONL、会话树和恢复

**本讲目标**　能够手工重建一条路径，区分树内导航、摘要与新会话，验证重启后没有误用另一条分支。用 20 分钟画树、35 分钟读源码、45 分钟动手、20 分钟验收。

### 1. 为什么时间顺序不够用？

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

### 2. 顺着一条消息读源码

阅读 [SessionManager 追加条目](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1190-L1258) 和 [branch](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/session-manager.ts#L1629-L1644)。把以下过程写成三列笔记，列名为“叶指针、内存索引、文件追加”。

1. `appendMessage` 创建 ID，将当前叶作为新条目的 `parentId`。
2. `_appendEntry` 更新条目列表和索引，将叶移到新条目；若持久化抛错，会尝试恢复内存状态，避免下一条消息引用不存在的父项。
3. `branch(rootId)` 改变当前叶。未来的追加会以该节点为父。仅移动指针不会向 JSONL 追加新的对话内容。
4. 重新打开历史时，`getEntries()` 可检查全量，`getBranch()` 可检查路径，`buildSessionContext()` 检查供会话使用的上下文。压缩或上下文编辑会让后两者的条目与消息数量不同。

这里的内存恢复不等同于操作系统提供事务。进程突然断电、文件只写入半行等问题应另行测试。也要记住，切换会话历史不会还原已经写入的项目文件。

### 3. 实验 · 关闭后重建两个选择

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

### 4. 选择哪种恢复操作？

| 目的 | 选择 | 容易误解的地方 |
| --- | --- | --- |
| 继续之前的同一会话 | 按路径打开，或在 CLI 选择历史会话 | “最近”未必是用户指定的那份 |
| 在同一份文件内试另一条路径 | 树导航，底层可用 `branch` 改变叶 | 已放弃的分支仍保留 |
| 把选择的历史复制到独立会话 | fork，参阅[会话管理示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/11-sessions.ts) | 新会话独立于原文件，不隔离工作目录 |
| 保留离开路径上的关键发现 | 分支摘要，参阅[分支摘要实现](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/compaction/branch-summarization.ts) | 需要标明哪些只是候选方案，避免混入未经确认的决定 |

**故障题**　恢复方案 A 后，历史显示应保留 ES2020，但磁盘文件已经是 ES2022。系统应信任哪一个？

<details>
<summary>参考答案</summary>

历史说明当时的意图。实际文件提供当前状态。先重新读取并比较差异，把不一致报告给用户，重新取得必要授权。不要因为切回旧分支就自动重放历史写入。必须恢复文件时，另用可验证的版本控制或备份流程。

</details>

### 阶段验收 · 一次有分歧的升级评审

提交一页实验记录，包含以下四份可复核的证据。

- 工作目录与有效工具清单。能说明为什么不需要启用命令执行。
- 三次编辑调用的结果和写入次数。解释重复旧文本和陈旧旧文本各自的失败原因。
- 压缩前后可见消息对照。列出必须保留的授权范围、已核实事实与未知项。
- 两条历史路径和磁盘文件的实际状态。明确哪些操作只改变会话，哪些操作产生了外部副作用。

**下一阶段**　如果团队希望所有项目在修改编译目标前都要确认，逐处改宿主代码会让规则散落各地。第 13 讲把这条规则放进扩展，并用拒绝路径验证它究竟能拦截什么。

---

[上一节 · 第 08 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/03-runtime.md#lesson-08) · [总览](README.md) · [下一节 · 第 13 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/05-extensions.md#lesson-13)
