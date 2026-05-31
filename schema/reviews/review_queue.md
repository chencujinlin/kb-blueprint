---
id: KB.REVIEW_QUEUE
type: review_queue
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources: []
---

# Review 队列

记录所有不确定或需要人工确认的项目。在生成 SQL 时，命中 review 项的任务必须提示风险，不静默采用旧 SQL。

## 字段说明

| 字段 | 说明 |
|------|------|
| ID | 唯一标识，格式 `REVIEW.YYYYMMDD.NNN` |
| Type | 问题类型（口径冲突、字段不明、枚举缺失、版本差异等） |
| Question | 具体问题描述 |
| Suggested Handling | 当前临时处理方式 |
| Blocking Level | `blocking`（阻塞阶段推进）、`important`（影响当前 SQL）、`informational`（记录即可） |
| Module | 影响的重构阶段（P1-P7） |
| Status | `open`（待处理）、`resolved`（已解决） |

## 当前待确认

<!-- 按实际项目添加，示例格式：

| ID | Type | Question | Suggested Handling | Blocking | Module | Status |
|---|---|---|---|---|---|---|
| REVIEW.20250601.001 | 口径确认 | 某指标的动态口径需要确认 | 暂按当前口径，待用户反馈 | important | P3 | open |

-->

暂无待确认项（新项目刚初始化）。

## 已解决

<!-- 已解决的 review 项移到这里保存审计记录 -->
