---
id: GOLDEN.TEMPLATE
type: golden_sql
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources:
  - raw/xxx.sql
derived_references: []
depends_on:
  # - RULE.EXAMPLE
  # - SNIPPET.EXAMPLE
  # - TABLE.example_db.example_table
---

# （场景名称）Golden SQL

## 使用场景

<!-- 描述什么情况下使用此 SQL -->



## 来源说明

- **权威来源**：（按实际填写）
- **派生参考**：（按实际填写）

## 口径说明

| 维度 | 说明 |
|------|------|
| 指标 | （指标名称和公式） |
| 时间范围 | （按需求确定） |
| 数据范围 | （按需求确定） |
| 粒度 | （聚合粒度） |
| 剔除规则 | （列举剔除规则及规则 ID） |

## 依赖组件

| 组件类型 | ID | 用途 |
|----------|----|------|
| Rule | RULE.xxx | 规则说明 |
| Snippet | SNIPPET.xxx | 片段说明 |
| Table | TABLE.xxx | 表说明 |

## 当前约束

<!-- 与旧模板的已知差异、当前口径和注意事项 -->

## SQL

```sql
-- ============================================================
-- 需求：（按实际填写）
-- 口径：（按实际填写）
-- 依赖规则：RULE.xxx, RULE.yyy
-- ============================================================

WITH
-- CTE 1: ...
...

SELECT ...
```

## 与旧模板的差异

<!-- 记录当前版本与旧模板的口径差异 -->
