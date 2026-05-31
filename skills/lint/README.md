---
id: SKILL.LINT
type: skill
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources:
  - schema/lint/lint_rules.yml
---

# Lint Skill 设计

## 知识库检查

- 正式页面是否有 frontmatter。
- `id` 是否唯一。
- `sources` 是否存在。
- wikilink 是否断链。
- 注册表 ID 是否能被引用到。
- 旧库迁移项是否只保留了路径引用、没有迁入具体内容。
- `migration_inventory.md` 中标记为已迁移的旧文件，是否在新库中有可独立使用的目标页面。
- `review_needed` 组件是否被投产 context 直接引用。
- conflict list 中的 open 项是否被静默当成当前默认口径。

## SQL 检查

- 有分区的表是否使用分区字段。
- 表是否登记在 `tables.yml`。
- 指标是否引用规则 ID。
- snippet 占位符是否完整。
- 普通查询中文别名是否使用反引号。
- 报表任务是否禁止中文列别名。
- ORDER BY 是否引用输出别名。
- 是否存在危险语句。
- JOIN 是否有完整 ON 条件，是否存在疑似笛卡尔积。

## 角色说明

参见 `skills/lint/SQL审查员.md`。

## 编码规范

参见 `skills/lint/SQL编码规范.md`。
