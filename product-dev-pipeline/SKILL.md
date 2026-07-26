---
name: product-dev-pipeline
description: 项目级开发编排母 skill，用于按里程碑把复杂任务拆成可验证 slice，并由主智能体统一调度、审查、回写文档和收口提交。Use when Codex needs to coordinate milestone-based development, main-agent/subagent collaboration, task routing, review gates, docs sync, or atomic commit boundaries for this repository.
---

# Product Dev Pipeline

## Overview

把这个 skill 当成项目级编排器来用。

它不是“自动写完所有代码”的工作流，而是把复杂任务稳定地拆成：

1. 读取规格
2. 锁定当前 milestone 与 slice
3. 把 slice 压到可独立提交的最小粒度
4. 生成任务包
5. 决定串行或并行
6. 用独立 reviewer 审查结果并打回或收口
7. 产出实现账本，解释实际实现路径
8. 执行文档同步与原子化提交

默认保留单路径 fallback。

## 必读顺序

使用本 skill 时，按以下顺序加载：

1. `references/00-shared-constraints.md`
2. `references/01-routing.md`
3. `references/02-task-packet.md`
4. `references/03-review-gate.md`
5. `references/04-delivery-and-sync.md`
6. `references/05-implementation-trace.md`
7. `references/06-runtime-ledger.md`

如果当前任务只处在某个子阶段，也至少先读取 `00-shared-constraints.md`、该子阶段对应文件，以及收口阶段的 `05-implementation-trace.md`。
如果任务涉及夜间无人值守、主智能体 / 子智能体长时间编排或换聊天窗口续跑，还必须读取 `06-runtime-ledger.md`。

## Operating Rules

- 主智能体负责读规格、拆 slice、决定串并行、审查结果、更新进度和统一提交。
- 子智能体只负责被授权的写入范围，不负责最终验收和最终提交。
- 默认把 slice 控制在“一次通过 gate 后就能形成一个 commit”的粒度，不给子智能体一次性派发整块 module。
- 默认先串行；只有在写集不重叠且依赖清晰时才并行。
- 进入并行实现时，优先使用独立 `git worktree` 隔离不同 worker 的写集，避免前后端或 db 改动在同一工作区交叉。
- 审查任务优先交给独立 reviewer 子智能体，主智能体只保留 milestone、门禁裁决、文档同步和提交边界。
- 主智能体不得在规格未确认时直接放行实现。
- 子智能体结果未通过审查 gate 时，主智能体必须打回，不得直接宣称完成。
- 日常任务优先执行轻量 `docs-sync-check`；不要对每个小任务都运行 `neat-freak`。
- `neat-freak` 只在模块完成、阶段收尾、文档明显漂移或交接前触发。
- 普通实现任务不要求项目 owner 事前审批 Slice Card；主智能体只需说明当前 slice 和预计写集即可推进。
- 较大任务完成后必须产出 Implementation Trace，说明实际入口、调用链、关键取舍、验证证据和风险边界。
- 涉及 schema、API 契约、状态机、路由语义、模块边界、AI provider / prompt 契约、删除或迁移数据的高风险变更，开工前必须先输出简版 Slice Card 并等待确认。
- 夜间无人值守或需要换聊天窗口续跑时，主智能体必须维护运行时账本，记录当前批次、任务包、子智能体结果、review gate 与恢复入口。
- 如果当前会话不适合多智能体协作，主智能体按同一套契约单路径执行。

## Stage Router

| 当前意图 | 读取的 references |
| --- | --- |
| 先按当前优先级拆 milestone / module / slice | `01-routing.md` |
| 给子智能体发任务包 | `02-task-packet.md` |
| 审查结果、决定打回或收口 | `03-review-gate.md` |
| 更新文档、提交 commit、决定是否需要 neat-freak | `04-delivery-and-sync.md` |
| 输出实现账本、补实现沉淀 | `05-implementation-trace.md` |
| 夜间无人值守 / 换窗口续跑 / 子智能体上下文复用 | `06-runtime-ledger.md` |

如果用户要求“从头编排一个复杂模块”，按完整顺序读取全部 references。

## Output Contract

- 编排阶段：产出当前 milestone、module、slice、是否需要 `git worktree`、是否需要 reviewer、串并行决策和任务包。
- 审查阶段：产出通过 / 打回结论、阻塞项、返工要求，以及该结果是否已经具备单 commit 边界。
- 收口阶段：产出验证结果、Implementation Trace、文档回写动作、原子化提交边界和下一步建议。
- 运行时续跑阶段：产出或更新 runtime ledger，包括恢复入口、共享上下文包、slice 队列、任务包、结果包、review gate 和下一步执行点。

## Invocation Examples

- `Use $product-dev-pipeline to break Phase 2 into milestone-safe slices and route the first implementation task.`
- `Use $product-dev-pipeline to act as the main agent, review subagent results, and decide whether to accept or rework them.`
- `Use $product-dev-pipeline to coordinate docs sync, milestone updates, and atomic commits for this module.`
- `Use $product-dev-pipeline to run overnight from the current milestone and maintain a runtime ledger for handoff.`
