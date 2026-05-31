# Contributing to KB-Blueprint

Thanks for your interest in contributing! This document outlines how to get involved.

## Ways to Contribute

- **Bug reports**: Found a broken link, invalid YAML, or design flaw? Open an issue.
- **Feature requests**: Have an idea for a new skill, lint rule, or registry field? Describe the use case.
- **Documentation**: Improvements to README, architecture docs, or inline comments are always welcome.
- **Templates & examples**: Submit additional context pack templates, snippet patterns, or skill role definitions.
- **Tools & scripts**: Validation scripts, impact index generators, migration helpers.

## Getting Started

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes, following the conventions below.
4. Run validation: verify all YAML files parse correctly.
5. Open a pull request with a clear description of the change and its motivation.

## Conventions

### Git Commits

Use short, lowercase commit messages with one of these prefixes:

- `migrate:` — content migration from old knowledge base
- `fix:` — correcting a spec or broken reference
- `registry:` — registry-only updates
- `docs:` — documentation improvements
- `skill:` — skill or workflow updates
- `lint:` — lint rule or validation script changes
- `chore:` — ignore rules, tooling, maintenance
- `feat:` — new feature or capability

### YAML Validation

All `.yml` files under `schema/` must be valid YAML. Before submitting:

```bash
python3 -c "
import yaml, os
for root, dirs, files in os.walk('schema'):
    for f in files:
        if f.endswith('.yml') or f.endswith('.yaml'):
            with open(os.path.join(root, f)) as fh:
                yaml.safe_load(fh)
            print(f'OK {f}')
"
```

### Component ID Naming

Follow the established ID conventions:

| Type | Pattern | Example |
|------|---------|---------|
| Rule | `RULE.{CATEGORY}.{NAME}` | `RULE.DATE.HIVE_CONSTANT_WINDOW` |
| Metric | `METRIC.{CATEGORY}.{NAME}` | `METRIC.EXAMPLE.RATE` |
| Table | `TABLE.{database}.{table}` | `TABLE.example_db.example_table` |
| Snippet | `SNIPPET.{CATEGORY}.{NAME}` | `SNIPPET.STRUCTURE.PARTITION_FILTER` |
| Term | `TERM.{CATEGORY}.{NAME}` | `TERM.SQL.CTE` |
| Context Pack | `CONTEXT.{CATEGORY}` | `CONTEXT.SCENE_A` |
| Golden SQL | `GOLDEN.{CATEGORY}.{NAME}` | `GOLDEN.EXAMPLE` |

### Frontmatter

All markdown pages must include:

```yaml
---
id: COMPONENT_TYPE.NAME
type: metric  # one of the defined types
status: active
version: 1.0.0
owner: your-identifier
updated_at: YYYY-MM-DD
sources:
  - path/to/evidence
---
```

### No Business Content in Core

The framework itself should remain domain-agnostic. Business-specific content belongs in separate repository instances, not in the upstream template.

## Pull Request Process

1. Ensure your PR addresses a single concern (one feature, one fix).
2. Update documentation if your change affects usage.
3. Update `CHANGELOG.md` under `[Unreleased]`.
4. PRs are reviewed by maintainers. We aim to respond within a week.

## Code of Conduct

Be respectful. Assume good intent. Provide constructive feedback.
