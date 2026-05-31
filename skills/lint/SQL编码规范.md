---
id: SKILL.LINT.SQL_CODING_STANDARD
type: skill_doc
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
depends_on:
  - SKILL.LINT
---

# SQL 编码规范

## 注释规范

```sql
-- 单行注释使用两个减号

/*
 * 多行注释使用块注释
 * 说明复杂逻辑
 */
```

## 命名规范

### 表命名
- 临时表：`db.table_name_temp`
- 结果表：`db.table_name`
- 明细表：`db.table_name_detail`
- 汇总表：`db.table_name_summary`

### 字段命名
- 使用下划线分隔：`field_name`
- 布尔类型以 `is_` 开头：`is_xxx_flag`
- 数量类型以 `_count` 或 `_num` 结尾：`record_count`
- 比率类型以 `_rate` 结尾：`return_rate`

## 别名规范

### 中文别名
中文别名必须用反引号包裹：
```sql
SELECT
    dim_field AS `维度`,
    record_count AS `记录数`,
    metric_rate AS `比率`
```

**重要**：SELECT 中使用了别名（尤其是中文反引号别名）后，ORDER BY 和 GROUP BY 必须引用别名。

### 报表别名
报表/定时任务的最终输出使用英文别名，不使用中文列别名：
```sql
SELECT
    dim_field AS dim_field,
    metric_value AS metric_value
```

## 格式规范

### 缩进
```sql
SELECT
    column1,
    column2,
    CASE
        WHEN condition1 THEN result1
        WHEN condition2 THEN result2
        ELSE result3
    END AS calculated_column
FROM table_name
WHERE condition
GROUP BY column1, column2
```

### 关键字大写
`SELECT, FROM, WHERE, JOIN, LEFT JOIN, GROUP BY, ORDER BY, WITH, AS, CASE, WHEN, THEN, ELSE, END`

## 性能规范

### 分区筛选
```sql
-- 使用分区键筛选，减少扫描数据量
WHERE partition_date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'
```

### JOIN 优化
```sql
-- 大表放左边，小表放右边
FROM large_table l
JOIN small_table s ON l.key = s.key

-- 先缩小范围再 JOIN
```

### 去重
```sql
-- 使用 DISTINCT 替代 GROUP BY 去重
COUNT(DISTINCT field)

-- 大表去重使用子查询
SELECT DISTINCT key FROM large_table
```

## CTE 使用

复杂查询使用 CTE 分步：
```sql
WITH step1 AS (
    SELECT ...
    FROM source_table
    WHERE partition_date BETWEEN '...' AND '...'
),
step2 AS (
    SELECT ...
    FROM step1
)
SELECT ...
FROM step2
```

## NULL 处理

```sql
-- 使用 COALESCE 处理 NULL
COALESCE(field, '默认值')

-- 使用 NULLIF 避免除零
numerator / NULLIF(denominator, 0)
```

## 日期处理

按实际 SQL 引擎的日期函数为准。

## 分步执行

使用分步标记（仅限定时任务/报表场景）：
```sql
====step:0====
DROP TABLE IF EXISTS temp_table;
CREATE TABLE temp_table AS
SELECT ...

====step:1====
SELECT ...
FROM temp_table;
```

每个 step 必须先 DROP 再 CREATE，确保可重跑。

## 常见问题

### 1. 数据倾斜
使用随机前缀打散热点 Key。

### 2. 内存溢出
- 减少 JOIN 的表数量
- 使用子查询提前过滤
- 避免 SELECT *

### 3. 执行超时
- 检查分区筛选是否生效
- 优化 JOIN 条件
- 分步执行复杂逻辑
