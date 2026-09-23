# Changelog / Release History

> This page records the major public release history of the **Topaz Offline Download Server** and the engineering changes that produced the current release.

Internal development checkpoint names are intentionally excluded. Public history is organized by released behavior, defects fixed, trust-model changes, and compatibility work.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

Build 262 is the current public baseline documented by this wiki.

Treat the Creator and the generated package as one matched release set.

---

# 2. Release Lineage

The modern release lineage is:

```text
early downloader / local server
        ↓
integrity-aware repository management
        ↓
independent SHA-256 verification
        ↓
local HTTPS / host-aware Repeater
        ↓
cross-platform launcher support
        ↓
dynamic recovery / manifest reconciliation
        ↓
7.0.0 Build 261
        ↓
selection + state-consistency + filesystem hardening
        ↓
7.0.3 Build 262
```

---

# 3. Public Release Summary

| Release | Build | Role |
| --- | ---: | --- |
| **7.0.3** | **262** | Current synchronized release baseline |
| **7.0.0** | **261** | Previous major stable baseline |

Build 262 preserves the mature Build 261 architecture while extending and hardening it.

---

# 4. Build 262 — Main Theme

Build 262 is primarily a:

```text
state consistency
+
integrity
+
recovery
+
filesystem safety
+
installation-selection
```

release.

The normal project roles remain:

```text
Creator
Downloader
SHA-256 Verifier
Server Repeater
```

but the relationships between them are more strictly defined.

---

# 5. Build 262 — Installation Selection

The Creator now persists an explicit installation profile instead of assuming every optional application generation must be physically present.

Current selectable groups include:

## Current

- Gigapixel 1.3.1;
- Photo 1.6.1;
- Video 1.6.1 **or** Video 1.7.0.

## Legacy

- Gigapixel 8.4.4;
- Photo AI 4.0.1;
- Video AI 7.1.5;
- Sharpen AI 4.1.0.

Shared Raw Models remain mandatory.

Dynamic recovery/discovered state also remains mandatory.

---

# 6. Build 262 — Current Video Choice

The current Video profile is mutually exclusive:

```text
Video 1.6.1
     or
Video 1.7.0
```

not both simultaneously in the normal active profile.

This allows the user to avoid downloading both large current Video generations when only one is needed.

---

# 7. Build 262 — Selected Physical Requirements

The Creator, Downloader, and Verifier now distinguish:

```text
complete frozen inventory trust
```

from:

```text
active selected physical requirements
```

The entire frozen manifest set is still authenticated.

Selection reduces the physical file set required for the active installation.

---

# 8. Build 262 — Persistent Selection State

The Creator writes the resolved profile to:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Install_Selection.json
```

The Downloader and Verifier consume the same validated state.

They no longer independently infer which optional application groups should be active.

---

# 9. Build 262 — Selection Compatibility

For repositories created before installation selection existed, a missing saved selection retains the historical full-install fallback.

This prevents an older repository from silently becoming under-selected merely because the new profile file is absent.

---

# 10. Build 262 — Selection and Repair State

SHA-256 repair state belongs to a particular active requirement set.

When the installation selection changes, stale repair state can be cleared when it no longer applies safely to the new profile.

---

# 11. Build 262 — Expanded Current Inventory

The current frozen release adds the newer captured Video 1.7.0 inventory alongside the existing current/legacy groups.

The project now preserves eleven frozen snapshot groups before dynamic discovered additions.

Exact physical requirements still depend on the active install selection.

---

# 12. Build 262 — Gigapixel Versioning Clarification

Gigapixel's numbering reset is now reflected consistently in the project documentation and selection model.

```text
Gigapixel 8.4.4
=
older legacy line
```

```text
Gigapixel 1.3.1
=
later post-reset line
```

The numeric major version alone is not a valid chronology across that reset.

---

# 13. Build 262 — Manifest TOCTOU Hardening

A major integrity finding concerned manifest time-of-check/time-of-use behavior.

Unsafe sequence:

```text
authenticate manifest A
        ↓
pathname replaced
        ↓
parse manifest B
        ↓
accept B under A's authentication
```

The current invariant is:

> **The manifest bytes authenticated must be the manifest bytes parsed and used.**

---

# 14. Build 262 — Frozen vs. Dynamic Manifest Separation

The trust model is now explicit:

```text
Manifest Index
      ↓
pins frozen snapshots
```

while:

```text
Discovered Inventory
Discovered Assets
Server Assets
```

are mutable runtime state with their own schema, payload-checksum, provenance, and reconciliation rules.

Dynamic recovery does not rewrite frozen inventory authority merely to record a newly observed resource.

---

# 15. Build 262 — Dynamic Recovery State Consistency

Recovery can affect several durable objects:

```text
physical file
Discovered Inventory or Discovered Assets
Server Assets
Error.txt
supporting provenance/checkpoint state
```

These are separate writes.

Build 262 treats interrupted one-sided state as something to reconcile rather than as automatic success.

---

# 16. Build 262 — False-Fixed Prevention

A previously persisted discovery record is not enough to prove the whole recovery completed.

The unsafe state:

```text
valid physical file
+
valid discovered record
+
missing required Server Assets state
+
Error.txt marked Fixed
```

is explicitly rejected by the current recovery model.

---

# 17. Build 262 — Found Is Not Fixed

The project-wide reporting rule is reinforced:

```text
Found
≠
Fixed
```

`Found` can mean that a source, file, or valid candidate exists.

`Fixed` means the previously unresolved condition has been corrected across all required persistent state.

---

# 18. Build 262 — Report Closure Ordering

Recovery closure follows durable state.

Conceptually:

```text
physical recovery
      ↓
provenance / discovered commit
      ↓
Server Assets reconciliation where required
      ↓
REPORTED-FIXED
```

Error.txt must not be closed early.

---

# 19. Build 262 — Durable Recovery Survives Report Failure

If the recovered bytes and persistent recovery state are already valid but Error.txt cannot be rewritten:

```text
preserve durable recovered state
      ↓
leave report unresolved
      ↓
reconcile on next Creator run
```

The project does not throw away correct recovered state just because the final reporting step failed.

---

# 20. Build 262 — Cancellation-Safe Final Recovery Commit

Ctrl+C during the narrow final recovery commit is handled so an already completed validated recovery does not unnecessarily become half-committed.

The durable commit can finish before the pending cancellation is raised.

---

# 21. Build 262 — HTTP Observation / HTTPS Acquisition

Application-facing HTTP identity and upstream acquisition are now more clearly separated.

For eligible first-time HTTP observations:

```text
observed HTTP route
      ↓
construct approved HTTPS twin
      ↓
acquire through HTTPS
      ↓
preserve application-facing identity/provenance
```

Local HTTP compatibility is not used as first-time plaintext recovery authority.

---

# 22. Build 262 — No Plaintext Bootstrap

If an acceptable HTTPS twin cannot be established for first-time HTTP discovery:

```text
leave unresolved
```

The project does not silently establish new trusted hashless bytes from arbitrary plaintext HTTP.

---

# 23. Build 262 — Redirect Policy

Redirects are treated as trust-boundary transitions.

A redirect can change:

- protocol;
- hostname;
- path;
- capability identity.

An incompatible redirect is rejected rather than followed solely because the transfer utility permits it.

---

# 24. Build 262 — Alias Verification

When a new source URL is proposed for an already trusted recovered destination, Build 262 does not simply assign that alias.

Instead:

```text
download isolated candidate
      ↓
measure candidate identity
      ↓
compare with trusted destination
```

Only identical bytes allow the provenance/alias relationship to expand.

---

# 25. Build 262 — Partial Provenance

A retained `.part` file is no longer treated as safely resumable merely because it exists.

The project distinguishes:

```text
existing partial bytes
```

from:

```text
bytes bound to the expected object/source relationship
```

---

# 26. Build 262 — Authenticated Hashless Resume

First-time hashless recovery can resume across runs only when retained bytes are bound to authenticated recovery checkpoint state.

The checkpoint can bind:

- accepted HTTPS source;
- partial size;
- partial SHA-256;
- total object size where known;
- remote continuation identity.

If the remote continuation cannot prove the same object:

```text
restart from zero
```

---

# 27. Build 262 — Legacy Partial Handling

Legacy/unbound hashless partials are not automatically trusted.

They can be discarded and reacquired instead of being combined with newly authenticated recovery bytes.

This closes the earlier mixed-source partial boundary.

---

# 28. Build 262 — Write-Time Transfer Limits

The current Downloader and Creator recovery paths enforce acquisition limits while bytes are being written.

Unexpected oversized responses are stopped at the active boundary instead of being allowed to fill disk and only being rejected afterward.

---

# 29. Build 262 — Descriptor-Bound Transfer Writes

Transfer payloads are written through already-opened managed file objects rather than allowing the external transfer utility to reopen arbitrary managed destination paths.

Conceptually:

```text
validate/open partial
      ↓
hold object identity
      ↓
transfer stdout
      ↓
held descriptor
```

This narrows filesystem substitution races.

---

# 30. Build 262 — Filesystem Object Identity

The project now treats:

```text
pathname
```

and:

```text
underlying filesystem object
```

as distinct security/integrity concepts.

Controls cover:

- symlinks;
- junctions/reparse points;
- hard-linked partials;
- parent replacement;
- pre-promotion substitution;
- post-promotion substitution;
- identity-aware cleanup.

---

# 31. Build 262 — Safe Promotion

Replacement now follows the stronger pattern:

```text
preserve old destination
      ↓
acquire candidate
      ↓
validate candidate
      ↓
managed promotion
      ↓
validate installed destination
```

Validation does not end simply because the candidate passed before replacement.

---

# 32. Build 262 — Transfer-Tool Configuration Isolation

Integrity-sensitive downloads are isolated from user transfer configuration.

Current generated behavior uses:

```text
curl -q
```

and, where wget is used:

```text
wget --no-config --no-netrc
```

This prevents unrelated local proxy/config/credential state from silently changing acquisition behavior.

---

# 33. Build 262 — Hosts-File Feedback Protection

Downloader and Creator recovery now explicitly guard against attempting an upstream acquisition while the target hostname is still redirected to the local Repeater.

The correct workflow is:

```text
temporarily restore upstream resolution
      ↓
download/recover
      ↓
restore local mapping
```

The project blocks the loop rather than trusting replayed local bytes as upstream content.

---

# 34. Build 262 — Local Route Model

Ordinary exact known model routes now use the same host/path ownership on local:

```text
HTTP
```

and:

```text
HTTPS
```

where they belong to the normal model route set.

This is a local compatibility rule.

Upstream acquisition remains stricter.

---

# 35. Build 262 — HTTPS-Only Special Routes

The deterministic probe/support routes remain exact HTTPS-only routes.

The current route model continues to reject:

- HTTP downgrade;
- wrong host;
- alternate-case path;
- unowned route combinations.

---

# 36. Build 262 — Generic Filesystem Serving Remains Blocked

The Repeater still does not expose every physical file under `Mirror/`.

The rule remains:

```text
physical file exists
      ≠
route is authorized
```

Explicit route ownership is required.

---

# 37. Build 262 — Range Serving

Owned resources support application-facing single-range behavior:

```text
200  full GET
206  satisfiable single range
206  ranged HEAD headers
416  unsatisfiable range
```

This improves compatibility while keeping access restricted to owned routes.

---

# 38. Build 262 — SNI Isolation

HTTPS hostname state remains connection-local.

One TLS connection must not grant route authority to another socket, including a concurrent HTTP connection from the same client.

Connection-specific SNI state is cleaned up when the connection closes.

---

# 39. Build 262 — Two-Tier Certificate Architecture

The current certificate model separates:

```text
Topaz Offline Root CA
      ↓ signs
server leaf certificate
```

The public Root CA is the trust anchor.

The rotating server leaf is not imported as a trusted root.

---

# 40. Build 262 — Root CA Policy

Current Root CA policy:

```text
maximum lifetime: 4 hours
renewal window:   31 minutes
```

The Root CA private key remains server-side.

Only the public CA is packaged for client trust.

---

# 41. Build 262 — Server Leaf Policy

Current server-leaf policy:

```text
maximum lifetime: 30 minutes
renewal window:    5 minutes
```

Normal leaf rotation does not require reinstalling the Root CA while the same CA remains valid.

---

# 42. Build 262 — Root CA Rollover History

When the Root CA rolls over, the project preserves authenticated public CA history.

This allows generated cleanup helpers to later identify and remove historical managed trust anchors without relying only on certificate display names.

---

# 43. Build 262 — Certificate Removal Identity

Certificate cleanup distinguishes:

```text
SHA-1
=
store/location identity
```

from:

```text
SHA-256
=
certificate-byte verification
```

This SHA-1 usage is not part of model-file integrity.

---

# 44. Build 262 — Least-Privilege Platform Flow

The generated Unix launchers start as the normal user.

Elevation is requested only for narrow system operations such as:

- certificate trust-store changes;
- hosts-file/network setup.

The Repeater itself is not intended to remain root.

---

# 45. Build 262 — Generated Program Integrity

Platform launchers verify the expected generated:

```text
Downloader
Verifier
Repeater
```

before using them.

A mixed or altered generated program is rejected rather than silently combined with the current launcher.

---

# 46. Build 262 — Consolidated Self-Test

The current Creator groups its built-in regression checks into:

```text
Manifest / Database
Route Ownership
HTTP / Range Behavior
Recovery
Embedded Assets
Server Assets
Generated Programs
Certificate Code
Determinism
```

The certificate-code self-test does not install/remove live system trust during the consolidated regression run.

---

# 47. Build 262 — Deterministic Generation

Deterministic-regeneration checks were strengthened so unchanged trusted input should not silently mutate authoritative/generated state.

This improves:

- diff review;
- release comparison;
- hash auditing;
- backup confidence.

---

# 48. Build 262 — Public CLI Cleanup

The public command surface is intentionally small.

Creator:

```text
no arguments
-h / --help
--self-test
```

Verifier:

```text
no arguments
-h / --help
--validate-only
```

Downloader exposes its normal validation mode, while repair/launcher coordination remains generated-workflow behavior rather than something ordinary users must manually orchestrate.

---

# 49. Build 262 — Directory Model Clarified

The Creator now has a clearly documented parent/runtime relationship:

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator-7.0.3(262).py
└── TopazServer/
```

Generated programs live beneath:

```text
TopazServer/Config/
```

and physical repository data beneath:

```text
TopazServer/Mirror/
```

The Creator itself is not placed inside `TopazServer/`.

---

# 50. Build 262 — Public Filename Cleanup

Compact names such as:

```text
~Downloader.py
~SHA256_Verifier.py
~Server_Repeater.py
```

are presentation aliases.

The portable generated filenames use their full `Topaz_Offline_Download_Creator_...` names.

The public wiki now distinguishes those consistently.

---

# 51. Build 261 — Previous Stable Baseline

The previous stable line was:

```text
Topaz Offline Download Creator 7.0.0
Build 261
```

Build 261 established much of the mature architecture later hardened by Build 262.

---

# 52. Build 261 — Downloader / Verifier Separation

Build 261 established the core separation:

```text
Downloader
=
acquire / validate / repair
```

```text
Verifier
=
independently inspect final repository
```

That remains fundamental.

---

# 53. Build 261 — Authoritative Integrity

Known assets used:

```text
expected size
+
authoritative SHA-256
```

where available.

A successful transfer was not accepted as proof of correct bytes.

---

# 54. Build 261 — Two-Pass Repair

The Downloader used a retry model where eligible first-pass failures could receive a second acquisition attempt.

The expected integrity criteria did not change on retry.

---

# 55. Build 261 — Found / Fixed Reporting

Build 261 established the important distinction between locating an issue and actually repairing it.

That reporting principle later became a stronger persistent recovery invariant in Build 262.

---

# 56. Build 261 — Local HTTPS Foundation

Build 261 substantially stabilized:

- certificate generation;
- certificate installation;
- local HTTPS;
- SNI-aware routing;
- platform launcher sequencing.

This provided the local HTTPS foundation used by the current release.

---

# 57. Build 261 — Certificate Lifecycle Evolution

Build 261 moved certificate generation into server startup and established short-lived TLS rotation/current-state handling.

The current Build 262 architecture further distinguishes:

```text
4-hour Root CA
```

from:

```text
30-minute server leaf
```

so the historical “30-minute certificate” description should not be read as the current complete trust model.

---

# 58. Build 261 — TLS Server Authentication

The generated server certificate was corrected to include TLS Web Server Authentication usage.

This improved compatibility with stricter TLS clients and remains part of the current leaf validation model.

---

# 59. Build 261 — Prompt / Elevation Ordering

The platform launchers established:

```text
ask user
      ↓
elevate only after approval
```

rather than requesting administrator rights before the user had agreed to the system change.

---

# 60. Build 261 — Cross-Platform Launchers

The generated package matured across:

```text
Windows
Linux
macOS
```

with platform-specific certificate/trust and hosts/network handling.

---

# 61. Build 261 — Connection-Local SNI

A major server fix associated hostname/SNI state with the live SSL connection rather than allowing state to bleed across unrelated sockets.

That principle remains part of current route isolation.

---

# 62. Build 261 — ZIP Validation Policy

Archive handling matured into:

```text
authoritative SHA-256 available
      ↓
use hash as primary byte-identity proof
```

and:

```text
no authoritative SHA-256
      ↓
supplement with ZIP structural/CRC validation
```

This avoided unnecessary repeated deep scans of large archives.

---

# 63. Build 261 — Supplemental Package Handling

Large supplemental Video/Starlight package sets were incorporated into the generated repository model.

The project learned to treat multi-gigabyte archive integrity and performance as first-class concerns.

---

# 64. Build 261 — Dynamic Recovery Foundation

The Repeater gained the ability to record approved unresolved runtime observations for later controlled Creator recovery.

This allowed the project to evolve beyond a static captured inventory without becoming an unrestricted proxy.

---

# 65. Build 261 — Error.txt Recovery Bridge

`Topaz_Offline_Download_Creator_Error.txt` became the persistent bridge between:

```text
runtime observation
```

and:

```text
controlled Creator recovery
```

The current Build 262 release retains that model with stronger authorization and commit ordering.

---

# 66. Build 261 — Server Assets / Discovery Model

Build 261 developed the separation between recovered/discovered information and explicit server-visible ownership.

Build 262 later strengthened classification and cross-manifest reconciliation.

---

# 67. Build 261 — Manifest Index

The Manifest Index introduced a pinned integrity-aware anchor for frozen snapshot state.

The current architecture clarifies that dynamic discovered manifests remain separate mutable state rather than being frozen through the Manifest Index.

---

# 68. Build 261 — Logical vs. Physical Inventory

The project formalized the difference between:

```text
logical inventory entries
```

and:

```text
unique physical files
```

because several approved logical routes can share the same physical bytes.

---

# 69. Build 261 — Large-Repository Operation

By Build 261 the project had moved beyond a simple downloader and was operating as a large preservation repository with:

- hundreds of physical files;
- many logical aliases;
- large Video models/packages;
- long SHA-256 scans;
- resumable transfer state;
- independent verification.

Build 262 extends that repository-management model.

---

# 70. Earlier Milestone — Windows Repeater

The first mature local-serving baseline was established on Windows:

```text
hosts routing
+
local server
+
local HTTPS
+
model serving
```

This became the foundation for later cross-platform work.

---

# 71. Earlier Milestone — Linux and macOS Expansion

Cross-platform work added platform-specific handling for:

- trust stores;
- privilege elevation;
- hosts-file changes;
- launcher format;
- shell behavior;
- path/permission differences.

---

# 72. Earlier Milestone — Host-Aware Routing

The Repeater evolved from path-oriented serving toward explicit host/path ownership.

That became necessary as support expanded across multiple Topaz hostname families.

---

# 73. Earlier Milestone — Provenance Awareness

As recovery matured, persistent records increasingly preserved:

- observed URL;
- retrieval URL;
- measured size;
- measured SHA-256;
- alias relationships.

Build 262 turns that provenance into a stricter recovery trust boundary.

---

# 74. Earlier Milestone — Large-File Preservation

Large Video/package assets drove support for:

- partial downloads;
- resume;
- retry;
- candidate replacement;
- long hash verification;
- large storage requirements.

Those early performance needs later became security/integrity boundaries around partial-file identity.

---

# 75. Build 261 → Build 262 Summary

The release transition can be summarized as:

```text
Build 261
=
mature cross-platform offline-hosting baseline
```

```text
Build 262
=
selection + integrity + recovery + filesystem hardening
```

Build 262 does not replace the established architecture.

It makes its state transitions more explicit and safer.

---

# 76. Build 261 → Build 262 Comparison

| Area | Build 261 | Build 262 |
| --- | --- | --- |
| Core Creator/Downloader/Verifier/Repeater model | Established | Preserved |
| Installation selection | Historical full-set model | Persistent selected physical profile |
| Current Video support | Video 1.6.1 line | Video 1.6.1 or 1.7.0 |
| Frozen manifest trust | Established | Same-byte TOCTOU hardening |
| Dynamic recovery | Established | Authorization/commit/reconciliation hardened |
| Found vs. Fixed | Reporting distinction | Persistent completion invariant |
| Partial resume | Supported | Provenance/checkpoint hardened |
| Filesystem safety | Existing checks | Descriptor/object-identity hardening |
| Transfer size protection | Post-transfer validation | Write-time bounded acquisition |
| Local HTTP/HTTPS | Route behavior evolved | Ordinary model routes explicitly dual local protocol |
| Upstream acquisition | Secure preference | HTTP observation separated from HTTPS authority |
| Certificate architecture | Short-lived TLS foundation | 4-hour Root CA + 30-minute leaf |
| CA cleanup | Managed certificate cleanup | Authenticated Root CA history |
| Generated program trust | Generated set | Launcher hash verification emphasized |
| Regression testing | Strong | Consolidated nine-category self-test + targeted controls |

---

# 77. What Did Not Change

Users still work with the same major roles:

```text
Creator
      ↓
Downloader
      ↓
Verifier
      ↓
Repeater
```

Build 262 adds selection and stricter integrity/state behavior without replacing that overall operating model.

---

# 78. Upgrade Path from Build 261

Recommended transition:

```text
1. Stop the old Repeater.
2. Run the Build 261 Verifier.
3. Preserve a verified backup.
4. Place the Build 262 Creator in the parent project directory.
5. Run the Build 262 Creator.
6. Allow migration/reconciliation and choose the active install profile.
7. Run the generated Build 262 Downloader/launcher.
8. Run the Build 262 Verifier.
9. Confirm certificate/network setup.
10. Start the Build 262 Repeater.
11. Retest representative application behavior.
12. Create a new verified backup.
```

---

# 79. Do Not Mix Release Tools

Avoid combinations such as:

```text
Build 262 Creator
+
Build 261 Downloader
+
Build 262 Verifier
+
old Repeater
```

If release state is uncertain, regenerate the complete package from the intended Creator.

---

# 80. Repository Continuity

Valid preserved physical assets do not need to be discarded merely because the Creator release changes.

The current Creator is designed to migrate/reconcile compatible state and let the current Verifier confirm the result.

---

# 81. Public Release History vs. Engineering History

This page records released behavior.

Detailed defect reproduction, internal development chronology, code-review notes, and engineering methodology belong on:

**[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

This keeps public release history readable without losing technical depth elsewhere.

---

# 82. Release Validation Expectations

A stable release should establish that:

- Creator source compiles;
- generated programs compile;
- frozen manifests authenticate;
- dynamic manifests validate;
- install selection validates;
- expected rejection cases reject;
- Downloader validation passes;
- full Verifier passes;
- recovery consistency tests pass;
- partial/filesystem controls pass;
- HTTP/range/route tests pass;
- certificate code passes;
- platform launchers/helpers behave correctly;
- consolidated self-test passes;
- representative runtime testing passes;
- no concrete release-blocking defect remains.

---

# 83. Current Release Guidance

For new installations and normal upgrades, use:

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

as one matched generated release set.

---

# 84. Verified Backup Guidance

Preferred preservation checkpoint:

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

This applies to both upgrades and long-term preservation.

---

# 85. Where to Go Next

The next page documents engineering methodology, architectural decisions, and the deeper technical rationale behind these changes:

**[19. Developer / Engineering Notes](Developer-and-Engineering-Notes)**

Related pages:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Supported Applications & Versions](Supported-Applications-and-Versions)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Known Limitations](Known-Limitations)**
- **[Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)**

---

## Previous Page

**[17. Known Limitations](Known-Limitations)**

## Next Page

**[19. Developer / Engineering Notes](Developer-and-Engineering-Notes)**
