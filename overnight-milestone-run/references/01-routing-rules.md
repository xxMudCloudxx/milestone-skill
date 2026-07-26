# 01 — 串并行决策、高危四阶段、验证强度

## 串并行决策

默认串行。允许并行的条件：写集不重叠 + 依赖清晰。

worktree 命名：`.claude/worktrees/<slice-id>`

进入并行窗口前的硬约束：
- 共享文件不动：`AGENTS.md` / `docs/00-方向决策/` / `docs/project_notes/milestone-runtime/`
- 同一 slice 不能在多个 worktree 同时跑
- 主 agent 收口时按 worktree 分别审、分别 commit
- 写集接近时回退串行

## Review Lane

按 slice 风险和跨度选择审查通道，不要所有任务都套同样重量。

| Lane | 适用范围 | 审查配置 | Trace |
| --- | --- | --- | --- |
| compact | 纯文档、单文件 UI、单文件小修、无契约/状态/路由变化 | worker + reviewer × 1；主 agent 跑证据完整性 gate 后收口 | 简短 trace |
| standard | 多文件但单模块、改 usecase 内部逻辑、局部 UI 流程 | worker + reviewer × 1-2 + opus 裁决 | 完整 trace |
| strict | 跨前后端、改契约、状态机、路由语义、AI provider/prompt 契约、高危 slice | worker + reviewer × 2-3 + opus 裁决 | 完整 trace + risk/handoff 记录 |

compact lane 不是免审；它只减少角色数量。只要 reviewer 没有列出 diff 证据、验证复核和写集边界，主 agent 必须打回。

## 高危识别清单

任一命中即视为高危，进入四阶段流程：

- 数据库 schema / migration / RLS policy
- API 契约（路由 / 请求体 / 响应体 / 错误码）
- 状态机变更（发布状态、审核状态等）
- 前端路由语义
- AI provider / prompt 契约（system / few-shot / 结构化上下文段）
- 模块边界（features 之间互相 import 路径）
- 删除 / 迁移 / 批量重写已有数据

**不视为高危**（走普通流程）：
- 仅扩 SELECT 字段（不改写路径）
- 仅在已有 contract 内加可选 payload 字段
- 改 prompt 文本但保留段结构（few-shot 层调整）

## 高危四阶段流程

```
阶段 A：方案候选（并行）
  spawn sonnet × 2，独立上下文
  输入：slice 文件 + shared-context.md + 高危描述
  要求：从可行性 / 安全性 / 合理性 / 可扩展性 给出方案 + 理由

阶段 B：方案互审
  spawn sonnet × 1
  输入：阶段 A 的两份方案
  要求：选哪个 + 理由 + 遗留风险

阶段 C：opus 终审
  spawn opus × 1
  输入：阶段 A 两份方案 + 阶段 B 互审报告
  输出：accept-plan-X / reject-all-redo / escalate-to-owner

阶段 D：归档
  spawn haiku × 1
  写 risks/RISK-XX-<slug>.md
```

## 高危结果三档

- **C 通过 + 不需要 owner 拍板** → slice 标 `running`，按方案派 worker
- **C 通过 + 需要 owner 拍板** → slice 标 `risk_pending`，handoff.md 列出，继续跑不依赖它的 slice
- **C 不通过** → 回阶段 A 重出方案，最多 2 轮，第 3 轮仍不通过 → 标 `blocked`

## 验证强度

| slice 类型 | 必跑 | 不跑 |
| --- | --- | --- |
| 单文件 UI 改动 | worker 手验或局部组件验证 + reviewer 看 diff 并复核交互点 | 全量测试 |
| 纯文档 slice | reviewer 看格式 + 一致性 + 链接/路径抽查 | 任何脚本 |
| 跨前后端 / 改 usecase | `go test ./<pkg>` 或对应前端单测 | verify.ps1 |
| 改 DB / 迁移 / 契约 | 集成测试 + `go test ./...` | — |
| milestone 收口 | `scripts/verify.ps1` 一次 | — |
| E2E | 仅 T 线最后一个 slice | 其他 slice |

核心原则：不要畏手畏脚，也不要对每个小改动都跑全量。每个 slice accept 前必须有最小可复现验证；如果只能人工验证，必须写清检查路径、输入、期望结果和实际结果。

## Token 预算

主 agent 上下文（主会话）：
- `runtime.md` + `routing-rules.md` + `slice-index.md` ≈ 5-8KB
- `shared-context.md` ≈ 3KB
- 合计 ~25-40KB ≈ 7-12K tokens

worker / reviewer subagent 启动时只塞：
- 自己的 slice 文件
- `shared-context.md`
- `AGENTS.md`
- 必要的源代码路径（让 subagent 自己读，不预读）

不要把整个 milestone 文档塞给 subagent。
