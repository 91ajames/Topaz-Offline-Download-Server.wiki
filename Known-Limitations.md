# Known Limitations

> This page documents the current boundaries, non-goals, environmental dependencies, and intentional constraints of the **Topaz Offline Download Server**.

The project is designed to preserve and locally serve known Topaz model/support resources with strong integrity controls. It does **not** claim to reproduce every Topaz network service or guarantee compatibility with every future application change.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The limitations below describe the current public implementation.

Some are unavoidable environmental dependencies.

Others are deliberate trust/safety boundaries rather than defects.

---

# 2. Not a General-Purpose Proxy

The Repeater is not intended to behave like:

```text
arbitrary request
      ↓
forward to Internet
      ↓
return remote response
```

It is built around:

```text
explicit known routes
+
controlled local serving
+
approved recovery discovery
```

Unknown traffic does not automatically become proxy traffic.

---

# 3. Not a Complete Topaz Service Emulator

The project focuses on model/support-resource delivery represented by the repository.

It does not automatically replace or emulate every external service, including:

- account login;
- licensing;
- activation;
- subscriptions;
- cloud processing;
- unrelated APIs;
- telemetry/analytics backends;
- software-update infrastructure.

Therefore:

```text
offline model/resource serving works
      ≠
every application function is offline
```

---

# 4. Licensing and Activation Remain Separate

The project does not bypass or replace normal product licensing/activation mechanisms.

A locally served model repository does not itself establish a valid product license or account state.

---

# 5. Cloud-Dependent Features Can Still Need Internet

A feature that depends on:

- remote compute;
- cloud orchestration;
- account APIs;
- server-side processing;

can still require Internet access even when its downloadable models are available locally.

---

# 6. Coverage Is Based on Known Infrastructure

The project can preserve only behavior that has been:

- captured;
- mapped;
- embedded;
- validated;
- or safely recovered.

A future application can introduce:

```text
new hostname
new path
new file type
new API behavior
new redirect pattern
new protocol requirement
```

and require a project update.

---

# 7. Future Versions Are Not Automatically Supported

A new Topaz release may resemble an existing supported version while requesting resources absent from the current repository.

Therefore:

```text
architecture remains compatible
      ≠
repository already contains everything
```

Future versions must be evaluated individually.

---

# 8. Inventory Presence Is Not Exhaustive Runtime Verification

A version appearing in the frozen inventory means the project contains an inventory representation for it.

That alone does not prove:

```text
every feature
every model family
every workflow
every operating system
```

has been tested end to end.

See **[Supported Applications & Versions](Supported-Applications-and-Versions)**.

---

# 9. Compatibility Can Be Feature-Dependent

Within one application version:

```text
feature A
```

can use only known local assets while:

```text
feature B
```

reveals a previously unknown resource.

This is one reason dynamic recovery exists.

---

# 10. Repository Completeness Is Dynamic

A Verifier PASS means:

> The current selected repository and known persistent state satisfy the current verification rules.

It does **not** mean:

> No future application request can ever reveal another resource.

---

# 11. Dynamic Recovery May Require Internet

When a new approved resource is not already preserved locally, recovery can require temporary upstream access.

Typical cycle:

```text
offline runtime reveals request
      ↓
restore upstream Internet/name resolution
      ↓
Creator recovery
      ↓
verify/reconcile
      ↓
return to offline serving
```

---

# 12. Upstream Sources Can Disappear

Vendor-hosted resources can later be:

- removed;
- moved;
- renamed;
- replaced;
- made inaccessible.

If no acceptable upstream source remains, automatic recovery may be impossible.

A previously verified backup can therefore become the only preserved copy.

---

# 13. Upstream Bytes Can Change

A URL can later return different bytes.

That can produce:

```text
same URL
+
different SHA-256
```

The project cannot automatically infer whether that represents:

- legitimate vendor change;
- version transition;
- CDN/source difference;
- wrong mapping;
- corruption.

Such cases require evidence and review.

---

# 14. Not Every Asset Has a Preexisting Authoritative SHA-256

Some recovered/support resources can lack a preexisting authoritative digest.

The project can still preserve:

- measured SHA-256;
- size;
- source/provenance;
- content/archive validation.

But:

```text
measured digest
      ≠
preexisting authoritative digest
```

---

# 15. Measured SHA-256 Is a Future Consistency Baseline

For first-time recovered bytes:

```text
recover bytes
      ↓
measure SHA-256
      ↓
record baseline
```

That digest is valuable for detecting later changes.

It does not retroactively prove publisher authorship.

---

# 16. ZIP Validation Is Supplemental

For archives without authoritative SHA-256, structural checks can establish things such as:

- readable archive structure;
- member/CRC validity;
- decompression success.

But:

```text
valid ZIP
      ≠
cryptographically authenticated vendor archive
```

---

# 17. HTTPS Protects Transport, Not Expected Content

HTTPS can authenticate/encrypt the transport path.

It does not prove that the returned object is the expected model/package.

A valid HTTPS endpoint can still return:

- changed bytes;
- an error body;
- a different object;
- a new revision.

Content-integrity checks remain necessary.

---

# 18. Local HTTP Compatibility Does Not Create Upstream HTTP Trust

Ordinary known model routes can be served locally over HTTP where the current route map permits it.

That does not mean plaintext HTTP is accepted as first-time recovery authority.

Serving compatibility and upstream acquisition policy remain separate.

---

# 19. First-Time HTTP Discovery Needs an Approved HTTPS Relationship

When a new application-facing HTTP request is recoverable, the current recovery model establishes trusted bytes through the approved HTTPS relationship.

If that acceptable secure source cannot be established:

```text
request remains unresolved
```

The project deliberately does not silently bootstrap new trusted bytes from arbitrary plaintext HTTP.

---

# 20. Redirect Policy Can Become Stale

Upstream providers can change redirect behavior.

A formerly valid source can begin redirecting to:

- a new host;
- a new storage system;
- a different capability URL;
- an unapproved protocol.

The project can reject such a redirect until the new trust relationship is explicitly supported.

---

# 21. Not Every Recognized Error.txt Host Is Auto-Recoverable

The Error.txt parser recognizes a controlled set of Topaz hostnames.

Recognition does not imply:

```text
automatic unknown static-file recovery allowed
```

Some API/telemetry/root-host requests can remain:

```text
Not permitted
```

by design.

---

# 22. Unknown Recovery Is Bounded

Dynamic recovery uses bounded:

- report size;
- URL size/count;
- transfer size;
- path policy;
- allowed host/resource classes.

A previously unseen object outside those limits can require a project update or manual investigation.

These limits prevent the recovery path from becoming an unrestricted ingestion channel.

---

# 23. Hosts Overrides Must Be Removed During Upstream Acquisition

The offline serving setup intentionally redirects Topaz hostnames to the local Repeater.

That same mapping prevents safe upstream acquisition.

Before downloading or recovering from a host that is still redirected locally:

```text
remove/comment local mapping
      ↓
perform upstream acquisition
      ↓
restore local mapping
```

The Downloader/Creator intentionally block the request rather than risk looping back into the Repeater.

---

# 24. Dynamic Recovery Is Not Fully Automatic Trust Expansion

An unknown request can require:

- source evaluation;
- content validation;
- provenance creation;
- manifest partitioning;
- Server Assets reconciliation;
- Verifier confirmation.

This makes the first encounter with a new resource less seamless than an unrestricted caching proxy.

That tradeoff is intentional.

---

# 25. Existing Bytes Cannot Automatically Gain a New Alias

If a trusted recovered destination already exists and a new URL is observed, the Creator does not simply attach that URL to the record.

It can require an isolated comparison download proving:

```text
new source bytes
=
existing trusted bytes
```

If they differ, the existing trusted destination is preserved and the alias remains unresolved.

---

# 26. Recovery Is Not One Atomic Multi-File Transaction

One recovery can involve several state changes:

```text
physical file
Discovered Inventory / Assets
Server Assets
report state
```

Individual writes can be staged/atomic.

The entire multi-file operation is not one filesystem transaction.

A crash can therefore leave a valid partial commit that must be reconciled on the next Creator run.

---

# 27. Found Is Not Fixed

A resource being:

- downloaded;
- already present;
- reachable upstream;

does not by itself complete recovery.

`Fixed` can require coherent:

```text
physical bytes
+
integrity
+
provenance
+
discovered state
+
Server Assets
+
report transition
```

where applicable.

---

# 28. Report State Can Lag Durable Recovery State

It is possible for:

```text
physical/provenance commit
```

to succeed while:

```text
Error.txt update
```

fails.

The project preserves the durable recovered state and completes report closure on a later run.

This means Error.txt can temporarily lag behind the actual committed repository state.

---

# 29. Partial Downloads Have Provenance Constraints

Resume support is deliberately conservative.

A `.part` file is not reusable merely because it exists.

Safe resume can depend on:

- expected final SHA-256;
- authenticated source;
- authenticated partial checkpoint;
- remote continuation identity;
- unchanged object size/range behavior.

Unsafe or legacy-unbound partials can be discarded.

---

# 30. Resume Can Restart From Zero

If the current workflow cannot prove that existing partial bytes belong to the same accepted object:

```text
discard/restart
```

is preferred over combining ambiguous transfer states.

This can consume extra bandwidth but protects repository integrity.

---

# 31. Transfer Size Limits Can Reject Unexpected Large Objects

Acquisition is bounded while bytes are being written.

A resource that exceeds the current known/allowed transfer budget is rejected rather than allowed to grow without limit.

A legitimate future object outside the current bounds can require a project update.

---

# 32. Disk Space Requirements Can Be Large

The full preserved repository is large, and active selected requirements can still consume substantial space.

Repairs can temporarily require:

```text
existing file
+
replacement candidate
```

at the same time.

Adequate free space is required for reliable operation.

---

# 33. Full Inventory Size Is Not the Same as Selected Install Size

The project preserves a broader frozen inventory than every user must actively download.

Installation selection reduces active requirements.

However, shared assets and supplemental packages mean selected size is not just the arithmetic sum of application table rows.

Use the Creator's calculated selected requirements.

---

# 34. FAT32 Is Unsuitable for the Complete Repository

FAT32 cannot store files larger than approximately 4 GiB.

Some preserved packages can exceed that limit.

Use a filesystem capable of storing large files.

---

# 35. Local Filesystems Are the Most Predictable

Network filesystems can differ in:

- rename semantics;
- locking;
- metadata behavior;
- latency;
- object identity;
- reconnect behavior.

The project is designed most predictably around a normal local filesystem.

SMB/NFS/network storage can require additional validation.

---

# 36. Cloud-Synchronized Active Trees Can Introduce Races

Running the live working tree inside a synchronization service can introduce:

- conflict copies;
- delayed writes;
- concurrent replacement;
- unexpected rename;
- object replacement after validation.

A safer model is:

```text
work locally
      ↓
reach verified backup point
      ↓
archive/synchronize verified copy
```

---

# 37. Symbolic Links and Junctions Are Not Transparent Storage Extensions

Managed paths are treated as part of the trust boundary.

The project can reject:

- symbolic-link path components;
- Windows junction/reparse redirection;
- unsafe trust-anchor links;
- other link-like substitutions.

Do not expect an arbitrary linked directory layout to behave as if it were a normal managed tree.

---

# 38. Hard Links Can Be Rejected

For state requiring exclusive file ownership—especially active partial transfers—a normal-looking pathname can still refer to an object shared through a hard link.

The project can reject that condition.

Pathname uniqueness alone is not sufficient filesystem identity.

---

# 39. Filesystem/Hardware Failure Remains Possible

SHA-256 can detect many byte changes.

It cannot prevent:

- bad sectors;
- controller failure;
- filesystem corruption;
- disconnected storage;
- accidental deletion.

Verified backups remain necessary.

---

# 40. Case Sensitivity Differs by Platform

Windows and macOS configurations commonly differ from Linux in path case behavior.

Use generated path names exactly.

A path that happens to resolve on a case-insensitive filesystem can fail on a case-sensitive one.

---

# 41. Long Paths Can Still Be an Environmental Constraint

Deep captured resource paths can produce long filesystem names.

Windows path behavior can depend on system/runtime configuration.

Using a reasonably short parent project path reduces avoidable path-length pressure.

---

# 42. Moving Between Operating Systems Can Change Permissions

Migration can alter:

- ownership;
- ACLs;
- execute bits;
- read/write access.

After moving/restoring a project:

```text
Creator
      ↓
Downloader if needed
      ↓
Verifier
      ↓
platform setup
```

should be rerun.

---

# 43. Python Is an External Runtime Dependency

The current project requires:

```text
Python 3.10 or newer
```

The project cannot repair a broken Python installation or shell-path configuration automatically.

---

# 44. Download Utilities Are External Dependencies

Network acquisition relies on available supported transfer tooling.

A missing/broken transfer backend can prevent download/recovery even when the Python project state itself is correct.

Existing local verification can still be meaningful while acquisition is unavailable.

---

# 45. Pylint Is Not Required for Normal Runtime

Pylint is part of developer/static-analysis workflows.

It is not required for ordinary Creator/Downloader/Verifier/Repeater operation.

---

# 46. Operating-System Trust Stores Differ

Certificate installation/removal differs across:

```text
Windows
Linux
macOS
```

The project generates platform-specific helpers rather than assuming one universal trust-store mechanism.

---

# 47. Linux Trust-Store Support Is Not Universal

The generated Client-CA helpers target common Debian/Ubuntu-family and Fedora/RHEL-family layouts.

An unusual distribution with a different trust system can require manual platform-specific integration.

The helper deliberately fails rather than guessing an unknown trust-store path.

---

# 48. Applications Can Use Trust Behavior Outside the OS Store

A future application could use:

- its own certificate store;
- certificate/public-key pinning;
- another embedded TLS mechanism.

In such a case, installing the project Root CA into the OS store may not be enough.

The project cannot guarantee compatibility with future certificate pinning.

---

# 49. The Root CA Is Intentionally Short-Lived

The current local Root CA is valid for up to approximately:

```text
4 hours
```

The server leaf rotates approximately every:

```text
30 minutes
```

This is intentional.

Users should not expect one permanent project certificate to remain trusted indefinitely.

---

# 50. Root CA Renewal Requires Client Trust Renewal

Leaf rotation under the same Root CA normally does not require reinstalling trust.

Root CA rollover does.

Additional LAN clients must receive/trust the refreshed public Client-CA after a Root CA renewal.

This is a practical limitation of the short-lived trust model.

---

# 51. Certificate Trust Is Machine-Specific

Trust installed on the server machine does not automatically apply to another client.

Every machine that needs to validate local HTTPS must have an appropriate trust relationship.

---

# 52. System Time Is an External Dependency

Certificate validity is time-based.

An incorrect clock can cause:

- apparently expired certificates;
- not-yet-valid certificates;
- unnecessary renewal;
- TLS failure.

The project assumes a reasonably correct system clock.

---

# 53. LAN Use Depends on Network Stability

LAN clients require the supported Topaz hostnames to resolve to the machine running the Repeater.

A changing server address can break that mapping.

Stable LAN use can require:

- DHCP reservation;
- static addressing;
- updated hosts/DNS records.

---

# 54. Firewalls Remain External

A correctly configured repository, certificate, and route table cannot override a firewall blocking the connection.

Firewall policy is outside repository integrity.

---

# 55. Public Internet Exposure Is Not a Supported Deployment Model

The Repeater is intended for:

```text
localhost
```

or:

```text
trusted LAN
```

It is not designed or hardened as a public Internet service.

Router port-forwarding/public exposure changes the threat model and is not the intended use.

---

# 56. One Active Repeater per Listener Set

Multiple Repeater instances can conflict over the same local listeners and create confusing runtime state.

Use one intended active server instance for the current repository.

---

# 57. Concurrent Creator Runs Are Not Supported

Do not run multiple Creator processes against the same active project tree simultaneously.

They can compete while writing:

- generated programs;
- manifests;
- recovery state;
- reports;
- certificate state.

Use one Creator operation at a time.

---

# 58. Concurrent Downloaders Are Not Supported for One Repository

Multiple Downloader processes can race around:

- `.part` files;
- candidate files;
- promotion;
- repair state;
- final destinations.

Use one active Downloader per repository.

---

# 59. Manual Manifest Editing Is Not a Supported Normal Workflow

Generated manifests include:

- schemas;
- payload checksums;
- aggregate counts;
- provenance;
- cross-manifest relationships.

A JSON file can remain syntactically valid while becoming semantically untrusted.

Use the Creator for normal changes.

---

# 60. Changing Expected Hashes Is Not a Repair

If a file differs from the expected frozen SHA-256:

```text
repair the file
```

rather than:

```text
change expected SHA-256
```

Changing the expectation to match unknown bytes defeats the integrity model.

---

# 61. Manual Error.txt Deletion Can Hide Unresolved State

Removing Error.txt does not establish:

- successful recovery;
- provenance;
- manifest reconciliation;
- final verification.

Treat the report as evidence until the underlying entry is intentionally resolved or rejected.

---

# 62. Manual File Copying Can Bypass Provenance

A manually copied file can:

```text
exist at expected path
```

while lacking:

```text
accepted source relationship
```

Dynamic recovery state should be established through the Creator workflow rather than through path placement alone.

---

# 63. Same Filename Is Not Asset Identity

Two logical resources can share a filename but differ by:

- host;
- URL path;
- application generation;
- size;
- SHA-256;
- provenance.

Do not flatten or deduplicate solely by filename.

---

# 64. Same Bytes Do Not Remove Logical Route Identity

Two logical requests can intentionally map to identical physical bytes.

Physical deduplication does not mean their route/provenance identities should be erased.

This is why:

```text
logical inventory count
```

can exceed:

```text
unique physical file count
```

without indicating a defect.

---

# 65. Installation Selection Has Deliberate Constraints

The active profile is not an arbitrary manifest checkbox system.

Current behavior includes:

- Raw Models remain required shared state;
- dynamic recovery/discovery state remains enabled;
- the current Video profile selects either Video 1.6.1 **or** Video 1.7.0, not both simultaneously.

These are current design constraints.

---

# 66. Deselected Files Are Not Automatically Removed

Changing the active installation profile changes required verification/download state.

It does not automatically delete physical files already preserved for a deselected group.

Storage cleanup remains separate from selection.

---

# 67. Selection Does Not Bypass Full Frozen-Inventory Authentication

The active profile can reduce the physical repository that must be present.

It does not make malformed/corrupted frozen manifest state acceptable.

The complete frozen build inventory remains part of the current generated trust model.

---

# 68. Error.txt Recovery Does Not Guarantee Upstream Availability

An approved unknown request can still remain unresolved if:

- acceptable source is gone;
- approved HTTPS twin is unavailable;
- redirect policy rejects the source;
- content validation fails;
- source returns different bytes;
- acquisition exceeds current limits.

Visible unresolved state is the correct result in those cases.

---

# 69. Repeater Route Ownership Is Explicit

A file existing under:

```text
TopazServer/Mirror/
```

does not automatically mean the Repeater serves it.

The server intentionally avoids generic unrestricted filesystem serving.

A missing route must be fixed through route/manifest state, not by exposing the whole Mirror.

---

# 70. Local Serving Does Not Prove Upstream Recoverability

A previously preserved local file can continue to serve successfully even after its original upstream source disappears.

Conversely, a valid upstream URL does not mean the local route is automatically owned.

Serving state and acquisition state remain separate.

---

# 71. A Verifier PASS Does Not Prove Application Compatibility

The Verifier proves repository/manifest integrity under current rules.

It does not prove:

- the application resolves locally;
- TLS trust works;
- every feature uses represented routes;
- account/cloud services are available.

Application testing remains a separate layer.

---

# 72. Application Success Does Not Prove Repository Integrity

The reverse is also true.

An application can appear to work while some selected files are:

- missing;
- stale;
- unused by the tested workflow;
- corrupted but not exercised.

Use the Verifier for repository integrity.

---

# 73. Current Limitations Summary

| Area | Current boundary |
| --- | --- |
| **Service scope** | Model/support-resource hosting, not all Topaz services |
| **Future versions** | Require observation/testing; not automatically guaranteed |
| **Unknown resources** | Controlled recovery rather than blind proxy/download |
| **Upstream availability** | Recovery can fail if acceptable source disappears |
| **Hashless recovery** | Measured digest is a baseline, not retroactive authorship proof |
| **HTTP recovery** | First-time trust requires approved secure acquisition relationship |
| **Redirects** | New trust-boundary behavior can require a project update |
| **Atomicity** | Multi-file recovery is reconciled, not one global transaction |
| **Partials** | Reused only when continuation can be authenticated safely |
| **Filesystem** | Link-like/racy layouts can be rejected |
| **Storage** | Large repository and temporary repair space required |
| **Python** | Python 3.10+ required |
| **Transfer tools** | Supported external download backend required for acquisition |
| **Certificates** | Short-lived Root CA/leaf; Root CA rollover requires renewed client trust |
| **Linux trust** | Generated helpers target common distribution families |
| **Networking** | Hosts/DNS, stable LAN addressing, and firewall remain environmental |
| **Exposure** | Localhost/trusted LAN, not public Internet hosting |
| **Concurrency** | One active Creator/Downloader per repository is the safe model |
| **Selection** | Active profile has mandatory shared/dynamic constraints |
| **Verification** | Repository integrity and application compatibility are separate claims |

---

# 74. What Should Be Treated as a Defect

A limitation should not be used to excuse a concrete integrity or correctness failure.

Examples that **should** be treated as defects include:

- Verifier accepts bytes that do not match expected SHA-256;
- one host inherits another host's route unexpectedly;
- trusted recovery is marked Fixed while required persistent state is inconsistent;
- unsafe path replacement bypasses managed filesystem checks;
- local certificate cleanup removes an unrelated certificate;
- generated tools disagree about the same valid manifest state.

Those are correctness/integrity problems, not normal limitations.

---

# 75. What Is Usually Not a Defect

Examples of expected bounded behavior include:

- unknown future resource remains unresolved;
- HTTP-only first-time recovery is refused without acceptable secure authority;
- unsupported API request remains Not permitted;
- unsafe link-like repository path is rejected;
- unauthenticated partial is discarded;
- Root CA renewal requires refreshed client trust;
- application cloud feature still needs Internet;
- unavailable upstream asset cannot be reconstructed automatically.

These are consequences of the project's current trust and scope boundaries.

---

# 76. Preservation Guidance

The strongest mitigation for long-term limitations is maintaining verified backups.

Preferred checkpoint:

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

A verified historical copy can remain usable even when the upstream source later changes or disappears.

---

# 77. Where to Go Next

The next page documents release history and the major engineering changes that produced the current behavior:

**[18. Changelog / Release History](Changelog-and-Release-History)**

Related pages:

- **[Supported Applications & Versions](Supported-Applications-and-Versions)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Directory Structure](Directory-Structure)**
- **[Troubleshooting](Troubleshooting)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[16. Testing & Self-Test](Testing-and-Self-Test)**

## Next Page

**[18. Changelog / Release History](Changelog-and-Release-History)**
