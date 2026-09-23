# Dynamic Recovery & Error Discovery

> The **Dynamic Recovery & Error Discovery** subsystem allows the **Topaz Offline Download Server** to learn about approved resources that were not part of the original known inventory, recover them through controlled acquisition, preserve their provenance, reconcile them into persistent project state, and verify the result before the request is considered resolved.

This workflow connects the **Server Repeater**, **Creator**, **Downloader**, **Manifests**, and **SHA-256 Verifier**.

For the manifest roles used by recovery, see **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

Dynamic recovery is part of the normal project architecture.

It is not an ad-hoc file-copy procedure.

---

# 2. Why Dynamic Recovery Exists

A frozen inventory cannot always predict every resource that every application/version/feature will request.

Runtime use can reveal:

- a model not present in the frozen inventory;
- a new model revision;
- a supplemental package;
- a support/static resource;
- a previously unseen alias;
- a legacy application-facing route;
- a resource used only by a particular feature.

Dynamic recovery lets the repository expand without automatically trusting every unknown request.

---

# 3. Recovery Is Deliberately Controlled

The project does **not** use:

```text
unknown request
      ↓
download requested URL blindly
      ↓
trust file immediately
      ↓
serve forever
```

The intended flow is:

```text
unknown approved request
        ↓
record unresolved state
        ↓
Creator recovery
        ↓
validate route / host / path
        ↓
establish acceptable source
        ↓
acquire candidate
        ↓
establish byte identity
        ↓
validate content
        ↓
record provenance
        ↓
write correct discovered state
        ↓
reconcile Server Assets if required
        ↓
mark report Fixed
        ↓
Verifier
        ↓
Repeater retest
```

Each stage has a separate purpose.

---

# 4. Recovery Starts at Runtime

The normal runtime flow begins in the Repeater:

```text
application request
      ↓
known owned route?
   ┌──┴───┐
  yes     no
   │       │
 serve   eligible for discovery?
             ┌──┴───┐
            yes     no
             │       │
          report    deny / ignore
```

Only requests inside the project's approved discovery scope are candidates for automatic recovery.

---

# 5. Error.txt

The main runtime recovery bridge is:

```text
Topaz_Offline_Download_Creator_Error.txt
```

The Repeater can record approved unresolved URLs there.

The file preserves operational evidence for the next Creator run.

---

# 6. Error.txt Is Not a Trust Database

An entry such as:

```text
URL : https://host/path/file
```

means:

```text
this approved runtime request remains unresolved
```

It does **not** mean:

```text
this URL or file is trusted
```

Error.txt is a recovery queue/report.

It is not:

- frozen inventory;
- Discovered Inventory;
- Discovered Assets;
- Server Assets;
- Manifest Index.

---

# 7. Error.txt Resource Limits

The current runtime/recovery path applies bounded report limits.

Current limits include:

```text
Maximum report size : 16 MiB
Maximum URL length  : 8192 characters
Maximum URL entries : 10000
```

These limits prevent an operational error report from becoming an unbounded ingestion channel.

---

# 8. Error.txt URL Validation

The Creator validates recovery URLs before acting on them.

Rejected input can include:

- unsupported schemes;
- unexpected ports;
- unapproved hosts;
- usernames/passwords in the URL;
- query strings on original Error.txt authority requests;
- fragments;
- control/non-printable characters;
- malformed URLs.

A string appearing after `URL :` is not sufficient by itself.

---

# 9. Duplicate Error Entries

The Creator deduplicates repeated unresolved URLs when reading Error.txt.

Repeated application requests therefore do not need to trigger repeated acquisition attempts for the exact same unresolved URL during one recovery run.

---

# 10. Recovery URL vs. Delivery Capability URL

The original Error.txt entry represents the application-facing authority request.

It is not treated as an arbitrary signed/capability delivery URL.

Validated downstream redirects can have different rules when the project has explicitly approved that delivery relationship.

This keeps:

```text
original application request
```

separate from:

```text
validated delivery source
```

---

# 11. Known Route Ownership Is Checked First

Before treating a request as a new discovery, the Creator checks whether the path already belongs to the frozen V2 inventory.

For a known V2 path:

```text
correct owner route
      ↓
normal known-file recovery
```

but:

```text
known path through wrong host/owner route
      ↓
REPORTED-REJECTED
```

A wrong route is not converted into a new alias merely because its path resembles a real known file.

---

# 12. REPORTED-REJECTED

When an Error.txt request targets a known V2 path through a route that does not own that path, the Creator can retire the report entry as:

```text
REPORTED-REJECTED : <url>
```

This means the request was evaluated and rejected as an invalid route relationship.

It is different from:

```text
REPORTED-FIXED
```

and different from leaving an unsupported request unresolved.

---

# 13. Not Permitted

Some requests are recognized by the report parser but are not eligible for automatic recovery.

Examples can include:

- blocked path classes;
- nonrecoverable hosts;
- unsupported extensions;
- paths that fail safety validation;
- HTTP requests without an acceptable recovery relationship.

These are reported as:

```text
Not permitted
```

and remain unresolved.

Recognition is deliberately broader than recovery authorization.

---

# 14. Recovery Destination Safety

The URL path is decoded and normalized before it becomes a Mirror path.

The recovery path rejects conditions such as:

- malformed percent escapes;
- encoded slash/backslash tricks;
- backslashes;
- `.` or `..` components;
- colon-bearing path components;
- empty/invalid paths;
- path escape from the Mirror;
- link-like managed path components.

Conceptually:

```text
approved URL path
      ↓
safe decoded path
      ↓
managed Mirror destination
```

---

# 15. Exact Case for Known Paths

Known frozen V2 paths preserve their canonical path identity.

A case-mutated version of a known path is not silently accepted as the same route when the generated state requires the exact canonical path.

This prevents ambiguous ownership on filesystems whose case behavior differs.

---

# 16. Recoverable Hosts and File Types

Automatic unknown-file recovery is restricted to project-approved hosts and recoverable file/resource suffixes.

This prevents the Creator from turning the recovery system into a general-purpose web downloader.

API, telemetry, and unrelated host traffic do not automatically become static-file recovery candidates.

---

# 17. Hosts-File Safety Before Network Recovery

Before network recovery begins, the Creator checks the active system hosts file.

If a target recovery hostname is still redirected locally:

```text
Topaz host
      ↓
hosts file
      ↓
local Repeater
```

then network recovery is blocked.

The Creator instructs the user to remove or comment out those mappings before recovery.

This prevents:

```text
Creator recovery
      ↓
local Repeater
      ↓
same unresolved request
```

instead of reaching the real upstream source.

---

# 18. Embedded Recovery Resources

Some known project support resources have embedded trusted fallback bytes.

Examples include controlled local support/test resources.

For those files, recovery can restore the known embedded copy without depending on an upstream download.

Embedded fallback is used only where the project already has a pinned known-good resource.

---

# 19. Known Frozen Files

If Error.txt refers to a route already represented by the frozen V2 inventory, the Creator already has:

```text
expected size
+
authoritative SHA-256
```

Recovery therefore behaves as repair of known state rather than creation of new discovered authority.

If the existing file matches the known integrity values, the report can be closed without redownloading it.

---

# 20. Existing Known File

For a known frozen or embedded resource:

```text
existing file
      ↓
expected size + SHA-256 match?
   ┌──┴───┐
  yes     no
   │       │
 mark    repair / restore
 Fixed
```

The report transition is still a separate operation.

---

# 21. First-Time Unknown Discovery

For a resource without a preexisting authoritative SHA-256, the recovery operation has to establish a new measured byte baseline safely.

Conceptually:

```text
approved source
      ↓
authenticated transfer
      ↓
transfer-bound size
      ↓
transfer-bound SHA-256
      ↓
content validation
      ↓
promotion
      ↓
post-promotion validation
      ↓
discovered state
```

The measured digest becomes the persistent baseline for those recovered bytes.

---

# 22. HTTP Observation Does Not Establish First-Time Trust

An application can legitimately request an HTTP route locally.

That does **not** mean plaintext HTTP is allowed to establish a new discovered digest.

For a first-time observed HTTP recovery:

```text
observed HTTP URL
      ↓
construct exact same-host/path HTTPS twin
      ↓
acquire through HTTPS
      ↓
establish byte identity
      ↓
preserve HTTP alias as provenance/route identity
```

---

# 23. No Silent Plaintext Bootstrap

If the exact approved HTTPS twin is unavailable:

```text
first-time HTTP discovery
      ↓
HTTPS twin unavailable
      ↓
remain unresolved
```

The Creator does **not** silently fall back to the HTTP response to create new trusted discovered state.

This is one of the central recovery trust rules.

---

# 24. Local HTTP and Upstream HTTPS Are Separate

The Repeater can serve ordinary known model routes locally over HTTP where the current route map permits it.

That local compatibility behavior does not weaken recovery acquisition policy.

Therefore:

```text
local HTTP route allowed
      ≠
HTTP accepted as first acquisition authority
```

The two layers have different responsibilities.

---

# 25. HTTPS Acquisition Does Not Mean URL Identity Is Lost

When an HTTP request is recovered through its HTTPS twin, the Creator can preserve both relationships:

```text
source_url  : HTTPS acquisition authority
source_urls : HTTPS + original HTTP alias
```

The original application-facing HTTP URL remains useful provenance/route information.

It simply does not establish the first trusted bytes.

---

# 26. Existing Trusted Discovered Record

A previously recovered resource can already have persistent:

```text
size
SHA-256
source URL(s)
```

in Discovered Inventory or Discovered Assets.

If the physical file still matches that baseline, the Creator can reuse it.

The stored record is not trusted solely by pathname; its manifest schema, payload checksum, provenance, and file integrity are validated first.

---

# 27. Existing Discovered Support Asset Must Reconcile

For a trusted recovered support/static asset, the Creator checks that the corresponding Server Assets relationship is present.

If Server Assets reconciliation fails:

```text
trusted bytes exist
      ↓
Discovered Assets valid
      ↓
Server Assets incomplete
      ↓
report remains unresolved
```

The request is not marked Fixed merely because the file exists.

---

# 28. Existing Bytes From a New Source URL

A subtle case occurs when:

```text
destination already contains trusted bytes
```

but:

```text
new observed URL is not yet an owner/source alias
```

The Creator does not simply append the new URL to provenance.

Instead it downloads an isolated comparison candidate from the proposed source.

---

# 29. Isolated Alias Verification

The alias-verification flow is:

```text
existing destination
      ↓
new source URL
      ↓
download isolated candidate
      ↓
establish candidate size + SHA-256
      ↓
candidate matches existing destination exactly?
   ┌──┴───┐
  yes     no
   │       │
add      preserve existing file
source   leave report unresolved
alias
```

This proves that the additional source actually serves the same bytes before ownership is expanded.

---

# 30. Alias Collision

If the new source returns bytes that differ from the existing trusted destination:

```text
destination collision
```

The existing trusted file is preserved.

The Creator does not replace it merely to satisfy the newly observed URL.

The report remains unresolved for investigation.

---

# 31. Discovered Inventory vs. Discovered Assets

Recovered resources are partitioned into two dynamic roles.

## Discovered Inventory

Model/package-like recovered inventory.

## Discovered Assets

Support/static recovered resources.

Classification uses the shared extension/source relationship rules.

The same physical path cannot belong to both sides.

---

# 32. Deploy/Support Classification

A resource with an otherwise inventory-like extension can still be classified as support/static state when its approved source relationship identifies it as a deploy/support asset.

Mixed provenance that would classify the same recovered path partly as inventory and partly as support is rejected.

The classification must remain coherent across all source URLs for the record.

---

# 33. Existing Classification Cannot Flip Through an Alias

If a path already belongs to:

```text
Discovered Inventory
```

a new alias cannot silently move it to:

```text
Discovered Assets
```

and vice versa.

A new source relationship must remain compatible with the path's established dynamic role.

---

# 34. Frozen Inventory Takes Precedence

If a recovered inventory path is later incorporated into the frozen/base inventory:

```text
frozen ownership
      ↓
dynamic duplicate removed
```

A discovered record is not retained as a competing authority for a path now owned by the frozen inventory.

---

# 35. Recovered Integrity Record

A committed recovered record can preserve:

```text
relative_path
size_bytes
sha256
source
source_url
source_urls
```

where applicable.

For first-time hashless discovery, the size/SHA-256 is carried from the authenticated transfer into the provenance commit rather than being casually reconstructed from an unrelated later pathname read.

---

# 36. Transfer-Bound Integrity

The current recovery path can carry:

```text
authenticated transfer size
+
authenticated transfer SHA-256
```

forward into final discovered-state creation.

This reduces the gap between:

```text
bytes that were authenticated during transfer
```

and:

```text
bytes whose provenance is committed
```

The installed destination is also checked against that established identity before the record is accepted.

---

# 37. Content Validation Is a Separate Gate

A transfer-bound SHA-256 proves the exact bytes that were received.

For first-time discovery, the Creator still performs content-oriented validation where applicable.

This helps reject responses such as:

- HTML error pages;
- malformed JSON;
- malformed/corrupt ZIP content;
- obviously unusable response bodies.

Therefore:

```text
transfer-bound SHA established
      ≠
content automatically acceptable
```

---

# 38. Redirect Policy

Recovery follows controlled redirect behavior.

A redirect cannot silently authorize:

- plaintext downgrade;
- arbitrary host change;
- unsafe delivery path;
- unapproved capability relationship.

The transfer backend runs with HTTP downgrade disabled.

Redirect acceptance is part of recovery policy, not merely networking convenience.

---

# 39. Write-Time Acquisition Limits

Recovery downloads are bounded while bytes are being written.

For a known-size resource:

```text
expected remaining bytes
```

provides the transfer budget.

For unknown-size recovery, a project-defined upper acquisition limit applies.

A response that exceeds the allowed write budget is rejected and its unsafe partial state is removed.

---

# 40. Partial Recovery Files

Recovery uses a `.part` candidate while acquisition is incomplete.

A partial can survive interruption when it has enough authenticated state to be useful.

However:

```text
partial exists
      ≠
safe to resume
```

The recovery path determines whether the retained bytes have a trustworthy continuation relationship.

---

# 41. SHA-Pinned Resume

For recovery where an authoritative expected SHA-256 already exists, resume can use the final expected digest to authenticate the reconstructed completed file.

Acquisition still remains HTTPS-oriented.

The authoritative final hash does not grant permission to downgrade transport.

---

# 42. First-Time Hashless Resume

A first-time hashless recovery cannot rely on an arbitrary old partial.

It can resume only when the retained partial is bound to a policy-validated authenticated HTTPS transfer checkpoint.

Legacy/unbound partial state is discarded.

---

# 43. Authenticated Recovery Checkpoint

An authenticated partial checkpoint can preserve enough information to establish:

- source URL;
- expected complete object size;
- authenticated partial size;
- authenticated partial SHA-256;
- remote continuation identity where available.

The checkpoint allows a later Range request to continue the same proven object.

---

# 44. Changed Remote Object

If the remote object/range relationship no longer proves that continuation belongs to the same object:

```text
checkpoint invalidated
      ↓
do not combine bytes
      ↓
restart clean acquisition
```

Bandwidth savings do not override provenance.

---

# 45. Resume Rejection

If the transfer backend rejects resume or the resume makes no progress:

```text
restart from byte zero
```

can be safer than repeatedly appending to ambiguous state.

---

# 46. Completed Partial Validation

A retained authenticated partial that already equals the complete expected object size is still validated before promotion.

It is not renamed into place solely because its byte count looks complete.

---

# 47. Safe Replacement

When an invalid existing trusted file needs replacement, the Creator downloads and validates the replacement candidate while preserving the old destination until the candidate succeeds.

Conceptually:

```text
existing bad/old file
      ↓
acquire candidate separately
      ↓
candidate validates
      ↓
controlled replacement
```

A failed candidate should not needlessly destroy the previous file.

---

# 48. Post-Promotion Validation

After a recovered candidate becomes the destination, the Creator checks that the installed bytes still match the identity established during recovery.

If the destination changed during promotion/finalization:

```text
recovery remains untrusted
```

The provenance record is not committed as though nothing happened.

---

# 49. Provenance Commit

After successful physical recovery:

```text
final size / SHA-256 established
        ↓
source URLs normalized
        ↓
classification determined
        ↓
Discovered Inventory or Assets written
        ↓
Server Assets written where required
```

Only after the required persistent state is committed should the report transition toward Fixed.

---

# 50. Cancellation During Finalization

If Ctrl+C arrives after the completed bytes have been established but while the Creator is committing SHA-256/provenance state, the current design defers that interruption until the integrity/provenance commit finishes.

Conceptually:

```text
completed authenticated recovery
      ↓
Ctrl+C requested
      ↓
finish durable provenance commit
      ↓
honor cancellation
```

This avoids leaving completed bytes without the corresponding persistent recovery record solely because cancellation arrived in the final commit window.

---

# 51. Report Transition Happens After Durable Recovery State

The intended ordering is:

```text
recover/validate bytes
      ↓
commit discovered/provenance state
      ↓
reconcile Server Assets if required
      ↓
update Error.txt to REPORTED-FIXED
```

The report is the final workflow transition, not the primary trust record.

---

# 52. REPORTED-FIXED

An unresolved entry:

```text
URL : <url>
```

can be changed to:

```text
REPORTED-FIXED : <url>
```

only after the Creator has established the required recovered state for that URL.

Other diagnostic lines in Error.txt are preserved.

---

# 53. Found Is Not Fixed

The project intentionally distinguishes:

```text
Found
≠
Fixed
```

A resource can be found because:

- a source exists;
- a candidate downloaded;
- physical bytes already exist.

It is fixed only when the required integrity, provenance, manifest, and report state is complete.

---

# 54. Report Update Failure

A subtle but important case is:

```text
physical recovery succeeded
      ↓
discovered/provenance state committed
      ↓
Error.txt update failed
```

The Creator reports the URL as still unresolved.

It does **not** discard the durable recovered state merely to make the report and repository appear synchronized.

---

# 55. Next-Run Closure Without Redownload

If recovery state was successfully committed but the report transition failed, the next Creator run can:

```text
find persistent trusted recovered baseline
      ↓
verify physical bytes
      ↓
reconcile required Server Assets
      ↓
mark original URL REPORTED-FIXED
```

without downloading the completed resource again.

This makes report-update failures recoverable and idempotent.

---

# 56. Partial Multi-Manifest Commit

Recovery state can span more than one file.

For a support asset, for example:

```text
Discovered Assets
      +
Server Assets
```

may both need updating.

These writes are not one multi-file transaction.

An interruption can leave only one side persisted.

---

# 57. Rerun Reconciliation

The Creator is designed to repair a valid one-sided recovery state on a later run.

For example:

```text
Discovered Assets present
Server Assets missing
      ↓
Creator rerun
      ↓
validate discovered record
      ↓
re-import into Server Assets
      ↓
complete relationship
```

This prevents a partial commit from becoming permanent inconsistent state.

---

# 58. False-Fixed Prevention

A persisted discovery record is not sufficient reason by itself to mark Error.txt Fixed.

Before closure, the Creator confirms the required relationship is coherent.

For recovered support assets:

```text
trusted bytes
+
Discovered Assets
+
Server Assets
```

must agree where all three are required.

---

# 59. Recovery of Existing Invalid Discovered Files

If an existing discovered file no longer matches its recorded size/SHA-256:

```text
existing file
      ↓
fails trusted baseline
      ↓
replacement required
```

The old record is not silently updated to match the corrupted bytes.

The recovery process attempts to restore a file matching the trusted established baseline/source relationship.

---

# 60. Recovery of Known Frozen Files

The same principle applies more strongly to known frozen V2 resources.

If expected size/hash do not match:

```text
current file invalid
```

The Creator does not alter the frozen digest to match the current file.

It restores/repairs the physical state.

---

# 61. Recovery Summary

At the end of a recovery run, the Creator separately reports categories such as:

```text
Downloaded
Already present
Aliases verified
Route rejected
Not permitted
Failed
```

These categories describe different outcomes.

They should not be collapsed into one generic success count.

---

# 62. Downloaded

`Downloaded` means a recovery acquisition completed through the current workflow.

For a complete recovery, this also requires final integrity/provenance recording and successful report transition.

---

# 63. Already Present

`Already present` means the required bytes were already on disk and matched a trusted known/recovered baseline.

For recovered support state, required manifest reconciliation still has to succeed before the report closes.

---

# 64. Aliases Verified

`Aliases verified` means a proposed additional source/route relationship was independently checked against the already trusted destination bytes.

The alias is added only when the candidate source produces matching content.

---

# 65. Route Rejected

`Route rejected` means the request targeted a known route/path through an ownership relationship the project rejects.

The report can transition to:

```text
REPORTED-REJECTED
```

because retrying the same wrong route as a discovery would be incorrect.

---

# 66. Not Permitted

`Not permitted` means the URL is not eligible for automatic recovery under current policy.

It remains unresolved for manual investigation or future project support.

No automatic trust expansion occurs.

---

# 67. Failed

`Failed` can represent:

- network failure;
- source unavailable;
- integrity failure;
- content validation failure;
- manifest/provenance commit failure;
- report-transition failure;
- destination collision;
- Server Assets reconciliation failure.

The underlying diagnostic should be preserved.

---

# 68. Recovery Completion Result

A recovery run returns complete success only when there are no:

```text
Failed
```

and no:

```text
Not permitted
```

entries.

Rejected wrong-owner routes are a handled outcome rather than an unresolved automatic-recovery candidate when their report entry is successfully retired.

---

# 69. After Recovery

After dynamic recovery changes repository state:

```text
Creator recovery/reconciliation
      ↓
Downloader if additional selected work exists
      ↓
SHA-256 Verifier
      ↓
restart Repeater
      ↓
retest application
```

The running Repeater should be restarted so it uses the newly generated/reconciled state.

---

# 70. Verifier Is the Final Independent Check

Creator recovery can establish and commit discovered state.

The Verifier then independently checks:

- recovered physical file;
- Discovered Inventory;
- Discovered Assets;
- Server Assets;
- size/SHA-256 relationships;
- cross-manifest consistency.

Recovery should not replace this final independent check.

---

# 71. Recovery Does Not Rewrite Frozen Snapshots

Runtime discovery is stored in the dynamic side manifests.

It does not rewrite the frozen snapshot manifests as though the resource had always been part of the original capture.

Conceptually:

```text
frozen inventory
      remains frozen
```

while:

```text
dynamic learned state
      remains separately mutable
```

---

# 72. Future Promotion Into Frozen Inventory

A later Creator release can formally add a previously discovered resource to the frozen inventory.

When that happens, the frozen inventory becomes the stronger owner and the stale dynamic inventory copy is pruned.

This is migration, not runtime mutation of the old frozen snapshot.

---

# 73. Recovery and Installation Selection

Dynamic recovery/discovery state remains mandatory regardless of which optional application/version groups are selected.

This allows runtime observations to survive even when the active installation profile is smaller than the complete preserved frozen inventory.

Selection does not disable recovery infrastructure.

---

# 74. Recovery and Backups

Do not establish the main trusted backup point immediately after a new resource merely downloads.

Preferred sequence:

```text
recovery complete
      ↓
Verifier PASS
      ↓
server test PASS
      ↓
no unresolved recovery state
      ↓
backup
```

Preserve dynamic manifests and Error.txt/report state with the physical repository.

---

# 75. Do Not Manually Clear Error.txt

Deleting Error.txt can hide unresolved recovery work.

If an entry cannot be recovered automatically, preserve it until:

- the problem is intentionally resolved;
- the route is formally rejected;
- the project is updated to support it;
- the entry is intentionally reviewed and retired.

Absence of the report is not proof that recovery succeeded.

---

# 76. Do Not Manually Create Discovered Records

A manually created record can bypass:

- host/path validation;
- source policy;
- measured integrity;
- provenance;
- manifest partition rules;
- Server Assets reconciliation.

Use the Creator recovery workflow instead.

---

# 77. Do Not Treat HTTP 200 as Recovery Success

A successful HTTP response can still contain:

- HTML;
- an error document;
- stale bytes;
- unrelated bytes;
- a redirect to an unapproved source.

Recovery success requires the full applicable integrity and provenance checks.

---

# 78. Do Not Treat a Matching Filename as Recovery Success

A discovered URL resolving to a filename that already exists does not prove they are the same asset.

The alias-verification flow exists specifically to test that relationship before adding ownership.

---

# 79. Recovery Troubleshooting: Download Blocked by Hosts File

If the Creator prints that recovery is blocked because Topaz hosts are mapped locally:

1. stop/finish the Repeater test;
2. remove or comment out the listed local host mappings;
3. restore normal upstream name resolution;
4. rerun the Creator recovery;
5. restore local server routing afterward through the generated launcher.

Do not bypass this protection by pointing recovery at the local Repeater.

---

# 80. Recovery Troubleshooting: HTTP Twin Unavailable

If an observed HTTP URL has no usable approved HTTPS twin:

```text
leave unresolved
```

Do not manually downgrade the recovery source merely to close Error.txt.

The correct outcome is visible unresolved state.

---

# 81. Recovery Troubleshooting: Existing Bytes Differ

If a new source candidate differs from an existing trusted destination:

- preserve the trusted existing file;
- preserve the unresolved report;
- investigate the source/route/version relationship.

Do not overwrite the trusted file to force the new URL to work.

---

# 82. Recovery Troubleshooting: Repeats After "Success"

If the same URL reappears after an apparent recovery, check:

- Error.txt transition;
- Discovered Inventory/Assets;
- Server Assets;
- physical file size/SHA-256;
- Repeater regeneration/restart;
- Verifier result.

A repeated request often indicates stale runtime state or an incomplete recovery relationship.

---

# 83. Recovery Troubleshooting: Report Would Not Mark Fixed

If the bytes and manifest state were committed but Error.txt remained unresolved:

1. preserve the existing recovered state;
2. rerun the Creator;
3. allow it to verify/reconcile that state;
4. let the current report transition close the URL;
5. rerun the Verifier.

A second download should not be required merely because the report update failed.

---

# 84. Recovery Troubleshooting: Partial Is Discarded

This can be intentional.

A partial is discarded when the Creator cannot prove that its bytes belong to the current acceptable source/object relationship.

For first-time hashless discovery, only authenticated checkpointed partial state is eligible for cross-run resume.

---

# 85. Recovery Troubleshooting: Curl Required

For first-time hashless authority establishment, the current recovery path requires the transfer behavior needed to capture and bind the initial authenticated response body.

If that required backend capability is unavailable, the Creator leaves the new authority unestablished rather than weakening the trust model.

Known SHA-pinned recovery has different resume evidence because the final authoritative digest is already known.

---

# 86. Recovery Principles

```text
Unknown does not mean trusted.
```

```text
Observed HTTP does not establish first-time authority.
```

```text
Use the exact approved HTTPS twin when recovering an HTTP request.
```

```text
No HTTPS twin means no silent plaintext bootstrap.
```

```text
Existing bytes do not automatically belong to a new source URL.
```

```text
Verify aliases with an isolated comparison candidate.
```

```text
Recovered bytes must have durable provenance.
```

```text
Discovered Inventory and Discovered Assets remain separate.
```

```text
Support recovery can require Server Assets reconciliation.
```

```text
Found is not Fixed.
```

```text
Report closure follows durable recovery state.
```

```text
A report-update failure must not erase already committed trusted recovery state.
```

```text
Reruns must reconcile interrupted multi-file recovery.
```

```text
Verifier remains the final independent confirmation.
```

---

# 87. Responsibility Summary

| Area | Recovery responsibility |
| --- | --- |
| **Repeater** | Observe approved unresolved runtime requests |
| **Error.txt** | Preserve unresolved request evidence |
| **Creator** | Validate request and coordinate recovery |
| **Route ownership** | Reject known paths through invalid owners |
| **Hosts-file check** | Prevent recovery from looping into the local server |
| **HTTPS recovery** | Establish acceptable upstream acquisition |
| **Partial checkpoints** | Preserve only authenticated resumable discovery state |
| **Content validation** | Reject unusable/error response bodies |
| **Discovered Inventory** | Preserve recovered model/package state |
| **Discovered Assets** | Preserve recovered support/static state |
| **Server Assets** | Preserve server-visible support ownership where required |
| **Provenance** | Preserve accepted source relationship(s) |
| **REPORTED-FIXED** | Close an Error.txt URL only after required recovery state succeeds |
| **REPORTED-REJECTED** | Retire a wrong-owner known-route request |
| **Verifier** | Independently confirm final physical/manifest state |

---

# 88. Where to Go Next

The next page documents the trust rules used to decide when repository state is acceptable:

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**

Related pages:

- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Troubleshooting](Troubleshooting)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**

## Next Page

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**
