# Security Review Summary

**Date:** 2026-12-16
**Scope:** Full repository review of `creditlint` (Rust CLI + npm wrapper + GitHub Actions)

## Result

No new validated medium+ vulnerabilities found.

## Review Coverage

### Attack surfaces examined

- **Command execution (Rust):** `src/git.rs` uses `Command::new("git").args(...)` with argv arrays, not a shell. The user-supplied `--range` value is passed as a single argv element to `git log`; no shell injection is possible. Git log flag injection (e.g. `--output`) does not yield attacker-controlled file content.
- **File access (Rust):** `src/cli/mod.rs` and `src/config.rs` write/read files with hardcoded filenames (`.creditlint.yml`, `hooks/commit-msg`). No path traversal in `discover_config` or `find_repo_root` (filename is constant, walk-up is bounded by `.git`).
- **Config/regex handling:** YAML parsed via `serde_yaml` (no code execution). Regex patterns compiled with Rust's `regex` crate (linear-time engine, not vulnerable to ReDoS). Invalid config/regex fails closed (`ConfigError::Validation` / `ConfigError::Parse`).
- **npm wrapper (`packages/creditlint/bin/creditlint.js`):** Uses `spawnSync(path, argvArray)` — no shell. Binary resolution order is env override → platform optional package → local fallbacks. The cargo fallback paths (`<consumer>/target/release/creditlint`) could only be reached if the platform optional package is absent AND a binary exists at that path; exploiting this requires write access to the consumer's project directory, which already grants code execution, so it is not a meaningful privilege escalation.
- **Shell scripts (`scripts/*.sh`):** Use `set -euo pipefail`; no untrusted input interpolated into commands. `--registry` is only set via CLI flag.
- **GitHub Actions workflows:** Permissions are least-privilege per job (`contents: read` default, `id-token: write` only where needed for OIDC trusted publishing). No `github.event.*` or PR-authored data is interpolated into `run:` blocks. `persist-credentials: false` is used on checkouts. Matrix values are hardcoded in workflow YAML.
- **Secrets handling:** Secrets referenced only via `${{ secrets.* }}`. `NODE_AUTH_TOKEN` intentionally empty for npm trusted publishing. No secrets written to logs or output files.
- **Unsafe code:** No `unsafe` Rust blocks. No `eval`/`Function`/`exec` in JavaScript.

### Candidates considered but not reported (no real attack path)

1. **`--range` argument passed to `git log`:** Single argv element, no shell. Git log has no flag that yields code execution or arbitrary-file read with attacker-controlled content.
2. **npm wrapper cargo fallback paths:** Requires missing platform optional package AND a planted `target/release/creditlint` in the consumer project. An attacker who can plant that binary already has code execution via npm scripts; no privilege escalation.
3. **TOCTOU in `install-hook` read-then-write:** Requires local access to swap the hook file between read and write; not a remote attack path.
4. **Regex in config:** Rust `regex` crate is linear-time; ReDoS not applicable.

## Conclusion

The codebase is well-structured with fail-closed behavior, safe process spawning, hardcoded file paths, and least-privilege CI permissions. No validated medium, high, or critical vulnerabilities with a real end-to-end attack path were identified.
