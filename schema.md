---
id: KB.SCHEMA
type: schema
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources:
  - purpose.md
---

# 知识库 Schema

本文件定义知识库结构、页面类型、冲突优先级、摄入流程、查询流程和 lint 流程。

## 分层架构

```text
raw/      原始资料层，只做证据，不作为默认生成上下文
wiki/     语义知识层，沉淀业务、表、指标、SQL 能力和案例
schema/   规则控制层，维护注册表、审核队列和 lint 规则
skills/   执行能力层，放 skill、eval、lint 自动化说明
```

## 标准页面 frontmatter

正式页面必须包含：

```yaml
id: COMPONENT_TYPE.COMPONENT_NAME
type: metric
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: YYYY-MM-DD
sources:
  - raw/...
```

## 页面类型

| type | 用途 | 位置 |
|---|---|---|
| purpose | 知识库目标和边界 | `purpose.md` |
| architecture | 整体架构说明 | `ARCHITECTURE.md` |
| schema | 结构和维护规则 | `schema.md` |
| index | 主入口索引 | `index.md` |
| overview | 知识库总览和已确认约束 | `overview.md` |
| registry | 规则/表/指标/snippet 注册表 | `schema/registries/` |
| migration_inventory | 旧库迁移台账 | `schema/migration_inventory.md` |
| business | 业务语义 | `wiki/business/` |
| table | 表资产 | `wiki/data_assets/tables/` |
| join | 表关联链路 | `wiki/data_assets/joins/` |
| enum | 枚举值 | `wiki/data_assets/enums/` |
| metric | 指标口径 | `wiki/metrics/` |
| snippet | SQL 片段契约 | `wiki/sql_capabilities/snippets/` |
| golden_sql | 完整标杆 SQL | `wiki/sql_capabilities/golden/` |
| task | 常见任务流程 | `wiki/sql_capabilities/tasks/` |
| context_pack | 给 skill 使用的压缩上下文包 | `wiki/sql_capabilities/context_packs/` |
| case | 案例复盘 | `wiki/cases/` |
| source_summary | 原始资料摘要 | `wiki/sources/` |

## 冲突优先级

当内容冲突时，按以下顺序裁决：

1. `schema/registries/`（注册表）
2. `wiki/metrics/`（指标定义）
3. `wiki/sql_capabilities/golden/`（标杆 SQL）
4. `wiki/cases/`（案例复盘）
5. `raw/`（原始证据）

raw 中的新发现不能直接覆盖注册表，必须先进入 review 队列。

## 摄入流程

1. 读取 raw/source 或历史 SQL。
2. 生成结构化分析：表、字段、规则、指标、冲突、建议更新位置。
3. 不确定项写入 `schema/reviews/review_queue.md`。
4. 人工确认后更新注册表和 wiki 页面。
5. 更新 `index.md`、`overview.md`、`log.md`。

## 迁移原则

- 从旧知识库迁移时，新知识库必须能独立替代旧知识库；旧库路径只能作为溯源信息，不能作为运行时依赖。
- 对业务清单、枚举、指标口径、表字段、SQL 模板等结构化内容，必须迁移完整明细，不能只迁移摘要或写"参考旧库"。
- 如果旧内容与当前确认口径冲突，应保留旧值作为历史名称、别名或 source 证据，同时在正式口径中写明当前标准。
- 只有无法确认的冲突项进入 review 队列；已确认的规则应直接写入注册表和 wiki 页面。

## 查询流程

1. 先读 `purpose.md`、`overview.md`、`index.md`。
2. 按 ID 查 `schema/registries/`。
3. 查相关 wiki 页面。
4. 需要代码时优先查 snippet 和 golden SQL。
5. 只有溯源或摄入时才直接读取 raw。

## SQL 生成流程

1. 解析需求槽位。
2. 读取 context pack 和注册表。
3. 选择 golden SQL 或拼装 snippet。
4. 将动态日期占位符替换为日期常量。
5. 执行静态检查。
6. 输出 SQL、规则引用、假设检查和风险说明。

## 输出物规范

- `direct_query_sql`：一段可直接运行的查询 SQL，可用 CTE 结构，不包含建表/删表/落表语句。
- `mail_report_sql`：定时任务/报表格式，包含分步建表、最终输出，按对应系统规范生成。
- `sql_review`：先输出问题清单、严重级别、依据规则；用户要求修复时再输出修正版 SQL。
- `metric_explain`：包含指标公式、分子分母、依赖表字段、关键过滤、适用/不适用场景。
