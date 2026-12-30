# 第五阶段 · 给 Pi 加上团队工作流

> Pi v1.12.0 · 第 13–14 讲 · 4 小时。继续跟踪 TypeScript 升级评估。编辑者提出把 `target` 从 ES2020 改为 ES2022，审查员需要核对部署环境。产品要求任何修改均先取得批准，拒绝也要留下审计记录。

本阶段的核心问题是**什么位置能看到信息，什么位置能影响执行**。两者很容易混淆。两个必修实验沿用第四阶段的 Node.js 22.19+ 和独立 npm 实验目录，无需真实模型。单独学习时先在空目录执行 `npm init -y` 和 `npm install --ignore-scripts --save-exact @earendil-works/pi-coding-agent@1.12.0`。

<a id="lesson-13"></a>

## 第 13 讲 · Extension 的生命周期与控制边界

**本讲目标**　能说清扩展的注册、绑定和调用顺序，并编写审批、审计和用量观察三个扩展。用 15 分钟拆解需求、30 分钟追源码、55 分钟实验、20 分钟验证异常路径。

### 1. 一个看似合理的错误方案

假设你在 `tool_execution_end` 事件到达时才询问「允许修改 tsconfig.json 吗？」此时即便用户回答“不”，写操作也可能早已完成。把同一个问题移到 `tool_call`，你就有机会阻止工具执行。

再看审计。如果只在 `tool_result` 记录日志，用户拒绝的那些调用恰好可能漏记。审批要早于副作用，审计则要覆盖正常和异常的收尾。

| 要解决的事 | 选用接口 | 观察或控制的对象 |
| --- | --- | --- |
| 用户主动查看审计统计 | `pi.registerCommand` | 输入命令直接进入处理函数 |
| 让模型按需调用编译目标检查器 | `pi.registerTool` | 工具名称、参数契约、执行函数 |
| 运行前补充本次检查规则 | `before_agent_start` | 本次运行使用的提示和额外消息 |
| 只为下一次请求调整消息 | `context` | 请求上下文中的对话消息 |
| 决定是否允许调用 | `tool_call` | 输入参数和阻止结果 |
| 调整返回内容 | `tool_result` | 已经产生的执行结果 |
| 记录每次调用的终态 | `tool_execution_end` | 调用 ID、错误标志、耗时等 |

### 2. 从注册到收尾

一个独立扩展文件通常默认导出工厂函数，接收 `ExtensionAPI`。工厂运行时注册处理器。相应事件到来时，Pi 才执行处理器。两个示例分别演示工具注册与宿主传入扩展工厂。 [工具注册说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/extensions.md#L73-L106) · [SDK 内联扩展](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/06-extensions.ts)

1. **发现和加载**　资源加载器根据配置和信任决策发现扩展，也可以像本讲一样由宿主直接传入工厂。打开 [loader.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/loader.ts#L310)，观察注册工具时保存了什么。
2. **绑定**　SDK 的 `session.bindExtensions({})` 完成会话侧绑定并发出 `session_start`。没有交互界面时不要假设能弹出确认框。
3. **分发**　阅读 [emitToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/runner.ts#L1262-L1281)。处理器依次执行，遇到 `block` 立即返回。因此，若审计只依赖排在审批之后的 `tool_call`，同样可能漏记录。
4. **重载和释放**　扩展重新加载后，旧的闭包、旧订阅和旧会话上下文不能继续当作当前实例。需要跨会话保留的状态要单独设计持久化。纯内存计数器适合局部实验。

```mermaid
flowchart TD
    A[tool_execution_start] --> B{工具存在且参数合法}
    B -->|否| F[tool_execution_end]
    B -->|是| C{tool_call 允许执行}
    C -->|阻止| F
    C -->|允许| D[execute 与可选进度]
    D --> E[tool_result]
    E --> F
```

上图只保留一条正常路径和两条提前返回路径。对照[官方事件顺序](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/extensions.md#L361-L369)，`tool_execution_start` 并不能证明工具函数跑过。`durationMs` 可能为 0，缺失才表示该调用没有运行 `execute`。并发时，执行完成事件可按完成顺序到达，关联调用要使用 `toolCallId`。嵌套工具还可能携带 `parentToolCallId`。

### 3. 动手接入三个扩展

将下列内容保存为 `13.mts`，在已安装 SDK 的实验目录运行 `node 13.mts`。预测屏幕上会显示 0、1 还是 2。

**实验设计**　使用真实的扩展注册和事件分发，手工注入两条特定事件，避开模型与磁盘写入。第一条验证无 UI 时审批阻止，第二条验证审计。两条事件之间的自动调度在本实验之外。这里使用的 `session.extensionRunner` 为固定版本的底层测试入口，应用接入优先使用工厂与订阅接口。

```typescript
import assert from "node:assert/strict"
import { mkdtemp } from "node:fs/promises"
import { join } from "node:path"
import { tmpdir } from "node:os"
import {
  createAgentSession, DefaultResourceLoader, SessionManager,
  type ExtensionAPI
} from "@earendil-works/pi-coding-agent"

const records: string[] = []
function gate(pi: ExtensionAPI) {
  pi.on("tool_call", async (event, ctx) => {
    if (event.toolName !== "edit" && event.toolName !== "write") return
    const ok = ctx.hasUI &&
      await ctx.ui.confirm("修改文件", JSON.stringify(event.input))
    if (!ok) return { block: true, reason: "未批准修改" }
  })
}
function audit(pi: ExtensionAPI) {
  pi.on("tool_execution_end", e => {
    records.push([e.toolCallId, e.toolName, e.isError, e.durationMs ?? "未执行"].join(" "))
  })
  pi.registerCommand("audit-count", {
    description: "展示本次加载后的调用条数",
    handler: async () => { console.log(records.length) }
  })
}
function meter(pi: ExtensionAPI) {
  let tokens = 0
  pi.on("message_end", e => {
    if (e.message.role === "assistant") tokens += e.message.usage.totalTokens
  })
  pi.on("agent_settled", () => { console.log("助手累计", tokens) })
}

const cwd = await mkdtemp(join(tmpdir(), "pi-hooks-"))
const agentDir = join(cwd, "agent-data")
const loader = new DefaultResourceLoader({
  cwd, agentDir, extensionFactories: [gate, audit, meter]
})
await loader.reload()
const { session } = await createAgentSession({
  cwd, agentDir, resourceLoader: loader, sessionManager: SessionManager.inMemory(cwd)
})
try {
  await session.bindExtensions({})
  const runner = session.extensionRunner
  const verdict = await runner.emitToolCall({
    type: "tool_call", toolCallId: "c1", toolName: "write",
    input: {path: "tsconfig.json", content: "{}"}
  })
  assert.equal(verdict?.block, true)
  assert.equal(records.length, 0)
  await runner.emit({
    type: "tool_execution_end", toolCallId: "c1", toolName: "write",
    result: {content: []}, isError: true
  })
  assert.deepEqual(records, ["c1 write true 未执行"])
  await session.prompt("/audit-count")
} finally {
  session.dispose()
}
```

**观察结果**　命令输出 `1`。如果只调用 `emitToolCall`，已经取得阻止结论，但模拟的完成事件还没到，记录应当为 0。第二次注入后，完成事件只记一条。`session.prompt("/audit-count")` 被扩展命令直接处理，没有请求模型。`meter` 已注册，实验没有产生助手响应，用量累加路径需要另外验证。

**扩展练习**　把 `toolName` 换成 `read`，相应输入改为 `{path: "tsconfig.json"}`。断言 `verdict?.block` 不为真。再分别注入 `durationMs: 0` 和省略 `durationMs` 的结束事件，核实记录能区分“运行极快”和“未执行”。不要在审计记录中输出文件正文、完整参数或认证数据。

### 4. 怎么验证用量统计？

先定义计量口径。上面的 `meter` 只统计这一工厂实例看到的助手完成消息中的 `totalTokens`。设两条完成消息分别为 120 和 90，期间展示了 17 次文本增量。计数应该是 210，不受增量次数影响。若把累计使用量放在 `message_update` 中反复相加，会造成重复计费的假象。

再查看 [getSessionStats](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L4457-L4507)。会话统计扫描存储条目，还可能包含工具带回的用量、摘要、独立用量记录和其他分支。比较两边之前，先统一统计区间、分支范围和用量来源。终端显示的上下文窗口占用量又是第三个问题，它关心下一次请求的上下文规模。

**实操题**　给 `meter` 的助手消息处理分支新增独立纯函数。以两次完成、一次非助手消息、两次结束通知为输入，确认总量只增加两次。若希望按次显示，先定义按低层 run 还是会话级任务重置计数，明确自动重试计入哪一边。

### 5. 工程边界与验收

本讲只守住 `edit` 和 `write` 两个工具名。命令执行、其他扩展直接访问文件、外部服务产生的修改都需要独立控制。根据[官方安全模型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/security.md)，扩展在 Pi 进程内执行，安装陌生扩展前应审核代码。实际敏感工作还需要限制进程权限和可访问资源。

审批时应展示足够核实目标的差异，绑定具体操作、目标和版本。本例为了讲清处理流程仅展示合成参数。若多个处理器可能改变调用参数，要再核实用户批准的内容与最终执行内容一致。参阅 [tool_call 的参数变更约定](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/extensions.md#L973-L990)。

<details>
<summary>复盘题 · 审批日志有拒绝记录，但项目文件仍然发生变化，需要检查什么？</summary>

先按调用 ID 检查拒绝的是哪次操作，是否有同一批次的其他调用、另一条写入路径、嵌套调用或外部进程。对照磁盘差异与执行时序。拒绝一项调用只能说明这条受控路径的决策，无法证明工作区全局只读。再用真实运行链路中的文件操作计数器验证被拒调用没有进入写入后端。

</details>

**验收**　交付一张钩子顺序图、一次无 UI 拒绝记录和一次成功记录的对照。能区分注入事件测试与真实端到端证据，解释为什么不应使用 `tool_result` 统计所有尝试。

**下一讲**　审批处理的是控制权，评审还需要团队流程和外部事实。接下来把操作指南、模板、MCP 工具与审查员放到合适的位置。

<a id="lesson-14"></a>

## 第 14 讲 · Skills、MCP、能力分发与子 Agent

**本讲目标**　能为不同需求选择扩展机制，验证技能按需加载，设计一个只读审查流程。用 15 分钟选择机制、30 分钟读源码、30 分钟技能实验、30 分钟系统设计、15 分钟复盘。

### 1. 把一个需求分成五份

团队要求每次申请改变编译目标时，都查询 TypeScript 声明、读取编译配置、对照部署平台能力，再由独立审查员提出意见。若所有步骤都写进系统提示词，每次无关请求也要携带这些内容。更重要的是，文本很难保证每个动作按规定执行。

| 需求 | 机制 | 示例 |
| --- | --- | --- |
| 快速输入重复提问 | Prompt Template | `/review-target ES2022` |
| 指导模型按团队步骤收集证据 | Skill | `target-review/SKILL.md` |
| 对实际操作执行限制 | Extension | 第 13 讲的审批处理器 |
| 查询其他系统中的权威数据 | MCP | 读取部署环境支持矩阵 |
| 独立开展一次只读审查 | 子 Agent 扩展 | 返回有版本标记的报告 |

### 2. 从模板到技能

在一个专用教学包的 `prompts/review-target.md` 中写下以下内容。文件名决定命令名。

```markdown
---
description: 评估 TypeScript 编译目标的变更风险
---
评估把当前编译目标改为 $1 的风险。先给证据，不修改文件。
```

输入 `/review-target ES2022` 时，模板把 `$1` 展开成参数，形成用户消息。模板本身没有访问数据库或修改文件的函数。扩展命令与模板重名时需检查处理优先级。参见[模板规则](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/prompt-templates.md)。

再把完整团队流程保存为 `skills/target-review/SKILL.md`。技能目录还能放参考文档、脚本和样例，文件路径建议相对技能目录书写。

```markdown
---
name: target-review
description: 评估 TypeScript 编译目标升级时的构建和部署兼容性风险。
---

# 编译目标评审

1. 读取 package.json，分别报告声明范围和已核实的实际版本。
2. 阅读 tsconfig.json，若存在 extends，标明还需解析哪些继承配置。
3. 查询目标运行环境的兼容性记录，记录来源与版本。
4. 给出通过、拒绝或未知。缺失证据时保留未知，不改写文件。
```

对照 [loadSkillsFromDir](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/skills.ts#L162-L174) 和 [formatSkillsForPrompt](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/skills.ts#L364-L395)。前者发现技能文件，后者将可见技能的名称、描述和位置编成目录。正文按需读取。描述越具体，越容易在正确时机匹配。需要主动指定时可用 `/skill:target-review 评估 ES2022`。若配置 `disable-model-invocation: true`，技能不再参与自动发现提示，仍可显式调用。参阅[技能说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/skills.md#understand-how-skills-load)。

### 3. 动手证明提示里只有目录

保存为 `14.mts`，执行 `node 14.mts`。将“仅报告证据”用作正文标记，避免用名称测试，因为名称在目录和文件名中都能找到。

```typescript
import assert from "node:assert/strict"
import { mkdir, mkdtemp, writeFile } from "node:fs/promises"
import { join } from "node:path"
import { tmpdir } from "node:os"
import { loadSkillsFromDir, formatSkillsForPrompt } from "@earendil-works/pi-coding-agent"

const dir = await mkdtemp(join(tmpdir(), "pi-skills-"))
const folder = join(dir, "target-review")
await mkdir(folder)
const body = [
  "---", "name: target-review",
  "description: 评估 TypeScript 编译目标升级的兼容性风险。",
  "---", "仅报告证据。检查运行环境是否支持新目标。"
].join("\n")
await writeFile(join(folder, "SKILL.md"), body)
const {skills} = loadSkillsFromDir({dir, source: "project"})
const catalog = formatSkillsForPrompt(skills)
assert.equal(skills.length, 1)
assert.match(catalog, /target-review/)
assert.doesNotMatch(catalog, /仅报告证据/)
console.log(skills[0].name, "catalog OK")
```

预期输出 `target-review catalog OK`。本实验验证的是 SDK 的发现与格式化函数，不包含模型对技能的选择。若想验证模型是否读到正文，还须观察读取工具结果或显式调用后展开的消息。

**故障实验**　移除 description 再扫描，检查返回对象中的 `diagnostics` 和 `skills`。对照[缺失描述的测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/skills.test.ts#L77)。恢复描述，再把 `disable-model-invocation: true` 放进前置元数据中。此时可发现的技能与对模型可见的目录项数量应出现差异。请分别解释“文件未发现”“已发现但未展示”“已展示但模型未读取”三种状态。

### 4. 给模型新增可执行能力

设团队有一份固定部署基线，实验数据规定演示环境仅验证过 ES2020。我们先通过自定义工具返回明确的“未知”，再把查询改成外部服务。以下是可嵌入扩展的完整工厂，参数形状由 TypeBox 定义。在本阶段的实验目录执行 `npm install --ignore-scripts --save-exact typebox@1.3.27`，再将下面的工厂保存为 `capability.mts`。

```typescript
import { Type } from "typebox"
import { defineTool, type ExtensionAPI } from "@earendil-works/pi-coding-agent"

export default function capability(pi: ExtensionAPI) {
  pi.registerTool(defineTool({
    name: "check_target",
    label: "检查部署基线",
    description: "查询演示环境已验证的编译目标",
    parameters: Type.Object({ target: Type.String() }),
    async execute(_id, {target}) {
      const status = target === "ES2020" ? "verified" : "unknown"
      return {
        content: [{type: "text", text: JSON.stringify({ target, status })}],
        details: {source: "demo-v1", status}
      }
    }
  }))
}
```

`defineTool` 保留 TypeScript 参数推断，`registerTool` 注册定义。模型通过 `content` 获得可见信息，应用可以用 `details` 展示附加信息。如果证据来源也必须让模型引用，应把来源一并写入 `content`。这里只演示查表，不足以判断实际运行环境的兼容性。[官方工具注册说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/extensions.md#L73-L106)

### 5. 将外部查询接入 MCP

MCP 规定客户端与外部服务如何发现工具、交换参数和结果。Pi 支持本地 stdio 和可流式传输的 HTTP 连接。若将 `check_target` 移到一个名为 `platform` 的 MCP 服务，就要区分三个问题。

1. **能连接吗**　是否启动了服务？配置、认证、超时是否正确？
2. **能发现吗**　是否公布了 `check_target`？它以什么方式暴露给模型？
3. **能信任结果吗**　它提供了哪个平台、哪个版本、哪次查询的证据？

下面只展示配置结构。`example.invalid` 是不可用的占位域名，不需要复制运行。本例显式隐藏整台服务，再单独直接展示检查能力。

```json
{
  "mcpServers": {
    "platform": {
      "url": "https://example.invalid/mcp",
      "exposure": "hidden",
      "toolExposure": { "check_target": "direct" }
    }
  }
}
```

Pi 会以 `mcp__platform__check_target` 这样的名称登记工具。请把第三方结果视作数据，不能让返回文本自行批准写入。项目级 `.pi/mcp.json` 与用户级配置的差异见[官方 MCP 配置说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/mcp.md#configure-servers)。

| 暴露方式 | 模型如何使用 |
| --- | --- |
| `direct` | 通常直接获得工具声明，适合少数高频工具 |
| `deferred` | 用 `tool_search` 发现匹配项，供下一次模型请求使用 |
| `codemode` | 默认方式，通过 codemode 脚本发现与调用 |
| `hidden` | 已注册但不可调用，可对个别工具另设规则 |

**关键差异**　CLI 将 MCP、codemode、工具搜索作为内建扩展加载。SDK 宿主需要选择相应的扩展工厂，装入 `DefaultResourceLoader`，执行 `reload()`，创建会话并 `await session.bindExtensions({})`。连接在会话启动时开始，仍需检查服务就绪与实际工具结果。逐行阅读 [14-codemode-mcp.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/14-codemode-mcp.ts) 和[暴露策略说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/mcp.md#control-tool-exposure)。若服务明明已连接却未直接出现在工具清单里，先检查暴露方式。

### 6. 用子 Agent 扩展组织审查

独立审查值得付出的成本是额外模型请求、等待和取消管理。单次静态查表可直接调用工具。如果任务涉及解释配置继承、核对多个部署环境、独立检查编辑者的假设，可以将审查委派给只读取证的子任务。

阅读 [子 Agent 官方扩展示例](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/extensions/subagent/index.ts#L498) 和[进程生命周期测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/subagent-extension.test.ts#L248-L306)。这里的子任务由扩展创建。子进程发出一条请求工具的助手消息时，它可能仍需等待工具执行和下一次模型响应。父任务不能在第一条助手消息后直接宣告成功，还要处理进程退出、取消、错误和结果内容。

```mermaid
sequenceDiagram
    participant P as 父任务
    participant R as 只读审查员
    participant M as 平台查询服务
    P->>R: 发送快照版本 v7、候选目标与证据范围
    R->>M: 查询 ES2022 的验证状态
    M-->>R: unknown
    R-->>P: base=v7，状态未知，缺少运行环境证明
    P->>P: 比对当前版本和审查状态
    P-->>P: 保留未知，停止写入
```

**纸面演练**　用两个角色模拟父任务和审查员。预先准备快照 v7 与候选变更。审查员只收到必要的文件片段，不能调用写入工具，也不继承无关凭据。父任务保存实际授权状态，按下表逐条回放。

| 当前版本 | 审查依据 | 结果 | 父任务行为 |
| --- | --- | --- | --- |
| v7 | v7 | 已验证 | 展示证据和候选差异，仍需独立审批 |
| v8 | v7 | 已验证 | 审查过期，重新取证 |
| v7 | v7 | 服务超时 | 报告未知，禁止自动写入 |
| v7 | v7 | 审查被取消 | 结束等待，忽略迟到结果 |

这些规则是本项目的设计约定。实际隔离还要控制子进程能访问的目录、网络和环境变量。单独设置“只读”角色提示不足以建立系统权限边界。

### 7. 打包与验收

把资源收拢为一个本地教学包。可用约定目录，也可在包的 `package.json` 内通过 `pi` 字段显式列出资源。对照[官方打包格式](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/packages.md#create-a-package)。团队密钥和实际服务配置留在各自环境中。

```text
target-review-kit/
├── package.json
├── extensions/
│   ├── gate.ts
│   └── capability.ts
├── skills/target-review/SKILL.md
└── prompts/review-target.md
```

**动手任务**　将第 13 讲的 `gate` 单独导出为 `gate.ts` 的默认工厂，将本讲的 `capability.mts` 另存为 `extensions/capability.ts`，放好模板和技能。不要把第 13 讲的临时目录创建和模拟事件注入代码打包进去。检查目录发现结果和工具名；在独立环境用允许、拒绝、未知三种结果回放。若切换到 MCP 后端，避免同时提供两套同名但来源不同的检查结果。

<details>
<summary>复盘题 · 为什么“已注册”“模型知道”“模型调用成功”“有权写入”不能互相替代？</summary>

注册只说明运行时有这项能力。描述如何暴露决定模型能否发现。实际调用还依赖连接、有效参数和权限。返回的证据可能过期或缺失。即使事实已经核实，是否允许修改仍由独立授权策略决定。

</details>

**阶段交付**　提交一份包括技能、模板、审批和检查工具的包结构图，一份已知、未知、过期和取消的决策表，以及审计片段。说明哪些结论由真实 SDK 验证，哪些只在教学数据或纸面演练中成立。

**下一阶段**　现在有了运行机制、会话与扩展，接下来把这些事件转化成操作者能理解的终端反馈，并在毕业项目中验证完整工作流。

---

[上一节 · 第 12 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-12) · [总览](README.md) · [下一节 · 第 15 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/06-project.md#lesson-15)
