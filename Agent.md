# Agent 协作指南

这个知识库用于支撑日常业务分析中的 SQL 生成。Agent 在这里工作时，应把它当成一个有治理的数据口径工程，而不是松散的 Markdown 资料夹。

## 工作范围

- 新知识库根目录：当前项目根目录
- 旧知识库来源：（按实际填写）
- 主重构 skill：`skills/kb-refactor/SKILL.md`
- SQL 引擎：（按实际填写，如 Hive / Spark SQL / Presto / PostgreSQL）

新知识库必须能够独立替代旧知识库。旧内容如果仍有价值，必须把具体内容迁入新库，旧路径只能作为溯源证据，不能作为唯一承载。

## 开工前必读

修改知识库前，先读：

1. `skills/kb-refactor/SKILL.md`
2. `REFACTOR_PLAN.md`
3. `schema/migration_inventory.md`
4. `schema/reviews/review_queue.md`
5. `log.md`
6. Relevant files under `schema/registries/`

搜索文件和文本时优先使用 `rg` / `rg --files`。

## 来源权威级别

来源冲突时按以下优先级处理：

1. 用户已确认口径
2. 权威 raw SQL 或邮件代码
3. 从邮件/raw SQL 拆出的派生模板
4. 旧 Markdown 参考资料
5. 待确认 review 项

没有用户确认时，不要把旧资料或待确认项升级成当前 SQL 默认行为。如果用户后续确认了口径，需要同步更新 review 队列、注册表、语义页和日志。

## Git 工作流

Git 是这个知识库的变更审计层。

改动前：

```bash
git status --short
git log --oneline -n 8
```

审查其他 Agent 的改动时：

```bash
git show --stat --oneline HEAD
git show --name-only HEAD
git show HEAD -- path/to/file
```

收尾前：

```bash
git diff --stat
git diff -- path/to/file
# 运行校验脚本
git status --short
```

除非用户明确要求，不要主动提交 commit。如果用户要求提交，commit 应该小而聚焦。建议前缀：

- `migrate:` 旧库迁移
- `fix:` 修正口径或断裂引用
- `registry:` 仅注册表更新
- `docs:` 语义文档更新
- `skill:` skill 或治理流程更新
- `lint:` 校验规则或脚本更新
- `chore:` 忽略规则等杂项维护

不要提交本地编辑器状态、凭证、导出表格、临时文件、缓存文件或临时分析草稿。

## 改动纪律

每次语义改动，都要判断是否需要同步更新：

- `schema/registries/rules.yml`
- `schema/registries/metrics.yml`
- `schema/registries/tables.yml`
- `schema/registries/snippets.yml`
- `schema/registries/glossary.yml`
- `wiki/sql_capabilities/context_packs/*.yml`
- `schema/reviews/review_queue.md`
- `schema/migration_inventory.md`
- `schema/migration_status.yml`
- `schema/impact_index.yml`
- `log.md`
- `index.md`

不要创建孤立页面、孤立 snippet、孤立指标或孤立术语。如果某个文件只是原始证据，应放在 `raw/` 或 `raw/archive/`。

## SQL 与业务护栏

- 使用对应引擎兼容 SQL。
- 日期窗口按需求维度决定，除非任务明确说明，不要默认固定天数。
- 有分区的表必须使用分区字段。
- 定时任务/报表场景使用对应系统的格式规范。

## 回复用户前检查

完成任务后，回复中应说明：

- 改了哪些文件
- 来源权威如何判断
- 更新了哪些注册表或 context pack
- 新增或解决了哪些 review 项
- 做了哪些校验
- 还有哪些阻塞或待确认项
