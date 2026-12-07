# sysguard

Read-only Linux health and security checks. No writes, no shell calls, no third-party runtime dependencies.

## Checks

| Check | Source | Warns when |
|---|---|---|
| `memory` | `/proc/meminfo` | available memory below 20% (critical below 10%) |
| `load` | `/proc/loadavg` + CPU count | 1m load per CPU at/above 2 (critical at 4) |
| `disk` | `shutil.disk_usage` | filesystem at/above 85% (critical at 95%) |
| `ssh.*` | `/etc/ssh/sshd_config` | `PermitRootLogin yes`, `PasswordAuthentication yes`, `X11Forwarding yes` |

## Usage

```sh
python3 -m sysguard                       # text output, fails on warning
python3 -m sysguard --format json         # machine-readable output
python3 -m sysguard --fail-on critical    # only fail on critical findings
python3 -m sysguard --disk-path /home     # check another mount point
```

## Development

Tests are written before implementation (RED → GREEN → REFACTOR):

```sh
python3 -m pytest -q
```

The CLI accepts an injected reader, so no test touches the real host:

```python
from sysguard.cli import run
run(["--format", "json"], reader=my_fake_reader)
```
