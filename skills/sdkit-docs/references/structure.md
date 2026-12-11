# 文档仓库目录结构

适用范围：新建、初始化、迁移或调整项目文档仓库（`xxx-docs`）及项目内 `docs/` 目录时必读。本文只定义结构与放置规则，不规定任何具体项目的业务内容。

## 两种放置形态

文档根目录指独立仓库的仓库根，或项目内 `docs/` 目录。两种形态必须共用本文的分区、命名和索引规则；差异只在入口位置。

| 形态 | 文档根 | 根入口 | 权威分支 |
|---|---|---|---|
| 独立 `xxx-docs` 仓库 | 仓库根 | `README.md` + `AGENTS.md` | 该仓库默认分支 |
| 项目内 `docs/` | 项目根下的 `docs/` | `docs/README.md` + 项目根 `AGENTS.md` | 所属工程仓库默认分支 |

禁止在两种形态之外另建第三份权威目录；镜像、导出件和只读副本必须标明来源且不得承载决策。

## 根目录必需文件

| 文件 | 职责 | 必要性 |
|---|---|---|
| `README.md` | 全仓总目录、入口指引、文档状态说明、指向基线总入口和决策总账 | 必须 |
| `AGENTS.md` | 项目身份、职责边界、事实与状态纪律、目录说明、维护规则、交付要求 | 必须 |
| `PROJECTS.md` | 工程仓库清单与职责边界（独立仓库形态） | 建议 |

根目录允许增加项目特有说明文件，禁止把业务正文直接堆在根目录而不归入分区。

## 00–08 分区

编号只用于导航，不代表优先级或执行顺序。每个分区必须有一个 `README.md` 作为该分区索引；分区内正文按主题拆分，禁止把多个主题长期合并进单篇超长文档。

| 分区 | 职责 | 典型文件 |
|---|---|---|
| `00-overview` | 项目概览、术语表、仓库地图、开发就绪基线、决策总账 | `README.md`、`glossary.md`、`repositories.md`、`dev-readiness-baseline.md`、`pending-decisions.md` |
| `01-product` | 产品定位、业务架构、角色能力、功能设计规划、MVP 范围 | `README.md`、`product-positioning.md`、`business-architecture.md`、`role-capability-map.md`、`mvp-scope.md`、`feature-design/` |
| `02-research` | 市场、竞品、政策、用户与行业研究 | `README.md`、按研究主题命名的专题文件 |
| `03-design` | 信息架构、页面与交互设计、可运行原型 | `README.md`、`prototypes/` |
| `04-architecture` | 系统架构、领域/数据模型、信息架构契约、技术草案 | `README.md`、`*-model.md`、`*-architecture.md`、`ia-contract-resolution.md`、`database-physical-mapping.md` |
| `05-api` | API 契约、认证授权、权限码、OpenAPI | `README.md`、`v1-contract-baseline.md`、`*-api-contract.md`、`permission-catalog.md`、`openapi/` |
| `06-delivery` | 路线图、任务、测试与逐模块验收 | `README.md`、`roadmap.md`、`module-acceptance-checklist.md` |
| `07-operations` | 环境、部署、监控、故障处理 | `README.md`、按运维主题命名的专题文件 |
| `08-decisions` | 已确认架构决策记录（ADR） | `README.md`、`ADR-NNNN-<slug>.md` |

允许为特定项目增加 `09-*` 及以后分区，前提是根 `README.md` 同步登记；禁止改动 00–08 的编号含义，禁止新建与既有分区职责重复的平行分区。

## 命名与链接

- 文件名必须使用小写 kebab-case；编号仅用于导航，不表达优先级或成熟度。
- ADR 文件必须使用 `ADR-NNNN-<slug>.md`，编号四位数、从 0001 起递增，不复用、不改号。
- 文档内引用其他文档必须使用相对路径；跨仓库引用必须写清仓库名与路径，禁止使用工作站绝对路径或个人目录。
- 新增分区、删除文件、重命名文件时，必须同步根 `README.md` 与所属分区 `README.md` 的索引；发现断链必须修复后再交付。

## 最小反例

```text
反例一：把 MVP 范围、API 契约、ADR 混写在根目录 scope.md
  → 违反分区职责；必须拆到 01-product/mvp-scope.md、05-api/v1-contract-baseline.md、08-decisions/。

反例二：项目内 docs/ 与独立 xxx-docs 仓库各维护一份相同 ADR
  → 违反唯一权威；必须保留一处正文，另一处改为链接引用。

反例三：分区没有 README.md，靠口头约定找文档
  → 必须补齐分区索引并在根 README.md 链接。
```

## 完成标准

- 文档根存在 `README.md`、`AGENTS.md` 和 00–08 全部分区，每个分区存在 `README.md`。
- 所有文件名符合小写 kebab-case，ADR 编号连续且无重复。
- 根索引与分区索引互相可达，文档内相对链接零断链。
- 不存在工作站绝对路径、个人目录或与既有分区重复的平行目录。
