# Refactor Playbooks

Use this file for phase-specific procedures.

## P0: Architecture Skeleton

1. Create root documents: `purpose.md`, `schema.md`, `ARCHITECTURE.md`, `index.md`, `overview.md`, `REFACTOR_PLAN.md`, `Agent.md`, `log.md`.
2. Create directory structure: `raw/`, `wiki/`, `schema/`, `skills/`.
3. Create registry templates: `rules.yml`, `metrics.yml`, `tables.yml`, `snippets.yml`, `glossary.yml`.
4. Create review infrastructure: `review_queue.md`, `conflict_list.md`.
5. Create migration infrastructure: `migration_inventory.md`, `migration_status.yml`, `impact_index.yml`.
6. Create lint rule file: `schema/lint/lint_rules.yml`.
7. Create `.gitignore` and `.llmignore`.
8. Create skill skeletons.

Validation: directory structure complete, all YAML files parseable.

## P1: Core Business Scenario

Pick one scenario and do a full vertical migration:

1. Read old business documents and raw SQL for the chosen scenario.
2. Preserve valuable raw SQL under `raw/`.
3. Create or update business pages under `wiki/business/`.
4. Read table docs directly used by the scenario logic.
5. Update core table pages and `tables.yml`.
6. Extract reusable filters/JOINs into snippets.
7. Create a context pack with `parameter_slots`.
8. Add high-frequency terms to glossary.
9. Update migration inventory, migration status, review queue, and log.

Validation:
- No valuable old content is only referenced by old path.
- Context pack correctly describes parameter slots.
- Snippets are independently usable.

## P2: Data Dictionary

1. Migrate table structure pages.
2. Register tables in `tables.yml`.
3. Document partition fields, primary keys, and grain.
4. Document common JOIN relationships.
5. Migrate field enums.
6. Create JOIN reference pages.

Validation:
- Every table referenced by golden/snippet has a registry entry.
- JOIN conditions are documented and tested.

## P3: Metrics

For each metric:

1. Migrate the metric definition page under `wiki/metrics/`.
2. Identify numerator, denominator, time grain, dimensions, and exclusion rules.
3. Register metric in `metrics.yml`.
4. Register or update rules and snippets.
5. Link to tables and fields.
6. Create or update context pack.
7. Add glossary terms for ambiguous metric names.
8. Add review items for unresolved specs.

Validation:
- Metric formula is explicit.
- Time grain is explicit.
- Numerator and denominator fields are traceable to table assets.
- Old SQL differences are marked as derived or legacy.

## P4: SQL Templates and Golden SQL

1. Preserve old templates in `raw/` or `raw/archive/`.
2. Decide whether the template is authoritative, derived, or legacy.
3. Create golden SQL only for reusable current SQL entrypoints.
4. Extract repeated WHERE, JOIN, CASE, aggregation, date, and format structures into snippets.
5. Update snippets registry and context packs.
6. Record old-template conflicts in the golden SQL page.

Validation:
- Golden SQL uses current confirmed specs.
- Derived templates do not override authoritative raw.
- Report step tables only target the allowed database.

## P5: Raw and Mail Preservation

1. Copy valuable old SQL/mail/template artifacts to `raw/`.
2. Keep historical derived templates under `raw/archive/` when not current.
3. Update migration inventory.
4. Add source summary if the raw file is important for future SQL generation.
5. Mark source authority.

Validation:
- The old KB can be deleted without losing useful evidence.
- Current authority is clear.

## P6: Minimum Executable Skill

1. Pick one context pack.
2. Read parameter slots.
3. Read referenced metrics/rules/tables/snippets/golden SQL.
4. Generate SQL draft or inspection output.
5. Return rule references and unresolved assumptions.
6. Run lint checks.

## P7: Governance

1. Add blocking level and module to review queue.
2. Generate `schema/impact_index.yml`.
3. Add cross-reference lint checks.
4. Check every context pack has parameter slots.
5. Check glossary has high-frequency terms.
6. Keep `migration_status.yml` aligned with migration inventory.

Validation:
- A spec change can list impacted metrics, snippets, golden SQL, and context packs.
- Pending review items cannot silently become active generation rules.
