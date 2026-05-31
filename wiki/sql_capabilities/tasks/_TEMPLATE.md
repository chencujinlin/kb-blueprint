---
id: TASK.TEMPLATE
type: task
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
---

# （任务名称）SQL 生成流程

## 任务识别

- 触发词：（用户可能说的关键词）
- 需求类型：`direct_query_sql` / `mail_report_sql`
- 对应 Context Pack：（路径）

## 生成流程

### Step 1: 需求解析

1. 判定 request_type
2. 从 context pack 提取 parameter_slots
3. 补充缺失参数（追问用户）

### Step 2: 口径确认

1. 读取指标注册表中的指标定义
2. 读取规则注册表中的筛选/剔除规则
3. 检查 conflict_list 是否命中

### Step 3: CTE 设计

| CTE 名称 | 职责 | 数据源 | 关键筛选 |
|----------|------|--------|----------|
| base_a | 数据源A | table_a | 时间、业务范围 |
| base_b | 数据源B | table_b | 时间、业务范围 |
| dim_join | 维度关联 | base_a + dim_table | LEFT JOIN |
| metric_calc | 指标计算 | dim_join | GROUP BY 聚合 |

### Step 4: 代码生成

按 `request_type` 选择输出格式：

- `direct_query_sql`：使用 CTE 骨架，最终 SELECT
- `mail_report_sql`：使用分步落表骨架

### Step 5: 自检

- [ ] 分区裁剪
- [ ] 剔除规则完整
- [ ] 安全除法 (NULLIF)
- [ ] 中文别名（普通查询用反引号，报表用英文）
- [ ] 规则引用

## 注意事项

- 时间范围按具体需求确定，不预设固定窗口
- 数据范围按项目/需求确定
- 命中 conflict 时提示风险
