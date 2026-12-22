# Quality Configuration

Single source of truth for all quality settings in py-juxlib.

## Formatting Standards

| Setting | Value | Applies To |
|---------|-------|------------|
| Indent style | spaces | All files |
| Indent size | 4 | Python files |
| Indent size | 2 | YAML, JSON, TOML, Markdown |
| Line length | 88 | Python (ruff default) |
| End of line | lf | All files |
| Final newline | yes | All files |
| Trim trailing whitespace | yes | All files |
| Quote style | double | Python strings |

## Quality Checks by Stage

| Check | Pre-commit | Pre-push | CI | Notes |
|-------|------------|----------|----|-------|
| File hygiene | Yes | Yes | Yes | Whitespace, final newline, YAML/JSON/TOML syntax, merge markers, files over 1 MB, symlinks, case conflicts |
| Private keys (detect-private-key) | Yes | Yes | Yes | |
| Secrets in the staged changes (gitleaks) | Yes | - | - | Uses `GITLEAKS_CONFIG` if it is set |
| Secrets in the whole history (gitleaks) | - | Yes | Yes | Uses `.gitleaks.toml`; false positives in `.gitleaksignore` |
| Linting (ruff check) | Yes | - | Yes | Auto-fix |
| Formatting (ruff format) | Yes | - | Yes | Auto-fix; Python only, not the code blocks in Markdown |
| Markdown links and tables (rumdl) | Yes | - | Yes | Links within the repository only; rules in `[tool.rumdl]` |
| C4 model (Structurizr validate) | Yes | - | Yes | When a `.dsl` file changes; `scripts/check-c4.sh` needs Apple `container`, podman or docker |
| Type checking (ty) | - | Yes | Yes | Checks src/juxlib; with ruff's ANN rules |
| Known vulnerabilities (pip-audit) | - | Yes | Yes | All of `uv.lock`, through `scripts/audit-dependencies.sh` |
| Tests, except slow and integration | - | Yes | Yes | |
| All tests | - | - | Yes | On Python 3.11, 3.12 and 3.13 |
| Coverage of at least 85% | - | - | Yes | Fails the test job |

CI runs the hooks themselves, both stages, in the Code Quality job of
`.github/workflows/test.yml`, so a check added to `.pre-commit-config.yaml` also runs there.
`.github/workflows/security.yml` adds Trivy, and repeats pip-audit every week. Its ruff security
rules (`S`) report only: they do not fail the build.

## Tool Versions

| Tool | Min Version | Purpose |
|------|-------------|---------|
| prek | 0.5.10 | Hook runner, reads pre-commit's configuration format |
| git | 2.54 | Runs the push guard from its configuration |
| ruff | 0.17.8 | Linting and formatting; hooks and CI use the version in `uv.lock` |
| ty | 1.5 | Type checking |
| pytest | 8.0 | Testing |
| gitleaks | 8.30.1 | Secret detection; prek installs it |
| pip-audit | 2.7 | Known vulnerabilities |
| rumdl | 0.4.2 | Markdown links and tables |
| Structurizr | 2026.09.19 | C4 model validation (container image) |

## Configuration Files

| File | Tool | Purpose |
|------|------|---------|
| `.editorconfig` | Editors | Formatting baseline |
| `.pre-commit-config.yaml` | prek | Hook definitions |
| `.gitleaks.toml`, `.gitleaksignore` | gitleaks | Rules for the history scan, and known false positives |
| `scripts/audit-dependencies.sh` | pip-audit | Dependency audit, run by the pre-push hook |
| `scripts/check-push-refs.sh` | git | Push guard: only `main` and tags go to GitHub/GitLab |
| `pyproject.toml` | ruff, ty, pytest | Tool-specific settings |

## Installing the Hooks

Once per clone:

```bash
prek install --hook-type pre-commit --hook-type pre-push
git config hook.push-refs.event pre-push
git config hook.push-refs.command scripts/check-push-refs.sh
```

The push guard is set in git's configuration rather than in `.pre-commit-config.yaml`
because prek and pre-commit show a hook only the first ref of a push.

## Validation Checklist

- [ ] `.editorconfig` matches Formatting Standards table
- [ ] `pyproject.toml` [tool.ruff] line-length = 88
- [ ] `pyproject.toml` [tool.ruff.format] indent-style = "space"
- [ ] `pyproject.toml` requires-python = ">=3.11", from which ty takes the Python version
- [ ] Pre-commit runs all "Pre-commit: Yes" checks
- [ ] Pre-push runs all "Pre-push: Yes" checks
- [ ] CI runs all checks marked "CI: Yes"

## Bypassing Hooks (Emergency Only)

```bash
# Skip pre-commit (document reason in commit message)
git commit --no-verify -m "message"

# Skip pre-push
git push --no-verify
```

Always document why hooks were bypassed and create follow-up issue to fix.
