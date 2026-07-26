# 03 — Reviewer 五道 Gate + Opus 裁决

## Reviewer 配置

| slice 类型 | reviewer 数量 |
| --- | --- |
| compact lane：纯文档 / 单文件 UI / 单文件小修 | reviewer × 1，主 agent 证据 gate 收口 |
| standard lane：多文件单模块 / 改 usecase 内部逻辑 | reviewer × 1-2 + opus |
| strict lane：跨前后端 / 改契约 / 跨 3+ 模块 / 高危 slice | reviewer × 2-3 + opus |

reviewer 之间无依赖，并行。
reviewer 只输出审查结论 + 缺陷清单，不直接修改代码。

## Reviewer 证据要求

reviewer 必须独立审查真实 diff，不能只复述 worker 结果包。每份 review 至少包含：

- 实际检查过的文件路径
- 关键行号、函数、组件或配置项
- 对写集是否越界的判断
- 对 worker 验证证据的复核；如 reviewer 亲自跑了命令，写明命令和结果
- 未亲自运行验证时的原因，以及是否仍足以 accept
- 明确结论：`accept` / `rework` / `blocked`

缺少上述证据时，主 agent 或 opus 不得 accept；应打回补审或重派 reviewer。

## 五道 Gate

### Gate 1：规格一致性
- 交付文件是否覆盖 slice 文件中的所有验收标准
- 是否有未说明的规格偏离
- 是否引入了规格外的功能（over-engineering）

### Gate 2：边界纪律
- 文件行数是否超过 150 行
- 是否有跨 feature 的直接 import
- 是否有新增的全局状态（Zustand / Redux）
- 后端：是否有跨 usecase 的直接调用

### Gate 3：验证结果
- worker 提供的验证证据是否充分（typecheck / go test / 手验截图）
- 验证命令是否符合 `01-routing-rules.md §验证强度` 要求
- 每个 slice 是否具备最小可复现验证；人工验证是否写清路径、输入、期望和实际结果
- 有无明显的回归风险

### Gate 4：文档同步
- 如果改了 API 契约 / 数据模型 / 状态机，对应文档是否同步
- Implementation Trace 是否已写或已标 TODO

### Gate 5：提交就绪
- 改动是否可以形成一个原子化 commit
- commit message 是否符合格式（`type: 中文说明`）
- 是否有调试残留（console.log / fmt.Println / TODO 未处理）

## 证据完整性 Gate

任何 slice 标记为 `accepted` 前，主 agent 必须执行并记录以下检查。任一失败则结论改为 `rework` 或 `blocked`：

- `git diff --check` 通过
- 所有 modified / added / deleted 文件都能映射到 slice 写集或已解释的文档回写
- 没有未说明的 untracked 文件、调试残留、临时文件或生成物
- reviewer review 中包含真实 diff 证据和验证复核
- worker 的验证证据满足 `01-routing-rules.md §验证强度`
- trace 已能说明实现入口、调用链/数据流、验证证据和风险边界
- commit 完成后，commit hash 已回填到 trace 或 `slice-index.md`

## Opus 裁决格式

opus subagent 综合 reviewer 意见后输出：

```
VERDICT: accept / rework / blocked

## 通过的 gate
- Gate N: ...

## 阻塞项（rework / blocked 时必填）
1. <具体问题，含文件路径和行号>
2. ...

## 返工指令（rework 时）
- <具体要求，worker 可直接执行>

## 阻塞原因（blocked 时）
- <为什么无法继续，需要什么外部输入>
```

compact lane 不强制 opus，但主 agent 的收口输出必须使用同样的 verdict 格式，并附上证据完整性 Gate 结果。

## Milestone 总审（opus）

milestone 所有 slice accepted 后触发，输入：
- 该 milestone 所有 slice 的 trace 文件
- slice-index.md 当前状态

重点检查：
- 跨 slice 的接口一致性（前端调用的 API 字段和后端返回的是否对齐）
- 是否有回归（新 slice 是否破坏了已 accepted 的 slice）
- 是否有未列出的偏离或遗留 TODO 影响 milestone 完整性

输出：
```
MILESTONE VERDICT: done / issues

## Issues（如有）
- <描述 + 建议新建 slice 的范围>
```
