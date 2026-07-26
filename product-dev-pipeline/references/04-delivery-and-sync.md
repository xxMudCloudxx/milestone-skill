# Delivery And Sync

## 1. 日常收口顺序

主智能体在宣布一个 slice 完成前，按以下顺序收口：

1. 复核规格一致性
2. 复核验证结果
3. 输出 Implementation Trace（较大任务必需）
4. 执行轻量 `docs-sync-check`
5. 更新必要的项目文档
6. 判断是否具备原子化 `commit`
7. 提交或明确保留为下一次 commit 的边界
8. 输出下一步建议

## 2. 轻量 docs-sync-check

日常任务默认只做轻量检查，不要每次都跑 `neat-freak`。

轻量检查至少覆盖：

- `AGENTS.md` 是否需要更新稳定规则
- `key_facts.md` 是否需要更新稳定事实
- `decisions.md` 是否需要新增或修订 ADR
- `issues.md` 是否需要记录阶段性工作
- `docs/03-实现沉淀/` 是否需要补实现说明
- `docs/03-实现沉淀/<模块>/slices/` 是否需要补 slice 实现账本

## 3. neat-freak 触发条件

只有以下情况才建议触发 `neat-freak`：

- 一个模块整体完成
- 一个阶段或 milestone 收尾
- 文档和代码明显漂移
- 需要做对外或对新智能体的干净交接

如果只是单个 slice 完成，不触发 `neat-freak`。

## 4. 里程碑与 issues 回写

- `开发里程碑.md` 只记录阶段级进展，不写碎片流水
- `issues.md` 记录细粒度阶段性工作
- 某个 slice 未通过 gate，不更新 milestone 完成度

## 5. 提交策略

- 一个通过 gate 的 slice 对应一个原子化 `commit`
- 子智能体不直接做最终提交
- 主智能体负责整理最终提交边界
- 若一次结果包含多个独立改动，先拆分再提交
- 如果并行 worker 在独立 `git worktree` 工作，主智能体收口时也要按 worktree 结果分别审查、分别提交，不把多块结果揉成一个“大 commit”
