# Changelog

All notable changes to KB-Blueprint will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-05-31

### Added

- Initial release of KB-Blueprint framework.
- Four-layer governance architecture: `raw/`, `wiki/`, `schema/`, `skills/`.
- YAML registry system: rules, metrics, tables, snippets, glossary.
- Context Pack mechanism with `parameter_slots` contract.
- Two-stage skill pipeline: Requirement Analyst → SQL Developer.
- Independent SQL Reviewer and SQL Runner roles.
- Source authority level system (user_confirmed → pending_review).
- Forward dependency + reverse impact index model.
- Review queue and conflict list governance.
- Migration inventory and status tracking.
- Lint rule definitions for SQL static analysis.
- 4 structural SQL snippets: partition filter, safe division, CTE skeleton, step-table skeleton.
- Complete architecture documentation (`ARCHITECTURE.md`).
- Agent collaboration guide (`Agent.md`).
- Refactoring strategy and phase plan (`REFACTOR_PLAN.md`).
- Component contracts reference (`component_contracts.md`).
- Phase playbooks reference (`refactor_playbooks.md`).
- Template files for context packs, golden SQL, and task workflows.
- README, CONTRIBUTING, and LICENSE files.

[Unreleased]: https://github.com/YOUR_ORG/kb-blueprint/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/YOUR_ORG/kb-blueprint/releases/tag/v1.0.0
