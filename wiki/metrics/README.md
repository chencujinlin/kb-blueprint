# 指标定义区

本目录存放业务指标的口径定义。每个指标一个文件。

## 文件规范

```yaml
id: METRIC.CATEGORY.NAME
type: metric
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: YYYY-MM-DD
sources:
  - raw/xxx.sql
```

## 内容建议

- 指标名称和别名
- 公式（分子/分母）
- 时间粒度（日/周/月）
- 业务口径（静态/动态）
- 依赖规则和表
- 剔除规则
- 适用场景和不适用场景
- 示例 SQL 片段

## 关联

每个指标页面应与 `schema/registries/metrics.yml` 中的注册项保持同步。
