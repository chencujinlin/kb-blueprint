---
id: SNIPPET.STRUCTURE.CTE_SKELETON
type: snippet
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
---

# CTE 骨架模板

## 契约

### 输入参数
无固定参数，按具体查询需求替换。

### 输出
CTE 结构骨架

### SQL

```sql
-- ============================================================
-- 需求：（按实际填写）
-- 口径：（按实际填写）
-- ============================================================

WITH
-- CTE 1: 数据源 A — 筛选时间范围和业务来源
base_a AS (
    SELECT
        field_1,
        field_2,
        field_3
    FROM source_db.source_table_a
    WHERE partition_date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'
      AND ...  -- 业务筛选
),

-- CTE 2: 数据源 B — 筛选时间范围和业务来源
base_b AS (
    SELECT
        field_1,
        field_4,
        field_5
    FROM source_db.source_table_b
    WHERE partition_date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'
      AND ...  -- 业务筛选
),

-- CTE 3: 维度关联
dim_join AS (
    SELECT
        a.field_1,
        a.field_2,
        a.field_3,
        b.field_4,
        b.field_5
    FROM base_a a
    LEFT JOIN base_b b
        ON a.field_1 = b.field_1
       AND a.partition_date = b.partition_date
),

-- CTE 4: 指标计算
metric_calc AS (
    SELECT
        dim_field,
        COUNT(DISTINCT a_field) AS numerator_val,
        COUNT(DISTINCT b_field) AS denominator_val,
        COUNT(DISTINCT a_field) / NULLIF(COUNT(DISTINCT b_field), 0) AS metric_rate
    FROM dim_join
    GROUP BY dim_field
)

SELECT *
FROM metric_calc
ORDER BY dim_field;
```

### 注意事项
- 每个 CTE 职责单一，避免一个 CTE 做多件事。
- CTE 命名采用有意义的英文名（如 `base_return`、`dim_join`、`metric_calc`）。
- 大表在左，小表在右。
- 最终 SELECT 不能是 CTE，必须是顶层查询。
- 分区裁剪放在每个基表 CTE 内。
