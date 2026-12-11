# agent-copier-template

A [Copier](https://copier.readthedocs.io/) template that adds a document-first AI
development workflow to an existing (or new) project. Works with Claude Code and
Codex. Extracted from django-copier's `ai-driven-development` feature so it can be
applied to any repository, independent of language or framework.

## What it installs

| Path                                     | Owner    | Purpose                                                                                                               |
| ---------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------- |
| `AGENTS.md`                              | project  | Project-specific agent instructions; points to the workflow. Not overwritten if present.                              |
| `CLAUDE.md`                              | project  | Imports `AGENTS.md` and the workflow for Claude Code. Not overwritten if present.                                     |
| `docs/ai/workflow.md`                    | template | Working principles, document-first workflow, source-of-truth order, feature and ADR conventions, validation commands. |
| `docs/ai/standards/python.md`            | template | Python/YAML style (only when `language=python`).                                                                      |
| `docs/ai/skills/bootstrap-ai-docs/`      | template | One-time skill: drafts `vision.md`/`architecture.md` from existing code.                                              |
| `docs/vision.md`, `docs/architecture.md` | project  | Product and architecture documents (skeletons).                                                                       |
| `docs/adr/template.md`                   | template | Project-wide ADR template.                                                                                            |
| `features/_template/`                    | template | `feature.md`, `SKILL.md`, `history.md`, `adr/template.md`.                                                            |
| `features/ai-driven-development/`        | project  | The workflow as the first feature, with ADR 0001.                                                                     |
| `.claude/skills/`, `.agents/skills/`     | template | Symlinks that make each feature a skill.                                                                              |
| `scripts/new-feature.sh`                 | template | Scaffolds a feature folder and its skill symlinks.                                                                    |
| `scripts/link-agent-docs.sh`             | template | Adds workflow pointers to a pre-existing `AGENTS.md`/`CLAUDE.md`.                                                     |

**Template-owned** files are refreshed by `copier update`; don't edit them in the
project. Make generic changes here, and project-specific ones in `AGENTS.md`.
**Project-owned** files are written once and then belong to the project.

## Usage

Apply to a project (run from the project root; commit or stash first):

```bash
copier copy --data adoption_date=$(date +%F) gh:lanshark/agent-copier-template .
```

If the project already had `AGENTS.md` or `CLAUDE.md`, wire them up:

```bash
scripts/link-agent-docs.sh
```

Then ask your agent to run the `bootstrap-ai-docs` skill, and create features as you
touch them:

```bash
scripts/new-feature.sh user-onboarding
```

Pull in later template changes. The answers file has a custom name, so `-a` is
required:

```bash
copier update -a .copier-answers.agents.yml
```

Change an answer (e.g. the test command) at the same time:

```bash
copier update -a .copier-answers.agents.yml --data "test_cmd=uv run pytest"
```

After changing `language` on a project whose `AGENTS.md`/`CLAUDE.md` predate the
template, re-run `scripts/link-agent-docs.sh` to add the Python guide pointer. It
only adds lines that are missing, so re-running is safe.

`copier update` needs this template to be a git repository with release tags,
and the destination project to be a clean git working tree. Releases are tagged
by date plus a same-day sequence number (e.g. `2026.11.28.01`), which Copier
orders as a version. The earlier `v1.x` tags are kept so projects that applied
them can still update.

## Questions

| Question                                | Default           | Effect                                                                                                                                                                        |
| --------------------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `project_name`                          | folder name       | Used in document headings.                                                                                                                                                    |
| `adoption_date`                         | (required)        | Date in ADR 0001 and the first history entry.                                                                                                                                 |
| `agents`                                | `claude`, `codex` | Which of `CLAUDE.md`, `.claude/skills/`, `.agents/skills/` are created.                                                                                                       |
| `language`                              | `python`          | Adds `docs/ai/standards/python.md`; `none` for language-neutral.                                                                                                              |
| `python_line_length`                    | `88`              | _(Python only)_ Line length the Python guide tells the agent to use; set it to your linter's limit.                                                                           |
| `test_cmd`, `lint_cmd`, `typecheck_cmd` | blank             | Listed under Validation in the workflow.                                                                                                                                      |
| `use_ponytail`                          | `false`           | _(Claude Code only)_ Recommends the [ponytail](https://github.com/DietrichGebert/ponytail) plugin via `.claude/settings.json`, and adds two rules to the workflow. See below. |
| `workflow_mode`                         | `supervised`      | `supervised`: one approved step at a time. `autonomous`: whole approved plan, then report.                                                                                    |
| `changelog_rule`                        | `false`           | Requires the agent to log every change (`changelog_path`, `changelog_heading`).                                                                                               |

## Optional: ponytail plugin

[ponytail](https://github.com/DietrichGebert/ponytail) is a third-party, MIT-licensed
Claude Code plugin that pushes the agent toward the smallest complete change. Its
philosophy matches this workflow's Working Principles. Answering `use_ponytail=true`:

- writes `.claude/settings.json` so Claude Code offers the plugin to everyone who
  opens the project (each person is asked before it installs);
- adds a "Ponytail Plugin" section to `docs/ai/workflow.md`. It says that the
  minimal-change rules apply to code, not to the workflow's documentation steps,
  and that `shortcut:` comments are also noted in the feature's `history.md`.

Things to know before turning it on:

- Its hooks run with Node.js at every session start; without Node on `PATH` they
  print errors (harmless, but noisy).
- It is third-party code that runs in every contributor's Claude Code, and updates
  arrive whenever its author publishes them.
- By default it logs per-turn usage to `~/.config/ponytail/band/` on each machine
  (outside the repo). Its optional webhook is off unless configured.
- Codex has its own ponytail plugin; Codex users install it themselves.

`.claude/settings.json` is project-owned: if the project already has one, it is left
untouched. Merge these settings into it by hand:

```json
{
  "extraKnownMarketplaces": {
    "ponytail": {
      "source": { "source": "github", "repo": "DietrichGebert/ponytail" }
    }
  },
  "enabledPlugins": { "ponytail@ponytail": true }
}
```

Turning `use_ponytail` off later with `copier update` removes the workflow section
but not these settings; delete them from `.claude/settings.json` yourself.

## Using alongside django-copier

The answers file is `.copier-answers.agents.yml`, so this template can be applied on
top of a project generated by django-copier (which uses `.copier-answers.yml`). Each
template updates independently.

Newer django-copier releases no longer ship the AI scaffold, so the two templates
don't overlap: django-copier provides a Django-focused `docs/architecture.md` (kept,
since it is project-owned here) and module-level `AGENTS.md` files.

Projects generated by older django-copier releases already contain their own copy of
the scaffold. Apply this template to them **before** running django-copier's
`copier update`; otherwise that update deletes their unmodified root `AGENTS.md`,
`CLAUDE.md`, and feature scaffolding. When you apply it, project-owned files
(`AGENTS.md`, `CLAUDE.md`, `docs/vision.md`, `docs/architecture.md`, the
`ai-driven-development` feature documents) are skipped, and Copier asks before
overwriting template-owned files such as `features/_template/`. The existing
`AGENTS.md` will still contain django-copier's copy of the workflow; the
`bootstrap-ai-docs` skill flags those duplicate rules so you can remove them.

## Windows

The skill folders are symlinks. Enable Developer Mode and set
`git config core.symlinks true` before cloning.

## Attribution

This repository is based on ideas developed by my co-worker, Cole Kainz, of RSG, Inc.
