# Component Contracts

Use these contracts when updating knowledge-base artifacts.

## Frontmatter

All semantic markdown pages need:

- `id` — unique component ID, format `{TYPE}.{CATEGORY}.{NAME}`
- `type` — one of: purpose, architecture, schema, index, overview, registry, business, table, join, enum, metric, snippet, golden_sql, task, context_pack, case, source_summary, migration_inventory, review_queue, conflict_list, log, skill, skill_doc, eval, refactor_plan, agent_guide
- `status` — active, draft, review, archive
- `version` — semver
- `owner` — owner identifier
- `updated_at` — YYYY-MM-DD
- `sources` — list of source file paths

Use `sources` for evidence, not for default authority. Authority should be stated in body or registry fields.

## Rules Registry

Rules belong in `schema/registries/rules.yml`.

Fields:
- `id` — RULE.{CATEGORY}.{NAME}
- `name` — human-readable name
- `status` — active, review, reference, archive
- rule payload: `values`, `expression`, `formula`, or `notes`
- `source_authority` — user_confirmed, authoritative_raw, derived_template, legacy_reference, pending_review
- `sources` — evidence paths
- `depends_on` — list of component IDs this rule depends on

Statuses:
- `active` — usable in current SQL generation
- `review` — blocked or pending confirmation
- `reference` — useful context but not default SQL behavior
- `archive` — historical only

## Metrics Registry

Metrics belong in `schema/registries/metrics.yml`.

Fields:
- `id` — METRIC.{CATEGORY}.{NAME}
- `name`, `status`, `formula`
- `numerator` — { fields, time_field, description }
- `denominator` — { fields, time_field, description }
- `time_grain` — day, week, month
- `dimensions` — list of dimension fields
- `rules`, `tables`, `golden_sql`
- `source_authority`, `sources`

Every migrated metric should have a metric page in `wiki/metrics/`.

## Tables Registry

Tables belong in `schema/registries/tables.yml`.

Fields:
- `id` — TABLE.{database}.{table}
- `database`, `table`, `status`, `grain`
- `partition` — { field, format }
- `primary_keys`
- `fields` — [{ name, type, description }]
- `joins` — [{ target, on, type }]
- `source_authority`, `sources`

## Snippets Registry

Snippets belong in `schema/registries/snippets.yml` and `wiki/sql_capabilities/snippets/`.

Fields:
- `id` — SNIPPET.{CATEGORY}.{NAME}
- `path`, `status`
- `params` — template parameters
- `required_fields` — input fields needed
- `outputs` — what this snippet produces
- `depends_on`, `source_authority`

Snippet markdown pages should include:
- Contract inputs
- Outputs
- SQL block
- Notes on usage constraints

## Glossary

Terms belong in `schema/registries/glossary.yml`.

Fields:
- `id` — TERM.{CATEGORY}.{NAME}
- `term`, `aliases`, `definition`
- `source_authority`, `related`, `sources`

Add terms for high-frequency business concepts, metrics, grains, SQL structures, and ambiguous internal wording.

## Context Packs

Context packs belong in `wiki/sql_capabilities/context_packs/`.

Required fields:
- `id` — CONTEXT.{CATEGORY}
- `type: context_pack`
- `status`, `version`, `updated_at`
- `purpose` — when to use this context pack
- `parameter_slots` — list of parameters the skill should extract
- related `metrics`, `rules`, `tables`, `snippets`, `golden_sql`, `notes`

Every context pack must define `parameter_slots`. Common slots:
- `date_range`, `data_scope`, `business_sources`, `output_grain`, `metric_scope`, `run_mode`

## Golden SQL

Golden SQL belongs in `wiki/sql_capabilities/golden/`.

Fields:
- `id` — GOLDEN.{CATEGORY}.{NAME}
- `type: golden_sql`
- `status`, `version`, `owner`, `updated_at`
- `sources`, `derived_references`, `depends_on`

Golden SQL pages should state:
- Authoritative source
- Derived or legacy references
- Current generation constraints
- Required snippets/rules/tables
- Known old-template conflicts

## Review Queue

Review queue entries should include:
- ID, type, question, suggested handling
- `blocking_level`: blocking, important, or informational
- `module`: phase or domain

## Migration Status

`schema/migration_status.yml` is a machine-readable progress snapshot.
The detailed source of truth remains `schema/migration_inventory.md`.

## Impact Index

`schema/impact_index.yml` stores reverse `consumed_by` links.
- Components declare `depends_on` (forward).
- Impact index stores `consumed_by` (reverse).
- Do not manually maintain inconsistent `used_by` fields.

## Log

Every meaningful refactor change must add a concise entry to `log.md`.
