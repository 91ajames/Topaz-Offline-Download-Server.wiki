# Topaz Offline Download Server

> **Create, verify, preserve, and locally serve Topaz application assets for offline operation.**

The **Topaz Offline Download Server** is a cross-platform system for building and maintaining a verified local repository of Topaz application models and support resources, then serving those resources through the hostnames and request paths expected by supported applications.

The project combines repository construction, integrity verification, local HTTP/HTTPS serving, runtime discovery, recovery, and preservation into one coordinated environment.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

Supported operating-system families:

```text
Windows
Linux
macOS
```

The Creator and the programs, manifests, launchers, and support files it generates are intended to operate as one matched set.

---

# 2. What Problem Does the Project Solve?

Topaz applications can request models, archives, metadata, configuration files, and other resources from remote infrastructure.

For long-term offline use, several problems have to be solved:

- required resources may not already exist locally;
- some resources are requested only when particular features are used;
- different products and generations use different hosts and URL structures;
- upstream resources can change or become unavailable;
- a file existing on disk does not prove that it is complete or correct;
- runtime application activity can reveal previously unknown requirements;
- HTTPS requests require local TLS and hostname handling, not only a basic file server.

The project addresses these problems with a controlled local repository and a defined trust/recovery model.

---

# 3. Project Goals

## Offline availability

Preserve the resources required by supported application versions so those resources can be served locally without depending on continued upstream availability.

## Integrity

Validate known files against expected integrity information, using authoritative SHA-256 where available.

## Preservation

Keep physical files together with the metadata needed to explain what those files are, where they belong, and how their integrity was established.

## Repeatability

Allow the repository and generated environment to be rebuilt and reverified from known project state.

## Dynamic recovery

Record approved unknown runtime requests and provide a controlled path for recovering, validating, and incorporating new resources.

## Compatibility

Reproduce the host, path, and local serving behavior needed by supported Topaz applications.

## Cross-platform operation

Provide equivalent repository and verification behavior across Windows, Linux, and macOS where practical.

---

# 4. What This Project Is Not

The project is not intended to:

- modify Topaz applications;
- alter Topaz model contents;
- bypass licensing or activation;
- guarantee support for every historical or future application version;
- automatically trust every unknown request;
- guarantee recovery of a resource that no longer exists at any usable source;
- operate as a general-purpose transparent Internet proxy;
- treat a completed transfer as proof that the returned bytes are correct.

Offline model/resource serving is also separate from account, activation, update, licensing, and cloud-service behavior.

---

# 5. Main Components

| Component | Purpose |
| --- | --- |
| **Offline Download Creator** | Generates the coordinated project package, manifests, helpers, and configuration. |
| **Downloader** | Builds and repairs the physical repository while enforcing integrity and filesystem-safety rules. |
| **SHA-256 Verifier** | Independently verifies the selected repository and manifest relationships. |
| **Server Repeater** | Serves known application-facing routes from the local repository and records approved unresolved requests. |
| **Certificate System** | Provides the local TLS material and trust integration used by HTTPS serving. |
| **Manifest System** | Describes inventory, integrity metadata, discovered state, route relationships, and provenance. |
| **Recovery System** | Converts runtime observations into validated, reconciled repository state. |
| **Self-Test System** | Exercises important positive and negative behaviors before release use. |

---

# 6. High-Level Architecture

```text
                    Topaz Application
                           │
                           │ local request
                           ▼
                  Server Repeater
                           │
                 known route mapping
                           │
                           ▼
                 Offline Repository
                    │             │
                    │             │
                    ▼             ▼
                Manifests      Recovery
                    │             │
                    └──────┬──────┘
                           ▼
                       Creator
                           │
                           ▼
                       Downloader
                           │
                           ▼
                        Verifier
```

At a high level:

1. The application requests a known resource.
2. Local hostname routing directs that request to the Repeater.
3. The Repeater resolves the approved logical route to the local repository.
4. Known valid resources are served locally.
5. Approved unresolved requests can be recorded for recovery.
6. The Creator reconciles inventory, recovery, manifests, and generated state.
7. The Downloader obtains or repairs required physical files.
8. The Verifier independently checks the resulting repository state.

---

# 7. Integrity Philosophy

The central rule is:

```text
file exists
      ≠
file is valid
```

Related rules include:

```text
same filename
      ≠
same asset
```

```text
same size
      ≠
same bytes
```

```text
transfer succeeded
      ≠
integrity succeeded
```

```text
file recovered
      ≠
recovery complete
```

```text
Found
      ≠
Fixed
```

Where authoritative SHA-256 exists, a match establishes byte identity relative to that expected digest. It does not by itself prove publisher authorship or act as a digital signature.

For the complete model, see **[Integrity & Trust Model](Integrity-and-Trust-Model)**.

---

# 8. Logical Resources and Physical Files

The project distinguishes logical resource identity from physical storage.

Multiple approved logical routes can map to one physical file:

```text
logical route A ─┐
                 ├──► physical file
logical route B ─┘
```

That relationship must be explicit.

The project does not deduplicate resources merely because their filenames look the same.

---

# 9. Authoritative and Discovered State

The repository contains both established and learned state.

## Established inventory

Resources already represented by the project's known inventory and integrity metadata.

## Discovered state

Resources learned from real application activity and later processed through recovery.

Discovery does not mean automatic trust.

A discovered resource must still pass the applicable source, integrity, provenance, manifest, and reconciliation checks before it becomes trusted repository state.

See **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**.

---

# 10. Selectable Application Installation

The current Creator supports a persistent installation profile for optional application/version groups.

This allows the preserved project inventory to remain broad while the active installation can require only the application versions the user actually wants.

Conceptually:

```text
complete preserved inventory
        ↓
choose required application/version groups
        ↓
save selection
        ↓
Downloader uses selected requirements
        ↓
Verifier checks the same selected requirements
```

Selection changes which optional physical assets are required.

It does **not** weaken the integrity rules applied to those assets.

Mandatory dynamic recovery/discovery state remains part of the project environment.

---

# 11. Supported Application Families

The project includes resources and compatibility work associated with:

- Topaz Gigapixel;
- Topaz Photo / Photo AI;
- Topaz Video / Video AI;
- Topaz Sharpen AI;
- legacy Topaz model infrastructure.

Specific tested versions and generation notes are documented on **[Supported Applications & Versions](Supported-Applications-and-Versions)**.

Application numbering is not always chronological across product generations, so the compatibility page should be used instead of inferring age from version number alone.

---

# 12. Local Hostnames

Known infrastructure represented by the project includes host families such as:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

Additional approved hosts can exist in the generated inventory.

The generated route data is the authority for the current package.

---

# 13. Local HTTP and HTTPS

Local serving and upstream acquisition are separate policies.

Ordinary exact known model routes can be served locally through the protocols permitted by the current generated route map.

Specific probe/support routes can remain explicitly HTTPS-only.

Upstream acquisition remains subject to the Downloader's retrieval and trust policy and should not be inferred from local protocol compatibility.

For details, see:

- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**

---

# 14. Repository Lifecycle

The repository is maintained rather than downloaded once and forgotten.

```text
Create
  ↓
Select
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

## Create

The Creator generates the current project state and tools.

## Select

The installation profile identifies which optional application/version groups are active.

## Download

The Downloader constructs or repairs the required physical repository.

## Verify

The Verifier independently checks the selected file set and manifest relationships.

## Serve

The Repeater supplies known local resources.

## Observe

Approved unresolved application requests can be recorded.

## Recover

The Creator can process those requests and attempt controlled recovery.

## Reconcile

Recovered information is incorporated into the appropriate persistent state.

## Verify again

The final repository is checked after changes.

---

# 15. What Happens When Something Is Missing?

A previously unknown request does not automatically become trusted.

The normal recovery path is:

```text
application request
      ↓
Repeater records approved unresolved request
      ↓
Creator evaluates recovery
      ↓
acceptable source identified
      ↓
resource acquired
      ↓
size / SHA-256 measured or checked
      ↓
provenance recorded
      ↓
manifest state reconciled
      ↓
Verifier
      ↓
Repeater retest
```

If the complete required state cannot be established, the item remains unresolved.

---

# 16. Repository Preservation

A strong preservation copy includes more than model files.

Preserve:

- physical repository assets;
- manifests;
- Manifest Index;
- Server Assets;
- discovered/recovered state;
- current Creator;
- generated tools;
- relevant recovery/report state.

A strong backup point is:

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

---

# 17. Quick Start Overview

A normal new installation follows this general order:

```text
1. Run the Creator.
2. Choose the required application/version profile.
3. Generate/reconcile the project package.
4. Run the Downloader.
5. Run the SHA-256 Verifier.
6. Start the Repeater launcher.
7. Complete local certificate/hostname setup when prompted.
8. Test the supported application.
9. Process any approved unresolved requests if they appear.
10. Reverify after recovery or repair.
```

For full instructions, continue to **[Installation & Quick Start](Installation-and-Quick-Start)**.

---

# 18. Reading the Wiki Without Reading Everything

The wiki is a reference set; all pages are not required reading.

## New user

1. **Home / Project Overview**
2. **[Installation & Quick Start](Installation-and-Quick-Start)**
3. **[Supported Applications & Versions](Supported-Applications-and-Versions)**
4. **[Troubleshooting](Troubleshooting)** when needed

## Understand the architecture

1. **[Architecture / How It Works](Architecture-and-How-It-Works)**
2. **[Offline Download Creator](Offline-Download-Creator)**
3. **[Downloader](Downloader)**
4. **[SHA-256 Verifier](SHA-256-Verifier)**
5. **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
6. **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
7. **[Integrity & Trust Model](Integrity-and-Trust-Model)**

## Developing or auditing

1. **[Architecture / How It Works](Architecture-and-How-It-Works)**
2. **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
3. **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
4. **[Integrity & Trust Model](Integrity-and-Trust-Model)**
5. **[Testing & Self-Test](Testing-and-Self-Test)**
6. **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**
7. **[Changelog / Release History](Changelog-and-Release-History)**

## Project background

See **[Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)**.

---

# 19. Wiki Pages

## Getting Started

1. **Home / Project Overview**
2. **[Installation & Quick Start](Installation-and-Quick-Start)**
3. **[Architecture / How It Works](Architecture-and-How-It-Works)**
4. **[Supported Applications & Versions](Supported-Applications-and-Versions)**

## Components

5. **[Offline Download Creator](Offline-Download-Creator)**
6. **[Downloader](Downloader)**
7. **[SHA-256 Verifier](SHA-256-Verifier)**
8. **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
9. **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**

## Repository and Integrity

10. **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
11. **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
12. **[Integrity & Trust Model](Integrity-and-Trust-Model)**
13. **[Directory Structure](Directory-Structure)**

## Operation

14. **[Command-Line Reference](Command-Line-Reference)**
15. **[Troubleshooting](Troubleshooting)**
16. **[Testing & Self-Test](Testing-and-Self-Test)**
17. **[Known Limitations](Known-Limitations)**

## History and Engineering

18. **[Changelog / Release History](Changelog-and-Release-History)**
19. **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**
20. **[Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)**

---

# 20. Project Metadata

```text
Project:         Topaz Offline Download Server
Creator:         Topaz Offline Download Creator 7.0.3
Build:           262
Platforms:       Windows / Linux / macOS
```

---

## Next Page

**[2. Installation & Quick Start](Installation-and-Quick-Start)**
