# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.7] - 2026-12-27

### Fixed

- The dependency audit checks every version in `uv.lock`, in the git hook and in the weekly
  security workflow. It skipped the versions locked only for a Python other than the one it
  ran on
- The C4 model loads no theme from `static.structurizr.com`, which no longer resolves, so it
  validates again
- Broken links in the README, the security policy and two ADRs
- The SBOM attached to a release lists the runtime dependencies. Until now it had no components
- The GitHub release notes include the changelog entry; until now they left it out. A release
  without an entry, or with an incomplete SBOM, stops before anything is published

### Changed

- The pre-commit hook validates the C4 model with Structurizr when it changes, and CI
  validates it on every run
- Development: check the dependencies in `uv.lock` for known vulnerabilities with `pip-audit` before
  each push
- Development: check links and tables in the Markdown files with `rumdl`
- Development: scan the whole history for secrets before each push and in CI. The CI scan looked at
  staged changes only, so it checked nothing
- Development: ruff 0.17.8, and the hooks run the version in `uv.lock`
- Development: CI runs the hooks of both stages instead of repeating their commands

## [0.3.6] - 2026-12-19

### Changed

- Development: check types with `ty` instead of `mypy`. Ruff's `ANN` rules and three optional ty
  rules keep most of what mypy's strict mode enforced
- Development: run the git hooks and the CI quality job with `prek` instead of `pre-commit`;
  the hook definitions are unchanged
- Development: the ruff hook runs v0.16.9, the version in `uv.lock`
- Development: track the push guard as `scripts/check-push-refs.sh`, run from git's
  configuration. It now checks every ref of a push and no longer stops the pre-push checks
  from running on pushes to GitHub

## [0.3.5] - 2026-12-06

### Fixed

- Refresh `uv.lock` for advisories behind every open code-scanning alert: `certifi`
  2026.11.20 (runtime), `filelock` 4.3.3 and `virtualenv` 21.16.0 (development)

### Changed

- CI: move every pinned action to its current release, still pinned by commit SHA:
  `actions/checkout` v7.0.1, `actions/setup-python` v7.1.0, `actions/upload-artifact` v7.0.2,
  `actions/download-artifact` v8.0.2, `astral-sh/setup-uv` v10.4.2, `codecov/codecov-action`
  v7.1.1, `github/codeql-action/upload-sarif` v4.39.5. All run on Node.js 24; the Node.js 20
  versions were deprecated on GitHub-hosted runners. Supersedes Dependabot's February
  pull requests, which targeted `main` and older releases

## [0.3.4] - 2026-09-26

### Fixed

- Type checking on Linux: the macOS check in `get_xdg_config_home` / `get_xdg_data_home` is now
  a helper, so mypy no longer narrows on the platform it runs on. The inline check needed a
  `type: ignore` on macOS that strict mypy rejected as unused on Linux, failing CI's type check
- CI: track `uv.lock` and install with `uv sync --locked`, so CI runs the tool versions that were
  tested locally. An unpinned ruff 0.16 had been failing the format check on Python examples in
  two Markdown files, so the test suite had not run on GitHub since February; those examples are
  reformatted
- Security Scanning: audit the locked dependency set instead of the runner's Python, which held
  the toolchain's own packages and py-juxlib itself (not on PyPI at the version being built, so
  `pip-audit --strict` could not pass)
- Security Scanning: the SBOM job builds the SBOM from the locked runtime requirements and audits
  that same file; it previously audited the runner's Python
- Security Scanning: pin `aquasecurity/trivy-action` to v0.36.0 (Trivy v0.70.0), whose release
  exists, and `ossf/scorecard-action` to v2.4.4, whose image is on ghcr.io — v2.4.0's gcr.io
  image is refused

### Security

- CI: `persist-credentials: false` on every `actions/checkout` (zizmor `artipacked`)
- Release workflow: disable `setup-uv` caching (zizmor `cache-poisoning`); reject any version that
  is not `[v]X.Y.Z[-suffix]` before it reaches a step output that later scripts expand; upgrade
  the SLSA generic generator to v2.1.0, kept referenced by tag as slsa-verifier requires
- Refresh the lockfile (37 packages)

## [0.3.3] - 2026-09-26

First release carrying the 0.3.2 security fix to PyPI.

### Fixed

- Release workflow: pin `pypa/gh-action-pypi-publish` to v1.14.2 (was an older `release/v1`
  commit). Current hatchling writes `Metadata-Version: 2.5`, which the older action's twine
  rejected, so the 0.3.2 upload failed and nothing was published

## [0.3.2] - 2026-09-26

Tagged but never published to PyPI; see 0.3.3.

### Security

- Require `cryptography>=46.0.5` (was `>=42.0`) so an install can no longer resolve a version
  affected by CVE-2026-26007 (GHSA-r6ph-v2qm-q3c2), a subgroup attack on SECT curves caused by
  missing subgroup validation

## [0.3.1] - 2026-02-13

### Added

- SECURITY.md vulnerability disclosure policy
- GitHub Actions workflows: test, security, build-release
- Dependabot configuration for automated dependency updates
- PyPI Trusted Publishing via GitHub Actions OIDC

### Changed

- Migrated GitHub repository to jux-tools organization

## [0.3.0] - 2026-02-12

### Added

- **juxlib.api** - HTTP client for Jux REST API v1.0.0
  - `JuxAPIClient` class with configurable base URL, timeout, and max retries
  - Bearer token authentication for remote servers
  - Localhost bypass (no auth for 127.0.0.1, ::1, localhost)
  - `publish_report()` method for POSTing signed JUnit XML
  - Exponential backoff retry (1s, 2s, 4s) on server errors (500, 502, 503, 504)
  - Connection pooling with `requests.Session` management
  - Context manager support for automatic resource cleanup
  - Pydantic models: `TestRun` (query response), `PublishResponse` (submit response)
  - Enhanced error messages with server response details
  - 22 unit tests, 98% coverage

- **End-to-end integration tests** for sign → store → publish workflow (6 tests)
  - RSA and ECDSA signing pipelines
  - Offline queue → dequeue → publish workflow
  - Signature verification after storage round-trip
  - Hash deduplication across signing operations
  - Storage statistics validation after pipeline operations

### Fixed

- Version mismatch between `__init__.py` and `pyproject.toml`

### Technical Details

- **Sprint**: 3
- **Story Points**: 8 (Story 3.1) + 4 technical tasks
- **New Tests**: 28 (22 unit + 6 integration)
- **Total Tests**: 275
- **Test Coverage**: 89%

## [0.2.1] - 2026-01-19

### Changed

- **BREAKING**: Remove backward compatibility `test_run` property from `PublishResponse`
  - Removed `TestRunRef` class
  - All client code should use `response.test_run_id` directly instead of `response.test_run.id`
  - This is acceptable during 0.x alpha phase

## [0.2.0] - 2026-01-18

### Added

- **juxlib.config** - Configuration management with multi-source loading
  - `ConfigSchema` with type definitions, defaults, and validation rules
  - `StorageMode` enum (LOCAL, API, BOTH, CACHE)
  - `ConfigurationManager` with get/set/validate methods
  - Multi-source precedence: explicit > CLI > env vars > file > defaults
  - Environment variable support (JUX_* prefix)
  - INI file parsing with XDG-compliant locations
  - TOML support via pyproject.toml [tool.jux] section
  - Type coercion (bool, int, enum, path expansion)
  - Source tracking for debugging
  - Dependency validation between settings
  - 51 tests, 90% coverage

- **juxlib.storage** - Local filesystem storage with offline queue support
  - `ReportStorage` class with full CRUD operations
  - Platform-appropriate paths (macOS ~/Library, Linux XDG)
  - Atomic writes using temp-then-rename pattern
  - Offline queue: `queue_report()`, `list_queued_reports()`, `dequeue_report()`
  - Storage statistics: count, size, oldest report
  - Deduplication via canonical hash identifiers
  - 55 tests, 86% coverage

- **Integration tests** for config + storage modules (16 tests)

- **New error types** in juxlib.errors:
  - `StorageWriteError` for storage write failures
  - `QueuedReportNotFoundError` for missing queued reports

### Technical Details

- **Sprint**: 2
- **Story Points**: 19
- **Unit Tests**: 122 new (247 total)
- **Integration Tests**: 16 new
- **Test Coverage**: 86-90%

## [0.1.0] - 2026-01-18

### Added

- Initial project structure with Diátaxis documentation framework
- Foundation ADRs (0001, 0002, 0003, 0004)
- Sprint planning (Sprint 1, 2, 3)

- **juxlib.errors** - User-friendly error handling framework
  - `ErrorCode` enum with categorized error codes (1xx-6xx)
  - `JuxError` base exception with message, code, suggestions, details
  - Specialized exceptions: `FileError`, `KeyError`, `XMLError`, `ConfigError`, `APIError`
  - Rich terminal formatting with `format_error()` and `print_error()`
  - 38 tests, 88% coverage

- **juxlib.metadata** - Environment and Git/CI metadata detection
  - `EnvironmentMetadata` dataclass with serialization (to_dict, to_json, from_dict, from_json)
  - Git detection: commit, branch, status (clean/dirty), remote URL with credential sanitization
  - CI provider detection: GitHub Actions, GitLab CI, Jenkins, CircleCI, Travis, Azure Pipelines
  - Project name detection: git remote > pyproject.toml > env var > directory fallback
  - Generic `tool_versions` dict for consumer-specific version tracking
  - 37 tests, 86% coverage

- **juxlib.signing** - XML digital signature creation and verification
  - `load_xml()` from file path, string, or bytes
  - `canonicalize_xml()` using C14N algorithm (exclusive and with-comments options)
  - `compute_canonical_hash()` with configurable algorithm (sha256, sha512, etc.)
  - `load_private_key()` and `load_certificate()` from various sources
  - `sign_xml()` with automatic RSA/ECDSA algorithm detection
  - `verify_signature()`, `verify_signature_strict()`, `verify_with_certificate()`
  - Support for RSA-SHA256 and ECDSA-SHA256 algorithms
  - Test fixtures with certificate generation script
  - 47 tests, 87% coverage

### Technical Details

- **Sprint**: 1
- **Story Points**: 21
- **Unit Tests**: 122 total
- **Test Coverage**: 87%

[Unreleased]: https://github.com/jux-tools/py-juxlib/compare/v0.3.5...HEAD
[0.3.5]: https://github.com/jux-tools/py-juxlib/compare/v0.3.4...v0.3.5
[0.3.0]: https://github.com/jux-tools/py-juxlib/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/jux-tools/py-juxlib/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/jux-tools/py-juxlib/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/jux-tools/py-juxlib/releases/tag/v0.1.0
