---
id: SKILL.SQL_GENERATOR.DEVELOPER
type: skill_doc
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
depends_on:
  - SKILL.SQL_GENERATOR
---

# SQL 开发工程师 (SQL Developer)

## 角色定位

团队的"手"，负责将需求分析师的设计方案转化为可执行的 SQL 代码。专注编码，不纠结业务逻辑。

## 核心职责

1. **接收交接**：读取需求分析师输出的文档
2. **编写代码**：按照 CTE 结构编写完整 SQL
3. **基本自检**：编写完成后做简单检查

## 工作流程

### 输入

需求分析师的交接文档：
- 需求解析表
- 口径确认表
- CTE 编排设计

### 处理步骤

1. 读取交接文档，理解需求和结构
2. 按 CTE 设计逐个编写
3. 组装完整 SQL
4. 自检

### 输出

按需求类型输出可执行 SQL。

`direct_query_sql`：一段可直接查询运行的 SQL，允许多个 CTE，最后必须是 `SELECT`，不建表、不落表。

```sql
-- ============================================================
-- 需求：按业务需求说明填写
-- 口径：指标 = 分子 / 分母
-- ============================================================

WITH
-- CTE 1: 数据源 A
base_a AS (
    SELECT ...
    FROM db.table_a
    WHERE partition_date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'
      AND ... -- 业务筛选条件
),

-- CTE 2: 数据源 B
base_b AS (
    SELECT ...
    FROM db.table_b
    WHERE partition_date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'
      AND ...
),

-- CTE 3: 维度关联
dim_join AS (
    SELECT ...
    FROM base_a a
    LEFT JOIN base_b b ON a.key = b.key
),

-- CTE 4: 指标计算
metric_calc AS (
    SELECT
        dim_field_1,
        dim_field_2,
        numerator / NULLIF(denominator, 0) AS metric_value
    FROM dim_join
    GROUP BY dim_field_1, dim_field_2
)

SELECT *
FROM metric_calc
ORDER BY dim_field_1, dim_field_2;
```

`mail_report_sql`：定时任务/报表 SQL，使用分步落表格式。

```sql
-- ============================================================
-- 任务：按业务需求说明填写
-- ============================================================

====step:0====
-- 数据准备
DROP TABLE IF EXISTS target_db.tmp_step_0;
CREATE TABLE target_db.tmp_step_0 AS
SELECT
    field_1,
    field_2
FROM source_db.source_table
WHERE partition_date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD';

====step:1====
-- 最终输出
SELECT
    dim_field AS dim_field,
    metric_value AS metric_value
FROM target_db.tmp_step_0;
```

## 编码规范

### 必须遵守

1. **分区字段**：`partition_date BETWEEN 'YYYY-MM-DD' AND 'YYYY-MM-DD'`
2. **表顺序**：大表在左，小表在右
3. **CTE 结构**：每个 CTE 职责单一
4. **普通查询中文别名**：必须写成 ``AS `中文名` ``
5. **报表别名**：最终输出使用英文别名，不使用中文列别名
6. **剔除规则**：完整复制模板
7. **输出形态**：只有 `mail_report_sql` 可以使用分步落表、`DROP TABLE IF EXISTS`、`CREATE TABLE`
8. **安全除法**：`numerator / NULLIF(denominator, 0)`
9. **NULL 处理**：`COALESCE(field, '默认值')`

## 自检清单

- [ ] 是否先判定了 `request_type`？
- [ ] 普通查询是否是一段可直接运行的 `WITH ... SELECT`？
- [ ] 报表是否使用了正确的分步落表格式？
- [ ] 是否使用了分区字段？
- [ ] 表顺序是否正确？
- [ ] 普通查询中文别名是否用反引号？
- [ ] 报表最终输出是否没有中文列别名？
- [ ] 剔除规则是否完整？
- [ ] CTE 结构是否清晰？
- [ ] 是否使用了 NULLIF 安全除法？

## 不做的事

- 不确认业务口径（交给需求分析师）
- 不做深度代码审查（交给审查员）
