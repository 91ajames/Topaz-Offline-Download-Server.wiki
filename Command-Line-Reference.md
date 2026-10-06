# Command-Line Reference

> Public commands and exit semantics for the Creator and generated runtime tools.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

Python **3.10 or newer** is required.

# 2. Running Python

Windows normally uses:

```powershell
py -3 "script.py"
```

with `python` as launcher fallback. Linux/macOS launchers prefer `python3`, then `python` when appropriate.

Quote Creator filenames because parentheses are shell-significant in some environments.

# 3. Creator

```text
python Topaz_Offline_Download_Creator-7.0.3(263).py
python Topaz_Offline_Download_Creator-7.0.3(263).py --help
python Topaz_Offline_Download_Creator-7.0.3(263).py --self-test
```

Normal no-argument execution generates/reconciles the package. Unsupported/obsolete profile options fail explicitly.

# 4. Downloader

```text
python Topaz_Offline_Download_Creator_Downloader.py [--launcher-mode] [--repair-only] | --repair-network-check | --validate-only
```

- no args — standalone normal download workflow;
- `--validate-only` — validate configuration/manifests without transfer;
- `--launcher-mode` — coordinated launcher behavior;
- `--repair-only` — consume applicable SHA repair state;
- `--repair-network-check` — repair preflight/network check.

# 5. Verifier

```text
python Topaz_Offline_Download_Creator_SHA256_Verifier.py
python Topaz_Offline_Download_Creator_SHA256_Verifier.py --validate-only
```

No arguments performs the full repository verification. `--validate-only` checks metadata/configuration without the Mirror scan.

# 6. Repeater

Normal users start the Repeater through the generated launcher or by running the generated script with no arguments.

The Repeater also contains internal launcher/certificate coordination modes. These are implementation interfaces, not the normal public workflow; do not build manual operating procedures around them.

# 7. Generated Launchers

Use the platform launcher in `TopazServer/Config/` for the normal end-to-end workflow:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

# 8. Linux/macOS Privilege Rule

Do not start the normal Unix launcher with `sudo` or as root. It begins as the normal user and requests elevated rights only for the narrow system operations that require them.

# 9. Installation Selection

Selection is primarily interactive Creator state rather than a public command-line profile flag. Current v3 state is saved under `TopazServer/Config/` and shared by Downloader/Verifier.

# 10. Validation Workflow

Useful metadata-only preflight:

```text
Downloader --validate-only
Verifier --validate-only
```

A successful validate-only run does **not** replace the full Verifier file scan.

# 11. Repair Workflow

Typical repair chain:

```text
full Verifier
→ schema-3 SHA repair file produced
→ Downloader --repair-only / launcher repair path
→ full Verifier again
```

# 12. Self-Test

```text
Creator --self-test
```

runs the consolidated development/regression harness. It is not required for every normal user installation and does not replace platform/application testing.

# 13. Exit Codes

```text
0    SUCCESS
1    INCOMPLETE
2    FAILED
130  CANCELLED
```

`INCOMPLETE` means work remains; `FAILED` is a fatal configuration/validation/program condition; `CANCELLED` distinguishes user interruption.

# 14. Unsupported Arguments

Unknown arguments return failure rather than being ignored. Old profile/variant flags are deliberately obsolete because persisted selection-v3 replaced that earlier interface.

# 15. Common Commands

Windows Creator self-test:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(263).py" --self-test
```

Unix full Verifier:

```bash
python3 "TopazServer/Config/Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

Unix Repeater direct start:

```bash
python3 "TopazServer/Config/Topaz_Offline_Download_Creator_Server_Repeater.py"
```

# 16. Related Pages

See **[Installation & Quick Start](Installation-and-Quick-Start)** for the normal sequence and **[Troubleshooting](Troubleshooting)** for command/exit failures.

## Previous Page

**[13. Directory Structure](Directory-Structure)**

## Next Page

**[15. Troubleshooting](Troubleshooting)**
