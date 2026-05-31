---
id: KB.ARCHITECTURE
type: architecture
status: active
version: 1.0.0
owner: REPLACE_ME
updated_at: REPLACE_ME
sources:
  - index.md
  - schema.md
---

# 知识库整体架构

本文件是当前知识库的总目录和架构说明。日常生成 SQL 时，优先从这里或 `index.md` 进入。

## 一句话结构

当前知识库采用“业务语义 + 注册表 + SQL 能力包 + 原始证据 + Skill 治理”的架构：

```mermaid
flowchart LR
    U["用户需求"] --> CP["Context Pack（上下文包）"]
    CP --> R["注册表（规则/指标/表/Snippet）"]
    R --> G["Golden SQL 或 Snippet 拼装"]
    G --> L["Lint 检查"]
    L --> SQL["SQL 输出"]

    RAW["raw 原始证据"] --> CP
    BIZ["业务语义 wiki"] --> R
    CASE["案例复盘"] --> CP
    REVIEW["冲突与 Review"] --> CP
```

## 设计理念

### 1. 分层治理

四层结构各司其职：

| 层级 | 定位 | 职责 |
|------|------|------|
| `raw/` | 原始证据层 | 保存原始 SQL、需求文档、邮件模板。只做证据，不作为默认生成上下文 |
| `wiki/` | 语义知识层 | 沉淀业务概念、指标定义、表结构、SQL 能力、案例复盘 |
| `schema/` | 规则控制层 | 维护注册表（单一事实源）、审核队列、冲突清单、迁移台账、影响索引 |
| `skills/` | 执行能力层 | 定义 AI Agent 的执行流程：生成、检查、执行、评测 |

### 2. 单一事实源（Single Source of Truth）

所有规则、指标、表资产、SQL 片段都通过注册表（registry）集中管理：

```text
schema/registries/
├── rules.yml       → 业务规则、筛选规则、剔除规则、日期规则
├── metrics.yml     → 指标公式、分子分母、依赖规则和表
├── tables.yml      → 表名、粒度、分区、常用字段
├── snippets.yml    → SQL 片段路径、参数、输入输出字段
└── glossary.yml    → 术语表：业务术语、别名、关联对象
```

### 3. 来源权威分级

每条知识都标注来源权威等级，生成 SQL 时按等级决策：

| 等级 | 含义 | SQL 生成策略 |
|------|------|------------|
| `user_confirmed` | 用户明确确认 | 可作为当前默认口径 |
| `authoritative_raw` | 后续主动维护的权威代码 | 可作为当前 SQL 依据 |
| `derived_template` | 从权威源拆出的模板 | 只作参考，不覆盖权威源 |
| `legacy_reference` | 旧文档、历史低频数据 | 默认不进入新 SQL |
| `pending_review` | 尚未确认或存在冲突 | 不固化为当前口径 |

### 4. Context Pack 机制

每个核心业务场景都有独立的 context pack（YAML 文件），包含：

- `parameter_slots`：声明该场景需要哪些参数（时间、范围、指标、粒度、输出模式）
- 关联的 rules、metrics、tables、snippets、golden SQL
- 已知冲突和风险提示

Context pack 是 AI 生成 SQL 的第一入口，相当于"场景快捷方式"，避免每次都全量读取知识库。

### 5. Skill 流水线

AI 生成 SQL 按两阶段协作模式：

```text
需求分析师（Requirement Analyst）  →  HQL 开发工程师（Developer）
     解析需求槽位                        组装 SQL 代码
     确认指标口径                        拼接 Snippet/Golden
     设计 CTE 编排                       执行自检
```

代码编写完成后，由独立角色做审查：

```text
HQL 审查员（Reviewer）  →  SQL 执行器（Runner）
     规范检查                   安全检查
     逻辑检查                   执行并记录
     性能检查
```

### 6. 组件依赖与影响分析

组件只声明正向依赖（`depends_on`），由脚本自动生成反向影响索引（`impact_index.yml`）：

```text
正向声明：指标 A depends_on 规则 B、表 C、片段 D
反向索引：规则 B 被 指标 A、Indicators E 消费
```

口径变更时，可以直接查到受影响的指标、片段、上下文包。

### 7. Git 作为变更审计层

所有知识库变更通过 Git 追踪：

- 改动前检查 `git status`、`git log`
- 改动后检查 `git diff`
- 不主动 commit（除非用户要求）
- commit 小而聚焦，使用规范前缀：`migrate:`、`fix:`、`registry:`、`docs:`、`skill:`、`lint:`

## 顶层目录

| 路径 | 定位 | 什么时候读 |
|---|---|---|
| `index.md` | 主入口索引 | 不知道从哪开始时先读 |
| `ARCHITECTURE.md` | 整体目录和链路说明 | 接手知识库、给 AI 交代上下文时读 |
| `purpose.md` / `overview.md` / `schema.md` | 目标、总览、结构规则 | 了解知识库设计约束时读 |
| `REFACTOR_PLAN.md` | 重构策略和阶段规划 | 继续治理或二次重构时读 |
| `log.md` | 变更记录 | 追踪最近改了什么时读 |
| `raw/` | 原始 SQL、邮件、需求、旧模板证据 | 需要追溯来源或复刻旧 SQL 时读 |
| `wiki/` | 结构化业务知识和 SQL 能力 | 生成 SQL 的主要知识区 |
| `schema/` | 注册表、迁移状态、冲突和 lint 规则 | 判断口径、依赖和治理状态时读 |
| `skills/` | agent/skill 工作流与规范 | 让 AI 按固定流程生成、检查、迁移时读 |
| `Agent.md` | AI Agent 协作指南 | Agent 开始工作前必读 |

## SQL 生成链路

生成 SQL 时不要直接从旧 SQL 开始复制，推荐链路是：

1. 识别任务类型。
2. 读取对应 `context_packs/*.yml`，确认 `parameter_slots`。
3. 根据 context pack 读取 rules、metrics、tables、snippets、golden SQL。
4. 检查 `schema/reviews/conflict_list.md` 是否命中冲突。
5. 优先基于 golden SQL 改写；没有 golden 时用 snippet 组装。
6. 日期条件按需求生成常量，分区字段必须裁剪。
7. 如果是定时任务/报表，必须使用对应系统的格式规范。
8. 输出 SQL，同时输出规则引用、依赖表字段、假设检查和风险提示。

## 维护流程

改任何核心知识时，按这个顺序：

1. 更新对应业务页、指标页、表资产页、snippet 或 golden。
2. 同步更新注册表：rules / metrics / tables / snippets / glossary。
3. 如有任务入口，更新 context pack。
4. 如有冲突，写入 `schema/reviews/conflict_list.md`。
5. 更新 `schema/migration_inventory.md`、`schema/migration_status.yml`、`log.md`。
6. 重新生成影响索引。
7. 运行校验脚本。

## 最短找路

| 你想做的事 | 从哪里开始 |
|---|---|
| 写某类业务 SQL | `wiki/sql_capabilities/context_packs/xxx.yml` |
| 查某个指标口径 | `wiki/metrics/` + `schema/registries/metrics.yml` |
| 查某个表字段 | `wiki/data_assets/tables/` + `schema/registries/tables.yml` |
| 查某条规则 | `schema/registries/rules.yml` |
| 找可复用 SQL | `wiki/sql_capabilities/golden/` |
| 找可拼装片段 | `wiki/sql_capabilities/snippets/` |
| 判断能不能直接用 | 看 `status`，再看 `schema/reviews/conflict_list.md` |
| 看某个规则影响谁 | `schema/impact_index.yml` |
