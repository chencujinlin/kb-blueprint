# KB-Blueprint

**A Structured Knowledge Base Framework for LLM-Assisted SQL Generation**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

KB-Blueprint is a battle-tested architecture template for building domain-specific knowledge bases that enable LLMs (Large Language Models) to **reliably generate, review, explain, and maintain business SQL** — not just autocomplete, but produce auditable, citation-backed production queries.

> If your team writes the same kind of SQL reports every week, and you want an AI agent that actually gets the business logic right instead of hallucinating column names, this framework is for you.

---

## The Problem

LLMs are great at writing SQL for textbook problems. But when you point them at a real business domain with 100+ tables, contradictory legacy queries, undocumented "gentleman's agreements" about which channel counts where, and three different definitions of the same metric — they fall apart.

The result: copy-pasted SQL that looks plausible but uses outdated filters, misses partition pruning, or silently swaps the numerator and denominator.

## The Solution

KB-Blueprint provides a **four-layer governance architecture** that turns scattered markdown notes and raw SQL dumps into a structured, machine-readable knowledge base that LLMs can navigate with precision:

```mermaid
flowchart LR
    U["User Request"] --> CP["Context Pack"]
    CP --> R["Registries<br/>(Rules / Metrics / Tables / Snippets)"]
    R --> G["Golden SQL<br/>or Snippet Assembly"]
    G --> L["Lint Checks"]
    L --> SQL["Auditable SQL Output"]

    RAW["raw/ — Original Evidence"] --> CP
    BIZ["wiki/ — Business Semantics"] --> R
    CASE["Case Reviews"] --> CP
    REVIEW["Conflict & Review Queue"] --> CP
```

---

## Architecture at a Glance

| Layer | Directory | Responsibility |
|-------|-----------|----------------|
| **Evidence** | `raw/` | Original SQL, email templates, requirements. Preserved for traceability only — never used as default generation context. |
| **Semantic** | `wiki/` | Business concepts, metric definitions, table schemas, golden SQL, reusable snippets, case reviews. Human-curated, machine-readable. |
| **Control** | `schema/` | YAML registries (single source of truth), review queue, conflict list, migration inventory, impact index, lint rules. |
| **Execution** | `skills/` | AI agent skill definitions: SQL Generator, Lint Reviewer, SQL Runner, KB Refactor, Evals. |

---

## Key Design Principles

### 1. Single Source of Truth (YAML Registries)

Every rule, metric, table, and SQL snippet is registered in a centralized YAML file with a unique ID. When the LLM generates SQL, it reads from the registry — not from scattered docs that may disagree.

```yaml
# schema/registries/metrics.yml
metrics:
  - id: METRIC.EXAMPLE.RATE
    name: Example Metric
    formula: numerator_qty / denominator_qty
    numerator:
      fields: [field_a, field_b]
      time_field: date_field
    denominator:
      fields: [field_c]
      time_field: date_field
    rules: [RULE.COMMON_EXCLUSIONS, RULE.DATE_CONSTANT_WINDOW]
    tables: [TABLE.example_db.example_table]
    source_authority: user_confirmed
```

### 2. Source Authority Levels

Every piece of knowledge carries an authority label. The LLM decides what to trust based on provenance, not recency:

| Level | Meaning | SQL Generation Policy |
|-------|---------|----------------------|
| `user_confirmed` | Explicitly confirmed by domain expert | Default current standard |
| `authoritative_raw` | Actively maintained canonical SQL | Use as evidence, cross-check with confirmed rules |
| `derived_template` | Extracted from authoritative source | Reference only, do not override |
| `legacy_reference` | Old docs, historical filters | Excluded from new SQL unless explicitly requested |
| `pending_review` | Unconfirmed or conflicting | Block generation, raise to review queue |

### 3. Context Packs — Compressed Task Context

Instead of dumping the entire knowledge base into the LLM context window (expensive and confusing), each business scenario has a **Context Pack** — a compact YAML file that declares:

- **`parameter_slots`**: What the LLM must extract or confirm before generating SQL (date range, scope, grain, run mode)
- **Related components**: Which metrics, rules, tables, snippets, and golden SQL files to read
- **Known conflicts**: What to warn the user about

```yaml
# wiki/sql_capabilities/context_packs/scene_a.yml
parameter_slots:
  - name: date_range
    required: true
    type: date_range
  - name: output_grain
    required: true
    type: enum
    values: [day, week, month]
  - name: run_mode
    required: true
    type: enum
    values: [direct_query, mail_report]
metrics: [METRIC.EXAMPLE.RATE]
rules: [RULE.COMMON_EXCLUSIONS]
snippets: [SNIPPET.PARTITION_FILTER, SNIPPET.NULLIF_SAFE_DIVIDE]
```

### 4. Two-Stage Skill Pipeline

SQL generation follows a structured handoff between specialized roles:

```
Requirement Analyst        →        SQL Developer
  Extracts parameter slots               Assembles SQL from
  Confirms metric definitions            snippets/golden SQL
  Designs CTE orchestration              Runs self-checks
                                         Outputs + rule citations
```

Followed by independent review:

```
SQL Reviewer             →         SQL Runner
  Checks partitions                   Safety checks
  Checks JOIN conditions              Execution & logging
  Checks business logic
  Outputs severity-graded report
```

### 5. Forward Dependencies + Reverse Impact Index

Components only declare forward dependencies (`depends_on`). A script generates the reverse `impact_index.yml`. When someone changes a rule, you can instantly see which metrics, snippets, golden SQL, and context packs are affected — no grep-and-hope.

### 6. Git as Change Control Layer

Every change is tracked through Git. Agents inspect `git status` and `git diff` before and after modifications. Commits use standardized prefixes (`migrate:`, `fix:`, `registry:`, `docs:`, `skill:`, `lint:`).

---

## Project Structure

```
kb-blueprint/
├── purpose.md                  # Project goals and boundaries
├── ARCHITECTURE.md             # Full architecture and design rationale
├── schema.md                   # Structural rules, conflict priorities, workflows
├── overview.md                 # Knowledge base overview template
├── index.md                    # Main entry index
├── REFACTOR_PLAN.md            # Migration strategy and phase planning
├── Agent.md                    # AI agent collaboration guide
├── log.md                      # Change log
├── CHANGELOG.md                # Release changelog
├── CONTRIBUTING.md             # Contribution guidelines
├── LICENSE                     # MIT License
│
├── raw/                        # 📦 Evidence Layer — original SQL, emails, templates
│   └── README.md
│
├── wiki/                       # 📚 Semantic Layer
│   ├── business/               #   Business concepts, workflows, glossaries
│   ├── data_assets/            #   Table schemas, JOINs, field enums
│   │   ├── tables/
│   │   ├── joins/
│   │   └── enums/
│   ├── metrics/                #   Metric definitions with formulas
│   ├── sql_capabilities/
│   │   ├── context_packs/      #   Task-specific compressed context (YAML)
│   │   ├── golden/             #   Reusable complete SQL entrypoints
│   │   ├── snippets/           #   Composable SQL fragments
│   │   └── tasks/              #   Task workflow definitions
│   ├── cases/                  #   Historical analysis case reviews
│   └── sources/                #   Summaries of raw evidence
│
├── schema/                     # ⚖️ Control Layer
│   ├── registries/             #   Single source of truth (YAML)
│   │   ├── rules.yml           #     Business rules, filters, exclusions
│   │   ├── metrics.yml         #     Metric formulas and dependencies
│   │   ├── tables.yml          #     Table metadata and field definitions
│   │   ├── snippets.yml        #     SQL snippet catalog
│   │   └── glossary.yml        #     Terminology with aliases
│   ├── reviews/                #   Governance queue
│   │   ├── review_queue.md     #     Items needing human confirmation
│   │   └── conflict_list.md    #     Known conflicts affecting generation
│   ├── lint/                   #   Static analysis rules
│   │   └── lint_rules.yml
│   ├── migration_inventory.md  #   Migration tracking ledger
│   ├── migration_status.yml    #   Machine-readable migration snapshot
│   └── impact_index.yml        #   Reverse dependency map
│
└── skills/                     # 🤖 Execution Layer
    ├── kb-refactor/            #   Knowledge base governance skill
    │   ├── SKILL.md
    │   └── references/
    ├── sql-generator/          #   SQL generation skill
    │   ├── README.md
    │   ├── 需求分析师.md         #     Requirement Analyst role
    │   └── SQL开发工程师.md      #     SQL Developer role
    ├── lint/                   #   SQL review skill
    ├── sql-runner/             #   SQL execution skill
    └── evals/                  #   Evaluation scenarios
```

---

## Quick Start

### 1. Clone and Initialize

```bash
git clone https://github.com/YOUR_ORG/kb-blueprint.git your-kb
cd your-kb
```

### 2. Customize the Root Documents

Edit the following files to match your domain:

| File | What to Change |
|------|---------------|
| `purpose.md` | SQL engine, default boundaries, success criteria |
| `overview.md` | Your business themes, core tables, confirmed constraints |
| `ARCHITECTURE.md` | Update the "Context Pack" section with your scenarios |

### 3. Populate Your Registries

Start filling in the YAML registries with your actual business knowledge:

```bash
# Edit these files with your real domain data
schema/registries/rules.yml       # Your business rules, filters, date windows
schema/registries/metrics.yml     # Your metric definitions
schema/registries/tables.yml      # Your table schemas
schema/registries/snippets.yml    # Your reusable SQL fragments
schema/registries/glossary.yml    # Your domain terminology
```

### 4. Create Your First Context Pack

Pick one business scenario (e.g., "Daily Report") and create a context pack:

```bash
cp wiki/sql_capabilities/context_packs/_TEMPLATE.yml \
   wiki/sql_capabilities/context_packs/my_scenario.yml
```

Fill in the `parameter_slots` and link to the relevant metrics, rules, and tables.

### 5. Add Business Knowledge

```bash
# Business concepts
wiki/business/

# Table documentation (one file per table)
wiki/data_assets/tables/

# JOIN relationships
wiki/data_assets/joins/

# Metric detail pages (one per metric)
wiki/metrics/
```

### 6. Build Golden SQL and Snippets

- **Golden SQL**: Complete, production-tested SQL queries → `wiki/sql_capabilities/golden/`
- **Snippets**: Reusable fragments (filters, JOINs, CASE statements) → `wiki/sql_capabilities/snippets/`

### 7. Configure Your AI Agent

Point your AI coding agent (Claude Code, Codex, Cursor, etc.) to this knowledge base. The agent should:

1. Read `ARCHITECTURE.md` and `Agent.md` first to understand the rules
2. Use context packs as entry points for SQL generation
3. Follow the two-stage pipeline (Analyst → Developer → Reviewer)

See `skills/` for ready-to-use skill definitions compatible with AI agent systems.

---

## When to Use KB-Blueprint

✅ **Use this framework when:**
- Your team repeatedly writes similar SQL for business reports
- You have 20+ tables and metrics with undocumented edge cases
- Different people (or LLMs) produce different results for "the same query"
- You want to migrate from scattered knowledge to a governed single source of truth
- You need AI agents to generate SQL that matches your exact business logic

❌ **Skip this when:**
- Your data model is trivial (3-5 tables)
- You're doing ad-hoc exploration, not repeatable reporting
- You don't need AI-assisted SQL generation

---

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| **YAML registries over database** | Git-friendly, diffable, no infrastructure needed |
| **Markdown for semantic pages** | Human-readable, LLM-friendly, Obsidian-compatible |
| **Context Packs over full context injection** | Reduces token usage by 10-50x per task |
| **Forward-only dependency model** | Avoids inconsistency between `depends_on` and `used_by` |
| **Review queue, not auto-resolution** | Business logic ambiguity requires human judgment |
| **Git for change control** | Already the tool developers use; no new workflow to learn |

---

## Comparison

| Feature | KB-Blueprint | Plain Markdown Docs | DBT Docs | Data Catalogs (Amundsen, DataHub) |
|---------|-------------|---------------------|----------|-----------------------------------|
| LLM-optimized structure | ✅ | ❌ | ⚠️ Partial | ❌ |
| Source authority tracking | ✅ | ❌ | ❌ | ❌ |
| Conflict detection / review queue | ✅ | ❌ | ❌ | ❌ |
| Snippet registry with contracts | ✅ | ❌ | ❌ | ❌ |
| Context Packs (compressed task context) | ✅ | ❌ | ❌ | ❌ |
| Impact analysis on change | ✅ | ❌ | ✅ | ✅ (lineage) |
| Agent skill pipeline | ✅ | ❌ | ❌ | ❌ |
| Zero infrastructure | ✅ | ✅ | ❌ | ❌ |
| Migration tooling | ✅ | ❌ | ❌ | ❌ |

---

## Built-in Generic Components

The framework ships with domain-agnostic infrastructure ready to use:

- **4 Structural Snippets**: Partition filter, NULLIF safe division, CTE skeleton, step-table skeleton
- **3 SQL Glossary Terms**: CTE, partition pruning, step-table execution
- **Complete YAML Registry Skeletons**: Rules (5 universal rules), metrics, tables, snippets, glossary — all with field contracts
- **Lint Rule Definitions**: Partition checks, JOIN validation, SELECT *, naming conventions, report formatting
- **Two-Stage Skill Roles**: Requirement Analyst and SQL Developer with handoff document templates
- **Context Pack / Golden SQL / Task Templates**: Copy-paste ready
- **All YAML files validated**: No syntax errors in shipped templates

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on submitting issues, feature requests, and pull requests.

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

## Acknowledgments

KB-Blueprint was extracted and generalized from a production knowledge base that powers daily Hive SQL generation for a quality inspection operations team. The architecture has been proven to reduce SQL generation errors, eliminate copy-paste drift, and enable LLMs to produce audit-ready business queries with cited rule references.
