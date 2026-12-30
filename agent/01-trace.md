# 第 1 讲 · 跟踪一次文件修改

[课程首页](readme.md) · [完整计划](syllabus.md)

## 先猜，再看代码

假如助手最后说「文件改好了」，你会检查什么？先写下三个预测，再读下面的测试。

1. 一轮任务需要几次模型响应？
2. 文件成功落盘，但工具结果没回给模型，哪个断言能捕捉到？
3. 文件根本不存在时，测试里的助手还可能说“完成”吗？

本讲选择官方集成测试 `apply_patch_custom_tool_call_updates_existing_file`。它在测试环境里准备一个含有 `before` 的文件，让模拟模型请求替换为 `after`，再检查结果。**这是从 Core 层进入的测试**，没有实际经过 CLI 或模型服务。第 2 讲再补齐外层入口。

## 前 20 分钟 · 找证据

只需浏览器。先读每行左边的源码，自己回答，再核对右边。

| 时间 | 阅读位置 | 要找的证据 |
| --- | --- | --- |
| 0–5 分钟 | [测试的准备与断言](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/apply_patch_serialization.rs#L56-L93) | 文件名是什么？找出 `before\n`、`after\n` 以及同一个 `call_id`。 |
| 5–10 分钟 | [挂载模拟响应](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/apply_patch_cli.rs#L231-L247) 和 [两段事件流](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/apply_patch_cli.rs#L331-L348) | 数一数 `ev_completed`。第一段返回工具调用，第二段才返回助手消息。 |
| 10–15 分钟 | [测试怎样取回工具结果](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/common/test_codex.rs#L1418-L1433) | 它在捕获的请求体 `input` 里按类型和 `call_id` 找结果，随后主测试检查输出文本。 |
| 15–20 分钟 | [目标文件缺失的反例](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/tests/suite/apply_patch_serialization.rs#L96-L126) | 模拟回复是预先安排的。观察它和实际工具错误怎样同时存在。 |

## 画出时间线

```mermaid
sequenceDiagram
    participant H as 测试程序
    participant C as Core
    participant M as 模拟模型服务
    participant P as 补丁工具
    H->>C: 提交一轮任务
    C->>M: 请求 1
    M-->>C: 返回 apply_patch 调用，携带 call_id
    C->>P: 安排执行
    M-->>C: resp-1 完成
    P-->>C: 返回修改结果，关联同一 call_id
    C->>M: 请求 2，输入包含工具结果
    M-->>C: 助手消息，resp-2 完成
    C-->>H: 本轮结束
    H->>H: 分别检查发出的工具结果和文件内容
```

这是便于阅读的一种时序。工具可能与响应流的后续部分并发。关键约束是先收到完整的调用项，再执行并记录结果，随后才能在下一次请求里引用它。测试未规定文件写入与 `resp-1` 结束信号之间的严格先后。

## 接下来 80 分钟 · 从现象追到实现

**35 分钟，顺着一个变量追。** 在 [handle_output_item_done](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/stream_events_utils.rs#L315-L357) 找到 `Ok(Some(call))`，标出记录调用、安排执行和设置 `needs_follow_up` 的位置。再看 [drain_in_flight](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L2466-L2490) 如何把执行结果写入历史。最后回到 [run_turn 的继续条件](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/core/src/session/turn.rs#L524-L566)，找出除了模型要求继续之外，另一个能让循环继续的条件。

**45 分钟，做一次纸面调试。** 复制下表，给每一行补上“谁产生、谁消费、如何验证”。表中的编号为教学简写。

| 观察点 | 关键数据 | 谁产生 | 谁消费 | 如何验证 |
| --- | --- | --- | --- | --- |
| 初始文件 | `before\n` | | | |
| 第一次响应 | `apply-patch-update-file` | | | |
| 工具输出 | 修改状态和目标路径 | | | |
| 第二次请求 | `custom_tool_call_output` 与原调用 ID | | | |
| 最终文件 | `after\n` | | | |

## 最后 20 分钟 · 检查自己的解释

假设你只能删掉一个断言。删掉文件内容检查会漏掉哪种故障？删掉请求体里的工具输出检查又会漏掉什么？请用自己的图解释给同伴听。

<details>
<summary>完成后展开参考答案</summary>

- 此例有一轮任务、两次模拟模型响应、一次补丁调用。纯文本任务可能一次响应就结束。这里的“两次”只适用于这组输入。
- 文件正确但回填缺失或 ID 错误，`custom_tool_call_output` 查找会失败。若工具声称成功却未写入预期内容，`read_file_text` 后的比较能抓到。两项检查互相独立。
- 失败用例仍预设了 `apply_patch failure done` 这句消息。测试判断依据是回填的错误信息。仅凭预设的自然语言，无法推断修改成功，也无法证明真实模型会怎样应对失败。
- 在所读的普通分支中，`model_needs_follow_up || has_pending_input` 表明还有待处理输入也会影响继续决策。取消、错误与压缩等其他分支留到后续课程。

</details>

**下一讲**　如果你只拿到了 `codex exec --json` 的输出，能直接从里面找出上述两个模型请求吗？带着这个问题进入[第 2 讲](syllabus.md#w1)。
