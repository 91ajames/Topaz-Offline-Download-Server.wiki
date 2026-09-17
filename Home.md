# Topaz Offline Download Server

> **Create, verify, preserve, and locally serve Topaz application assets for offline operation.**

The **Topaz Offline Download Server** is a cross-platform system for downloading, validating, preserving, and locally serving Topaz application models and supporting assets so supported Topaz software can operate against a controlled offline repository.

The project recreates the portions of Topaz model-delivery infrastructure needed by supported applications. It maintains a verified local asset repository, provides HTTPS endpoints corresponding to Topaz model hosts, validates known files using authoritative integrity information when available, and includes a recovery system for identifying previously unknown assets requested by applications.

---

## What Problem Does This Project Solve?

Topaz applications may download AI models, supporting archives, configuration data, or other application resources from remote Topaz infrastructure.

For long-term offline use, this creates several challenges:

- Required resources may not already exist locally.
- Applications may request assets only when particular features are used.
- Different Topaz products and versions may use different hosts and URL structures.
- Previously available assets may eventually change or disappear from remote infrastructure.
- Simply possessing a file does not establish that the file is complete or correct.
- An application may reveal additional resources only through runtime requests.
- HTTPS-based application traffic requires more than a conventional local HTTP file server.

The Topaz Offline Download Server addresses these problems by providing a controlled local environment consisting of:

- an offline asset repository;
- authoritative and discovered asset manifests;
- download and repair tooling;
- SHA-256 integrity verification;
- a local HTTPS server;
- certificate-management support;
- Topaz hostname handling;
- runtime discovery and recovery mechanisms;
- application-specific resources;
- and self-test and validation tooling.

---

## Project Goals

### Offline Availability

Preserve the resources required by supported Topaz applications so they can be served locally instead of depending on continued access to remote model infrastructure.

### Integrity

Verify files using authoritative SHA-256 information where available and avoid treating an incomplete or incorrect download as valid merely because a file exists.

### Repeatability

Allow another installation of the project to reconstruct and verify the same repository from its manifests and metadata.

### Dynamic Discovery

Handle resources that were not known when the original inventory was created by recording runtime requests and incorporating trusted discoveries into the repository.

### Cross-Platform Operation

Support:

- Windows
- Linux
- macOS

while preserving equivalent repository and verification behavior where practical.

### Compatibility

Reproduce the request paths, hostnames, and HTTPS behavior expected by supported Topaz applications closely enough for local operation.

### Recoverability

Detect missing, damaged, incomplete, or newly discovered resources and provide a defined recovery path rather than silently accepting inconsistent repository state.

---

## What This Project Is Not

The Topaz Offline Download Server is not intended to:

- replace or modify the Topaz applications themselves;
- alter Topaz model contents;
- bypass application licensing or activation;
- guarantee compatibility with every historical or future Topaz product;
- automatically treat every unknown application request as trusted;
- guarantee that an asset can be recovered after it disappears from all available sources;
- function as a general-purpose Internet caching proxy;
- assume that downloaded bytes are trustworthy solely because a transfer completed.

---

## System Overview

The project is composed of several cooperating components.

| Component | Purpose |
| --- | --- |
| **Offline Download Creator** | Builds the project tools, manifests, configuration, and supporting resources used to construct the offline environment. |
| **Downloader** | Retrieves required resources, validates downloads, repairs missing or damaged files, and builds the local repository. |
| **SHA-256 Verifier** | Independently validates repository files and checks consistency against the generated manifest and database information. |
| **HTTPS Server / Repeater** | Serves local resources using the request patterns and hostnames expected by Topaz applications. |
| **Certificate System** | Creates and manages the local TLS certificate required for HTTPS operation. |
| **Manifest System** | Records authoritative inventory, discovered resources, integrity information, URL relationships, and related metadata. |
| **Recovery System** | Converts previously unknown runtime requests and error information into recoverable asset records when they can be trusted. |
| **Self-Test System** | Exercises important download, rejection, HTTPS, manifest, and integrity behavior before a build is considered usable. |

---

## Basic Architecture

```text
                         ┌──────────────────────┐
                         │  Topaz Application   │
                         └──────────┬───────────┘
                                    │
                              HTTPS request
                                    │
                                    ▼
                    ┌───────────────────────────┐
                    │ Local Topaz HTTPS Server  │
                    └─────────────┬─────────────┘
                                  │
                    Request mapped to local asset
                                  │
                                  ▼
                    ┌───────────────────────────┐
                    │ Offline Asset Repository  │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
          ┌─────────────────┐        ┌────────────────────┐
          │ Manifest System │        │ Discovery/Recovery │
          └────────┬────────┘        └─────────┬──────────┘
                   │                           │
                   └────────────┬──────────────┘
                                ▼
                      ┌──────────────────┐
                      │ Downloader /     │
                      │ Repair Process   │
                      └────────┬─────────┘
                               ▼
                      ┌──────────────────┐
                      │ SHA-256 Verifier │
                      └──────────────────┘
```

At a high level:

1. A Topaz application requests a resource.
2. The configured hostname resolves to the local server.
3. The HTTPS server receives the request.
4. The server maps the requested URL to the corresponding offline resource.
5. If the resource exists and is valid, it is returned locally.
6. Missing or unknown resources can be recorded for recovery.
7. The Downloader obtains or repairs required resources.
8. The SHA-256 Verifier independently validates the resulting repository.

---

## Integrity Philosophy

### File existence is not file validity

The project does not assume that a file is valid simply because it is present on disk.

```text
File exists
     ≠
File downloaded successfully
     ≠
File is complete
     ≠
File is authentic
     ≠
File matches the authoritative inventory
```

Where authoritative integrity information is available, validation can include:

```text
Expected size
       +
Expected SHA-256
       +
Manifest identity
       +
Download/source metadata
       ↓
Accepted repository asset
```

Where no authoritative SHA-256 exists, other validation mechanisms may be used. Those resources do not automatically receive the same trust status as assets validated against authoritative cryptographic hashes.

For a deeper description, see **[Integrity & Trust Model](Integrity-and-Trust-Model)**.

---

## Authoritative and Discovered Assets

The server distinguishes between resources already known to the project and resources learned through application activity.

### Authoritative / Server Inventory

These are resources already represented by the project's established inventory and integrity metadata.

### Discovered Resources

These are resources observed through actual application behavior that were not originally present in the authoritative inventory.

Discovery does **not** mean automatic trust.

Newly observed resources must pass through the appropriate recovery, validation, and reconciliation process before they are considered usable repository assets.

For details, see **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**.

---

## HTTPS and Topaz Hostnames

Topaz applications may request resources from several different hostnames.

Known infrastructure handled by the project has included:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

The exact set may change as application behavior evolves.

The local server accepts supported requests intended for Topaz infrastructure and serves corresponding resources from the offline repository.

Because these requests use HTTPS, the local server also requires a locally trusted TLS certificate so supported applications can establish encrypted connections with the replacement server.

For details, see:

- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**

---

## Supported Operating Systems

The project is designed for the following platforms:

| Platform | Support |
| --- | --- |
| Windows | Supported |
| Linux | Supported |
| macOS | Supported |

Specific tested versions and platform notes should be documented on the compatibility pages.

---

## Supported Topaz Applications

Development and testing have included resources associated with:

- Topaz Gigapixel
- Topaz Photo AI
- Topaz Video
- Topaz Sharpen AI
- Legacy Topaz model infrastructure

Compatibility can vary by application version, model generation, and resource type.

See **[Supported Applications & Versions](Supported-Applications-and-Versions)** for the detailed compatibility matrix.

---

## Repository Lifecycle

The repository is not simply downloaded once and forgotten.

Its normal lifecycle is:

```text
Create
  ↓
Download
  ↓
Verify
  ↓
Serve
  ↓
Observe
  ↓
Recover
  ↓
Reconcile
  ↓
Verify again
```

### Create

The Offline Download Creator generates the required project tools, configuration, and manifest data.

### Download

The Downloader constructs the local repository from known resources.

### Verify

The SHA-256 Verifier confirms repository integrity and manifest relationships.

### Serve

The local HTTPS server supplies resources to supported Topaz applications.

### Observe

Previously unknown application requests may be captured during runtime.

### Recover

Missing resources may be retrieved when an acceptable source can be established.

### Reconcile

Recovered information is incorporated into the appropriate manifest state.

### Verify Again

The resulting repository is checked again to confirm that recovery did not leave the file set or manifests in an inconsistent state.

---

## Important Terminology

### Asset

A model, archive, configuration file, metadata file, or other resource required by a supported Topaz application.

### Authoritative Integrity Data

Known information—particularly file size and SHA-256—used to establish that an asset matches its expected contents.

### Offline Repository

The locally preserved collection of Topaz resources served by the project.

### Manifest

Structured metadata describing assets, their locations, integrity information, provenance, or related state.

### Discovered Asset

A resource learned from actual application behavior rather than from the original inventory.

### Recovery

The process used to locate, validate, and record a missing or newly discovered resource.

### Repeater / Server

The HTTPS service that receives supported application requests and responds using the offline repository.

### Repair

Replacement or restoration of a repository file that is missing or fails expected integrity checks.

---

## Repository Preservation Guidelines

Because the repository is intended for long-term preservation, changes should preserve both asset integrity and the metadata used to establish that integrity.

Recommended practices:

- Do not manually overwrite verified assets unless you understand the consequences.
- Keep manifest files together with the repository.
- Back up the repository after a clean verification.
- Re-run verification after major changes or repairs.
- Do not assume two files with the same filename are necessarily equivalent.
- Preserve integrity and provenance information when moving or restoring repository contents.

---

## Quick Start Overview

A new installation generally follows this process:

```text
1. Run the Offline Download Creator
2. Generate the project tools and manifests
3. Run the Downloader
4. Complete or repair the offline repository
5. Run the SHA-256 Verifier
6. Configure the local HTTPS certificate
7. Start the HTTPS server
8. Configure Topaz hostname routing
9. Launch the supported Topaz application
10. Investigate any previously unknown resource requests
```

For complete instructions, continue to:

**[2. Installation & Quick Start](Installation-and-Quick-Start)**

---

## What Happens When Something Is Missing?

Offline operation does not assume that the original inventory will remain permanently complete.

If a supported Topaz application requests a previously unknown resource, the request can be captured by the project's recovery workflow.

The system can then attempt to:

1. identify the missing resource;
2. determine a suitable source;
3. retrieve the asset;
4. validate the recovered bytes;
5. record the asset and its provenance;
6. reconcile the relevant manifest state;
7. make the asset available to the local server;
8. reverify the resulting repository state.

An observed URL or successfully downloaded file is **not**, by itself, sufficient to mark a recovery as trusted or complete.

---

## Project Status

The project is under active validation.

Release-candidate builds may undergo:

- source review;
- generated-artifact comparison;
- targeted regression testing;
- integrity testing;
- platform-specific testing;
- HTTPS and certificate testing;
- recovery and manifest-consistency testing;
- full Creator self-tests.

Release-specific information should be documented only after a build has completed the required validation process.

---

# Documentation

The wiki is organized into the following pages.

## Getting Started

### 1. Home / Project Overview

**You are here.**

Introduces the project, architecture, terminology, goals, integrity model, and documentation structure.

### 2. [Installation & Quick Start](Installation-and-Quick-Start)

From a clean system to a functioning offline server.

Topics should include:

- prerequisites;
- initial directory setup;
- Creator execution;
- Downloader execution;
- repository verification;
- certificate installation;
- hostname routing;
- starting the server;
- first application test;
- determining whether the installation succeeded.

### 3. [Architecture / How It Works](Architecture-and-How-It-Works)

Detailed system architecture.

Topics should include:

- request flow;
- URL-to-file mapping;
- local HTTPS serving;
- asset lookup;
- download flow;
- repair flow;
- verification flow;
- discovery flow;
- recovery flow;
- manifest reconciliation.

### 4. [Supported Applications & Versions](Supported-Applications-and-Versions)

Application compatibility information.

Topics should include:

- Topaz products;
- tested application releases;
- model generations;
- known hostnames;
- known application-specific behavior;
- compatibility notes and exceptions.

---

## Components

### 5. [Offline Download Creator](Offline-Download-Creator)

Documents the Creator itself.

Topics should include:

- purpose;
- generated files;
- embedded assets;
- configuration generation;
- manifest generation;
- platform helper generation;
- self-test;
- normal output;
- failure behavior.

### 6. [Downloader](Downloader)

Documents repository construction and repair.

Topics should include:

- normal downloads;
- existing-file handling;
- partial files;
- retries;
- repair downloads;
- authoritative size validation;
- SHA-256 validation;
- rejected downloads;
- recovery downloads;
- reports and logs.

### 7. [SHA-256 Verifier](SHA-256-Verifier)

Documents independent repository verification.

Topics should include:

- file validation;
- manifest validation;
- cross-manifest checks;
- authoritative hashes;
- expected output;
- rejection behavior;
- missing files;
- repaired files;
- failure interpretation.

### 8. [HTTPS Server / Repeater](HTTPS-Server-and-Repeater)

Documents the local application-facing server.

Topics should include:

- startup;
- routes;
- Topaz host handling;
- SNI;
- HTTPS-only resources;
- redirects;
- local asset serving;
- runtime request handling;
- request logging;
- platform launchers.

### 9. [Certificates & Local HTTPS](Certificates-and-Local-HTTPS)

Documents TLS setup.

Topics should include:

- certificate generation;
- certificate lifetime;
- trust installation;
- certificate status;
- replacement and rotation;
- removal;
- Windows behavior;
- Linux behavior;
- macOS behavior;
- troubleshooting certificate failures.

---

## Repository and Integrity

### 10. [Manifests & Asset Inventory](Manifests-and-Asset-Inventory)

Documents the project's inventory files and relationships.

Topics should include:

- Server Assets;
- Discovered Assets;
- manifest index;
- authoritative inventory;
- asset identity;
- SHA-256 metadata;
- file size metadata;
- URL metadata;
- provenance;
- manifest reconciliation.

### 11. [Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)

Documents how previously unknown assets are handled.

Topics should include:

- runtime discovery;
- Error.txt workflow;
- unknown resources;
- recovery source selection;
- trusted discovered records;
- recovered assets;
- manifest updates;
- reconciliation;
- unresolved recovery state.

### 12. [Integrity & Trust Model](Integrity-and-Trust-Model)

Documents what it means for an asset to be trusted.

Topics should include:

- authoritative SHA-256;
- authoritative size;
- provenance;
- existing-file validation;
- download acceptance;
- rejection rules;
- discovered asset trust;
- repair trust;
- partial file handling;
- manifest consistency.

### 13. [Directory Structure](Directory-Structure)

Documents the repository layout.

Topics should include:

- configuration directories;
- model directories;
- generated tools;
- manifests;
- reports;
- logs;
- temporary files;
- partial downloads;
- embedded support resources.

---

## Operation

### 14. [Command-Line Reference](Command-Line-Reference)

Documents commands, options, and flags.

Topics should include:

- Creator options;
- Downloader options;
- Verifier options;
- Server options;
- debugging flags;
- integrity-related flags;
- example command lines.

### 15. [Troubleshooting](Troubleshooting)

Documents common problems and corrective actions.

Topics should include:

- certificate failures;
- HTTPS failures;
- missing assets;
- failed downloads;
- SHA-256 mismatches;
- size mismatches;
- hostname-routing problems;
- permission problems;
- platform-specific issues;
- recovery failures.

### 16. [Testing & Self-Test](Testing-and-Self-Test)

Documents the project's validation process.

Topics should include:

- Creator self-test;
- Downloader validation;
- Verifier validation;
- HTTPS route tests;
- certificate tests;
- rejection tests;
- manifest consistency tests;
- regression tests;
- expected REJECTED behavior.

### 17. [Known Limitations](Known-Limitations)

Documents current project boundaries.

Topics should include:

- unsupported application behavior;
- resources without authoritative hashes;
- unavailable upstream assets;
- platform-specific limitations;
- dependency limitations;
- unknown future Topaz changes.

---

## Project History

### 18. [Changelog / Release History](Changelog-and-Release-History)

Documents release-to-release changes.

Topics should include:

- release number;
- build number;
- release date;
- important behavior changes;
- fixed defects;
- integrity changes;
- compatibility changes;
- migration notes.

### 19. [Developer / Engineering Notes](Developer-and-Engineering-Notes)

Documents internal engineering history and design rationale.

Topics can include:

- implementation decisions;
- historical defects;
- race-condition investigations;
- TOCTOU findings;
- partial-download findings;
- manifest consistency work;
- recovery-state fixes;
- regression investigations;
- release-candidate test history;
- future engineering work.

This page is intentionally separate from the user-facing documentation so internal development detail does not overwhelm the main operational pages.

---

## Suggested Reading Order

### New users

1. Home / Project Overview
2. Installation & Quick Start
3. Supported Applications & Versions
4. Troubleshooting

### Advanced users

1. Architecture / How It Works
2. Downloader
3. SHA-256 Verifier
4. HTTPS Server / Repeater
5. Certificates & Local HTTPS
6. Manifests & Asset Inventory
7. Integrity & Trust Model

### Developers

1. Architecture / How It Works
2. Manifests & Asset Inventory
3. Dynamic Recovery & Error Discovery
4. Integrity & Trust Model
5. Testing & Self-Test
6. Developer / Engineering Notes
7. Changelog / Release History

---

## Project Metadata

The following information can be filled in when the next release is finalized:

```text
Project:               Topaz Offline Download Server
Documentation version: TBD
Creator version:       TBD
Build:                 TBD
Release date:          TBD
Platforms:             Windows / Linux / macOS
```

---

## Next Page

Continue to:

**[2. Installation & Quick Start](Installation-and-Quick-Start)**
