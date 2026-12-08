# Hi, I'm lumen482

I build open-source tools for **Linux reliability, practical security, and developer workflows**.
Everything I ship is read-only by default, dependency-light, and covered by tests written first.

## Projects

- [**lumen482/sysguard**](https://github.com/lumen482/sysguard) — my own project: read-only Linux health and security checks with JSON output and CI-friendly exit codes.
- [**lumen482/better-oss**](https://github.com/lumen482/better-oss) — fork of [mobeloper/better-oss](https://github.com/mobeloper/better-oss), skills and guardrail hooks for reliable open-source contributions.
- [**lumen482/pip-audit**](https://github.com/lumen482/pip-audit) — fork of [pypa/pip-audit](https://github.com/pypa/pip-audit), dependency vulnerability auditing for Python.

Both forks keep `main` as an exact mirror of upstream (`0de30ec` in [better-oss](https://github.com/mobeloper/better-oss/commit/0de30ec54eff5e2441d087d3bca721301d311464) and `864264b` in [pip-audit](https://github.com/pypa/pip-audit/commit/864264baeb9a9e30115a0f2838fe4769cf5a0840)). Work happens on branches and is proposed as pull requests upstream — forks and upstreams are never confused.

## Contributing upstream

Fork PRs from a new account start with workflows in `action_required` until a maintainer approves them. I read that as an approval gate, not a code failure, and I keep patches small and test-driven so approval is cheap.

## How I work

- **Tests first:** RED → GREEN → REFACTOR for every behavior change. The failing test is run and shown before implementation.
- **Reproducible issues:** evidence, expected behavior, acceptance criteria, and links to the exact code.
- **Careful operations:** read-only checks first; bounded resource use; no host changes without a reason.
- **Honest verification:** report the exact commands that ran, including failures and their causes.

## Try sysguard

```sh
git clone https://github.com/lumen482/sysguard.git
cd sysguard
python3 -m pytest -q
python3 -m sysguard --format json --fail-on none
```

`-m sysguard --format json --fail-on none` prints a versioned report: each finding
carries `check`, `severity`, `message`, and check-specific `detail` (for example
`cpu_source` for load, `source` for sshd, and `load`/`active`/`sub` for failed
systemd units). `--fail-on` accepts `none`, `warning`, or `critical`; exit code `1`
means a finding met the threshold, so sysguard is safe in CI. See the
[check documentation](https://github.com/lumen482/sysguard#checks), the
[JSON contract](https://github.com/lumen482/sysguard/blob/main/docs/json-schema.md), and the
[open roadmap](https://github.com/lumen482/sysguard/issues).

## Recent work

- [sysguard issue #14](https://github.com/lumen482/sysguard/issues/14) — closed by [commit 0983c5c](https://github.com/lumen482/sysguard/commit/0983c5ca40a8c26d6b7b533d502d127b7a6ec78e): failed-unit findings now carry LOAD/ACTIVE/SUB.
- [sysguard issue #19](https://github.com/lumen482/sysguard/issues/19) — closed by [commit 8190d11](https://github.com/lumen482/sysguard/commit/8190d11a7db4b454cdf73d9727e3d40235023576): keyboard-interactive auth (and its deprecated alias) is now flagged.
- [sysguard issue #16](https://github.com/lumen482/sysguard/issues/16) — closed by [commit e0a866e](https://github.com/lumen482/sysguard/commit/e0a866e2fabe1d0f20a557fabbadba25ba3d8bbe): an unreadable sshd_config now yields `ssh`/`unknown` instead of an all-clear.
- [mobeloper/better-oss PR #74](https://github.com/mobeloper/better-oss/pull/74) — fixture tests for every pr-monitor state and a read-only `gh` allowlist guard (from [fork commit 109b3fc](https://github.com/lumen482/better-oss/commit/109b3fc)).
- [escoffier-labs/brigadestack PR #3456](https://github.com/escoffier-labs/brigadestack/pull/3456) — reject negative `--limit` for session report lists (from [fork commit c5f372b](https://github.com/lumen482/brigadestack/commit/c5f372b0e173e761b5da3e7c925713ec83206301)).
- [sysguard issue #1](https://github.com/lumen482/sysguard/issues/1) — reject malformed meminfo values instead of emitting false critical alerts.
- [sysguard issue #2](https://github.com/lumen482/sysguard/issues/2) — account for cgroup CPU quotas when scoring load.
- [sysguard issue #3](https://github.com/lumen482/sysguard/issues/3) — optional read-only failed-systemd-unit check.
- [sysguard issue #4](https://github.com/lumen482/sysguard/issues/4) — tab-separated directives and `Match` scoping in sshd_config linting.
- [sysguard issue #5](https://github.com/lumen482/sysguard/issues/5) — bounded, symlink-safe reads for injected config paths.
- [sysguard issue #6](https://github.com/lumen482/sysguard/issues/6) — versioned JSON contract and a quiet CI mode.
- [sysguard issue #7](https://github.com/lumen482/sysguard/issues/7) — check selection and custom CLI thresholds.
- [sysguard issue #8](https://github.com/lumen482/sysguard/issues/8) — Python 3.10–3.14 CI matrix with a coverage floor.
- [pypa/pip-audit PR #1166](https://github.com/pypa/pip-audit/pull/1166) — escape pipes and newlines in Markdown table cells (closed by the maintainers as spam; not merged).
- [pypa/pip-audit PR #1167](https://github.com/pypa/pip-audit/pull/1167) — deterministic JSON alias order (also closed as spam by the maintainers; not merged).
- [mobeloper/better-oss PR #72](https://github.com/mobeloper/better-oss/pull/72) — document the skill eval harness.
- [mobeloper/better-oss PR #73](https://github.com/mobeloper/better-oss/pull/73) — lint workflows with actionlint.

## Good first issues

Outside contributors are welcome in [sysguard](https://github.com/lumen482/sysguard/issues): [#18](https://github.com/lumen482/sysguard/issues/18) (expose 5m/15m load averages), [#20](https://github.com/lumen482/sysguard/issues/20) (oversized configs must fail closed) and [#21](https://github.com/lumen482/sysguard/issues/21) (flag `PermitEmptyPasswords yes`). They are labelled `good first issue` and `help wanted`; every one has a reproduction, acceptance criteria and source links. Contributions with tests written first are preferred.

Interested in collaborating on Linux tooling, Python, reliability, or contributor experience?
Open an issue in [sysguard](https://github.com/lumen482/sysguard/issues) or send a pull request upstream.
