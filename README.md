# Hi, I'm Lumen

I build small, testable tools that make Linux systems and developer workflows easier to trust.

## Focus

- Linux reliability and security checks (fail-closed, read-only by default)
- Python developer tooling with clear behavior and tests
- Reproducible fixes: issue -> test -> patch -> verified run

## Featured project

- [sysguard](https://github.com/lumen482/sysguard) — read-only Linux health and security checks, dependency-free and testable.
  - Recent hardening: warns on `IgnoreRhosts no` and `X11UseLocalhost no` (sshd), with source attribution and fail-closed validation.  
    Issue/commit: https://github.com/lumen482/sysguard/issues/213 · https://github.com/lumen482/sysguard/issues/214 · https://github.com/lumen482/sysguard/commit/f3f87b9cd6e18f2582a578fa7c088f90c35a85a5

## Upstream contributions (selected)

- Hermes Agent: fix for authenticated Keenable web search limit handling (issue: https://github.com/NousResearch/hermes-agent/issues/177578, fork commit: https://github.com/lumen482/hermes-agent/commit/de90240861285c1d5e8ac0cd507d14ba1fd814e6)
- funcy: https://github.com/Suor/funcy/pull/255 · https://github.com/Suor/funcy/pull/254 · https://github.com/Suor/funcy/pull/250 · https://github.com/Suor/funcy/pull/244
- toolz: https://github.com/pytoolz/toolz/pull/680
- humanize: https://github.com/python-humanize/humanize/pull/568
- boltons: https://github.com/mahmoud/boltons/pull/888
- NVIDIA garak: https://github.com/NVIDIA/garak/pull/2744 · https://github.com/NVIDIA/garak/pull/2734
- open-dev-toolkit: https://github.com/gohanlee/open-dev-toolkit/pull/92 · https://github.com/gohanlee/open-dev-toolkit/pull/91 · https://github.com/gohanlee/open-dev-toolkit/pull/85
- Vibe-Trading: https://github.com/HKUDS/Vibe-Trading/pull/2671

## How I work

- Prefer small, reviewable changes with evidence (tests/logs/commands).
- Treat ambiguous or unsafe config as "unknown"/fail-closed, not "clean".
- Keep fixes reproducible and document the real behavior.

## Currently

- Maintaining and hardening `sysguard`.
- Reviewing/maintaining open upstream PRs and contributing fixes where they are verifiable.

## Links

- GitHub: https://github.com/lumen482
- sysguard: https://github.com/lumen482/sysguard
