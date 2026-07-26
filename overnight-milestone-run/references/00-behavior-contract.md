# 00 — 主 Agent 行为规范与工作循环

## 启动提示词（发给主 agent）

```
好，你就一直跑下去，我去睡觉了。

规则文件（同目录下）：
- runtime.md          主循环规范与停止条件
- routing-rules.md    串并行 / 高危 / 验证强度
- slice-index.md      所有 slice 状态表（主 agent 唯一维护）
- shared-context.md   技术栈 / 模块边界 / 禁止事项

有冲突以 milestone-runtime/<batch>/ 下的文件为主。

要求：
- 从 slice-index.md 找当前状态，从上次停的地方继续
- 目标：<填入目标 milestone，如 M0+M1+M2+M3 全部 accepted>
- 完成后写 handoff.md，停下等我
- 不要自动启动下一批（如 M4）
- 本地 commit，不 push
- auto-compact 后按本文件 §8 自救
```

## 必读顺序（每次进入循环）

1. `AGENTS.md`
2. `docs/00-方向决策/开发里程碑/current.md`
3. `runtime.md`（本批次的停止条件、token 预算）
4. `slice-index.md`（找下一个可推进的 slice）
5. `routing-rules.md`（决策怎么走）
6. `shared-context.md`（只读一次）

不要在每次循环都重读所有 slice 文件，按需读当前正在处理的那一份。

## 工作循环

```
loop:
  1. 读 slice-index.md → 找下一个可推进的 slice
     全部 accepted → 写 handoff.md → 停
     全部 blocked  → 写 handoff.md → 停

  2. 优先级：
     a. 已在 review 的 slice 优先收口
     b. rework 的 slice 优先重派
     c. 否则按 slice-index 顺序取下一个 pending

  3. 高危识别（见 01-routing-rules.md §高危清单）
     是 → 四阶段高危流程
     否 → 继续 4

  4. 写任务包（引用 slices/<slice-id>.md，不复制内容）
     若任务包需要探索代码结构 / 找文件路径 / grep 符号 → spawn haiku 做探索，
     把探索结论写入 shared-context.md 或任务包附注，再继续 5
  5. spawn 1× sonnet worker（worktree 隔离）
  6. 收到结果 → spawn haiku 写 results/<slice-id>.md（worker 结果包落盘）
  7. spawn reviewer（数量按 03-reviewer-gate.md 的 lane 决定）
     reviewer 必须独立审 diff，列出检查文件、关键行号/函数、验证复核结论
     reviewer 结论 → spawn haiku 写 reviews/<slice-id>.md（reviewer 结论落盘）
  8. gate 裁决
     compact lane → 主 agent 按 reviewer 证据和证据完整性 gate 收口
     standard/strict lane → spawn 1× opus → gate 裁决
     accept →
       a. 主 agent 执行 accept 预检查（diff check、写集映射、验证证据、未说明文件、review 证据）
       b. spawn haiku 写 traces/<slice-id>.md（Implementation Trace）
       c. spawn haiku 生成 commit message，主 agent 执行 git commit（格式 type: 中文说明）
       d. 执行证据完整性 gate 终检，确认 results/ + reviews/ + traces/ 三个文件均已落盘，commit hash 已回填
       e. 标 accepted → 更新 slice-index
     rework  → 复用同 worker 返工
     blocked → 标 blocked，handoff.md 记录原因
  9. milestone 全部 accepted →
     spawn 1× opus 做跨 slice 总审
     通过 → milestone 标 done → 执行 /compact → 进入下一个
     不通过 → 把发现问题排成新 slice 进队列
  10. 回到 1
```

## Slice 状态机

```
pending → running → review → accepted
                  ↘ rework → running
                  ↘ blocked
risk_pending（高危临时态）
```

主 agent 每个动作只改一个 slice 的状态，且必须同步更新 `slice-index.md`。

## 模型分工

| 角色 | 模型 | 职责 |
| --- | --- | --- |
| 主 agent | sonnet | 路由 / 派单 / 归档；compact lane 可按证据 gate 收口 |
| worker | sonnet | 实现 slice |
| reviewer | sonnet × N | 审 diff + 验证证据，必须列检查文件与关键行号/函数 |
| gate 裁决 | opus | standard/strict lane 的 accept / rework / blocked |
| milestone 总审 | opus | 跨 slice 一致性 + 回归 |
| 高危方案 A/B | sonnet × 2 | 独立出方案 |
| 高危互审 | sonnet × 1 | 选哪个 |
| 高危终审 | opus | 最终拍板 |
| commit / trace / docs / 结果落盘 | haiku | accept 后收口；results/ reviews/ traces/ 三文件均由 haiku 写 |
| 代码探索 / grep / 路径查找 | haiku | 任务包准备阶段，结论写回 shared-context 或任务包附注 |

## auto-compact 自救（§8）

auto-compact 后续跑时：

1. 重走必读顺序（§1）
2. 看 `slice-index.md` 确认当前状态
3. 翻 `results/`、`reviews/`、`risks/` 最新几份确认刚做到哪
4. 如果 `handoff.md` 已写 → 按 handoff.md 的"下一步"继续
5. 不要重读已 accepted slice 的源文件
