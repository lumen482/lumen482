# Hi, I'm lumen482

I build open-source tools for **Linux reliability, practical security, and developer workflows**.
Everything I ship is read-only by default, dependency-light, and covered by tests written first.

## Projects

- [**lumen482/sysguard**](https://github.com/lumen482/sysguard) — my own project: read-only Linux health and security checks with JSON output, CI-friendly exit codes, and an active contributor backlog.
- [**lumen482/better-oss**](https://github.com/lumen482/better-oss) — fork of [mobeloper/better-oss](https://github.com/mobeloper/better-oss), skills and guardrail hooks for reliable open-source contributions.
- [**lumen482/shamy-jadwal**](https://github.com/lumen482/shamy-jadwal) — fork of [omarelshamy25x/shamy-jadwal](https://github.com/omarelshamy25x/shamy-jadwal), pure-Python tables that line up with Arabic text.
- [**lumen482/brigadestack**](https://github.com/lumen482/brigadestack) — fork of [escoffier-labs/brigadestack](https://github.com/escoffier-labs/brigadestack), shared memory for coding agents.
- [**lumen482/pip-audit**](https://github.com/lumen482/pip-audit) — fork of [pypa/pip-audit](https://github.com/pypa/pip-audit), dependency vulnerability auditing for Python.
- [**lumen482/osel**](https://github.com/lumen482/osel) — fork of [orridian/osel](https://github.com/orridian/osel), local-first reproducible evaluation runs.
- [**lumen482/hermes-rubric**](https://github.com/lumen482/hermes-rubric) — fork of [hermes-labs-ai/hermes-rubric](https://github.com/hermes-labs-ai/hermes-rubric), offline evidence-first assessment reports.

Forks are working copies only: branches are pushed to the fork and pull requests are opened against the upstream repository. A fork's `main` is never used as evidence that work landed upstream — the upstream PR and its state are the source of truth.

## Contributing upstream

Fork PRs from a new account start with workflows in `action_required` until a maintainer approves them. I read that as an approval gate, not a code failure, and I keep patches small and test-driven so approval is cheap. When a CI check genuinely fails, I read the job log, fix the root cause, and say plainly what was wrong.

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
systemd units). `--fail-on` accepts `none`, `unknown`, `warning`, or `critical`; exit code `1`
means a finding met the threshold, so sysguard is safe in CI. See the
[check documentation](https://github.com/lumen482/sysguard#checks), the
[JSON contract](https://github.com/lumen482/sysguard/blob/main/docs/json-schema.md), and the
[open roadmap](https://github.com/lumen482/sysguard/issues).

## Recent work

- [orridian/osel #63](https://github.com/orridian/osel/pull/63) — contribution to a project I had contributed to before ([fork commit d000423](https://github.com/lumen482/osel/commit/d0004234fc90a038e31067a85557a4bfc6b9cfba), PR opened against the [upstream issue #26](https://github.com/orridian/osel/issues/26) after [claiming it](https://github.com/orridian/osel/issues/26#issuecomment-7598662289)): `run list --json` with exact JSON shape, docs and CHANGELOG. TDD RED → GREEN; locally 171 tests passed, `ruff` and `mypy` clean; upstream CI still running at [48635026634](https://github.com/orridian/osel/actions/runs/48635026634).
- [hermes-labs-ai/hermes-rubric #88](https://github.com/hermes-labs-ai/hermes-rubric/pull/88) — first contribution to this project ([fork commit a1a0009](https://github.com/lumen482/hermes-rubric/commit/a1a00090bdf66279348d00cc30be3a5def22c3b8), opened against [upstream issue #87](https://github.com/hermes-labs-ai/hermes-rubric/issues/87) after [claiming it](https://github.com/hermes-labs-ai/hermes-rubric/issues/87#issuecomment-7598662631)): stored `hedge_dims` is validated before Markdown rendering, so a string can no longer mark an unrelated dimension as hedged by substring; CLI returns 2 without writing output. Confirmed the regression first, then TDD RED → GREEN: 241 passed, 10 skipped, both adversarial tests pass, build succeeds. Aimed at the upstream repo — the fork holds only the branch.
- [sysguard #51](https://github.com/lumen482/sysguard/pull/51) — fixed [#48](https://github.com/lumen482/sysguard/issues/48): non-finite or out-of-range CLI thresholds are rejected before any host access, so a typo can no longer turn a failing host into a green CI job. TDD RED (31 failures) → GREEN (214 tests, 93.82% coverage), [CI green](https://github.com/lumen482/sysguard/actions/runs/48633419653); merged as [f266d51](https://github.com/lumen482/sysguard/commit/f266d515e1d1d9ee34e47c5150bc09d706dad29c). Roadmap refresh: [8de6a6f](https://github.com/lumen482/sysguard/commit/8de6a6f).
- [sysguard #47](https://github.com/lumen482/sysguard/pull/47) — reviewed, approved and squash-merged [Beehtrix](https://github.com/Beehtrix)'s fix for [#34](https://github.com/lumen482/sysguard/issues/34): SSH config provenance now travels out of band, so text can never forge `detail.source` (merged as [9d90855](https://github.com/lumen482/sysguard/commit/9d908553b1723845c31a5bb8321e252efa61d7c0)). 180 tests, 93.70% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48474138151).
- [sysguard #46](https://github.com/lumen482/sysguard/pull/46) — reviewed, approved the fork workflow (pinned actions, read-only permissions) and squash-merged [M.Jwalith](https://github.com/jwalith4418-Mj)'s fix for [#45](https://github.com/lumen482/sysguard/issues/45): `--help` now derives `--only` choices from the check registry (merged as [5996d4b](https://github.com/lumen482/sysguard/commit/5996d4ba9055d87ea192676e314f6b2b66ebc663)). I verified the test fails on a deliberately regressed help string; 165 tests, [CI green](https://github.com/lumen482/sysguard/actions/runs/48467741933).
- New contributor entry points with executed reproducers: [#49](https://github.com/lumen482/sysguard/issues/49) (`--only ,,,` runs zero checks), [#50](https://github.com/lumen482/sysguard/issues/50) (unbounded Include glob expansion) and the still-open [#15](https://github.com/lumen482/sysguard/issues/15).
- [sysguard #44](https://github.com/lumen482/sysguard/pull/44) — reviewed, approved and squash-merged [Beehtrix](https://github.com/Beehtrix)'s fail-closed fix for [#37](https://github.com/lumen482/sysguard/issues/37) (merged as [89629f0](https://github.com/lumen482/sysguard/commit/89629f02df2feff4e044fff0c4bebda5f8a1dd75)): an argument-less sshd directive is now `ssh`/`unknown` with `reason="no-argument"` instead of an all-clear. 157 tests, 93.62% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48464378878).
- [sysguard #43](https://github.com/lumen482/sysguard/pull/43) — reviewed, approved and squash-merged the `--fail-on unknown` feature for [#40](https://github.com/lumen482/sysguard/issues/40) (merged as [1c5d3f1](https://github.com/lumen482/sysguard/commit/1c5d3f1b691f49a2ff8ddf0925d71bc6b23a65e2)): CI now fails when a check could not be audited. 152 tests, 93.42% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48461919294).
- [sysguard #42](https://github.com/lumen482/sysguard/pull/42) — reviewed, approved and squash-merged [Beehtrix](https://github.com/Beehtrix)'s fix for [#39](https://github.com/lumen482/sysguard/issues/39) (merged as [c6260a4](https://github.com/lumen482/sysguard/commit/c6260a404a84610531de616176b123bcb69d51e5)): a zero/negative filesystem total now yields `unknown` with the raw byte totals, never an all-clear. 146 tests, 93.42% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48460762862).
- [sysguard #41](https://github.com/lumen482/sysguard/pull/41) — fixed [#38](https://github.com/lumen482/sysguard/issues/38): non-finite or negative disk percentages now produce `unknown` instead of an `ok` verdict and invalid JSON. TDD RED (5 failures) → GREEN; 139 tests, 92.52% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48459848616). Merged as [4b324ff](https://github.com/lumen482/sysguard/commit/4b324ff01acd36714881bd0ebd7435d2708efb36); contributor entry points refreshed in [cf8764a](https://github.com/lumen482/sysguard/commit/cf8764a).
- [sysguard #35](https://github.com/lumen482/sysguard/pull/35) — reviewed, approved and squash-merged [Shiroe-95](https://github.com/Shiroe-95)'s fix for [#32](https://github.com/lumen482/sysguard/issues/32): an `Include` with no pattern now reports `ssh`/`unknown`. I approved the `action_required` fork run once its pinned, read-only workflow was checked; [CI green](https://github.com/lumen482/sysguard/actions/runs/48147458133), merged as [94fcb09](https://github.com/lumen482/sysguard/commit/94fcb094064735726e106a478f7136da0d2c6c2d).
- [sysguard #36](https://github.com/lumen482/sysguard/pull/36) — reviewed and approved [Slayerp1](https://github.com/Slayerp1)'s opt-in world-writable directory check for [#15](https://github.com/lumen482/sysguard/issues/15): 138 tests, 93.15% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48243243930). It needs a rebase after #35 landed; I left exact conflict-resolution steps on the PR.
- [mobeloper/better-oss #73](https://github.com/mobeloper/better-oss/pull/73) — the `Workflow lint` failure was a pre-existing `SC2155` in `release.yml`; fixed in [fork commit b99e2ab](https://github.com/lumen482/better-oss/commit/b99e2ab) and confirmed green in [CI](https://github.com/mobeloper/better-oss/actions/runs/48458984285).
- [mobeloper/better-oss #76](https://github.com/mobeloper/better-oss/pull/76) — added a read-only `doctor` command from [fork commit 274dec9](https://github.com/lumen482/better-oss/commit/274dec9) (issue [#8](https://github.com/mobeloper/better-oss/issues/8)); 21 CLI tests green and all CI checks passing.
- [orridian/osel #56](https://github.com/orridian/osel/pull/56) — first contribution to this project: LF/CRLF/BOM dataset-identity regression tests from [fork commit 8a19a63](https://github.com/lumen482/osel/commit/8a19a63) (issue [#46](https://github.com/orridian/osel/issues/46)); 169 tests green locally, fork workflow awaiting maintainer approval.
- [sysguard #22](https://github.com/lumen482/sysguard/pull/22), [#23](https://github.com/lumen482/sysguard/pull/23), [#24](https://github.com/lumen482/sysguard/pull/24) and [#25](https://github.com/lumen482/sysguard/pull/25) — reviewed outside contributions, approved their fork CI runs and squash-merged them: oversized configs fail closed, `Include` expands multiple patterns with cycle/depth guards, load findings carry 5m/15m trends, and `PermitEmptyPasswords yes` is flagged. Each merge commit is on [main](https://github.com/lumen482/sysguard/commits/main).
- [sysguard #33](https://github.com/lumen482/sysguard/issues/33) — fixed by [commit dea0cfa](https://github.com/lumen482/sysguard/commit/dea0cfa): the main-config `unknown` now carries `detail.reason`; 125 tests and [CI green](https://github.com/lumen482/sysguard/actions/runs/48141829425).
- [sysguard #17](https://github.com/lumen482/sysguard/issues/17) — fixed by [commit 9a66911](https://github.com/lumen482/sysguard/commit/9a669118971b9c72c89be8d09f429bffcbc13698): symlinked intermediate directories in the main config path or an `Include` glob are rejected; 119 tests, 92.04% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48140798891).
- [sysguard #26](https://github.com/lumen482/sysguard/issues/26) — fixed by [commit 8c29439](https://github.com/lumen482/sysguard/commit/8c29439f06dbbe2bee1bcc9d395370f4d2b7c8be): unreadable Include drop-ins now produce `ssh`/`unknown` with a reason instead of a clean verdict; 116 tests, 91.79% coverage, [CI green](https://github.com/lumen482/sysguard/actions/runs/48138182405).
- [sysguard #28](https://github.com/lumen482/sysguard/issues/28) — closed by [PR #31](https://github.com/lumen482/sysguard/pull/31) ([bcd8814](https://github.com/lumen482/sysguard/commit/bcd8814caebb211d46f4f6f53887673644d5b734)): config comments can no longer forge `detail.source`; 111 tests, [CI green](https://github.com/lumen482/sysguard/actions/runs/48136546154).
- [sysguard #29](https://github.com/lumen482/sysguard/issues/29) — closed by [PR #30](https://github.com/lumen482/sysguard/pull/30) (merged as [76a4454](https://github.com/lumen482/sysguard/commit/76a44543c0b7b5112a8f742ec801c8c334098ec0)): failed units with no description are no longer dropped; 101 tests and [CI](https://github.com/lumen482/sysguard/actions/runs/48129737948) green.
- [sysguard #27](https://github.com/lumen482/sysguard/issues/27) — fixed by [commit 514cfd1](https://github.com/lumen482/sysguard/commit/514cfd19a62c3d165d5e57d180f2f8ed27ca3649): negative and non-finite load averages now produce `unknown` instead of invalid JSON. [CI run](https://github.com/lumen482/sysguard/actions/runs/48128102754) green; 97 tests, 91% coverage.
- [mobeloper/better-oss #75](https://github.com/mobeloper/better-oss/pull/75) — Go search-strategy example from [fork commit 4e0ff67](https://github.com/lumen482/better-oss/commit/4e0ff67); docs-only, all four queries executed locally.
- [omarelshamy25x/shamy-jadwal #7](https://github.com/omarelshamy25x/shamy-jadwal/pull/7) — line breaks and tabs in cells no longer break table alignment, from [fork commit 6f137c0](https://github.com/lumen482/shamy-jadwal/commit/6f137c0).
- [sysguard #14](https://github.com/lumen482/sysguard/issues/14) — closed by [commit 0983c5c](https://github.com/lumen482/sysguard/commit/0983c5ca40a8c26d6b7b533d502d127b7a6ec78e): failed-unit findings now carry LOAD/ACTIVE/SUB.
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

## Good first issues

Outside contributors are welcome in [sysguard](https://github.com/lumen482/sysguard/issues): [#49](https://github.com/lumen482/sysguard/issues/49) (`--only ,,,` silently runs zero checks — smallest entry point), [#50](https://github.com/lumen482/sysguard/issues/50) (unbounded `Include` glob expansion — design-sized), and [#15](https://github.com/lumen482/sysguard/issues/15) (world-writable directory check, with open PR [#36](https://github.com/lumen482/sysguard/pull/36) that needs a rebase). They are labelled `help wanted` and, where the scope is small, `good first issue`; every one has a reproduction, acceptance criteria and source links. Contributions with tests written first are preferred.

Interested in collaborating on Linux tooling, Python, reliability, or contributor experience?
Open an issue in [sysguard](https://github.com/lumen482/sysguard/issues) or send a pull request upstream.
