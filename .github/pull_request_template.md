## Summary

<!-- Provide a clear and concise description of what this PR does -->

## Related Issues

<!-- Link to related issues using #issue_number -->

Fixes #
Related to #

## Type of Change

<!-- Check all that apply -->

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (needs manual changes in projects that already applied the template)
- [ ] Documentation update
- [ ] CI/CD update
- [ ] Dependency update
- [ ] Refactoring (no change to rendered output)

## What Changed

<!-- Provide a detailed description of the changes -->

### Template Changes

<!-- If this affects what the template installs -->

- [ ] Added new Copier questions
- [ ] Modified existing questions or defaults
- [ ] Added conditional file generation
- [ ] Changed template-owned files (refreshed by `copier update`)
- [ ] Changed project-owned files (only affect new projects)

### Areas Affected

<!-- Check all that apply -->

- [ ] Workflow rules (`docs/ai/workflow.md`)
- [ ] Language style guides (`docs/ai/standards/`)
- [ ] `AGENTS.md` / `CLAUDE.md`
- [ ] Skills and skill symlinks
- [ ] Feature and ADR templates
- [ ] Scripts (`new-feature.sh`, `link-agent-docs.sh`)
- [ ] Ponytail plugin setting
- [ ] Repository CI/CD

## Testing Checklist

<!-- Confirm that you've tested the changes -->

- [ ] Rendered each affected configuration with `--vcs-ref HEAD`
- [ ] Rendered output reviewed (no stray Jinja, blank-line, or indentation issues)
- [ ] Skill symlinks resolve in the rendered project
- [ ] Scripts run in the rendered project (if changed)
- [ ] `copier update` from the previous release tag tested (if template-owned files changed)
- [ ] `pre-commit run --all-files` passes

## Backward Compatibility

<!-- How does this affect projects that already applied the template? -->

- [ ] Fully backward compatible
- [ ] Picked up by `copier update` with no user action
- [ ] Only affects newly applied projects
- [ ] Requires manual intervention (describe below, and in CHANGELOG)

**Update Guidance:**

<!-- What should existing projects do after updating? -->

## Security Considerations

<!-- Any security implications of this change? e.g. new scripts, plugins, or agent permissions -->

- [ ] No security impact
- [ ] Security improvement
- [ ] Potential security concern (describe below)

## Documentation

<!-- Check all that apply -->

- [ ] README updated
- [ ] CHANGELOG.md updated
- [ ] Copier question help text updated
- [ ] No documentation needed

## Checklist

<!-- Final pre-merge checklist -->

- [ ] Follows the style rules in `AGENTS.md`
- [ ] Self-review completed
- [ ] One concern per PR
- [ ] PR title clearly describes the change

## Additional Notes

<!-- Any additional context, concerns, or information for reviewers -->
