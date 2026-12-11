# Changelog for LANshark Agent Copier Template

All notable changes to this project are documented in this file.

## Next Release

## 2026-12-10: 2026.12.10.01

- Update `astral-sh/setup-uv` to v10.4.2 in the CI workflows and the ruff
  pre-commit hook to v0.17.7.
- Add an Attribution section to `README.md`, and reformat its tables, JSON
  example, and emphasis markers.

## 2026-11-30: 2026.11.30.01

- Switch release tags to date style (`YYYY.MM.DD.NN`); add `2026.11.28.01`-`.05`
  on the commits of the existing `v1.0.0`-`v1.2.1` tags, which are kept.
- Add repository tooling and community files adapted from django-copier:
  `.editorconfig`, `.gitignore`, pre-commit and yamllint config, `AGENTS.md`,
  `CLAUDE.md`, `CONTRIBUTING.md`, `SECURITY.md`, `LICENSE`, issue and pull request
  templates, Dependabot config, and CI workflows that render and check this
  template.
