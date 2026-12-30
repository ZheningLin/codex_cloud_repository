# Codex Agent 工程实现 · 16 讲教学计划

[课程首页](readme.md) · [第一课练习](01-trace.md)

## 实验约定

各讲沿用同一项任务。你要在临时目录里把 `note.txt` 的整行 `before` 改成 `after`，重新读取后报告结果。后面依次加入拒绝、文件冲突、断流和重启。每次只改一个条件，便于判断究竟是哪层出了问题。

教学原型只实现足以观察行为的接口。`ScriptedModel` 按请求次序返回预设事件，`ToolRegistry` 保存可调用的工具，`Session` 保存历史。先在内存里跑通逻辑，再引入真实临时文件。下文的步数限制、日志格式、只读审查员与冲突规则都是**课程设计**，不代表 Codex 的默认实现。

源码链接均指向 `rust-v0.160.0`。可以直接在线阅读。偏好本地搜索时，在课程仓库外的空闲目录执行以下命令，需要 Git 和 ripgrep。

```bash
git clone --depth 1 --branch rust-v0.160.0 https://github.com/openai/codex.git codex-study
cd codex-study/codex-rs
git rev-parse HEAD
rg -n 'run_turn\(|needs_follow_up|drain_in_flight' core/src/session/turn.rs
rg -n 'apply_patch_custom_tool_call_updates_existing_file' core/tests/suite
```

每讲用三句话回答以下问题。

**我预测会发生什么？哪个函数或测试支持它？改掉哪个条件能推翻预测？**

读不懂整份文件时，先看链接附近的分支和返回值。

<a id="w1"></a>
## 第 1 周 · 从一次请求看全局

### 01　谁真正修改了文件？

完成[第一课练习](01-trace.md)。从测试的最终断言倒推到两段模拟响应，再画出用户、运行时、模型和工具各自承担的工作。解释为什么文件落盘与结果回填需要两份证据。

### 02　客户端、App Server 和 Core 怎样对话？

- **追源码**　从 [进程内客户端](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/exec/src/lib.rs#L986) 找到 `ThreadStart`、`TurnStart` 和通知循环。对照 [App Server 协议](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/app-server-protocol/src/protocol/common.rs#L1032)、[输入转交](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/app-server/src/request_processors/turn_processor.rs#L652) 和 [CLI 事件](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/exec/src/exec_events.rs#L11)。
- **动手**　画三列对照表，分别放入 App Server 的 `turn/start` 请求和 `turn/completed` 通知、CLI 的 `turn.started` 与 `turn.completed`、模型流的 `ResponseEvent::Completed`。把第一课的事件放回所属层。
- **过关**　说明为什么不能从一个 `turn.completed` 推出只请求了一次模型。指出第一课没有覆盖的客户端边界。

<a id="w2"></a>
## 第 2 周 · 会话、任务和主循环

### 03　哪些状态跨轮保留，哪些只活一次？

- **追源码**　从 [start_thread](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/thread_manager.rs#L1036) 和 [start_or_steer_turn](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/codex_thread.rs#L366) 进入运行时。对照 [Session](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/session.rs#L60)、[TurnContext](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn_context.rs#L305)、[StepContext](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/step_context.rs#L21)。留意 `Arc` 指向的共享对象。
- **动手**　给线程 A 连续提交“记住文件名 note.txt”“读刚才的文件”，再在线程 B 提交第二句话。画出历史、当轮参数和当步工具表分别由谁持有。
- **过关**　A 能从自己的历史取得文件名，B 不会借用 A 的历史。能区分线程、活动任务和操作系统线程。

### 04　一轮何时继续，何时停止？

- **追源码**　沿 [RegularTask::run](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tasks/regular.rs#L40) → [run_turn](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L163) → [采样结果](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L524) 阅读。搜索 `model_needs_follow_up` 和 `has_pending_input`。
- **动手**　实现一个脚本模型。脚本 A 直接回答。脚本 B 先请求 `read_note`，收到固定结果才回答。脚本 C 永远请求同一工具。先用一个返回常量的函数模拟读取。设最多 4 步。
- **过关**　A 请求 1 次，B 请求 2 次，C 在第 4 步后以超限结束。把 B 的工具结果删掉，测试必须失败。

**阶段检查**　不用源码，手绘一轮两次请求的时序，标出请求次数、工具次数和终止条件。若说不清“响应完成”和“任务完成”的差别，先重做第 1 讲。

<a id="w3"></a>
## 第 3 周 · 上下文组装和模型通信

### 05　同一个问题，换个工作目录为什么答案会变？

- **追源码**　看 [项目指令加载](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/agents_md.rs#L58)、[从根到工作目录的测试](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/agents_md.rs#L448) 和 [build_prompt](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L1583)。区分基础指令、作为输入项出现的上下文、历史和可见工具。
- **动手**　用两组虚拟目录数据模拟根目录与子目录各有一份 `AGENTS.md`，只改变工作目录。保存两份请求快照，比较指令顺序、历史和工具清单。
- **过关**　指出新增或消失的指令来自哪个文件。再看 [同目录的覆盖文件测试](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/agents_md.rs#L317)，区分同级候选文件选择与跨目录拼接。

### 06　流式响应何时足够完整，可以执行工具？

- **追源码**　读 [ModelClientSession::stream](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/client.rs#L2218)、[ResponseEvent](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/codex-api/src/common.rs#L81) 和 [OutputItemDone 分支](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L2675)。区分传输方式、模型事件和结构化的 [ResponseItem](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/protocol/src/models.rs#L1012)。
- **动手**　把同一组工具参数拆成不同大小的片段回放。教学解析器只在收到完整调用项并通过参数校验后分发。另造一条只有半段参数就断开的流。
- **过关**　改变切片位置不改变调用参数。半段输入不触发工具。完整调用项与整个响应的完成信号分开记录。

<a id="w4"></a>
## 第 4 周 · 工具系统

### 07　从工具描述到函数调用，中间检查什么？

- **追源码**　沿 [完整输出项处理](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/stream_events_utils.rs#L315) → [build_tool_call](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/router.rs#L248) → [注册表分发](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/registry.rs#L527) 追踪工具名、参数和 `call_id`。找出模型可见的规格与运行时处理函数各在哪里保存。
- **动手**　把固定读取改成注册工具 `read_note(name)`。注册表只允许访问预先列出的样例名。加上未知工具、非字符串参数、重复调用 ID 三个反例。
- **过关**　错误能关联到原调用。非法输入不会运行处理函数。记录调用 ID 与响应项 ID 的不同用途。

### 08　并发执行时，结果如何与调用配对？

- **追源码**　阅读 [ToolCallRuntime](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/parallel.rs#L77)、[drain_in_flight](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L2466) 和 [响应尚未结束时的工具测试](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/tool_parallelism.rs#L304)。关注 `FuturesOrdered` 的消费顺序。
- **动手**　发出读取 A、B 两次调用。用可控事件让 B 先完成，分别记录开始顺序、完成顺序、回填顺序。原型让独立读取并发，写入串行。
- **过关**　强制 B 先完成也不会把 B 的内容交给 A。能解释为什么并发执行仍然可以按提交顺序收集结果。

**阶段检查**　让预设模型在同一响应里发出两次读取调用，再汇总结果。检查第二个请求的输入，要求每个调用恰有一份匹配的结果。只有最终答案正确还不够。


<a id="w5"></a>
## 第 5 周 · 权限与执行

### 09　同一条命令为什么有时需要批准？

- **追源码**　从 [命令入口](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/handlers/unified_exec/exec_command.rs) 读到 [ToolOrchestrator::run](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/orchestrator.rs#L122)，对照 [命令审批条件](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/runtimes/unified_exec.rs#L199) 和 [补丁审批条件](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/runtimes/apply_patch.rs#L147)。分别找出“是否询问用户”和“执行时受什么约束”的决策点。
- **动手**　让原型允许读取样例，写入前询问，拒绝样例外操作。用函数桩模拟命令成功、非零退出和超时，记录退出状态、输出和调用次数。不接入任意 Shell 执行。
- **过关**　未授权时执行次数为零。即使同意写入，执行器也可能因权限不足而失败。能区分策略拒绝、执行环境阻止和命令自身失败。教学策略表不能替代操作系统沙箱。

### 10　补丁写入如何避免覆盖别人的修改？

- **追源码**　对照 [补丁处理器](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/handlers/apply_patch.rs#L316)、[补丁解析器](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/apply-patch/src/parser.rs#L145) 和 [第一课测试](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/apply_patch_serialization.rs#L56)，找出参数、预期修改和真实文件结果分别在哪里验证。
- **动手**　只针对固定的临时文件实现 `replace_line(expected, new)`。批准后重新读取，旧行唯一匹配时才替换，再读回校验。模拟审批期间别人把 `before` 改成 `other`。
- **过关**　成功时只改变目标行。拒绝、目标缺失、旧行重复或冲突时不写入。说明为什么“先读再写”仍有并发窗口，以及何时需要锁或版本控制。

<a id="w6"></a>
## 第 6 周 · 有限上下文与恢复

### 11　上下文装不下时，哪些事实不能丢？

- **追源码**　从 [ContextManager](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/context_manager/history.rs#L91) 看历史如何组织，比较 [采样前检查](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L1298) 与 [自动压缩](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L1471)。再看 [显式压缩入口](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/compact.rs#L141)。
- **动手**　给原型设 8 条历史项的教学预算，用确定性摘要替换旧的完整轮次。保留当前目标、拒绝记录、最新文件状态和未完成调用。真实模型窗口按 token 衡量，条目数只用于模拟。
- **过关**　在预算内、刚超限、单个结果过大三种输入下测试。工具调用与结果不被拆散。放不下必要信息时明确报错。压缩前后回答“用户拒绝过什么”应一致。

### 12　关掉进程再打开，怎样知道该从哪里继续？

- **追源码**　查看 [RolloutRecorder](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/rollout/src/recorder.rs#L86)、[历史重建](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/rollout_reconstruction.rs#L169) 与 [压缩后恢复和分叉的测试](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/compact_resume_fork.rs)。分别描述运行时状态、落盘记录和下次模型输入。
- **动手**　原型把带序号的事件写成 JSONL。分别在“准备执行”“文件已写但尚未记成功”“成功已记录”三个时点重建新会话。回放只重建状态，不执行工具。
- **过关**　已完成的写入不再执行。结果不确定时先比对文件与预期，再决定是否需要人工确认。说明为什么仅记录 `call_id` 无法保证跨进程恰好写一次。

**阶段检查**　制作一份压缩后重启的记录。由另一个人只看该记录，回答“当前目标、用户授权范围、最后确认的文件状态、下一步需要核实什么”。

<a id="w7"></a>
## 第 7 周 · 扩展与协作

### 13　什么时候写 Skill，什么时候接 MCP？

- **追源码**　看 [显式技能选择](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/skills/src/selection.rs#L42)、[技能与插件处理](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L1032)，对照 [McpHandler](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tools/handlers/mcp.rs#L51) 和 [MCP 工具可见性测试](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/mcp_tool_exposure.rs)。Skill 可以提供操作流程和资源，MCP 是连接外部工具与服务的协议。
- **动手**　把“修改后必须读回”写成一段工作指令。另用本地桩模拟 MCP 服务的工具列表和 `check_note` 调用，返回检查结果或超时。画出两者分别如何影响一次请求。
- **过关**　服务超时后，报告明确标记“外部检查未完成”。工具返回的文字不能自行扩展写权限。能说明技能被选中、工具被发现、调用获准是三个不同问题。

### 14　多个 Agent 怎样避免写入冲突？

- **追源码**　读 [子智能体创建](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/agent/control/spawn.rs#L274)、[中断和状态查询](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/agent/control.rs#L299) 与 [恢复后的身份测试](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/multi_agent_resume.rs#L173)，标出父子任务间传递的标识与状态。
- **动手**　用两个脚本模型模拟编辑者和只读审查员。编辑者提交候选差异，审查员只返回意见和所看版本。父任务重新核对版本并独占写入。模拟审查超时和旧版本意见迟到。
- **过关**　审查员无法调用写工具。过期意见不能触发写入。超时按原型约定停止写入。比较单智能体和双智能体的额外请求数，说明什么情况下值得分工。

<a id="w8"></a>
## 第 8 周 · 故障处理和毕业验收

### 15　断流、取消和重试有什么不同？

- **追源码**　对比 [响应提前关闭](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/stream_no_completed.rs#L27)、[失败后的下一轮](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/stream_error_allows_next_turn.rs#L21) 和 [中断长工具](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/abort_tasks.rs#L31)。从 [abort_all_tasks](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/tasks/mod.rs#L536) 追到取消后的收尾逻辑。
- **动手**　给模型请求设置有限重试次数，给工具设置取消点。只记录轮次、步骤、调用 ID、耗时、终态和错误类别。依次注入调用项未收全、写入后断流、等待批准时取消。
- **过关**　三种故障有不同的处理记录。取消后无新写入，已发生的写入不会自动撤销。下一轮可以正常启动。

### 16　交付一个能解释行为的 Mini Agent

用同一个入口回放下列场景。成功路径包含读取、提出修改、批准、写入、再次读取和报告。每次从独立临时目录开始，保留请求快照、事件序列、实际写入次数和最终内容。

| 场景 | 故障或输入 | 可验证结果 |
| --- | --- | --- |
| 正常修改 | `before`，批准 | 写 1 次，读回 `after`，回填 ID 匹配 |
| 拒绝操作 | 用户拒绝写入 | 写 0 次，保留 `before`，报告拒绝 |
| 外部修改 | 批准前变为 `other` | Agent 写 0 次，保留 `other`，报告冲突 |
| 无效调用 | 未知工具或参数不全 | 处理函数未运行，错误关联到请求 |
| 并发读取 | B 早于 A 完成 | A、B 各自拿到正确内容 |
| 断流重试 | 写成功后模型连接断开 | 总写入次数仍为 1，不重复执行 |
| 恢复会话 | 压缩后重启 | 目标与约束可恢复，已完成操作不重放 |
| 主动取消 | 等待批准时取消 | 当前轮停止，迟到的批准无效，下一轮可用 |
| 外部检查失败 | 检查服务超时 | 分开报告文件状态与检查状态 |
| 过期审查 | 意见基于旧版本 | 不依据旧意见写文件，要求重新审查 |

**毕业标准**　提交一张架构图、一份能离线运行的原型、上述 10 组自动化用例，以及一次失败复盘。每个用例至少检查一个实际状态和一个事件。拒绝后仍写入、重复写入或虚报成功时，优先修复并补回归测试。

**选修**　选一个模块换成 Rust，或对照更新版 Codex 重走第一课。列出哪些符号变了、哪些行为仍被测试保护、哪些结论需要重验。
