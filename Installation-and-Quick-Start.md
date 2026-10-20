# Installation & Quick Start

Use the **Creator and generated programs from the same 7.0.3 Build 263 release**. Python **3.10 or newer** is required; allow sufficient disk space and upstream network access during initial preparation.

## 1. Generate the project

Place `Topaz_Offline_Download_Creator.py` in the parent directory, outside `TopazServer/`:

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator.py
└── TopazServer/       (generated)
```

Run on Windows:

```powershell
py -3 ".\Topaz_Offline_Download_Creator.py"
```

Or on Linux/macOS:

```bash
python3 'Topaz_Offline_Download_Creator.py'
```

## 2. Select only what you need

The interactive selection chooses current/legacy versions. **Raw Models (132)** and core dynamic-recovery state are mandatory. **RAW Algorithm Models (1,004)** are separate and **optional, initially off**. Current Video 1.6.1/1.7.1, legacy Gigapixel 5.5.2/8.4.4, and legacy Video AI 3.1.8/7.1.5 are version alternatives.

The sealed v4 profile is saved at `TopazServer/Config/Topaz_Offline_Download_Creator_Install_Selection.json`. Changing the selection requires rerunning the Creator.

## 3. Download and verify

Use the generated platform launcher in `TopazServer/Config/`:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

Let downloading/repair and the **full Verifier** finish before directing Topaz hostnames to the local server. Otherwise the Downloader may detect that a source host resolves back to the Repeater and refuse the transfer.

## 4. Configure local HTTPS and start serving

Install the generated **public Root CA** into the appropriate trust store when required, then map supported Topaz hostnames to the local Repeater. The Root CA is the trust anchor—not the rotating server `cert.pem`. A separate LAN client requires its own trust setup and hostname resolution.

Start the Repeater via the launcher and test one supported application feature. A successful connection requires correct hostname resolution, TLS/HTTP handling, explicit route ownership, and the expected local bytes.

## 5. Handle failures and preserve a known-good copy

If an approved request is recorded in `Topaz_Offline_Download_Creator_Error.txt`, return to the controlled recovery workflow, then run the full Verifier again. Do not manually turn an unresolved request into a success entry.

**Backup point:** Downloader complete → Verifier PASS → Repeater/application test PASS → no unresolved recovery work. Back up the matching Creator **and complete `TopazServer/` tree**.

For detailed issues, see [Troubleshooting](Troubleshooting); for certificate setup, see [Certificates & Local HTTPS](Certificates-and-Local-HTTPS).

---

**Previous:** [1. Home](Home) · **Next:** [3. Architecture / How It Works](Architecture-and-How-It-Works)
