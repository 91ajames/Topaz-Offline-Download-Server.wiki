# Changelog / Release History

> This page records the major public changes and engineering milestones of the **Topaz Offline Download Server**.

The changelog concentrates on changes that affect operation, integrity, recovery, routing, portability, and preservation rather than every internal source edit.

---

# 1. Current Implementation

```text id="y2nff4"
Topaz Offline Download Creator 7.0.3
Build 262
```

The generated package should be treated as one coordinated set:

```text id="yjbjs4"
Creator
Downloader
SHA-256 Verifier
Server Repeater
Manifests
Platform launchers
Certificate helpers
Embedded resources
```

Generated components and manifests from unrelated releases should not be mixed casually.

---

# 2. Release Direction

The modern project evolved roughly through:

```text id="legttx"
local resource hosting
        ↓
integrity-aware downloading
        ↓
independent verification
        ↓
local HTTPS
        ↓
host-aware routing
        ↓
cross-platform support
        ↓
dynamic discovery/recovery
        ↓
manifest reconciliation
        ↓
filesystem and state-integrity hardening
```

The architecture became progressively more concerned with proving that repository state is correct rather than merely proving that a transfer completed.

---

# 3. Main Changes in the Current Release

The current release preserves the established Creator → Downloader → Verifier → Repeater architecture while expanding and hardening several areas:

* selectable application/version installation;
* recovery-state consistency;
* manifest byte-identity protection;
* safer partial-download handling;
* filesystem path and object-identity protection;
* descriptor-bound download writes;
* bounded transfer sizes;
* stronger generated-program integrity checks;
* route-ownership validation;
* recovery/report reconciliation;
* deterministic regeneration;
* expanded regression coverage.

---

# 4. Selectable Installation Profiles

The Creator can now record which optional application/version groups should be included in the active offline installation.

This allows a user to avoid downloading every preserved application generation when only a smaller set is required.

Conceptually:

```text id="i9p6y7"
complete preserved inventory
        ↓
user selects required versions
        ↓
selection saved
        ↓
Downloader / Verifier use selected requirements
```

The full frozen inventory is still structurally validated even when only a subset is active.

---

# 5. Selection Does Not Disable Core Recovery

Optional application groups can be selected or omitted, but the shared recovery infrastructure remains part of the generated environment.

The selection system does not weaken:

* integrity checking;
* discovered inventory handling;
* recovered-asset handling;
* manifest validation;
* recovery-state reconciliation.

Selection changes the required optional asset set, not the standard used to trust those assets.

---

# 6. Version-Selection Safety

Selection data is schema-validated before use.

Invalid or malformed profile data is rejected rather than silently interpreted.

The Creator also prevents incompatible selections where two alternatives are intended to represent mutually exclusive current application choices.

This keeps the Downloader and Verifier working from one consistent selected inventory.

---

# 7. Manifest Byte-Identity Protection

Manifest validation was strengthened against a time-of-check/time-of-use problem.

Unsafe sequence:

```text id="hgng5y"
validate manifest A
        ↓
pathname replaced
        ↓
parse manifest B
        ↓
treat B as validated
```

The corrected invariant is:

> **The manifest bytes validated must be the bytes consumed.**

This protects both against deliberate replacement and ordinary concurrent changes.

---

# 8. Recovery State Consistency

Dynamic recovery can affect several pieces of state:

```text id="6oz7wf"
physical file
+
Discovered Assets
+
Server Assets
+
Manifest Index
+
Error.txt state
```

These writes cannot be assumed to succeed as one atomic filesystem operation.

The current recovery logic therefore detects incomplete state and reconciles it on rerun rather than treating a partially completed update as successful.

---

# 9. False-Fixed Prevention

A recovered file is not sufficient by itself to close an unresolved recovery entry.

The project reinforces:

```text id="kfdnzc"
Found
≠
Fixed
```

and:

```text id="2bl94d"
file recovered
≠
recovery fully committed
```

Required related state must be consistent before an unresolved item is treated as fixed.

---

# 10. Recovery Rerun Safety

Recovery was strengthened so interrupted operations can be rerun safely.

The intended behavior is:

```text id="32jlmh"
inspect surviving state
        ↓
validate what remains correct
        ↓
repair missing relationships
        ↓
avoid duplicate records
        ↓
complete reconciliation
```

This is especially important when one manifest update succeeds and another operation fails afterward.

---

# 11. Partial-Download Integrity

Partial files are treated as trust-sensitive state rather than automatically reusable transfer progress.

The current logic distinguishes between:

* valid resumable state;
* incompatible retained state;
* hashless cross-run state;
* full-size candidate state;
* rejected or failed prior transfers.

The central rule is:

```text id="39b9ha"
partial exists
      ≠
safe to resume
```

---

# 12. Source Changes and Resume

A retained partial is not blindly resumed when its acquisition context is no longer compatible.

If required, the transfer restarts from a clean state instead of combining bytes whose history can no longer be established reliably.

This keeps the recorded provenance aligned with the bytes that were actually accepted.

---

# 13. Descriptor-Bound Download Writes

The Downloader's write path was strengthened so transfer tools write through a file object opened and controlled by the Downloader.

Conceptually:

```text id="x8sj5p"
Downloader opens managed partial
        ↓
transfer backend writes to that object
        ↓
Downloader validates resulting object
```

This reduces reliance on a mutable output pathname during the active transfer.

---

# 14. Filesystem Object Identity

Repository integrity now explicitly includes the identity of the filesystem object being modified.

The Downloader can establish an expected object identity and verify that the managed pathname still refers to that object before later operations such as:

* promotion;
* final hashing;
* cleanup;
* deletion.

This addresses the broader rule:

```text id="h8x0bm"
pathname checked earlier
        ≠
same object guaranteed later
```

---

# 15. Link and Junction Protection

Managed repository paths receive additional checks for filesystem redirection.

Relevant conditions include:

* symbolic links;
* Windows junctions;
* reparse points;
* non-regular managed objects.

The project is intended to fail closed when the managed repository hierarchy no longer represents the expected location.

---

# 16. Hard-Linked Partial Protection

Downloader-managed partial files are expected to represent transfer objects under exclusive control.

A hard-linked partial can cause writes through one pathname to modify another pathname referring to the same underlying object.

The current Downloader therefore rejects unsafe linked partial state where exclusive ownership is required.

---

# 17. Identity-Bound Cleanup

Cleanup operations were strengthened along with writes.

Unsafe behavior would be:

```text id="vgd09d"
decide to remove object A
        ↓
pathname replaced with object B
        ↓
blindly remove B
```

Where identity is available, cleanup checks that the managed pathname still represents the expected object.

Refusing an ambiguous cleanup is preferable to deleting an unrelated replacement.

---

# 18. Safer Promotion

A completed transfer remains staged until its required validation succeeds.

The current promotion model is:

```text id="4ra7vc"
acquire candidate
      ↓
validate candidate
      ↓
confirm managed identity
      ↓
promote
      ↓
validate installed result
```

An invalid replacement is not intentionally promoted over the final repository path.

---

# 19. Bounded Transfer Writes

Expected size now contributes to write safety as well as integrity checking.

Where the expected size is known, the active transfer is constrained by the amount of data still permitted.

Unknown-size acquisitions are also subject to a defined maximum acquisition boundary.

This prevents an unexpected endpoint from writing without a project-controlled limit.

---

# 20. Support-Asset Installation

Some recovered support content uses a private capture-and-install path.

The general sequence is:

```text id="8r6c4b"
capture response privately
        ↓
establish size / SHA-256
        ↓
copy to exclusive managed stage
        ↓
re-check copied bytes
        ↓
promote
        ↓
validate installed result
```

This avoids publishing unvalidated response data directly into its final managed pathname.

---

# 21. Generated-Program Integrity

The Creator-generated programs and launchers are treated as a matched runtime set.

Validation now includes stronger checks capable of detecting when a generated runtime program changes after generation.

This reduces the chance of accidentally running:

```text id="i50min"
new Creator
+
old Downloader
```

or another mixed generated state without detection.

---

# 22. Route Ownership

Serving remains based on explicit known host/path ownership rather than broad filesystem exposure.

Ordinary known model routes can be made available locally through the protocol handling defined by the current route map, while specially designated probe/support routes can remain explicitly HTTPS-only.

A physical file being present does not automatically create a serving route.

The Repeater continues to use deny-by-default behavior for unowned host/path combinations.

---

# 23. Upstream Acquisition Remains Separate

Local serving compatibility and upstream acquisition policy remain separate concerns.

A model route being available locally does not mean the Downloader is allowed to weaken its upstream retrieval requirements.

The current Downloader prefers protected upstream acquisition rather than treating local protocol compatibility as source authority.

---

# 24. Expanded Recovery Discovery

The recovery system continues to support resources discovered from real application activity.

The flow remains:

```text id="hc85dd"
runtime request
      ↓
Error.txt
      ↓
Creator recovery
      ↓
source/resource validation
      ↓
repository update
      ↓
Verifier
```

The Repeater remains conservative rather than becoming a general-purpose transparent proxy.

---

# 25. Provenance Preservation

Recovered state can retain relationships between:

* application-facing request;
* actual retrieval source;
* logical route;
* physical file;
* measured size;
* measured SHA-256;
* discovered inventory state.

The source used to obtain a file does not have to be identical to the route later used by the application, but that relationship must remain explicit.

---

# 26. ZIP Validation Policy

Archive validation continues to use the strongest useful evidence without performing redundant work.

Where authoritative SHA-256 exists:

```text id="ggqc6d"
SHA-256
=
primary byte-identity check
```

Where authoritative SHA-256 is unavailable, supplemental ZIP checks can include:

* archive structure;
* central-directory validity;
* CRC/content validation.

This avoids repeatedly deep-scanning very large archives when a stronger authoritative byte-identity check already exists.

---

# 27. Independent Verification

The established separation remains:

```text id="p46i00"
Downloader
=
acquire / repair / install
```

```text id="pv93vk"
SHA-256 Verifier
=
independently inspect final repository
```

This prevents the component modifying the repository from being the only component declaring its final state correct.

---

# 28. Local HTTPS and Certificates

The mature release line retains the local HTTPS architecture developed during the previous build generation.

Important behavior includes:

* hostname-aware TLS;
* SNI;
* local trust installation;
* TLS Web Server Authentication EKU;
* certificate-current detection;
* automatic short-lived certificate lifecycle;
* Windows, Linux, and macOS integration.

The local certificate lifetime remains approximately:

```text id="v211b9"
30 minutes
```

with current-state and rotation handling.

---

# 29. Cross-Platform Support

The generated environment supports:

```text id="c64l9h"
Windows
Linux
macOS
```

Platform integration includes more than portable Python.

It also includes:

* launchers;
* certificate installation;
* privilege handling;
* trust stores;
* hosts-file behavior;
* filesystem semantics.

Normal server operation should remain unprivileged where practical, with elevation limited to operations that actually require it.

---

# 30. Testing and Regression Coverage

Regression coverage has expanded alongside the integrity model.

Major current areas include:

* manifest byte identity;
* manifest relationships;
* partial recovery state;
* false-fixed prevention;
* partial resume;
* filesystem path substitution;
* descriptor-bound transfers;
* link/junction handling;
* transfer limits;
* install selection;
* route ownership;
* HTTP/range behavior;
* generated-program integrity;
* certificate logic;
* deterministic regeneration.

Expected rejection of deliberately invalid state remains a successful test outcome.

---

# 31. Previous Build Baseline

The previous build generation established much of the mature architecture that the current release retains.

Major capabilities already established included:

* SHA-256-aware acquisition and verification;
* independent Verifier;
* two-pass repair behavior;
* Found / Fixed reporting;
* local HTTP/HTTPS serving;
* SNI-aware hostname handling;
* certificate lifecycle management;
* cross-platform launchers;
* logical vs. physical inventory;
* Manifest Index;
* Server Assets;
* Discovered Assets;
* dynamic recovery;
* Error.txt recovery bridge;
* supplemental ZIP validation.

The current release primarily extends and hardens those foundations rather than replacing the overall architecture.

---

# 32. Major Historical Milestones

A compact project history is:

```text id="3h2ltc"
local resource downloader
        ↓
file integrity checking
        ↓
SHA-256 repair workflow
        ↓
independent Verifier
        ↓
local server
        ↓
local HTTPS / certificate trust
        ↓
host-aware SNI routing
        ↓
Windows / Linux / macOS launchers
        ↓
Manifest Index
        ↓
Server Assets / Discovered Assets
        ↓
dynamic runtime recovery
        ↓
state-consistency hardening
        ↓
filesystem/object-identity hardening
        ↓
selectable application installation
```

---

# 33. Upgrade Guidance

When moving from an older generated package:

```text id="arf3n3"
verify existing repository
        ↓
create full backup
        ↓
stop old Repeater
        ↓
run current Creator
        ↓
review migration / reconciliation
        ↓
run current Downloader
        ↓
run current Verifier
        ↓
confirm certificate state
        ↓
start Repeater
        ↓
test applications
```

Do not replace individual generated components selectively unless there is a specific engineering reason to do so.

---

# 34. New Backup Baseline

After an upgrade, the preferred new backup point is:

```text id="52sfve"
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

This preserves a coherent repository and metadata state rather than merely a directory of downloaded files.

---

# 35. Changelog Scope

This page intentionally records changes that affect:

```text id="5ras0c"
correctness
integrity
recovery
routing
portability
TLS
runtime behavior
repository preservation
```

Pure formatting, equivalent source cleanup, lint-only changes, and other behavior-preserving edits are not listed individually unless they materially help explain release confidence.

Detailed engineering rationale belongs on **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**.

---

# 36. Where to Go Next

The next page documents the deeper engineering decisions and defect classes behind the current design:

**[19. Developer / Engineering Notes](Developer-and-Engineering-Notes)**

Related pages:

* **[Testing & Self-Test](Testing-and-Self-Test)**
* **[Known Limitations](Known-Limitations)**
* **[Integrity & Trust Model](Integrity-and-Trust-Model)**
* **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
* **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
* **[Supported Applications & Versions](Supported-Applications-and-Versions)**

---

## Previous Page

**[17. Known Limitations](Known-Limitations)**

## Next Page

**[19. Developer / Engineering Notes](Developer-and-Engineering-Notes)**
