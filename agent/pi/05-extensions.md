# 第五阶段 · 给 Pi 加上团队工作流

> Pi v1.12.0 · 第 13–14 讲 · 4 小时。继续跟踪 TypeScript 升级评估。编辑者提出把 `target` 从 ES2020 改为 ES2022，审查员需要核对部署环境。产品要求任何修改均先取得批准，拒绝也要留下审计记录。

本阶段的核心问题是**什么位置能看到信息，什么位置能影响执行**。两者很容易混淆。两讲的必修实验沿用第四阶段的 Node.js 22.19+ 和独立 npm 实验目录，无需真实模型。单独学习时先在空目录执行 `npm init -y` 和 `npm install --ignore-scripts --save-exact @earendil-works/pi-coding-agent@1.12.0`。

<a id="lesson-13"></a>

# 第 13 讲：Extension 的生命周期与控制边界

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第五阶段 · 给 Pi 加上团队工作流  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆

---

## 0. 本讲导读

**被拒绝的修改为什么没有出现在日志里？**

一名同事安装了审批扩展。用户拒绝写入 `tsconfig.json`，控制台没有报错，审计后台也没有这次尝试。同事据此判断“模型没有请求写文件”。这个结论怎么验证？

### 0.1 学习目标

完成本讲后，你应该能够独立完成以下任务。

- [ ] 通过注册、绑定、触发、释放四个时刻解释 Extension 的生命周期。
- [ ] 判断哪些事件可以阻止调用，哪些事件可以变换结果，哪些适合记录事实。
- [ ] 用两个离线实验分别验证拒绝、放行、审计和用量统计。
- [ ] 把调用 ID 从模型意图追踪到执行终态和审计记录。
- [ ] 解释耗时缺失与等于零的区别，以及注册顺序对审计覆盖的影响。
- [ ] 能区分手动注入的事件与工具调度器自动生成的记录。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 丢失拒绝记录的案例 | 10 min |
| 第二部分 | 扩展接口和生命周期 | 15 min |
| 第三部分 | 参数与审计目标 | 15 min |
| 第四部分 | 准入和结果事件 | 15 min |
| 第五部分 | 工厂、短路与回调源码 | 25 min |
| 第六部分 | 两轮事件回放及工程复盘 | 40 min |

---

# 1. 把审批、执行、审计三个动作拆开

假设你在 `tool_execution_end` 事件到达时才询问「允许修改 tsconfig.json 吗？」此时即便用户回答“不”，写操作也可能早已完成。把同一个问题移到 `tool_call`，你就有机会阻止工具执行。

再看审计。如果只在 `tool_result` 记录日志，用户拒绝的那些调用恰好可能漏记。审批要早于副作用，审计则要覆盖正常和异常的收尾。

先把用户的要求改写成三个独立的验收条件。第一，未经确认的写入尝试无法进入写后端。第二，拒绝的尝试有一条可关联的记录。第三，用户能查看自己的调用统计，即使此刻模型服务不可用。三项涉及的位置不同，一条“监听最后结果”的回调很难同时满足它们。

| 课堂案例 | 操作是否应执行 | 审计应看到什么 |
| --- | --- | --- |
| c1 试图写文件，当前没有审批界面 | 否 | 一条失败终态，明确阻止原因 |
| c2 读取配置，参数合法 | 可进入后续检查 | 若读取成功，一条成功终态 |
| c3 使用了不存在的工具名 | 否 | 工具无法使用的错误终态 |

本讲的最小审计器只记录 ID、工具名、错误标志和耗时。操作被阻止的具体原因还需要单独关联，留作课后扩展。

---

# 2. 选择正确的扩展接口

| 要解决的事 | 选用接口 | 观察或控制的对象 |
| --- | --- | --- |
| 用户主动查看审计统计 | `pi.registerCommand` | 输入命令直接进入处理函数 |
| 让模型按需调用编译目标检查器 | `pi.registerTool` | 工具名称、参数契约、执行函数 |
| 运行前补充本次检查规则 | `before_agent_start` | 本次运行使用的提示和额外消息 |
| 只为下一次请求调整消息 | `context` | 请求上下文中的对话消息 |
| 决定是否允许调用 | `tool_call` | 输入参数和阻止结果 |
| 调整返回内容 | `tool_result` | 已经产生的执行结果 |
| 记录每次调用的终态 | `tool_execution_end` | 调用 ID、错误标志、耗时等 |

第 09 讲的 `session.subscribe` 能看到运行进度。若在这个订阅回调里返回 `{block: true}`，能阻止写入吗？不能。运行时在具体决策点主动等待扩展钩子的返回值，普通通知订阅者没有这个决策接口。

对照下面两段伪代码，找出实际的分岔点。

```typescript
// 教学伪代码。通知只负责把过程展示出去
notify({type: "tool_execution_start", toolCallId: "c1"})

// 决策钩子由调度者等待并读取结果
const decision = await beforeToolCall({toolCallId: "c1", input})
if (decision?.block) return blockedResult(decision.reason)
return await execute(input)
```

如果审批界面关闭了怎么办？若调用可能写文件，需要明确默认策略。在本实验中无界面、未确认或用户拒绝都不允许继续。读取示例配置则可以继续进入后续检查。记住，“本处理器没有阻止”只代表通过这一个关口，后面的处理器或权限检查仍然可以拒绝。

这里还有一个容易忽略的区别。用户输入的 `/audit-count` 可以由本地命令直接处理，模型不需要理解它。`registerTool` 暴露的是模型可请求的能力，一次命令处理成功不会自动产生模型工具事件。监控时应把命令使用和模型工具调用分开记账。

---

# 3. 了解 Extension 在运行时的位置

```mermaid
flowchart TD
    I[扩展文件或内联工厂] --> L[DefaultResourceLoader]
    L --> R[会话中的 ExtensionRunner]
    A[Agent Loop] --> S[AgentSession]
    S <-->|调用前决策与执行后处理| R
    R --> H[事件处理器]
    R --> T[工具和命令定义]
    H --> U[可选 UI 能力]
    H --> D[审计与统计]
```

`ExtensionAPI` 是工厂拿到的注册与交互入口。`ctx` 是 Pi 在处理事件时提供的当前上下文。前者适合声明“我要处理哪些事件”，后者适合判断“这个事件发生时有没有可用界面”。不能在扩展打开的那一刻缓存一次 UI 状态，然后假设所有后续会话环境都相同。

一个独立扩展文件通常默认导出工厂函数，接收 `ExtensionAPI`。工厂运行时注册处理器。相应事件到来时，Pi 才执行处理器。两个示例分别演示工具注册与宿主传入扩展工厂。 [工具注册说明](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/extensions.md#L73-L106) · [SDK 内联扩展](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/06-extensions.ts)

1. **发现和加载**　资源加载器根据配置和信任决策发现扩展，也可以像本讲一样由宿主直接传入工厂。打开 [loader.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/loader.ts#L310)，观察注册工具时保存了什么。
2. **绑定**　SDK 的 `session.bindExtensions({})` 完成会话侧绑定并发出 `session_start`。没有交互界面时不要假设能弹出确认框。
3. **分发**　阅读 [emitToolCall](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/runner.ts#L1262-L1281)。处理器依次执行，遇到 `block` 立即返回。因此，若审计只依赖排在审批之后的 `tool_call`，同样可能漏记录。
4. **重载和释放**　扩展重新加载后，旧的闭包、旧订阅和旧会话上下文不能继续当作当前实例。需要跨会话保留的状态要单独设计持久化。纯内存计数器适合局部实验。

---

# 4. 从调用意图到审计终态

| 时刻 | 记录什么 | 能回答什么 |
| --- | --- | --- |
| 模型提出意图 | 调用 ID、工具名、目标的安全标识 | 操作从何处发起？ |
| 宿主作出决策 | 决策、规则版本、原因类别 | 为什么没有继续？ |
| 工具流程结束 | 是否出错、执行时长、是否有真实写入证据 | 实际发生了什么？ |

假设工具名为 `write`，调用 ID 为 `c1`。如果仪表盘只有一条 `isError: true`，它无法区分参数错误、主动拒绝和磁盘已满。审批日志和运行日志需要用 ID 关联。敏感参数不要直接作为遥测标签。工具持续时间不能替代审批等待时间，因为 `durationMs` 只衡量执行函数本身。

下面是一个被拒事件的裁剪样例。`durationMs` 没有出现，不能私自填成 0。前者表示没有工具执行时长可记录，后者可能意味着一次极快的真实执行。

```jsonl
{"type":"tool_execution_start","toolName":"write","toolCallId":"c1","args":{"path":"tsconfig.json","content":"{}"}}
{"type":"tool_execution_end","toolName":"write","toolCallId":"c1","isError":true,"result":{"content":[{"type":"text","text":"未批准修改"}]}}
```

为了排错，课堂样例显示了合成输入。生产日志要考虑脱敏与访问控制。审计系统通常只需记录安全的目标标识、决策类别和结果摘要，避免把文件内容、终端环境变量或会话凭据复制到另一处长期存储。

---

# 5. 一份处理器契约该怎样读？

## 5.1 同一个工具调用出现在哪些对象里？

设模型提出写入。把下面的教学数据看作在不同断点截取的部分字段。先遮住最后一行，判断第二、三行之间有没有发生写入。

```jsonl
{"name":"write","id":"c1","arguments":{"path":"tsconfig.json","content":"{}"}}
{"type":"tool_call","toolCallId":"c1","toolName":"write","input":{"path":"tsconfig.json","content":"{}"}}
{"block":true,"reason":"未批准修改"}
{"type":"tool_execution_end","toolCallId":"c1","isError":true}
```

第一行是模型意图。第二行在运行时准备参数之后发给处理器。第三行是处理器交还运行器的决策。第四行是观察者可以接收的执行终态。把第三行错误地送到只等待 `tool_execution_end` 的代码里，既记录不了耗时，也不能保证阻止决定真的被框架采用。

## 5.2 为什么处理器还需要上下文？

`event` 描述这次发生了什么，`ctx` 提供本次处理所需的宿主能力。相同的写入参数，在有 UI 的宿主里可以等待明确确认，在没有确认界面的后台作业中则需要另一套授权机制。本讲实验选择缺少界面时拒绝受保护操作。

| 条件 | 处理器的行为 | 后续含义 |
|---|---|---|
| read | 本处理器不阻止 | 其他检查仍可拒绝 |
| write、无 UI | 返回阻止决定 | 不把缺少界面理解为许可 |
| write、用户拒绝 | 返回阻止决定 | 保留决策原因 |
| write、用户确认 | 无阻止决定 | 实际写入仍取决于后端 |

这个约定只属于本讲的审批处理器。换到结果变换事件，框架需要的是可替换的结果字段。换到观察事件，处理器的主要动作则是离线记录或推动界面更新。

---

# 6. 扩展处理一次工具调用的完整生命周期

## 6.1 从内核到处理器，再回到内核

```mermaid
sequenceDiagram
    participant A as Agent Loop
    participant S as AgentSession
    participant R as ExtensionRunner
    participant G as 审批扩展
    participant T as 文件工具
    A->>S: 参数准备后触发执行前回调
    S->>R: emitToolCall 传入工具名、调用 ID 和参数
    R->>G: 等待处理器返回
    alt 未取得批准
        G-->>R: block=true
        R-->>S: 返回阻止决定
        S-->>A: 不执行工具
    else 检查通过
        G-->>R: 无阻止决定
        R-->>S: 返回处理结果
        S-->>A: 继续
        A->>T: execute
        T-->>A: 工具返回值
        A->>S: 执行后回调
        S->>R: emitToolResult
    end
    A-->>S: tool_execution_end
```

把图拆成三个观察点。调度者把已准备的工具参数交给会话。会话将它们映射成带名字和 ID 的事件，等待扩展处理器返回。最后只在允许执行的路径上进入工具后端和执行后钩子。

一个处理器返回空值，含义是它没有阻止该调用。如果前一个处理器已经拒绝，后一个处理器甚至可能没有机会被调用。请在图中分别标出“用户同意”“所有检查完成”“磁盘实际发生变更”的位置。这三个时刻没有任何两个可以自动互换。

---

## 6.2 按八个时刻追踪 c1 和 c2

1. **发现**。加载器取得审批、审计、计量三个工厂。工厂运行时没有待批准的 c1。
2. **注册**。工厂通过 API 保存处理器和命令。检查处理器是否登记在正确的事件名下。
3. **绑定**。会话把扩展运行器接入当前模型、工具和界面。SDK 实验显式执行扩展绑定。
4. **准备**。内核取得 c1 的参数，确认工具和参数可识别。参数非法可能在审批处理器之前结束。
5. **决策**。审批处理器收到 c1。无 UI 的样例返回阻止决定。换成 c2 的读取请求，本处理器不阻止。
6. **执行与变换**。c1 跳过真实工具调用。假设 c2 通过全部检查并执行，处理器可能收到读取到的文本及元数据。
7. **终态与核算**。两项调用都可能抵达终态。按 ID 记审计行，按独立的助手消息完成事件观察模型用量。
8. **结束与释放**。会话停止时发布统计快照。更换或关闭会话时按所有者约定释放订阅及资源。若要跨重载保存统计，另行设计持久化。

## 6.3 将一次决策与一次写入分开验证

准备两个计数器。`checks` 每次进入审批处理器时增加，`writes` 在真实写后端入口增加。无 UI 的合法 c1 应观察到 `checks=1, writes=0`。若错误参数在更早的校验处失败，可能是 `checks=0, writes=0`。两种情况都没有写入，但回答的是不同测试问题。

第 9 节直接调用运行器。那里的核心断言是返回的决策和处理器状态。如果希望验证内核确实遵从阻止决定，需要把真实调度器也纳入测试，并用受控后端记录 `writes`。

---

# 7. 从事件系统观察拒绝、执行和计量

## 7.1 失败路径的事件数量为什么不同？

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

| 事件 | 正常执行 | 审批阻止 | 工具名不存在 |
| --- | --- | --- | --- |
| `tool_execution_start` | 有 | 有 | 有 |
| `tool_call` | 有 | 有 | 跳过 |
| 工具的 `execute` | 进入 | 跳过 | 跳过 |
| `tool_result` | 执行后处理 | 跳过 | 跳过 |
| `tool_execution_end` | 有 | 有 | 有 |

该表描述普通工具调度。若工具提供进度，执行期间还会出现更新，不能依靠进度条数统计调用次数。用第一节的 c1、c2、c3 推算，单独订阅 `tool_result` 只能看到一个执行后的结果，订阅 `tool_execution_end` 则能看到三项终态。

## 7.2 哪个事件应该驱动用量累加？

```text
message_end     assistant    usage.totalTokens=120     累计 120
message_end     assistant    usage.totalTokens=90      累计 210
message_end     user                                   累计 210
agent_settled                                          发布 210
agent_settled   重复投递的教学事件                     再次发布 210
```

这段回放为了测试幂等性，最后一条由实验主动重复发送。若每次会话停止就读取累计统计并加到总和里，210 会变成 420。这里每条助手消息只在完成时累加一次，停止事件只负责发布当前值。后面的实验会检查重复投递停止通知，但不会自动消除重复投递同一条助手消息的影响。

---

# 8. 源码精读：沿着一条主线阅读

沿着一项写入请求看五次控制权交接。先问谁保存处理器，再看参数怎样交给它、谁采用决定、谁允许修改结果、谁发出终态。注意最后一个阅读点已经回到 agent 包。

以下代码节选自对应链接的 v1.12.0 源码，统一了缩进。`// …` 表示中间省略的行。片段依赖所在函数的局部变量，请在源文件中对照阅读。

---

## 8.1 阅读点一：工厂的注册何时生效？

源码：[`loader.ts` · 第 659–690 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/loader.ts#L659-L690)

先观察空扩展有哪些集合，再跟到工厂的成功和错误出口。

```typescript
return {
    path: extensionPath,
    resolvedPath,
    sourceInfo: createSyntheticSourceInfo(extensionPath, { source, baseDir }),
    handlers: new Map(),
    tools: new Map(),
    messageRenderers: new Map(),
    entryRenderers: new Map(),
    commands: new Map(),
    flags: new Map(),
    shortcuts: new Map(),
};
// …
const extension = createExtension(extensionPath, resolvedPath);
const load = createExtensionAPI(extension, runtime, cwd, eventBus);
try {
    await factory(load.api);
    load.commit();
} catch (error) {
    load.discard();
    throw error;
}
time(`${extensionPath} factory`, "extensions");
```

开始时 `handlers`、`tools`、`commands` 都是空集合。工厂收到 `load.api`，通过注册方法提供处理器。正常返回后执行 `load.commit()`。如果中途抛错，进入 `discard`，错误继续向上传递。

**观察问题**　若工厂已登记写入审批，随后注册命令时报错，能否认为审批仍可靠生效？

**解读**　不能。应检查加载结果和实际绑定的处理器，再用合成事件验证阻止决定。`discard` 也不能撤销工厂自行执行的任意文件操作，因此工厂阶段应尽量只做必要注册。

---

## 8.2 阅读点二：内核参数如何变成扩展事件？

源码：[`agent-session.ts` · 第 778–796 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L778-L796)

把 `toolCall.id="c1"`、`toolCall.name="write"`、`args.path="tsconfig.json"` 依次代入。

```typescript
const runner = this._extensionRunner;
if (!runner.hasHandlers("tool_call")) {
    return undefined;
}

try {
    return await runner.emitToolCall({
        type: "tool_call",
        toolName: toolCall.name,
        toolCallId: toolCall.id,
        ...(parentToolCallId ? { parentToolCallId } : {}),
        input: args as Record<string, unknown>,
    });
} catch (err) {
    if (err instanceof Error) {
        throw err;
    }
    throw new Error(`Extension failed, blocking execution: ${String(err)}`);
}
```

第一步判断有没有 `tool_call` 处理器。第二步建立事件，把 `id` 放入 `toolCallId`，把 `args` 放到 `input`，嵌套调用还可附加父调用 ID。第三步等待运行器返回决定或抛出错误。

**观察问题**　未加载处理器时，这段代码会自动拒绝所有写操作吗？

**解读**　开头直接返回 `undefined`。若产品要求未通过审批机制自检就禁止写入，必须在暴露写能力之前落实条件。这也解释了实验为何主动移除审批工厂并要求断言失败。

---

## 8.3 阅读点三：为什么审计处理器可能永远收不到 c1？

源码：[`runner.ts` · 第 1262–1280 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/runner.ts#L1262-L1280)

在同一事件中按顺序登记 G、A 两个处理器。G 是审批，A 是记录调用。沿两层循环手动执行一次。

```typescript
async emitToolCall(event: ToolCallEvent): Promise<ToolCallEventResult | undefined> {
    const ctx = this.createContext();
    let result: ToolCallEventResult | undefined;

    for (const { handlers } of snapshotEventHandlers(this.extensions, "tool_call")) {
        for (const handler of handlers) {
            const handlerResult = await handler(event, ctx);

            if (handlerResult) {
                result = handlerResult as ToolCallEventResult;
                if (result.block) {
                    return result;
                }
            }
        }
    }

    return result;
}
```

G 收到 c1，返回 `{block:true,reason:"未批准修改"}`。`result.block` 成立，函数在循环内部返回。A 没有执行。换成 c2，G 返回空值，运行器继续等待 A。

**观察问题**　只把 A 挪到 G 前面，能否同时记录调用意图、最终阻止原因和执行结果？

**解读**　前置 A 能见到意图，尚不知道稍后 G 的决定，更不知道工具是否真正执行。审批处记录原因，终态处记录结果，再以调用 ID 关联，能避免把“收到意图”写成“修改成功”。

---

## 8.4 阅读点四：工具结果经过扩展以后，哪些字段仍然有效？

源码：[`agent-session.ts` · 第 804–826 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L804-L826)

假设 c2 返回文本、详情和结构化内容。对照上一个事件，列出这次新增的字段。

```typescript
const runner = this._extensionRunner;
const hookResult = runner.hasHandlers("tool_result")
    ? await runner.emitToolResult({
            type: "tool_result",
            toolName: toolCall.name,
            toolCallId: toolCall.id,
            ...(parentToolCallId ? { parentToolCallId } : {}),
            input: args as Record<string, unknown>,
            content: result.content,
            details: result.details,
            ...(result.structuredContent === undefined ? {} : { structuredContent: result.structuredContent }),
            isError,
            usage: result.usage,
        })
    : undefined;

const content = hookResult?.content ?? result.content ?? [];
// Runs after the extension hook so images injected or replaced by extensions are normalized too.
const resizeOptions = this._limitsModel()?.inputLimits?.images?.resize;
const normalizedContent = await normalizeToolResultImages(content, {
    autoResizeImages: this.settingsManager.getImageAutoResize(),
    ...(resizeOptions ? { resizeOptions } : {}),
});
```

`tool_result` 提供执行输入以及 `content`、`details`、`isError` 和可能存在的 `usage` 等输出。若处理器没有提供新正文，`content` 优先保留原有结果。若注入了图片，还要在后续执行规范化。

**观察问题**　把返回值改成一段脱敏文本，旧的结构化结果是否必然继续对应新正文？

**解读**　对照 [emitToolResult 的合并顺序](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/runner.ts#L1203-L1227)。处理器提供了新 `content`，但没有同时提供 `structuredContent` 时，运行器会执行 `delete currentEvent.structuredContent`。下一个处理器收到的是已经移除旧结构化字段的事件。如果两项都提供，才使用新的结构化内容。

再看 [AgentSession 组装最终结果](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L831-L839)。已有钩子返回值时，`structuredContent` 从钩子结果中取，即使已被移除也不会回退到原字段。反过来，运行器只有在处理器提供了 `details` 时才替换详情。假如敏感路径同时出现在正文、结构化内容和详情中，只重写正文仍可能在 `details` 中遗留路径。审计测试要逐字段验证这三处。

补充观察 [emitMessageEnd](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/runner.ts#L1164-L1199)。有的钩子按链式变换工作。若前一个处理器返回修改后的消息，后一个处理器将接收到新版本。此处要求新旧消息角色一致，不能借一次消息修改把用户输入伪装成助手回复。读扩展 API 时，应逐类查明返回约定，避免把同一返回对象套用到所有事件。

---

## 8.5 阅读点五：工具结束事件和结果消息为什么同时存在？

源码：[`agent-loop.ts` · 第 922–947 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/agent/src/agent-loop.ts#L922-L947)

同一个 `finalized` 交给两个函数。先看 `type` 与 `role`，再找它们共同使用的调用标识。

```typescript
async function emitToolExecutionEnd(finalized: FinalizedToolCallOutcome, emit: AgentEventSink): Promise<void> {
    await emit({
        type: "tool_execution_end",
        toolCallId: finalized.toolCall.id,
        toolName: finalized.toolCall.name,
        result: finalized.result,
        isError: finalized.isError,
        ...(finalized.durationMs === undefined ? {} : { durationMs: finalized.durationMs }),
    });
}

function createToolResultMessage(finalized: FinalizedToolCallOutcome): ToolResultMessage {
    return {
        role: "toolResult",
        toolCallId: finalized.toolCall.id,
        toolName: finalized.toolCall.name,
        // Untyped tools (JS extensions) can return results without content; normalize
        // so the null never enters session history or provider payloads.
        content: finalized.result.content ?? [],
        details: finalized.result.details,
        usage: finalized.result.usage,
        isError: finalized.isError,
        ...(finalized.durationMs === undefined ? {} : { durationMs: finalized.durationMs }),
        timestamp: Date.now(),
    };
}
```

第一个函数向事件接收者发送 `tool_execution_end`，第二个函数构造 `role="toolResult"` 的消息。用 c2 的 ID 可以关联两者。若执行时长为 0，条件 `durationMs === undefined` 为假，因此仍会写入 0。

**观察问题**　把结束事件和结果消息都当作一条独立工具调用计数，会产生什么偏差？

**解读**　同一项调用可能被计两次。按调用身份串联事件和结果，分别标注执行阶段、错误状态和耗时。工具本身没有进入执行时，不能把缺失的耗时补成一次耗时为 0 的成功执行。

**阅读时的三个追问**

1. `emitToolCall` 中遍历的是哪些处理器？把阻止处理器排在审计处理器之前，哪一行改变后者能否被调用？
2. 运行器收到修改后的结果时，未返回的字段如何保留？为什么不能先把所有结果当成纯文本再处理？
3. 一个工具内部又调用了另一个工具时，父子调用和用户直接发起的两项独立调用如何区分？先记录 `parentToolCallId`，再对照[嵌套工具调用](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/extensions.md#calling-other-tools)。

---

# 9. 动手实验

两个实验都加载同一批真实扩展，主动送入合成事件。先在没有审批界面时观察拒绝，再加入一次允许读取和两条有用量的助手消息。它们不依赖真实模型或实际写入。

## 实验一：无交互界面时拒绝写入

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

### 按程序顺序追踪五个观察点

实验分为五块。每读完一块都写下一条可测试的断言。

1. `gate` 只关心两个工具名。若是 `read`，应返回空，不触发 UI。若是 `write` 且 `ctx.hasUI` 为假，逻辑与短路，确认函数不会调用。
2. `audit` 只记录结束事件。它用 `??` 检测耗时缺失。把这里错误地改成 `||`，一个真正执行且耗时为 0 的调用会被误标成“未执行”。
3. `meter` 使用闭包保存用量。观察者只能看到它加载后收到的消息，重载后需要重新确定计数起点。
4. `loader.reload()` 让加载器发现并实例化扩展。`createAgentSession` 负责把加载结果接入会话。`bindExtensions` 完成绑定与会话启动通知。
5. `emitToolCall` 是本次实验主动调用的测试入口，它不会自己安排真实文件写入。`emit` 的模拟完成记录必须单独构造。因此在这里看到审计行，并不表示真正试过写磁盘。

**读码任务**　把实验中的 `gate` 放到 [permission-gate.ts](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/extensions/permission-gate.ts) 旁边。找出两个处理器各自保护的工具类型、没有界面时的处理方式以及处理器没有覆盖的写入渠道。不要在真实项目上通过执行破坏性命令验证，使用合成事件即可。

**预期故障**　把 `gate` 暂时从 `extensionFactories` 数组移走。此时 `verdict?.block` 不再为真，测试应当失败。若你的测试只断言“没有发生真实写入”，即使移走审批也可能通过，因为这个实验本来就没有调用写文件函数。这说明模拟边界必须与断言对应。

## 实验二：允许读取并核算两条模型消息

先定义计量口径。上面的 `meter` 只统计这一工厂实例看到的助手完成消息中的 `totalTokens`。设两条完成消息分别为 120 和 90，期间展示了 17 次文本增量。计数应该是 210，不受增量次数影响。若把累计使用量放在 `message_update` 中反复相加，会造成重复计费的假象。

再查看 [getSessionStats](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L4457-L4507)。会话统计扫描存储条目，还可能包含工具带回的用量、摘要、独立用量记录和其他分支。比较两边之前，先统一统计区间、分支范围和用量来源。终端显示的上下文窗口占用量又是第三个问题，它关心下一次请求的上下文规模。

**实操题**　给 `meter` 的助手消息处理分支新增独立纯函数。以两次完成、一次非助手消息、两次结束通知为输入，确认总量只增加两次。若希望按次显示，先定义按低层 run 还是会话级任务重置计数，明确自动重试计入哪一边。

### 运行第二组回放

从未改动的 `13.mts` 复制一份 `13b.mts`。在 `function meter` 前一行添加 `let measured = 0`。将这个函数里 `console.log("助手累计", tokens)` 替换为 `measured = tokens`。保留外层的花括号。把下面代码插在 `await session.prompt("/audit-count")` 后、`finally` 之前。运行 `node 13b.mts`。

```typescript
  const allowRead = await runner.emitToolCall({
    type: "tool_call", toolName: "read", toolCallId: "c2",
    input: {path: "tsconfig.json"}
  })
  assert.notEqual(allowRead?.block, true)
  await runner.emit({
    type: "tool_execution_end", toolCallId: "c2", toolName: "read",
    result: {content: []}, isError: false, durationMs: 0
  })
  assert.equal(records[1], "c2 read false 0")

  for (const totalTokens of [120, 90]) {
    await runner.emitMessageEnd({
      type: "message_end",
      message: {
        role: "assistant", content: [{type:"text", text:"样例"}],
        api: "anthropic-messages", provider: "anthropic", model: "fixture",
        stopReason: "stop", timestamp: Date.now(),
        usage: {
          input: totalTokens - 10, output: 10,
          cacheRead: 0, cacheWrite: 0, totalTokens,
          cost: {input: 0, output: 0, cacheRead: 0, cacheWrite: 0, total: 0}
        }
      }
    })
  }
  await runner.emitMessageEnd({
    type: "message_end", message: {role: "user", content:"继续", timestamp: 1}
  })
  await runner.emit({type: "agent_settled", aborted: false})
  assert.equal(measured, 210)
  await runner.emit({type: "agent_settled", aborted: false})
  assert.equal(measured, 210)
```

**逐项对照**

| 操作 | 审计条目数 | 内部 tokens | 已发布的 measured |
| --- | ---: | ---: | ---: |
| 写入被拒并注入收尾 | 1 | 0 | 0 |
| 读取未被阻止并注入收尾 | 2 | 0 | 0 |
| 第一条助手消息 | 2 | 120 | 0 |
| 第二条助手消息 | 2 | 210 | 0 |
| 一条用户消息 | 2 | 210 | 0 |
| 连续发出两次会话停止通知 | 2 | 210 | 210 |

控制台依然先打印 `1`，因为命令早于 c2。`assert.equal(measured, 210)` 通过时不会额外打印。在课堂检查中建议明确记录每个断言在哪一行执行，避免把“屏幕显示 1”误读为“所有事件回放结束以后只有一条日志”。

**反例**　把第二条助手用量 90 改成 91。第一次发布快照时 `assert.equal(measured, 210)` 就会失败，此时实际累计值为 211。再恢复 90，把 `e.durationMs ?? "未执行"` 改为 `e.durationMs || "未执行"`。观察失败位置如何移动到第二条工具审计记录。一次仅改变一个变量，两个故障就可以独立定位。

请额外区分两种重复。重复收到停止通知时，重新发布当前计数应保持不变。重复收到同一条助手完成消息时，上面的简单累加器却可能重复计数。若宿主支持回放历史，需要选择去重依据，或每次从权威历史重新核算。仅凭消息文本相同不能证明它们是同一次请求。

### 实验记录表

| 输入 | 应观察到什么 | 还未证明什么 |
|---|---|---|
| 受保护写入 c1 | 明确阻止，模拟终态可审计 | 真实调度器是否调用文件后端 |
| 读取 c2 | 不阻止，0 毫秒原样保留 | 实际文件能否读取 |
| 用量 120、90 | 观测合计 210 | 整个会话的真实费用 |
| 两次停止通知 | 快照仍为 210 | 重复消息完成事件能否去重 |

---

# 10. 工程设计思考

## 10.1 拦截操作等于隔离权限吗？

本讲只守住 `edit` 和 `write` 两个工具名。命令执行、其他扩展直接访问文件、外部服务产生的修改都需要独立控制。根据[官方安全模型](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/security.md)，扩展在 Pi 进程内执行，安装陌生扩展前应审核代码。实际敏感工作还需要限制进程权限和可访问资源。

审批时应展示足够核实目标的差异，绑定具体操作、目标和版本。本例为了讲清处理流程仅展示合成参数。若多个处理器可能改变调用参数，要再核实用户批准的内容与最终执行内容一致。参阅 [tool_call 的参数变更约定](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/extensions.md#L973-L990)。

<details>
<summary>复盘题 · 审批日志有拒绝记录，但项目文件仍然发生变化，需要检查什么？</summary>

先按调用 ID 检查拒绝的是哪次操作，是否有同一批次的其他调用、另一条写入路径、嵌套调用或外部进程。对照磁盘差异与执行时序。拒绝一项调用只能说明这条受控路径的决策，无法证明工作区全局只读。再用真实运行链路中的文件操作计数器验证被拒调用没有进入写入后端。

</details>

再分析两个扩展组合的情况。扩展甲批准 `target=ES2022`，扩展乙随后把目标改成另一个值。若审批绑定的是原输入，最终执行对象已经改变。可靠方案需要让被审查的操作与最终执行条件一致，在实际执行点重新核实约束。界面提示可以帮助理解风险，不能替代受控的执行后端。

## 10.2 没有界面的批处理如何取得批准？

避免把“没有 UI”当成默认同意。可以只允许读取，或由受信任宿主提供限定操作、目标、时间和版本的外部授权。验证失败要保留可诊断的原因，不能静默降级成任意写入。

## 10.3 日志越详细越好吗？

诊断拒绝通常只需会话身份、调用 ID、规则版本、决策类别与最终状态。直接保存完整参数可能复制文件内容和凭据。对必须保留的敏感证据另行设置访问控制与保留时间。

## 10.4 为什么统计快照与账单会不一致？

扩展可能在会话中途加载，工具内部的用量与摘要任务也可能走不同路径。还要处理重放、缓存和供应商定价。先为统计口径命名，例如“绑定后收到的助手完成消息总用量”，再对照会话统计与供应商账单。

---

# 11. 本讲知识地图

```text
扩展生命周期
├── 加载时 → 工厂注入 → 注册工具、命令、处理器
├── 会话开始 → 启动绑定 → 获取本次运行上下文
├── 调用前 → 校验 → 处理器决策 → 允许或拒绝
├── 调用后 → 可选结果变换 → 终态审计
└── 会话收尾 → 汇总用量 → 释放或重载
```

---

# 12. 课后练习

## 12.1 基础理解题

收到 `durationMs:0` 和一个没有耗时字段的错误终态。能否都记为未执行？

<details>
<summary>参考答案与讲解</summary>

不能。0 是一个有效的时长，表示有执行时长记录。缺少字段的错误终态才需要沿执行前路径排查。保留缺省语义要用明确的缺失判断或空值合并运算。

</details>

## 12.2 架构分析题

审批扩展加载失败时仍要支持读取。如何组织工具装配和健康检查？

<details>
<summary>参考答案与讲解</summary>

先只提供受控的读取后端。加载并绑定审批策略，验证无界面时返回明确阻止，再按授权开放额外能力。加载失败时继续只读并向用户说明。若有其他写入通道，仍应在执行环境限制权限。

</details>

## 12.3 执行过程推演题

c1 被拒，c2 读取成功，c3 工具不存在。各自是否进入执行？删除 c1 的决策原因以后还能报告什么？

<details>
<summary>参考答案与讲解</summary>

c1 和 c3 没有进入工具函数，c2 进入并成功。若 c1 缺少原因记录且没有其他可靠证据，只能报告提前失败、原因未知。不能把所有无耗时错误统称为用户拒绝。

</details>

## 12.4 开放思考题

相同内容的两条助手完成消息后连续收到两次停止通知。如何防止重复计量，又不漏掉独立的重试？

<details>
<summary>参考答案与讲解</summary>

停止通知只发布当前快照，不能累加旧总量。助手消息需要独立身份或可核对的记录位置，同一条重放只计一次。真实重试可能内容相同却是不同调用，不能单用文本去重。没有稳定标识时可从权威记录重新计算并明确统计范围。

</details>

---

# 13. 本讲源码阅读清单

| 阅读入口 | 验证重点 |
| --- | --- |
| [扩展工厂](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/loader.ts#L655-L693) | 何时拿到 API，何时调用处理器 |
| [执行前后桥接](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L776-L832) | 内核工具参数怎样映射成扩展事件 |
| [阻止逻辑](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/runner.ts#L1262-L1281) | 处理器何时提前返回 |
| [消息变换](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/extensions/runner.ts#L1164-L1199) | 为什么不能随意改角色 |
| [会话总量统计](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/agent-session.ts#L4457-L4507) | 哪些用量不能靠助手消息统计还原 |

---

# 14. 本讲总结

扩展的能力来自运行时为它保留的调用位置。执行前钩子能提出阻止决定，结果钩子能加工已经产生的数据，结束事件适合观测已完成的调用流程。定位实际错误时，把模型意图、审批判断和执行结果关联起来，再核实外部副作用。

**验收**　交付一张钩子顺序图、一次无 UI 拒绝记录和一次成功记录的对照。能区分注入事件测试与真实端到端证据，解释为什么不应使用 `tool_result` 统计所有尝试。

---

# 15. 下一讲预告

## 让不同项目复用同一套评审流程

我们可以在写入前拦截操作了，但用户依然需要知道该不该批准。下一讲把统一的提示模板、按需读取的审查步骤、部署平台查询和独立审查组织成一个可以分发的教学包。

---

<a id="lesson-14"></a>

# 第 14 讲：Skills、MCP、能力分发与子 Agent

> **课程名称**：《Pi Agent 框架深度解析：从极简内核到可扩展 Agent》  
> **课程阶段**：第五阶段 · 给 Pi 加上团队工作流  
> **源码版本**：[Pi v1.12.0](https://github.com/earendil-works/pi/tree/v1.12.0)  
> **预计学习时间**：120 分钟  
> **难度等级**：★★★★☆

---

## 0. 本讲导读

**当“评审通过”缺少证据**

编译目标升级申请单里写着「平台检查成功」。你点开记录，发现服务返回的是测试环境的数据，申请修改的却是生产配置。工具成功返回、获取了适用证据、用户批准变更，这三个条件还差了几个？

### 0.1 学习目标

完成本讲后，你应该能够独立完成以下任务。

- [ ] 对一个团队需求，选择模板、技能、工具或扩展，并解释各自承担的部分。
- [ ] 能通过技能发现与提示生成实验，定位“明明装了却没有用”的原因。
- [ ] 追踪一次 MCP 查询，判断工具可见性与结果有效性。
- [ ] 用只读审查员模拟超时、取消和过期报告，整理可核验的资源包。
- [ ] 能在服务、工具、业务证据三个层面分别设计诊断。
- [ ] 能判断一个子进程的进度、最终状态和业务授权是否一致。

### 0.2 本讲学习路线

| 环节 | 内容 | 时间 |
|---|---|---:|
| 第一部分 | 从误判开始拆需求 | 10 min |
| 第二部分 | 模板、技能与工具 | 15 min |
| 第三部分 | 本地契约与 MCP | 15 min |
| 第四部分 | 委派及事件时序 | 15 min |
| 第五部分 | 追踪五个真实实现与测试 | 25 min |
| 第六部分 | 两组离线实验和打包验收 | 40 min |

---

# 1. 为什么不要把所有流程都塞进一段提示词？

团队要求每次申请改变编译目标时，都查询 TypeScript 声明、读取编译配置、对照部署平台能力，再由独立审查员提出意见。若所有步骤都写进系统提示词，每次无关请求也要携带这些内容。更重要的是，文本很难保证每个动作按规定执行。

| 需求 | 机制 | 示例 |
| --- | --- | --- |
| 快速输入重复提问 | Prompt Template | `/review-target ES2022` |
| 指导模型按团队步骤收集证据 | Skill | `target-review/SKILL.md` |
| 对实际操作执行限制 | Extension | 第 13 讲的审批处理器 |
| 查询其他系统中的权威数据 | MCP | 读取部署环境支持矩阵 |
| 独立开展一次只读审查 | 子 Agent 扩展 | 返回有版本标记的报告 |

如果将系统拆开来实现，提交者可以修改模板文字而不影响服务鉴权，平台可以更换部署数据库而不必重写技能手册，安全负责人可以更新审批逻辑而无需每个开发者逐份手工修改提示词。拆分的依据是信息来源、变更频率和执行权限。

**判断题**　团队只希望把“请检查目标升级，报告风险”设成一个常用命令。要不要启动外部服务？如果不需要额外事实，模板就足够了。再增加“根据生产发布记录逐条核验”的要求，才需要设计查询与证据验证接口。

---

# 2. 总体架构 · 一次评审经过哪些边界？

假设仓库允许程序读取 `package.json` 和 `tsconfig.json`，部署环境数据只存在另一套服务中。先画出信息流，再决定每一步放在哪里。

```mermaid
flowchart TD
    A[用户选择模板和候选目标] --> B[展开为用户问题]
    B --> C[按需获取 Skill 评审步骤]
    C --> D[读取项目文件并保存证据快照]
    D --> E[本地查表或 MCP 平台查询]
    E --> F[独立的只读审查任务]
    F --> G{版本仍匹配且证据充分}
    G -->|否| H[报告证据缺口或重新取证]
    G -->|是| I[向用户请求批准]
    I --> J[获准后由受控工具修改并核对]
```

模板和技能描述的是应该做的工作。要让“证据不全时禁止写入”成为程序可检查的约束，必须在父任务和实际执行端核实证据与授权。图中的箭头是本课设计的方案，安装一份技能并不会自动生成这些控制逻辑。

**先选最小机制**　把“请检查目标 ES2022”换成模板，一处改动就能复用文字。把分散在团队文档中的兼容性检查顺序换成技能，能按需读取。只有当必须调用某个受控服务、记录结果或阻断执行时，才引入相应工具或扩展。这样安排能降低必需的网络权限与运行成本。

分别为每一条边写下最小交接数据。模板交给模型的是展开后的用户请求，技能告诉模型需要取得哪些证据，工具返回的是结构化查询结果，审查员返回的是附带快照版本和理由的意见。最后只有父任务掌握是否进入实际修改的决策。

---

# 3. 从一句模板到一份技能手册

## 3.1 用模板复用问题

在一个专用教学包的 `prompts/review-target.md` 中写下以下内容。文件名决定命令名。

```markdown
---
description: 评估 TypeScript 编译目标的变更风险
---
评估把当前编译目标改为 $1 的风险。先给证据，不修改文件。
```

输入 `/review-target ES2022` 时，模板把 `$1` 展开成参数，形成用户消息。模板本身没有访问数据库或修改文件的函数。扩展命令与模板重名时需检查处理优先级。参见[模板规则](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/prompt-templates.md)。

将命令展开后的文字抄在纸上。若用户没有传入参数，模板中应如何处理缺失目标？一种做法是将要求写成“候选目标为空时请先询问”，并在真正调用平台服务前由代码验证该参数。模板层的提示只改善交互，不能替代参数检查。

## 3.2 用技能复用评审方法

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

有三个层次容易混淆。文件存在只能说明资源被放在某处。目录里能看到技能名称，说明它经过了此处的发现和筛选。只有正文进入运行上下文后，模型才有机会按其中的具体步骤工作。即使拿到了手册，还应检查模型是否真的取得了它要求的证据。

---

# 4. 从本地工具契约开始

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

**读懂输入与返回**

1. `Type.Object` 定义参数形状。它能表达“目标应当是字符串”，不能自动保证候选值被某个真实平台支持。
2. `execute` 只查询演示基线，不写业务文件。缺乏证据时返回 `unknown`。若把 unknown 映射为“不支持”，反而会凭空创造一个结论。
3. `content` 中的 JSON 文本可交给模型。`details` 带有额外的来源信息。若审查员需要引述它，就得同时提供对应的模型可见证据。
4. 工厂被宿主加载并注册后，才能在相应的工具集合里使用这项能力。单独执行只定义函数的模块不会自动产生检查结果。

**小练习**　把目标分别换成 ES2020、ES2022、es2020。按这里的严格字符串比较，结果分别是 verified、unknown、unknown。真实系统是否允许大小写归一化应由数据契约明确规定。

---

# 5. 外部事实如何通过 MCP 进入会话？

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

### 追踪一次查询

| 时刻 | 数据形态 | 用户最关心的事 |
| --- | --- | --- |
| 发现服务 | 名称、传输方式、信任和认证设置 | 会连接哪个端点？ |
| 列举能力 | 原工具名与参数描述 | 这项能力可否直接被调用？ |
| 发起请求 | 目标、平台及版本 | 问的是哪一套部署环境？ |
| 收到返回 | 状态、证据版本、有效范围 | 查询结果有多新？ |
| 产生结论 | 可核实事实和仍未确认的条件 | 现在是否有足够依据申请修改？ |

对比这两份教学数据，哪一个能进入下一步？

```jsonl
{"target":"ES2022","environment":"staging","status":"verified","base":7}
{"target":"ES2022","environment":"production","status":"unknown","base":7}
```

若要改的是生产配置，两份都不足以申请自动变更。第一份来自测试环境，第二份尚无结论。仅检查返回码为成功或 `status` 字符串等于 verified 都可能出现错误。

---

# 6. 一次跨任务评审的完整生命周期

## 6.1 一个子任务怎样安全交还结果？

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

要区分两个经常被混为一谈的边界。子任务的自然语言输出能够给出建议，宿主仍要检查该输出所依赖的数据版本和执行状态。子进程结束表明计算活动终止，但不能独立证明内部所有模型请求和工具调用都成功。两方面的证据都需要保留。

---

## 6.2 从用户命令到父任务决定

回到开场的生产环境评审。用户执行 `/review-target ES2022`。以下使用本讲定义的教学数据格式。版本 v7 是待审工作区的快照标记。

| 时刻 | 哪一层处理 | 输入如何变化 |
|---|---|---|
| ① | 模板 | 参数列表 `["ES2022"]` 变成完整评审请求 |
| ② | 技能 | 目录展示说明，读取正文后才能获得完整检查方法 |
| ③ | 父任务 | 将当前目标 ES2020、候选 ES2022、生产环境和 v7 放进任务描述 |
| ④ | 审查员 | 在只读能力内收集配置与平台证据，保留数据来源 |
| ⑤ | MCP 查询 | 生产环境返回未知，测试环境返回已验证 |
| ⑥ | 子任务完成 | 交回基于 v7 的报告，明确生产结论未知 |
| ⑦ | 父任务 | 核对版本、环境、执行状态和证据，报告未核实，不发起写入 |

## 6.3 如果查询晚到了怎么办？

假设 ⑥ 返回时工作区变成了 v8。就算生产环境证据也为已验证，旧报告仍只适用于 v7。父任务应该要求新证据。若工作区未变而用户已经取消，则应尊重取消状态，不应把晚到的报告重新送去审批。

这是两种不同的无效性。过期针对数据版本，取消针对任务生命周期。可用任务 ID 区分请求，用版本标识区分工作区，再用环境字段检查证据适用范围。单一的“请求已成功”标记无法表达三者。

---

# 7. 从事件系统观察跨进程评审

## 7.1 三条时间线不能混在一起

下面是一次正常启动和一次平台查询的教学轨迹。反引号标出的事件名称对应框架接口。右侧的状态描述属于示例审查器的业务约定。

| 阶段 | 会话与工具事件 | 子任务与外部服务 |
|---|---|---|
| 装配 | 绑定时触发 `session_start` | MCP 连接可能仍在后台 |
| 发起 | `tool_execution_start` | 开始分配工作进程或进入等待队列 |
| 进度 | 可能出现 `tool_execution_update` | 子任务可能刚生成第一条工具调用 |
| 收尾 | `tool_execution_end` | 查看进程状态、诊断和可用报告 |
| 决策 | 父任务继续推理或完成 | 在快照上核验证据，决定是否申请审批 |

不要把子进程的助手消息当成父进程已经完成任务。父子进程可以各自生成多次模型请求。为了排错，宿主日志至少要区分会话、父调用、被委派任务和证据版本。

## 7.2 两个容易提前宣布成功的时刻

**看到了工具名**。工具描述进入清单只能说明当前发现了一种能力。服务是否完成连接、认证和授权，应该以具体状态和真实响应为准。连接后工具也可能需要通过搜索或代码模式使用。

**收到了第一段进度**。子任务可能仍在等待远端结果。若接下来失败或被取消，界面应从运行中变为失败或取消。必须分开保存临时进度和最终报告，只有通过业务核验的最终报告才可进入后续审批流程。

---

# 8. 源码精读：沿着一条主线阅读

从命令参数开始，追到技能目录、SDK 的会话绑定、单项工具的暴露方式，最后以官方测试核实子任务终态。第一个阅读点看纯函数，最后一个阅读点看异步断言，中间三个位置决定能力是否真的可见。

以下代码节选自对应链接的 v1.12.0 源码，统一了缩进。`// …` 表示中间省略的行。片段依赖所在函数的局部变量，请在源文件中对照阅读。

---

## 8.1 阅读点一：模板怎样把参数放进用户问题？

源码：[`prompt-templates.ts` · 第 92–124 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/prompt-templates.ts#L92-L124)

打开 [参数解析器](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/prompt-templates.ts#L25-L66)，再看用于替换参数的 `substituteArgs`。这里节选默认值和简单参数分支，省略了切片分支。

```typescript
export function substituteArgs(content: string, args: string[]): string {
    const allArgs = args.join(" ");

    return content.replace(
        /\$\{(\d+|ARGUMENTS|@):-([^}]*)\}|\$\{@:(\d+)(?::(\d+))?\}|\$(ARGUMENTS|@|\d+)/g,
        (_match, defaultTarget, defaultValue, sliceStart, sliceLength, simple) => {
            if (defaultTarget) {
                const value =
                    defaultTarget === "@" || defaultTarget === "ARGUMENTS" ? allArgs : args[parseInt(defaultTarget, 10) - 1];
                return value ? value : defaultValue;
            }
// …
            if (simple === "ARGUMENTS" || simple === "@") {
                return allArgs;
            }

            const index = parseInt(simple, 10) - 1;
            return args[index] ?? "";
        },
    );
}
```

1. 输入 `/review-target ES2022`，把命令名与参数分离后，`args` 是 `["ES2022"]`。
2. 模板中遇到 `$1`，`simple` 为字符串 `"1"`。转为数字再减一得到数组下标 0。
3. 取出第一个值，形成“评估把当前编译目标改为 ES2022 的风险”。若普通位置参数不存在，结果是空字符串。

**观察问题**　把第二个参数写成 `$1` 这两个字符，再使用 `$2`，会再次替换为 ES2022 吗？

**解读**　不会。这里对原始模板字符串做一遍替换。参数与默认值里出现的占位符不会再递归展开。模板只产生文本，不能据此声称模型已经检查配置。

---

## 8.2 阅读点二：技能被发现以后，为何可能不出现在目录里？

源码：[`skills.ts` · 第 329–393 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/skills.ts#L329-L393)

上半段处于 [loadSkillFromFile](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/skills.ts#L277-L344) 的返回路径，下半段构造提供给模型的技能目录。把 `target-review` 依次送过两关。

```typescript
// Still load the skill even with warnings, unless description is missing or empty.
if (!hasDescription) {
    return { skill: null, diagnostics };
}

return {
    skill: {
        name: copyString(name),
        description: copyString(description),
        filePath,
        baseDir: skillDir,
        sourceInfo: createSkillSourceInfo(filePath, skillDir, source),
        disableModelInvocation: frontmatter["disable-model-invocation"] === true,
    },
// …
export function formatSkillsForPrompt(skills: Skill[], fileReadTool: "read" | "bash" | "indirect" = "read"): string {
    const visibleSkills = skills.filter((s) => !s.disableModelInvocation);

    if (visibleSkills.length === 0) {
        return "";
    }
// …
for (const skill of visibleSkills) {
    lines.push("  <skill>");
    lines.push(`    <name>${escapeXml(skill.name)}</name>`);
    lines.push(`    <description>${escapeXml(skill.description)}</description>`);
    lines.push(`    <location>${escapeXml(skill.filePath)}</location>`);
    lines.push("  </skill>");
}

lines.push("</available_skills>");

return lines.join("\n");
```

第一关看描述。没有有效描述时返回 `skill:null`，调用方可以检查诊断。第二关看 `disableModelInvocation`。当它为真时，技能对象仍可存在，但会从自动展示目录中过滤掉。剩余项按名称、描述、路径写入。

**观察问题**　在目录中搜到 `target-review`，是否说明正文中的“仅报告证据”已经送给模型？

**解读**　不能。已有文件路径即可匹配这个名字，目录代码没有把完整正文作为字段写进去。还要对照[系统指令装配](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/system-prompt.ts#L187-L210)和实际正文读取记录。第一个实验会用唯一正文标记复现这个区别。

---

## 8.3 阅读点三：SDK 从哪一步开始连接 MCP？

源码：[`14-codemode-mcp.ts` · 第 26–51 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/14-codemode-mcp.ts#L26-L51)

这里摘的是官方 SDK 示例。阅读工厂和绑定的顺序，不要求运行示例中的真实模型请求。

```typescript
const resourceLoader = new DefaultResourceLoader({
    cwd,
    agentDir: getAgentDir(),
    extensionFactories: [
        createCodemodeExtension({ mode: "on" }),
        createToolSearchExtension(),
        // Reads mcp.json from the agent directory and the trusted project, like the CLI.
        createMcpExtension(),
    ],
});
await resourceLoader.reload();
// …
const settingsManager = SettingsManager.create(cwd);
// `+name` adds to the configured default tools instead of replacing them.
settingsManager.applyOverrides({ defaultTools: ["+codemode", "+tool_search"] });

const { session } = await createAgentSession({
    resourceLoader,
    settingsManager,
    sessionManager: SessionManager.inMemory(),
});

try {
    // Emits session_start, which connects the MCP servers in the background.
    await session.bindExtensions({});
    console.log("Active tools:", session.getActiveToolNames().join(", "));
```

先用三项扩展工厂配置加载器，再执行 `reload()`。设置中使用带加号的工具名，保留原有默认选择。随后把加载器和设置一同交给会话。`bindExtensions` 触发会话启动，MCP 可以在后台开始连接。

**观察问题**　如果第 51 行没有输出服务工具名，能否马上断定服务没有配置？

**解读**　不能。先检查工厂是否真正装入当前实例，再核对服务就绪、连接和暴露策略。若改用普通 `tools` 白名单，还应排除宿主意外将服务工具筛掉的情况。

---

## 8.4 阅读点四：如何决定一项 MCP 工具是直接可见还是延迟发现？

源码：[`mcp-servers.ts` · 第 123–132 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/mcp-servers.ts#L123-L132)

设服务默认 `hidden`，覆盖规则为 `check_*=deferred` 和 `check_target=direct`。要查询的变量是服务端提供的原始工具名称。

```typescript
/** Exposure of one tool of a server: its `toolExposure` entry, else the server's `exposure`. */
export function getMcpToolExposure(config: McpServerConfig, toolName: string): McpExposure {
    const overrides = config.toolExposure ?? {};
    const exact = overrides[toolName];
    if (exact !== undefined) return exact;
    for (const [pattern, exposure] of Object.entries(overrides)) {
        if (pattern.includes("*") && toolPatternRegExp(pattern).test(toolName)) return exposure;
    }
    return config.exposure ?? "codemode";
}
```

| 名称 | 精确命中 | 模式匹配 | 结果 |
|---|---|---|---|
| `check_target` | 命中 | 不必继续 | direct |
| `check_region` | 未命中 | 匹配 `check_*` | deferred |
| `update_target` | 未命中 | 无 | hidden |

**观察问题**　假设两个通配规则都匹配一个工具，是更长的规则优先吗？

**解读**　先查精确键。没有精确键时按属性遍历顺序返回首个匹配的通配规则。没有匹配项则回退到服务级配置，两层都未指定才使用 `codemode`。

一次检查跨过服务连接、工具选择、业务结果三道边界。先把“查不到”改写成可观察的问题。

| 症状 | 最小检查 | 下一步 |
| --- | --- | --- |
| 服务没有出现在连接列表 | 检查配置路径、信任状态、服务名与是否启用 | 先确认发现了正确配置，再处理启动或认证 |
| 服务连接成功，工具没有直接出现 | 查服务端工具原名、暴露模式、匹配顺序及是否启用搜索能力 | 对照工具级覆盖和当前 SDK 实例 |
| 工具出现在清单里，调用超时 | 检查服务是否响应、超时和取消是否向下传递 | 标记未知，停止自动写入，不凭旧缓存给出通过 |
| 工具调用成功，结果内容不充分 | 检查平台、数据版本、查询目标和证据时间 | 要求补证或重新评审 |

**读码实验**　打开[项目覆盖测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/mcp-extension.test.ts#L57-L120)、[工具名匹配测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/mcp-extension.test.ts#L237-L263)和[结果转换测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/mcp-extension.test.ts#L337-L380)。保持服务默认 hidden，按顺序加入 `check_*=deferred`、`check_prod_*=hidden` 两条规则，再把 `check_prod_target` 精确设为 direct。预测 `check_prod_target` 和 `check_prod_region` 的可见性。然后只交换两条通配规则的顺序，再预测一次。

**参考推演**　第一次分别为 direct 和 deferred。第二次分别为 direct 和 hidden。精确键始终优先。对没有精确键的 `check_prod_region`，两条模式都能匹配，顺序决定最终采用哪条。若设计意图是隐藏生产查询，宽泛的通配项先出现就可能带来意料之外的暴露，应对真实服务端工具名称编写回归测试。

在手册边上标注你会在哪一层记录诊断信息。加载日志应告诉你资源是否存在，连接日志能解释握手与服务状态，业务报告要包含查询目标和证据来源。不要在同一份日志中无差别打印所有网络请求头和凭据。

---

## 8.5 阅读点五：怎样证明子任务还没有结束？

源码：[`subagent-extension.test.ts` · 第 248–270 行](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/subagent-extension.test.ts#L248-L270)

阅读官方测试。暂时遮住最后三行断言，分别预测 `await firstUpdate` 和 `await execution` 后的状态。

```typescript
it("keeps a child running across a tool-calling message until process close", async () => {
    const updates: AgentToolResult<unknown>[] = [];
    let releaseUpdate: (() => void) | undefined;
    const firstUpdate = new Promise<void>((resolve) => {
        releaseUpdate = resolve;
    });

    const execution = executeSubagent(singleTask(fixtureScenario.toolThenFinal), {
        onUpdate: (update) => {
            updates.push(update);
            releaseUpdate?.();
        },
    });

    await firstUpdate;
    const streamingStatus = detailsOf(updates[0]).results[0].status;
    const streamingRender = renderText(tool, updates[0]);
    const result = await execution;

    expect(streamingStatus).toBe("running");
    expect(streamingRender).toContain("running");
    expect(detailsOf(result).results[0].status).toBe("completed");
});
```

执行工具的模拟子任务产生首个更新时，`onUpdate` 把快照放入数组，再让 `firstUpdate` 的等待结束。此时保存了状态和渲染文本。第二个等待点使用真正代表整个执行过程的 Promise。最终断言分别检查早期状态、早期渲染以及最后结果。

**观察问题**　如果界面一收到子任务第一条助手消息就标为已完成，哪项断言最能揭露误导？

**解读**　测试刻意要求首次进度和其渲染文本都包含 `running`，只有最终结果为 `completed`。即使底层状态正确，显示层提前宣告成功也可能违反第二个断言。这个测试验证的是生命周期，证据是否适用于生产环境仍需业务检查。

---

# 9. 动手实验

本阶段实验目录需已有 Pi SDK。若要运行第 4 节的工具工厂示例，另按该节安装 `typebox@1.3.27`。下面两个实验分别调用真实的技能发现函数和一个独立的教学决策程序，无需连接 MCP 或发起子进程。

## 实验一：验证技能目录的实际内容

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

**实验记录**　依次执行本节的原样、缺描述和显式调用限定三种配置。在课堂样例目录只有一个技能的前提下，原样应发现 1 个且目录包含名称。缺描述时应跳过。显式调用限定时可发现 1 个但自动选择目录里不显示。不要把 `formatSkillsForPrompt` 的输出误认作最终 Provider 请求。后续变换仍有机会改变请求。

再试试把“仅报告证据”加到 description。原来的 `doesNotMatch` 会失败，即使目录生成逻辑从未加载正文。标记必须在所有其他字段中唯一。这个陷阱与第 10 讲文本替换的歧义来自同一类问题。

### 从实验解释“技能没生效”

在 `14.mts` 中，先创建独立目录，再写一份合法的前置元数据和一个唯一正文标记。`loadSkillsFromDir` 负责把文件识别为技能。接下来才由 `formatSkillsForPrompt` 判断是否可见并输出目录。最后三个断言检查发现数量、名称和正文标记，分别对应三种假设。

如果只看最后一句 `catalog OK` 很难定位下一次失败。建议在故障实验中依次打印技能的名称数组和诊断类别，最后检查编成的目录内容。若未发现文件，先检查目录和元数据。若已发现但目录中没有，先检查可见性。若模型看到了目录却保持沉默，再看任务描述与技能说明是否匹配。

## 实验二：在没有外部服务时验证审查决策

保存为 `14b.mts`，执行 `node 14b.mts`。这个独立的 TypeScript 实验将服务和审查员替换为可控函数。我们测试的是委派边界和父任务决策，没有建立 MCP 连接或启动真实模型进程。`Lookup` 只暴露查询接口。实验中的只读由传入数据和函数行为约定，不能用它隔离不可信代码。

```typescript
import assert from "node:assert/strict"

type Snapshot = Readonly<{version: number, target: string}>
type Evidence = "verified" | "unknown"
type Lookup = (target: string, signal: AbortSignal) => Promise<Evidence>
const source: Snapshot = Object.freeze({version: 7, target: "ES2022"})

async function reviewer(base: Snapshot, lookup: Lookup, signal: AbortSignal) {
  signal.throwIfAborted()
  const status = await lookup(base.target, signal)
  signal.throwIfAborted()
  return {base: base.version, target: base.target, status}
}
async function decide(now: () => number, lookup: Lookup, signal: AbortSignal) {
  try {
    const result = await reviewer(source, lookup, signal)
    if (result.base !== now()) return "stale"
    return result.status === "verified" ? "ask-human" : "unknown"
  } catch {
    return signal.aborted && signal.reason?.name !== "TimeoutError"
      ? "cancelled" : "unknown"
  }
}

const verified: Lookup = async () => "verified"
const idle = new AbortController().signal
assert.equal(await decide(() => 7, verified, idle), "ask-human")
assert.equal(await decide(() => 8, verified, idle), "stale")
assert.equal(await decide(() => 7, async () => "unknown", idle), "unknown")
const slow: Lookup = (_target, signal) => new Promise((resolve, reject) => {
  const timer = setTimeout(() => resolve("verified"), 500)
  signal.addEventListener("abort", () => {
    clearTimeout(timer)
    reject(signal.reason)
  }, {once: true})
})
assert.equal(await decide(() => 7, slow, AbortSignal.timeout(10)), "unknown")
assert.equal(await decide(() => 7, verified, AbortSignal.abort()), "cancelled")
console.log("5 cases OK")
```

成功时输出 `5 cases OK`。建议按以下顺序单步分析。

1. 快照固定候选值和版本 v7。真实系统中版本应绑定内容、环境和待批准动作。此处只对比一个单调版本号。
2. `reviewer` 在调用前和结果返回后都检查中止信号。即使慢服务迟到时仍交回结果，也需要检查该工作是否已失效。
3. `now` 被设计成函数，在收到报告后才读取当前版本。若在请求前就把数字保存下来，审查过程中发生的变化将无法观察。
4. `slow` 支持配合取消。10 毫秒超时先于 500 毫秒的模拟结果，监听器会清除定时器并拒绝本次等待。仅仅把信号传给忽略信号的后端并不能让它停止。
5. 只有有效证据会产生 `ask-human`，即请求独立审批。即使处于这一状态，父任务也没有写入。审批结束后、实际操作前还应再次核对版本。

**故障注入**　临时删除版本比较，第二个断言应失败。恢复后把服务超时分支从 unknown 改成 ask-human，第四个断言会暴露错误。最后给结果补充环境字段，将上面的 staging 与 production 两份回放数据加入测试，要求环境不同一律重新取证。

**真实部署还缺什么**　这个示例没有处理网络认证、子进程退出码、部分日志、后端不配合取消或工作进程资源回收。可对照[子任务失败与取消测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/subagent-extension.test.ts#L296-L408)，列出如何回收排队任务和在途任务，分别检查父任务最终状态。

先在纸上记录如下判定结果，再与五个断言逐一核对。当前实验把提示人工审批作为最远一步，没有提供执行写入的函数。

| 输入变化 | 预期决策 | 核心原因 |
| --- | --- | --- |
| v7 对应 v7，有证据 | `ask-human` | 仍需取得独立授权 |
| 当前已到 v8 | `stale` | 旧证据不能描述新候选 |
| 查询返回未知 | `unknown` | 没有通过依据 |
| 查询超时 | `unknown` | 没有拿到可用结论 |
| 审查已中止 | `cancelled` | 主动终止，不再等待 |

进一步考虑，若查询超时和服务返回未知都合并成同一类业务决策，运维侧还需要什么？可在内部记录区分 `timeout` 与 `evidence_missing`，保留适当的重试判断，但不要因为查询失败自动授予修改权。

### 实验记录表

| 检查点 | 证据 | 还不能证明什么 |
|---|---|---|
| 发现技能 | `skills.length===1` | 正文已进入请求 |
| 匹配技能目录 | 存在名称，不含正文标记 | 模型必定选择它 |
| 样例审查完成 | 版本相符且证据有效 | 用户已经批准 |
| 过期、取消、超时 | 各自命中预期的决策分支 | 真实子进程一定及时退出 |

---

# 10. 工程设计思考

## 10.1 从一堆资源到可分发的包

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

建议在独立的 `target-review-kit` 目录使用以下完整 `package.json`。资源路径相对于这个包的根目录。`private` 避免教学包被意外发布。这里声明 Pi 提供的宿主依赖，实际课堂环境仍使用固定版本。宿主提供的模块与独立 Node.js 实验安装的模块需要分开理解，详见[依赖约定](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/packages.md#declare-dependencies)。

```json
{
  "name": "target-review-kit",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "keywords": ["pi-package"],
  "peerDependencies": {
    "@earendil-works/pi-coding-agent": "*",
    "typebox": "*"
  },
  "pi": {
    "extensions": ["./extensions/gate.ts", "./extensions/capability.ts"],
    "skills": ["./skills"],
    "prompts": ["./prompts"]
  }
}
```

`gate.ts` 还需保留 `import type { ExtensionAPI } from "@earendil-works/pi-coding-agent"`。将 `function gate` 改为 `export default function gate`。如果复制代码后忘记默认导出，扩展可能无法作为工厂加载。启动后应检查资源加载诊断。模板命令、技能目录和检查工具都应分别核实。

打包时可以先在教学目录执行 `npm pack --dry-run --ignore-scripts` 检查文件列表，不要执行发布。清单应包含上述扩展、模板和技能，不应包含真实会话、令牌或个人配置。该命令只能验证包中有哪些文件，不能证明宿主已经成功加载它们。

**动手任务**　将第 13 讲的 `gate` 单独导出为 `gate.ts` 的默认工厂，将本讲的 `capability.mts` 另存为 `extensions/capability.ts`，放好模板和技能。不要把第 13 讲的临时目录创建和模拟事件注入代码打包进去。检查目录发现结果和工具名。在独立环境用允许、拒绝、未知三种结果回放。若切换到 MCP 后端，避免同时提供两套同名但来源不同的检查结果。

<details>
<summary>复盘题 · 为什么“已注册”“模型知道”“模型调用成功”“有权写入”不能互相替代？</summary>

注册只说明运行时有这项能力。描述如何暴露决定模型能否发现。实际调用还依赖连接、有效参数和权限。返回的证据可能过期或缺失。即使事实已经核实，是否允许修改仍由独立授权策略决定。

</details>

**验收次序**　先检查文件列表，再检查宿主能否发现三类资源。第三步在无真实副作用的环境里核对允许和拒绝。第四步尝试缺失描述或服务不可用等故障。最后说明已有测试离实际生产部署还差哪些条件。技能文件被打包成功不证明扩展已经执行，扩展可以执行也不保证平台数据仍然有效。

## 10.2 为什么技能文件不直接存放平台密钥？

技能可能进入模型请求或被打包分发，正文中只需要描述如何查证。服务认证应交给受控的连接环境，报告只带必要的证据标识和适用范围。调试时也要防止日志把凭据复制进会话。

## 10.3 已有本地工具，还需要 MCP 吗？

一个团队维护静态基线时，本地只读工具足以回答固定范围的问题。若多个宿主需要同一份持续更新的部署事实，集中查询可以减少副本分歧，同时带来连接、认证与可用性问题。选择时要说明权威数据在哪里、过期如何识别、断连如何处理。

## 10.4 怎样评估是否值得委派？

给同一组任务分别使用直接查表和独立审查。比较命中的真实风险、错误放行数、证据完整度、等待时间与模型成本。一个简单字段查询通常无需额外工作进程。涉及配置继承、多平台证据和相互矛盾的结论时，独立审查可能有助于发现遗漏。

---

# 11. 本讲知识地图

```text
复用文字 → 模板展开 → 用户消息
复用流程 → 技能发现 → 目录提示 → 按需读取
复用能力 → 本地工具 / MCP 工具 → 参数、结果和错误契约
委派审查 → 只读快照 → 超时或结果 → 版本与环境复核
分发 → 清单 → 资源发现 → 启动诊断 → 逐项验收
```

---

# 12. 课后练习

## 12.1 基础理解题

模板已正确展开，模型仍未按技能手册检查兼容性。下面要查什么？

<details>
<summary>参考答案与讲解</summary>

检查技能目录中是否存在匹配名称与有意义的描述，核对是否禁止自动调用，再查看实际读取正文的事件或显式技能展开后的消息。模板展开只证明用户输入已构造。

</details>

## 12.2 架构分析题

在命令行能查到部署平台，在自己的 SDK 应用却没有看到直接工具。给出一条最短排错路径。

<details>
<summary>参考答案与讲解</summary>

首先确认当前加载器已加入必要的扩展工厂并执行 reload。其次检查是否绑定扩展并触发会话启动，核对服务连接与信任配置。最后查看原工具名的暴露策略和当前工具名单。deferred 或 codemode 模式下不能以缺少直接工具作为服务失效的证据。

</details>

## 12.3 执行过程推演题

v7 的生产环境评审收到测试环境 verified、生产环境 unknown。另一条生产环境 verified 迟到，此时工作区已经是 v8。父任务可以申请写入吗？

<details>
<summary>参考答案与讲解</summary>

第一份证据环境不符，第二份没有明确结论。第三份即使环境匹配且已验证，也只适用于旧版本。应对 v8 重新取证，核对具体候选，再按授权流程处理。

</details>

## 12.4 开放思考题

把教学包分成“只读查看报告”和“申请变更”两条路径。服务未配置、子任务晚到和审批窗口关闭时分别如何操作？

<details>
<summary>参考答案与讲解</summary>

只读查看只展示有来源的事实，并标记未配置或过期。申请变更要核对任务、快照、环境、候选和授权。服务不可用时停止在未知，晚到报告只在任务仍有效且版本匹配时考虑，关闭审批窗口不产生同意。即便审批通过，仍需在写入处核验相同版本。

</details>

---

# 13. 本讲源码阅读清单

| 阅读入口 | 问题 |
| --- | --- |
| [模板解析](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/prompt-templates.ts#L90-L125) | 位置参数何时进入用户输入？ |
| [技能目录生成](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/src/core/skills.ts#L364-L395) | 哪些字段自动展示给模型？ |
| [SDK 的 MCP 装配](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/examples/sdk/14-codemode-mcp.ts) | 工厂加载与会话绑定各负责什么？ |
| [服务暴露策略测试](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/mcp-extension.test.ts#L237-L263) | 精确匹配和通配模式谁优先？ |
| [子进程生命周期](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/test/subagent-extension.test.ts#L248-L306) | 收到助手消息和进程完成差在哪里？ |
| [包依赖约定](https://github.com/earendil-works/pi/blob/v1.12.0/packages/coding-agent/docs/packages.md#declare-dependencies) | 哪些依赖由宿主提供？ |

---

# 14. 本讲总结与阶段验收

模板复用输入，技能复用方法，工具获得外部事实，扩展处理决策和生命周期。独立审查员能够组织额外证据，却不意味着授权转移。父任务仍负责核实版本、环境与审批。只有把发现、执行、证据和权限分开检查，用户才能知道一份报告所支持的结论有多大范围。

**阶段交付**　提交一份包括技能、模板、审批和检查工具的包结构图，一份已知、未知、过期和取消的决策表，以及审计片段。说明哪些结论由真实 SDK 验证，哪些只在教学数据或纸面演练中成立。

---

# 15. 下一讲预告

## 用终端呈现不确定性

第 15 讲先用文件读取演示如何显示进度和取消。随着文本增量到达，我们会逐帧检查组件怎样更新。学完再回到评审流程，思考如何让用户区分“正在等待平台”“平台未知”和“等待批准”。

---

[上一节 · 第 12 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/04-session.md#lesson-12) · [总览](README.md) · [下一节 · 第 15 讲](https://github.com/ZheningLin/codex_cloud_repository/blob/main/agent/pi/06-project.md#lesson-15)
