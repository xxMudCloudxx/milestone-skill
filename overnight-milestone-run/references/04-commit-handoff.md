# 04 — Commit 边界、Haiku 写法、Handoff 格式

## Commit 规范

- 每个 accepted slice → 一个原子化 commit
- 仅本地 commit，不 push
- 格式：`<type>: <中文说明>`
  - type ∈ {feat, fix, docs, refactor, test, chore, perf}
  - 中文说明简洁描述核心交付，不超过 30 字
- 并行 worktree 各自 commit，不合并成大 commit
- commit 前必须通过 `03-reviewer-gate.md §证据完整性 Gate`
- commit 后必须把 commit hash 回填到 `traces/<slice-id>.md` 或 `slice-index.md`

## Haiku 写 Commit Message

haiku subagent 输入：
- accepted slice 的任务包（slice-id + 写集范围）
- result 包变更文件列表
- opus gate 裁决结论

haiku 输出 commit message 后由主 agent 执行 `git commit`。

示例输出：
```
feat: M1-S1 发布等待状态卡片五态实现
```

## Implementation Trace 格式

haiku 同时写 `docs/03-实现沉淀/<module>/slices/YYYY-MM-DD-<slice-id>.md`：

```md
# <slice-id>

## 元信息
- 所属 milestone：
- 所属 module：
- Review lane：compact / standard / strict
- 对应 commit：

## 实际交付
<一段话描述核心交付>

## 代码入口点
- `<文件路径>`（<行数>行）— <职责>

## 调用链
<主流程调用链，一行>

## 关键状态与数据流
- <状态/数据从哪里来、如何变更、写到哪里>

## 关键权衡
1. <权衡点 + 理由>

## 验证证据
- <验证命令 + 结论>
- <人工验证路径、输入、期望、实际结果；无则写无>

## 审查证据
- Reviewer：
- 检查过的关键文件/函数：
- 证据完整性 Gate：

## 遗留风险
1. <风险描述>

## Owner 快速理解
- 先看：
- 再看：
- 最容易误解：
```

compact lane 可以写简短 trace，但不得省略：元信息、实际交付、代码入口点、验证证据、审查证据、Owner 快速理解。

## Handoff.md 格式

每次 milestone 收口或停止前，主 agent 写/更新 `handoff.md`：

```md
# Handoff（owner 起床第一眼）

## 0. 一句话摘要
<当前进度 + 下一步>

## 1. 当前批次进度
- 已 accepted：N / 总数
- 当前 milestone：MX（状态）
- 阻塞 / risk_pending：<无 或 具体描述>

## 2. 各线交付总结
### P 线 / E 线 / T 线（按实际情况）
| Slice | Commit | 内容 |

## 3. 全量 commit 一览
<git log --oneline 输出>

## 4. Owner 起床后建议动作（按优先级）
1. （必做）...
2. （决策）...

## 5. 遗留 tech debt（非阻塞）
- <文件:行号>：<描述>

## 6. 阻塞与 risk_pending
<无 或 具体描述>

## 7. 终止说明
<主 agent 为什么停下来>
```

## Owner 同步触发条件

以下情况必须更新 handoff.md：
- 一个 risk 进入 `risk_pending`
- 一个 slice 进入 `blocked`
- 一个 milestone 完成
- subagent 调用次数累计 > 100（token 预算告急）
- 最终收口
