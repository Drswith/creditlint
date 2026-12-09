# Security Review Summary

No new validated medium+ vulnerabilities found.

## Scope reviewed

- Rust CLI source (`src/cli/mod.rs`, `src/config.rs`, `src/git.rs`, `src/github.rs`,
  `src/policy/mod.rs`, `src/reporter.rs`, `src/main.rs`, `src/lib.rs`)
- npm wrapper (`packages/creditlint/bin/creditlint.js`) and its tests
- Shell scripts (`scripts/bootstrap-npm-trust-packages.sh`,
  `scripts/publish-npm-packages.sh`, `scripts/smoke-release-binary.sh`,
  `scripts/smoke-release-binary.ps1`)
- GitHub Actions workflows (`.github/workflows/ci.yml`, `release.yml`,
  `opencode-*.yml`)
- Integration tests (`tests/check_cli.rs`)
- Dependency versions in `Cargo.lock`

## Attack surfaces examined and conclusions

- **Shell / command execution:** All `Command::new("git")` calls in `src/git.rs`
  pass arguments as a `&[&str]` array with no shell invocation, so the
  user-supplied `--range` value cannot inject shell metacharacters. The npm
  wrapper uses `spawnSync(path, argsArray, { stdio: "inherit" })` with no
  `shell: true`, so CLI arguments are passed through without shell parsing.
- **Raw SQL:** None present.
- **File access:** `init` writes a fixed default config to a path resolved from
  the repo root; `install-hook` writes a fixed hook script to the path returned
  by `git rev-parse --git-path hooks/commit-msg`; `check --message-file` reads a
  path supplied by the same user invoking the binary. No attacker-controlled
  path traversal with a distinct trust boundary was identified.
- **External callbacks / webhooks / network fetches:** None in the runtime code.
- **Auth / authorization flows:** None.
- **Templating:** None.
- **Secrets handling:** Workflows inject secrets via `env:` mapping rather than
  inline `${{ secrets.* }}` expansion inside `run:` blocks. Workflow permissions
  are declared least-privilege per job.
- **Regex / config parsing:** `.creditlint.yml` is parsed with `serde_yaml` and
  all patterns are validated via `Regex::new`. The `regex` crate is
  non-backtracking, so ReDoS is not a viable attack. Invalid config fails closed
  with exit code 2.
- **Script injection in workflows:** `run:` blocks only interpolate
  `${{ matrix.* }}` values (hardcoded in the workflow file) and
  `${{ github.ref }}` inside a `concurrency.group` string context. No
  `${{ github.event.*.body }}` / PR-controlled interpolation into a shell.

No end-to-end attack path meeting the medium+ severity bar could be defended
with evidence, so no `security-findings.json` was written.
