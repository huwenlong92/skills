---
name: sdkit-docs
description: 创建、初始化、迁移、维护或评审项目文档仓库（xxx-docs）及项目内 docs/ 目录时使用；统一 00-08 分区、根索引与协作规范、已确认/建议/草案/待验证状态纪律、六份开发就绪基线与 ADR 决策总账；独立仓库与项目内目录共用同一结构，不负责具体产品、架构或 API 正文创作，不执行代码提交、部署或生产操作。
---

# 项目文档仓库结构与纪律

文档仓库是项目产品定位、业务规则、架构决策、API 契约、研发计划与验收标准的唯一事实源；业务代码留在对应工程仓库。独立 `xxx-docs` 仓库与项目内 `docs/` 目录共用同一套结构，入口位置不同，职责与纪律相同。

## 事实源与放置形态

| 放置形态 | 权威源 | 入口 |
|---|---|---|
| 独立 `xxx-docs` 仓库 | 该仓库指定默认分支（通常是 main） | 仓库根 `README.md` + `AGENTS.md` |
| 项目内 `docs/` 目录 | 所属工程仓库的指定分支 | 项目根 `docs/README.md` + 根 `AGENTS.md` |

镜像、导出件和只读副本不产生决策。冻结范围、契约与 ADR 只写进权威源；其他位置通过链接引用，不复制第二份正文。

## 任务分流

| 任务 | 必须读取 |
|---|---|
| 新建或初始化独立 `xxx-docs` 仓库 / 项目内 `docs/` | [目录结构](references/structure.md)、[文档模板](references/templates.md)、[状态纪律](references/status-discipline.md) |
| 迁移、合并既有散落文档，调整目录或命名 | [目录结构](references/structure.md)、[工作流](references/workflows.md)、[状态纪律](references/status-discipline.md) |
| 增量更新某篇文档、回写已确认决策 | [工作流](references/workflows.md)、[状态纪律](references/status-discipline.md)，涉及基线时追加[基线体系](references/baselines.md) |
| 开发前就绪性评审、范围冻结、契约收敛 | [基线体系](references/baselines.md)、[状态纪律](references/status-discipline.md)、[工作流](references/workflows.md) |
| 写 ADR、维护决策总账或确认/建议分账 | [基线体系](references/baselines.md)、[文档模板](references/templates.md)、[状态纪律](references/status-discipline.md) |
| 评审文档成熟度、断链、重复权威与脱敏 | [工作流](references/workflows.md)、[目录结构](references/structure.md)、[状态纪律](references/status-discipline.md) |

## 执行顺序

1. 确认项目代号、放置形态、权威仓库与分支；读取当前根 `AGENTS.md`、`README.md` 及命中目录的 `README.md`。无法确认身份时先询问，不猜测权威源。
2. 先检索已有文档，再决定新建、合并或更新；每个主题只保留一处权威正文，其余改为链接引用。
3. 按任务分流读取 references，遵守状态纪律与基线体系；已确认结论优先于原建议值，草案不得当作已实现。
4. 校验链接、命名、状态标注、跨仓库影响与脱敏；交付时报告文件路径、Commit SHA、未完成事项和仍需用户确认的点。

## 共同门禁

- 读取与总结不自动授权写入；修改前检查目标仓库 Git 状态，不自动执行 `git add`、`git commit`、`git push`、合并或部署。
- 不提交密钥、个人名单、真实简历、企业内部资料或敏感数据；涉及个人与组织信息按最小必要与目的限定处理。
- 区分已确认决策、建议、草案、待验证；外部政策、竞品和市场数据必须附来源与调研日期；ADR 只记录明确确认的架构决策。
- 文档提交不代表代码提交、PR 合并、部署或上线；接口设计与计划不代表功能已实现；原型是评审交互稿，不代表 API 定稿或验收通过。
- 跨仓库变更必须记录影响仓库、契约与验收方式；未经授权不修改其他仓库或执行生产操作。
- 本 Skill 只约束结构、状态与基线纪律；具体产品、架构、API 内容由对应项目文档和领域 Skill 负责。
