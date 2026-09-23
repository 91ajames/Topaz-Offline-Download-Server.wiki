# Architecture / How It Works

> This page explains how the **Topaz Offline Download Server** is structured and how the Creator, installation profile, Downloader, Verifier, manifests, recovery system, certificate system, and Server Repeater work together.

For setup instructions, see **[Installation & Quick Start](Installation-and-Quick-Start)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The project is not one monolithic runtime program.

It is a coordinated generated system whose components have separate responsibilities and trust boundaries.

---

# 2. Architectural Goals

At a high level, the system performs these jobs:

1. **Describe** the complete preserved asset inventory.
2. **Select** which optional application/version groups are active.
3. **Acquire** the required physical assets.
4. **Verify** repository and manifest integrity independently.
5. **Serve** approved local application-facing routes.
6. **Observe** approved unresolved runtime requests.
7. **Recover** additional resources when an acceptable source can be established.
8. **Reconcile** persistent state after recovery or migration.
9. **Preserve** enough metadata to verify the repository again later.

---

# 3. System Overview

```text
                         Creator Source
                              │
                              ▼
                    Generated Project State
                              │
            ┌─────────────────┼─────────────────┐
            │                 │                 │
            ▼                 ▼                 ▼
       Full Inventory   Install Selection   Platform/TLS
            │                 │              Helpers
            └────────┬────────┘                 │
                     ▼                          │
              Active Requirements               │
                     │                          │
          ┌──────────┴──────────┐               │
          │                     │               │
          ▼                     ▼               ▼
      Downloader             Verifier       Repeater
          │                     │               │
          ▼                     │               │
   Physical Repository ◄────────┘───────────────┘
          │
          ▼
 Manifest / Recovery State
          │
   ┌──────┴─────────┐
   │                │
   ▼                ▼
Known State    Discovered State
   │                │
   └──────┬─────────┘
          ▼
     Reconciliation
```

The important point is that each component works from coordinated generated state but does not perform every role itself.

---

# 4. Separation of Responsibilities

The system deliberately separates generation, mutation, verification, and serving.

## Creator

The Creator defines and generates current project state.

It produces or reconciles:

- inventory/manifests;
- installation-selection state;
- Downloader;
- SHA-256 Verifier;
- Server Repeater;
- platform launchers;
- certificate helpers;
- embedded support resources;
- reports and configuration.

## Downloader

The Downloader changes physical repository state.

It acquires, repairs, stages, validates, and promotes files required by the active installation profile.

## Verifier

The Verifier independently inspects repository and manifest state.

It does not download the normal repository.

## Server Repeater

The Repeater serves approved application-facing routes and records approved unresolved requests.

It does not automatically convert arbitrary requests into trusted repository state.

---

# 5. The Generated Package Is a Matched Set

The following should normally come from the same Creator generation:

```text
Downloader
Verifier
Server Repeater
Manifest Index
inventory/manifests
installation-selection state
platform launchers
certificate helpers
embedded resources
```

Mixing generated components from unrelated revisions can create disagreement about:

- schemas;
- paths;
- inventory;
- integrity requirements;
- recovery behavior;
- route ownership;
- certificate behavior.

The generated package should therefore be treated as one release unit.

---

# 6. Full Inventory vs. Active Installation

The project now separates:

```text
complete preserved inventory
```

from:

```text
currently required installation
```

The complete inventory remains part of the Creator's reference state.

The saved installation profile determines which optional application/version groups the Downloader and Verifier currently require.

Conceptually:

```text
Full preserved inventory
        │
        ▼
Validate complete inventory
        │
        ▼
Load installation selection
        │
        ▼
Derive active requirements
        │
        ├──► Downloader
        │
        └──► Verifier
```

This allows a smaller active installation without redefining the preserved inventory.

---

# 7. Selection Is Not a Trust Bypass

The installation profile changes:

```text
which optional assets are required
```

It does not change:

```text
how those assets are validated
```

Selected files remain subject to the same applicable:

- path rules;
- expected size;
- authoritative SHA-256;
- manifest relationships;
- recovery rules;
- final verification.

Dynamic recovery/discovery state remains mandatory project state.

---

# 8. Repository Architecture

The physical repository contains resources such as:

- model files;
- archives;
- configuration resources;
- XML/text resources;
- supplemental packages;
- embedded support files;
- recovered resources.

The physical file alone is not the complete project state.

Useful repository identity can include:

```text
logical route
hostname
URL path
local path
application/version association
expected size
expected SHA-256
source relationship
provenance
manifest relationship
```

The repository and its metadata together form the offline environment.

---

# 9. Logical Assets vs. Physical Files

The project distinguishes logical resource identity from physical storage.

Multiple approved logical requests can map to one physical object:

```text
logical route A ─┐
                 ├──► physical file X
logical route B ─┘
```

This means:

```text
logical inventory count
      ≠
unique physical-file count
```

The reverse also matters:

```text
same filename
      ≠
same asset
```

Deduplication requires a trusted relationship, not superficial similarity.

---

# 10. Manifest Roles

The project uses several related forms of persistent metadata.

Conceptually:

```text
                  Manifest Index
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
   Frozen/Known   Server Assets   Dynamic State
    Inventory          │          / Discovery
          │            │            │
          └────────────┼────────────┘
                       ▼
               Physical Repository
```

The exact manifest formats and filenames are documented on **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**.

---

# 11. Manifest Index

The Manifest Index acts as an integrity-aware anchor for the manifest set.

The trust relationship is conceptually:

```text
Manifest Index
      ↓
expected manifest identity
      ↓
validate exact manifest bytes
      ↓
parse those same bytes
      ↓
validate relationships
      ↓
use records
```

The important invariant is:

```text
bytes validated
      =
bytes consumed
```

This avoids trusting a different manifest that replaced the checked pathname after validation.

---

# 12. Server Assets

Server Assets describes server-visible resource relationships.

It helps answer:

> Which local resource corresponds to this approved incoming request?

Records can associate:

- request identity;
- host/path;
- local path;
- size;
- SHA-256;
- aliases;
- source/provenance information.

Physical presence alone does not create route authority.

---

# 13. Discovered Inventory and Discovered Assets

Runtime recovery can produce persistent state outside the original frozen inventory.

The project distinguishes discovered model/package inventory from discovered support/static assets where appropriate.

This separation allows the repository to learn new requirements without rewriting the original frozen reference inventory as though the discovery had always been known.

The general rule is:

```text
observed
   ≠
trusted
```

Discovery enters the recovery workflow before becoming reconciled project state.

---

# 14. Why Recovery State Is Separate

An unknown application request can represent:

- a legitimate new model;
- a new package;
- a support resource;
- a legacy alias;
- an unsupported request;
- an unrelated request that should never become inventory.

Therefore the Repeater does not use this architecture:

```text
unknown request
      ↓
download immediately
      ↓
trust automatically
```

Instead:

```text
unknown approved request
      ↓
record unresolved evidence
      ↓
Creator recovery
      ↓
source/integrity analysis
      ↓
persistent state update
      ↓
reconciliation
      ↓
Verifier
```

---

# 15. Download Architecture

The Downloader is validation-oriented rather than a simple URL-to-file copier.

A normal known-asset flow is:

```text
active inventory record
        ↓
resolve managed destination
        ↓
existing file?
   ┌────┴────┐
  yes        no
   │          │
validate    acquire candidate
   │          │
   └────┬─────┘
        ▼
required integrity checks
        ↓
accept / repair / reject
```

A network success is only one event inside this process.

---

# 16. Existing Files

Existing repository files are reused when they satisfy current requirements.

Where authoritative SHA-256 exists:

```text
existing file
      ↓
size check
      ↓
SHA-256 check
      ↓
match?
 ┌────┴────┐
 yes       no
  │         │
 keep     repair
```

This allows a large repository to survive Creator reruns without needless redownloading.

---

# 17. Download Candidates and Promotion

A transfer is not intended to become the final repository object merely because the backend exits successfully.

Conceptually:

```text
acquire candidate
      ↓
validate candidate
      ↓
confirm managed object identity
      ↓
promote
      ↓
validate installed state
```

This separates acquisition from final installation.

---

# 18. Filesystem Identity Is a Trust Boundary

Later engineering work established that content integrity alone is not enough.

The project must also know that the object being modified is still the object it intended to manage.

Therefore:

```text
pathname checked earlier
      ≠
same filesystem object guaranteed later
```

The Downloader uses protections appropriate to its write paths, including:

- safe managed-parent validation;
- symbolic-link/junction/reparse checks;
- exclusive staging where required;
- descriptor-bound transfer writing;
- hard-link restrictions where exclusive ownership is required;
- source identity checks around promotion;
- guarded cleanup/deletion.

For deeper detail, see **[Downloader](Downloader)** and **[Integrity & Trust Model](Integrity-and-Trust-Model)**.

---

# 19. Descriptor-Bound Transfer Model

For ordinary managed downloads, the architecture prefers:

```text
Downloader opens intended partial
        ↓
holds descriptor
        ↓
curl/wget writes through that descriptor
        ↓
Downloader validates resulting object
```

rather than giving the transfer backend unrestricted authority to reopen the destination pathname.

This reduces the window in which pathname substitution could redirect active transfer writes.

---

# 20. Partial Downloads

A partial file is candidate state, not trusted repository state.

```text
partial exists
      ≠
safe to resume
```

Resume decisions can depend on:

- expected final size;
- expected hash availability;
- retained-byte state;
- source/provenance compatibility;
- remote object identity where available;
- current filesystem identity.

If retained bytes cannot be reused safely, restarting is preferred over producing an ambiguous final file.

---

# 21. Transfer Bounds

Known expected size is also used as a write-safety boundary.

Conceptually:

```text
expected final size
-
accepted existing partial bytes
=
remaining transfer budget
```

A response that attempts to exceed the allowed acquisition boundary is stopped rather than allowed to grow indefinitely and rejected only afterward.

Unknown-size acquisitions use a separate project-defined upper bound.

---

# 22. Repair Architecture

Repair replaces missing or invalid expected state with validated replacement state.

```text
known asset
      ↓
missing / invalid
      ↓
acquire replacement candidate
      ↓
validate
      ↓
controlled promotion
      ↓
Verifier
```

Repair does not mean merely:

```text
downloaded another file
```

It means restoring the expected repository state.

---

# 23. Independent Verification

The Verifier exists because Downloader success is not the final authority.

Its high-level flow is:

```text
load trusted manifest state
        ↓
derive active selected requirements
        ↓
enumerate expected physical files
        ↓
check paths / existence
        ↓
check size
        ↓
check SHA-256 where required
        ↓
check cross-manifest relationships
        ↓
report final repository state
```

This creates a deliberate boundary between:

```text
Downloader says operation succeeded
```

and:

```text
repository independently verifies
```

---

# 24. Serving Architecture

The Server Repeater is the application-facing runtime.

Its normal flow is:

```text
incoming request
      ↓
identify connection / host / path
      ↓
match approved route
      ↓
resolve local asset
   ┌──┴────┐
 found   unresolved
   │         │
 serve     discovery/error path
```

The Repeater serves repository bytes; it is not responsible for silently redefining repository trust.

---

# 25. Local Name Resolution

For supported requests to reach the Repeater:

```text
Topaz application
      ↓
hosts / local DNS resolution
      ↓
local or LAN server address
      ↓
Repeater
```

Name resolution and certificate trust are separate requirements.

For HTTPS:

```text
hostname resolves locally
        +
Root CA trusted
        +
current server certificate
        =
local TLS connection possible
```

---

# 26. Route Identity

A route is richer than a filename.

Useful request identity includes:

```text
hostname
+
path
+
local protocol policy
+
asset mapping
```

Two requests with identical path text can still refer to different logical resources when their host context differs.

The Repeater therefore uses explicit route ownership rather than exposing everything stored beneath the repository root.

---

# 27. Local Protocol Policy

Ordinary exact known model routes can be protocol-neutral locally where the generated route map permits that behavior.

That means an approved known model host/path can be served over local HTTP or HTTPS when the route definition allows it.

At the same time, designated probe/support routes can remain explicitly HTTPS-only.

Therefore:

```text
ordinary known model route
      ≠
special HTTPS-only route
```

The generated route map determines local serving policy.

---

# 28. Local Serving vs. Upstream Retrieval

Local protocol compatibility and upstream acquisition policy are intentionally separate.

For example:

```text
application-facing route
      ↓
local compatibility behavior
```

does not imply:

```text
Downloader may retrieve from any equivalent-looking source
```

The Downloader applies its own source/protocol/provenance policy when obtaining bytes.

This distinction allows the server to reproduce expected application behavior without weakening acquisition trust.

---

# 29. Request Route vs. Retrieval Source

The application's request URL and the URL used to obtain the physical file can differ.

Conceptually:

```text
application-facing request
        ↓
known resource relationship
        ↓
approved retrieval source
        ↓
physical bytes
        ↓
local serving relationship preserved
```

This is particularly important when the usable acquisition URL differs from the application-facing URL.

The architecture records the relationship instead of pretending the two identities are always identical.

---

# 30. HTTPS Architecture

The current TLS design uses a local Root CA and a separate CA-signed server certificate.

```text
Topaz Offline Root CA
        ↓ signs
short-lived server certificate
        ↓
Repeater HTTPS
```

The Root CA is the local trust anchor.

The server certificate is the rotating TLS leaf used by the Repeater.

---

# 31. Certificate Lifetimes

The current design intentionally keeps both pieces short-lived:

```text
Root CA:
up to approximately 4 hours
```

```text
Server certificate:
approximately 30 minutes
```

When the Root CA changes, clients that need HTTPS access must trust the new public Root CA.

The Root CA private key remains server-side.

The rotating server leaf is not installed as a trusted root.

---

# 32. SNI and Connection Identity

Multiple Topaz hostnames can share one HTTPS listener.

The requested TLS hostname is associated with the active SSL connection.

Conceptually:

```text
SSLSocket A ↔ Host A
SSLSocket B ↔ Host B
```

Connection-local SNI state prevents one concurrent connection from inheriting another connection's hostname context.

---

# 33. Runtime Unknown-Request Detection

When an approved request cannot be resolved:

```text
incoming request
      ↓
known route?
   ┌──┴───┐
  yes     no
   │       │
 serve   approved for discovery?
             ┌──┴───┐
            yes     no
             │       │
          record   deny/ignore
```

Unknown requests do not automatically become server routes.

---

# 34. Error.txt as the Runtime Bridge

The main runtime recovery bridge is:

```text
Topaz_Offline_Download_Creator_Error.txt
```

Conceptually:

```text
Repeater observes unresolved approved request
        ↓
Error.txt
        ↓
Creator rerun
        ↓
recovery analysis
```

This keeps the live Repeater from becoming a general-purpose downloader that mutates trusted state while serving the application.

---

# 35. Recovery Architecture

A recovered resource moves through several states:

```text
observed request
      ↓
normalize / classify
      ↓
determine acceptable source
      ↓
acquire candidate
      ↓
measure / validate bytes
      ↓
record provenance
      ↓
update discovered state
      ↓
update server-visible state where required
      ↓
reconcile
      ↓
Verifier
      ↓
complete
```

Recovery is both a physical-file operation and a persistent-state operation.

---

# 36. Recovery Is Not One Atomic Filesystem Write

Recovery can touch several related pieces of state:

```text
physical file
Discovered Inventory / Assets
Server Assets
Manifest Index
Error.txt/report state
```

One write can succeed while another fails.

Therefore:

```text
file recovered
      ≠
recovery complete
```

The Creator must be able to inspect surviving state on a later run and reconcile what remains.

---

# 37. Found vs. Fixed

The architecture preserves a strong distinction:

```text
Found
≠
Fixed
```

A resource may be found when a source or physical candidate is located.

It is fixed only when the required repository state has been corrected coherently.

This prevents a partial recovery commit from being reported as complete.

---

# 38. Reconciliation

Reconciliation merges current generated state with valid preserved runtime state.

Conceptually:

```text
current frozen/generated inventory
             +
valid prior discovered state
             +
current physical repository
             ↓
       reconciliation
             ↓
consistent current project state
```

A Creator rerun should preserve valid learned state while rejecting or repairing stale relationships.

---

# 39. Provenance

Recovered assets can retain evidence such as:

```text
original request
actual retrieval source
hostname/path
local alias
measured size
measured SHA-256
recovery classification
```

A measured SHA-256 is valuable exact-byte evidence for the recovered object.

It should not be mislabeled as a preexisting authoritative publisher hash unless it actually was one.

---

# 40. ZIP Validation

Where authoritative SHA-256 exists:

```text
SHA-256
=
primary byte-identity authority
```

Deep ZIP validation is most useful when authoritative hash evidence is absent.

Then supplemental checks can include:

- archive readability;
- central-directory structure;
- CRC/content validation.

This avoids repeated expensive archive scans when a stronger authoritative digest already proves the expected byte sequence.

---

# 41. Reporting Is Separate From Mutation

Reports can describe:

- missing state;
- repair requirements;
- recovery results;
- found/fixed counts;
- SHA-256 failures;
- unresolved requests.

A report answers:

```text
what happened?
```

It does not automatically answer:

```text
what should now be trusted?
```

Trusted-state mutation remains controlled by the appropriate project component.

---

# 42. Platform Architecture

The shared Python core is combined with OS-specific helpers.

```text
Shared generated Python
        │
        ├── Windows integration
        ├── Linux integration
        └── macOS integration
```

Platform-specific work includes:

- launching;
- hosts/network setup;
- certificate trust installation;
- certificate removal;
- elevation;
- filesystem semantics.

Repository trust rules should remain conceptually consistent even when the platform mechanisms differ.

---

# 43. Least Privilege

The architecture avoids running the whole environment elevated merely because a narrow setup operation needs administrative access.

Conceptually:

```text
normal user runtime
       ↓
consent for system operation
       ↓
temporary elevation
       ↓
trust-store / hosts change
       ↓
return to normal runtime
```

The Repeater should operate as an ordinary user where practical.

---

# 44. Self-Test Architecture

The Creator's regression self-test exercises both accepted and rejected behavior.

High-level categories include:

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

An intentionally invalid test being rejected can be a successful test result.

For details, see **[Testing & Self-Test](Testing-and-Self-Test)**.

---

# 45. Trust Boundaries

The architecture contains several independent trust boundaries.

## Network

```text
remote response
≠
trusted asset
```

## Existing file

```text
file exists
≠
trusted asset
```

## Filesystem object

```text
safe pathname checked earlier
≠
same object guaranteed later
```

## Discovery

```text
application requested it
≠
approved trusted inventory
```

## Recovery

```text
download completed
≠
recovery fully committed
```

## Manifest

```text
JSON parses
≠
manifest is trusted
```

## Serving

```text
physical file exists
≠
authorized route exists
```

These boundaries are intentionally separate.

---

# 46. Failure Containment

The system tries to make failures visible rather than silently broadening trust.

Examples:

```text
bad candidate
→ reject / repair

unsafe filesystem state
→ refuse mutation

unknown approved request
→ record unresolved state

manifest inconsistency
→ fail validation

certificate problem
→ fail HTTPS setup

unowned route
→ deny instead of serving arbitrary file
```

Visible unresolved state is preferable to false success.

---

# 47. Typical Known-Asset Request

```text
Topaz application
      ↓
local name resolution
      ↓
Repeater
      ↓
host/path route lookup
      ↓
known local mapping
      ↓
physical repository file
      ↓
response to application
```

No upstream model download is required when the validated local resource already exists.

---

# 48. Typical Missing-Asset Flow

```text
application requests approved unknown resource
        ↓
Repeater cannot resolve it
        ↓
Error.txt / discovery evidence recorded
        ↓
Creator rerun with Internet available
        ↓
acceptable retrieval source determined
        ↓
candidate recovered
        ↓
integrity/provenance established
        ↓
persistent state reconciled
        ↓
Verifier
        ↓
Repeater restart
        ↓
application retest
```

---

# 49. Typical Damaged-File Flow

```text
expected file exists
      ↓
integrity check fails
      ↓
repair required
      ↓
replacement candidate acquired
      ↓
replacement validated/promoted
      ↓
Verifier
```

The filename remaining present is not sufficient reason to continue treating damaged bytes as valid.

---

# 50. Typical Selection Change

```text
existing verified repository
        ↓
rerun Creator
        ↓
change installation profile
        ↓
derive new active requirements
        ↓
run Downloader
        ↓
run Verifier
        ↓
restart/retest Repeater
```

Removing a group from the active selection does not inherently require deleting already preserved physical files.

---

# 51. Typical Project Upgrade

```text
verified existing repository
        ↓
new Creator release
        ↓
generate current package
        ↓
migrate/reconcile preserved state
        ↓
apply current installation selection
        ↓
run Downloader
        ↓
run Verifier
        ↓
start current Repeater
        ↓
retest applications
```

This allows the repository to evolve without rebuilding everything from zero on every Creator update.

---

# 52. What the Architecture Intentionally Avoids

The project does not intentionally rely on these shortcuts:

```text
file exists
therefore valid
```

```text
HTTP 200
therefore trusted
```

```text
same filename
therefore same asset
```

```text
application requested it
therefore trusted
```

```text
one recovery write succeeded
therefore recovery is complete
```

```text
Downloader succeeded
therefore independent verification is unnecessary
```

```text
path was checked once
therefore later mutation must still target the same object
```

These distinctions are central to the current design.

---

# 53. Component Responsibility Summary

| Component / State | Primary responsibility | Not sufficient by itself for |
| --- | --- | --- |
| **Creator** | Generate and reconcile current project state | Proving every physical repository file is valid |
| **Install Selection** | Define active optional requirements | Changing asset-integrity standards |
| **Downloader** | Acquire, repair, stage, and install assets | Independent final verification |
| **Verifier** | Validate selected repository and manifest consistency | Serving application requests |
| **Repeater** | Serve approved routes and observe unresolved requests | Trusting arbitrary discovered content |
| **Manifest Index** | Anchor expected manifest integrity | Proving physical files are present |
| **Server Assets** | Describe server-visible resource relationships | Automatically trusting every observation |
| **Discovered State** | Preserve validated learned/recovered state | Replacing frozen inventory authority automatically |
| **Error.txt** | Record unresolved operational recovery work | Acting as a trusted manifest |
| **Certificate System** | Establish local TLS trust/identity | Proving repository byte integrity |

---

# 54. Architecture in One Diagram

```text
                           Creator
                              │
          ┌───────────────────┼────────────────────┐
          │                   │                    │
          ▼                   ▼                    ▼
   Full Inventory      Install Selection      Platform/TLS
          │                   │                    │
          └──────────┬────────┘                    │
                     ▼                             │
             Active Requirements                   │
                     │                             │
             ┌───────┴────────┐                    │
             │                │                    │
             ▼                ▼                    ▼
        Downloader         Verifier            Repeater
             │                │                    │
             ▼                │                    │
       ┌───────────────────────────────────────────────┐
       │              Physical Repository              │
       └──────────────────────┬────────────────────────┘
                              │
                              ▼
                   Manifest / Inventory State
                              │
                  ┌───────────┴───────────┐
                  │                       │
                  ▼                       ▼
             Known State          Discovered State
                  │                       │
                  └──────────┬────────────┘
                             ▼
                       Reconciliation
                             │
                             ▼
                    Consistent repository
                             │
                 ┌───────────┴───────────┐
                 ▼                       ▼
             Verifier PASS          Local Serving
```

---

# 55. Where to Go Next

The next page documents the application/version inventory represented by the current project:

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**

For deeper detail:

- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[2. Installation & Quick Start](Installation-and-Quick-Start)**

## Next Page

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**
