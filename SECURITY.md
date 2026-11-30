# Security Policy

## Supported Versions

Security fixes are made on the current `main` branch. When release tags are
published, the latest release is the supported released version.

## Reporting a Vulnerability

Please do not report security vulnerabilities through public GitHub issues.

Report them privately by email to [ssharkey@lanshark.com](mailto:ssharkey@lanshark.com)
with the subject `agent-copier-template security report`.

Include, where possible:

- A description of the vulnerability and its impact.
- Steps to reproduce it or a minimal proof of concept.
- The affected template release tag or commit, and the Copier answers used.
- Any suggested mitigation.

Maintainers will acknowledge the report, investigate it, and coordinate a fix
and disclosure with the reporter. Please allow time for a fix before sharing
details publicly.

## Scope

Reports are in scope when they concern this repository's template, its
automation, or insecure defaults in the files it installs: agent instructions
and skills, the `scripts/` helpers, and the optional third-party plugin
recommendation in `.claude/settings.json`. Issues in a project that applied the
template, or in a coding agent or plugin itself, belong with the maintainers of
that project, agent, or plugin.

## Disclosure

After a fix is available, maintainers will document the impact and remediation
in the repository's changelog or release notes as appropriate. Reporters may be
credited with their permission.
