# Runtime Ledger

本 reference 用于夜间无人值守、主智能体 / 子智能体长时间编排，以及换聊天窗口后的上下文恢复。

它定义工作流，不定义项目阶段。项目阶段仍以仓库的里程碑文档为真值。

## 1. 什么时候启用

满足任一条件时启用 runtime ledger：

- 项目 owner 要求按里程碑继续跑一批任务
- 主智能体需要拆多个 slice 并派发子智能体
- 任务预计跨越一个聊天窗口或较长无人值守时间
- 需要记录子智能体上下文、review gate、打回和恢复点
- 需要降低重复新建子智能体带来的上下文重喂成本

## 2. 账本位置

默认位置由项目约定决定。若项目没有专门约定，优先使用：

```text
docs/project_notes/milestone-runtime/<milestone-id>/runtime.md
```

每个阶段单独持有一份运行账本，避免 Phase A 的临时状态污染 Phase B。

推荐结构：

```text
docs/project_notes/milestone-runtime/
├── README.md
├── phase-6/
│   └── runtime.md
└── phase-7/
    └── runtime.md
```

账本只记录运行态，不复制长篇规格。阶段、优先级、产品范围、技术契约仍回链项目真值文档。

## 3. 主智能体启动顺序

夜间运行开始时，主智能体按顺序执行：

1. 读取 `AGENTS.md`
2. 读取项目 docs 入口，例如 `docs/README.md`
3. 读取当前里程碑摘要，例如 `docs/00-方向决策/开发里程碑/current.md`
4. 读取本 reference
5. 创建或更新 runtime ledger 的“当前运行批次”
6. 根据里程碑拆出最小 slice
7. 为每个 slice 生成任务包
8. 决定串行 / 并行 / worktree / reviewer

## 4. Token 控制规则

- 共享背景只写入 ledger 的“共享上下文包”一次
- 子智能体任务包只放目标、边界、文件路径、验收和少量必要事实
- 子智能体读取路径，不粘贴长篇规格正文
- reviewer 只拿结果包、diff 范围、验收证据和相关规格路径
- 同一 slice 被打回时，优先复用原子智能体会话
- 新 slice 写集明显不同、上下文包更短时，优先新建子智能体
- 并行只用于写集不重叠且可独立验证的 slice；写集接近时串行通常更省总 token

## 5. 高危评估泳道

高危变更不等于夜间停摆。主智能体可以继续推进“评估、比选、互审、记录”，但不得在未获项目 owner 确认前落地需要确认的不可逆实现。

高危范围包括：

- 数据库 schema / migration / RLS
- API 契约、错误码、状态机
- 前端路由语义、模块边界
- AI provider / prompt 契约
- 超时、降级、幂等策略
- 删除、迁移或批量修改数据

夜间允许做：

- 派发多个子智能体分别评估候选方案
- 让 reviewer 子智能体互审方案和风险
- 产出推荐方案、备选方案和不推荐方案
- 做只读代码调查、影响面分析和测试设计
- 准备不落地的 patch 草案或伪代码说明
- 记录 owner 醒来后需要确认的问题

夜间禁止直接做：

- 提交真实 schema / migration / RLS 改动
- 改写已发布 API 契约并同步实现
- 改变核心状态机或路由语义
- 执行删除、迁移、批量破坏性操作
- 把未经确认的高危方案标记为 accepted

高危评估必须写入 runtime ledger 的 `Risk Review Queue`，状态只能是：

- `evaluating`：正在调研
- `reviewing`：候选方案等待互审
- `recommended_pending_owner`：已有推荐方案，等待项目 owner 确认
- `rejected`：已明确不推荐
- `approved_by_owner`：项目 owner 已确认，可以进入实现 slice

## 6. Runtime Ledger 模板

```md
## Runtime YYYY-MM-DD: <批次标题>

### 恢复入口

- 当前 milestone：
- 当前 module：
- 当前主分支 / worktree：
- 当前运行分支：
- 当前最高优先级 slice：
- 继续工作前必读：
  - `AGENTS.md`
  - `docs/README.md`
  - `docs/00-方向决策/开发里程碑/current.md`
  - `<本批次相关规格>`
- 不要重复读取：
  - `<本批次确认不需要的文档或目录>`

### 共享上下文包

- 产品边界：
- 技术边界：
- 当前禁止改动：
- 高风险变更需要项目 owner 确认：
- 默认验证入口：

### Slice 队列

| Slice | 状态 | Worker | 写集 | 验证 | Gate |
| --- | --- | --- | --- | --- | --- |
| Sx | pending / running / review / accepted / rework / blocked | worker-id | path | command | gate |

### Risk Review Queue

| Risk | 状态 | 评估 Worker | Reviewer | 推荐 | Owner 确认点 |
| --- | --- | --- | --- | --- | --- |
| Rx | evaluating / reviewing / recommended_pending_owner / rejected / approved_by_owner | worker-id | reviewer-id | option | question |

#### Risk Rx: <标题>

- 高危类型：
- 背景：
- 候选方案：
- 推荐方案：
- 不推荐方案：
- 影响范围：
- 验证设计：
- 需要 owner 确认：
- 未确认前禁止执行：

### 子智能体任务包

#### Task Sx: <标题>

- 所属 milestone：
- 所属 module：
- 所属 commit 边界：
- 目标：
- 范围内文件/目录：
- 禁止改动：
- 输入规格：
- 完成定义：
- 验证要求：
- 需要回写的文档：
- 并行约束：
- 子智能体最小上下文：

### 子智能体结果包

#### Result Sx: <标题>

- 结论：pass / blocked / rework_needed
- 是否已具备单独提交条件：yes / no
- 变更文件：
- 实现入口：
- 主流程调用链：
- 关键取舍：
- 已执行验证：
- 未完成项：
- 风险与阻塞：
- 建议下一步：

### Review Gate

#### Gate Sx: <标题>

- 规格一致性：pass / fail
- 边界纪律：pass / fail
- 验证结果：pass / fail
- 文档同步：pass / fail
- 提交就绪：pass / fail
- 主智能体裁决：accept / rework / blocked
- 打回要求：
- 收口动作：

### 换窗口恢复备注

- 已接受 slice：
- 正在返工 slice：
- 阻塞项：
- 下一条应执行命令：
- 下一次应派发任务包：
```

## 7. 子智能体复用策略

优先复用子智能体：

- 同一个 slice 被 review gate 打回，需要原 worker 返工
- 同一个 worker 已读取同一组局部文件，且继续处理同一写集
- reviewer 需要针对同一 diff 做二审

优先新建子智能体：

- 新 slice 的写集、规格和验证方式明显不同
- worker 已完成并关闭，重建任务包比恢复上下文更短
- 需要隔离不同 worktree 或不同模块的实现风险
- reviewer 与实现 worker 必须保持独立视角

## 8. 收尾规则

- 每个 accepted slice 都应能形成一个原子 commit 边界
- 每完成一个 gate 就更新一次 Slice 队列
- 每完成一个高危评估 gate 就更新一次 Risk Review Queue
- 如果发现里程碑本身过期，先记录 blocked，不直接改写里程碑
- 临时运行状态保留在 runtime ledger
- 长期事实移入 `key_facts.md`
- 关键决策移入 `decisions.md`
- 阶段工作移入 `issues.md`
- 实现路径移入 `03-实现沉淀/`
