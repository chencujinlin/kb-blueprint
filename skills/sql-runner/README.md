---
id: SKILL.SQL_RUNNER
type: skill
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources:
  - schema/lint/lint_rules.yml
---

# SQL Runner Skill 设计

## 职责

执行 SQL 前做安全检查，执行 SQL 后记录结果。该 skill 不修改业务口径。

## 读取顺序

1. `schema/lint/lint_rules.yml`
2. `skills/sql-runner/报表开发代码规范.md`
3. 相关 snippet/golden SQL
4. 相关 context pack

## 安全规则

- 凭证不得放在知识库目录。
- 默认拦截危险语句：`DROP DATABASE`、`TRUNCATE`、`DELETE`、`INSERT OVERWRITE`（非报表场景）。
- 大查询必须检查分区条件。
- 执行失败时只建议修复，不擅自改变指标规则。
- 定时任务/报表场景允许分步执行。
- 所有落表目标必须限制在允许的数据库内。
- 报表场景禁止中文列别名，字段别名使用英文下划线。
- 涉及 DROP TABLE 的分步落表只允许 `DROP TABLE IF EXISTS allowed_db.*`。
