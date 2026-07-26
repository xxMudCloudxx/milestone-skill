# Implementation Trace

## 1. 目标

Implementation Trace 是较大实现任务完成后的实现账本，用来让项目 owner 不必翻完整 diff 也能把握智能体实际开发节奏。

它不是事前审批单。普通任务可以先做，收口时必须交代清楚“最后到底怎么实现的”。

## 2. 触发规则

以下情况必须输出 Implementation Trace，并按需回写到 `docs/03-实现沉淀/<模块>/slices/`：

- 一个 slice 修改了多个文件或跨越前后端 / 后端 / 数据库 / AI 任一模块边界
- 一个 slice 形成了可独立提交的 commit
- 一个模块收口或进入下一阶段前
- 项目 owner 明确要求解释实现路径

以下高风险变更必须在开工前先输出简版 Slice Card 并等待确认：

- 数据库 schema / migration / RLS
- API 契约、错误码、状态机变更
- 前端路由语义或模块边界变更
- AI provider、prompt 契约、超时、降级策略变更
- 删除、迁移或批量重写已有实现

## 3. 普通任务节奏

普通实现任务开工前只需给出轻量节奏提示：

```md
本次 slice：
预计写集：
主要验收：
```

不需要项目 owner 逐次确认；主智能体继续推进，收口时补完整实现账本。

## 4. Implementation Trace 模板

```md
任务标识：
所属 milestone：
所属 module：
对应 commit：
结论：pass / blocked / rework_needed

实际交付：
- ...

实现入口：
- 前端：
- 后端：
- 数据库/配置：

主流程调用链：
- ...

关键状态与数据流：
- ...

关键取舍：
- ...

验证证据：
- ...

风险与后续：
- ...

项目 owner 快速理解：
- 先看：
- 再看：
- 最容易误解：
```

## 5. 回写位置

- 模块级最终形态写入 `docs/03-实现沉淀/<模块>/实现说明.md`
- slice 级实现轨迹写入 `docs/03-实现沉淀/<模块>/slices/YYYY-MM-DD-slice-id-title.md`
- 阶段流水和 commit 索引可补入 `docs/project_notes/issues.md`
- 方向级取舍或稳定规则变化再补 `docs/project_notes/decisions.md` 或 `AGENTS.md`

## 6. 审查要求

主智能体审查时必须确认：

- Implementation Trace 是否能从代码入口解释本次实现
- 是否列出真实修改入口，而不是只写“更新了前后端”
- 是否包含验证命令或人工验收证据
- 是否明确未完成边界和后续风险
- 是否能反查到对应 commit 或即将提交的原子边界
