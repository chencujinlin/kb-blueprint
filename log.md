---
id: KB.LOG
type: log
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources: []
---

# 操作日志

## 模板说明

每次知识库变更都在此记录，格式：

```
## YYYY-MM-DD
- 变更类型：变更描述。
- 涉及文件：xxx.md, yyy.yml。
```

建议分类前缀：

- `初始化`：新建架构
- `迁移`：旧库内容迁入
- `修正`：口径或引用修正
- `注册表`：注册表更新
- `文档`：语义文档更新
- `Skill`：skill 或流程更新
- `Lint`：校验规则更新
- `Review`：审核项新增/解决

---

<!-- 以下为实际操作日志 -->

## YYYY-MM-DD

- 初始化知识库 V2 架构骨架。
- 创建 `purpose.md`、`schema.md`、`index.md`、`overview.md`。
- 创建 `ARCHITECTURE.md`、`REFACTOR_PLAN.md`、`Agent.md`。
- 创建 `schema/registries/`、`wiki/`、`skills/` 目录骨架。
- 创建注册表模板：rules、metrics、tables、snippets、glossary。
- 创建 Skill 骨架：kb-refactor、sql-generator、lint、sql-runner、evals。
- 创建 `schema/migration_inventory.md`、`schema/migration_status.yml`。
- 创建 `schema/reviews/review_queue.md`、`schema/reviews/conflict_list.md`。
