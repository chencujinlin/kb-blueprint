# 重构计划

本文档用于在上下文压缩或换线程后继续推进知识库重构。执行前先读本文，再读 `schema/migration_inventory.md`、`schema/reviews/review_queue.md` 和 `log.md`。

## 当前目标

将旧知识库完整迁移并重构为可稳定辅助日常 SQL 编写的新知识库。新库必须能独立替代旧库，旧库路径只作溯源；业务口径、指标、表字段、SQL 模板、案例结论和原始 SQL 都要在新库中落位。

## 核心设计方向

- **业务知识页**：解释口径、边界和场景。
- **Registries**：沉淀规则、指标、表资产、snippet，可被 skill 检索。
- **Golden SQL**：保留可生成/可维护的完整 SQL 入口。
- **Snippets**：沉淀可组合的 WHERE、CASE、JOIN、口径表达式。
- **Raw**：完整保存旧 SQL、邮件任务和派生模板，避免旧库删除后丢上下文。
- **Skills**：后续把生成、lint、runhive、eval 流程做成可执行规范。

## 架构增强方向

- **Context Pack**：每个核心场景都要有可裁剪上下文入口，避免 skill 每次全量读取知识库。
- **Glossary**：用术语表集中管理常用业务词、SQL 口径和关联对象，减少跨多个业务页搜索。
- **Source Authority**：区分用户确认、权威 raw、派生模板、旧文档迁移和待确认口径。
- **Impact Analysis**：组件只正向声明依赖，由脚本或 skill 生成反向影响索引，便于口径变更时评估影响范围。
- **Structure Snippets**：补齐 JOIN 链路、日周月聚合、分步落表等结构型 snippet。
- **Executable Skill**：尽早做最小可运行版本，用核心场景做端到端验证。
- **Migration Status**：用机器可读 YAML 汇总迁移进度，Markdown 台账继续作为人工说明。

## 已确认口径

<!-- 按实际项目记录，示例：
- SQL 引擎为 XXX，语法以 XXX 为准。
- 日期口径按具体需求确定，不默认固定天数。
- 定时任务/报表场景允许分步落表。
- 数据范围按项目/需求确定。
- 当前口径渠道/分类/映射规则。
-->

## 当前进度

| 模块 | 进度 | 状态 |
|---|---:|---|
| 架构骨架 | --% | 根文档、schema、registries、review 队列、迁移台账待建立 |
| 业务知识 | --% | 核心业务页待迁移 |
| 指标 | --% | 指标口径待迁移 |
| SQL 能力 | --% | golden SQL、snippet、context pack 待建立 |
| 数据字典 | --% | 表结构、JOIN、枚举待迁移 |
| Skill | --% | 目录骨架已建，旧规范需转为可执行流程 |
| 原始 SQL | --% | 旧 SQL、邮件任务待保留 |

## 优先级路线

| 优先级 | 任务 | 主要产物 | 说明 |
|---|---|---|---|
| P0 | 建立架构骨架 | 根文档、schema、registries、review 队列、迁移台账 | 先有治理结构再补内容 |
| P1 | 迁移核心业务场景 | 业务页、相关 rules/snippets/raw SQL | 选一个最典型的场景完整跑通 |
| P2 | 补全数据字典 | 核心表字段、核心 JOIN、tables.yml | 让 golden/snippet 引用字段能追到表资产 |
| P3 | 迁移指标体系 | 指标页、metric registry、规则/snippet、context pack | 每个指标要有公式、时间口径、分母分子、剔除规则、依赖表和 SQL 片段 |
| P4 | 拆 SQL 模板 | golden SQL、结构型 snippet、引用规则 | 旧模板不再作为默认生成口径 |
| P5 | 保留 raw/原始材料 | 旧 SQL 的保留和权威分级 | 确保原始证据不丢 |
| P6 | 最小可运行 Skill | 读取 context pack 并生成核心场景 SQL | 不等全部迁完，先跑通生成链路 |
| P7 | 完整 Skill 重构 | 把旧规范转成可执行生成流程、lint 规则、执行约束和评测集 | -- |
| P8 | Review 与治理收口 | 更新 review 队列，增加阻塞级、模块归属、影响索引 | 处理待确认项 |

## 阶段产物要求

| 阶段 | 必须产出 | 验证方式 |
|---|---|---|
| 核心业务场景 | 业务页、raw 保留、至少 2 个 snippet、context pack | 用 context pack 能回答该场景的 SQL 需求槽位 |
| 核心数据字典 | 核心表字段页、核心 JOIN、表注册表字段补充 | golden/snippet 引用字段能追到表资产 |
| 指标体系 | 每个指标一页、metric registry、规则/snippet、场景 context pack | 指标能追溯到分子、分母、时间、表、规则 |
| SQL 模板 | golden SQL、结构型 snippet、引用规则 | 旧模板不再作为默认生成口径 |
| 最小 Skill | 可读 context pack、拼装 snippet、输出 SQL 和规则引用 | 用核心场景做端到端样例 |

## 来源权威等级

| 等级 | 含义 | SQL 生成策略 |
|---|---|---|
| `user_confirmed` | 用户在迁移过程中明确确认 | 可作为当前默认口径 |
| `authoritative_raw` | 后续主动维护的权威 SQL 或代码 | 可作为当前 SQL 依据，但需结合用户确认口径 |
| `derived_template` | 从权威 SQL 拆出的模板或派生文件 | 只作参考，不覆盖权威 raw |
| `legacy_reference` | 旧文档、旧 SQL、历史低频数据 | 默认不进入新 SQL，除非需求明确指定 |
| `pending_review` | 尚未确认或存在冲突 | 不固化为当前口径，登记 review 队列 |

## Context Pack 计划

| 场景 | 文件 | 状态 | 内容边界 |
|---|---|---|---|
| （场景A） | `wiki/sql_capabilities/context_packs/scene_a.yml` | 待建 | 描述场景边界 |
| （场景B） | `wiki/sql_capabilities/context_packs/scene_b.yml` | 待建 | 描述场景边界 |

Context pack 必须声明 `parameter_slots`，让 skill 能先抽取或确认用户输入。常见槽位包括：

- `date_range`：查询日期范围，通常必填。
- `data_scope`：数据范围筛选。
- `business_sources`：业务来源或渠道范围。
- `output_grain`：日、周、月累计或组合输出。
- `metric_scope`：需要输出的指标集合。
- `run_mode`：普通查询或定时任务/报表任务。

## 结构型 Snippet Backlog

| Snippet | 用途 | 优先级 |
|---|---|---|
| `SNIPPET.STRUCTURE.COMMON_FILTERS` | 通用筛选条件模板 | P1 |
| `SNIPPET.STRUCTURE.DENOMINATOR` | 标准分母查询 | P1 |
| `SNIPPET.STRUCTURE.JOIN_CHAIN` | 核心表标准 JOIN 链路 | P2 |
| `SNIPPET.STRUCTURE.AGG_WINDOW` | 日/周/月聚合结构 | P4 |
| `SNIPPET.STRUCTURE.STEP_TABLE` | 分步落表骨架 | P4 |
| `SNIPPET.STRUCTURE.HIVE_DATE` | 动态日期解析为常量 | P4/P6 |

## Review 分级规范

| 字段 | 取值 | 含义 |
|---|---|---|
| `blocking_level` | `blocking`、`important`、`informational` | 是否阻塞当前阶段推进 |
| `module` | `P1`、`P2`、`P3` 等 | 影响哪个重构阶段 |

## 变更影响分析链

统一为"正向声明 + 自动反向索引"：

- 每个组件只声明 `depends_on`，表示自己依赖哪些 rules、tables、snippets、metrics、terms。
- 由脚本或 skill 扫描注册表和 Markdown frontmatter，生成 `schema/impact_index.yml`。
- 修改任一组件时，根据 `impact_index.yml` 输出受影响的 metrics、snippets、golden SQL、context packs 和 skills。

建议影响索引结构：

```yaml
version: 1.0.0
updated_at: YYYY-MM-DD
components:
  RULE.EXAMPLE:
    consumed_by:
      - METRIC.EXAMPLE
      - GOLDEN.EXAMPLE
      - CONTEXT.EXAMPLE
```

## 每次重构的工作规范

- 先读旧文件和相关 raw SQL，再改新库。
- 如果发现当前用户确认口径与旧文档冲突，以用户确认口径为准。
- 旧库会被删除，所以有价值的旧内容必须完整迁入新库；不能只保留旧路径引用。
- 原始 SQL、邮件任务、旧模板即使不是当前口径，也应放入 `raw/` 或 `raw/archive/`。
- 生成新 SQL 时优先使用 active rules/snippets/golden，不直接套旧模板。
- 涉及渠道、日期、数据范围、过滤条件时，必须先检查已确认口径。
- 每完成一个核心场景，必须创建或更新对应 context pack。
- 每个 context pack 必须声明 `parameter_slots`。
- 每新增重要规则或 SQL 片段，必须标注来源权威等级。
- 高频业务词、指标词、SQL 结构词必须登记到 `glossary.yml`。
- 每个 golden SQL 尽量建立从指标到规则、snippet、表资产、raw 证据的追溯链。
- 每完成一个主题，至少更新迁移台账和操作日志。
- 每次编辑后校验 YAML/frontmatter。

## 关键入口

- 总览：`overview.md`
- 索引：`index.md`
- 架构：`ARCHITECTURE.md`
- 迁移台账：`schema/migration_inventory.md`
- Review 队列：`schema/reviews/review_queue.md`
- 操作日志：`log.md`
- 规则注册表：`schema/registries/rules.yml`
- 指标注册表：`schema/registries/metrics.yml`
- 表资产注册表：`schema/registries/tables.yml`
- Snippet 注册表：`schema/registries/snippets.yml`
- 知识库重构 Skill：`skills/kb-refactor/SKILL.md`
- 迁移状态：`schema/migration_status.yml`
- 影响索引：`schema/impact_index.yml`
