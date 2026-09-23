# Command-Line Reference

> This page documents the supported command-line entry points for the **Topaz Offline Download Server** toolchain: the Creator, generated Downloader, SHA-256 Verifier, Server Repeater, platform launchers, and certificate cleanup helpers.

For first-time setup, see **[Installation & Quick Start](Installation-and-Quick-Start)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The normal workflow intentionally uses a small public command surface.

Most users should rely on:

```text
Creator
↓
generated platform launcher
```

or run the generated Downloader / Verifier directly when needed.

---

# 2. Directory Context

The current layout is:

```text
<ProjectRoot>/
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
└── TopazServer/
    └── Config/
        ├── Topaz_Offline_Download_Creator_Downloader.py
        ├── Topaz_Offline_Download_Creator_SHA256_Verifier.py
        ├── Topaz_Offline_Download_Creator_Server_Repeater.py
        └── generated platform launchers
```

This means:

```text
Creator
=
run from <ProjectRoot>
```

while:

```text
Downloader / Verifier / Repeater / launcher
=
run from <ProjectRoot>/TopazServer/Config
```

See **[Directory Structure](Directory-Structure)**.

---

# 3. Python Requirement

The current project requires:

```text
Python 3.10 or newer
```

The generated launchers check for a compatible Python interpreter before starting the workflow.

---

# 4. Common Python Commands

## Windows

Preferred:

```powershell
py -3
```

or:

```powershell
python
```

## Linux

```bash
python3
```

or, where appropriate:

```bash
python
```

## macOS

```bash
python3
```

Use the command that resolves to Python 3.10 or newer.

---

# 5. Check Python Version

## Windows

```powershell
py -3 --version
```

or:

```powershell
python --version
```

## Linux / macOS

```bash
python3 --version
```

---

# 6. Windows and Parentheses

The Creator filename contains parentheses:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

Quote it in PowerShell.

Correct:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Do not rely on running the `.py` filename directly as a PowerShell command.

---

# 7. Creator — Normal Invocation

The normal Creator invocation takes no arguments.

## Windows

```powershell
cd C:\TopazProject
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Alternative:

```powershell
python ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

## Linux

```bash
cd /path/to/topaz-project
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

## macOS

```bash
cd /path/to/topaz-project
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Normal Creator operation:

- validates current frozen inventory;
- loads/migrates existing state;
- collects installation selection;
- processes approved recovery state;
- generates/reconciles the current package.

---

# 8. Creator — Help

Supported help forms:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py" --help
```

or:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py" -h
```

Linux/macOS:

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py" --help
```

The Creator help also summarizes the generated program roles and project exit codes.

---

# 9. Creator — Self-Test

Developer/release validation mode:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py" --self-test
```

Linux/macOS:

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py" --self-test
```

`--self-test` runs the consolidated regression/self-test harness.

It is intended for development/release validation rather than ordinary installation.

See **[Testing & Self-Test](Testing-and-Self-Test)**.

---

# 10. Creator — Unsupported Arguments

The Creator rejects unsupported command-line arguments.

Example behavior:

```text
ERROR: Unknown command-line argument: <argument>
Use --help for supported options.
```

The process exits with the project's fatal-error code.

Older profile/variant CLI options are intentionally obsolete.

Application/version selection is now handled interactively through the current installation-selection system.

---

# 11. Generated Tool Directory

After Creator generation:

```text
cd <ProjectRoot>/TopazServer/Config
```

Examples follow.

## Windows

```powershell
cd C:\TopazProject\TopazServer\Config
```

## Linux / macOS

```bash
cd /path/to/topaz-project/TopazServer/Config
```

---

# 12. Downloader — Normal Invocation

Portable generated filename:

```text
Topaz_Offline_Download_Creator_Downloader.py
```

## Windows

```powershell
py -3 ".\Topaz_Offline_Download_Creator_Downloader.py"
```

## Linux / macOS

```bash
python3 "Topaz_Offline_Download_Creator_Downloader.py"
```

No arguments runs the Downloader as a standalone program.

---

# 13. Downloader — Help

```powershell
py -3 ".\Topaz_Offline_Download_Creator_Downloader.py" --help
```

or:

```powershell
py -3 ".\Topaz_Offline_Download_Creator_Downloader.py" -h
```

Linux/macOS:

```bash
python3 "Topaz_Offline_Download_Creator_Downloader.py" --help
```

---

# 14. Downloader — Validate Only

Supported public validation mode:

```text
--validate-only
```

Example:

```powershell
py -3 ".\Topaz_Offline_Download_Creator_Downloader.py" --validate-only
```

This validates the generated inventory/metadata required by the Downloader without performing the normal download workflow.

It is useful for configuration preflight.

---

# 15. Downloader — Launcher Mode

The Downloader supports:

```text
--launcher-mode
```

This mode is used by the generated platform launcher.

Its main presentation difference is that the launcher owns the surrounding workflow/final status presentation.

Normal users generally do not need to invoke it manually.

---

# 16. Downloader — Repair Only

The Downloader supports the internal repair mode:

```text
--repair-only
```

This processes only paths in the current SHA-256 repair request.

The generated launcher uses it as part of the automatic:

```text
Verifier failure
      ↓
repair list
      ↓
Downloader repair
      ↓
Verifier rerun
```

workflow.

For normal operation, prefer the generated launcher rather than manually orchestrating this mode.

---

# 17. Downloader — Repair Network Check

Internal launcher preflight:

```text
--repair-network-check
```

This reports whether the current machine can attempt repair downloads.

It checks local capability such as:

- active network adapter;
- usable download backend.

It does not need to perform a full repair download merely to answer the preflight question.

---

# 18. Downloader Internal Mode Combinations

The Downloader parser permits launcher-oriented use such as:

```text
--launcher-mode
```

and:

```text
--launcher-mode --repair-only
```

`--validate-only` and `--repair-network-check` are separate modes.

Unsupported combinations are rejected.

---

# 19. Downloader Offline Behavior

Normal Downloader invocation can still inspect existing files when upstream downloads are unavailable.

Conceptually:

```text
network unavailable
      ↓
skip acquisition
      ↓
check existing repository state
```

Offline operation does not convert missing files into successful downloads.

---

# 20. SHA-256 Verifier — Normal Invocation

Portable generated filename:

```text
Topaz_Offline_Download_Creator_SHA256_Verifier.py
```

## Windows

```powershell
py -3 ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

## Linux / macOS

```bash
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

No arguments performs normal repository verification.

---

# 21. Verifier — Help

```powershell
py -3 ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py" --help
```

or:

```powershell
py -3 ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py" -h
```

Linux/macOS:

```bash
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py" --help
```

---

# 22. Verifier — Validate Only

Supported mode:

```text
--validate-only
```

Example:

```powershell
py -3 ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py" --validate-only
```

This validates the applicable:

- frozen manifest set;
- supplemental inventory;
- Discovered Inventory;
- Discovered Assets;
- Server Assets;

without performing the normal Mirror-file scan.

The generated launcher uses this as an integrity/configuration preflight.

---

# 23. Verifier Unsupported Arguments

The Verifier accepts only:

```text
No arguments
-h
--help
--validate-only
```

Unsupported arguments are rejected with exit code:

```text
2
```

An invalid manual Verifier invocation also removes stale repair-request state so an old repair file is not mistaken for output from the failed invocation.

---

# 24. Server Repeater — Direct Invocation

Portable generated filename:

```text
Topaz_Offline_Download_Creator_Server_Repeater.py
```

Direct invocation uses no arguments.

## Windows

```powershell
py -3 ".\Topaz_Offline_Download_Creator_Server_Repeater.py"
```

## Linux / macOS

```bash
python3 "Topaz_Offline_Download_Creator_Server_Repeater.py"
```

This starts the local HTTP/HTTPS replay server directly.

For normal use, the generated platform launcher is preferred because it coordinates certificate and hosts/network setup first.

---

# 25. Repeater Internal Launcher Modes

The Repeater also accepts internal launcher modes:

```text
--certificate-preflight
--install-certificate-elevated
--launcher-prestart-display
--launcher-prepared-start
--launcher-prepared
```

These modes are implementation interfaces used by the generated launchers.

They are documented here for reference, not as the recommended manual startup workflow.

---

# 26. `--certificate-preflight`

Internal function:

```text
prepare / validate certificate state
```

This occurs before network/hosts setup.

It can:

- validate the Root CA;
- rotate/renew certificate state when required;
- determine whether trust installation is current;
- prepare the launcher for the next stage.

---

# 27. `--install-certificate-elevated`

Unix-only internal privileged mode.

It performs the approved pending certificate installation after the normal launcher has already:

```text
run unprivileged
      ↓
asked for consent
      ↓
established pending state
      ↓
requested elevation
```

Invoking this mode without the required root privileges or matching pending state is rejected.

---

# 28. `--launcher-prestart-display`

Internal Unix launcher mode used to display the pre-start Repeater dialogue without elevating the server process.

It belongs to the launcher privilege-separation workflow.

---

# 29. `--launcher-prepared-start`

Internal Unix launcher mode used after launcher approval/preparation to start the Repeater in the expected prepared state.

The generated launcher manages when this mode is appropriate.

---

# 30. `--launcher-prepared`

Internal prepared-start mode used by the generated launcher after certificate/network preparation.

Normal users should not need to reproduce the surrounding launcher state manually.

---

# 31. Repeater Internal Modes Are Mutually Exclusive

The current Repeater rejects combining more than one internal launcher mode at once.

Conceptually:

```text
one internal startup mode
```

not:

```text
--certificate-preflight --launcher-prepared
```

Unknown Repeater options also fail with exit code `2`.

---

# 32. Generated Platform Launchers

Current generated launchers live under:

```text
TopazServer/Config/
```

and follow the release-version pattern:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

The launcher takes no normal command-line arguments.

---

# 33. Windows Launcher

From:

```text
<ProjectRoot>/TopazServer/Config/
```

run:

```powershell
.\Topaz_Offline_Download_Creator_7.0.3.bat
```

Do **not** run a `.bat` file with Python.

The Windows shell executes it.

---

# 34. Linux Launcher

From `TopazServer/Config/`:

```bash
./Topaz_Offline_Download_Creator_7.0.3.sh
```

or:

```bash
bash "Topaz_Offline_Download_Creator_7.0.3.sh"
```

Start it as the normal user.

Do not start the launcher with:

```bash
sudo
```

The launcher requests elevation only for the narrow system operations that require it.

---

# 35. macOS Launcher

From `TopazServer/Config/`:

```bash
./Topaz_Offline_Download_Creator_7.0.3.command
```

or:

```bash
bash "Topaz_Offline_Download_Creator_7.0.3.command"
```

Like Linux, normal startup should begin unprivileged.

Administrator authorization is requested only when required for system-level trust/network setup.

---

# 36. What the Launcher Coordinates

The generated launcher is the preferred normal entry point because it coordinates the matched generated tools.

Conceptually:

```text
verify generated program integrity
        ↓
Verifier metadata preflight
        ↓
Downloader
        ↓
SHA-256 repair handling if required
        ↓
Verifier
        ↓
ask whether to start Repeater
        ↓
certificate preflight
        ↓
network / hosts setup
        ↓
Repeater startup
```

The exact dialogue differs slightly by platform.

---

# 37. Generated Program Integrity Check

Before using the generated tools, the launcher verifies the expected generated program identities.

This helps prevent:

```text
current launcher
+
tampered/older Downloader
```

or equivalent mixed generated-program state from being used silently.

A generated-program integrity failure is fatal rather than ignored.

---

# 38. Certificate Removal Helpers

Current certificate cleanup helpers are generated beneath:

```text
TopazServer/Certs/
```

Platform-specific forms include:

```text
Topaz_Offline_Download_Creator_Remove_Cert.bat
Topaz_Offline_Download_Creator_Remove_Cert.sh
Topaz_Offline_Download_Creator_Remove_Cert.command
```

Normal manual cleanup uses the helper with no arguments.

---

# 39. Certificate Removal — Windows

From the appropriate generated location:

```powershell
.\Topaz_Offline_Download_Creator_Remove_Cert.bat
```

Use the current generated helper because it can include authenticated current/historical managed certificate identities.

---

# 40. Certificate Removal — Linux

```bash
bash "Topaz_Offline_Download_Creator_Remove_Cert.sh"
```

The helper can request `sudo` only when the trust-store mutation requires it.

---

# 41. Certificate Removal — macOS

```bash
bash "Topaz_Offline_Download_Creator_Remove_Cert.command"
```

The helper uses the current managed certificate identity set rather than deleting unrelated trust-store entries by name alone.

---

# 42. Certificate Removal Internal Options

Cleanup helpers can contain internal options such as:

```text
--managed-by-repeater
--elevated-child
```

These are state/privilege handoff modes used internally.

For normal manual certificate cleanup:

```text
run helper with no arguments
```

---

# 43. Client-CA Helpers

Public Root CA deployment helpers live beneath:

```text
TopazServer/Client-CA/
```

Typical current helpers:

```text
Install_Client_CA.bat
Remove_Client_CA.bat
Install_Client_CA.sh
Remove_Client_CA.sh
Install_Client_CA.command
Remove_Client_CA.command
```

These are shell/platform helpers, not Python programs.

Use the helper appropriate to the client platform.

---

# 44. `.py` vs. Shell Scripts

Use Python for:

```text
.py
```

files.

Use the operating-system shell for:

```text
.bat
.sh
.command
```

files.

Examples:

```powershell
py -3 ".\program.py"
```

```powershell
.\launcher.bat
```

```bash
python3 "program.py"
```

```bash
bash "launcher.sh"
```

Do not interchange these execution methods.

---

# 45. Quoting Paths

Quote paths containing:

- spaces;
- parentheses;
- shell-sensitive characters.

Windows example:

```powershell
py -3 "C:\My Topaz Project\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Linux/macOS example:

```bash
python3 "/home/user/My Topaz Project/Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

# 46. Project Exit Codes

The current command-line help defines these project result codes:

| Code | Meaning |
| ---: | --- |
| `0` | **SUCCESS** — operation completed successfully |
| `1` | **INCOMPLETE** — download, inventory, or integrity work remains incomplete |
| `2` | **FAILED** — fatal configuration, manifest, validation, program, or invocation error |
| `130` | **CANCELLED** — user cancellation, including Ctrl+C |

These codes allow launchers and scripts to distinguish incomplete work from fatal failure.

---

# 47. Exit Code 0 — SUCCESS

Example meaning:

```text
requested operation completed
```

This does not mean every project stage was necessarily run.

For example:

```text
Verifier --validate-only
```

can succeed without performing a full physical repository scan.

Interpret success in the context of the command that was run.

---

# 48. Exit Code 1 — INCOMPLETE

This indicates work remains unresolved.

Examples can include:

- missing downloads;
- integrity work still required;
- unresolved inventory state.

`1` is not the same as a fatal program/configuration error.

---

# 49. Exit Code 2 — FAILED

This indicates a fatal problem such as:

- invalid command-line invocation;
- manifest/configuration error;
- generated-program integrity failure;
- unsupported or unsafe state;
- startup validation failure.

The underlying diagnostic should be preserved.

---

# 50. Exit Code 130 — CANCELLED

`130` represents user cancellation, including Ctrl+C in supported paths.

It allows the launcher to distinguish:

```text
user intentionally cancelled
```

from:

```text
program failed
```

---

# 51. Ctrl+C

When interrupting the Creator, Downloader, or recovery workflow:

```text
Ctrl+C
```

is treated as user cancellation.

Some recovery finalization windows intentionally defer cancellation long enough to commit already-established integrity/provenance state safely before exiting.

---

# 52. Do Not Use Old Profile Flags

Older command-line profile/variant options are obsolete.

Do not use options such as historical target/capture profile switches copied from old notes.

Current application/version selection is interactive and persisted in:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Install_Selection.json
```

Use the Creator to change it.

---

# 53. Do Not Invent Flags

If an option is not listed by the current program's help or documented as an internal generated-launcher mode, do not assume it exists.

Unsupported options fail rather than being silently ignored.

This is useful because a mistyped integrity-related argument should not accidentally run a different operation.

---

# 54. Do Not Bypass the Launcher by Reproducing Internal Flags

Internal modes exist so generated launchers can coordinate:

- repair;
- certificate consent;
- elevation;
- prepared startup;
- validation.

Manually reproducing only one internal step can omit the state that normally precedes or follows it.

For ordinary operation:

```text
use the generated launcher
```

---

# 55. Normal Windows Workflow

## Generate/update package

```powershell
cd C:\TopazProject
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

## Enter generated tool directory

```powershell
cd ".\TopazServer\Config"
```

## Preferred normal workflow

```powershell
.\Topaz_Offline_Download_Creator_7.0.3.bat
```

## Standalone full Verifier

```powershell
py -3 ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

# 56. Normal Linux Workflow

## Generate/update package

```bash
cd /path/to/topaz-project
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

## Enter generated tool directory

```bash
cd "TopazServer/Config"
```

## Preferred normal workflow

```bash
bash "Topaz_Offline_Download_Creator_7.0.3.sh"
```

## Standalone full Verifier

```bash
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

Do not launch the normal workflow with `sudo`.

---

# 57. Normal macOS Workflow

## Generate/update package

```bash
cd /path/to/topaz-project
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

## Enter generated tool directory

```bash
cd "TopazServer/Config"
```

## Preferred normal workflow

```bash
bash "Topaz_Offline_Download_Creator_7.0.3.command"
```

## Standalone full Verifier

```bash
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

# 58. Quick Public Command Map

| Component | Normal | Help | Public validation |
| --- | --- | --- | --- |
| **Creator** | no arguments | `-h`, `--help` | `--self-test` is developer validation |
| **Downloader** | no arguments | `-h`, `--help` | `--validate-only` |
| **Verifier** | no arguments | `-h`, `--help` | `--validate-only` |
| **Repeater** | no arguments | use Creator help/reference | internal launcher modes only |
| **Platform launcher** | no arguments | — | coordinates generated workflow |
| **Certificate cleanup helper** | no arguments | — | internal helper state options only |

---

# 59. Which Command Should I Use?

## First installation or project upgrade

```text
Creator
      ↓
generated platform launcher
```

## Verify repository without changing files

```text
Verifier
```

## Build/repair repository manually

```text
Downloader
      ↓
Verifier
```

## Start server after manual preparation

```text
Repeater
```

For ordinary serving, prefer the generated platform launcher instead.

## Remove managed certificate trust

```text
current generated certificate removal helper
```

---

# 60. Command-Line Safety Principles

```text
Run the matched release set.
```

```text
Run the Creator from its parent project directory.
```

```text
Run generated tools from TopazServer/Config.
```

```text
Quote special-character paths.
```

```text
Use Python for .py files.
```

```text
Use the OS shell for .bat/.sh/.command files.
```

```text
Start Unix launchers unprivileged.
```

```text
Let the launcher request elevation only when required.
```

```text
Do not invent unsupported flags.
```

```text
Do not use internal launcher modes as a replacement for the complete workflow.
```

```text
Do not bypass failed integrity checks merely to obtain exit code 0.
```

---

# 61. Where to Go Next

The next page covers common operational failures and diagnosis:

**[15. Troubleshooting](Troubleshooting)**

Related pages:

- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Directory Structure](Directory-Structure)**
- **[Testing & Self-Test](Testing-and-Self-Test)**

---

## Previous Page

**[13. Directory Structure](Directory-Structure)**

## Next Page

**[15. Troubleshooting](Troubleshooting)**
