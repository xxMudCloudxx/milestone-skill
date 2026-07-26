---
name: overnight-milestone-run
description: 夜间无人值守里程碑推进 skill。用于启动主 agent 按 runtime.md 定义的工作循环跑完指定 milestone 批次（M0→M3），通过 slice-index.md 恢复断点，自动派发 worker/reviewer/opus subagent，最终写 handoff.md 后停下等 owner 验收。Use when you need to run a full overnight milestone batch autonomously, resume from a compacted context, or coordinate worker/reviewer/opus subagent chains for this repository.
---

# Overnight Milestone Run

## Overview

本 skill 把"夜间无人值守跑完一批里程碑"这个重复性工作标准化。

它不是自动生成代码的魔法按钮，而是一套主 agent 行为规范：

1. 从 `runtime.md` + `slice-index.md` 找当前执行点
2. 按优先级（review 中 > rework > pending）选下一个 slice
3. 需要探索代码结构 / grep 路径时 → spawn haiku 先探索，结论写回 shared-context
4. 高危识别 → 四阶段处理或普通派单
5. 派 sonnet worker → spawn haiku 落盘 results/<id>.md
6. 派 sonnet reviewer × N → spawn haiku 落盘 reviews/<id>.md
7. reviewer 必须独立审 diff、列证据；低风险 compact lane 由主 agent 收口，高风险/跨模块走 opus gate 裁决
8. accept → 先过证据完整性 gate，再由 haiku 写 traces/<id>.md + git commit，确认三文件和 commit hash 后标 accepted
9. milestone 全部 accepted → opus 总审 → milestone done → /compact → 进入下一个
10. 里程碑收口后写 handoff.md → 停

auto-compact 后按 `runtime.md §8` 自救，从 slice-index.md 恢复执行点。

## 必读顺序

使用本 skill 时，主 agent 按以下顺序加载：

1. `references/00-behavior-contract.md` — 主 agent 行为规范与工作循环
2. `references/01-routing-rules.md` — 串并行决策、高危四阶段、验证强度
3. `references/02-worker-packet.md` — 派 worker 的任务包格式
4. `references/03-reviewer-gate.md` — reviewer 五道 gate + opus 裁决
5. `references/04-commit-handoff.md` — commit 边界、haiku 写法、handoff.md 格式

auto-compact 后只需重读 00 + 01，其余按需。

## Operating Rules

- 主 agent 负责路由/派单/归档；低风险 compact lane 可按 reviewer 证据收口，高风险、跨模块或争议 slice 必须交 opus 裁决
- worker 不动 `slice-index.md`，只有主 agent 改
- 高危 slice 进 `risk_pending` 后继续跑其他不依赖它的任务，不整批停摆
- `scripts/verify.ps1` 只在 milestone 收口跑一次；每个 slice accept 前必须有最小可复现验证或明确人工验证证据
- commit 由 haiku 写 message，格式 `feat/fix/docs/refactor/test/chore: 中文说明`
- 仅本地 commit，不 push
- 每个 accepted slice 一个原子化 commit
- reviewer 结论必须包含实际检查文件、关键行号/函数、diff 判断和验证复核；缺少证据时不得 accept
- accept 前必须通过证据完整性 gate：`git diff --check`、写集映射、未说明文件检查、验证证据检查、trace/commit 回填检查

## Stage Router

| 当前意图 | 读取的 references |
| --- | --- |
| 启动 / 恢复主循环 | `00-behavior-contract.md` |
| 串并行 / 高危决策 | `01-routing-rules.md` |
| 派 worker 任务包 | `02-worker-packet.md` |
| 审查 + opus 裁决 | `03-reviewer-gate.md` |
| commit + handoff | `04-commit-handoff.md` |

## Invocation Examples

- `Use $overnight-milestone-run to resume the current milestone batch from slice-index.md and keep running until Milestone is done.`
- `Use $overnight-milestone-run to start from M0 and run through M3, writing handoff.md when complete.`
- `Use $overnight-milestone-run to recover after auto-compact and continue from the last accepted slice.`
