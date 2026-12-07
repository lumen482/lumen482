# Hi, I'm lumen482

I build open-source tools for **Linux reliability, practical security, and developer workflows**.
Everything here is read-only by default, dependency-light, and covered by tests written first.

## Projects

- [**sysguard**](sysguard/) — read-only health and security checks for Linux hosts, with JSON output and CI-friendly exit codes.
- [**lumen482/better-oss**](https://github.com/lumen482/better-oss) — fork of [mobeloper/better-oss](https://github.com/mobeloper/better-oss), skills and guardrail hooks for reliable open-source contributions.
- [**lumen482/pip-audit**](https://github.com/lumen482/pip-audit) — fork of [pypa/pip-audit](https://github.com/pypa/pip-audit), dependency vulnerability auditing for Python.

## How I work

- **Tests first:** RED → GREEN → REFACTOR for every behavior change.
- **Reproducible issues:** evidence, expected behavior, acceptance criteria, and links to real code.
- **Careful operations:** read-only checks first; bounded resource use; no host changes without a reason.
- **Honest verification:** report the exact commands that ran and their results.

## Try sysguard

```sh
git clone https://github.com/lumen482/lumen482.git
cd lumen482
python3 -m pytest -q
python3 -m sysguard --format json --fail-on none
```

`--fail-on` accepts `none`, `warning`, or `critical`. Exit code is `1` only when a finding
meets the chosen threshold, so it is safe to use in CI.

Interested in collaborating on Linux tooling, Python, reliability, and contributor experience?
Open an issue or send a pull request — see [the issue list](https://github.com/lumen482/lumen482/issues).
