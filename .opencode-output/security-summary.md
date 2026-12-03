# Security Review Summary

**Date:** 2026-12-03
**Scope:** Full repository review of `creditlint` (Rust CLI + npm wrapper + GitHub Actions workflows)

## Result

No new validated medium+ vulnerabilities found.

## Review Coverage

- Rust source (`src/`): CLI command handlers, config loader, git interaction, policy engine, reporter, GitHub ruleset exporter
- NPM wrapper (`packages/creditlint/bin/creditlint.js`): native binary resolution and `spawnSync` execution
- Shell scripts (`scripts/`): npm bootstrap/publish, release smoke tests
- GitHub Actions workflows (`.github/workflows/`): CI, release, opencode automation

## Candidate Findings Investigated and Ruled Out

1. **`--range` argument injection into `git log`**: The range value is passed as a discrete argv element via `Command::new("git").args([...])` with no shell layer. `git log` exposes no file-writing or code-executing options. The range is a CLI argument controlled by the operator, not external untrusted input. No end-to-end attack path exists.

2. **ReDoS via config-supplied regex patterns**: The Rust `regex` crate provides linear-time matching guarantees. Patterns are validated at config load time and fail closed on invalid syntax.

3. **YAML resource exhaustion via `.creditlint.yml`**: `serde_yaml` 0.9.x (backed by `unsafe-libyaml`) enforces recursion depth limits. The config is repo-local, requiring commit access. Residual impact is limited to CI DoS, which does not meet the medium+ severity bar.

4. **Path traversal in config/hook discovery**: Config discovery and repo-root resolution are bounded by `.git` directory presence. Hook path resolution delegates to `git rev-parse --git-path`. All write targets resolve to repo-local paths.

5. **TOCTOU on hook installation**: Exploitation requires pre-existing local write access to `.git/hooks/` and precise timing. The install operation unconditionally overwrites the target with legitimate hook content.

6. **`CREDITLINT_BIN` environment override in npm wrapper**: Intentional escape hatch. An attacker who can set environment variables already has code execution capability.

7. **GitHub Actions workflow injection**: All `run:` step interpolations in `release.yml` use hardcoded matrix values. No step interpolates PR-controlled or event-controlled data into shell commands.

## Verified Safety Properties

- Zero `unsafe` code blocks in the Rust source
- Zero `unwrap()`/`expect()` calls in production code paths (all are in `#[cfg(test)]` modules)
- No network, SQL, authentication, webhook, or templating code
- Fail-closed behavior on invalid config, invalid regex, and git metadata collection failures
- All `Command::new("git")` invocations use argument arrays without shell interpolation
- File writes are limited to repo-local config and hook paths
