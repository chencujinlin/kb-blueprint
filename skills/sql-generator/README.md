---
id: SKILL.SQL_GENERATOR
type: skill
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources:
  - purpose.md
  - schema.md
---

# SQL Generator Skill 设计

## 职责

根据业务需求生成、检查、解释 SQL。skill 不保存业务规则副本，只读取：

- `purpose.md`
- `schema.md`
- `schema/registries/*.yml`
- `schema/migration_inventory.md`
- `wiki/sql_capabilities/context_packs/*.yml`
- `wiki/sql_capabilities/snippets/*.md`
- `wiki/sql_capabilities/golden/*.md`
- Agent 角色说明文件

## 需求类型路由

生成前先判断 `request_type`，再决定输出形态。

| request_type | 触发说法 | 输出形态 | 禁止事项 |
|---|---|---|---|
| `direct_query_sql` | 查、算、生成 SQL、给我一段 SQL、临时看数 | 一段可直接查询运行的 SQL；可用多个 CTE，最后必须是 `SELECT` | 不生成分步建表语句、不建临时表、不 `DROP/CREATE TABLE` |
| `mail_report_sql` | 邮件、日报邮件、定时任务、落表、开发任务 | 按系统格式生成分步落表 + 最终查询 | 不用中文列别名，不落非允许的库 |
| `sql_review_lint` | 检查 SQL、改 SQL、看报错、审一下 | 先列问题和风险；用户要求修复时再给修正版 SQL | 不在未要求时重写整段业务 SQL |
| `metric_explain` | 解释口径、这个指标怎么算、需要哪些表 | 输出口径、分子分母、依赖表、关键过滤和示例片段 | 不假装已经生成完整可跑 SQL |

如果用户只说"生成 SQL"且没有邮件、落表、定时任务等关键词，默认 `direct_query_sql`。

## 生成流程

1. 判定 `request_type`，再解析需求槽位：时间范围、业务范围、指标、粒度、输出字段、是否报表化、是否落表。
2. 查询 context pack，并优先读取 `parameter_slots`。
3. 读取规则、指标、表、snippet 注册表。
4. 检查 `schema/reviews/conflict_list.md`，命中冲突时输出风险，不静默采用旧 SQL。
5. 选择 golden SQL 或拼装 snippet。
6. 解析动态日期为常量。
7. 静态检查。
8. 按 `request_type` 输出 SQL、规则引用、假设检查或审查结果。

## 关键约束

- 日期口径按用户需求维度确定，不套固定窗口。
- SQL 引擎按实际项目配置。
- 数据范围必须按项目/需求确定；旧 SQL 中出现的名单只作历史示例。
- 定时任务/报表场景才生成分步落表，且目标库只能在允许的范围内。
- 定时任务/报表场景禁止中文列别名；普通查询如需中文展示，中文别名必须加反引号。
- 生成 SQL 时不得依赖旧库路径；如新库缺失旧知识，应标记为迁移缺口。
- 状态为 `review_needed` 的 golden/context 只能作为分析参考，不能直接生成投产 SQL。

## 输出规范

- `direct_query_sql`：默认给一段可直接运行的查询 SQL。必要假设和风险用短句说明；除非用户要求，不输出冗长交接表。
- `mail_report_sql`：必须包含报表格式、分步说明、落表、英文列别名、规则引用和风险提示。
- `sql_review_lint`：必须先输出问题清单、严重级别、依据规则；用户要求修复时再输出修正版 SQL。
- `metric_explain`：必须包含指标公式、分子分母、依赖表字段、关键过滤、适用/不适用场景。
- 命中 `review_needed`、open conflict 或关键参数缺失时，必须先提示或阻断，不能静默生成投产 SQL。
