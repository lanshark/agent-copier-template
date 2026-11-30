# Contributing to agent-copier-template

Thank you for contributing to agent-copier-template. This repository is a Copier
template: changes normally affect the files it installs into other projects from
`template/`, rather than a Python package installed from this repository.

## Before You Start

- Check existing issues and pull requests before starting work.
- Discuss a substantial feature or a change to the defaults it installs in an
  issue first.
- Read `AGENTS.md`, `README.md`, `copier.yml`, and the relevant files under
  `template/`.

## Development Setup

You need Git, Python (any version supported by Copier), Copier, and pre-commit.

```bash
git clone https://github.com/lanshark/agent-copier-template.git
cd agent-copier-template
uv tool install copier
uv tool install pre-commit
pre-commit install
```

If you already have Copier or pre-commit installed, use those instead. The
template has no root Python package or `pyproject.toml`.

## Making a Change

1. Create a focused branch from `main`.
2. Change `copier.yml` and files under `template/` as needed.
3. Add a concise entry under `Next Release` in `CHANGELOG.md`.
4. Update `README.md` when a question, default, or installed file changes.
5. Render the affected configuration locally and check the output.

`adoption_date` has no default, so pass it when rendering. For example, render
the defaults into a disposable directory:

```bash
copier copy --defaults --force --vcs-ref HEAD --data adoption_date=2026-01-01 . /tmp/agent-copier-template-rendered
```

To exercise a non-default option, pass it explicitly:

```bash
copier copy --defaults --force --vcs-ref HEAD --data adoption_date=2026-01-01 --data language=none . /tmp/agent-copier-template-rendered
```

Without `--vcs-ref HEAD`, Copier renders the newest release tag instead of
your branch; with it, uncommitted changes are included too. Testing
`copier update` also needs a release tag on an earlier commit to update from.

Run the repository checks before pushing:

```bash
pre-commit run --all-files
```

The GitHub Actions workflow is the authoritative validation. It renders
representative configurations and checks that the answers file is written, that
no symlink is broken, that `scripts/new-feature.sh` scaffolds a feature, and
that `scripts/link-agent-docs.sh` is safe to re-run on an existing `AGENTS.md`.

## Releases

Releases are tagged by date plus a same-day sequence number, for example
`2026.11.30.01`. Copier orders these tags as versions, so keep the format exact:
a prefix such as `Release-` would make Copier ignore the tag.

## Pull Requests

Keep each pull request focused on one concern. In the description, include:

- What changed and why.
- Which Copier questions or configurations are affected.
- How you verified the change locally.
- Any update guidance for projects that already applied the template.

Before requesting review, ensure the configurations you changed render cleanly
and that the GitHub Actions checks are green.

## Code Style

Most of the template is Markdown and shell. The repository's own Python follows
the conventions in `AGENTS.md`: four-space indentation, double quotes, type
hints, and Google-style docstrings. YAML uses double quotes and four-space
indentation, enforced by `yamllint`. Keep Jinja conditionals small and make the
rendered output easy to review.

## Getting Help

Use issues for questions, reproducible bugs, and well-defined feature requests.
Do not report security vulnerabilities in public issues; see `SECURITY.md`
instead.

## License

By contributing, you agree that your contributions are licensed under the MIT
License.
