# Routing

## 1. 先锁定当前里程碑

优先依据 `docs/00-方向决策/开发里程碑/current.md` 判断当前阶段；需要完整阶段原文或历史回溯时再打开 `docs/00-方向决策/开发里程碑.md`。

当前仓库默认从以下顺序选当前 module：

1. `migration-rls`
2. `go-api-skeleton`
3. `ai-mock-fixture`
4. `observability-and-verify-gate`

如果用户明确指定模块，以用户要求为准；否则不要越过当前优先级直接切到后续阶段。

## 2. 把 module 拆成最小 slice

一个合格的 slice 必须满足：

- 目标单一
- 写集清晰
- 验证方式明确
- 文档回写范围明确
- 通过后可以形成一个原子化 `commit`
- 规模足够小，能在一次 reviewer 审查里明确给出 `accept / rework / blocked`

如果一个任务需要同时改 schema、API、前端和文档，优先先拆出“最先阻塞下游的那一小块”。
如果一个任务包看起来像“把整个 `apps/api/**` 做完”，默认说明 slice 还没拆够。

## 3. 串行 / 并行决策

默认串行。

只有当以下条件全部成立才允许并行：

- 两个 slice 写集不重叠
- 两个 slice 没有前后依赖
- 两个 slice 可独立验证
- 主智能体能分别审查并安全合并
- 主智能体能为每个并行 slice 提供独立 reviewer 审查面

满足并行条件时，优先再判断是否应该给每个 worker 建独立 `git worktree`：

- 只要两个 worker 都需要持续写代码而不是只读审查，优先使用 worktree
- 只读 reviewer 可以直接在主工作区审查，不强制 worktree
- 同一部署单元内的多个 worker 若未来可能互相改动邻近文件，宁可回到串行，也不要在一个工作区硬并行

只要共享以下任意文件或目录，优先串行：

- `AGENTS.md`
- `docs/00-方向决策/`
- `docs/project_notes/`
- 同一个模块的核心实现文件

## 4. 主智能体输出格式

路由阶段至少输出：

```md
当前 milestone：
当前 module：
本次 slice：
选择原因：
是否并行：
是否使用 worktree：
是否分配 reviewer：
上游依赖：
下游验收：
```
