# Installation & Quick Start

> This page covers the normal first-time setup of the **Topaz Offline Download Server**, from running the Creator and choosing the required application versions through downloading, verification, local HTTPS setup, and the first application test.

For a project overview, see **[Home / Project Overview](Home)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

This page describes the normal user workflow for the current release.

The current Creator and the Downloader, Verifier, Repeater, manifests, and launchers it generates are intended to operate as one matched release set.

---

# 2. Installation Overview

A normal first-time installation follows this sequence:

```text
Creator
   ↓
Application/version selection
   ↓
Generated tools and manifests
   ↓
Downloader
   ↓
Selected offline repository
   ↓
SHA-256 Verifier
   ↓
Verified repository
   ↓
Repeater launcher
   ↓
Local HTTPS setup
   ↓
Network / hosts setup
   ↓
Repeater Server
   ↓
Topaz application test
   ↓
Recovery of any approved unknown assets
```

The important rule is:

> **Build and verify the selected repository before depending on it for offline model/resource serving.**

---

# 3. Before You Begin

You will need:

- a supported Windows, Linux, or macOS system;
- Python 3 capable of running the Creator and generated Python tools;
- Internet access for the initial repository build;
- enough free storage for the application/version groups you select;
- permission to install the local project Root CA when required;
- permission to configure local hostname routing when required;
- the current Creator release.

The selectable installation profile can reduce the amount of data required compared with downloading every preserved application generation.

---

# 4. Internet Access

Internet access is required when the project needs to retrieve upstream resources.

This normally includes:

- the first repository build;
- missing-file repair;
- replacement of an invalid file;
- recovery of a newly discovered resource;
- acquisition required after changing the selected application profile.

After the required resources have been downloaded and verified, normal model/resource delivery can occur from the local repository.

This does not make unrelated account, activation, licensing, update, or cloud services offline.

---

# 5. Choose a Permanent Project Location

Choose a stable parent directory for the project.

Examples:

```text
C:\TopazProject
```

or:

```text
/home/user/topaz-project
```

For this page, that directory is referred to as:

```text
<ProjectRoot>
```

Place the Creator source in this parent directory.

The Creator then generates the runtime repository beneath:

```text
<ProjectRoot>/TopazServer/
```

Keeping the complete project tree in a stable location simplifies preservation of:

- the Creator source;
- downloaded assets;
- manifests;
- generated programs;
- recovery state;
- certificates;
- reports;
- platform launchers.

Avoid manually separating `TopazServer/Config/`, `TopazServer/Manifests/`, `TopazServer/Mirror/`, or the certificate directories from the generated `TopazServer/` tree.

---

# 6. Place the Creator in the Project Directory

Place:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

in the chosen parent project directory.

Before the first run:

```text
<ProjectRoot>/
└── Topaz_Offline_Download_Creator-7.0.3(262).py
```

The Creator itself does **not** need to be placed inside an already-existing `TopazServer/` directory.

After generation, the layout becomes conceptually:

```text
<ProjectRoot>/
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
└── TopazServer/
    ├── Mirror/
    ├── Config/
    ├── Manifests/
    ├── Certs/
    ├── CA/
    ├── Client-CA/
    └── additional generated/runtime state
```

On Windows, quote the Creator filename because it contains parentheses.

---

# 7. Run the Creator

Run the Creator from its parent project directory.

## Windows

Example:

```powershell
cd C:\TopazProject
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

If the Python launcher is unavailable:

```powershell
python ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Do not attempt to run the `.py` filename directly in PowerShell without invoking Python.

## Linux / macOS

Example:

```bash
cd /path/to/topaz-project
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

The normal user run does not require developer self-test arguments.

After the Creator completes, the generated runtime programs and launchers are located beneath:

```text
<ProjectRoot>/TopazServer/Config/
```

The physical offline repository is located beneath:

```text
<ProjectRoot>/TopazServer/Mirror/
```

For the complete layout, see **[Directory Structure](Directory-Structure)**.

---

# 8. Application / Version Selection

Before downloading, the Creator asks which application families and versions are being installed.

The selection system lets the complete preserved inventory remain available without requiring every optional application generation to be downloaded.

The Creator currently supports selection among groups such as:

## Legacy

When legacy support is enabled, individual choices include:

- Gigapixel 8.4.4;
- Photo AI 4.0.1;
- Video AI 7.1.5;
- Sharpen 4.1.0.

## Current preserved application groups

Independent choices include:

- Gigapixel 1.3.1;
- Photo 1.6.1;
- Video.

For current Video, choose one of:

```text
1.6.1
```

or:

```text
1.7.0
```

The current Video selection is intentionally mutually exclusive.

---

# 9. Version Numbering Note

Do not infer chronological order only from the numeric version.

In particular:

> **Gigapixel 8.x belongs to the older pre-reset generation; Gigapixel 1.x is the later numbering line.**

The Creator labels older 8.x resources as legacy accordingly.

See **[Supported Applications & Versions](Supported-Applications-and-Versions)** for compatibility details.

---

# 10. Mandatory Project State

Some project state is not optional even when application groups are excluded.

The selection system keeps required dynamic state enabled for:

- Error.txt recovery;
- discovered inventory;
- discovered assets.

These are part of the repository architecture rather than optional application packages.

The installation profile therefore changes which optional assets are required without disabling recovery infrastructure.

---

# 11. Why Selection Matters

Without selection, preserving every supported generation can require a very large repository.

Selection allows:

```text
full preserved reference inventory
        ↓
choose only required application groups
        ↓
smaller active download requirement
```

The integrity standard does not change.

A selected file is still subject to the same size, SHA-256, manifest, and repository checks that apply when the full inventory is active.

---

# 12. Creator Generation

After selection, the Creator generates and reconciles the project package.

This includes the major generated programs:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

as well as:

- manifests;
- installation-selection state;
- platform launchers;
- certificate helpers;
- embedded resources;
- reports/configuration required by the current package.

Do not manually mix generated files from older builds.

---

# 13. Review Creator Completion

Before moving to the Downloader, confirm that the Creator completes without an unresolved fatal error.

The Creator validates generated state before normal use.

If generation fails:

```text
stop
↓
resolve Creator error
↓
rerun Creator
```

Do not continue by manually assembling missing generated files from another release.

---

# 14. Run the Downloader

The Downloader builds the physical repository required by the selected profile.

Use the generated Downloader or the generated platform launcher intended for the current package.

The Downloader handles:

- existing valid files;
- missing files;
- partial transfers;
- resume where allowed;
- repair;
- final validation;
- selected inventory requirements;
- recovered/discovered state where applicable.

A successful network transfer alone is not considered enough.

---

# 15. Let the Downloader Finish

During the initial build, large assets can require significant storage and transfer time.

Avoid:

- manually changing `.part` files;
- moving files while they are being written;
- manually replacing destination files;
- editing generated manifests during the download.

The Downloader now treats filesystem path and object identity as part of its integrity model.

Let it control its managed staging and promotion paths.

---

# 16. Interrupted Downloads

If the Downloader is interrupted, some eligible partial state can be preserved for later handling.

However:

```text
.part exists
      ≠
safe to resume
```

The Downloader decides whether a retained partial can be reused.

Hashless or incompatible partial state can be restarted instead.

Do not manually rename `.part` files into final assets.

---

# 17. Downloader Completion

At the end of the Downloader run, review unresolved results.

A useful state is:

```text
required selected files present
+
downloads/repairs complete
+
no unresolved fatal acquisition failure
```

If a file remains missing or invalid, resolve it before treating the repository as complete.

---

# 18. Run the SHA-256 Verifier

After the Downloader completes, run the generated Verifier.

Its purpose is independent confirmation of:

- expected files;
- selected inventory;
- file size;
- authoritative SHA-256 where available;
- Manifest Index integrity;
- Server Assets;
- Discovered Assets;
- cross-manifest relationships.

The Verifier should be run even when the Downloader reported success.

---

# 19. What a Verifier PASS Means

A clean Verifier result means the currently required repository state satisfies the current integrity and consistency rules.

It does not mean that every future application request is already represented.

A new application feature can still reveal an additional approved resource later.

---

# 20. Do Not Ignore Manifest Failures

A manifest failure is not equivalent to a missing model file.

If the Verifier rejects manifest state:

```text
do not manually edit expected hashes
do not force verification to continue
```

Instead:

```text
rerun matching Creator
        ↓
allow reconciliation
        ↓
run Downloader if needed
        ↓
rerun Verifier
```

---

# 21. Start the Repeater Using the Generated Launcher

After the repository verifies cleanly, use the platform launcher generated by the Creator.

Do not run a `.bat` file with Python.

Conceptually:

## Windows

Run the generated Windows Repeater launcher through Windows.

## Linux

Run the generated shell launcher.

## macOS

Run the generated `.command`/shell launcher appropriate to the package.

Use the actual generated filename in the current package rather than relying on an older copied launcher name.

---

# 22. Repeater Startup Stages

The generated launcher/server flow is organized conceptually as:

```text
[1/3] Local HTTPS Setup
[2/3] Network / Hosts Setup
[3/3] Repeater Server
```

The exact console wording can vary slightly.

These stages configure platform integration around the generated Repeater.

---

# 23. Current Certificate Model

The current release uses:

```text
Topaz Offline Root CA
        ↓
CA-signed local HTTPS server certificate
```

The Root CA is the local trust anchor.

The server certificate is a separate short-lived leaf certificate used by the Repeater.

---

# 24. Root CA Lifetime

The current Root CA is intentionally short-lived.

Its validity is up to approximately:

```text
4 hours
```

When that Root CA is renewed, the public Root CA must be trusted again on clients that need to connect to the Repeater.

Only the public Root CA certificate should be installed into a client trust store.

The Root CA private key remains server-side.

---

# 25. Server Certificate Rotation

The CA-signed server certificate remains much shorter-lived.

It rotates on approximately a:

```text
30-minute
```

policy.

The Repeater prepares current TLS material at startup and replaces the server certificate when required.

The rotating leaf is not intended to be imported into the trusted root store.

---

# 26. Certificate Installation Status

During Local HTTPS Setup, the Repeater reports certificate state such as:

```text
Certificate Installation (Local): REQUIRED
```

or:

```text
Certificate Installation (Local): CURRENT
```

`CURRENT` means the required local Root CA trust state is already present for the current CA.

A new/renewed Root CA can require installation again.

---

# 27. Certificate Consent and Elevation

The intended interaction is:

```text
ask user whether to install
        ↓
user chooses Yes
        ↓
request administrator/root authorization
        ↓
install trusted Root CA
        ↓
verify installation
```

The project should not request elevated privileges before the user agrees to the trust-store change.

---

# 28. Windows Certificate Setup

On Windows, certificate installation can trigger UAC.

If UAC is canceled:

```text
installation not complete
```

Retry the generated helper/launcher when ready.

Do not treat canceled elevation as a successful trust installation.

---

# 29. Linux Certificate Setup

On Linux:

```text
launcher starts as normal user
        ↓
asks whether certificate installation is desired
        ↓
sudo only after Yes
        ↓
trust-store update
        ↓
installation verification
        ↓
normal runtime
```

The Repeater should not remain unnecessarily root after privileged setup.

Supported trust-store integration depends on the Linux family and available system tools.

---

# 30. macOS Certificate Setup

On macOS, the generated setup can request administrator authorization to install the project Root CA into the appropriate system trust context.

After installation, allow the launcher to complete its verification before assuming HTTPS trust is ready.

---

# 31. Network / Hosts Setup

The Repeater needs supported Topaz hostnames to resolve to the local server.

The generated launcher handles the project's expected hostname-routing setup.

Typical known host families include:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

Use generated current routing state rather than maintaining a separate hand-written list when possible.

---

# 32. Start the Repeater

After certificate and hostname setup succeeds, the launcher starts the generated Server Repeater.

The Repeater:

- accepts known local application requests;
- maps approved host/path routes to repository resources;
- serves existing local assets;
- records approved unresolved requests;
- maintains host-aware HTTPS behavior.

Leave the Repeater running while testing the application.

---

# 33. First Application Test

Launch one of the application versions included in the selected profile.

Exercise representative model-dependent features.

Watch the Repeater output for:

- known requests served successfully;
- unresolved approved requests;
- unexpected hostname/path behavior;
- TLS failures;
- missing repository files.

A single application launch does not prove complete compatibility.

---

# 34. If the Application Requests an Unknown Resource

If an approved unknown request is recorded:

```text
application request
      ↓
Repeater records unresolved state
      ↓
stop/finish runtime test
      ↓
restore Internet access if needed
      ↓
rerun Creator
      ↓
recovery / reconciliation
      ↓
run Downloader if required
      ↓
run Verifier
      ↓
restart Repeater
      ↓
retest application
```

Do not manually mark the request fixed merely because a file was downloaded.

---

# 35. Found vs. Fixed

The project distinguishes:

```text
Found
```

from:

```text
Fixed
```

A source or file being found does not prove that:

- the file is valid;
- required manifests were updated;
- route ownership is correct;
- recovery was fully committed.

A recovery is complete only after the required state reconciles successfully.

---

# 36. Changing the Installed Application Profile

If you later add or change application/version groups:

```text
rerun Creator
        ↓
update selection
        ↓
regenerate/reconcile
        ↓
run Downloader
        ↓
run Verifier
        ↓
restart/retest Repeater
```

Do not assume files excluded by the old selection are already available.

---

# 37. Removing an Application from the Selection

Excluding an optional application group changes the active required inventory.

It does not mean you must immediately delete physical files that already exist.

Preserved repository files can remain useful for:

- later re-enabling the application;
- archival preservation;
- comparisons;
- recovery history.

Selection primarily controls current Downloader/Verifier requirements.

---

# 38. Backup After Setup

Do not create the primary trusted backup merely because the download finished.

A stronger backup point is:

```text
Downloader complete
        ↓
Verifier PASS
        ↓
server test PASS
        ↓
no unresolved recovery state
        ↓
backup
```

Back up the repository together with its generated metadata and tools.

---

# 39. What to Preserve

A complete preservation copy should include:

- the Creator;
- generated Downloader;
- generated Verifier;
- generated Repeater;
- platform launchers;
- manifests;
- Manifest Index;
- install-selection state;
- Server Assets;
- Discovered Assets;
- repository files;
- relevant reports/recovery state;
- certificate support state as appropriate.

The physical assets alone do not describe the complete repository relationship.

---

# 40. Repeated Use

After the initial setup, normal operation is much shorter:

```text
verify repository when appropriate
        ↓
start generated Repeater launcher
        ↓
confirm certificate/routing state
        ↓
run supported application
```

If an unknown request or integrity problem appears, return to the Creator/Downloader/Verifier workflow.

---

# 41. Common First-Setup Problems

## Python command not found

Verify Python is installed and use the platform-appropriate command:

```text
py
python
python3
```

## PowerShell splits the Creator filename

Use:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

because the filename contains parentheses.

## Downloader reports missing or failed resources

Keep Internet access available and review the reported asset. Rerun as appropriate.

## Verifier reports SHA-256 mismatch

Run the Downloader repair path, then rerun the Verifier.

Do not change the expected digest just to match the current file.

## HTTPS fails

Check:

- current Root CA trust;
- current server certificate;
- system time;
- SNI/hostname;
- hostname routing;
- whether the Repeater actually started.

## Application reaches the Internet instead of the local server

Check local hostname/hosts setup and restart the generated launcher if required.

---

# 42. Installation Success Checklist

A first-time setup is in a strong state when:

- [ ] Creator completed successfully.
- [ ] Intended application/version profile was selected.
- [ ] Generated package belongs to the same release.
- [ ] Downloader completed required selected assets.
- [ ] No required download remains unresolved.
- [ ] Verifier reports a clean final repository.
- [ ] Local Root CA trust is current.
- [ ] Server certificate is current.
- [ ] Hostname routing points supported requests to the Repeater.
- [ ] Repeater starts successfully.
- [ ] Representative application resource requests are served locally.
- [ ] Any approved unknown requests have been processed.
- [ ] Verifier was rerun after any recovery.
- [ ] Server test passes.
- [ ] No unresolved recovery state remains.

---

# 43. Do Not Mix Release Components

Avoid combinations such as:

```text
current Creator
+
older Downloader
+
different Verifier
+
stale manifests
```

If there is uncertainty, rerun the current Creator and regenerate the matched package.

---

# 44. Security Cleanup

The generated server displays guidance regarding removal of the Topaz Offline Root CA when the trusted local-server setup is no longer needed.

If Client-CA trust was installed on additional computers, use the matching generated removal helper on those systems as appropriate.

Do not leave unnecessary trust anchors installed indefinitely after the environment is retired.

---

# 45. Next Steps

For a deeper explanation of how requests, manifests, downloads, recovery, and serving fit together, continue to:

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**

For exact application/version compatibility:

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**

For setup problems:

**[15. Troubleshooting](Troubleshooting)**

---

## Previous Page

**[1. Home / Project Overview](Home)**

## Next Page

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**
