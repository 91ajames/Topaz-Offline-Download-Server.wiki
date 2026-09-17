# Installation & Quick Start

> This page covers the normal first-time setup of the **Topaz Offline Download Server**, from running the Creator to verifying the repository and starting the local HTTPS server.

For a system overview, see **[Home](Home)**.

---

## Overview

A normal first-time installation follows this sequence:

```text
Creator
   ↓
Generated tools and manifests
   ↓
Downloader
   ↓
Complete offline repository
   ↓
SHA-256 Verifier
   ↓
Verified repository
   ↓
Certificate / HTTPS setup
   ↓
Network / hosts setup
   ↓
Server Repeater
   ↓
Topaz application test
   ↓
Recovery of any previously unknown assets
```

The important rule is:

> **Build and verify the repository before depending on it for offline operation.**

The local server can only serve resources that are present in the repository or that have been successfully recovered.

---

# 1. Before You Begin

## Requirements

You will need:

- a supported Windows, Linux, or macOS system;
- Python 3 capable of running the Creator and generated Python tools;
- enough free storage for the Topaz model repository;
- Internet access during the initial download and any later recovery work;
- permission to install a local HTTPS certificate when requested;
- permission to configure local hostname routing or the system hosts file;
- the current release of the **Topaz Offline Download Creator**.

The initial repository can be large. Make sure the destination filesystem has sufficient free space before beginning.

---

## Internet Access

The **initial repository build requires Internet access** because the Downloader must retrieve the known Topaz assets.

Internet access may also be required later when:

- repairing a missing file;
- replacing a file that fails integrity validation;
- recovering a newly discovered asset;
- updating the repository after the Creator gains new inventory information.

Once the required assets are present, validated, and served locally, normal model delivery can occur from the offline repository.

This project does not replace unrelated Topaz services such as licensing or account services.

---

# 2. Choose the Server Location

Choose a permanent directory for the Topaz Offline Download Server.

For example:

```text
C:\TopazServer
```

or:

```text
/home/user/TopazServer
```

The exact path is your choice.

Avoid moving the repository unnecessarily after setup. A stable location makes it easier to preserve:

- generated configuration;
- manifests;
- downloaded models;
- certificates;
- logs;
- recovery records;
- platform launchers.

For the remainder of this page, the chosen directory is referred to as:

```text
<TopazServer>
```

---

# 3. Place the Creator in the Server Directory

Place the current Creator Python file in the server directory.

A release filename may look similar to:

```text
Topaz_Offline_Download_Creator-7.x.x(262).py
```

The exact version number and build number depend on the release you downloaded.

Example layout before the first run:

```text
<TopazServer>\
└── Topaz_Offline_Download_Creator-7.x.x(262).py
```

---

# 4. Run the Offline Download Creator

The Creator is the starting point for the entire system.

Its normal job is to:

- create the supporting directory structure;
- generate the Downloader;
- generate the SHA-256 Verifier;
- generate the HTTPS Server / Repeater;
- generate platform helpers and launchers;
- write the current manifests and inventory data;
- install embedded support resources;
- validate the generated package.

The normal end-user Creator run does **not** require developer-only test arguments.

---

## Windows

Open PowerShell or Command Prompt and change to the server directory.

Example:

```powershell
cd C:\TopazServer
```

Run the Creator through Python:

```powershell
py ".\Topaz_Offline_Download_Creator-7.x.x(262).py"
```

If `py` is not available but `python` is:

```powershell
python ".\Topaz_Offline_Download_Creator-7.x.x(262).py"
```

### Important PowerShell note

When the filename contains parentheses, do not try to run it as an unquoted command such as:

```powershell
.\Topaz_Offline_Download_Creator-7.x.x(262).py
```

PowerShell can interpret the parentheses as part of its own syntax.

Running the file through Python with the path in quotes avoids that problem:

```powershell
py ".\Topaz_Offline_Download_Creator-7.x.x(262).py"
```

---

## Linux

Change to the server directory:

```bash
cd /path/to/TopazServer
```

Run:

```bash
python3 "Topaz_Offline_Download_Creator-7.x.x(262).py"
```

---

## macOS

Change to the server directory:

```bash
cd /path/to/TopazServer
```

Run:

```bash
python3 "Topaz_Offline_Download_Creator-7.x.x(262).py"
```

---

# 5. Confirm the Generated Package

After a successful Creator run, the server directory should contain the generated project files and configuration.

The generated tools include:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

These are normally generated beneath the project's configuration area.

A typical conceptual layout is:

```text
<TopazServer>\
│
├── Topaz_Offline_Download_Creator-7.x.x(262).py
│
├── Config\
│   ├── Topaz_Offline_Download_Creator_Downloader.py
│   ├── Topaz_Offline_Download_Creator_SHA256_Verifier.py
│   ├── Topaz_Offline_Download_Creator_Server_Repeater.py
│   ├── manifests / inventory files
│   └── platform helpers
│
├── Certs\
│   └── certificate files and removal helpers
│
└── downloaded / mirrored Topaz resources
```

The exact generated layout may contain additional directories and files.

Do not remove generated manifests simply because they are not directly used by the Topaz application. They are part of the repository's integrity and recovery system.

For a complete layout, see **[Directory Structure](Directory-Structure)**.

---

# 6. Run the Downloader

The Downloader builds the actual offline repository.

Its responsibilities include:

- downloading known assets;
- checking existing files;
- validating authoritative file sizes where available;
- validating authoritative SHA-256 hashes where available;
- rejecting files that do not satisfy required integrity information;
- retrying recoverable failures;
- repairing missing or invalid files;
- preserving information needed by the later verification process.

The generated Downloader is intended to run standalone with no normal command-line arguments.

---

## Windows

From PowerShell:

```powershell
cd C:\TopazServer\Config
py ".\Topaz_Offline_Download_Creator_Downloader.py"
```

---

## Linux / macOS

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_Downloader.py"
```

---

## During the Initial Download

The first run may take a significant amount of time depending on:

- available bandwidth;
- selected inventory;
- disk speed;
- number of files already present;
- server response time;
- retry activity.

Let the Downloader finish and review its final summary.

A later rerun should not blindly redownload every valid file. Existing assets can be checked against the available integrity information and retained when they already satisfy the required state.

---

# 7. Understand Download Integrity

A completed transfer is not automatically considered a valid repository file.

The Downloader may have one or more authoritative properties for an asset:

```text
Expected filename
Expected URL
Expected size
Expected SHA-256
```

Where an authoritative SHA-256 exists, the file must match it before being accepted as the expected asset.

Conceptually:

```text
Download completed
       ↓
Size check
       ↓
SHA-256 check
       ↓
Integrity accepted
       ↓
File becomes usable repository content
```

A file that downloads successfully but fails the required integrity test is not equivalent to a valid repository asset.

For the detailed trust rules, see **[Integrity & Trust Model](Integrity-and-Trust-Model)**.

---

# 8. Run the SHA-256 Verifier

After the Downloader finishes, run the independent SHA-256 Verifier.

The Verifier is a separate check of the repository and its manifest relationships.

It should be run:

- after the initial download;
- after a major repair;
- after recovery of newly discovered assets;
- after manually restoring repository contents;
- before treating a repository backup as known-good.

The generated Verifier normally runs with no arguments.

---

## Windows

```powershell
cd C:\TopazServer\Config
py ".\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

## Linux / macOS

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_SHA256_Verifier.py"
```

---

## What a Successful Verification Means

A clean verification should establish that the repository and the currently pinned manifest information agree.

Depending on the release, the Verifier may report separate results for:

- manifest/database validation;
- physical files;
- SHA-256 integrity;
- discovered assets;
- cross-manifest consistency;
- missing resources;
- repaired resources.

Do not judge success from one line in the output alone.

Review the final summary and confirm that there are no unresolved integrity conflicts or required missing files.

Detailed Verifier output is documented on **[SHA-256 Verifier](SHA-256-Verifier)**.

---

# 9. Start with the Generated Platform Launcher

For normal use, prefer the generated platform launcher where available.

The launchers coordinate the local server setup in the expected order.

The setup is conceptually divided into:

```text
[1/3] Local HTTPS Setup
[2/3] Network / Hosts Setup
[3/3] Repeater Server
```

The generated launcher may prompt before beginning the server process.

Use the launcher appropriate for your platform:

- Windows: `.bat`
- Linux: `.sh`
- macOS: `.command`

### Windows note

A `.bat` file must be run by Windows / `cmd.exe`.

Do **not** run a `.bat` file through Python.

---

# 10. Local HTTPS Certificate Setup

The Server Repeater uses HTTPS because supported Topaz applications expect HTTPS endpoints.

The project therefore creates and uses a local certificate for the replacement server.

On the first run, the launcher or Server Repeater performs certificate preflight and may ask whether the certificate should be installed.

For example, the workflow is conceptually:

```text
Certificate status checked
        ↓
Install certificate now? (Y/N)
        ↓
Y
        ↓
Operating-system trust installation
        ↓
Local certificate installation verified
```

---

## Windows Certificate Installation

Windows may display a User Account Control prompt when certificate installation requires elevation.

Approve the elevation only when you intentionally requested certificate installation.

Once the correct certificate is installed, later runs should recognize the existing current certificate rather than reinstalling it unnecessarily.

---

## Linux Certificate Installation

Normal server startup should not require running the entire Repeater as root.

Elevation is used only when required for operations such as installing the certificate into the system trust store.

The expected sequence is:

```text
Ask whether to install certificate
        ↓
User chooses Yes
        ↓
Request sudo only when needed
```

You should not need to start the entire server with `sudo` merely to operate the Repeater.

---

## macOS Certificate Installation

The platform launcher handles the macOS certificate workflow and may request administrator authorization when the local trust store must be modified.

---

## Certificate Removal

The generated certificate area contains managed removal helpers.

Use the project-provided removal helper when you intentionally want to remove the locally installed certificate.

See **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)** before manually deleting certificate material.

---

# 11. Configure Network / Hostname Routing

The Topaz application must send supported model requests to the local Server Repeater rather than to the original remote server.

The project can use local hostname routing so supported Topaz hostnames resolve to the local server.

Known Topaz infrastructure handled by the project has included:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

The exact host set is controlled by the current project data and may evolve.

Use the generated network / hosts setup rather than manually inventing hostname entries.

The server can be used for:

- the same local machine; or
- a configured local network / LAN installation where supported.

The correct local or LAN IPv4 address must be used for the selected setup.

For the detailed routing model, see **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 12. Start the Server Repeater

Once HTTPS and network setup are ready, start the Server Repeater.

The generated Repeater can also be run directly with no normal arguments.

---

## Windows

```powershell
cd C:\TopazServer\Config
py ".\Topaz_Offline_Download_Creator_Server_Repeater.py"
```

---

## Linux / macOS

```bash
cd /path/to/TopazServer/Config
python3 "Topaz_Offline_Download_Creator_Server_Repeater.py"
```

For normal operation, the generated platform launcher is preferred because it coordinates the surrounding setup.

---

## Server Startup

A normal startup should establish:

- local HTTP/HTTPS listeners as required by the current configuration;
- the current server certificate;
- hostname-specific HTTPS handling;
- local resource routes;
- access to the offline repository.

Keep the server window open while testing a Topaz application.

---

# 13. Test a Topaz Application

Once the server is running:

1. start a supported Topaz application;
2. select a feature that requires one or more AI models;
3. watch the Server Repeater output;
4. confirm that the expected model/resource requests are being served locally;
5. test multiple features if the application uses different model families.

The first test should be performed with a repository that has already passed verification.

---

## What You Want to See

A successful request should be resolved to an existing local resource and served by the Repeater.

Conceptually:

```text
Topaz application
      ↓
requests model URL
      ↓
hostname resolves locally
      ↓
Repeater receives request
      ↓
matching repository asset found
      ↓
local asset returned
```

The application should not need to redownload a model from the public Internet when the required validated asset is already available locally and its request is correctly routed to the Repeater.

---

# 14. Testing Offline Operation

After the repository is complete and local serving is confirmed, you may test model delivery without normal Internet access.

The purpose of this test is to confirm that the required model/resource requests are being satisfied from the local repository.

Do not confuse model delivery with unrelated application functionality.

A Topaz application may still have separate requirements involving:

- account sign-in;
- licensing;
- activation;
- update services;
- other Internet-backed features.

The Topaz Offline Download Server is not intended to bypass those services.

---

# 15. If the Application Requests an Unknown Asset

A major feature of the project is its ability to discover resources that were not part of the original known inventory.

If the Server Repeater receives an approved but unresolved resource request, it can record the problem in:

```text
Topaz_Offline_Download_Creator_Error.txt
```

This does not mean that the unknown asset should immediately be trusted.

The normal recovery workflow is:

```text
Unknown approved request
        ↓
Error.txt entry
        ↓
Stop / review as needed
        ↓
Restore Internet access
        ↓
Rerun the Creator
        ↓
Recovery attempt
        ↓
Validate recovered asset
        ↓
Update discovered/server state
        ↓
Rerun Downloader if needed
        ↓
Rerun SHA-256 Verifier
        ↓
Restart Repeater
        ↓
Retest application
```

When a reported resource is successfully recovered and reconciled, the error-report state can be updated to indicate that the previously reported item has been fixed.

Do not manually mark unresolved entries as fixed.

For the full process, see **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**.

---

# 16. Recovery Is More Than Downloading a File

The recovery system is deliberately stricter than:

```text
URL found
+
file downloaded
=
success
```

A proper recovery may need to establish:

- which URL was actually trusted;
- whether HTTPS was available;
- whether an original HTTP route is only an alias;
- the recovered file's SHA-256;
- the recovered file's size;
- its source/provenance;
- the appropriate discovered-asset record;
- the corresponding server inventory state;
- consistency between manifests.

This is why the recommended sequence after recovery includes running the Verifier again.

---

# 17. First-Run Success Checklist

Before considering the installation complete, verify all of the following:

- [ ] The Creator completed successfully.
- [ ] The generated Downloader exists.
- [ ] The generated SHA-256 Verifier exists.
- [ ] The generated Server Repeater exists.
- [ ] The Downloader completed the repository build.
- [ ] Required files are not reported as unresolved or corrupt.
- [ ] The SHA-256 Verifier completed without unresolved integrity conflicts.
- [ ] The local HTTPS certificate is current and trusted.
- [ ] Hostname routing points supported Topaz model hosts to the intended local/LAN server.
- [ ] The Server Repeater starts successfully.
- [ ] A supported Topaz application can request and receive an existing model locally.
- [ ] Any newly discovered resources have been processed through the recovery workflow.
- [ ] The repository was verified again after any recovery or repair.

If every applicable item is complete, the local model-serving environment is ready for normal use.

---

# 18. Recommended Backup Point

The best time to create a repository backup is after:

```text
Downloader completed
        +
Verifier passed
        +
Server test passed
        +
No unresolved recovery work
```

A backup taken at that point preserves a known-good repository state.

Back up the entire project structure rather than only the model files.

Important metadata may include:

- manifests;
- inventory information;
- discovered asset records;
- configuration;
- certificates;
- generated tools;
- reports;
- recovery state.

A pile of model files without the associated integrity metadata is less useful than a complete verified repository.

---

# 19. Updating the Project Later

When a new Creator release is available:

1. back up the current known-good repository;
2. place the new Creator in the server directory;
3. run the new Creator normally;
4. review its generated output and migration results;
5. run the Downloader;
6. allow any required new assets or repairs to complete;
7. run the SHA-256 Verifier;
8. start the current Server Repeater;
9. retest the supported Topaz applications.

Do not assume that a Creator update automatically means every model file must be downloaded again.

The current tools can distinguish existing valid repository content from content that is missing, changed, or requires repair.

---

# 20. Common First-Run Mistakes

## Running the Creator Filename Directly in PowerShell

Problem:

```powershell
.\Topaz_Offline_Download_Creator-7.x.x(262).py
```

A filename containing parentheses can be parsed incorrectly.

Use:

```powershell
py ".\Topaz_Offline_Download_Creator-7.x.x(262).py"
```

---

## Running a Windows BAT File Through Python

Incorrect:

```powershell
py launcher.bat
```

Correct:

```powershell
.\launcher.bat
```

or run it through Windows Command Prompt.

---

## Skipping the Verifier

The Downloader completing does not replace the independent verification step.

Run:

```text
Topaz_Offline_Download_Creator_SHA256_Verifier.py
```

before treating the repository as known-good.

---

## Treating an Unknown Download as Automatically Trusted

A successfully downloaded unknown file still needs to pass the project's recovery and trust process.

Do not manually place arbitrary files into the repository and assume the Repeater should accept them.

---

## Running the Entire Linux Server as Root

Normal Repeater operation should not require running the whole server with `sudo`.

Administrative privilege should be requested only for operations that actually require it, such as system certificate installation.

---

## Editing Generated Manifests by Hand

Manual manifest edits can create inconsistencies between:

- physical files;
- authoritative inventory;
- discovered inventory;
- server assets;
- integrity metadata.

Use the Creator and recovery workflow unless you are intentionally performing developer-level maintenance.

---

# 21. Normal Day-to-Day Startup

After the initial setup is complete, daily use is much simpler.

A normal startup is approximately:

```text
Start platform launcher
        ↓
Certificate status checked
        ↓
Network / hosts setup confirmed
        ↓
Server Repeater starts
        ↓
Launch Topaz application
```

You do **not** need to rebuild the entire repository every time you start the server.

Run the Downloader or Creator again when:

- files are missing;
- integrity failures are found;
- new resources are discovered;
- a new release updates the inventory;
- recovery is required.

---

# 22. When to Run Each Tool

| Tool | When to Run It |
| --- | --- |
| **Creator** | Initial setup, project updates, recovery/discovery processing, regeneration of project tools/manifests. |
| **Downloader** | Initial repository build, missing files, repair work, new inventory, recovered assets requiring download. |
| **SHA-256 Verifier** | After initial download, repairs, recovery, restores, major repository changes, or before a trusted backup. |
| **Server Repeater** | Whenever supported Topaz applications need to use the local offline repository. |
| **Certificate Removal Helper** | Only when intentionally removing the locally installed project certificate. |

---

# 23. Where to Go Next

After completing the first installation, the next recommended pages are:

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**  
Explains how requests, manifests, downloads, verification, serving, and recovery fit together.

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**  
Shows which Topaz products, versions, model generations, and request patterns have been tested.

For individual components:

- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**

For repository integrity and recovery:

- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**

---

## Previous Page

**[1. Home / Project Overview](Home)**

## Next Page

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**
