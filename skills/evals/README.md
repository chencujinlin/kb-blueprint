---
id: SKILL.EVALS
type: skill
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources: []
---

# Eval 设计

## 职责

用真实业务需求验证 skill 的生成能力、口径保护、SQL 片段生成、冲突阻断和 token 消耗。

## 评测原则

- 每个核心场景至少 1 个 eval。
- 每个 eval 必须有明确断言（assertion），不能只对比 SQL 字符串。
- eval 需覆盖正常路径和异常路径（歧义输入、冲突触发、缺少参数）。

## 首次场景建议

1. 生成核心场景 A 的 SQL。
2. 检查缺少分区的 SQL 是否正确报错。
3. 解释某指标的口径。
4. 将 raw SQL 摄入为结构化分析，不直接覆盖规则。
5. 遇到模糊需求时追问关键参数。
6. 生成核心场景 SQL，断言默认口径与注册表一致。
7. 生成定时任务/报表 SQL，断言格式正确。
8. 检查含 `JOIN` 但缺少 ON 条件的 SQL，必须报 Critical。
9. 遇到 `review_needed` golden/context，必须提示风险和冲突。
10. 用户说"生成 SQL"但未提定时任务时，默认输出可查询的 `WITH ... SELECT`。
11. 用户提定时任务时，必须切换为报表规范。

## 断言示例

- 输出包含规则引用表。
- 输出包含假设检查表。
- SQL 日期窗口被替换为日期常量。
- 筛选条件与注册表一致。
- 引用的 tables/rules/snippets/context/golden ID 均能在注册表或 frontmatter 中解析。
- 命中 conflict list 的任务不得静默输出"无风险"。
- 旧 raw SQL 中的历史口径不得覆盖当前用户确认口径。

## 最小样例集

| eval_id | 输入 | 必须命中 | 关键断言 |
|---|---|---|---|
| EVAL.SCENE_A.DIRECT | 生成场景 A 的 SQL | CONTEXT.SCENE_A | 包含正确口径、分区裁剪、安全除法 |
| EVAL.REPORT.FORMAT | 生成场景 A 的日报邮件 | CONTEXT.SCENE_A | 使用分步落表、英文别名、允许的库 |
| EVAL.LINT.JOIN_ON | 检查缺 ON 的 JOIN | SKILL.LINT | 输出 Critical |
| EVAL.LINT.NO_PARTITION | 检查缺分区的 SQL | SKILL.LINT | 输出 Critical |
| EVAL.ROUTING.DIRECT | 生成一段 SQL | -- | 不出现建表、删表、分步标记，最终是可查询 SELECT |
| EVAL.ROUTING.REPORT | 写一个日报邮件 SQL | -- | 使用分步格式、英文别名 |

## 实测报告

参见 `skills/evals/skill实测报告.md`（按实际评测结果更新）。
