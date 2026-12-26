# Hi, I'm lumen482

I build open-source tools for **Linux reliability, practical security, and developer workflows**.
Everything I ship is read-only by default, dependency-light, and covered by tests written first.

## What I maintain

- [**sysguard**](https://github.com/lumen482/sysguard) is my own project: read-only Linux health and security checks, with JSON/SARIF output, CI-friendly exit codes and an active contributor backlog. It is where most of my work goes.

I also send fixes to the projects I use, and I keep working forks under this account:

| Upstream | Merged | Open |
| :--- | ---: | ---: |
| [ridgehop](https://github.com/Joaquincuevas/ridgehop) | 4 | 0 |
| [ml-failure-lab](https://github.com/sricharanreddycheruku/ml-failure-lab) | 4 | 0 |
| [osel](https://github.com/orridian/osel) | 4 | [1](https://github.com/orridian/osel/pull/67) |
| [better-oss](https://github.com/mobeloper/better-oss) | 5 | 0 |
| [open-dev-toolkit](https://github.com/gohanlee/open-dev-toolkit) | 3 | [5](https://github.com/gohanlee/open-dev-toolkit/pulls?q=is%3Apr+author%3Alumen482) |
| [shamy-jadwal](https://github.com/omarelshamy25x/shamy-jadwal) | 2 | [1](https://github.com/omarelshamy25x/shamy-jadwal/pull/22) |
| [stackrangers](https://github.com/mmeneze/stackrangers) | 2 | 0 |
| [funcy](https://github.com/Suor/funcy) | - | [4](https://github.com/Suor/funcy/pulls?q=is%3Apr+author%3Alumen482) |
| [garak](https://github.com/NVIDIA/garak) | - | [3](https://github.com/NVIDIA/garak/pulls?q=is%3Apr+author%3Alumen482) |

Plus merged fixes in [pydash](https://github.com/dgilland/pydash), [hermes-rubric](https://github.com/hermes-labs-ai/hermes-rubric), [brigadestack](https://github.com/escoffier-labs/brigadestack), and open PRs in [toolz](https://github.com/pytoolz/toolz), [humanize](https://github.com/python-humanize/humanize) and [boltons](https://github.com/mahmoud/boltons).

Counts come from `gh search prs --author lumen482` on 2026-12-22. A fork is a working copy only: branches go to the fork, pull requests go to the upstream, and a fork's `main` is never evidence that something landed.

## This round

- Four maintainer requests handled: [osel #67](https://github.com/orridian/osel/pull/67) (moved my changelog line to `[Unreleased]` after a release swallowed it), [open-dev-toolkit #85](https://github.com/gohanlee/open-dev-toolkit/pull/85) (README rebased, both rows kept), [#91](https://github.com/gohanlee/open-dev-toolkit/pull/91) (a copyable `url=...` example, verified against a real HTTP server, since `curl <url>` is a shell redirect), [#92](https://github.com/gohanlee/open-dev-toolkit/pull/92) (installed PowerShell 7.7.1 locally, measured that the native pipeline adds a newline: 3 lines / 15 chars instead of 2 / 14, and documented the maintainer's alternative).
- [HKUDS/Vibe-Trading #2671](https://github.com/HKUDS/Vibe-Trading/pull/2671), a **new** project from [trending](https://github.com/trending), for [#2631](https://github.com/HKUDS/Vibe-Trading/issues/2631): the CI env-var gate is an AST visitor that only knew `os.environ`, so `from os import environ` (used in `agent/cli/main.py`) passed it untouched. The visitor now tracks those names and aliases; the gate now fails on the two real reads it used to miss. TDD 4 red -> 28 green.
- [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA), also on trending: I reproduced [#172](https://github.com/NVIDIA/NOCA/issues/172) (a scalar `stop` reaching Anthropic) and wrote a tested Go fix, then read CONTRIBUTING.md, which says the project is not accepting contributions. I deleted the branch and posted the measurements on the issue instead ([comment](https://github.com/NVIDIA/NOCA/issues/172#issuecomment-8006757938)).
- [pytoolz/toolz #680](https://github.com/pytoolz/toolz/pull/680) re-verified on current `master` (up to date, 200 passed) after reopening the clone.
- [sysguard #199](https://github.com/lumen482/sysguard/pull/199) ([#198](https://github.com/lumen482/sysguard/issues/198)): `Match Group` is valid for sshd but was rejected as unsupported, so a valid host failed under `--fail-on unknown`. Merged as [f847ebe](https://github.com/lumen482/sysguard/commit/f847ebe1a58f76b44896aa1a970c7225be7f910e).
- [sysguard #202](https://github.com/lumen482/sysguard/pull/202) ([#201](https://github.com/lumen482/sysguard/issues/201)): `Match Address` accepted empty/`!` list elements and host-bits-set CIDRs that OpenSSH rejects, so a block sshd never applied was audited as effective (fail-open). Measured against OpenSSH_10.2p1; merged as [74a440f](https://github.com/lumen482/sysguard/commit/74a440f3487129955a4e99cc00ba46c7d82e0869).
- [sysguard #204](https://github.com/lumen482/sysguard/pull/204) ([#203](https://github.com/lumen482/sysguard/issues/203)): `Match LocalPort` rejected signed ports (`+22`, `-0`) that sshd accepts, hiding findings inside a valid block. Merged as [b008b6f](https://github.com/lumen482/sysguard/commit/b008b6fd5945d8a4c4ac6ef0bd5eab4eb2e8e46e); suite 776 passed.
- [sysguard #206](https://github.com/lumen482/sysguard/pull/206) ([#205](https://github.com/lumen482/sysguard/issues/205)): `Match LocalAddress` was not validated (Address was), so invalid LocalAddress args were audited as effective (fail-open). Validated with the same address predicate; merged as [4eec0d7](https://github.com/lumen482/sysguard/commit/4eec0d7fbf0a211d2b095358bf4e6699e5241ed8); suite 790 passed.
- [sysguard #208](https://github.com/lumen482/sysguard/pull/208) ([#207](https://github.com/lumen482/sysguard/issues/207)): quoted-empty Match criterion arg (`""`) is rejected by sshd but was accepted, so the block was audited as effective (fail-open). Merged as [2f1fba5](https://github.com/lumen482/sysguard/commit/2f1fba5f10c7c27bd47d89e6f23ccdd89f1a00d3); suite 792 passed.
- [sysguard #210](https://github.com/lumen482/sysguard/pull/210) ([#209](https://github.com/lumen482/sysguard/issues/209)): quoted `Match Address`/`LocalAddress` args bypassed CIDR validation (quotes hid host-bits/bad elements), so an invalid quoted block was audited as effective (fail-open). Merged as [7f47e31](https://github.com/lumen482/sysguard/commit/7f47e316b3645f4a0b33e45d7d8e4f4e4cf7a1f1); suite 811 passed.
- [sysguard #212](https://github.com/lumen482/sysguard/pull/212) ([#211](https://github.com/lumen482/sysguard/issues/211)): warn on `HostbasedAuthentication yes` and `PermitTunnel` (disabled by default, silently ignored before). Merged as [680fd4a](https://github.com/lumen482/sysguard/commit/680fd4ad7be9f2a0c0f54f2f8a2b7e6c4d3e2f10); suite 821 passed.

## How I work

- **Tests first:** RED -> GREEN -> REFACTOR for every behaviour change; the failing test is shown before the fix.
- **Measured, not assumed:** before writing an issue or a fix I run the real thing (the reference `sshd`, the actual suite, both competing PR heads) and I say so when a measurement contradicts my own earlier claim.
- **Honest verification:** the exact commands that ran are reported, including their failures.

## Try sysguard

```sh
git clone https://github.com/lumen482/sysguard.git
cd sysguard
python3 -m pytest -q
python3 -m sysguard --format json --fail-on none
```

`--fail-on` accepts `none`, `unknown`, `warning` or `critical`; exit code `1` means a finding met the threshold, so it is safe in CI. See the [checks](https://github.com/lumen482/sysguard#checks), the [JSON contract](https://github.com/lumen482/sysguard/blob/main/docs/json-schema.md) and the [open issues](https://github.com/lumen482/sysguard/issues).

## Contributing

Outside contributors are welcome in [sysguard](https://github.com/lumen482/sysguard/issues): start with [`good first issue`](https://github.com/lumen482/sysguard/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) or [`help wanted`](https://github.com/lumen482/sysguard/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22). Each one has a reproduction, acceptance criteria and links to the code, and tests written first are preferred.

Fork PRs start with their workflows in `action_required` until a maintainer approves them; when a PR of mine goes `dirty` I rebase onto current upstream and force-push with `--force-with-lease`.

For collaboration on Linux tooling, Python, reliability or contributor experience, open an issue in [sysguard](https://github.com/lumen482/sysguard/issues) or send a pull request upstream.

<details>
<summary>Earlier work (the long entry-by-entry log I used to keep in full)</summary>

Every campaign used to have its own paragraph here, which made this file 107 KB. It is now in the commit history of this repository, one commit per campaign. The short version:

- **sysguard** grew to 700+ tests with a characterisation approach: every sshd rule (match criteria, value domains, address prefixes, keyword domains) is pinned against the reference `sshd`, and every premise I got wrong was corrected in public rather than quietly.
- **Upstream**, I merged mesh planning and cache pruning in ridgehop, landed a GeoJSON loader, got fixes merged in pydash, osel, ml-failure-lab, open-dev-toolkit, shamy-jadwal, stackrangers, better-oss, hermes-rubric and brigadestack, and worked the same has-no-test-yet angle in garak, funcy, toolz, humanize and boltons.
- **When two PRs competed** I closed mine with the comparison when the other was better (garak #2729), and when my own fix was proven wrong by a measurement I corrected it in a follow-up (sysguard #177 for #173).

</details>
