# Changelog / Release History

> This page records the major public release history of the **Topaz Offline Download Server** and the engineering evolution that led to the current **Topaz Offline Download Creator 7.0.3, Build 262** baseline.

The changelog focuses on functional, integrity, recovery, TLS, portability, and release-engineering changes. Internal test numbers are reserved mainly for **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**.

---

# 1. Current Stable Release

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
Status:  Current stable release baseline
```

Build 262 should be treated as one matched release set:

```text
Creator
Downloader
SHA-256 Verifier
Server Repeater
Manifests
Platform launchers
Certificate helpers
Embedded resources
```

Do not intentionally mix these artifacts with older builds.

---

# 2. Release Lineage

The modern project lineage can be summarized as:

```text
early downloader / repeater development
        ↓
integrity-aware repository management
        ↓
local HTTPS / certificate stabilization
        ↓
cross-platform launcher support
        ↓
dynamic recovery and manifest reconciliation
        ↓
Build 261
        ↓
post-261 integrity and recovery hardening
        ↓
Build 262
```

The major engineering themes have been:

- authoritative SHA-256 validation;
- independent verification;
- local HTTPS;
- certificate lifecycle;
- SNI and route ownership;
- dynamic recovery;
- Server Assets / Discovered Assets reconciliation;
- partial-download provenance;
- manifest TOCTOU protection;
- generated-artifact validation;
- cross-platform behavior.

---

# 3. Build 262 — Current Stable Release

```text
Version: 7.0.3
Build:   262
```

Build 262 is primarily an **integrity and state-consistency release**.

It preserves the mature Build 261 architecture while fixing concrete defects found during post-261 review.

Normal user workflow remains:

```text
Creator
      ↓
Downloader
      ↓
Verifier
      ↓
Repeater
```

---

# 4. Build 262 — Manifest TOCTOU Hardening

One important post-261 finding involved a time-of-check/time-of-use boundary in manifest loading.

Unsafe conceptual behavior:

```text
authenticate manifest A
        ↓
manifest file replaced
        ↓
parse manifest B
        ↓
trust B
```

Build 262 hardens this path so the same bytes that are authenticated are the bytes that are later parsed and trusted.

The required invariant is:

> **Authenticate and use the same manifest bytes.**

This protects against:

- concurrent replacement;
- cloud-sync races;
- manual edits during verification;
- malicious substitution;
- regeneration timing races.

---

# 5. Build 262 — Recovery State-Consistency Fix

Dynamic recovery can update several related pieces of state:

```text
physical file
Discovered Assets
Server Assets
Manifest Index
Error.txt status
```

These are not one filesystem transaction.

A concrete post-261 defect was found where:

```text
Discovered Assets write succeeds
        ↓
Server Assets write fails
```

leaving only half of the intended recovery state committed.

Build 262 treats this as incomplete state rather than successful recovery.

---

# 6. Build 262 — False-Fixed Prevention

The retry path also needed to avoid this unsafe sequence:

```text
existing Discovered record found
        ↓
physical file appears valid
        ↓
recovery assumes prior work finished
        ↓
Error.txt marked fixed
        ↓
Server Assets still missing
```

Build 262 prevents this false-success condition.

Recovery completion now depends on the complete expected relationship, not merely on one previously persisted record.

---

# 7. Build 262 — Recovery Reconciliation

The current recovery model requires compatible state across:

```text
Discovered Assets
        ↕
Server Assets
        ↕
physical file
```

where the current schema expects those relationships.

A rerun can reuse already-valid recovered state, but it must repair missing related state before the recovery is considered complete.

This improves idempotence.

---

# 8. Build 262 — Error.txt Semantics

`Topaz_Offline_Download_Creator_Error.txt` remains the runtime recovery bridge.

Build 262 reinforces:

```text
Found
      ≠
Fixed
```

and:

```text
file recovered
      ≠
full recovery committed
```

An unresolved item should not become fixed until all required state is reconciled.

---

# 9. Build 262 — Partial-Download Provenance Hardening

Another concrete post-261 issue involved partial files being resumed across incompatible source histories.

Unsafe example:

```text
partial bytes written from HTTP
        ↓
later attempt switches to HTTPS twin
        ↓
resume appends HTTPS bytes
        ↓
final file is attributed only to HTTPS
```

Even if final integrity happened to pass, the provenance claim would be inaccurate.

Build 262 hardens this boundary.

---

# 10. Build 262 — Source Changes Can Force Restart

The corrected rule is:

> **Do not blindly resume a partial when the recovery source or provenance changes incompatibly.**

Instead:

```text
restart transfer
```

or:

```text
replace the incompatible partial
```

This applies especially to:

- HTTP → HTTPS transitions;
- redirect-policy failures;
- source-host changes;
- rejected prior attempts.

---

# 11. Build 262 — Redirect-Generated Partials

A rejected request can still leave bytes on disk.

Therefore:

```text
request rejected
      ≠
partial is empty
```

Build 262 treats retained partial bytes as a trust-sensitive state that must be validated before reuse.

---

# 12. Build 262 — HTTP-to-HTTPS Recovery

The project continues to support legacy application-facing HTTP aliases where needed.

However, an approved HTTPS twin is preferred for recovery when available.

Build 262 makes the distinction clearer between:

```text
application-facing alias
```

and:

```text
actual retrieval source
```

Example:

```text
legacy HTTP request
      ↓
recover through HTTPS twin
      ↓
preserve HTTP alias for local serving
```

---

# 13. Build 262 — Provenance Accuracy

Recovered assets can preserve:

- original observed URL;
- actual recovery URL;
- protocol;
- redirect relationship;
- HTTP alias;
- HTTPS twin;
- measured SHA-256;
- measured size.

The final state should not claim a source that did not actually provide all accepted bytes.

---

# 14. Build 262 — Cross-Manifest Verification

The Verifier now plays an even more important role in recovered-state consistency.

A valid recovered asset can require:

```text
Discovered Assets
+
Server Assets
+
physical file
+
current Manifest Index
```

to agree.

One-sided recovered state is an integrity problem.

---

# 15. Build 262 — Creator Dead-Code Cleanup

Late release-candidate work removed confirmed dead Creator-only functions and aliases.

The cleanup was intentionally behavior-preserving.

Validation included:

- reference search;
- generated-artifact comparison;
- preservation of active migration/recovery functions;
- full self-test.

---

# 16. Build 262 — Generated Repeater Cleanup

A redundant/inactive generated Repeater definition was also removed.

The active integrity-aware implementation remained unchanged.

This reduced ambiguity without intentionally changing runtime behavior.

---

# 17. Build 262 — Conservative Release Policy

Build 262 followed a narrow-change policy:

```text
concrete functional/integrity defect
      ↓
smallest correct fix
```

rather than:

```text
speculative hardening
      ↓
unnecessary release churn
```

This became an important engineering discipline late in the release cycle.

---

# 18. Build 262 — Regression Coverage

Post-261 regression testing expanded around:

- manifest TOCTOU;
- partial recovery commits;
- false-fixed states;
- partial provenance;
- HTTP→HTTPS recovery;
- route ownership;
- HTTPS-only behavior;
- certificate behavior;
- generated-artifact consistency.

---

# 19. Build 262 — User-Facing Workflow

For users, the release does **not** require a new operating model.

The stable sequence remains:

```text
Run Creator
Run Downloader
Run Verifier
Start Repeater
```

The major improvements are internal trust and consistency guarantees.

---

# 20. Build 261 — Previous Stable Baseline

Build 261 was the previous major stable baseline and established much of the architecture that Build 262 later hardened.

Major Build 261 themes included:

- cross-platform release consolidation;
- SHA-256-aware Downloader/Verifier workflow;
- local HTTPS;
- short-lived certificate management;
- SNI/route ownership;
- platform launchers;
- ZIP-validation policy;
- improved self-test output;
- large-inventory support.

---

# 21. Build 261 — Cross-Platform Consolidation

The project evolved from Windows-first development into a cross-platform release for:

```text
Windows
Linux
macOS
```

The final Build 261 lineage removed internal Linux-fix naming from the public release identity.

---

# 22. Build 261 — Downloader / Verifier Separation

By Build 261, the core integrity architecture was established:

```text
Downloader:
acquire / validate / repair

Verifier:
independently inspect final repository
```

This separation remains fundamental in Build 262.

---

# 23. Build 261 — Authoritative Integrity Checks

Known assets used:

```text
expected size
+
authoritative SHA-256
```

where available.

A successful transfer alone was not considered proof of correctness.

---

# 24. Build 261 — Two-Pass Repair

The Downloader supported a two-pass model:

```text
Pass 1
      ↓
collect retryable failures
      ↓
Pass 2
      ↓
retry eligible items
```

The same integrity criteria applied on retry.

---

# 25. Build 261 — Found / Fixed Reporting

The project distinguished:

```text
Reported Found
```

from:

```text
Reported Fixed
```

This made it possible to see the difference between locating a problem and actually repairing it.

---

# 26. Build 261 — Repair Reports

SHA-256 repair reporting was integrated into the generated workflow.

Generated repair-report data could carry structured SHA-256 repair state back into Creator processing. The exact report filename is release-generated and should not be treated as a permanent public interface.

---

# 27. Build 261 — Debug SHA-256 Flag

The debug-only scan bypass was named:

```text
DEBUG_SKIP_FILE_SHA256_SCAN
```

Normal trusted operation still required full hash checking.

---

# 28. Build 261 — Embedded Local Test Resources

The project embedded local resources such as:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

These made self-test and route validation more deterministic.

---

# 29. Build 261 — Expected REJECTED Wording

Self-test output was clarified so a deliberately invalid candidate being rejected was shown as:

```text
Expected REJECTED behavior
```

rather than looking like an ordinary failure.

---

# 30. Build 261 — Manifest / Database Result

The self-test clearly separated:

```text
Manifest / Database : PASSED
```

from physical file verification.

This reinforced the separation between metadata trust and repository-byte trust.

---

# 31. Build 261 — Certificate Lifecycle

Build 261 substantially stabilized local HTTPS certificate behavior.

Certificate creation was tied to server startup so the Repeater could manage current TLS state dynamically.

---

# 32. Build 261 — Short-Lived Certificate Policy

The certificate policy evolved from a longer lifetime to the short-lived policy used by the mature release line.

The project settled on approximately:

```text
30-minute certificate lifetime
```

with rotation/current-state handling.

---

# 33. Build 261 — TLS Server Authentication EKU

The generated certificate was corrected to include:

```text
TLS Web Server Authentication
```

Extended Key Usage.

This improved compatibility with stricter TLS validation.

---

# 34. Build 261 — Certificate Prompt Ordering

The launcher established the rule:

```text
ask user first
      ↓
request elevation only after Yes
```

This was particularly important on Linux.

---

# 35. Build 261 — Linux Privilege Handling

Linux launcher behavior was refined so:

- system trust work could use `sudo`;
- the user was asked before elevation;
- normal Repeater runtime did not remain root unnecessarily.

This aligned the server with least-privilege operation.

---

# 36. Build 261 — Certificate CURRENT State

After successful installation, reruns could recognize:

```text
Certificate Installation (Local): CURRENT
```

and avoid unnecessary reinstall prompts.

---

# 37. Build 261 — Windows Removal Helper

Windows certificate-removal behavior was improved so canceled UAC did not leave only confusing raw PowerShell output.

The helper aimed for clearer cleanup status.

---

# 38. Build 261 — HTTP/HTTPS Collision Fix

A major Repeater fix separated HTTP and HTTPS connection state correctly.

SNI/hostname context was tied to the correct SSL socket and cleaned up on close.

This reduced the risk of one connection inheriting another route context.

---

# 39. Build 261 — SNI Per Connection

The intended model became:

```text
SSLSocket A ↔ Host A
SSLSocket B ↔ Host B
```

This is necessary because several Topaz hostnames can terminate on the same local server.

---

# 40. Build 261 — HTTPS-Only Route Test

A targeted self-test was added to prove that an HTTPS-owned route could not accidentally leak into HTTP handling.

This became an important route-ownership regression control.

---

# 41. Build 261 — Platform Launchers

Generated launchers were expanded for:

```text
Windows
Linux
macOS
```

and coordinated:

```text
[1/3] Local HTTPS Setup
[2/3] Network / Hosts Setup
[3/3] Repeater Server
```

---

# 42. Build 261 — Windows Launcher

The Windows Repeater launcher became a mature user-facing path with certificate setup, local routing, and server startup integrated.

---

# 43. Build 261 — Linux Launcher

Linux launcher work included:

- certificate prompt placement;
- sudo ordering;
- trust-store update;
- privilege drop;
- CURRENT-state detection.

---

# 44. Build 261 — macOS Launcher

macOS launcher support extended the generated package beyond Windows/Linux and established the third primary platform path.

---

# 45. Build 261 — ZIP Validation Policy

Build 261 refined archive validation:

```text
authoritative SHA-256 exists
      ↓
use hash as primary byte-identity check

no authoritative hash
      ↓
perform supplemental ZIP structural checks
```

This avoided redundant expensive scans.

---

# 46. Build 261 — Large ZIP Performance

The policy mattered especially for multi-gigabyte archives such as supplemental video dependencies.

Repeated archive scans could add significant runtime without strengthening byte identity beyond a matching authoritative hash.

---

# 47. Build 261 — Supplemental ZIPs

Supplemental archives such as:

```text
dependencies.zip
runner.zip
```

were tracked with authoritative hash data where available.

Resources without such hashes could still use ZIP-level validation.

---

# 48. Build 261 — Starlight Reporting

Known Starlight missing-file behavior was separated from generic ZIP validation so the actual missing resource could be reported directly.

---

# 49. Build 261 — Output Terminology Cleanup

Several user-facing messages were simplified or clarified.

One example was moving toward:

```text
Download integrity result
```

rather than weaker byte-count-oriented wording.

---

# 50. Build 261 — Manifest / Inventory Reporting

Reporting evolved to distinguish:

```text
Manifest Index
Inventory
Missing
Found
Fixed
```

and to better reflect logical vs. physical repository state.

---

# 51. Build 261 — Large Repository Scale

The mature Build 261 lineage was already operating with:

```text
hundreds of logical inventory entries
hundreds of unique physical files
well over 100 GB of assets
```

Exact counts changed as inventory and recovery evolved.

---

# 52. Build 261 — Static Analysis

The final Build 261 engineering phase included high-scoring Pylint audits of the generated tools.

The goal was not the numeric score alone; it was to ensure remaining warnings were understood and no useful suppression was hiding a real defect.

---

# 53. Build 261 — Release Candidate Stability

Late Build 261 review found no additional concrete functional/security defect requiring release-blocking changes.

That allowed the code to stabilize rather than continuing speculative modifications.

---

# 54. Earlier Milestone — Windows Repeater Stabilization

An earlier major milestone was reaching reliable Windows Repeater behavior.

This established the foundational:

```text
hosts routing
+
local HTTPS
+
model serving
```

architecture.

---

# 55. Earlier Milestone — Linux/macOS Expansion

Once Windows behavior was stable, the project expanded to Linux and macOS.

The difficult parts were not just Python syntax; they included:

- certificate stores;
- privilege elevation;
- hosts-file behavior;
- launcher format.

---

# 56. Earlier Milestone — Certificate Generation at Runtime

Certificate creation moved from earlier generation stages to Repeater startup.

This allowed the active server to decide whether current TLS material needed regeneration.

---

# 57. Earlier Milestone — Route Ownership

The Repeater evolved toward explicit identity using:

```text
protocol
+
hostname
+
path
```

rather than a flattened filename/path model.

This became essential as more host families were added.

---

# 58. Earlier Milestone — Dynamic Recovery

The project expanded beyond static inventory through runtime discovery.

The Repeater could record an approved unknown request, and the Creator could later recover and reconcile it.

---

# 59. Earlier Milestone — Error.txt Workflow

`Topaz_Offline_Download_Creator_Error.txt` became the bridge between:

```text
runtime observation
```

and:

```text
controlled Creator recovery
```

This allowed the server to remain conservative instead of automatically proxying unknown requests.

---

# 60. Earlier Milestone — Two-Manifest Architecture

Recovery state became divided between:

```text
Server Assets
```

and:

```text
Discovered Assets
```

so learned runtime state could be preserved without automatically becoming server-trusted state.

---

# 61. Earlier Milestone — Manifest Index

The Manifest Index introduced an integrity-aware anchor for generated manifest state.

This established the principle:

```text
parseable JSON
      ≠
trusted manifest
```

---

# 62. Earlier Milestone — Logical vs. Physical Inventory

The project learned to distinguish:

```text
Logical Inventory Entries
```

from:

```text
Unique Physical Files
```

because multiple logical URLs can map to the same physical bytes.

---

# 63. Earlier Milestone — Hostname Coverage

The project expanded across host families including:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

---

# 64. Earlier Milestone — Supported Application Families

Reference support grew across:

```text
Gigapixel
Photo AI
Video
Sharpen AI
legacy VEAI infrastructure
```

The compatibility baseline also preserves multiple generations within those product families. Gigapixel version numbering later reset: the Gigapixel 8.x line is older than the later reset Gigapixel 1.x line, so numeric major versions should not be compared across that reset as a simple chronology. Photo AI follows its own version history.

---

# 65. Earlier Milestone — Sharpen HTTP/HTTPS Behavior

Sharpen helped establish an important pattern:

```text
application requests HTTP
      ↓
approved HTTPS twin available
      ↓
recover securely
      ↓
preserve HTTP alias locally
```

This became part of the general recovery model.

---

# 66. Earlier Milestone — Provenance Awareness

As dynamic recovery matured, the project increasingly preserved:

- observed source;
- actual retrieval source;
- alias relationship;
- measured size;
- measured SHA-256.

Build 262 later strengthened those rules.

---

# 67. Earlier Milestone — Large-File Handling

Video and supplemental assets introduced:

- multi-gigabyte transfers;
- partial files;
- retry;
- long SHA-256 scans;
- substantial storage requirements.

The project evolved from a simple downloader into a long-term repository-management system.

---

# 68. Earlier Milestone — Generated-Artifact Auditing

Late release engineering increasingly compared generated artifacts between source revisions.

This answered questions like:

```text
Did this source cleanup alter runtime behavior?
```

with evidence rather than assumption.

---

# 69. Earlier Milestone — Release Discipline

The project adopted a strong late-stage rule:

> Change release-candidate code only for a concrete functional, integrity, security, or portability defect.

This reduced unnecessary churn and made regressions easier to control.

---

# 70. Build 261 → Build 262 Summary

The most important distinction is:

```text
Build 261:
mature cross-platform feature baseline

Build 262:
post-261 integrity and recovery hardening
```

Build 262 keeps the architecture users already know while improving behavior under interrupted or inconsistent state.

---

# 71. Build 261 → 262 Comparison

| Area | Build 261 | Build 262 |
| --- | --- | --- |
| Core workflow | Established | Preserved |
| Downloader / Verifier separation | Established | Preserved |
| Local HTTPS | Established | Preserved |
| Certificate lifecycle | Established | Preserved |
| SNI / route ownership | Established | Preserved and regression-tested |
| Dynamic recovery | Established | Hardened |
| Two-manifest model | Established | Stronger reconciliation |
| Manifest integrity | Established | TOCTOU hardened |
| Partial resume | Supported | Provenance boundary hardened |
| HTTP→HTTPS recovery | Supported | Source semantics tightened |
| False `Fixed` prevention | Basic semantics | Explicit consistency fix |
| Creator cleanup | Some dead code remained | Confirmed cleanup |
| Generated Repeater cleanup | Residual duplicate inactive definition | Cleaned |
| Regression coverage | Strong | Expanded around post-261 defects |

---

# 72. What Did Not Change in Build 262

Users do not need a new conceptual workflow.

The release still uses:

```text
Creator
Downloader
Verifier
Repeater
```

and the same trust architecture.

Build 262 is mainly about making those state transitions safer.

---

# 73. Upgrade Path from Build 261

Recommended sequence:

```text
1. Stop Build 261 Repeater
2. Run Build 261 Verifier
3. Create a verified backup
4. Install/place Build 262 Creator
5. Run Build 262 Creator
6. Allow migration/reconciliation
7. Run Build 262 Downloader
8. Run Build 262 Verifier
9. Start Build 262 Repeater
10. Retest applications
11. Create a new verified Build 262 backup
```

---

# 74. Do Not Mix Build 261 and 262 Tools

Avoid combinations such as:

```text
Build 262 Creator
Build 261 Verifier
Build 262 Repeater
Build 261 manifests
```

If there is any doubt, regenerate the complete Build 262 package.

---

# 75. Backward Repository Continuity

Valid Build 261 assets do not need to be discarded.

The Build 262 Creator should preserve and migrate compatible trusted state.

The new Verifier provides the final confirmation.

---

# 76. Public Releases vs. Internal Test Numbers

The public changelog focuses on:

```text
Build 261
Build 262
```

Internal test names are engineering checkpoints.

They are useful for debugging chronology but should not be treated as separate public releases.

---

# 77. Late Build 262 Release-Candidate Work

The final development sequence concentrated on:

- manifest consistency;
- recovery retry behavior;
- TOCTOU;
- partial provenance;
- migration/reconciliation;
- generated Repeater structure;
- dead Creator code;
- stale test/comment cleanup;
- artifact comparison.

The public result is Build 262.

---

# 78. Versioning Philosophy

Public version/build identifiers should make the active release unambiguous.

Internal suffixes and temporary test labels should stay in engineering archives once the release is finalized.

---

# 79. Release Artifact Set

A complete stable release includes:

```text
Creator source
generated Downloader
generated Verifier
generated Repeater
platform launchers
certificate helpers
manifests
embedded resources
```

These files together define the release behavior.

---

# 80. Release Validation Expectations

Before promotion:

- [ ] Creator source compiles.
- [ ] Generated programs compile.
- [ ] `tabnanny` passes.
- [ ] Static-analysis review is acceptable.
- [ ] Embedded tests pass.
- [ ] Expected rejection tests pass.
- [ ] Downloader tests pass.
- [ ] Verifier tests pass.
- [ ] Manifest tests pass.
- [ ] Recovery-consistency tests pass.
- [ ] Partial-provenance tests pass.
- [ ] HTTP/HTTPS route tests pass.
- [ ] SNI tests pass.
- [ ] Certificate tests pass.
- [ ] Platform launcher tests pass.
- [ ] Full Creator self-test passes.
- [ ] No known release-blocking defect remains.

---

# 81. Release Comparison Principle

When reviewing two versions, distinguish:

```text
Creator source changed
```

from:

```text
generated runtime behavior changed
```

A source cleanup can be behavior-preserving.

Generated-artifact comparison helps prove the difference.

---

# 82. Changelog Scope

This changelog prioritizes changes that affect:

- correctness;
- integrity;
- recovery;
- portability;
- TLS;
- routing;
- runtime compatibility.

Pure formatting/refactor changes are included only when they help explain release confidence.

---

# 83. Historical Milestone Timeline

A compact evolution:

```text
Local downloader
      ↓
Integrity-aware downloader
      ↓
Independent Verifier
      ↓
Local HTTP server
      ↓
Local HTTPS / certificates
      ↓
SNI / host-aware Repeater
      ↓
Cross-platform launchers
      ↓
Manifest Index
      ↓
Server Assets / Discovered Assets
      ↓
Dynamic recovery
      ↓
HTTP→HTTPS source preference
      ↓
Build 261
      ↓
TOCTOU + recovery consistency hardening
      ↓
Build 262
```

---

# 84. Current Release Guidance

For new installations and normal use:

```text
Use Topaz Offline Download Creator 7.0.3 (262)
```

Build 261 remains an important historical stable baseline.

---

# 85. Upgrade Checklist

From Build 261:

- [ ] Confirm Build 261 repository is verified.
- [ ] Back up the complete repository.
- [ ] Stop the old Repeater.
- [ ] Run Build 262 Creator.
- [ ] Review migration/reconciliation.
- [ ] Run Build 262 Downloader.
- [ ] Run Build 262 Verifier.
- [ ] Confirm certificate state.
- [ ] Start Build 262 Repeater.
- [ ] Retest applications.
- [ ] Back up the new verified state.

---

# 86. Where to Go Next

The final wiki page documents the internal engineering methodology, design rationale, release-candidate workflow, and detailed development notes behind the project:

**[19. Developer / Engineering Notes](Developer-and-Engineering-Notes)**

Related pages:

- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Known Limitations](Known-Limitations)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Supported Applications & Versions](Supported-Applications-and-Versions)**

---

## Previous Page

**[17. Known Limitations](Known-Limitations)**

## Next Page

**[19. Developer / Engineering Notes](Developer-and-Engineering-Notes)**