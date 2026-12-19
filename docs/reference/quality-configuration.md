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
|-------|------------|----------|-----|-------|
| Trailing whitespace | Yes | - | Yes | Auto-fix locally |
| End-of-file fixer | Yes | - | Yes | Auto-fix locally |
| YAML/JSON/TOML syntax | Yes | - | Yes | Fast validation |
| Merge conflict markers | Yes | - | Yes | Prevents bad commits |
| Large file check | Yes | - | Yes | Max 1MB |
| Secret detection (gitleaks) | Yes | - | Yes | Critical security |
| Ruff linting | Yes | - | Yes | Auto-fix enabled |
| Ruff formatting | Yes | - | Yes | Auto-fix enabled |
| ty type checking | - | Yes | Yes | With ruff's ANN rules |
| pytest (fast) | - | Yes | Yes | Exclude slow/integration |
| pytest (full) | - | - | Yes | CI only |
| Coverage report | - | - | Yes | CI only, >85% required |

## Tool Versions

| Tool | Min Version | Purpose |
|------|-------------|---------|
| prek | 0.5.10 | Hook runner, reads pre-commit's configuration format |
| git | 2.54 | Runs the push guard from its configuration |
| ruff | 0.4 | Linting and formatting |
| ty | 1.5 | Type checking |
| pytest | 8.0 | Testing |
| gitleaks | 8.18 | Secret detection |

## Configuration Files

| File | Tool | Purpose |
|------|------|---------|
| `.editorconfig` | Editors | Formatting baseline |
| `.pre-commit-config.yaml` | prek | Hook definitions |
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
