# 02 — Worker 任务包格式

## 任务包模板（主 agent 发给 worker）

```
任务标识：<slice-id>
任务包文件：docs/project_notes/milestone-runtime/<batch>/slices/<slice-id>.md
共享上下文：docs/project_notes/milestone-runtime/<batch>/shared-context.md
所属 milestone：M0 / M1 / M2 / Mx
worktree：.claude/worktrees/<slice-id>（或"主工作区"）

完成后按结果包模板返回。
不要修改 slices/*.md（这是规格，只读）。
不要修改 slice-index.md（主 agent 维护）。
不要修改 runtime.md / routing-rules.md。
```

## Worker 行为规范

- 只修改任务包指定的写集范围
- 遇到规格不清晰时，写 `TODO:` 注释并在结果包里说明，不要自行扩大范围
- 验证强度按 `01-routing-rules.md §验证强度` 执行，不要多跑也不要少跑
- 每个结果包必须提供最小可复现验证；如果只能人工验证，写清检查路径、输入、期望结果和实际结果
- 文件行数不超过 150 行（项目硬约束）；超出时主动拆分并在结果包说明
- commit 不由 worker 发起，由主 agent 收口后统一提交

## 结果包模板（worker 返回给主 agent）

```
## 结果包：<slice-id>

### 交付文件
- 修改：<文件路径>（<行数>行）
- 新建：<文件路径>（<行数>行）

### 验证证据
- <跑了什么命令，输出是什么>
- <typecheck / go vet / go test 的结果>
- <人工验证路径、输入、期望结果、实际结果；无则写无>

### 偏离说明（如有）
- <与规格的差异及原因>

### 遗留 TODO（如有）
- <未完成项及原因>

### 风险提示（如有）
- <潜在问题>
```

## 常见 Worker 错误（reviewer 重点检查）

- 修改了 slice-index.md 或 slices/*.md
- 文件行数超过 150 行未拆分
- 跨 feature 直接 import（违反模块边界规则）
- 用了 `useState` 存服务端数据（应用 TanStack Query）
- 用了裸 `fetch`（应用 `fetchJson`）
- 写了 `any` 类型（应用 `unknown` 并 narrow）
- 未跑要求的验证步骤就返回结果
