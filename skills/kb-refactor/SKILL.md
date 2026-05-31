---
name: kb-refactor
description: |
  Use when migrating, restructuring, or governing the knowledge base,
  including old content migration, raw evidence preservation, business pages,
  registries, glossary, context packs, review queue, migration status,
  impact index, golden SQL, snippets, and skill/lint updates.
---

# KB Refactor

This skill governs the refactoring of the knowledge base. It is for knowledge-base architecture work, not ordinary SQL generation.

## Required First Reads

Always read these before changing the knowledge base:

1. `REFACTOR_PLAN.md`
2. `schema/migration_inventory.md`
3. `schema/reviews/review_queue.md`
4. `schema/reviews/conflict_list.md`
5. `log.md`
6. Relevant files in `schema/registries/`

## Non-Negotiable Rules

- New KB must independently replace the old KB. Never leave only an old path reference when the old content is valuable.
- User-confirmed specs win over old docs and raw SQL.
- SQL engine is as configured. Date windows are demand-specific; do not default to a fixed number of days unless the task says so.
- Every core scenario must have or update a context pack with `parameter_slots`.
- Every important term must be registered in `schema/registries/glossary.yml`.
- Every material rule, metric, table, snippet, golden SQL, context pack, review, migration status, impact index, and log entry must stay synchronized.
- Use Git as the change-control layer. Inspect status before edits, review diffs before final response, and do not commit unless the user asks.

## Source Authority

Use this priority when sources conflict:

1. `user_confirmed`
2. `authoritative_raw`
3. `derived_template`
4. `legacy_reference`
5. `pending_review`

Do not promote `derived_template`, `legacy_reference`, or `pending_review` into current SQL defaults without explicit user confirmation.

## Main Workflow

1. **Start from Git state**
   - Run `git status --short` before making changes.
   - Treat existing uncommitted changes as user or agent work.
   - Do not overwrite or revert them unless explicitly requested.

2. **Classify the task**
   - Business page migration
   - Data dictionary/table/JOIN migration
   - Metric migration
   - Golden SQL or snippet extraction
   - Raw evidence preservation
   - Skill/lint/governance update

3. **Build the source map**
   - Locate old files.
   - Read related new KB pages and registries.
   - Check glossary terms, context packs, review queue, migration inventory, and impact index.

4. **Resolve authority and conflicts**
   - Mark each source as user-confirmed, authoritative raw, derived template, legacy reference, or pending review.
   - Ask only when a conflict blocks safe migration and cannot be resolved from confirmed rules.

5. **Preserve evidence**
   - Copy valuable old SQL/mail/template artifacts into `raw/` or `raw/archive/`.
   - Record whether the preserved artifact is authoritative or derived.

6. **Write semantic artifacts**
   - Business concepts → `wiki/business/`.
   - Tables, fields, enums, joins → `wiki/data_assets/`.
   - Metrics → `wiki/metrics/`.
   - Reusable SQL fragments → `wiki/sql_capabilities/snippets/`.
   - Complete reusable SQL entrypoints → `wiki/sql_capabilities/golden/`.
   - Cases → `wiki/cases/`.

7. **Synchronize registries and governance**
   - Update rules, metrics, tables, snippets, glossary, context packs.
   - Update review queue for unresolved issues.
   - Update migration inventory and migration status.
   - Regenerate impact index.
   - Update log.

8. **Validate**
   - Run YAML/frontmatter checks.
   - Run `check_kb_refactor.rb` (if available).
   - For SQL/golden changes, check source authority and registered dependencies.
   - Run `git diff --stat` and inspect targeted diffs.

## Git Workflow

Before edits:
```bash
git status --short
git log --oneline -n 8
```

When reviewing recent agent work:
```bash
git show --stat --oneline HEAD
git show --name-only HEAD
git show HEAD -- path/to/file
```

Before final response:
```bash
git diff --stat
git diff -- path/to/file
git status --short
```

Commit policy:
- Do not create commits unless the user asks.
- Keep commits small and thematic.
- Suggested prefixes: `migrate:`, `fix:`, `registry:`, `docs:`, `skill:`, `lint:`, `chore:`.

## Registry Update Checklist

For every change, decide which of these must be updated:
- `schema/registries/rules.yml`
- `schema/registries/metrics.yml`
- `schema/registries/tables.yml`
- `schema/registries/snippets.yml`
- `schema/registries/glossary.yml`
- `wiki/sql_capabilities/context_packs/*.yml`
- `schema/reviews/review_queue.md`
- `schema/migration_inventory.md`
- `schema/migration_status.yml`
- `schema/impact_index.yml`
- `schema/lint/lint_rules.yml`
- `log.md`
- `index.md`

Do not create orphan pages, snippets, or terms without a registry/index path.

## Phase Playbooks

Use `references/refactor_playbooks.md` when executing phase work.
Use `references/component_contracts.md` when adding or updating components.

## Final Response Shape

When finishing a refactor task, report:
- Files changed.
- Source authority decisions.
- Registries/context packs updated.
- Review items added or resolved.
- Validation performed.
- Remaining blocked or pending items.
