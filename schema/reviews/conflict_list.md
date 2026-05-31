---
id: KB.CONFLICT_LIST
type: conflict_list
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources:
  - schema/reviews/review_queue.md
---

# 冲突与断链清单

本文件记录不一定需要立即阻塞迁移、但会影响 SQL 生成可信度的冲突、断链和待补注册项。
用户已确认的业务口径不重复列为冲突。

## 字段说明

| 字段 | 说明 |
|------|------|
| ID | `CONFLICT.YYYYMMDD.NNN` |
| Type | 枚举不完整 / raw 版本差异 / 指标口径差异 / 当前口径与旧 SQL 冲突 / raw SQL 结构疑点 / 缺失注册等 |
| Severity | `high`（必须显式提示）、`medium`（建议提示）、`low`（记录即可） |
| Impact | 影响哪些 context pack / golden SQL / metric |
| Handling | 生成 SQL 时的当前处理方式 |

## 当前待处理

<!-- 按实际项目添加，示例格式：

| ID | Type | Severity | Status | Impact | Handling |
|---|---|---|---|---|---|
| CONFLICT.20250601.001 | raw 版本差异 | medium | open | xxx 场景 | raw 文件保留；生成新 SQL 以注册表为准 |

-->

暂无待处理冲突（新项目刚初始化）。

## 已收敛

<!-- 已解决的冲突移到这里保存审计记录 -->
