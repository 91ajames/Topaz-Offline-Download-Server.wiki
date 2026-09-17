# Offline Download Creator

> The **Offline Download Creator** is the build and regeneration engine for the **Topaz Offline Download Server**. It generates the Downloader, SHA-256 Verifier, HTTPS Server / Repeater, manifests, platform helpers, certificate helpers, embedded support files, and the other configuration required by the offline repository.

For the full system design, see **[Architecture / How It Works](Architecture-and-How-It-Works)**.

---

# 1. Current Documentation Baseline

This page documents the Creator behavior used by the current project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The exact source filename can include additional development or release-candidate text during engineering work, but the public documentation should identify the stable project release by version and build.

Example release-style filename:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

---

# 2. What the Creator Does

The Creator is the program that turns the project source into a usable offline-server package.

At a high level:

```text
Creator source
     │
     ▼
Generate configuration
     │
     ├── Downloader
     ├── SHA-256 Verifier
     ├── HTTPS Server / Repeater
     ├── manifests
     ├── platform launchers
     ├── certificate helpers
     ├── embedded resources
     └── support/report files
             │
             ▼
      Validate generated package
             │
             ▼
      Ready for repository build
```

The Creator should normally be the **first program run** when installing or updating the project.

---

# 3. Why the Creator Exists

The project could have shipped the Downloader, Verifier, Repeater, and manifests as unrelated files.

Instead, the Creator generates them as one coordinated package.

This provides several advantages:

- all generated programs come from the same release;
- manifest formats remain synchronized with the programs that read them;
- platform helpers match the current server behavior;
- embedded resources remain consistent with the current build;
- migration and recovery logic can run before regeneration;
- the project can validate its own generated artifacts;
- upgrades can preserve valid repository state while replacing generated code.

Conceptually:

```text
One Creator release
      ↓
One coordinated generated state
```

rather than:

```text
random Downloader version
+
random Verifier version
+
random Repeater version
+
random manifest version
```

---

# 4. Creator Responsibilities

The Creator is responsible for several major areas.

## Package generation

It generates the executable Python tools used by the rest of the project.

## Manifest generation

It writes the current inventory and manifest state used by the Downloader, Verifier, and Repeater.

## Migration

It preserves and reconciles compatible state from an existing installation when the Creator is rerun.

## Recovery integration

It can process unresolved runtime discovery information and incorporate valid recovered assets into the generated state.

## Platform integration

It creates Windows, Linux, and macOS launchers or helper files needed for certificate and server operation.

## Self-test

It validates important generated behaviors before the package is considered complete.

---

# 5. Normal User Workflow

For a normal installation:

```text
Download / copy Creator
       ↓
Place Creator in TopazServer directory
       ↓
Run Creator
       ↓
Generated project package appears
       ↓
Run Downloader
       ↓
Run SHA-256 Verifier
       ↓
Start Server Repeater
```

For a normal project update:

```text
Existing verified repository
       ↓
New Creator release
       ↓
Run new Creator
       ↓
Migration / reconciliation
       ↓
Generate new project package
       ↓
Run Downloader
       ↓
Run Verifier
       ↓
Retest Server Repeater
```

---

# 6. Running the Creator

The Creator is a Python program.

## Windows

Open PowerShell in the server directory:

```powershell
cd C:\TopazServer
```

Then run:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

If the Python launcher is not installed but `python` is available:

```powershell
python ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

## Linux

```bash
cd /path/to/TopazServer
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

## macOS

```bash
cd /path/to/TopazServer
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

# 7. PowerShell Filename Note

Creator filenames contain parentheses around the build number.

For example:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

In PowerShell, run the file through Python with the path quoted:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Do not rely on directly entering:

```powershell
.\Topaz_Offline_Download_Creator-7.0.3(262).py
```

because PowerShell may parse the parentheses as part of its own command syntax.

---

# 8. Generated Core Programs

A successful Creator run generates the three primary runtime tools.

## Downloader

```text
Topaz_Offline_Download_Creator_Downloader.py
```

Purpose:

- acquire known assets;
- validate existing assets;
- repair missing or invalid assets;
- process integrity-aware download behavior;
- write download and repair reports.

See **[Downloader](Downloader)**.

---

## SHA-256 Verifier

```text
Topaz_Offline_Download_Creator_SHA256_Verifier.py
```

Purpose:

- independently verify the repository;
- check authoritative SHA-256 values;
- validate expected sizes;
- verify manifest relationships;
- detect missing or inconsistent state.

See **[SHA-256 Verifier](SHA-256-Verifier)**.

---

## HTTPS Server / Repeater

```text
Topaz_Offline_Download_Creator_Server_Repeater.py
```

Purpose:

- serve local repository assets;
- handle Topaz hostnames;
- provide HTTP/HTTPS routes;
- handle TLS/SNI behavior;
- record unresolved approved requests for later recovery.

See **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 9. Generated Programs Are a Matched Set

The generated programs should normally be kept together.

Do not intentionally mix:

```text
Downloader from Build A
Verifier from Build B
Repeater from Build C
manifests from Build D
```

unless you are performing a controlled developer test.

The generated files can share assumptions about:

- manifest format;
- local paths;
- report names;
- integrity rules;
- recovery behavior;
- route ownership;
- embedded resources;
- certificate behavior.

For end users:

> Regenerate the complete package with the current Creator instead of manually replacing individual generated tools with files from another release.

---

# 10. Generated Directory Structure

The exact installation can contain additional files, but conceptually the Creator builds a structure similar to:

```text
<TopazServer>\
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
├── Config\
│   ├── Topaz_Offline_Download_Creator_Downloader.py
│   ├── Topaz_Offline_Download_Creator_SHA256_Verifier.py
│   ├── Topaz_Offline_Download_Creator_Server_Repeater.py
│   ├── manifest / inventory files
│   ├── generated platform helpers
│   └── generated reports / state
│
├── Certs\
│   ├── generated certificate material
│   └── removal / management helpers
│
└── mirrored Topaz host / asset directories
```

See **[Directory Structure](Directory-Structure)** for the complete layout.

---

# 11. Manifest Generation

The Creator is responsible for writing the current manifest state used by the rest of the project.

The main manifest roles include:

```text
Manifest Index
Server Assets
Discovered Assets
```

These files are not merely documentation.

They are operational data used to determine:

- what assets are known;
- where they belong;
- what integrity metadata is available;
- what the Repeater may serve;
- what the Verifier should expect;
- what recovered state must be preserved.

---

# 12. Server Assets Generation

The Server Assets state represents known assets available to the local serving architecture.

A generated record can describe information such as:

- hostname;
- URL;
- local path;
- expected size;
- SHA-256;
- alias relationships;
- provenance;
- application association.

The Server Repeater depends on this structured state to resolve incoming requests.

---

# 13. Discovered Assets Generation

Discovered Assets preserve valid state learned through runtime discovery and recovery.

This is necessary because not every useful asset can always be predicted in the original embedded inventory.

Conceptually:

```text
Original inventory
        +
Recovered discovered state
        ↓
Current generated project state
```

The Creator should not discard a valid discovered asset merely because that asset was not part of the original embedded inventory.

---

# 14. Manifest Index Generation

The Manifest Index acts as an integrity-aware reference point for the manifest set.

The Creator writes the expected generated manifest state so later tools can determine whether they are reading the intended files.

The index helps protect against:

- stale manifests;
- accidental edits;
- unexpected replacements;
- mismatched generated state.

The exact index format is covered on **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**.

---

# 15. Embedded Resources

The Creator includes some resources directly in the generated package.

These are useful for:

- self-test;
- local route testing;
- controlled support behavior;
- verifying that the local server path works without relying on a large external model.

Examples include:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

The Downloader test resource contains controlled test text used by the project to exercise expected serving/download behavior.

Embedded resources should be generated by the Creator rather than manually recreated.

---

# 16. Why Embedded Test Resources Matter

An embedded test resource lets the project answer:

```text
Did the local route work?
```

without also depending on:

```text
Was a large upstream model available?
```

This separates two failure domains.

For example:

```text
Embedded local test passes
        +
remote model download fails
        =
server path may be healthy
while upstream retrieval is not
```

That distinction makes troubleshooting easier.

---

# 17. Creator Self-Test

The Creator performs self-test behavior before the generated package is considered complete.

The self-test is intended to validate important assumptions such as:

- generated files are syntactically valid;
- embedded routes behave as expected;
- Downloader logic handles test data correctly;
- Verifier behavior matches the generated manifests;
- expected invalid data is rejected;
- generated programs remain mutually compatible.

A self-test is not limited to proving that valid inputs succeed.

It also checks whether invalid inputs fail correctly.

---

# 18. Expected REJECTED Behavior

Some self-test operations intentionally provide invalid content.

The correct result is:

```text
Invalid test file
       ↓
Integrity check
       ↓
REJECTED
       ↓
Self-test PASS
```

Therefore:

```text
REJECTED
```

does not automatically mean the Creator failed.

The surrounding self-test context determines whether rejection was expected.

An expected rejection proves that the generated integrity logic did **not** accept data that should have been refused.

---

# 19. Generated Artifact Validation

A successful Creator run should validate more than the Creator source itself.

The generated package matters.

Important generated artifacts can include:

- Downloader;
- Verifier;
- Repeater;
- platform launchers;
- manifests;
- support resources;
- certificate helpers.

The Creator self-test helps ensure that these outputs remain compatible with the current build.

---

# 20. Creator Reruns

The Creator is designed to be rerun.

A rerun may be needed when:

- installing a new Creator release;
- processing newly discovered resources;
- repairing generated configuration;
- migrating previous state;
- regenerating helpers;
- rebuilding the generated programs.

A rerun should not require deleting the existing repository first.

In normal operation:

```text
Existing valid files
        ↓
Creator rerun
        ↓
preserve compatible state
        ↓
generate current package
```

---

# 21. State Preservation

One of the Creator's important jobs is preserving valid state that exists outside the original embedded inventory.

This can include:

- discovered assets;
- recovered source information;
- integrity metadata;
- valid Server Assets entries;
- recovery provenance.

The goal is:

```text
new Creator release
      ≠
erase everything learned previously
```

A useful offline repository becomes more complete over time, so valid learned state should survive regeneration.

---

# 22. Migration

Migration refers to converting or carrying forward state from an earlier Creator-generated installation into the current generated format.

Migration can be required when:

- manifest structure changes;
- generated fields change;
- discovery records evolve;
- server records gain new integrity information;
- a later release introduces stronger reconciliation rules.

The Creator should migrate only state that remains compatible and trustworthy.

---

# 23. Reconciliation

Migration and recovery can leave information originating from different times.

Reconciliation ensures those records agree.

Conceptually:

```text
Current embedded inventory
        +
Previous Server Assets
        +
Previous Discovered Assets
        +
Recovered runtime state
        ↓
Reconciliation
        ↓
Current consistent generated manifests
```

A record that exists in only one related manifest may indicate incomplete state and should not automatically be treated as a finished recovery.

---

# 24. Recovery Integration

The Creator is also part of the dynamic recovery workflow.

When the Server Repeater encounters an unresolved approved request, it can write:

```text
Topaz_Offline_Download_Creator_Error.txt
```

On a later Creator run, the recovery system can process the unresolved information.

High-level flow:

```text
Repeater
   │
   ▼
Error.txt
   │
   ▼
Creator rerun
   │
   ▼
Recovery analysis
   │
   ▼
Candidate asset retrieval
   │
   ▼
Integrity / provenance
   │
   ▼
Manifest updates
   │
   ▼
Reconciliation
```

See **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**.

---

# 25. Recovery Is Not Just File Retrieval

A Creator recovery should not be considered complete merely because bytes were downloaded.

A complete recovery may require:

- a trusted or approved source;
- a stable local identity;
- measured size;
- SHA-256;
- source provenance;
- Discovered Assets update;
- Server Assets update;
- reconciliation between related records;
- clearing the unresolved error state only after success.

Therefore:

```text
download succeeded
       ≠
recovery fully committed
```

---

# 26. Recovered Discovery Sources

The Creator can preserve where a recovered asset came from.

This matters when a request originally appeared through one transport or alias but the trusted retrieval path used another source.

For example:

```text
Application-facing HTTP URL
        │
        ▼
Known HTTPS twin
        │
        ▼
HTTPS used for recovery
        │
        ▼
Original request alias preserved
```

The application can still be served through its expected local request identity without weakening recovery trust unnecessarily.

---

# 27. HTTP-to-HTTPS Recovery Preference

When an approved HTTPS equivalent exists, the project can prefer HTTPS for recovery.

This keeps two concepts separate:

```text
what URL the application originally requested
```

and:

```text
what source the Creator trusted to retrieve the bytes
```

That distinction is especially useful for legacy applications.

---

# 28. Partial-File Safety During Recovery

The Creator and generated Downloader must not accidentally construct a trusted final asset from incompatible partial sources.

Unsafe conceptual behavior:

```text
partial bytes from old HTTP attempt
        +
remaining bytes from HTTPS attempt
        ↓
final file incorrectly treated as HTTPS-derived
```

A valid recovery path must preserve source boundaries.

When provenance changes in a way that makes a partial unsafe to resume, the safer action is to replace or restart the transfer rather than mix origins.

---

# 29. Authoritative Integrity Data

The Creator can embed or generate authoritative integrity information for known assets.

Where available, this can include:

```text
expected size
expected SHA-256
```

The generated Downloader and Verifier use this information independently.

The Creator therefore acts as the source of the integrity expectations, while:

```text
Downloader applies them during acquisition
Verifier applies them during independent validation
```

---

# 30. ZIP Validation Policy

Some resources are ZIP archives.

When authoritative SHA-256 exists, the hash is the stronger integrity authority.

Therefore:

```text
authoritative SHA-256 present
        ↓
cryptographic hash is primary validation
```

ZIP content inspection is mainly useful where no authoritative hash exists.

This avoids redundant scanning of large archives when stronger integrity metadata is already available.

---

# 31. Supplemental Assets

The Creator can carry supplemental resources that are not necessarily discovered through ordinary application traffic.

Examples can include support archives or runtime packages required by particular application/model families.

Such assets should be represented with the strongest available integrity metadata.

Where an authoritative SHA-256 is known, that value should be preserved in the generated inventory.

---

# 32. Missing Known Resources

A Creator run can generate the expected inventory even if a physical repository file is not yet present.

The Creator describes what should exist.

The Downloader then attempts to acquire it.

Conceptually:

```text
Creator:
"this asset belongs in the repository"

Downloader:
"obtain or repair it"

Verifier:
"confirm the final repository matches"
```

This separation prevents the Creator from being responsible for every large asset transfer.

---

# 33. Reports Generated or Referenced by the Creator

The project can produce reports describing repository and recovery state.

Examples include:

- error/discovery reports;
- repair reports;
- SHA-256 repair data;
- manifest summaries;
- generated inventory summaries.

Exact filenames may vary by release and role.

Reports should be treated as diagnostic or workflow artifacts, not as substitutes for the manifests themselves.

---

# 34. Error Report Handling

The recovery error file is:

```text
Topaz_Offline_Download_Creator_Error.txt
```

The Creator may read this file during recovery processing.

Important rule:

> Do not manually delete or mark an unresolved item fixed before the Creator has successfully completed the corresponding recovery and reconciliation work.

An unresolved request should remain visible until the project can establish a consistent result.

---

# 35. Creator Output Messages

The Creator output is intended to make generation state visible.

Depending on the current build, the console can report areas such as:

- generated programs;
- embedded resources;
- manifest/database validation;
- expected rejection tests;
- self-test results;
- recovery activity;
- migration activity;
- final pass/fail state.

The exact wording can evolve between releases.

The important distinction is between:

```text
normal informational output
```

and:

```text
final unresolved failure
```

---

# 36. What Counts as a Successful Creator Run

A successful Creator run should end with a coherent generated package.

At minimum, you should be able to establish that:

- the generated programs exist;
- required manifests were written;
- embedded resources were produced;
- self-test completed successfully;
- expected invalid test inputs were rejected;
- no unresolved generation failure remains.

After that, the repository still needs the Downloader and Verifier stages.

Creator success alone does **not** mean the entire model repository is complete.

---

# 37. Creator Success vs. Repository Success

These are different states.

```text
Creator PASS
```

means:

```text
the project package was generated successfully
```

It does not necessarily mean:

```text
every required model file already exists
```

The complete process is:

```text
Creator PASS
     ↓
Downloader completes
     ↓
Verifier PASS
     ↓
Repository ready
```

---

# 38. Generated Platform Helpers

The Creator generates platform-specific helpers so OS-specific operations do not have to be hard-coded into the user's manual setup process.

These can include helpers for:

- Windows;
- Linux;
- macOS.

Platform helpers can coordinate:

- certificate preflight;
- certificate installation;
- certificate removal;
- network/hosts setup;
- server startup.

---

# 39. Windows Helpers

Windows helpers can use:

- batch files;
- PowerShell;
- UAC elevation where required.

A Windows launcher should be run by Windows, not passed to Python.

Example:

```powershell
.\Topaz_Offline_Download_Creator_Server_Repeater.bat
```

The exact generated filename can vary by release.

---

# 40. Linux Helpers

Linux helpers can perform system-specific actions such as:

- trust-store installation;
- host setup;
- controlled privilege elevation;
- launching the Repeater.

The expected privilege model is:

```text
normal user operation
        +
sudo only when a system-level change requires it
```

The entire server should not need to run permanently as root.

---

# 41. macOS Helpers

macOS helpers can coordinate:

- local certificate handling;
- system trust authorization;
- hosts/network setup;
- Repeater startup.

Generated `.command` files may be used where appropriate.

---

# 42. Certificate Generation Relationship

The Creator generates the supporting server/certificate logic, while the actual active certificate lifecycle is tied to server operation.

Conceptually:

```text
Creator
   ↓
generates certificate-capable Repeater/helpers
   ↓
Server startup
   ↓
check current certificate
   ↓
generate/rotate when required
```

This avoids treating the Creator run itself as the only point where certificate state can be maintained.

See **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**.

---

# 43. Certificate Rotation

The server uses short-lived local certificate behavior rather than assuming one permanent certificate will remain valid indefinitely.

The runtime logic can:

- check whether the current certificate is still valid;
- generate a replacement when required;
- offer installation;
- verify local trust state.

The Creator must generate Repeater/helper code that understands the current certificate policy.

---

# 44. Route Ownership Generation

The Creator embeds the current server route definitions into the generated Repeater.

Routes may differ by:

- HTTP vs. HTTPS;
- hostname;
- application generation;
- embedded local resource;
- model path;
- alias.

A route intended to be HTTPS-only should remain owned by the HTTPS path.

Generation should not accidentally collapse distinct routes into one generic handler.

---

# 45. SNI-Aware Server Generation

The generated Repeater must preserve the relationship between an incoming TLS connection and the requested hostname.

The Creator therefore generates the current SNI-aware server implementation.

This is important because one local server can answer several Topaz hostnames.

Conceptually:

```text
TLS connection A → models.topazlabs.com
TLS connection B → image-models.topazlabs.com
```

Each connection must retain its own hostname context.

---

# 46. Local Test Routes

The Creator can generate local test routes so critical server behavior can be tested without relying entirely on live Topaz infrastructure.

These routes can validate:

- local HTTP/HTTPS serving;
- route ownership;
- Downloader behavior;
- rejection behavior;
- certificate handling.

Local test resources are intentionally small so they can be exercised quickly.

---

# 47. Rerunning After a Clean Installation

Once the project is installed and verified, rerunning the Creator should be a controlled maintenance operation.

Recommended sequence:

```text
Known-good repository
      ↓
Back up if desired
      ↓
Run current Creator
      ↓
Review migration/recovery output
      ↓
Run Downloader
      ↓
Run Verifier
      ↓
Retest Repeater
```

Do not delete the repository merely because the Creator is being rerun.

---

# 48. Rerunning After Discovery

If `Topaz_Offline_Download_Creator_Error.txt` contains a newly discovered approved request:

```text
Stop normal offline test
      ↓
Restore Internet access if required
      ↓
Run Creator
      ↓
Recovery process
      ↓
Run Downloader if required
      ↓
Run Verifier
      ↓
Restart Repeater
      ↓
Retest application
```

This is the intended dynamic-expansion workflow.

---

# 49. Rerunning After a Creator Upgrade

When moving from one stable Creator release to another:

1. preserve the existing repository;
2. keep the previous release until the new release is validated;
3. run the new Creator;
4. review its migration and self-test result;
5. run the new generated Downloader;
6. run the new generated Verifier;
7. start the new generated Repeater;
8. confirm application compatibility.

This makes the upgrade reversible if a problem is discovered.

---

# 50. Do Not Manually Edit Generated Python Unless Developing

For normal users, generated Python files should be treated as build artifacts.

Avoid editing:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

because the next Creator run will regenerate them.

If a code change is required, it should normally be made in the Creator source or its embedded generation templates so the complete generated package remains reproducible.

---

# 51. Do Not Manually Edit Manifests During Normal Use

Manual JSON edits can create inconsistencies between:

- Server Assets;
- Discovered Assets;
- Manifest Index;
- physical repository files;
- expected hashes;
- recovery state.

For ordinary operation, use:

```text
Creator
+
Downloader
+
Verifier
+
Recovery workflow
```

rather than manually patching manifest content.

---

# 52. Developer Changes Belong in the Creator

The Creator is the authoritative development source for generated program behavior.

If a developer changes:

- Downloader logic;
- Verifier logic;
- Repeater logic;
- route behavior;
- platform helpers;
- embedded files;

the corresponding change should be made in the Creator generation source so the output remains reproducible.

Editing only the generated artifact can create a one-off result that disappears on the next regeneration.

---

# 53. Generated Artifact Reproducibility

A strong release property is:

```text
same Creator source
+
same intended preserved state
        ↓
same generated program logic
```

Generated artifact comparisons are useful during release validation because they can reveal:

- accidental source changes;
- stale templates;
- duplicate function definitions;
- unexpected output drift.

This is primarily a developer/release-engineering concern, but it explains why the Creator owns the generated tools.

---

# 54. Safe Cleanup vs. Functional Change

During development, not every source change should alter generated behavior.

For example:

```text
remove dead Creator-only helper
```

can be a safe cleanup if:

- nothing references it;
- generated output remains unchanged;
- active migration/recovery logic is preserved.

By contrast:

```text
change recovery commit behavior
```

is a functional change and requires targeted regression testing.

Detailed release-engineering history belongs on **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**.

---

# 55. Creator Self-Test and Release Confidence

A Creator should not be considered release-ready based solely on:

```text
Python compiled successfully
```

Release confidence comes from multiple layers:

```text
source compiles
      ↓
generated artifacts created
      ↓
generated artifacts compile
      ↓
targeted integrity tests pass
      ↓
self-test passes
      ↓
full repository workflow passes
```

This layered approach helps prevent a syntactically valid Creator from generating a broken runtime package.

---

# 56. Build 262 Documentation Position

Build 262 is the current documentation baseline.

The wiki should describe:

```text
what the stable system does
```

rather than listing every development-test number on normal user pages.

Internal release-candidate history, test-number progression, defect investigations, and source-review notes should be kept primarily on:

**[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

This keeps the user-facing documentation readable while preserving the engineering record elsewhere.

---

# 57. Troubleshooting Creator Startup

## Python command not found

Windows:

```powershell
py --version
```

or:

```powershell
python --version
```

Linux/macOS:

```bash
python3 --version
```

If none of these commands works, Python must be installed or corrected before the Creator can run.

---

## PowerShell says the Creator name is not recognized

Use Python explicitly and quote the path:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

## Creator stops during generation

Preserve the full console output.

Do not immediately delete the partially generated configuration.

The error may reveal:

- permission problems;
- invalid path state;
- malformed preserved data;
- recovery inconsistency;
- missing dependency;
- generated-file failure.

See **[Troubleshooting](Troubleshooting)**.

---

# 58. Troubleshooting a Failed Self-Test

If the Creator self-test fails:

1. identify which test failed;
2. distinguish expected `REJECTED` behavior from an actual failure;
3. preserve console output;
4. do not assume the generated package is safe to use;
5. correct the underlying issue before proceeding to normal repository operation.

A self-test failure should not be bypassed merely because the generated Python files appear to exist.

---

# 59. Troubleshooting Migration

If an upgrade fails during migration or reconciliation:

- do not delete the old manifests immediately;
- preserve the previous known-good Creator;
- preserve the previous repository;
- preserve the error output;
- avoid manually marking recovered state fixed;
- compare the relevant Server Assets and Discovered Assets state.

Migration defects are state-consistency problems and should be treated carefully.

---

# 60. Troubleshooting Recovery

If the Creator cannot recover an unknown resource, possible causes include:

- the upstream asset no longer exists;
- the observed URL is no longer valid;
- redirect behavior changed;
- no acceptable HTTPS source exists;
- the retrieved bytes fail validation;
- the recovered record cannot be reconciled;
- the request is outside the approved recovery scope.

The error should remain unresolved until the recovery can be completed correctly.

---

# 61. Creator Maintenance Checklist

When maintaining a long-lived installation:

- [ ] Keep the current stable Creator source.
- [ ] Keep a backup of the last known-good repository.
- [ ] Regenerate tools with the current Creator rather than mixing versions.
- [ ] Preserve discovered/recovered state.
- [ ] Run the Downloader after relevant Creator changes.
- [ ] Run the Verifier after regeneration, recovery, or repair.
- [ ] Retest the Repeater after server/certificate changes.
- [ ] Preserve unresolved Error.txt entries.
- [ ] Avoid manual manifest edits during normal use.

---

# 62. Creator Release Checklist

For a new Creator release, the release process should establish that:

- [ ] Creator source compiles.
- [ ] Generated Downloader compiles.
- [ ] Generated Verifier compiles.
- [ ] Generated Repeater compiles.
- [ ] Required platform helpers are generated.
- [ ] Embedded resources are correct.
- [ ] Manifest generation succeeds.
- [ ] Migration/reconciliation tests pass.
- [ ] Recovery tests pass.
- [ ] Expected invalid inputs are rejected.
- [ ] Creator self-test passes.
- [ ] Downloader validation passes.
- [ ] Verifier validation passes.
- [ ] Repeater route/TLS tests pass.
- [ ] Full generated artifact set is internally consistent.

---

# 63. Creator Responsibility Summary

| Area | Creator Responsibility |
| --- | --- |
| **Downloader** | Generate the current download/repair program |
| **Verifier** | Generate the current independent integrity verifier |
| **Repeater** | Generate the current local HTTP/HTTPS server |
| **Manifest Index** | Generate the integrity-aware manifest reference state |
| **Server Assets** | Generate/reconcile server-visible asset state |
| **Discovered Assets** | Preserve/reconcile trusted discovered state |
| **Embedded Assets** | Install controlled local support/test resources |
| **Platform Helpers** | Generate Windows/Linux/macOS launch support |
| **Certificates** | Generate the logic/helpers used by the runtime certificate lifecycle |
| **Recovery** | Process unresolved approved requests and preserve provenance |
| **Migration** | Carry valid state forward between releases |
| **Self-Test** | Validate critical generated behavior before normal use |

---

# 64. Creator in One Diagram

```text
                           ┌──────────────────────────┐
                           │      Creator Source      │
                           └────────────┬─────────────┘
                                        │
                   ┌────────────────────┼────────────────────┐
                   │                    │                    │
                   ▼                    ▼                    ▼
          ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
          │ Embedded Known │   │ Previous Valid │   │ Recovery/Error │
          │   Inventory    │   │     State      │   │     State      │
          └───────┬────────┘   └───────┬────────┘   └───────┬────────┘
                  │                    │                    │
                  └────────────────────┼────────────────────┘
                                       ▼
                              ┌──────────────────┐
                              │ Reconcile/Migrate│
                              └────────┬─────────┘
                                       │
                                       ▼
                         ┌──────────────────────────┐
                         │ Generate Current Package │
                         └────────────┬─────────────┘
                                      │
          ┌───────────────────────────┼───────────────────────────┐
          │                           │                           │
          ▼                           ▼                           ▼
 ┌────────────────┐          ┌────────────────┐          ┌────────────────┐
 │   Downloader   │          │    Verifier    │          │    Repeater    │
 └────────────────┘          └────────────────┘          └────────────────┘
          │                           │                           │
          └───────────────────────────┼───────────────────────────┘
                                      ▼
                           ┌────────────────────┐
                           │ Manifests / Helpers│
                           └─────────┬──────────┘
                                     │
                                     ▼
                              ┌─────────────┐
                              │  Self-Test  │
                              └──────┬──────┘
                                     │
                                     ▼
                              Generated PASS
```

---

# 65. Where to Go Next

The next page documents the generated program that builds and repairs the physical repository:

**[6. Downloader](Downloader)**

Related pages:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**

## Next Page

**[6. Downloader](Downloader)**
