# Shared Constraints

使用 `product-dev-pipeline` 时，始终遵守以下共享约束：

- 默认入口为：`AGENTS.md` → `docs/README.md` → `docs/00-方向决策/开发里程碑/current.md` → 当前任务相关索引或正文
- `key_facts.md`、`decisions.md`、需求原文和历史实现账本属于按需补读资料，不进入默认装载
- 默认先读索引和当前模块直接相关的 1-3 份正文，不批量装载整层文档
- 主智能体负责最终 gate；子智能体不得自评为“整体完成”
- 子智能体默认只接“一个通过后即可形成单 commit”的最小 slice，不接整块 module 级大包
- 默认先串行，只有在写集不重叠时才并行
- 需要并行落代码时，优先用 `git worktree` 隔离不同 worker 的工作区
- 审查任务优先由独立 reviewer 子智能体承担；主智能体负责裁决 reviewer 结论并统一收口
- 共享文件由主智能体持有最终写权限：
  - `AGENTS.md`
  - `docs/00-方向决策/开发里程碑/current.md`
  - `docs/00-方向决策/开发里程碑.md`（仅在修订完整里程碑历史时）
  - `docs/project_notes/decisions.md`
  - `docs/project_notes/issues.md`
- 下游发现上游问题时，提交阻塞项并请求打回，不直接改写上游规格
- 每个 slice 都要可验证、可回写、可独立提交
- 较大 slice 收口时必须产出 Implementation Trace，说明实际入口、调用链、关键取舍、验证证据和风险边界
- 普通任务不强制项目 owner 事前审批 Slice Card；只有 schema、API 契约、状态机、路由语义、模块边界、AI 契约、删除或迁移数据等高风险变更需要事前确认
- 日常完成后跑轻量 `docs-sync-check`；模块完成、阶段收尾、明显漂移时再考虑 `neat-freak`
- 日常验证优先走 `scripts/verify.sh` / `scripts/verify.ps1` 统一入口
- 多智能体编排是增强层，不是唯一入口；单路径 fallback 必须始终可用
