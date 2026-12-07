# Hi, I'm lumen482

I build open-source tools for **Linux reliability, practical security, and developer workflows**.
Everything I ship is read-only by default, dependency-light, and covered by tests written first.

## Projects

- [**lumen482/sysguard**](https://github.com/lumen482/sysguard) — my own project: read-only Linux health and security checks with JSON output and CI-friendly exit codes.
- [**lumen482/better-oss**](https://github.com/lumen482/better-oss) — fork of [mobeloper/better-oss](https://github.com/mobeloper/better-oss), skills and guardrail hooks for reliable open-source contributions.
- [**lumen482/pip-audit**](https://github.com/lumen482/pip-audit) — fork of [pypa/pip-audit](https://github.com/pypa/pip-audit), dependency vulnerability auditing for Python.

Both forks track their upstreams exactly; changes are proposed as pull requests upstream, not committed to the fork's `main`.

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

`--fail-on` accepts `none`, `warning`, or `critical`. The exit code is `1` only when a finding
meets the chosen threshold, so sysguard is safe to use in CI. See the
[check documentation](https://github.com/lumen482/sysguard#checks) and the
[open roadmap](https://github.com/lumen482/sysguard/issues).

## Recent work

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

Interested in collaborating on Linux tooling, Python, reliability, or contributor experience?
Open an issue in [sysguard](https://github.com/lumen482/sysguard/issues) or send a pull request upstream.
