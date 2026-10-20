# Topaz Offline Download Server

> **Preserve, verify, and serve supported Topaz application resources from a local HTTP/HTTPS repository.**

**Topaz Offline Download Creator 7.0.3 · Build 263** | Windows · macOS · Linux | Python 3.10+

The project builds a local collection of captured models, support packages, and their original request identities. A local Repeater then responds to approved Topaz hostname and URL-path requests, letting supported applications retrieve preserved resources without repeatedly depending on upstream delivery servers.

## What makes it different?

A folder of downloads is not enough. The project keeps the relationships between **application version, URL, hostname, file location, expected integrity, and provenance**. It also distinguishes a file merely being present from its contents being correct.

The four main tools have distinct roles:

| Tool | Responsibility |
| --- | --- |
| **Creator** | Generates the coordinated local environment and reconciles inventory/recovery state |
| **Downloader** | Acquires or repairs selected files, with safe resume and integrity checks |
| **SHA-256 Verifier** | Independently checks selected files and manifest relationships |
| **Server Repeater** | Serves explicitly owned routes and records eligible missing-resource requests |

## Current inventory and selection

The reference inventory contains **14 frozen snapshot manifests**. Including one separately retained package without authoritative metadata, the overall static inventory has **4,250 logical entries** mapped to **4,077 physical paths**. The additional **1,004 RAW Algorithm Models** are **optional**; the separate **132 Raw Models** remain mandatory.

Users choose the current and legacy application generations required for a particular installation. The full reference index remains preserved regardless of which groups are installed. See [Supported Applications & Versions](Supported-Applications-and-Versions) and [Manifests & Asset Inventory](Manifests-and-Asset-Inventory) for precise breakdowns.

## How it works

```text
Creator → choose versions → Downloader → Verifier → local HTTP/HTTPS Repeater
                                               ↑                 |
                                               └── recovery ← missing requests
```

Known resources are served through exact route ownership. Approved unresolved requests can be investigated and recovered from permitted sources, then verified and added to separate discovery manifests. Runtime discovery never silently rewrites the frozen inventory.

## Quick start

1. Keep the Creator beside (not inside) the generated `TopazServer/` directory.
2. Run the Creator and select the required application versions, including any optional RAW Algorithm Models.
3. Run the generated launcher to download, verify, and prepare the environment.
4. Establish local hostname routing and trust the generated **public Root CA** where HTTPS is needed.
5. Start the Repeater and test the application against the intended hostname.

Complete steps: [Installation & Quick Start](Installation-and-Quick-Start).

## Scope

The project recreates **captured resource delivery**, not licensing, activation, accounts, cloud services, or every future Topaz version. An unavailable historical route remains recorded; the project does not invent missing hashes or substitute unverified files.

## Wiki guide

**Start here:** [Installation & Quick Start](Installation-and-Quick-Start) · [Supported Applications & Versions](Supported-Applications-and-Versions) · [Troubleshooting](Troubleshooting)

**System components:** [Architecture](Architecture-and-How-It-Works) · [Creator](Offline-Download-Creator) · [Downloader](Downloader) · [Verifier](SHA-256-Verifier) · [Repeater](HTTPS-Server-and-Repeater) · [Certificates](Certificates-and-Local-HTTPS)

**Inventory and safety:** [Manifests](Manifests-and-Asset-Inventory) · [Recovery](Dynamic-Recovery-and-Error-Discovery) · [Integrity Model](Integrity-and-Trust-Model) · [Directory Structure](Directory-Structure)

**Reference:** [Commands](Command-Line-Reference) · [Testing](Testing-and-Self-Test) · [Limitations](Known-Limitations) · [Changelog](Changelog-and-Release-History) · [Engineering Notes](Developer-and-Engineering-Notes) · [Project Origin](Project-Origin-and-Engineering-Rationale)

---

**Next:** [2. Installation & Quick Start](Installation-and-Quick-Start)
