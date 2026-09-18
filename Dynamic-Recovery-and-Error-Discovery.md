# Dynamic Recovery & Error Discovery

> The **Dynamic Recovery & Error Discovery** subsystem allows the **Topaz Offline Download Server** to learn about approved resources that were not part of the original known inventory, recover them in a controlled way, preserve their provenance, reconcile them into the manifest set, and verify the resulting repository before the resource is treated as fully integrated.

This workflow connects the **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**, **[Offline Download Creator](Offline-Download-Creator)**, **[Downloader](Downloader)**, **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**, and **[SHA-256 Verifier](SHA-256-Verifier)**.

---

# 1. Current Release Baseline

This page documents dynamic recovery behavior for the current project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The recovery system is part of the main project architecture.

It is not a separate ad-hoc script or a manual file-copy procedure.

---

# 2. Why Dynamic Recovery Exists

The original inventory cannot always know every resource that every Topaz application version may request.

A new or previously untested application version may introduce:

- a new model filename;
- a new model revision;
- a new hostname;
- a new URL path;
- a new supporting archive;
- a new configuration resource;
- a new redirect relationship;
- a legacy alias not previously observed.

Without recovery support, the repository would be permanently limited to only the resources known when the Creator was originally built.

Dynamic recovery allows the repository to expand safely over time.

---

# 3. Recovery Is Deliberately Controlled

The project does **not** use this model:

```text
unknown request
      ↓
download whatever URL was requested
      ↓
trust it immediately
      ↓
serve it forever
```

Instead, the intended flow is:

```text
unknown approved request
        ↓
record unresolved state
        ↓
Creator recovery analysis
        ↓
select acceptable source
        ↓
retrieve candidate
        ↓
measure and validate
        ↓
record provenance
        ↓
update Discovered Assets
        ↓
update Server Assets
        ↓
reconcile
        ↓
run Verifier
        ↓
only then treat as complete
```

This is one of the most important integrity boundaries in the project.

---

# 4. Recovery Starts at Runtime

The recovery process usually begins while the Repeater is serving a Topaz application.

Normal request path:

```text
application requests resource
        ↓
Repeater checks known routes/assets
        ↓
resource found?
   ┌────┴────┐
   │         │
  Yes       No
   │         │
   ▼         ▼
 Serve     evaluate discovery scope
```

If the request is unknown but approved for discovery, the Repeater records it for later processing.

---

# 5. Topaz_Offline_Download_Creator_Error.txt

The main unresolved-runtime bridge is:

```text
Topaz_Offline_Download_Creator_Error.txt
```

This file can record approved requests that the Repeater could not satisfy from current known state.

Its purpose is to preserve enough information for the Creator to process the request later.

---

# 6. Error.txt Is a Recovery Queue, Not a Trust Database

An entry in Error.txt means:

```text
this runtime request needs investigation/recovery
```

It does **not** mean:

```text
this resource is automatically trusted
```

Error.txt should therefore be treated as:

```text
unresolved operational evidence
```

rather than:

```text
authoritative inventory
```

The Creator still has to establish the resource properly.

---

# 7. Why Recovery Is Deferred to the Creator

The Repeater is intentionally not responsible for completing the entire recovery operation while the application is running.

Deferring recovery provides several advantages:

- the runtime server stays simpler;
- arbitrary remote responses are not immediately trusted;
- provenance can be recorded cleanly;
- source selection can be evaluated;
- HTTP/HTTPS relationships can be handled safely;
- manifest updates can be coordinated;
- recovery can be retried;
- final state can be independently verified.

Conceptually:

```text
Repeater observes
      ↓
Creator decides/reconciles
      ↓
Downloader acquires if needed
      ↓
Verifier confirms
```

---

# 8. Discovery Scope

Not every unknown request made by a Topaz application belongs in the offline model repository.

Possible unrelated traffic includes:

- telemetry;
- analytics;
- update checks;
- licensing;
- account services;
- cloud APIs;
- unrelated web requests.

The recovery system should only process requests that fall within the project's approved offline-resource scope.

Therefore:

```text
unknown request
      ≠
automatic recovery candidate
```

---

# 9. Approved Unknown Request

A request becomes a meaningful recovery candidate only after it satisfies the project's routing/discovery rules.

Conceptually:

```text
unknown request
      ↓
host/path approved?
   ┌──┴───┐
   │      │
  Yes     No
   │      │
   ▼      ▼
record   reject/ignore
```

This prevents the recovery subsystem from becoming a general-purpose Internet scraper.

---

# 10. Basic Recovery Lifecycle

The full lifecycle is:

```text
1. Application requests unknown approved resource
2. Repeater records Error.txt
3. User stops/reviews test as needed
4. Internet access is restored if required
5. Creator is rerun
6. Creator parses unresolved request
7. Candidate source is selected
8. Candidate is downloaded/recovered
9. Size is measured
10. SHA-256 is calculated
11. Provenance is recorded
12. Discovered Assets is updated
13. Server Assets is updated
14. Related state is reconciled
15. Error.txt is marked fixed/updated only after success
16. Downloader is run if needed
17. Verifier is run
18. Repeater is restarted
19. Application request is retested
```

---

# 11. Recovery Source Selection

A recovery operation needs to answer:

```text
Where should the bytes come from?
```

Possible evidence can include:

- original application request;
- known HTTPS twin;
- redirect target;
- previous known source;
- historical source relationship;
- current approved host/path.

Source selection is part of the trust model.

---

# 12. Original Request vs. Recovery Source

The URL observed from the application is not always the same URL that should be used to retrieve the file.

Example:

```text
Application requested:
http://legacy-host/path/model.zip
```

but recovery may use:

```text
https://legacy-host/path/model.zip
```

The system should preserve both concepts:

```text
application-facing request identity
```

and:

```text
actual trusted retrieval source
```

---

# 13. HTTP-to-HTTPS Twin Recovery

Some legacy Topaz requests use HTTP even when an equivalent HTTPS resource is available.

The project can preserve compatibility while preferring HTTPS for recovery.

Conceptually:

```text
Observed HTTP request
        ↓
Known HTTPS twin?
        ↓
Yes
        ↓
Recover from HTTPS
        ↓
Preserve HTTP alias
        ↓
Serve locally through expected request identity
```

This avoids an unnecessary transport downgrade.

---

# 14. HTTP Alias Does Not Mean HTTP Trust Authority

A manifest may preserve:

```text
HTTP alias
```

because an application expects it.

That does not imply:

```text
HTTP was the trusted recovery source
```

The two roles should remain distinct.

---

# 15. Redirect-Aware Recovery

A candidate source may redirect.

The recovery system must determine whether the redirect is acceptable.

A redirect can change:

- hostname;
- path;
- protocol.

Safe recovery must preserve the project's approved trust policy across those transitions.

---

# 16. HTTPS Downgrade Avoidance

Unsafe conceptual path:

```text
HTTPS candidate
      ↓
redirect
      ↓
HTTP destination
      ↓
accept automatically
```

The recovery process should not silently weaken transport security through an unapproved HTTPS-to-HTTP downgrade.

---

# 17. Candidate Download

Once an acceptable source is established, the recovery system retrieves a candidate file.

The candidate is not yet trusted merely because the transfer succeeds.

Conceptually:

```text
source selected
      ↓
candidate downloaded
      ↓
candidate validation
      ↓
only then record trusted recovered state
```

---

# 18. Download Success Is Not Recovery Success

A candidate may download successfully but still fail because:

- byte count is wrong;
- SHA-256 conflicts with known information;
- content is HTML/error text;
- archive is invalid;
- source/provenance is inconsistent;
- manifest write fails;
- reconciliation fails.

Therefore:

```text
HTTP success
      ≠
recovery complete
```

---

# 19. Candidate Size

The recovery process records the actual file size.

Example:

```text
size = 1843927442 bytes
```

This supports:

- future consistency checks;
- Downloader validation;
- Verifier validation;
- detection of truncated transfers.

---

# 20. Candidate SHA-256

The project calculates the recovered file's SHA-256.

This gives the project a stable fingerprint for the exact recovered bytes.

Conceptually:

```text
recovered file
      ↓
SHA-256
      ↓
recorded discovery integrity
```

---

# 21. Measured Hash vs. Authoritative Hash

A recovered SHA-256 is not necessarily a preexisting authoritative vendor hash.

This distinction matters.

## Authoritative expected hash

Known before retrieval and used to authenticate expected bytes.

## Measured recovery hash

Calculated after recovery and used to identify/preserve the recovered bytes for future verification.

These two trust histories are distinct and should not be conflated.

---

# 22. Recovery Provenance

A recovered asset should preserve meaningful provenance.

Useful provenance can include:

```text
original observed URL
approved recovery source
protocol used
HTTP alias
HTTPS twin
redirect relationship
measured size
measured SHA-256
discovery source
recovery status
```

Provenance makes later auditing and migration safer.

---

# 23. Discovered Assets Commit

Once a candidate has been validated sufficiently for the current recovery policy, a record can be written to:

```text
Discovered Assets
```

This preserves:

```text
what the project learned dynamically
```

The record should describe the recovered asset and its provenance accurately.

---

# 24. Server Assets Commit

A recovered asset that should become available to the Repeater also needs the corresponding server-visible state.

That means updating:

```text
Server Assets
```

where required.

Conceptually:

```text
Discovered Assets
        +
Server Assets
        =
recovered asset integrated into runtime state
```

---

# 25. Recovery Is a Multi-State Commit

Recovery is not one file write.

It can involve:

- physical asset;
- Discovered Assets;
- Server Assets;
- Error.txt status;
- Manifest Index;
- reports.

That means recovery must be treated as a state-consistency operation.

---

# 26. Partial Commit Risk

A failure can occur after one piece of state has been written but before another.

Example:

```text
Discovered Assets write
        ↓
SUCCESS

Server Assets write
        ↓
FAILURE
```

The result is not a complete recovery.

---

# 27. Why Partial Commit Is Dangerous

A later retry can see the already-written discovered record and incorrectly conclude:

```text
this recovery already succeeded
```

If it then marks Error.txt fixed without repairing Server Assets, the repository enters a false-success state.

The current recovery model therefore requires complete reconciliation before completion is accepted.

---

# 28. Reconciliation After Partial State

On rerun, the Creator should examine the complete recovery relationship.

Conceptually:

```text
Discovered record exists
      ↓
Does matching Server Asset exist?
      ↓
Does physical file match?
      ↓
Does provenance agree?
      ↓
repair missing/inconsistent state
```

This makes recovery reruns idempotent rather than fragile.

---

# 29. Idempotent Recovery

A good recovery workflow should be safe to run more than once.

Example:

```text
Run 1:
file recovered
Discovered Assets written
Server Assets write fails

Run 2:
existing valid recovered file detected
Discovered Assets trusted
missing Server Assets repaired
final state reconciled
```

The second run should finish the operation rather than duplicate or corrupt it.

---

# 30. Trusted Discovered Record

An existing discovered record can only be reused safely when the current recovery logic can establish that it still matches the intended asset.

Useful checks include:

- URL/source relationship;
- file size;
- SHA-256;
- local path;
- provenance;
- current schema;
- corresponding Server Assets state.

Existing JSON alone is not enough.

---

# 31. False-Fixed Prevention

Error.txt should not be marked fixed merely because:

```text
a discovered record already exists
```

The actual completion condition should reflect:

```text
physical file valid
+
discovered state valid
+
server state valid
+
required reconciliation complete
```

Only then is the recovery actually fixed.

---

# 32. Reported Found vs. Reported Fixed

The project distinguishes:

```text
Reported Found
```

from:

```text
Reported Fixed
```

These have different meanings.

## Reported Found

The asset or recovery target was located/recognized.

## Reported Fixed

The previously unresolved condition was successfully corrected.

Therefore:

```text
Found
≠
Fixed
```

---

# 33. Why Found/Fixed Semantics Matter

A resource can be found but remain unresolved because:

- server record is missing;
- file integrity failed;
- source provenance conflicts;
- manifest write failed;
- recovery cannot complete.

Accurate reporting prevents partial success from being presented as full repair.

---

# 34. Error.txt Status Update

After full recovery, the corresponding Error.txt item can be updated to reflect that it has been fixed.

Conceptually:

```text
unresolved
      ↓
recovery succeeds
      ↓
all related state reconciled
      ↓
mark fixed
```

The status transition should happen **after** the complete operation, not before.

---

# 35. Error.txt Retention

Do not delete Error.txt just because the file it mentions now exists.

The error record can still be valuable until:

- recovery state is reconciled;
- manifests are updated;
- Verifier passes;
- application retest succeeds.

---

# 36. Recovery Failure Should Remain Visible

If recovery cannot complete:

```text
Error.txt should remain unresolved
```

This is preferable to hiding the issue.

An unresolved record is useful diagnostic state.

---

# 37. Unknown Asset Reports

The project can also generate structured reports related to:

- unknown assets;
- recovered assets;
- repair state;
- SHA-256 repair data.

These reports supplement the manifests and Error.txt.

They are useful for:

- auditing;
- troubleshooting;
- handoff to the Creator;
- release testing.

---

# 38. Reports Are Not Trust Authorities

A report can say:

```text
candidate found
```

but the final trust state still belongs to:

```text
physical file
+
manifests
+
Verifier
```

Reports describe workflow state; they do not replace the integrity model.

---

# 39. Downloader Role After Recovery

Some recovery operations can retrieve the asset directly during Creator processing.

Other cases may result in current manifest state that the Downloader must then satisfy.

The safe general workflow is:

```text
Creator recovery/reconciliation
      ↓
run Downloader if required
      ↓
run Verifier
```

The current release determines which physical acquisition step applies to a given recovery.

---

# 40. Verifier Role After Recovery

The Verifier is the final independent integrity checkpoint.

It confirms:

- recovered physical file exists;
- expected size/hash state agrees;
- Discovered Assets is valid;
- Server Assets is valid;
- cross-manifest consistency is satisfied.

A recovery should not be considered fully trusted until this final check passes.

---

# 41. Repeater Role After Recovery

After recovery and verification:

```text
restart Repeater
      ↓
application retries same request
      ↓
Server Assets match now exists
      ↓
local asset served
```

This closes the discovery loop.

---

# 42. Full Recovery Loop

```text
                      ┌─────────────────────┐
                      │ Topaz Application   │
                      └──────────┬──────────┘
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │      Repeater       │
                      └──────────┬──────────┘
                                 │
                        unknown approved
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │      Error.txt      │
                      └──────────┬──────────┘
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │       Creator       │
                      └──────────┬──────────┘
                                 │
                    recover + record provenance
                                 │
              ┌──────────────────┴──────────────────┐
              ▼                                     ▼
   ┌─────────────────────┐               ┌─────────────────────┐
   │  Discovered Assets  │               │    Server Assets    │
   └──────────┬──────────┘               └──────────┬──────────┘
              │                                     │
              └──────────────────┬──────────────────┘
                                 ▼
                      ┌─────────────────────┐
                      │   Reconciliation    │
                      └──────────┬──────────┘
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │      Verifier       │
                      └──────────┬──────────┘
                                 │
                                 ▼
                               PASS
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │ Restart Repeater    │
                      └──────────┬──────────┘
                                 │
                                 ▼
                      Application request served
```

---

# 43. Partial Downloads During Recovery

Recovery downloads can also create partial files.

A partial file may contain bytes from:

- an interrupted valid source;
- a failed source;
- a pre-redirect response;
- a rejected HTTP source;
- a previous build.

Therefore:

```text
partial exists
      ≠
safe to resume
```

The recovery system must preserve source boundaries.

---

# 44. Mixed-Provenance Partial Hazard

Unsafe example:

```text
partial bytes from HTTP
        +
remaining bytes from HTTPS
        ↓
final file labeled HTTPS
```

Even if the final byte count is correct, the provenance would be misleading.

The safer behavior is to restart or replace when the source boundary changes in an unsafe way.

---

# 45. Redirect-Generated Partial Hazard

A request can write some bytes before later failing a redirect or policy decision.

That means:

```text
rejected request
```

does not guarantee:

```text
empty partial file
```

A later recovery attempt must treat retained bytes carefully.

---

# 46. Authoritative SHA-256 and Recovery

If the newly recovered resource has an authoritative expected SHA-256, recovery should use it.

Conceptually:

```text
candidate downloaded
      ↓
calculate SHA-256
      ↓
compare to authoritative expected hash
      ↓
accept only on match
```

This gives stronger trust than a purely measured recovery hash.

---

# 47. No Authoritative SHA-256

If no authoritative hash exists, recovery can still preserve:

- source provenance;
- actual size;
- calculated SHA-256;
- archive validity where applicable;
- URL relationship;
- future consistency state.

This allows the project to verify later that the same recovered bytes remain unchanged.

---

# 48. ZIP Recovery

If the recovered resource is a ZIP archive:

## With authoritative SHA-256

Use the authoritative hash as the primary byte-identity check.

## Without authoritative SHA-256

Supplemental ZIP validation may be used, such as:

- central-directory validity;
- CRC checks;
- expected content;
- archive readability.

---

# 49. HTML/Error-Page Recovery Rejection

A recovery URL can return:

- HTML;
- error page;
- access-denied response;
- proxy notice.

The recovery system should reject obviously incorrect page content instead of storing it as the expected model/archive.

However:

```text
not HTML
      ≠
automatically correct
```

Binary content still needs appropriate validation.

---

# 50. Recovery and Legacy Hosts

Legacy application versions may use:

```text
veai-models.topazlabs.com
```

or other historical hosts.

The recovery system should preserve legacy request identity where required rather than forcing old applications to use modern URLs.

This is part of long-term compatibility.

---

# 51. Recovery and Newer Hosts

Later application generations may introduce resources on:

```text
models-r2.topazlabs.com
```

or other newer infrastructure.

The dynamic recovery model allows those resources to be incorporated without requiring the original inventory to have predicted every future request.

---

# 52. Recovery and Application Compatibility

A compatibility test may begin with:

```text
version partially works
```

then discover a missing model:

```text
unknown request
```

After recovery:

```text
repository gains asset
      ↓
same application version now works fully
```

This is why application compatibility and repository completeness are separate concepts.

---

# 53. Recovery and Creator Upgrades

A recovered asset should survive a later Creator upgrade if its state remains valid.

Conceptually:

```text
Build A discovers asset
      ↓
asset recovered and verified
      ↓
Build B Creator rerun
      ↓
migration/reconciliation
      ↓
asset remains represented
```

The repository becomes more complete over time.

---

# 54. Recovery Migration

When manifest schemas or recovery metadata evolve, the Creator can migrate previous discovered state.

Migration should preserve:

- logical identity;
- provenance;
- SHA-256;
- size;
- aliases;
- serving relationship.

It should not silently throw away trustworthy recovered history.

---

# 55. Recovery State Validation During Migration

Previous state should not be trusted blindly.

Useful migration checks include:

- physical file still exists;
- SHA-256 still matches;
- source relationship is coherent;
- current schema accepts the record;
- corresponding Server Assets state is correct.

This prevents stale or damaged prior state from being carried forward as trusted.

---

# 56. Recovery Transaction Boundaries

A strong recovery implementation treats these as one logical operation:

```text
physical candidate validation
Discovered Assets update
Server Assets update
Manifest Index refresh
Error.txt resolution state
```

Even if they cannot all be written in one filesystem transaction, the system must detect and repair partial completion.

---

# 57. Failure After File Recovery

Possible state:

```text
file successfully recovered
      ↓
manifest write fails
```

The file may remain on disk.

On retry, the Creator should validate and reuse it where safe rather than necessarily redownloading it.

But it must still finish the manifest/reconciliation work.

---

# 58. Failure After First Manifest Write

Possible state:

```text
file valid
Discovered Assets written
Server Assets not written
```

On retry, the system should:

```text
trust existing recovered record only after validation
      ↓
repair missing Server Assets state
      ↓
reconcile
      ↓
then mark fixed
```

---

# 59. Failure After Server Assets Write

The reverse direction can also require reconciliation.

The current state must be evaluated as a whole.

No single file write should be treated as proof that the entire recovery finished.

---

# 60. Failure While Updating Error.txt

If manifests are complete but Error.txt could not be updated, the next run should not duplicate or corrupt the recovery.

Instead, it should recognize the already-complete trusted state and update only the unresolved reporting state as appropriate.

This is another reason recovery should be idempotent.

---

# 61. Duplicate Recovery Attempts

A repeated recovery request should not create endless duplicate entries.

The system should identify an existing trusted asset relationship and reuse it when appropriate.

Duplicate logical identities with conflicting metadata should instead be treated as a consistency problem.

---

# 62. Same Bytes, New Alias

A newly observed URL can refer to a physical file already present in the repository.

In that case, recovery may only need to add a new logical alias relationship.

Conceptually:

```text
new request identity
      ↓
SHA-256 matches existing physical file
      ↓
record new alias
      ↓
no duplicate physical download needed
```

This preserves storage efficiency.

---

# 63. Same Filename, Different Bytes

Recovery must not assume:

```text
same filename
      =
same asset
```

If a newly observed URL uses the same filename but a different hash or size, it may represent a different asset.

Identity should be based on the complete request/integrity relationship.

---

# 64. Same URL, Changed Bytes

If an upstream URL later serves different bytes:

```text
same URL
+
different SHA-256
```

that requires investigation.

Possible explanations include:

- vendor asset update;
- stale authoritative metadata;
- CDN change;
- wrong source;
- corruption.

The project should not silently replace established trusted content without understanding the change.

---

# 65. Recovery Reports

Recovery-related reporting can include:

- discovered source;
- found asset;
- fixed asset;
- unresolved asset;
- SHA-256 repair information;
- source aliases.

Reports help explain what happened during the Creator run.

---

# 66. Found Repair Report

The Creator can identify the generated report containing detailed SHA-256 repair information.

The exact report filename is defined by the current release and can change as the generated reporting format evolves.

The report can provide additional detail about assets involved in repair or recovery without replacing the trusted manifest state.

---

# 67. Report File to Script Creator

The project can also identify report data intended to be consumed or reviewed by the Creator.

This supports a clear workflow between:

```text
runtime/download reports
```

and:

```text
next Creator regeneration/recovery pass
```

The user does not need to manually convert these reports into manifest entries.

---

# 68. Recovery Console Output

Useful recovery output can include:

```text
request discovered
source candidate selected
HTTPS twin selected
file recovered
size measured
SHA-256 calculated
discovered record updated
server record updated
reconciliation complete
reported fixed
```

The exact wording can evolve.

The important point is that each stage should be distinguishable.

---

# 69. Recovery Logging Should Not Overstate Success

Avoid ambiguous output such as:

```text
success
```

when only one stage succeeded.

Better states distinguish:

```text
source found
file recovered
manifest updated
reconciled
verified
```

This makes troubleshooting much easier.

---

# 70. Recovery and the Two-Manifest Invariant

A central invariant is:

> A recovered asset that is expected to be both discovered and server-visible must have compatible state in both manifest roles.

The Verifier enforces that relationship.

This prevents a recovery from existing only halfway inside the project.

---

# 71. Recovery and Manifest Index

After manifest state changes, the Manifest Index must reflect the current generated manifest set.

A stale index can cause otherwise-correct new manifests to be rejected.

The Creator is responsible for regenerating the expected integrity anchor.

---

# 72. Recovery and Determinism

Once a recovered asset is fully integrated, a later Creator rerun with no relevant changes should not produce random semantic drift.

Stable state helps release auditing and troubleshooting.

---

# 73. Recovery and Backups

After a successful recovery:

```text
run Verifier
      ↓
PASS
      ↓
create backup
```

This captures the newly expanded known-good repository.

Back up:

- physical recovered asset;
- Server Assets;
- Discovered Assets;
- Manifest Index;
- current Creator;
- current generated tools.

---

# 74. Restoring Recovered State from Backup

After restore:

```text
restore repository + manifests
      ↓
run current matching Verifier
```

Do not assume a copied discovered asset is still valid simply because the file restored without error.

---

# 75. Recovery and Legacy Preservation

Dynamic recovery is also useful for long-term preservation.

A legacy application may reveal a resource that is:

- poorly documented;
- requested only by a specific feature;
- no longer used by modern versions.

Capturing and verifying it while still available can improve future offline compatibility.

---

# 76. Recovery Is Not a License Bypass

The recovery subsystem is focused on model and support resources represented by the offline server project.

It is not intended to bypass:

- licensing;
- activation;
- account authentication;
- subscription checks.

Those services are outside the model-repository trust workflow.

---

# 77. User Workflow: First Unknown Request

When you first encounter an unknown approved resource:

1. preserve the Repeater output;
2. preserve `Topaz_Offline_Download_Creator_Error.txt`;
3. stop the application test if needed;
4. restore Internet access if the machine was offline;
5. run the current Creator;
6. review recovery output;
7. run the Downloader if instructed/needed;
8. run the Verifier;
9. restart the Repeater;
10. repeat the application action.

---

# 78. User Workflow: Repeated Unknown Request

If the same request remains unknown after a recovery attempt:

- confirm the Creator processed the correct Error.txt;
- confirm the physical file exists;
- confirm Discovered Assets has the expected record;
- confirm Server Assets has the expected record;
- confirm Manifest Index is current;
- run Verifier;
- confirm the current Repeater was regenerated/restarted.

A repeated request usually means some part of integration remains incomplete or stale.

---

# 79. User Workflow: Recovery Source Gone

If the original source no longer exists:

```text
recovery may be impossible
```

Possible evidence to investigate:

- known alternate host;
- HTTPS twin;
- prior repository backup;
- legacy preserved source;
- existing identical physical asset already in repository.

Do not fabricate a replacement from an untrusted source merely to eliminate the error.

---

# 80. User Workflow: Recovery Hash Conflict

If a recovered file conflicts with an existing trusted hash:

1. preserve both values;
2. do not overwrite trusted metadata blindly;
3. verify the exact source URL;
4. check whether the upstream asset changed;
5. check whether the logical identity is actually different;
6. check aliases;
7. resolve the trust conflict before marking fixed.

---

# 81. User Workflow: Partial Recovery

If the Creator reports that some recovery work succeeded but final reconciliation failed:

- keep Error.txt;
- keep the recovered file;
- preserve manifests;
- rerun the current Creator after correcting the cause;
- allow it to repair the missing state;
- run Verifier afterward.

Do not manually remove the successful side unless required by a controlled developer investigation.

---

# 82. User Workflow: Found but Not Fixed

Interpret:

```text
Found
```

as:

```text
the project located the resource or corresponding state
```

not:

```text
everything is finished
```

If `Fixed` does not increment, review the unresolved stage.

---

# 83. Troubleshooting: Error.txt Not Created

If an unknown request occurs but no error file is produced, check:

- whether the request falls inside approved discovery scope;
- whether the Repeater actually received it;
- whether the path is already known;
- whether file permissions allow report creation;
- whether the current Repeater build is running.

---

# 84. Troubleshooting: Error.txt Cannot Be Written

Check:

- directory permissions;
- read-only filesystem;
- antivirus/endpoint protection;
- file lock;
- wrong working directory.

Preserve the Repeater console output.

---

# 85. Troubleshooting: Creator Ignores Error.txt

Possible causes:

- wrong Error.txt location;
- wrong Creator installation directory;
- already-fixed entry;
- malformed entry;
- request outside supported recovery scope;
- current build expects a different report state.

Confirm that the Creator and Repeater belong to the same release set.

---

# 86. Troubleshooting: Recovery Downloads HTML

Possible causes:

- URL now redirects to a web page;
- access denied;
- source removed;
- CDN behavior changed;
- request needs a different host/path.

Do not accept the downloaded page as the asset.

---

# 87. Troubleshooting: Recovery File Hash Changes Every Attempt

Possible causes:

- dynamic response instead of static asset;
- source is not the actual model file;
- CDN personalization/error response;
- upstream asset changing;
- incomplete transfer.

Do not commit unstable bytes as trusted recovery state without understanding the source.

---

# 88. Troubleshooting: Discovered Assets Updated but Server Assets Did Not

This is an incomplete recovery.

Recommended response:

```text
preserve current state
      ↓
rerun Creator
      ↓
allow reconciliation
      ↓
run Verifier
```

Do not mark the item fixed manually.

---

# 89. Troubleshooting: Server Assets Updated but Discovered Assets Missing

Determine whether the asset is:

```text
original authoritative asset
```

or:

```text
runtime-discovered asset
```

If it was recovered dynamically and current schema requires discovery provenance, rerun Creator reconciliation.

---

# 90. Troubleshooting: Error Marked Fixed but Verifier Fails

Treat the Verifier failure as authoritative evidence that the repository is not fully consistent.

Investigate:

- cross-manifest state;
- physical hash;
- local path;
- stale manifest;
- stale Repeater/generated package.

A `fixed` report label should never override an actual integrity failure.

---

# 91. Troubleshooting: Recovery Keeps Redownloading Same File

Check:

- local file path;
- saved SHA-256;
- measured size;
- provenance record;
- manifest reconciliation;
- partial-file cleanup;
- whether the Creator trusts the existing recovered record.

A valid recovered file should be reusable on later runs.

---

# 92. Troubleshooting: Unsafe Partial Resume

If a recovery candidate repeatedly fails after resume:

- remove/quarantine the partial;
- restart a full clean transfer;
- ensure source/protocol is stable;
- calculate final SHA-256;
- rerun recovery integration.

---

# 93. Troubleshooting: HTTP Source Works but HTTPS Twin Fails

Do not automatically downgrade trust.

Investigate:

- whether the HTTPS twin is still valid;
- certificate/CDN behavior;
- redirect target;
- host/path mismatch;
- whether HTTP is truly the only available source.

Any policy change should be deliberate.

---

# 94. Troubleshooting: HTTPS Twin Works but Alias Missing

If recovery succeeds through HTTPS but the legacy application still requests an unresolved HTTP URL:

- confirm the HTTP alias was recorded;
- confirm Server Assets includes the application-facing identity;
- regenerate/restart the Repeater;
- rerun Verifier.

---

# 95. Troubleshooting: Duplicate Discovered Records

Compare:

- normalized URL;
- hostname;
- local path;
- hash;
- provenance.

Determine whether the records are:

```text
intentional aliases
```

or:

```text
accidental duplicates
```

The Creator should reconcile rather than endlessly append duplicates.

---

# 96. Troubleshooting: Same File Recovered Under Multiple URLs

This can be valid.

If:

```text
SHA-256 is identical
```

and project metadata establishes they are aliases, the repository can reuse one physical file.

Do not force duplicate storage unnecessarily.

---

# 97. Troubleshooting: New URL Uses Same Filename but Different Hash

Treat it as a potentially distinct logical asset.

Do not alias solely by filename.

---

# 98. Troubleshooting: Recovery After Creator Upgrade

If a previously recovered asset disappears after an upgrade:

- preserve old manifests;
- compare current migration output;
- confirm old recovered record remained valid;
- rerun Creator;
- run Verifier.

A stable upgrade should preserve valid discovery state.

---

# 99. Recovery Integrity Principles

The subsystem follows several core principles.

## Principle 1

```text
Observed does not mean trusted.
```

## Principle 2

```text
Downloaded does not mean recovered.
```

## Principle 3

```text
Recovered file does not mean reconciled state.
```

## Principle 4

```text
Found does not mean fixed.
```

## Principle 5

```text
Existing discovered record does not prove complete recovery.
```

## Principle 6

```text
HTTP alias does not require HTTP recovery authority.
```

## Principle 7

```text
Partial bytes must preserve safe provenance.
```

## Principle 8

```text
Recovery is complete only when related manifests and physical state agree.
```

## Principle 9

```text
Verifier is the final independent checkpoint.
```

---

# 100. Recovery Trust Boundaries

Recovery crosses multiple trust boundaries.

## Request boundary

```text
application asked for it
      ≠
approved resource
```

## Source boundary

```text
URL exists
      ≠
acceptable source
```

## Transfer boundary

```text
download completed
      ≠
correct bytes
```

## Manifest boundary

```text
one manifest updated
      ≠
complete state
```

## Reporting boundary

```text
report says found
      ≠
verified fixed
```

Each boundary must be crossed deliberately.

---

# 101. Recovery State Machine

A simplified recovery state machine:

```text
                 ┌─────────────────────┐
                 │ Unknown Request     │
                 └──────────┬──────────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │ Approved Discovery? │
                 └──────────┬──────────┘
                        Yes │ No
                            │
                ┌───────────┘ └─────────┐
                ▼                       ▼
         ┌──────────────┐            IGNORE/
         │   Error.txt  │            REJECT
         └──────┬───────┘
                │
                ▼
         ┌──────────────┐
         │Select Source │
         └──────┬───────┘
                │
                ▼
         ┌──────────────┐
         │Recover File  │
         └──────┬───────┘
                │
                ▼
         ┌──────────────┐
         │Validate/Hash │
         └──────┬───────┘
                │
                ▼
      ┌────────────────────┐
      │Discovered Assets   │
      └─────────┬──────────┘
                │
                ▼
      ┌────────────────────┐
      │Server Assets       │
      └─────────┬──────────┘
                │
                ▼
      ┌────────────────────┐
      │Reconcile           │
      └─────────┬──────────┘
                │
                ▼
      ┌────────────────────┐
      │Update Error Status │
      └─────────┬──────────┘
                │
                ▼
      ┌────────────────────┐
      │Verifier            │
      └─────────┬──────────┘
                │
                ▼
               PASS
```

---

# 102. Recovery Failure State Machine

If any stage fails:

```text
failure
   ↓
preserve unresolved state
   ↓
do not over-report success
   ↓
rerun when cause is corrected
```

The system should be able to recover from interrupted recovery itself.

---

# 103. Recovery Checklist

For each recovered resource:

- [ ] Request is within approved discovery scope.
- [ ] Error.txt entry is preserved.
- [ ] Candidate source is established.
- [ ] HTTPS twin is preferred where appropriate.
- [ ] Redirect policy is satisfied.
- [ ] Unsafe partial state is not reused.
- [ ] Physical file is recovered.
- [ ] Size is measured.
- [ ] SHA-256 is calculated.
- [ ] Authoritative hash is checked if available.
- [ ] Provenance is recorded.
- [ ] Discovered Assets is updated.
- [ ] Server Assets is updated where required.
- [ ] Manifest Index is current.
- [ ] Cross-manifest reconciliation succeeds.
- [ ] Error.txt is marked fixed only after completion.
- [ ] Downloader is run if required.
- [ ] Verifier passes.
- [ ] Repeater is restarted.
- [ ] Application retest succeeds.

---

# 104. Recovery Regression Checklist

For release validation:

- [ ] Unknown approved request generates correct recovery record.
- [ ] Unapproved request does not enter recovery.
- [ ] HTTPS twin recovery works.
- [ ] HTTP alias is preserved.
- [ ] HTTPS-to-HTTP downgrade is rejected when not allowed.
- [ ] HTML/error content is rejected.
- [ ] Partial files do not cross unsafe source boundaries.
- [ ] Recovery SHA-256 is calculated correctly.
- [ ] Discovered Assets write succeeds.
- [ ] Server Assets write succeeds.
- [ ] Simulated first-write-only failure is recoverable.
- [ ] Retry repairs one-sided manifest state.
- [ ] Error.txt is not falsely marked fixed.
- [ ] Duplicate rerun remains idempotent.
- [ ] Verifier accepts completed recovery.
- [ ] Verifier rejects incomplete recovery.
- [ ] Creator regeneration preserves valid recovered state.
- [ ] Current Repeater serves the recovered asset after restart.

---

# 105. User-Facing Recovery Summary

For normal users, the recovery process can be remembered as:

```text
Unknown request
      ↓
Error.txt
      ↓
Run Creator
      ↓
Run Downloader if needed
      ↓
Run Verifier
      ↓
Restart Repeater
      ↓
Retest application
```

Do not manually copy unknown files into place unless you are performing controlled developer work.

---

# 106. Recovery Responsibility Summary

| Area | Responsibility |
| --- | --- |
| **Repeater** | Observe approved unknown runtime requests |
| **Error.txt** | Preserve unresolved recovery work |
| **Creator** | Analyze, recover, record, migrate, and reconcile |
| **Recovery source logic** | Choose acceptable retrieval source |
| **HTTPS twin logic** | Prefer secure equivalent where appropriate |
| **Physical recovery** | Retrieve candidate bytes safely |
| **Integrity** | Measure size and calculate/check SHA-256 |
| **Provenance** | Preserve origin and retrieval relationships |
| **Discovered Assets** | Record trusted learned state |
| **Server Assets** | Make reconciled asset available to runtime serving |
| **Manifest Index** | Anchor current generated manifest state |
| **Downloader** | Acquire/repair repository content when required |
| **Verifier** | Independently confirm final consistency |
| **Repeater restart** | Load and serve the new recovered state |

---

# 107. Where to Go Next

The next page defines the project's overall integrity hierarchy and explains what evidence is required before a file, manifest, recovered asset, or repository state is considered trusted:

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**

Related pages:

- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Troubleshooting](Troubleshooting)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**

## Next Page

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**