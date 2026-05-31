# 表资产区

本目录存放数据表的详细文档。每个表一个文件。

## 文件规范

```yaml
id: TABLE.database.table_name
type: table
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: YYYY-MM-DD
sources:
  - raw/xxx.sql
```

## 内容建议

- 表名和数据库
- 粒度（每一行代表什么）
- 分区字段和格式
- 主键
- 字段清单（字段名、类型、说明）
- 关联表（JOIN 条件和方向）
- 使用注意事项
