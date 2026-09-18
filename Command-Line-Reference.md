# Command-Line Reference

> This page documents the normal command-line usage for the **Topaz Offline Download Server** toolchain: the Creator, Downloader, SHA-256 Verifier, HTTPS Server / Repeater, generated platform launchers, and common diagnostic commands.

The project is primarily designed around running the generated programs directly rather than requiring a large command-line option set.

---

# 1. Current Release Baseline

This page documents the command-line behavior used by the current project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

Primary generated programs:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

Example Creator source filename:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

---

# 2. Command-Line Philosophy

The normal workflow is intentionally simple.

For most users:

```text
Run Creator
      ↓
Run Downloader
      ↓
Run Verifier
      ↓
Run Repeater / platform launcher
```

The current project does not require users to construct long argument lists for ordinary operation.

---

# 3. Python Command Names by Platform

The Python executable can differ by platform.

## Windows

Common commands:

```powershell
py
```

or:

```powershell
python
```

## Linux

Common command:

```bash
python3
```

## macOS

Common command:

```bash
python3
```

Use whichever command actually resolves to the intended Python installation.

---

# 4. Checking Python

## Windows

```powershell
py --version
```

or:

```powershell
python --version
```

## Linux

```bash
python3 --version
```

## macOS

```bash
python3 --version
```

If the command is not found, Python must be installed or its launcher/path repaired before the project can run.

---

# 5. Windows PowerShell and Parentheses

The Creator filename contains parentheses around the build number:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

PowerShell can interpret parentheses as syntax.

Therefore, quote the path and invoke it through Python:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Do not rely on:

```powershell
.\Topaz_Offline_Download_Creator-7.0.3(262).py
```

---

# 6. Windows: Change to the Project Directory

Example:

```powershell
cd C:\TopazServer
```

If the path contains spaces:

```powershell
cd "C:\My Topaz Server"
```

---

# 7. Linux: Change to the Project Directory

Example:

```bash
cd /home/user/TopazServer
```

---

# 8. macOS: Change to the Project Directory

Example:

```bash
cd /Users/user/TopazServer
```

---

# 9. Run the Creator — Windows

From the project root:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Alternative:

```powershell
python ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

The Creator generates or updates the current package.

---

# 10. Run the Creator — Linux

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

# 11. Run the Creator — macOS

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

# 12. Creator Normal Invocation

Normal operation does not require a positional argument.

Conceptually:

```text
python Creator.py
```

The Creator determines the current project state from:

- its embedded inventory;
- existing generated state;
- recovery/error state;
- preserved manifests;
- current platform.

---

# 13. Creator and `--help`

Do not assume every project build implements a conventional:

```text
--help
```

interface.

The normal public workflow is based on direct execution.

If a particular release exposes additional developer/test arguments, use the behavior documented for that exact build rather than assuming standard `argparse` options exist.

---

# 14. Creator Development/Test Arguments

Internal development builds may include targeted testing switches or code-level controls that are not intended as normal user-facing CLI options.

These belong primarily on:

**[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

Normal users should run the stable Creator without developer-only overrides.

---

# 15. Run the Downloader — Windows

From the generated configuration directory:

```powershell
cd C:\TopazServer\Config
py ".\Topaz_Offline_Download_Creator_Downloader.py"
```

Alternative:

```powershell
python ".\Topaz_Offline_Download_Creator_Downloader.py"
```

---

# 16. Run the Downloader — Linux

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_Downloader.py"
```

---

# 17. Run the Downloader — macOS

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_Downloader.py"
```

---

# 18. Downloader Normal Invocation

The normal Downloader command is:

```text
python Topaz_Offline_Download_Creator_Downloader.py
```

The Downloader reads the generated inventory/manifests automatically.

Normal users should not need to manually provide:

- every URL;
- every output path;
- every SHA-256;
- every model filename.

Those relationships are generated by the Creator.

---

# 19. Downloader Rerun

To rerun after a repair, recovery, or interrupted transfer, invoke the same command again.

Windows:

```powershell
py ".\Topaz_Offline_Download_Creator_Downloader.py"
```

Linux/macOS:

```bash
python3 "Topaz_Offline_Download_Creator_Downloader.py"
```

The Downloader should reuse valid repository state rather than redownloading everything.

---

# 20. Downloader Network Requirement

The Downloader requires Internet access when it must retrieve missing or invalid assets.

A fully populated repository can still be scanned while offline, but missing files cannot be obtained without an available source.

---

# 21. Check `curl`

The project has used `curl` as the download utility.

## Windows

```powershell
curl.exe --version
```

## Linux/macOS

```bash
curl --version
```

If `curl` is unavailable, normal transfer operations can fail.

---

# 22. Do Not Run `.bat` Files with Python

A generated Windows batch launcher is not a Python script.

Correct:

```powershell
.\<generated-repeater-launcher>.bat
```

Incorrect:

```powershell
py ".\<generated-repeater-launcher>.bat"
```

`.bat` files are processed by Windows command handling.

---

# 23. Run the SHA-256 Verifier — Windows

```powershell
cd C:\TopazServer\Config
py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

Alternative:

```powershell
python ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

# 24. Run the SHA-256 Verifier — Linux

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

# 25. Run the SHA-256 Verifier — macOS

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

# 26. Verifier Normal Invocation

Normal usage is:

```text
python Topaz_Offline_Download_Creator_SHA256_Verifier.py
```

The Verifier independently loads the current generated state and checks the repository.

Normal operation should not require manually supplying file hashes on the command line.

---

# 27. When to Run the Verifier

Run it after:

```text
initial download
repair
recovery
Creator upgrade
backup restore
manual repository move
```

The same command is used each time.

---

# 28. Run the Repeater Directly — Windows

```powershell
cd C:\TopazServer\Config
py ".\Topaz_Offline_Download_Creator_Server_Repeater.py"
```

Alternative:

```powershell
python ".\Topaz_Offline_Download_Creator_Server_Repeater.py"
```

For normal use, the generated platform launcher is usually preferred because it can coordinate certificate and network setup.

---

# 29. Run the Repeater Directly — Linux

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_Server_Repeater.py"
```

---

# 30. Run the Repeater Directly — macOS

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_Server_Repeater.py"
```

---

# 31. Prefer the Platform Launcher

The generated launcher can coordinate:

```text
[1/3] Local HTTPS Setup
[2/3] Network / Hosts Setup
[3/3] Repeater Server
```

Use the current generated launcher whenever you want the complete setup path.

---

# 32. Windows Repeater Launcher

A current Windows release can generate a batch launcher associated with the Repeater.

Example pattern:

```text
<generated-repeater-launcher>.bat
```

Run it from PowerShell:

```powershell
.\<generated-repeater-launcher>.bat
```

or from Command Prompt:

```cmd
<generated-repeater-launcher>.bat
```

Use the exact generated filename from the current release.

---

# 33. Linux Repeater Launcher

A generated Linux launcher may use a `.sh` extension.

Typical invocation:

```bash
chmod +x ./generated-launcher.sh
./generated-launcher.sh
```

Only use `chmod +x` if the file is not already executable.

Use the actual filename generated by the current Creator.

---

# 34. macOS Repeater Launcher

A generated macOS launcher may use `.command`.

Typical invocation:

```bash
chmod +x ./generated-launcher.command
./generated-launcher.command
```

Use the actual generated filename.

---

# 35. Launcher Privilege Model

Do not run the complete launcher as administrator/root merely because one setup step requires elevation.

The intended pattern is:

```text
normal user
      ↓
launcher asks permission
      ↓
elevate only for system-level task
      ↓
return to normal runtime
```

---

# 36. Linux `sudo`

Normal Repeater runtime should not require:

```bash
sudo python3 Topaz_Offline_Download_Creator_Server_Repeater.py
```

unless you are deliberately performing a narrow developer test.

The generated helper should request `sudo` only when certificate or system-host configuration requires it.

---

# 37. Windows Administrator Use

Likewise, do not launch every Python tool as Administrator by default.

The project should use UAC only for tasks such as:

- system certificate installation/removal;
- hosts-file changes.

Downloader and Verifier work should normally run in the user context.

---

# 38. Certificate Installation Interaction

The generated launcher can ask:

```text
Install the certificate now? (Y/N)
```

This is an interactive prompt rather than a command-line argument.

Expected sequence:

```text
prompt
      ↓
user enters Y or N
      ↓
elevation only if required
```

---

# 39. Typical Certificate Response

To approve:

```text
Y
```

To decline:

```text
N
```

The exact accepted case handling is determined by the current generated helper.

---

# 40. Certificate Removal

Use the generated platform removal helper rather than manually constructing trust-store commands.

The exact command depends on the generated filename.

Example pattern on Windows:

```powershell
.\[generated-certificate-removal-helper].bat
```

Example pattern on Linux:

```bash
./[generated-certificate-removal-helper].sh
```

Example pattern on macOS:

```bash
./[generated-certificate-removal-helper].command
```

---

# 41. Working Directory Matters

Run project tools from their expected directory unless the current generated release explicitly supports arbitrary working directories.

Recommended:

```text
Creator:
<TopazServer>

Downloader:
<TopazServer>\Config

Verifier:
<TopazServer>\Config

Repeater:
<TopazServer>\Config
or generated launcher location
```

This minimizes relative-path problems.

---

# 42. Windows PowerShell `Get-Location`

To confirm your current directory:

```powershell
Get-Location
```

or:

```powershell
pwd
```

---

# 43. Linux/macOS `pwd`

```bash
pwd
```

Use this before running a tool if you are unsure which project copy is active.

---

# 44. List Files — Windows

PowerShell:

```powershell
Get-ChildItem
```

Short form:

```powershell
dir
```

To inspect `Config`:

```powershell
Get-ChildItem .\Config
```

---

# 45. List Files — Linux/macOS

```bash
ls
```

Detailed:

```bash
ls -la
```

Inspect Config:

```bash
ls -la ./Config
```

---

# 46. Locate Python — Windows

```powershell
Get-Command py
```

or:

```powershell
Get-Command python
```

This is useful when multiple Python installations exist.

---

# 47. Locate Python — Linux/macOS

```bash
which python3
```

or:

```bash
command -v python3
```

---

# 48. Check Python Executable from Python

For diagnostic work:

```powershell
py -c "import sys; print(sys.executable); print(sys.version)"
```

Linux/macOS:

```bash
python3 -c "import sys; print(sys.executable); print(sys.version)"
```

This confirms which interpreter is actually running the project.

---

# 49. Python Store / Alias Problems on Windows

Windows can expose Microsoft Store application aliases for `python`.

If:

```powershell
python
```

opens the Store or resolves unexpectedly, try:

```powershell
py
```

and inspect:

```powershell
Get-Command python
Get-Command py
```

Use the interpreter that actually points to the intended Python installation.

---

# 50. Compile-Check a Python File

For developer validation, Python can compile a source file without running the full workflow.

Windows:

```powershell
py -m py_compile ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Generated Downloader:

```powershell
py -m py_compile ".\Config\Topaz_Offline_Download_Creator_Downloader.py"
```

Linux/macOS:

```bash
python3 -m py_compile "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

A successful compile check does not replace runtime/self-test validation.

---

# 51. `tabnanny`

For developer indentation checks:

Windows:

```powershell
py -m tabnanny ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Linux/macOS:

```bash
python3 -m tabnanny "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

No output generally means no indentation ambiguity was found.

---

# 52. Pylint

Pylint is a developer/static-analysis tool, not a runtime dependency for normal users.

Typical Linux invocation:

```bash
python3 -m pylint path/to/file.py
```

or:

```bash
pylint path/to/file.py
```

If Pylint is not installed, the project can still run normally unless you are performing release engineering.

---

# 53. Check for Pylint

```bash
python3 -m pylint --version
```

If unavailable, install through the platform/package environment used for development.

Do not add Pylint as a requirement for ordinary repository use.

---

# 54. Windows Port Diagnostics

If the Repeater cannot bind a port:

```powershell
netstat -ano
```

or:

```powershell
Get-NetTCPConnection
```

To narrow by listening state:

```powershell
Get-NetTCPConnection -State Listen
```

Identify the process before terminating anything.

---

# 55. Windows Process Lookup

If `netstat -ano` gives a PID:

```powershell
Get-Process -Id <PID>
```

Example:

```powershell
Get-Process -Id 1234
```

---

# 56. Linux Port Diagnostics

```bash
ss -ltnp
```

Alternative:

```bash
lsof -i
```

Use privileges only if required to inspect process ownership.

---

# 57. macOS Port Diagnostics

```bash
lsof -i
```

or:

```bash
netstat -an
```

---

# 58. Windows DNS / Hosts Diagnostics

Check hostname resolution:

```powershell
Resolve-DnsName models.topazlabs.com
```

or:

```powershell
ping models.topazlabs.com
```

The goal is to confirm the hostname resolves to the intended local/LAN server while the offline server setup is active.

---

# 59. Windows DNS Cache

If a hosts/DNS change does not take effect:

```powershell
ipconfig /flushdns
```

This may require an elevated shell depending on system policy.

---

# 60. Linux Hostname Resolution

Examples:

```bash
getent hosts models.topazlabs.com
```

or:

```bash
ping -c 1 models.topazlabs.com
```

---

# 61. macOS Hostname Resolution

Examples:

```bash
dscacheutil -q host -a name models.topazlabs.com
```

or:

```bash
ping -c 1 models.topazlabs.com
```

---

# 62. Test Local TCP Reachability

If diagnosing whether the Repeater is listening, use platform tools appropriate to your system.

Windows PowerShell:

```powershell
Test-NetConnection models.topazlabs.com -Port <HTTPS-port>
```

Replace `<HTTPS-port>` with the HTTPS listener port reported/configured by the current Repeater. This tests TCP reachability, not repository correctness.

---

# 63. `curl` HTTPS Diagnostic

For controlled troubleshooting, `curl` can show verbose TLS/HTTP behavior.

Example:

```bash
curl -v https://models.topazlabs.com/
```

Use caution: the exact path `/` may not be a valid project asset route.

A failed generic root request does not prove that the Repeater itself is broken.

Prefer a known project test route when validating serving behavior.

---

# 64. Known Embedded Test Routes

Project-owned embedded resources include examples such as:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

These are useful for controlled local tests.

The exact host/protocol combination should follow the current Repeater route definitions.

---

# 65. Do Not Use `curl -k` as a Normal Fix

`curl -k` disables certificate verification.

That can be useful for isolated diagnosis, but:

```text
curl -k works
```

does not prove the local certificate trust setup is correct.

Do not use `-k` as the normal operating solution.

---

# 66. Check a File SHA-256 — Windows PowerShell

For diagnostic comparison:

```powershell
Get-FileHash ".\path\to\file" -Algorithm SHA256
```

Example output includes:

```text
Algorithm
Hash
Path
```

This is useful for manual investigation.

The generated Verifier remains the preferred repository-wide integrity tool.

---

# 67. Check a File SHA-256 — Linux

Common command:

```bash
sha256sum /path/to/file
```

---

# 68. Check a File SHA-256 — macOS

Common command:

```bash
shasum -a 256 /path/to/file
```

---

# 69. Compare a Manual Hash Carefully

A manually calculated SHA-256 is useful only if you know what value it should be compared against.

Do not update the manifest simply because:

```text
current file hash = X
```

The expected hash must come from trusted project state.

---

# 70. Check File Size — Windows PowerShell

```powershell
(Get-Item ".\path\to\file").Length
```

This returns bytes.

---

# 71. Check File Size — Linux

```bash
stat -c %s /path/to/file
```

---

# 72. Check File Size — macOS

```bash
stat -f %z /path/to/file
```

---

# 73. Inspect Error.txt — Windows

```powershell
Get-Content ".\Config\Topaz_Offline_Download_Creator_Error.txt"
```

If the file is in a different generated location, use the current release's actual path.

---

# 74. Inspect Error.txt — Linux/macOS

```bash
cat ./Config/Topaz_Offline_Download_Creator_Error.txt
```

Do not edit or delete unresolved entries casually.

---

# 75. Tail a Log/Report — Windows

```powershell
Get-Content ".\path\to\report.txt" -Tail 50
```

To follow updates:

```powershell
Get-Content ".\path\to\report.txt" -Wait
```

Use only if the file is plain text.

---

# 76. Tail a Log/Report — Linux/macOS

```bash
tail -n 50 /path/to/report.txt
```

Follow updates:

```bash
tail -f /path/to/report.txt
```

---

# 77. Search Text in a Report — Windows

```powershell
Select-String -Path ".\path\to\report.txt" -Pattern "FAILED"
```

Example for SHA-256:

```powershell
Select-String -Path ".\path\to\report.txt" -Pattern "SHA-256"
```

---

# 78. Search Text in a Report — Linux/macOS

```bash
grep "FAILED" /path/to/report.txt
```

or:

```bash
grep "SHA-256" /path/to/report.txt
```

---

# 79. Do Not Parse Generated JSON with Blind Text Replacement

For normal use, do not use commands such as:

```text
sed
PowerShell -replace
manual search/replace
```

to change generated manifests.

Even formatting-only edits can alter byte-level integrity.

Regenerate through the Creator instead.

---

# 80. Debug SHA-256 Scan Flag

Development builds have included the code-level control:

```text
DEBUG_SKIP_FILE_SHA256_SCAN
```

This is a **debug setting**, not a normal public integrity mode.

Unless the current build explicitly exposes it as a CLI option, do not assume syntax such as:

```text
--skip-sha256
```

exists.

Normal users should leave full SHA-256 verification enabled.

---

# 81. Why We Do Not Invent CLI Flags

The project has evolved through many development builds.

A flag present in one internal test may not exist in another.

The command-line reference therefore distinguishes:

```text
confirmed normal invocation
```

from:

```text
internal developer controls
```

This avoids publishing unsupported commands.

---

# 82. Environment Variables

Do not assume that a code-level debug constant can be changed through an environment variable unless the current release explicitly implements that behavior.

For example:

```text
DEBUG_SKIP_FILE_SHA256_SCAN
```

does not imply support for an environment-variable form such as:

```bash
export DEBUG_SKIP_FILE_SHA256_SCAN=1
```

unless the current source explicitly reads that environment variable.

---

# 83. Typical First-Install Command Sequence — Windows

```powershell
cd C:\TopazServer

py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"

cd .\Config

py ".\Topaz_Offline_Download_Creator_Downloader.py"

py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"

.\<generated-repeater-launcher>.bat
```

Use the actual generated launcher filename if it differs.

---

# 84. Typical First-Install Command Sequence — Linux

```bash
cd /path/to/TopazServer

python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"

cd Config

python3 "Topaz_Offline_Download_Creator_Downloader.py"

python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"

./generated-repeater-launcher.sh
```

Use the actual generated launcher filename.

---

# 85. Typical First-Install Command Sequence — macOS

```bash
cd /path/to/TopazServer

python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"

cd Config

python3 "Topaz_Offline_Download_Creator_Downloader.py"

python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"

./generated-repeater-launcher.command
```

Use the actual generated launcher filename.

---

# 86. Typical Repair Sequence

If the Verifier identifies a bad or missing asset:

Windows:

```powershell
cd C:\TopazServer\Config
py ".\Topaz_Offline_Download_Creator_Downloader.py"
py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

Linux/macOS:

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_Downloader.py"
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

# 87. Typical Recovery Sequence

After the Repeater records an unknown approved request:

## Windows

```powershell
cd C:\TopazServer
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"

cd .\Config
py ".\Topaz_Offline_Download_Creator_Downloader.py"
py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

Then restart the platform launcher.

---

# 88. Typical Recovery Sequence — Linux/macOS

```bash
cd /path/to/TopazServer
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"

cd Config
python3 "Topaz_Offline_Download_Creator_Downloader.py"
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

Then restart the generated platform launcher.

---

# 89. Typical Upgrade Sequence

For a new stable Creator release:

```text
1. Stop Repeater
2. Preserve/backup current verified state
3. Place new Creator in project root
4. Run new Creator
5. Run new Downloader
6. Run new Verifier
7. Run new platform launcher
8. Retest applications
```

Command names remain the same unless the new release documents otherwise.

---

# 90. Stop a Running Repeater

When running interactively in a terminal, the normal way to stop a foreground Python server is:

```text
Ctrl+C
```

Allow the process to shut down cleanly where possible.

---

# 91. Do Not Use Force-Kill First

A forced process termination can be useful if a server is hung, but normal shutdown is preferable.

Use force termination only when the process does not respond to ordinary interruption.

---

# 92. Windows Process Inspection

To find Python processes:

```powershell
Get-Process python*
```

or:

```powershell
Get-Process | Where-Object {$_.ProcessName -match "python"}
```

Confirm the correct process before stopping it.

---

# 93. Linux/macOS Process Inspection

```bash
ps aux | grep python
```

or:

```bash
pgrep -af python
```

Do not kill unrelated Python programs.

---

# 94. Environment Isolation

The project normally does not require a virtual environment for ordinary use if the needed Python standard environment is available.

For development, a virtual environment can still be useful for tools such as Pylint.

Example:

```bash
python3 -m venv .venv
```

Activation commands are platform-specific.

Do not move the production repository into a virtual-environment directory.

---

# 95. Windows Virtual Environment Activation

PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

This is primarily for development tooling.

---

# 96. Linux/macOS Virtual Environment Activation

```bash
source .venv/bin/activate
```

---

# 97. Exit a Virtual Environment

```text
deactivate
```

---

# 98. Python Module Diagnostics

To confirm a standard-library module imports:

```powershell
py -c "import hashlib, json, ssl; print('OK')"
```

Linux/macOS:

```bash
python3 -c "import hashlib, json, ssl; print('OK')"
```

This can help diagnose damaged Python installations.

---

# 99. Check OpenSSL/TLS Support in Python

Windows:

```powershell
py -c "import ssl; print(ssl.OPENSSL_VERSION)"
```

Linux/macOS:

```bash
python3 -c "import ssl; print(ssl.OPENSSL_VERSION)"
```

This is useful when troubleshooting HTTPS behavior.

---

# 100. Check Platform Information

Windows:

```powershell
py -c "import platform; print(platform.platform()); print(platform.machine())"
```

Linux/macOS:

```bash
python3 -c "import platform; print(platform.platform()); print(platform.machine())"
```

Useful for release/test reports.

---

# 101. Check Python Bitness

Windows:

```powershell
py -c "import struct; print(struct.calcsize('P') * 8)"
```

Linux/macOS:

```bash
python3 -c "import struct; print(struct.calcsize('P') * 8)"
```

A result of:

```text
64
```

means 64-bit Python.

---

# 102. Capture Console Output — Windows PowerShell

To save a run for troubleshooting:

```powershell
py ".\Topaz_Offline_Download_Creator_Downloader.py" 2>&1 | Tee-Object ".\Downloader-run.txt"
```

This both displays and saves the output.

Use the filename you prefer.

---

# 103. Capture Console Output — Linux/macOS

```bash
python3 "Topaz_Offline_Download_Creator_Downloader.py" 2>&1 | tee Downloader-run.txt
```

This is useful when reporting a reproducible issue.

---

# 104. Capture Creator Output — Windows

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py" 2>&1 | Tee-Object ".\Creator-run.txt"
```

---

# 105. Capture Verifier Output — Windows

```powershell
py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py" 2>&1 | Tee-Object ".\Verifier-run.txt"
```

---

# 106. Capture Repeater Output

When troubleshooting runtime requests, save the console output if practical.

Windows direct run:

```powershell
py ".\Topaz_Offline_Download_Creator_Server_Repeater.py" 2>&1 | Tee-Object ".\Repeater-run.txt"
```

Be aware that interactive prompt behavior can be less convenient when piping output. For normal certificate/launcher interaction, run the generated launcher normally.

---

# 107. PowerShell Execution Policy

A `.ps1` helper can be affected by PowerShell execution policy.

Do not globally weaken system execution policy without understanding the change.

Prefer the exact generated helper/launcher path documented by the project.

If the generated workflow does not require a `.ps1` directly, do not introduce one unnecessarily.

---

# 108. Shell Script Execute Permission

On Linux/macOS, if a generated launcher reports permission denied:

```bash
chmod +x ./launcher.sh
```

or:

```bash
chmod +x ./launcher.command
```

Then rerun it.

Only change execute permission on files you trust.

---

# 109. Line-Ending Problem in Shell Scripts

If a shell script copied from Windows fails with errors involving `^M`, it may have CRLF line endings.

Use the Creator-generated platform helper where possible rather than manually editing line endings.

Regeneration is preferable to ad-hoc conversion of an integrity-sensitive generated artifact.

---

# 110. Command Quoting Rules

Quote paths containing:

- spaces;
- parentheses;
- special shell characters.

Windows:

```powershell
py ".\file(262).py"
```

Linux/macOS:

```bash
python3 "file(262).py"
```

Quoting avoids shell parsing errors.

---

# 111. Absolute vs. Relative Paths

Relative paths are convenient when already in the project directory.

Example:

```powershell
py ".\Config\Topaz_Offline_Download_Creator_Downloader.py"
```

Absolute paths are useful when diagnosing which project copy is running.

Example:

```powershell
py "C:\TopazServer\Config\Topaz_Offline_Download_Creator_Downloader.py"
```

---

# 112. Avoid Running the Wrong Project Copy

If you have multiple copies:

```text
C:\TopazServer
C:\TopazServer-old
C:\Downloads\TopazServer
```

confirm the active path before running recovery or regeneration.

Use:

```powershell
Get-Location
```

or:

```bash
pwd
```

---

# 113. Check File Existence — Windows

```powershell
Test-Path ".\Config\Topaz_Offline_Download_Creator_Downloader.py"
```

Returns:

```text
True
```

or:

```text
False
```

---

# 114. Check File Existence — Linux/macOS

```bash
test -f "./Config/Topaz_Offline_Download_Creator_Downloader.py" && echo "exists"
```

---

# 115. Show File Metadata — Windows

```powershell
Get-Item ".\Config\Topaz_Offline_Download_Creator_Downloader.py" | Format-List *
```

Useful fields include:

- size;
- timestamps;
- path.

Remember: timestamps are not integrity evidence.

---

# 116. Show File Metadata — Linux

```bash
stat "./Config/Topaz_Offline_Download_Creator_Downloader.py"
```

---

# 117. Show File Metadata — macOS

```bash
stat "./Config/Topaz_Offline_Download_Creator_Downloader.py"
```

The output format differs from Linux.

---

# 118. Check Disk Free Space — Windows

```powershell
Get-PSDrive -PSProvider FileSystem
```

For a specific drive:

```powershell
Get-PSDrive C
```

---

# 119. Check Disk Free Space — Linux/macOS

```bash
df -h
```

For the current filesystem:

```bash
df -h .
```

Large model repairs can require space for both old and replacement files.

---

# 120. Check Directory Size — Windows

PowerShell example:

```powershell
(Get-ChildItem "C:\TopazServer" -File -Recurse | Measure-Object Length -Sum).Sum
```

For very large repositories, this can take time.

---

# 121. Check Directory Size — Linux/macOS

```bash
du -sh /path/to/TopazServer
```

---

# 122. Do Not Use Manual Commands to “Fix” Hashes

Do not use text-replacement commands to change expected hashes so a mismatching file passes.

Correct workflow:

```text
investigate
      ↓
repair/recover
      ↓
Verifier
```

The expected hash is part of the trust model.

---

# 123. Do Not Manually Mark Error.txt Fixed

Avoid shell commands that rewrite unresolved recovery status merely to clear the report.

Recovery completion must reflect actual reconciled state.

---

# 124. Do Not Delete a Partial During Active Transfer

Before deleting a `.partial`, temporary, or candidate file, confirm the Downloader/Creator is not actively using it.

An active deletion can turn a recoverable transfer into a new failure.

---

# 125. Do Not Run Two Downloaders Against the Same Repository

Concurrent Downloader instances can interfere with:

- partial files;
- final promotion;
- repair state;
- report state.

Use one active Downloader process per repository unless the current release explicitly documents otherwise.

---

# 126. Do Not Run Two Creators Against the Same Active State

Concurrent Creator runs can race while writing generated manifests and tools.

Run one Creator operation at a time.

This is especially important because manifest integrity and reconciliation are state-sensitive.

---

# 127. Do Not Run Two Repeater Instances on the Same Ports

Multiple Repeater instances can produce:

- port-binding failure;
- stale certificate behavior;
- confusing logs;
- old/new build overlap.

Run only the intended current instance.

---

# 128. Command Sequence for a Known-Good Backup

Recommended:

```text
1. Run Downloader
2. Run Verifier
3. Confirm no unresolved recovery state
4. Stop Repeater
5. Create backup
```

Stopping the Repeater is not always strictly required for read-only copying, but it creates a cleaner snapshot.

---

# 129. Command Sequence After Backup Restore

```text
1. Restore full directory tree
2. Confirm current/matching Creator
3. Run Verifier
4. Run Downloader only if repair is needed
5. Confirm certificate state
6. Start Repeater
7. Retest application
```

---

# 130. Command Sequence for Recovery

```text
Repeater discovers unknown request
      ↓
stop/review
      ↓
run Creator
      ↓
run Downloader if required
      ↓
run Verifier
      ↓
restart Repeater
      ↓
retest
```

This should be preferred over ad-hoc manual copying.

---

# 131. Command Sequence for Creator Upgrade

```text
stop old Repeater
      ↓
backup verified state
      ↓
run new Creator
      ↓
run new Downloader
      ↓
run new Verifier
      ↓
run new launcher
      ↓
test applications
```

---

# 132. Command Reference Summary

| Task | Windows | Linux/macOS |
| --- | --- | --- |
| Check Python | `py --version` | `python3 --version` |
| Run Creator | `py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"` | `python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"` |
| Run Downloader | `py ".\Topaz_Offline_Download_Creator_Downloader.py"` | `python3 "Topaz_Offline_Download_Creator_Downloader.py"` |
| Run Verifier | `py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"` | `python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"` |
| Run Repeater directly | `py ".\Topaz_Offline_Download_Creator_Server_Repeater.py"` | `python3 "Topaz_Offline_Download_Creator_Server_Repeater.py"` |
| Check curl | `curl.exe --version` | `curl --version` |
| SHA-256 one file | `Get-FileHash ... -Algorithm SHA256` | `sha256sum` / `shasum -a 256` |
| Check current dir | `Get-Location` | `pwd` |
| List files | `Get-ChildItem` | `ls -la` |
| Check ports | `Get-NetTCPConnection` | `ss -ltnp` / `lsof -i` |
| Stop foreground process | `Ctrl+C` | `Ctrl+C` |

---

# 133. Normal User Command Set

For most users, the only project commands that matter are:

```text
Creator
Downloader
Verifier
Repeater launcher
```

Everything else on this page is primarily for:

- troubleshooting;
- validation;
- development;
- release engineering.

---

# 134. Commands That Are Diagnostics, Not Fixes

The following commands provide evidence but do not repair the project by themselves:

```text
Get-FileHash
sha256sum
stat
Get-Item
curl -v
Resolve-DnsName
Test-NetConnection
netstat
ss
lsof
```

Use their output to identify the correct project-level action.

---

# 135. Commands That Can Change System State

Use extra care with:

- certificate install/remove helpers;
- hosts-file changes;
- `sudo`;
- elevated PowerShell;
- file deletion;
- manifest replacement.

These can affect the operating system or trust state.

---

# 136. Commands That Should Not Be Needed for Normal Integrity

Normal users should not need to:

```text
manually calculate every hash
manually edit manifests
manually copy recovered URLs
manually recreate certificates
manually change JSON state
```

The project tools exist specifically to automate those operations safely.

---

# 137. Troubleshooting: PowerShell Splits the Creator Filename

Symptom:

```text
The term '.\Topaz_Offline_Download_Creator-7.0.3' is not recognized...
```

Cause:

```text
parentheses parsed by PowerShell
```

Fix:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

# 138. Troubleshooting: `python` Opens Microsoft Store

Try:

```powershell
py --version
```

Then run:

```powershell
py ".\your-script.py"
```

Inspect command resolution if necessary:

```powershell
Get-Command python
Get-Command py
```

---

# 139. Troubleshooting: `python: command not found`

Linux may provide only:

```text
python3
```

Use:

```bash
python3 --version
```

and:

```bash
python3 script.py
```

---

# 140. Troubleshooting: `No module named pip`

`pip` is not required for the normal generated project if all runtime behavior uses the Python standard environment and system utilities.

It may be needed for developer tooling such as Pylint.

Do not confuse a missing developer package manager with a failure of the offline server itself.

---

# 141. Troubleshooting: Pylint Missing

If:

```text
No module named pylint
```

appears during a developer audit, install Pylint through the development environment/package system.

Normal users do not need Pylint to run the server.

---

# 142. Troubleshooting: Script Not Found

Confirm:

```powershell
Get-Location
Get-ChildItem
```

or:

```bash
pwd
ls -la
```

Then run the exact filename shown.

Avoid guessing the build number.

---

# 143. Troubleshooting: Permission Denied

Linux/macOS:

```bash
ls -l
```

Check:

- file ownership;
- execute bit for launchers;
- write permission for project directories.

Do not fix ordinary permission problems by permanently running everything as root.

---

# 144. Troubleshooting: Port Already in Use

Identify the existing listener before stopping it.

Windows:

```powershell
Get-NetTCPConnection -State Listen
```

Linux:

```bash
ss -ltnp
```

macOS:

```bash
lsof -i
```

Then determine whether an old Repeater instance is still active.

---

# 145. Troubleshooting: Hostname Resolves Publicly

Check resolution:

Windows:

```powershell
Resolve-DnsName models.topazlabs.com
```

Linux:

```bash
getent hosts models.topazlabs.com
```

If it points to the public service instead of the local server while offline routing is intended, review the generated hosts/network setup.

---

# 146. Troubleshooting: `curl -k` Works but Normal HTTPS Fails

This points toward a certificate trust problem.

Do not leave verification disabled.

Fix:

- local certificate installation;
- hostname matching;
- SNI;
- trust context.

---

# 147. Troubleshooting: Downloader Runs but Cannot Download

Check:

```text
Internet access
curl availability
DNS
upstream availability
disk space
write permissions
```

Then review the Downloader's own error/report output.

---

# 148. Troubleshooting: Verifier Takes a Long Time

A full SHA-256 pass can read hundreds of gigabytes.

Use normal system monitoring to confirm disk activity.

Do not interrupt solely because a large file takes longer than expected.

---

# 149. Troubleshooting: Repeater Shows No Requests

Check:

- application is making a request;
- hostname resolves locally;
- firewall;
- correct Repeater is running;
- application cache;
- correct host list.

---

# 150. Command-Line Safety Principles

The command-line workflow follows these principles:

```text
1. Run the matched release set.
2. Quote filenames with special characters.
3. Use Python for .py files.
4. Use the OS shell for .bat/.sh/.command launchers.
5. Elevate only for system-level operations.
6. Do not invent unsupported flags.
7. Do not bypass integrity checks to obtain a PASS.
8. Do not manually rewrite trusted manifests.
9. Use diagnostic commands to gather evidence.
10. Use Creator/Downloader/Verifier to change trusted state.
```

---

# 151. Quick Reference — Windows

```powershell
# Project root
cd C:\TopazServer

# Creator
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"

# Generated tools
cd .\Config

# Downloader
py ".\Topaz_Offline_Download_Creator_Downloader.py"

# Verifier
py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"

# Repeater direct
py ".\Topaz_Offline_Download_Creator_Server_Repeater.py"

# Preferred Repeater launcher
.\<generated-repeater-launcher>.bat
```

Use the actual generated launcher filename if it differs.

---

# 152. Quick Reference — Linux

```bash
cd /path/to/TopazServer

python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"

cd Config

python3 "Topaz_Offline_Download_Creator_Downloader.py"

python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"

python3 "Topaz_Offline_Download_Creator_Server_Repeater.py"
```

For normal Repeater operation, prefer the current generated Linux launcher.

---

# 153. Quick Reference — macOS

```bash
cd /path/to/TopazServer

python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"

cd Config

python3 "Topaz_Offline_Download_Creator_Downloader.py"

python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"

python3 "Topaz_Offline_Download_Creator_Server_Repeater.py"
```

For normal Repeater operation, prefer the current generated macOS launcher.

---

# 154. Where to Go Next

The next page covers common failures and how to diagnose them without weakening the project's integrity guarantees:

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
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[13. Directory Structure](Directory-Structure)**

## Next Page

**[15. Troubleshooting](Troubleshooting)**