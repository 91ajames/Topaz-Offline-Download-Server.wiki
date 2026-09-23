# Integrity & Trust Model

> The **Integrity & Trust Model** defines what evidence the **Topaz Offline Download Server** requires before it accepts a file, manifest, recovered resource, route, or repository state as valid.

This model connects the behavior of the **Creator**, **Downloader**, **SHA-256 Verifier**, manifests, recovery system, and Server Repeater.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The implementation can evolve, but the trust rules documented here are architectural requirements rather than presentation details.

---

# 2. Core Rule

The central rule is:

> **Presence is not proof.**

A file is not accepted merely because:

- it exists;
- it has the expected filename;
- its size appears correct;
- a server returned it successfully;
- the application used it;
- it appears in a manifest;
- it was found during recovery.

The project separates:

```text
exists
  ↓
expected
  ↓
validated
  ↓
trusted
```

Each state requires stronger evidence.

---

# 3. Trust Is Layered

A useful high-level model is:

```text
logical identity
      ↓
source / retrieval policy
      ↓
filesystem destination safety
      ↓
physical byte integrity
      ↓
manifest integrity
      ↓
cross-manifest consistency
      ↓
independent verification
      ↓
trusted repository state
```

No single layer replaces all of the others.

---

# 4. Strong and Weak Evidence

Strong evidence for a known asset can include:

```text
expected logical identity
+
expected size
+
authoritative SHA-256
+
trusted manifest relationship
+
independent Verifier PASS
```

Strong evidence for a recovered asset can include:

```text
approved request
+
acceptable retrieval source
+
measured size
+
measured SHA-256
+
recorded provenance
+
reconciled manifests
+
independent Verifier PASS
```

Weak evidence by itself includes:

```text
filename
HTTP 200
file exists
same byte count
same extension
application accepted file
```

Weak evidence can support diagnosis, but it does not establish repository trust on its own.

---

# 5. Authoritative and Measured Evidence

The project distinguishes between information known beforehand and information learned during recovery.

## Authoritative evidence

Examples:

```text
expected SHA-256
expected size
known manifest record
known logical route
known physical-file relationship
```

## Measured evidence

Examples:

```text
measured SHA-256
measured size
observed request URL
retrieval URL
discovered source relationship
```

A measured hash is valuable future integrity evidence.

It is not retroactively the same thing as a preexisting authoritative reference hash.

---

# 6. SHA-256

Where an authoritative SHA-256 is available, it is the strongest ordinary byte-identity check used by the project.

```text
expected SHA-256
        ↓
hash current file
        ↓
compare
   ┌────┴────┐
 match     mismatch
   │           │
 accept      reject
```

A matching SHA-256 establishes that the current bytes match the byte sequence represented by the expected digest.

It does **not**, by itself, prove publisher authorship or act as a digital signature.

---

# 7. Size Is Supporting Evidence

Expected size remains useful for quickly detecting:

- truncation;
- incomplete transfers;
- oversized responses;
- obviously incorrect files.

But:

```text
same size
   ≠
same bytes
```

Where authoritative SHA-256 exists, the hash remains the stronger integrity check.

---

# 8. Filename Is Not Identity

The project does not identify an asset by filename alone.

Two unrelated resources can have the same filename.

Useful identity can include:

```text
protocol
hostname
URL path
logical URL
application family
local path
expected size
expected SHA-256
manifest relationship
```

Therefore:

```text
same filename
      ≠
same asset
```

---

# 9. Logical and Physical Identity

Multiple logical routes can legitimately map to one physical file.

Example:

```text
URL A ─┐
       ├──► one physical asset
URL B ─┘
```

This is valid only when the project explicitly knows that relationship.

The reverse is also true:

```text
same-looking filename
        ≠
permission to deduplicate
```

Logical identity and physical storage identity remain separate concepts.

---

# 10. Network Success Is Not Integrity Success

A successful transfer proves only that transport completed according to the transfer tool.

It does not prove that the returned bytes are the expected resource.

For example, an endpoint can return:

- an HTML error page;
- an access-denied response;
- stale binary data;
- the wrong model version;
- incomplete content;
- unrelated binary content.

Therefore:

```text
transfer succeeded
       ≠
asset validated
```

---

# 11. HTTPS Is Transport Protection

HTTPS protects the network transport relationship.

It does not independently prove the identity of the downloaded file.

Therefore:

```text
HTTPS succeeded
      ≠
expected bytes confirmed
```

Transport security and file integrity are separate layers.

---

# 12. Request Route and Retrieval Source

The route an application accesses and the URL used to obtain the corresponding physical resource do not always have to be identical.

The project can preserve:

```text
application-facing route
```

while separately recording:

```text
actual retrieval source
```

What matters is that the relationship is explicitly known and preserved rather than assumed.

---

# 13. Redirects Are Part of the Trust Decision

A redirect can change:

- hostname;
- path;
- protocol;
- source identity.

A redirect is therefore not merely a networking detail.

The final source must remain compatible with the project's retrieval policy.

An unexpected protocol or source transition must not silently redefine the expected asset relationship.

---

# 14. Partial Files Are Candidate State

A partial file is not a final repository asset.

```text
.part
 =
incomplete acquisition state
```

not:

```text
trusted file
```

A retained partial can contain bytes from a previous or interrupted transfer and must be evaluated before reuse.

---

# 15. Partial Provenance

The important question is not merely:

```text
Are there bytes in this partial?
```

It is also:

```text
What produced these bytes?
```

A partial can originate from:

- an interrupted valid transfer;
- an earlier rejected attempt;
- a different source;
- a different retrieval context;
- an older run.

The project avoids blindly combining bytes whose source history is no longer compatible.

---

# 16. Hashless Resume Boundary

A retained partial without authoritative final SHA-256 cannot be independently confirmed as belonging to the expected final object across runs.

Such state is restarted rather than blindly continued.

This follows the broader rule:

```text
existing bytes
      ≠
trusted resumable bytes
```

---

# 17. Filesystem Paths Are a Trust Boundary

Integrity checking is not limited to network content and hashes.

The filesystem path itself can change between:

```text
check
```

and:

```text
write / replace / delete
```

Therefore the current project also treats filesystem object identity as part of the trust model.

A pathname that was safe earlier is not automatically assumed to still represent the same object later.

---

# 18. Managed Repository Boundary

Managed files are expected to remain inside the intended repository hierarchy.

The project validates paths against conditions such as:

- traversal outside the repository;
- symbolic links;
- Windows junctions;
- reparse points;
- unexpected non-directory parents;
- non-regular destination objects.

Conceptually:

```text
Mirror root
    ↓
validated parent hierarchy
    ↓
managed destination
```

The Downloader fails closed if the managed path no longer represents the expected repository location.

---

# 19. Link-Like Path Components

A path component that redirects filesystem access somewhere else can violate the repository boundary.

Relevant examples include:

```text
symbolic link
junction
reparse point
```

The project therefore does not intentionally follow these objects as though they were ordinary managed repository directories.

This protects both acquisition and cleanup operations from escaping the intended storage tree.

---

# 20. Hard-Linked Partial State

A managed partial is expected to represent an object owned by that transfer.

A hard-linked partial could allow modifications through one name to alter another name referring to the same underlying file.

For this reason, linked partial state is rejected where exclusive ownership is required.

This adds another rule:

```text
regular filename
      ≠
exclusive file ownership
```

---

# 21. Descriptor-Bound Writing

Where practical, transfer data is written through a file object already opened and validated by the Downloader.

The intended relationship is:

```text
validate/open object
       ↓
hold file descriptor
       ↓
write transfer bytes
       ↓
confirm named path still represents object
```

This is stronger than repeatedly trusting a mutable pathname.

---

# 22. Object Identity Must Remain Stable

The Downloader can compare the identity of the opened file with the object currently named by the managed path.

If the pathname has changed during the operation:

```text
expected object
      ≠
current named object
```

the operation is refused rather than treating the replacement as if it were the original validated object.

This protects:

- transfer completion;
- partial resume;
- promotion;
- cleanup;
- final validation.

---

# 23. Cleanup Is Also a Trust Operation

Deleting a failed file can be dangerous if the pathname was replaced after the program decided what should be removed.

Therefore:

```text
decided to delete object A
        ↓
path replaced with object B
        ↓
must not blindly delete B
```

Where object identity has been established, cleanup is tied to the expected managed object.

If the identity no longer matches, refusing cleanup is safer than deleting an unrelated replacement.

---

# 24. Safe Promotion

Completed downloads remain candidate state until validation is finished.

The safer sequence is:

```text
download candidate
       ↓
validate candidate
       ↓
confirm candidate identity
       ↓
promote
       ↓
validate installed state
```

rather than:

```text
overwrite destination immediately
       ↓
validate afterward
```

This reduces the chance that a failed transfer destroys usable repository state.

---

# 25. Write-Time Transfer Limits

Expected file size is also useful while the transfer is being written.

A transfer should not be allowed to write indefinitely merely because the remote endpoint continues sending data.

Where a size is known, the transfer can be bounded according to the remaining expected bytes.

For unknown-size acquisition, a project-defined upper boundary is still used.

This turns size into both:

```text
integrity evidence
```

and:

```text
write-safety boundary
```

---

# 26. Manifest Trust

A manifest is not trusted merely because it is valid JSON.

```text
parseable JSON
      ≠
trusted manifest
```

Manifest trust can depend on:

- expected schema;
- expected identity;
- expected integrity;
- valid fields;
- valid relationships;
- compatible cross-manifest state.

---

# 27. Manifest Index

The Manifest Index provides an integrity-aware anchor for the expected manifest set.

Conceptually:

```text
Manifest Index
      ↓
expected manifest identity
      ↓
expected manifest bytes
      ↓
validated manifest contents
      ↓
trusted records
```

A manifest outside that relationship should not silently become authoritative project state.

---

# 28. Same Manifest Bytes Must Be Used

A critical invariant is:

```text
manifest bytes validated
        =
manifest bytes parsed
```

Unsafe behavior would be:

```text
validate manifest A
        ↓
file replaced
        ↓
parse manifest B
        ↓
accept B under A's validation
```

The trust model prevents this check/use split by ensuring the bytes accepted by the integrity check are the bytes used for parsing.

---

# 29. Why Manifest Replacement Matters

This boundary is relevant even without deliberate interference.

Manifest files can change because of:

- another process;
- regeneration;
- synchronization software;
- manual editing;
- filesystem replacement.

The rule therefore protects both security and ordinary state consistency.

---

# 30. Server Assets and Discovered Assets

The recovery system maintains different state for different roles.

Conceptually:

```text
Discovered Assets
=
validated discovered/recovered information
```

```text
Server Assets
=
server-visible trusted asset relationships
```

A record existing on one side does not automatically prove the other side is complete.

---

# 31. Cross-Manifest Consistency

Where a recovered resource is required in both manifest roles:

```text
physical file
+
Discovered Assets
+
Server Assets
```

must describe one compatible state.

If only part of that relationship exists, recovery remains incomplete.

---

# 32. Recovery Is Not One Filesystem Transaction

Recovery can involve multiple independent writes:

```text
physical file
Discovered Assets
Server Assets
Manifest Index
Error.txt state
```

One operation can succeed while another fails.

Therefore:

```text
file recovered
      ≠
recovery complete
```

A later run must inspect the surviving state and reconcile what remains.

---

# 33. Found Is Not Fixed

This is one of the project's most important reporting rules.

```text
Found
≠
Fixed
```

`Found` can mean that the project located:

- a source;
- a file;
- a candidate;
- an expected resource relationship.

`Fixed` means that the previously unresolved condition was successfully corrected.

A physical file alone is not enough if required repository state remains inconsistent.

---

# 34. Error.txt Is Operational Input

The runtime recovery bridge is:

```text
Topaz_Offline_Download_Creator_Error.txt
```

It records unresolved runtime requests.

It does not itself establish:

- source trust;
- file trust;
- manifest trust;
- route trust;
- provenance.

It is input to the controlled recovery process, not an authoritative inventory.

---

# 35. Recovery Trust Chain

A recovered resource follows a chain conceptually similar to:

```text
approved request
      ↓
acceptable source relationship
      ↓
candidate acquisition
      ↓
filesystem-safe installation
      ↓
size / SHA-256 measurement
      ↓
authoritative comparison where available
      ↓
provenance preservation
      ↓
manifest updates
      ↓
cross-manifest reconciliation
      ↓
Verifier PASS
      ↓
trusted recovered state
```

Skipping a required stage weakens the final claim.

---

# 36. ZIP Integrity

ZIP validation is supplemental when stronger authoritative integrity is unavailable.

If authoritative SHA-256 exists:

```text
SHA-256 match
      ↓
expected archive bytes confirmed
```

Deep archive reinspection is not required merely to prove the same byte identity again.

If no authoritative hash exists, useful supplemental checks can include:

- archive readability;
- central-directory validity;
- CRC checks;
- expected content structure.

---

# 37. Independent Verification

The Downloader modifies repository state.

The Verifier independently inspects it.

```text
Downloader
=
acquire / repair / install
```

```text
Verifier
=
independently validate final state
```

This separation prevents the acquisition path from being the only component declaring its own work correct.

Both programs originate from the same Creator, so this is operational independence rather than an independent software supply chain.

---

# 38. What a Verifier PASS Means

A clean Verifier result means that the current known repository state satisfies the integrity and consistency checks implemented by the current release.

It does **not** mean:

- every future application request is already known;
- every possible Topaz version is covered;
- every application feature has been tested;
- licensing/account/cloud services are available offline.

Repository integrity and repository completeness are different concepts.

---

# 39. Route Trust

The Repeater serves explicit known routes rather than every file present beneath the repository.

Route identity includes:

```text
protocol
+
hostname
+
path
+
asset mapping
```

Therefore:

```text
file exists on disk
      ≠
file is authorized on every route
```

This is the basis of deny-by-default route ownership.

---

# 40. Local Route Protocol Policy

Ordinary exact known model routes are protocol-neutral locally where the current route map explicitly permits that behavior.

This means a known host/path can be served through either local HTTP or HTTPS when that route is part of the approved model-route set.

At the same time, some probe/support routes remain explicitly HTTPS-only.

Therefore:

```text
ordinary model route
      ≠
special HTTPS-only route
```

and:

```text
local HTTP compatibility
      ≠
permission to weaken upstream acquisition policy
```

The Repeater's local serving policy and the Downloader's upstream retrieval policy remain separate trust decisions.

---

# 41. SNI and Connection Identity

For local HTTPS, hostname identity must remain associated with the correct TLS connection.

Conceptually:

```text
connection A
↔
hostname A
```

```text
connection B
↔
hostname B
```

Connection-specific hostname state prevents one TLS connection from inheriting another connection's route identity.

---

# 42. Certificate Trust Is Separate

Local certificate trust establishes the local HTTPS endpoint.

It does not validate repository bytes.

Therefore:

```text
certificate trusted
      ≠
asset integrity verified
```

Likewise:

```text
TLS works
      ≠
manifest state is correct
```

These trust layers intentionally remain separate.

---

# 43. Least Privilege

System-level privileges are used only where required for platform integration, such as:

- certificate trust-store operations;
- hosts-file changes.

Normal repository acquisition, verification, and serving should run with ordinary user privileges where practical.

Reducing unnecessary elevation reduces the impact of a defect.

---

# 44. Mixed Release State

The generated Creator, Downloader, Verifier, Repeater, manifests, and helpers are intended to operate as a matched set.

Mixing unrelated generated components can create disagreements in:

- schemas;
- path expectations;
- integrity rules;
- recovery behavior;
- route state;
- reporting.

A repository should be regenerated and validated consistently rather than assembled from arbitrary generated revisions.

---

# 45. Availability Does Not Override Integrity

If a required authoritative resource is no longer available upstream, the correct state may be:

```text
missing
```

or:

```text
unresolved
```

It should not automatically become:

```text
accept some different available file
```

Long-term preservation depends on retaining that distinction.

---

# 46. Compatibility and Completeness

A server environment can be compatible with an application while the repository is still missing a resource that a particular feature later requests.

Therefore:

```text
server compatibility
      ≠
repository completeness
```

A clean known repository can still discover a new legitimate requirement later.

That is what the recovery workflow is designed to handle.

---

# 47. False Success Is Worse Than Visible Failure

The project prefers:

```text
clear unresolved failure
```

over:

```text
silent partial success
```

Visible failure can be investigated and repaired.

False success can lead to:

- bad backups;
- inconsistent manifests;
- incorrect serving state;
- misleading recovery reports;
- future verification failures.

Failing closed is therefore intentional in many integrity-sensitive paths.

---

# 48. Trust Conflicts

When trusted evidence disagrees, the disagreement itself must be investigated.

Example:

```text
expected SHA-256 = X
current trusted metadata = Y
```

The project should not resolve that conflict by simply choosing whichever value matches the current file.

The cause may be:

- wrong mapping;
- stale metadata;
- changed upstream resource;
- mixed release state;
- incorrect alias relationship.

Conflicting evidence is not a successful trust state.

---

# 49. Backup Trust Point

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

The backup should preserve more than physical model files.

Important state includes:

- manifests;
- Manifest Index;
- discovered/recovered state;
- Server Assets;
- generated tools;
- current Creator;
- relevant reports.

The metadata explains how the physical bytes relate to the server environment.

---

# 50. Restore Trust

A restored backup should be reverified before being assumed current.

A restore can introduce:

- missing files;
- stale metadata;
- partial copies;
- mixed versions;
- path changes;
- filesystem corruption.

Recommended sequence:

```text
restore
   ↓
run current/matching Creator
   ↓
reconcile generated state
   ↓
run Downloader if required
   ↓
run Verifier
   ↓
server test
```

---

# 51. Known-Asset Acceptance

A strongly validated known asset should satisfy the applicable conditions:

- [ ] logical identity is correct;
- [ ] local path is correct;
- [ ] managed filesystem path is safe;
- [ ] physical file exists;
- [ ] expected size matches;
- [ ] authoritative SHA-256 matches where available;
- [ ] manifest state is valid;
- [ ] required cross-manifest relationships agree;
- [ ] no conflicting trusted metadata exists;
- [ ] independent Verifier passes.

---

# 52. Recovered-Asset Acceptance

A recovered asset should satisfy the applicable conditions:

- [ ] runtime request is acceptable for discovery;
- [ ] retrieval source relationship is valid;
- [ ] transport policy is satisfied;
- [ ] installation path remains within the managed repository;
- [ ] candidate bytes are validated;
- [ ] actual size is recorded;
- [ ] SHA-256 is recorded;
- [ ] authoritative SHA-256 is checked where available;
- [ ] provenance is preserved;
- [ ] Discovered Assets is correct;
- [ ] Server Assets is correct where required;
- [ ] Manifest Index represents the current state;
- [ ] Error.txt is not falsely marked fixed;
- [ ] Verifier passes;
- [ ] runtime serving is retested.

---

# 53. Core Trust Invariants

The complete model can be reduced to a set of rules:

```text
file exists
≠
file is trusted
```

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
HTTP 200
≠
integrity success
```

```text
HTTPS success
≠
expected file identity
```

```text
partial exists
≠
partial is safe to resume
```

```text
safe pathname checked earlier
≠
same filesystem object later
```

```text
parseable JSON
≠
trusted manifest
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

```text
Verifier PASS
≠
future repository completeness
```

These distinctions are the foundation of the project's integrity model.

---

# 54. Trust Model in One Sentence

The project treats repository state as trusted only when:

> **the expected logical identity, managed filesystem object, physical bytes, manifest relationships, provenance, route state, and current integrity rules agree, and independent verification confirms that state.**

---

# 55. Responsibility Summary

| Layer | Primary responsibility |
| --- | --- |
| **Creator** | Generate and reconcile expected project state |
| **Downloader** | Acquire, repair, and safely install physical assets |
| **SHA-256 Verifier** | Independently validate repository and manifest consistency |
| **Manifest Index** | Anchor expected manifest integrity |
| **Server Assets** | Describe server-visible asset relationships |
| **Discovered Assets** | Preserve validated discovered/recovered state |
| **Recovery system** | Convert runtime observations into reconciled repository state |
| **Repeater** | Serve explicit known routes and report approved unknown requests |
| **Certificate system** | Establish the local TLS endpoint |
| **Error.txt / reports** | Describe unresolved workflow state without replacing trust anchors |

---

# 56. Where to Go Next

The next page documents the physical project layout and where the repository, generated programs, manifests, reports, certificates, and supporting files are stored:

**[13. Directory Structure](Directory-Structure)**

Related pages:

- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**

## Next Page

**[13. Directory Structure](Directory-Structure)**
