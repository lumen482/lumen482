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
