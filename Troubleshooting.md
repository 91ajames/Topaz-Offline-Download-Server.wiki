# Troubleshooting

> This page provides a structured troubleshooting guide for the **Topaz Offline Download Server**. The goal is to identify the failing layer, preserve useful evidence, and correct the problem without weakening repository integrity or hiding unresolved state.

For normal commands, see **[Command-Line Reference](Command-Line-Reference)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

Use the Creator and generated tools from the same release set.

Do not troubleshoot a current Creator while intentionally mixing in older generated Downloader, Verifier, Repeater, launcher, or manifest state unless you are performing a controlled developer comparison.

---

# 2. Troubleshoot by Layer

The quickest approach is to identify which layer failed.

Use this order:

```text
1. Python / shell startup
2. Creator generation
3. Installation selection
4. Downloader / acquisition
5. Verifier / integrity
6. Certificate / TLS
7. Hosts / DNS / routing
8. Repeater / local serving
9. Application behavior
10. Dynamic recovery
11. Manifest reconciliation / migration
```

Do not start by disabling integrity checks or editing manifests.

---

# 3. Preserve Evidence First

Before deleting or replacing anything, preserve:

- complete console output;
- exact error message;
- command that was run;
- exit code if known;
- `Topaz_Offline_Download_Creator_Error.txt`;
- current manifests;
- expected and actual SHA-256 when reported;
- expected and actual size when reported;
- relevant `.part` files;
- exact URL/hostname;
- operating system;
- Python version;
- Creator version/build.

Visible unresolved state is usually more useful than a prematurely cleaned directory.

---

# 4. Project Exit Codes

The current project uses:

| Code | Meaning |
| ---: | --- |
| `0` | **SUCCESS** |
| `1` | **INCOMPLETE** |
| `2` | **FAILED** |
| `130` | **CANCELLED** |

Important:

```text
1 INCOMPLETE
      ≠
2 FAILED
```

An incomplete repository is different from a fatal configuration/program error.

---

# 5. Quick Diagnostic Map

```text
Program will not start
      ↓
Python / filename / working directory

Creator fails
      ↓
project path / existing state / manifest / permissions

Downloader cannot acquire
      ↓
network / hosts override / backend / source / disk / partial

Verifier fails
      ↓
missing / size / SHA / unsafe path / manifest consistency

Repeater starts but app does not connect
      ↓
hosts / DNS / IP / firewall / app cache

HTTPS fails
      ↓
Root CA / server leaf / SNI / hostname / system time

Unknown request appears
      ↓
Error.txt → Creator recovery

Recovery incomplete
      ↓
source policy / HTTPS twin / provenance / discovered state / Server Assets

Recovery looked successful but request repeats
      ↓
Verifier / reconciliation / Repeater restart
```

---

# 6. Python Is Not Found

The current project requires:

```text
Python 3.10 or newer
```

## Windows

Check:

```powershell
py -3 --version
python --version
Get-Command py
Get-Command python
```

If `py -3` works, use it.

## Linux / macOS

Check:

```bash
python3 --version
```

Do not assume the command `python` exists.

---

# 7. Microsoft Store Opens Instead of Python

On Windows, `python` can resolve to a Microsoft Store/App Execution Alias rather than the intended interpreter.

Try:

```powershell
py -3 --version
```

If that works, run the project with:

```powershell
py -3 "script.py"
```

Do not reinstall or alter the project solely because the `python` alias is wrong.

---

# 8. PowerShell Says the Creator Is Not Recognized

The Creator filename contains parentheses:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

Incorrect:

```powershell
.\Topaz_Offline_Download_Creator-7.0.3(262).py
```

Correct:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Invoke the `.py` file through Python and quote the filename.

---

# 9. Wrong Working Directory

The current structure is:

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator-7.0.3(262).py
└── TopazServer/
    └── Config/
```

Run the Creator from:

```text
<ProjectRoot>
```

Run generated Downloader/Verifier/Repeater/launcher from:

```text
<ProjectRoot>/TopazServer/Config
```

Check your current directory before assuming a generated file is missing.

---

# 10. Creator Appears to Generate Into the Wrong Folder

The current Creator intentionally creates:

```text
<ProjectRoot>/TopazServer/
```

beneath the directory containing the Creator.

It does **not** expect the Creator itself to live inside `TopazServer/`.

See **[Directory Structure](Directory-Structure)**.

---

# 11. `TopazServer` Cannot Be Created

If something named:

```text
TopazServer
```

already exists as an incompatible object, generation can fail.

Check whether it is:

- a regular file instead of a directory;
- a link/reparse object;
- an inaccessible directory;
- owned by another account;
- read-only.

Do not force the Creator to write through an unsafe replacement path.

---

# 12. Permission Denied During Creator Generation

Check:

- `<ProjectRoot>` is writable;
- `TopazServer/` is writable by the normal user;
- antivirus/endpoint protection is not locking generated files;
- no stale process is holding the same file exclusively;
- the directory was not restored read-only.

Do not run the entire Creator as Administrator/root merely to bypass a filesystem ownership problem.

Correct the project directory permissions instead.

---

# 13. Generated Tool Is Missing

Expected portable generated tools live under:

```text
TopazServer/Config/
```

and include:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

If one is missing:

```text
rerun current Creator
```

Do not copy one generated tool from an unrelated release into `Config/`.

---

# 14. Generated Program Integrity Check Failed

The platform launcher authenticates its generated programs before using them.

A failure can indicate:

- file modified after generation;
- mixed release files;
- incomplete copy/restore;
- external software rewrote the file;
- manual editing.

Recommended response:

```text
preserve evidence
      ↓
rerun matching/current Creator
      ↓
regenerate tools
      ↓
retry launcher
```

Do not disable the launcher integrity check as the first fix.

---

# 15. Installation Selection Is Invalid

Selection state lives under:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Install_Selection.json
```

The current Creator validates it.

Possible causes include:

- malformed JSON;
- missing required fields;
- incompatible current Video selections;
- mandatory state disabled;
- unsafe path object.

Use the Creator to create a fresh valid selection.

Do not manually edit the file to force acceptance.

---

# 16. Wrong Application Version Was Selected

Rerun the Creator and choose the intended application/version profile.

Then run:

```text
Downloader
      ↓
Verifier
```

Changing the active selection does not require deleting already-preserved files from deselected application groups.

---

# 17. Downloader Says OFFLINE

Examples include:

```text
[OFFLINE] No active network adapter detected.
```

The Downloader can still inspect existing repository files.

But it cannot acquire missing files until network capability is available.

If the repository is intended to be completely offline at that moment, an INCOMPLETE result can simply mean required selected files are not yet present.

---

# 18. Downloader Has Network but No Download Utility

On Windows, the current Downloader expects a usable `curl`.

On Linux/macOS it can use supported available download tooling according to the generated program.

If the Downloader reports that the network adapter is active but no usable backend exists:

- verify the command exists;
- verify it is executable;
- run the Downloader again.

Do not substitute an unrelated downloader by editing the generated source.

---

# 19. Download Blocked Because of Hosts File

This is an intentional protection.

If a Topaz hostname is still mapped to the local Repeater, an acquisition request could loop back into the offline server instead of reaching upstream.

The Downloader reports the active hosts-file mapping and blocks that source.

Correct workflow:

```text
stop/finish local server test
      ↓
temporarily remove/comment relevant hosts entry
      ↓
restore normal upstream DNS
      ↓
run Downloader / repair
      ↓
restore local mapping through generated launcher
```

Do not bypass the check by forcing the request to the local Repeater.

---

# 20. Creator Recovery Says `Recovery download blocked`

Dynamic recovery applies the same principle.

The Creator checks the active hosts file before network recovery.

If a requested recovery hostname is redirected locally:

```text
Recovery download blocked.
```

Remove or comment the listed mapping, rerun recovery, then restore local routing afterward.

---

# 21. Topaz Website Probe Fails While Network Is Active

Possible causes include:

- hosts file redirects the probe locally;
- upstream network unavailable;
- DNS problem;
- firewall/proxy restriction;
- download backend unavailable.

The probe intentionally avoids looping into the offline Repeater.

Do not interpret a failed probe as proof that existing local files are invalid.

---

# 22. File Is Missing

A selected expected file that is absent is an integrity failure.

Normal response:

```text
run Downloader
      ↓
run Verifier
```

If it still cannot be acquired, preserve the error rather than creating an empty placeholder.

---

# 23. File Size Mismatch

A size mismatch can indicate:

- interrupted transfer;
- stale version;
- wrong file;
- truncated restore;
- damaged partial promotion.

Normal response:

```text
Downloader repair
      ↓
Verifier
```

Do not modify the expected size merely to match the current file.

---

# 24. SHA-256 Mismatch

A SHA-256 mismatch means:

```text
current bytes
      ≠
expected reference bytes
```

even if:

- filename matches;
- size matches;
- application appears to open;
- source looked correct.

Run the repair workflow and rerun the Verifier.

Do not replace the expected digest with the current file's digest.

---

# 25. Verifier Created a SHA-256 Repair List

This is expected for actionable primary inventory failures.

The generated launcher can process the repair automatically.

Manual sequence:

```text
Verifier
      ↓
repair list
      ↓
Downloader
      ↓
Verifier
```

The repair request is operational state, not new inventory authority.

---

# 26. Repair File Exists but Repair Does Not Run

Check:

- active installation selection;
- repair-list schema/current build relationship;
- Downloader network capability;
- hosts-file override;
- physical path safety;
- source availability.

A selection change can make older repair state inapplicable; the Creator handles stale selection-related repair state.

---

# 27. `.part` File Exists

A `.part` file is not a final asset.

The current Downloader/recovery code decides whether it can be:

- resumed;
- restarted;
- discarded;
- validated as complete and promoted.

Do not manually rename:

```text
file.part
```

to:

```text
file
```

---

# 28. Partial File Was Discarded

This can be correct behavior.

A retained partial is reused only when the current workflow can safely bind it to the expected object/source relationship.

Common reasons for restart include:

- hashless legacy partial lacks authenticated checkpoint state;
- remote object identity changed;
- partial is oversized;
- resume made no progress;
- filesystem identity is unsafe.

Bandwidth preservation does not override integrity.

---

# 29. Partial Resume Starts Again From Zero

This can happen intentionally when:

```text
safe continuation cannot be proven
```

or resume fails/stalls.

A clean restart is preferred over combining untrusted bytes from different object states.

---

# 30. Transfer Exceeded Allowed Size

The current acquisition paths enforce write-time size limits.

If the remote response exceeds the expected/bounded acquisition budget:

```text
transfer rejected
```

The unsafe candidate/partial is not promoted.

Investigate the source/redirect/object rather than raising limits blindly.

---

# 31. Unsafe Path / Link-Like Path Error

The project rejects managed paths that become unsafe through:

- symbolic links;
- junctions/reparse points;
- path escape;
- unexpected parent replacement;
- other link-like redirection.

Use a normal real directory tree beneath:

```text
TopazServer/
```

Do not replace active `Mirror`, `Manifests`, certificate, or trust-anchor paths with links to suppress storage/layout problems.

---

# 32. Hard-Linked Partial Is Rejected

A partial that requires exclusive ownership must not secretly share the same underlying filesystem object with another pathname.

If a hard-linked `.part` is rejected:

```text
remove the unsafe link arrangement
      ↓
let Downloader create a fresh managed partial
```

Do not weaken the link-count check.

---

# 33. Disk Space Problem

Large selected inventories can require substantial storage.

Check free space on the filesystem containing:

```text
TopazServer/Mirror/
```

Remember that:

```text
full preserved inventory size
      ≠
selected active physical requirement
```

Use the Creator's selected-size information for the active installation.

---

# 34. ZIP Validation Failure

For archives without authoritative SHA-256, supplemental ZIP validation can detect:

- corrupt central directory;
- CRC failure;
- malformed archive;
- unsafe/excessive archive structure.

If authoritative SHA-256 exists and fails, repair the archive bytes.

Do not assume an archive is valid merely because its filename ends in `.zip`.

---

# 35. Verifier `--validate-only` Passes but Full Verification Fails

This can be expected.

`--validate-only` checks the manifest/configuration state without performing the normal Mirror-file scan.

Therefore:

```text
metadata preflight PASS
      ≠
physical repository PASS
```

Run the Verifier with no arguments for complete file verification.

---

# 36. Manifest Index Failure

Possible causes include:

- index bytes changed;
- frozen snapshot bytes changed;
- payload checksum mismatch;
- aggregate count mismatch;
- mixed generated state.

Do not repair this by changing expected checksums manually.

Use the matching/current Creator to regenerate/reconcile trusted state.

---

# 37. Frozen Snapshot Failure

Frozen snapshot manifests are pinned current-build state.

If one fails authentication:

```text
restore/regenerate matching Creator state
```

Do not convert the changed file into a dynamic discovered manifest just to make verification pass.

---

# 38. Discovered Manifest Payload Checksum Fails

`Discovered Inventory` and `Discovered Assets` are mutable, but still integrity-checked.

A payload checksum failure means the current dynamic JSON record set does not match its own stored canonical checksum.

Use Creator recovery/reconciliation.

Avoid hand-editing the checksum.

---

# 39. Discovered Inventory and Discovered Assets Overlap

The same physical path cannot belong to both dynamic partitions.

If overlap is reported:

```text
Creator reconciliation / investigation
```

Do not delete whichever side looks less important without first determining the intended classification.

---

# 40. Discovered Asset Exists but Server Assets Is Missing It

This can occur after an interrupted multi-file recovery commit.

The physical file may be valid and Discovered Assets may be valid, but serving state is incomplete.

Rerun the Creator.

It can reconcile valid Discovered Assets back into Server Assets where appropriate.

Then rerun the Verifier.

---

# 41. Recovery File Exists but Verifier Still Fails

A physical recovery is not the entire transaction.

Check:

```text
physical bytes
Discovered Inventory / Assets
Server Assets
provenance
report state
```

The required sides must agree.

This is the practical meaning of:

```text
Found
≠
Fixed
```

---

# 42. Repeater Cannot Bind

A local listener can fail when another process already owns the required port.

Check for:

- another Repeater instance;
- another web/TLS server;
- stale process;
- local security software reserving the port.

Stop the conflicting process.

Do not start multiple competing Repeater instances on the same listeners.

---

# 43. Repeater Starts but Application Sends No Requests

Check:

- application actually invoked a model/resource;
- supported hostname resolves to the intended local server;
- correct local/LAN address was selected;
- firewall allows the connection;
- correct Repeater is running;
- application is not using cached content;
- requested hostname is represented by the project.

If no request reaches the Repeater, changing route ownership inside the Repeater will not fix DNS/network routing.

---

# 44. Application Is Reaching the Public Host Instead

Check hosts/DNS resolution.

The supported hostname must resolve to:

```text
local server / trusted LAN server
```

for local serving.

If it resolves publicly, the application bypasses the Repeater.

---

# 45. Known Route Returns 404

Check:

- exact hostname;
- exact path;
- path case;
- current generated route table;
- physical file;
- Repeater restarted after regeneration;
- request is not a deliberately restricted special route.

Do not make all of `Mirror/` publicly servable as a workaround.

---

# 46. File Exists Under Mirror but Returns 404

This can be correct.

The Repeater serves:

```text
explicit owned routes
```

not:

```text
every file under Mirror
```

Check Server Assets/generated route ownership.

A physical file alone does not establish serving authority.

---

# 47. HTTP Works but HTTPS Fails

Check the TLS layer:

- current Root CA;
- Root CA installed/trusted on the client;
- current server leaf;
- requested hostname covered;
- SNI hostname;
- system time;
- HTTPS listener;
- stale running Repeater.

A working HTTP route does not prove HTTPS trust is correct.

---

# 48. HTTPS Works but an HTTP Probe Returns 404

Some special project probe/support routes are intentionally HTTPS-only.

That result can be correct.

Ordinary exact known model routes use the current dual local HTTP/HTTPS ownership model where generated routing permits it.

Do not broaden a special restricted route solely because HTTP returned 404.

---

# 49. Ordinary Known Model HTTPS Works but HTTP Returns 404

For a current exact known model route, local HTTP and HTTPS should normally resolve to the same host/path owner.

Check:

- exact host;
- exact path;
- current generated Repeater;
- stale route state;
- whether the request is actually a special API/probe route rather than a model route.

Regenerate/restart if the runtime package is stale.

---

# 50. Range Request Returns 416

`416 Requested Range Not Satisfiable` means the requested byte range cannot be served from the current file.

Check:

- requested offsets;
- physical file size;
- whether the file is truncated;
- whether the requesting application cached stale size metadata.

Do not convert an invalid range into an arbitrary full-file response.

---

# 51. Certificate Installation Says CURRENT but HTTPS Still Fails

`CURRENT` refers to the managed trust-installation state.

HTTPS can still fail because of:

- wrong hostname resolution;
- stale/expired server leaf;
- SNI mismatch;
- wrong system time;
- stale Repeater process;
- application-specific trust behavior.

Separate:

```text
trust-store state
```

from:

```text
complete TLS path
```

---

# 52. Root CA vs. Server Leaf Confusion

Current TLS architecture:

```text
Topaz Offline Root CA
      ↓ signs
server certificate
```

The Root CA is valid for up to approximately four hours.

The server leaf rotates approximately every 30 minutes.

Normal leaf rotation does **not** require reinstalling trust while the same Root CA remains current.

---

# 53. HTTPS Fails After Root CA Renewal

A new Root CA has a new trust identity.

For each client that needs the Repeater:

```text
use refreshed Client-CA package
      ↓
install new public Root CA
      ↓
retry HTTPS
```

A client trusting only the previous Root CA cannot validate a leaf signed by the new Root CA.

---

# 54. Windows UAC Was Cancelled

If UAC is cancelled during certificate/hosts setup:

```text
requested system change did not complete
```

The launcher should not treat it as successful.

Retry when ready to approve the intended system change.

---

# 55. Linux Launcher Says Do Not Run as Root

That is intentional.

Run:

```bash
bash "Topaz_Offline_Download_Creator_7.0.3.sh"
```

as the normal user.

The launcher requests `sudo` only when a narrow system operation requires it.

Do not start the entire launcher with:

```bash
sudo
```

---

# 56. Linux Says `sudo` Is Missing

If trust installation requires administrator rights but `sudo` is unavailable, the helper cannot complete its normal privilege handoff.

Use the platform's appropriate administrator mechanism or correct the system configuration.

Do not run an untrusted modified helper as root merely to suppress the check.

---

# 57. Unsupported Linux Trust-Store Layout

The current generated Client-CA helpers support common Debian/Ubuntu and Fedora/RHEL-family trust-store layouts.

If the distribution is outside the supported layouts:

```text
visible failure
```

is preferred over guessing a certificate directory.

Manual trust-store integration may require platform-specific work outside the generated helper's supported scope.

---

# 58. Certificate Removal Refuses to Delete

The current cleanup helpers authenticate managed certificate identity before removal.

A refusal can mean:

- certificate at the expected location is not a managed project certificate;
- bytes differ from authenticated history;
- trust-anchor path is unsafe;
- required platform utility is missing.

Do not replace the identity checks with a name-only deletion.

---

# 59. System Time Is Wrong

TLS certificate validity is time-dependent.

Wrong system time can produce:

- not-yet-valid certificate;
- apparently expired certificate;
- unexpected Root CA renewal;
- unexpected leaf rotation.

Correct system time before manually changing certificate policy.

---

# 60. Error.txt Appeared

That is not automatically a defect.

It can mean the application requested an approved resource not yet represented by current local state.

Normal workflow:

```text
preserve Error.txt
      ↓
stop/finish local test
      ↓
restore upstream name resolution if needed
      ↓
rerun Creator
      ↓
recover / reconcile
      ↓
Downloader if needed
      ↓
Verifier
      ↓
restart Repeater
      ↓
retest application
```

---

# 61. Error.txt Says `Not permitted`

The URL was recognized as an unresolved runtime observation but is not eligible for automatic recovery under current policy.

Reasons can include:

- host not permitted for unknown static-file recovery;
- unsupported scheme/path;
- unsupported extension/resource class;
- unsafe URL;
- policy restriction.

Do not manually promote it into trusted inventory.

---

# 62. Error.txt Becomes `REPORTED-REJECTED`

This is a handled outcome for an invalid route relationship, such as a known frozen path requested through the wrong owner route.

It means:

```text
request evaluated
      ↓
route relationship rejected
```

It does not mean a file download failed.

Do not re-add the rejected URL manually as a discovered alias.

---

# 63. Recovery of an HTTP Request Fails Because HTTPS Twin Is Unavailable

For first-time recovery, an observed local HTTP request does not establish trusted upstream bytes.

The Creator attempts the approved HTTPS relationship.

If that secure twin is unavailable:

```text
leave unresolved
```

Do not manually bootstrap the discovered digest from plaintext HTTP solely to close Error.txt.

---

# 64. Recovery Source Redirect Is Rejected

Redirects are policy-checked.

A redirect can be rejected for reasons such as:

- protocol downgrade;
- unapproved host;
- unsupported capability relationship;
- unsafe URL.

Do not use unrestricted redirect behavior to bypass the recovery policy.

---

# 65. Existing Recovered File Differs From New Alias Source

When a new source URL is proposed for an existing trusted recovered file, the Creator can download an isolated comparison candidate.

If the candidate differs:

```text
preserve existing trusted destination
      ↓
do not add alias
      ↓
leave request unresolved
```

This is a collision/provenance issue, not a reason to overwrite the existing file.

---

# 66. Recovery Says Found but Not Fixed

`Found` can mean:

- source found;
- bytes already exist;
- candidate downloaded.

`Fixed` requires the complete required recovery state.

Check:

- integrity;
- provenance;
- discovered manifest;
- Server Assets where required;
- report transition.

---

# 67. Recovery Committed but Error.txt Did Not Mark Fixed

A report update can fail after the physical/provenance state has already been committed.

Do not delete the recovered state and download again immediately.

Rerun the Creator.

It can validate the durable recovery baseline, reconcile state, and close the report on the next run.

---

# 68. Same Unknown Request Reappears After Recovery

Check:

- physical recovered file still matches its recorded identity;
- Discovered Inventory/Assets are valid;
- Server Assets is reconciled;
- Verifier passes;
- Repeater was regenerated/restarted;
- application request is actually the same host/path.

Repeated discovery often points to stale runtime state or incomplete reconciliation.

---

# 69. Recovery Keeps Looping Into the Repeater

Check the system hosts file.

If the target upstream hostname still maps to the local server, both normal acquisition and Creator recovery intentionally block it.

Temporarily restore upstream DNS before acquisition.

Do not solve this with `curl -k`, alternate plaintext URLs, or manual file injection.

---

# 70. Application Still Fails After Verifier PASS

A Verifier PASS proves current repository integrity under project rules.

It does not prove:

- every application feature was exercised;
- licensing/account services are offline;
- arbitrary cloud APIs are emulated;
- the application is using the local host mappings;
- current app cache/state is correct.

Next check:

```text
Repeater request log
      ↓
hostname / path / protocol
      ↓
known route vs unknown route
```

---

# 71. Application Works for One Model but Not Another

Different features can request different resources.

Trigger the failing feature and inspect the Repeater.

Possible outcomes:

```text
known route + file present
      ↓
serving/TLS/application issue
```

or:

```text
unknown approved request
      ↓
Error.txt recovery workflow
```

Do not conclude full compatibility from one successful model.

---

# 72. Application Never Reaches the Repeater

Focus on network routing first:

- hostname resolution;
- local/LAN IP;
- firewall;
- wrong running process;
- application cache;
- application using a different host.

Do not edit hashes or manifests when no request is reaching the server.

---

# 73. Wrong Host Appears to Serve a Route

Preserve:

- request log;
- Host header;
- HTTPS/SNI hostname;
- exact path;
- generated route state.

Host confusion is a routing defect.

Do not formalize it as an alias merely to make the request succeed.

---

# 74. Backup Restore Produces Failures

After restoring a backup:

```text
run current/matching Creator
      ↓
migrate/reconcile
      ↓
Downloader if required
      ↓
Verifier
      ↓
certificate/network check
      ↓
server test
```

A filesystem restore does not independently prove that all generated and manifest state matches.

---

# 75. After Changing Installation Selection

Run:

```text
Creator
      ↓
Downloader
      ↓
Verifier
```

A previous Verifier PASS described the old active requirement set.

The new selection establishes a new active repository requirement.

---

# 76. After Upgrading the Creator

Recommended:

```text
preserve verified old state
      ↓
run current Creator
      ↓
migration / reconciliation
      ↓
current Downloader
      ↓
current Verifier
      ↓
current Repeater test
```

Do not delete the known-good previous backup until the new state is verified.

---

# 77. Antivirus / Endpoint Protection Interference

Security software can sometimes:

- lock generated scripts;
- delay large-file writes;
- quarantine generated files;
- interfere with rename/promotion;
- scan multi-GB model files aggressively.

If this is demonstrably the cause, use the narrowest appropriate local configuration change.

Do not globally disable endpoint protection as the default troubleshooting step.

Always rerun the Verifier after any interrupted/blocked write.

---

# 78. Do Not Use `curl -k` as a TLS Fix

`-k` disables normal certificate verification.

It can hide:

- wrong Root CA;
- wrong hostname;
- stale leaf;
- SNI mismatch.

Fix the trust/hostname problem instead.

A diagnostic experiment should not become the permanent project configuration.

---

# 79. Do Not Edit Expected SHA-256

If current bytes fail the expected hash:

```text
repair bytes
```

not:

```text
change expectation
```

Changing a frozen expected SHA-256 to match corrupted/unknown bytes reverses the integrity model.

---

# 80. Do Not Delete Error.txt to Make Recovery "Pass"

Deleting the report removes evidence.

It does not establish:

- recovered bytes;
- provenance;
- discovered state;
- Server Assets;
- verification.

Resolve or intentionally classify the underlying entry.

---

# 81. Do Not Run Everything as Administrator/root

Normal runtime should use least privilege.

Administrator/root rights are reserved for narrow operations such as:

- trust-store changes;
- hosts-file/system network setup.

Running the whole project elevated can hide permission mistakes and increases the impact of an unrelated failure.

---

# 82. Do Not Manually Expose the Whole Mirror

If a known file is returning 404, do not replace explicit route ownership with generic directory serving.

That would convert:

```text
explicit known routes
```

into:

```text
every physical file is web-accessible
```

Fix the route/inventory relationship instead.

---

# 83. Do Not Mix Generated Releases

A common difficult-to-diagnose state is:

```text
current Creator
+
older Config
+
newer Manifests
+
stale launcher
```

Regenerate the package from the intended Creator.

Then run the Verifier.

---

# 84. Useful Diagnostic Commands — Windows

Check current location:

```powershell
Get-Location
```

List files:

```powershell
Get-ChildItem
```

Check Python:

```powershell
py -3 --version
```

Check hostname resolution:

```powershell
Resolve-DnsName models.topazlabs.com
```

Inspect active hosts file:

```powershell
Get-Content "$env:SystemRoot\System32\drivers\etc\hosts"
```

Use these to collect evidence before modifying state.

---

# 85. Useful Diagnostic Commands — Linux / macOS

Current directory:

```bash
pwd
```

Files:

```bash
ls -la
```

Python:

```bash
python3 --version
```

Hosts file:

```bash
cat /etc/hosts
```

Name resolution can be checked with the platform's available resolver utilities.

Avoid installing unrelated packages solely for a diagnostic if equivalent local tools already exist.

---

# 86. Minimum Evidence for a Useful Bug Report

Include:

```text
Operating system:
Python version:
Creator version/build:
Command run:
Exit code:
Exact error:
Relevant URL/host:
Downloader result:
Verifier result:
Repeater behavior:
Error.txt entry:
Recent selection/recovery/change:
```

For integrity failures also include:

```text
expected size/hash
actual size/hash
relative path
```

Do not include passwords, authentication tokens, private keys, or unrelated sensitive request data.

---

# 87. Healthy Baseline

A healthy operating state is:

```text
Creator generation/reconciliation complete
        ↓
Downloader complete
        ↓
Verifier PASS
        ↓
certificate/trust state current
        ↓
hosts/network routing correct
        ↓
Repeater test PASS
        ↓
no unresolved recovery state
```

That is also the preferred point for a trusted backup.

---

# 88. Troubleshooting Principles

```text
Identify the failing layer first.
```

```text
Preserve evidence before cleanup.
```

```text
Missing is different from corrupt.
```

```text
Physical file existence is different from manifest trust.
```

```text
TLS trust is different from repository integrity.
```

```text
Local routing is different from upstream acquisition.
```

```text
Found is different from Fixed.
```

```text
A safe visible failure is better than a false success.
```

```text
Rerun the Verifier after repair, recovery, migration, or restore.
```

---

# 89. Failure → Primary Tool

| Failure class | Primary response |
| --- | --- |
| Python / invocation | Fix interpreter or command |
| Creator generation | Creator / directory-state correction |
| Wrong install selection | Creator |
| Missing/invalid selected file | Downloader |
| SHA-256 mismatch | Downloader repair → Verifier |
| Frozen manifest failure | Creator / matching-state restore |
| Dynamic manifest inconsistency | Creator reconciliation |
| Repository verification | Verifier |
| Certificate/trust failure | Generated launcher / certificate helper |
| DNS/hosts problem | Generated network setup / hosts correction |
| Local serving problem | Repeater + route evidence |
| Unknown approved request | Error.txt → Creator recovery |
| Recovery state mismatch | Creator reconciliation → Verifier |

---

# 90. Where to Go Next

The next page documents release/developer validation and the consolidated self-test:

**[16. Testing & Self-Test](Testing-and-Self-Test)**

Related pages:

- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Command-Line Reference](Command-Line-Reference)**

---

## Previous Page

**[14. Command-Line Reference](Command-Line-Reference)**

## Next Page

**[16. Testing & Self-Test](Testing-and-Self-Test)**
