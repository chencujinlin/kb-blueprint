# 业务知识区

本目录存放业务领域的语义知识：概念定义、流程图、口径说明、分类映射等。

## 文件规范

每个业务页面必须包含 frontmatter：

```yaml
id: BIZ.CATEGORY.NAME
type: business
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: YYYY-MM-DD
sources:
  - raw/xxx
```

## 内容建议

- 是什么（定义）
- 怎么用（场景和边界）
- 关键字段（与哪些数据字段相关）
- 注意事项（易混淆点和口径差异）
- 关联组件（相关的 metrics、rules、tables）

## 示例文件

按实际业务创建，例如：
- `业务概览.md`：业务总览入口
- `数据来源说明.md`：数据的渠道/来源分类
- `流程说明.md`：业务整体流程和数据链路
