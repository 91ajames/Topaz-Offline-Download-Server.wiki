# Architecture / How It Works

> A compact view of how the Creator, repository, manifests, Downloader, Verifier, Repeater, certificates, and recovery state fit together.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Design Goal

The project recreates the **resource-delivery environment** expected by supported Topaz applications while preserving enough integrity and provenance to explain every accepted resource.

It deliberately separates repository storage, network route authority, acquisition, verification, and recovery.

# 3. System Overview

```text
Topaz Application
      ↓ local request
Server Repeater
      ↓ owned route
Mirror repository
      ↕
Manifests / selection / dynamic state
      ↕
Creator → Downloader → Verifier
```

The application-facing path is local; upstream network access is needed only for acquisition/recovery when resources are not already preserved.

# 4. Creator as the Coordinator

The Creator owns generation and reconciliation. It validates the embedded/frozen reference data, maintains dynamic state, writes the installation profile, emits the Downloader/Verifier/Repeater and launchers, and prepares certificate helpers.

Generated artifacts are intended to match the same build; they are not independent utilities to mix across versions.

# 5. Frozen Inventory and Selection

The frozen V2 Manifest Index authenticates **13 snapshots / 3,245 logical entries / 3,072 unique physical files**. Selection then decides which optional groups are required physically for the active installation.

This order is important:

```text
authenticate complete build inventory
      ↓
validate selection-v3
      ↓
resolve active physical requirements
```

Selection reduces active storage/download requirements; it is not a trust bypass.

# 6. Selection-v3 State

`Topaz_Offline_Download_Creator_Install_Selection.json` lives under `TopazServer/Config/`. Current v3 state is canonicalized and SHA-256 sealed; v1/v2 state can migrate under explicit compatibility rules.

Current v3 profiles enforce mutually exclusive version pairs for legacy Gigapixel, legacy Video AI, and current Video.

# 7. Repository Model

`TopazServer/Mirror/` is the physical store. It is not organized as one top-level directory per hostname. Host ownership is logical metadata layered over the physical path tree.

Multiple logical routes can share one physical object when size/SHA-256 identity proves the bytes are the same.

# 8. Manifest Roles

The main state classes are:

- **frozen V2 snapshots + Manifest Index** — build reference authority;
- **Discovered Inventory** — dynamically learned model/package-like files;
- **Discovered Assets** — dynamically learned support/static files;
- **Server Assets** — explicit server-visible support ownership;
- **selection / repair / collision data** — operational control state.

Runtime discovery never rewrites the frozen Manifest Index or snapshots.

# 9. Downloader Path

The Downloader authenticates the full build metadata, resolves the selected physical set, checks existing bytes, and acquires only missing/invalid requirements.

Transfers use managed staging, bounded writes, safe partial/resume state, isolated transfer-tool configuration, and pre/post-promotion validation.

# 10. Verifier Path

The Verifier independently reloads the trusted metadata and selected state, scans the repository, checks Server Assets and dynamic state, and produces repair/report state when needed.

The current repair file uses schema 3 and binds failures to the build/inventory rather than acting as an unauthenticated list of filenames.

# 11. Repeater Path

The Repeater maps exact logical owners to physical files. Ordinary known model routes are registered on local HTTP and HTTPS. Special deterministic probe/support routes can be HTTPS-only, while some captured application/API routes are host-owned without being scheme-locked.

Generic filesystem serving is intentionally blocked.

# 12. Route Identity

Route authority is based on the appropriate combination of:

```text
scheme + hostname + canonical path
```

Canonical case matters. A file on disk, a matching filename, or a related hostname does not independently create route ownership.

Build 263 adds current use of `video-models-blue.topazlabs.com` where captured route/certificate state requires it.

# 13. Local HTTP vs. Upstream Acquisition

Local HTTP compatibility does **not** authorize plaintext upstream recovery. A runtime HTTP observation can be preserved as application identity while acquisition uses an approved HTTPS twin.

Serving policy and acquisition trust are separate layers.

# 14. Dynamic Recovery Path

```text
unresolved runtime request
      ↓
Error.txt
      ↓
authorize request
      ↓
select approved retrieval source
      ↓
acquire + validate
      ↓
classify + commit provenance/manifests
      ↓
mark report fixed
```

Build 263 can use deterministic probing aliases after eligible primary-source failures, but alternate endpoints never replace the frozen expected size/SHA-256 as authority.

# 15. Recovery Failure Evidence

Integrity mismatch evidence can be preserved as `.FAILED-SHA-BYTE`. Known files outside the active profile can report `Selection needed` rather than being treated as unknown discovery. Terminal resource failures such as disk-full are preserved as the decisive failure instead of being hidden behind an earlier mismatch.

# 16. Filesystem Trust Boundary

A pathname can change between validation and mutation. The implementation therefore treats **filesystem object identity** as part of the trust model.

Managed writes use descriptor/object checks, reject link-like or multiply linked state where inappropriate, validate before promotion, and verify the installed result afterward.

# 17. Certificate Architecture

The Repeater's HTTPS layer uses a managed Root CA and rotating leaf. Clients trust the Root CA; the leaf proves the server endpoint identity for the required SAN hostnames.

Root CA and leaf lifecycle are deliberately independent so routine leaf rotation does not require repeated trust-store installation.

# 18. Generated Launchers and Platform Boundaries

The launchers coordinate program hashes, validation, Downloader/Verifier phases, certificate/network preparation, and Repeater startup. Windows, Linux, and macOS integration differs in privilege, trust-store, hosts-file, and executable handling, so platform-specific code remains explicit.

# 19. Self-Test and Determinism

The Creator's consolidated self-test covers nine categories: Manifest/Database, Route Ownership, HTTP/Range, Recovery, Embedded Assets, Server Assets, Generated Programs, Certificate Code, and Determinism.

Expected rejection cases are part of the PASS criteria.

# 20. Architectural Boundaries

The project intentionally does not collapse these distinctions:

```text
file storage ≠ route authority
successful transfer ≠ integrity
local HTTP compatibility ≠ upstream HTTP trust
selection ≠ frozen-metadata bypass
found ≠ fixed
TLS trust ≠ model integrity
```

Those separations are the reason the system remains auditable as it grows.

# 21. Related Pages

See **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)** for data structures, **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)** for state transitions, and **[Integrity & Trust Model](Integrity-and-Trust-Model)** for the trust argument.

## Previous Page

**[2. Installation & Quick Start](Installation-and-Quick-Start)**

## Next Page

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**
