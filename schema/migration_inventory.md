---
id: KB.MIGRATION_INVENTORY
type: migration_inventory
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources: []
---

# 旧库迁移台账

记录从旧知识库迁移到新库的每一项资产的状态。这是人工可读的详细说明，配合 `migration_status.yml` 的机器可读快照使用。

## 字段说明

| 字段 | 说明 |
|------|------|
| Old Path | 旧库文件路径 |
| New Path | 新库目标路径 |
| Type | 资产类型（业务、表、指标、模板、案例、原始 SQL 等） |
| Status | `done`（已完成）/ `partial`（部分完成）/ `pending`（待迁移）/ `skipped`（跳过） |
| Authority | 来源权威等级 |
| Notes | 补充说明 |

## 迁移清单

### 架构骨架（P0）

| Old Path | New Path | Type | Status | Authority | Notes |
|---|---|---|---|---|---|
| N/A | `purpose.md` | purpose | done | N/A | 新创建 |
| N/A | `schema.md` | schema | done | N/A | 新创建 |
| N/A | `ARCHITECTURE.md` | architecture | done | N/A | 新创建 |
| N/A | `index.md` | index | done | N/A | 新创建 |
| N/A | `overview.md` | overview | done | N/A | 新创建 |
| N/A | `REFACTOR_PLAN.md` | refactor_plan | done | N/A | 新创建 |
| N/A | `Agent.md` | agent_guide | done | N/A | 新创建 |
| N/A | `log.md` | log | done | N/A | 新创建 |
| N/A | `schema/registries/` | registries | done | N/A | 注册表骨架已建 |
| N/A | `schema/reviews/` | reviews | done | N/A | review 队列骨架已建 |
| N/A | `skills/` | skills | done | N/A | skill 目录骨架已建 |
| N/A | `wiki/` | wiki | done | N/A | wiki 目录骨架已建 |

### 业务知识（P1+）

<!-- 按实际旧库内容填充，示例：
| `旧库/业务知识/某业务.md` | `wiki/business/某业务.md` | business | pending | -- | -- |
-->

### 数据字典（P2）

<!-- 按实际旧库内容填充 -->

### 指标体系（P3）

<!-- 按实际旧库内容填充 -->

### SQL 模板（P4）

<!-- 按实际旧库内容填充 -->

### 原始 SQL / 邮件（P5）

<!-- 按实际旧库内容填充 -->
