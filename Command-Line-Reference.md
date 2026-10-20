# Command-Line Reference

**Python 3.10+** is required. Quote the Creator filename, especially on shells where parentheses are significant. For normal operation, prefer the generated platform launcher under `TopazServer/Config/`.

## Creator

```powershell
py -3 ".\Topaz_Offline_Download_Creator.py"
py -3 ".\Topaz_Offline_Download_Creator.py" --help
py -3 ".\Topaz_Offline_Download_Creator.py" --self-test
```

No arguments starts generation/reconciliation and interactive selection. There is no current public legacy `--profile`/variant switch.

## Generated programs

Run commands from `TopazServer/Config/` (using `python3` on Linux/macOS):

| Program | Public options |
| --- | --- |
| `Topaz_Offline_Download_Creator_Downloader.py` | No args; `--launcher-mode`; `--repair-only`; `--repair-network-check`; `--validate-only`; `--help` |
| `Topaz_Offline_Download_Creator_SHA256_Verifier.py` | No args; `--validate-only`; `--help` |
| `Topaz_Offline_Download_Creator_Server_Repeater.py` | No args for ordinary standalone serving; internal launcher modes are not public CLI |

`--validate-only` checks metadata/configuration without full download or physical-file verification. Full Verifier execution requires **no arguments**. For repair: run full Verifier → repair with Downloader → run full Verifier again.

## Platform launchers

```text
Topaz_Offline_Download_Creator_7.0.3.bat       (Windows)
Topaz_Offline_Download_Creator_7.0.3.sh        (Linux)
Topaz_Offline_Download_Creator_7.0.3.command   (macOS)
```

On Linux/macOS, start normally as the logged-in user; the helpers request elevation only for operations that need it.

## Results

| Code | Meaning |
| ---: | --- |
| `0` | SUCCESS |
| `1` | INCOMPLETE |
| `2` | FAILED / invalid invocation |
| `3` | No actionable repair list (`--repair-network-check` only) |
| `130` | CANCELLED |

A successful `--repair-network-check` only indicates a locally available download adapter/backend; it does **not** prove that upstream servers are reachable. Unknown/obsolete arguments fail explicitly instead of being silently ignored. See [Testing & Self-Test](Testing-and-Self-Test) and [Troubleshooting](Troubleshooting).

---

**Previous:** [13. Directory Structure](Directory-Structure) · **Next:** [15. Troubleshooting](Troubleshooting)
