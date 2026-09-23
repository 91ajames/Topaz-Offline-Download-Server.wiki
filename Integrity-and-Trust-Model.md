# Integrity & Trust Model

> The **Integrity & Trust Model** defines the evidence required before the **Topaz Offline Download Server** accepts a file, manifest, recovered resource, route, certificate state, or repository state as valid.

This page connects the Creator, Downloader, SHA-256 Verifier, manifest system, dynamic recovery, local HTTPS layer, and Server Repeater.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The trust rules below describe the current public architecture.

---

# 2. Core Rule

The central rule is:

> **Presence is not proof.**

A file is not accepted merely because:

- it exists;
- it has the expected filename;
- its byte count looks correct;
- an HTTP request returned success;
- HTTPS completed successfully;
- an application used it;
- it appears in JSON;
- it was found during recovery.

Conceptually:

```text
exists
  ↓
expected
  ↓
validated
  ↓
trusted
```

Each transition requires stronger evidence.

---

# 3. Trust Is Layered

The current trust chain is better understood as several cooperating layers:

```text
logical identity
      ↓
inventory / manifest identity
      ↓
source / retrieval policy
      ↓
filesystem object safety
      ↓
physical byte integrity
      ↓
cross-manifest consistency
      ↓
route ownership
      ↓
independent verification
      ↓
trusted repository state
```

No single layer replaces all the others.

---

# 4. Strong Evidence for a Known Asset

A strongly validated known asset can combine:

```text
expected logical identity
+
expected Mirror-relative path
+
expected size
+
authoritative SHA-256
+
trusted frozen manifest relationship
+
safe filesystem object
+
independent Verifier PASS
```

The exact applicable checks depend on the asset class.

---

# 5. Strong Evidence for a Recovered Asset

A strongly validated recovered asset can combine:

```text
approved observed request
+
acceptable upstream source relationship
+
authenticated HTTPS acquisition
+
measured size
+
measured SHA-256
+
recorded provenance
+
correct discovered classification
+
reconciled Server Assets where required
+
independent Verifier PASS
```

A newly measured digest is useful integrity state, but it is not the same type of evidence as a digest known before acquisition.

---

# 6. Weak Evidence by Itself

The following can be useful diagnostically but are not sufficient trust anchors alone:

```text
filename
HTTP 200
file exists
same byte count
same extension
application accepted file
successful curl/wget exit
```

---

# 7. Authoritative vs. Measured Evidence

The project distinguishes:

## Authoritative evidence

Known before the current acquisition, such as:

```text
expected SHA-256
expected size
frozen manifest record
known route owner
known physical mapping
```

## Measured evidence

Established during a controlled recovery/acquisition process, such as:

```text
measured SHA-256
measured size
observed request URL
retrieval URL
recovered provenance
```

Measured evidence can become a durable future consistency baseline.

It does not retroactively become a preexisting authoritative reference.

---

# 8. What SHA-256 Proves

Where an authoritative SHA-256 exists:

```text
expected SHA-256
        ↓
hash current bytes
        ↓
compare
        ↓
match / mismatch
```

A match means:

> the current bytes match the byte sequence represented by the reference digest.

It does **not** independently prove:

- publisher authorship;
- who originally created the file;
- that a URL is trustworthy;
- that a route should be served.

SHA-256 is byte-identity/integrity evidence.

---

# 9. Size Is Supporting Evidence

Expected size is useful for detecting:

- truncation;
- incomplete transfers;
- oversized responses;
- obviously wrong objects.

But:

```text
same size
   ≠
same bytes
```

Where authoritative SHA-256 exists, the digest is the stronger content-identity check.

---

# 10. Filename Is Not Identity

The project does not flatten identity to a basename.

Useful identity can include:

```text
hostname
URL path
logical URL
application/version group
Mirror-relative path
expected size
expected SHA-256
manifest ownership
provenance
```

Therefore:

```text
same filename
      ≠
same asset
```

---

# 11. Logical Identity vs. Physical Identity

Multiple logical routes can intentionally share one physical object.

For example:

```text
logical URL A ─┐
                ├──► one physical file
logical URL B ─┘
```

That is valid only when the relationship is represented by trusted project state.

Physical deduplication does not erase logical route identity.

---

# 12. Logical Count Can Exceed Physical Count

Because aliases and multiple logical references can map to one physical destination:

```text
logical inventory entries
        >
unique physical files
```

can be completely valid.

A logical count should not be treated as a raw disk-file count.

---

# 13. Network Success Is Not Integrity Success

A successful transfer proves only that the transfer mechanism completed according to its own rules.

A remote endpoint can still return:

- an HTML error page;
- access-denied content;
- stale binary data;
- a different version;
- unrelated bytes;
- truncated content.

Therefore:

```text
transfer succeeded
       ≠
asset validated
```

---

# 14. HTTPS Is Transport Protection

HTTPS protects the upstream transport relationship.

It does not replace content validation.

```text
HTTPS succeeded
      ≠
expected bytes confirmed
```

Transport trust and object identity remain separate.

---

# 15. Request Route vs. Retrieval Source

The application-facing URL and the URL used to acquire the physical bytes do not always have to be identical.

The project can preserve:

```text
application-facing identity
```

separately from:

```text
approved retrieval source
```

That relationship must be explicit rather than inferred later from filename or path alone.

---

# 16. Redirects Are Trust Decisions

A redirect can change:

- hostname;
- path;
- protocol;
- capability relationship.

The final destination must remain compatible with the current acquisition policy.

A redirect is not automatically trusted merely because a transfer utility can follow it.

---

# 17. Transfer-Tool Configuration Isolated

Integrity-sensitive acquisition must not silently inherit unrelated user transfer configuration.

Current generated behavior isolates tools with controls including:

```text
curl -q
```

and:

```text
wget --no-config --no-netrc
```

This prevents local config/proxy/credential state from unexpectedly changing acquisition semantics.

---

# 18. Project Directory Trust Boundary

The current layout separates the Creator source from the generated runtime tree:

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator-7.0.3(262).py
└── TopazServer/
```

The managed runtime trust boundary is beneath:

```text
<ProjectRoot>/TopazServer/
```

See **[Directory Structure](Directory-Structure)**.

---

# 19. Mirror Is Managed State

Physical model/support bytes live beneath:

```text
TopazServer/Mirror/
```

A resource path must remain confined to the managed Mirror hierarchy.

Path traversal or link-mediated escape is rejected.

---

# 20. Pathname Is Not Stable Object Identity

A pathname can refer to one filesystem object during validation and a different object during mutation.

Therefore:

```text
path validated earlier
        ≠
same object later
```

Filesystem object identity is part of the trust model.

---

# 21. Link-Like Objects

Managed paths can reject:

- symbolic links;
- Windows junctions;
- reparse points;
- unsafe linked parent components;
- non-regular destinations.

The project does not intentionally follow those objects as though they were ordinary repository directories/files.

---

# 22. Hard Links

A regular-looking filename can still share one underlying inode/object through hard links.

For state that requires exclusive ownership—especially active partial transfers—the project can reject link counts greater than one.

```text
unique pathname
      ≠
exclusive file object
```

---

# 23. Descriptor-Bound Writes

For integrity-sensitive transfer state, the safer pattern is:

```text
validate/open managed object
        ↓
hold descriptor/handle identity
        ↓
transfer child writes through stdout
        ↓
held descriptor receives bytes
```

rather than asking the transfer utility to reopen a mutable managed pathname itself.

---

# 24. `O_NOFOLLOW`

Where available, the project uses:

```text
O_NOFOLLOW
```

as one protection against symlink substitution.

It is one control among several.

It does not replace parent-directory checks, link-count checks, object-identity checks, or post-install validation.

---

# 25. Fresh Partial Creation

A fresh `.part` file is created as a new managed object.

The current design avoids silently reusing a preexisting object for a fresh transfer.

Where supported, creation uses exclusive/no-follow semantics.

---

# 26. Resume Is a Different Trust State

Resume intentionally works with an existing partial.

Therefore it requires stronger reasoning than fresh creation.

The important question is:

```text
Do these existing partial bytes belong to the same accepted object/source relationship?
```

not merely:

```text
Does a .part file exist?
```

---

# 27. SHA-Pinned Resume

When an authoritative final SHA-256 is known, the final digest provides a strong end-state check for resumed bytes.

The partial still has to pass filesystem-safety and final-integrity requirements before promotion.

---

# 28. First-Time Hashless Resume

Current first-time hashless recovery is **not** governed by a blanket “always restart” rule.

A retained partial may be resumed across runs only when it is bound to a policy-validated authenticated HTTPS recovery checkpoint.

That checkpoint can bind information such as:

- accepted source URL;
- partial size;
- partial SHA-256;
- total expected object size where known;
- remote continuation identity.

If the continuation cannot prove the same remote object/range:

```text
checkpoint invalidated
      ↓
restart from byte zero
```

---

# 29. Legacy / Unbound Hashless Partial

A hashless partial that lacks the current authenticated recovery checkpoint is not trusted as resumable state.

It can be discarded and reacquired.

This prevents bytes from an older or ambiguous source context being mixed into a newly trusted recovered object.

---

# 30. Full-Size Partial Still Requires Validation

A `.part` file reaching the expected byte count is still candidate state.

Before promotion:

- applicable size rules must pass;
- authoritative SHA-256 must match where available;
- supplemental content checks must pass where required;
- object identity/path safety must remain valid.

---

# 31. Write-Time Transfer Limits

Acquisition is bounded while bytes are being written.

The project does not allow an unexpected response to grow indefinitely and only reject it afterward.

If a transfer exceeds its active acquisition budget:

```text
transfer stopped
      ↓
unsafe partial/candidate removed
```

---

# 32. Candidate Before Destination

The preferred replacement model is:

```text
preserve existing destination
        ↓
acquire isolated candidate
        ↓
validate candidate
        ↓
managed promotion
        ↓
post-install validation
```

This protects known existing state while a replacement is still untrusted.

---

# 33. Promotion Does Not End Validation

A pre-promotion check alone is not sufficient.

The installed destination is checked again after managed replacement so that a substitution immediately around promotion does not become false success.

---

# 34. Cleanup Is Also a Trust Operation

Deletion can be dangerous if the path changed after the program decided what object should be removed.

Conceptually:

```text
decide to delete object A
        ↓
path replaced with object B
        ↓
must not blindly delete B
```

Identity-aware cleanup prefers refusing the operation over deleting an unrelated replacement.

---

# 35. Atomic Replacement Has a Scope

Atomic replacement protects one replacement operation.

It does **not** make the complete project state one multi-file transaction.

This distinction matters for:

- manifests;
- Error.txt;
- discovered state;
- Server Assets;
- recovery provenance.

---

# 36. Frozen Manifest Trust

Frozen snapshot manifests represent the preserved build inventory.

The generated Verifier pins:

- the Manifest Index;
- each frozen index-listed snapshot;
- aggregate frozen consistency.

A frozen manifest is not trusted merely because it is parseable JSON.

---

# 37. Manifest Index Role

The Manifest Index:

```text
anchors the frozen snapshot set
```

It describes/validates relationships such as:

- expected snapshots;
- snapshot identity;
- payload checksums;
- aggregate counts;
- physical/logical frozen relationships.

It is **not** the trust anchor for mutable dynamic discovery documents.

---

# 38. Same Bytes Validated Must Be the Bytes Parsed

A critical manifest rule is:

```text
bytes authenticated
      =
bytes parsed
```

Unsafe behavior would be:

```text
validate manifest A
        ↓
path replaced
        ↓
parse manifest B
        ↓
accept B under A's validation
```

The trust model rejects that check/use split.

---

# 39. Dynamic Manifests Are Mutable by Design

The dynamic side includes:

```text
Discovered Inventory
Discovered Assets
Server Assets
```

These can legitimately change after controlled recovery/reconciliation.

They are therefore not immutable frozen snapshots.

---

# 40. Dynamic Manifest Trust

Mutable does not mean unprotected.

Dynamic state is validated through controls such as:

- expected schema/version;
- canonical record normalization;
- count fields;
- canonical payload SHA-256;
- path policy;
- provenance policy;
- ownership/classification rules;
- cross-manifest consistency.

A parseable JSON edit can still be untrusted.

---

# 41. Discovered Inventory

`Discovered Inventory` preserves recovered model/package-like state not already owned by stronger frozen/base inventory.

It remains separate from support/static asset state.

---

# 42. Discovered Assets

`Discovered Assets` preserves recovered support/static state.

It is intentionally not collapsed into Discovered Inventory.

Model/package accounting and support-serving state have different roles.

---

# 43. Discovery Partition Rule

A physical path must not simultaneously be owned as both:

```text
Discovered Inventory
```

and:

```text
Discovered Assets
```

Classification must remain stable and compatible with provenance/source relationships.

---

# 44. Stronger Ownership Wins

When a path later becomes owned by stronger current project state—such as frozen/base inventory—the stale weaker dynamic ownership should not override it.

The project reconciles toward the stronger current owner.

---

# 45. Server Assets

`Server Assets` describes explicit server-visible support/resource relationships.

Its role is different from physical file storage.

Therefore:

```text
file exists under Mirror
      ≠
server route owns file
```

---

# 46. Cross-Manifest Consistency

For recovered support/static state that requires both sides:

```text
physical file
+
Discovered Assets
+
Server Assets
```

must describe one compatible state.

One-sided durable state can exist after interruption, but it is not automatically complete recovery.

---

# 47. Installation Selection Is Not a Trust Bypass

The active install-selection file defines optional frozen groups that must physically exist for the current installation.

The trust order remains:

```text
authenticate complete frozen build inventory
        ↓
validate selection
        ↓
derive active physical requirements
```

Unselected frozen metadata does not become acceptable if it is malformed or unauthenticated.

---

# 48. Mandatory Selection State

Current selection semantics keep:

```text
Raw Models
```

mandatory.

Dynamic project state also remains mandatory for:

```text
Error.txt recovery
Discovered Inventory
Discovered Assets
```

These are not ordinary optional application groups.

---

# 49. Missing Selection Compatibility

If the selection file is absent, generated runtime tools can fall back to the historical full-install profile for backward compatibility.

That fallback prevents an older repository from silently reducing its active requirements.

---

# 50. Error.txt Is Operational Evidence

The recovery report is:

```text
TopazServer/
Topaz_Offline_Download_Creator_Error.txt
```

It records unresolved observations.

It does **not** establish:

- source trust;
- file trust;
- manifest trust;
- route trust;
- provenance.

It is input to the controlled recovery process.

---

# 51. Recovery Authorization Is Narrower Than Recognition

The project can recognize that an unresolved request belongs to a known Topaz hostname without authorizing arbitrary automatic recovery.

Automatic recovery applies additional checks to:

- scheme;
- hostname;
- port;
- path;
- credentials;
- query/fragment state;
- resource class;
- suffix;
- route ownership.

Recognition alone is not permission.

---

# 52. Hosts-File Feedback Guard

Before upstream download/recovery, the project checks whether the relevant hostname is currently redirected to the local Repeater.

If so, acquisition is blocked.

This prevents:

```text
upstream acquisition
      ↓
hosts override
      ↓
local Repeater
      ↓
false recovery/download
```

Local serving must be temporarily disengaged for genuine upstream acquisition.

---

# 53. HTTP Observation vs. HTTPS Acquisition

A first-time application request can be observed as HTTP.

That does not make plaintext HTTP the authority for newly trusted bytes.

Current recovery can preserve the observed HTTP-facing identity while acquiring the same host/path through an approved HTTPS twin.

Conceptually:

```text
observed HTTP route
      ↓
preserve application identity
      ↓
construct approved HTTPS twin
      ↓
acquire trusted candidate
```

---

# 54. No Plaintext Bootstrap When HTTPS Twin Fails

If the acceptable HTTPS relationship for a first-time HTTP discovery is unavailable:

```text
leave request unresolved
```

The project does not establish new hashless trusted bytes solely from arbitrary plaintext HTTP.

---

# 55. Existing Trusted Destination and New Alias

A new source URL is not automatically attached to an existing recovered destination merely because the local file already exists.

The Creator can download an isolated candidate and compare:

```text
new source bytes
      vs.
existing trusted destination
```

Only an exact match permits the new provenance/alias relationship.

If the bytes differ, the existing trusted file is preserved and the request remains unresolved.

---

# 56. Recovery Trust Chain

A normal recovered resource follows a sequence like:

```text
approved request
      ↓
acceptable source relationship
      ↓
safe candidate acquisition
      ↓
content/integrity validation
      ↓
managed promotion
      ↓
post-install validation
      ↓
provenance commit
      ↓
Discovered Inventory / Assets commit
      ↓
Server Assets reconciliation where required
      ↓
Error.txt closure
      ↓
Verifier PASS
```

Skipping a required layer weakens the claim.

---

# 57. Found Is Not Fixed

One of the central project rules is:

```text
Found
≠
Fixed
```

`Found` can describe a source, candidate, existing file, or matching bytes.

`Fixed` requires the previously unresolved condition to be corrected across the required persistent state.

---

# 58. Report Closure Comes Last

The durable ordering matters.

Conceptually:

```text
physical recovery
      ↓
persistent discovered/provenance state
      ↓
Server Assets reconciliation where needed
      ↓
REPORTED-FIXED
```

A report line must not become Fixed before the state needed to make that claim is durable.

---

# 59. Report Update Failure After Durable Commit

If the recovered bytes and persistent manifest/provenance state are already durable but Error.txt cannot be updated:

```text
keep durable trusted state
      ↓
leave report unresolved
      ↓
reconcile on next Creator run
```

The project should not destroy correct recovery state merely because final report closure failed.

---

# 60. Recovery Is Not One Global Transaction

A recovery may involve separate writes to:

```text
physical file
Discovered Inventory or Discovered Assets
Server Assets
Error.txt
supporting provenance/checkpoint state
```

A crash can interrupt between those steps.

The next Creator run must reconcile compatible one-sided durable state rather than assuming all prior work either succeeded or vanished.

---

# 61. Cancellation During Final Recovery Commit

Once completed bytes and provenance are entering the final durable commit, cancellation can be deferred long enough to leave state coherent.

After the durable commit finishes, the pending interruption can still be raised.

This avoids producing an avoidable half-committed trusted record simply because Ctrl+C arrived during the final narrow commit window.

---

# 62. ZIP Integrity

ZIP validation is supplemental.

Where authoritative SHA-256 exists:

```text
SHA-256 match
      ↓
expected archive bytes confirmed
```

A redundant deep ZIP scan is not required just to prove the same byte identity again.

Without authoritative SHA-256, useful supplemental checks can include:

- archive readability;
- central-directory validity;
- CRC/member validation;
- safe/expected archive structure.

These checks do not independently establish publisher authorship.

---

# 63. Independent Verifier Role

The Downloader changes repository state.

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

This is operational independence within one generated project, not a separate software supply chain.

---

# 64. Verifier Trust Order

The current Verifier conceptually:

```text
authenticate Manifest Index
      ↓
authenticate complete frozen snapshots
      ↓
validate aggregate frozen state
      ↓
load/validate install selection
      ↓
derive selected physical requirements
      ↓
validate dynamic manifests
      ↓
validate Server Assets
      ↓
check cross-manifest relationships
      ↓
scan selected physical state
```

`--validate-only` stops before the normal Mirror-file scan.

---

# 65. What Verifier PASS Means

A full clean Verifier result means:

> the current known selected physical repository and relevant manifest state satisfy the integrity/consistency rules implemented by the current generated release.

It does **not** mean:

- every future application request is already known;
- every Topaz version is covered;
- every feature has been exercised;
- licensing/account/cloud services are available offline.

---

# 66. Route Trust Is Explicit

The Repeater serves explicit known routes.

It is not a generic filesystem server.

Route ownership includes:

```text
hostname
+
path
+
protocol policy
+
asset mapping
```

Therefore:

```text
physical file exists
      ≠
file may be served on any route
```

---

# 67. Ordinary Known Model Routes

Every exact ordinary known model route is generated with the same host/path owner on local HTTP and HTTPS.

Conceptually:

```text
known model host/path
        ↙       ↘
     HTTP       HTTPS
```

This is local compatibility behavior.

It does not weaken upstream acquisition policy.

---

# 68. Special HTTPS-Only Routes

Specific deterministic probe/support routes remain exact HTTPS-only routes.

For those routes:

```text
wrong host
HTTP downgrade
alternate-case path
```

are rejected rather than treated as equivalent.

---

# 69. Scheme-Neutral Captured Application Routes

Some captured API/application routes are host-owned without being locked to only one local scheme.

That policy is defined by the route table.

It should not be generalized into permission for unrestricted filesystem serving.

---

# 70. SNI Is Connection-Local

For local HTTPS:

```text
TLS connection
↔
SNI hostname
```

must remain connection-specific.

A concurrent HTTP socket—even from the same client source port—must not inherit TLS route authority from another connection.

Connection state is cleaned up when the socket closes.

---

# 71. Certificate Trust Is a Separate Layer

Local certificate trust answers:

```text
Should this machine trust the local HTTPS endpoint?
```

It does **not** answer:

```text
Are these model bytes correct?
```

Therefore:

```text
certificate trusted
      ≠
repository verified
```

---

# 72. Two-Tier Certificate Architecture

Current local HTTPS uses:

```text
Topaz Offline Root CA
        ↓ signs
short-lived server leaf
```

These roles are intentionally separate.

The trust store receives the public Root CA.

The rotating server leaf is **not** installed as a trusted root.

---

# 73. Root CA Policy

Current Root CA policy:

```text
maximum lifetime: 4 hours
renewal window:   31 minutes
```

The Root CA private key remains server-side beneath:

```text
TopazServer/CA/
```

Only the public Root CA is packaged for client trust.

---

# 74. Server Leaf Policy

Current server certificate policy:

```text
maximum lifetime: 30 minutes
renewal window:    5 minutes
```

The leaf is stored under:

```text
TopazServer/Certs/
```

Normal leaf rotation does not require reinstalling the Root CA while the same Root CA remains valid.

---

# 75. Root CA Rollover

When the Root CA itself changes, clients that need local HTTPS must trust the refreshed public Root CA.

Therefore:

```text
leaf rotation
      ≠
Root CA rollover
```

Only Root CA rollover changes the trust anchor.

---

# 76. Root CA History and Removal Trust

The project preserves authenticated public Root CA history so cleanup helpers can later remove historical managed trust anchors safely.

Cleanup does not rely only on a human-readable certificate name.

Where applicable:

```text
SHA-1
=
locate/address expected certificate
```

while:

```text
SHA-256
=
verify expected certificate bytes
```

This SHA-1 usage is certificate-store identification, not model-file integrity.

---

# 77. Certificate Identity Does Not Authorize Assets

A valid local certificate establishes TLS endpoint identity under the project's local CA.

It does not automatically authorize a Mirror file or route.

Certificate state, route ownership, manifest state, and physical byte integrity remain separate trust domains.

---

# 78. Least Privilege

Normal:

- Creator operation;
- Downloader acquisition;
- Verifier scanning;
- Repeater serving;

should run as the normal user.

Elevation is reserved for narrow system integration such as:

- trust-store mutation;
- hosts-file/network setup.

The Unix launcher should not be started wholesale as root.

---

# 79. Mixed Generated Releases Are Untrusted State

Avoid assembling:

```text
current Creator
+
older Downloader
+
different Verifier
+
stale Repeater
+
unmatched launchers/manifests
```

The generated components share assumptions about:

- schemas;
- paths;
- selection;
- repair state;
- recovery behavior;
- route ownership;
- certificate setup.

Regenerate the matched package rather than manually mixing generated revisions.

---

# 80. Availability Does Not Override Integrity

If an expected authoritative resource disappears upstream, the correct state can be:

```text
missing
```

or:

```text
unresolved
```

It should not silently become:

```text
accept some different available file
```

Preservation requires retaining that distinction.

---

# 81. Compatibility Is Not Completeness

A local hosting environment can work for an application while a later feature reveals another resource.

Therefore:

```text
application works now
      ≠
repository can never discover another requirement
```

Dynamic recovery exists for that boundary.

---

# 82. False Success Is Worse Than Visible Failure

The project deliberately prefers:

```text
clear unresolved state
```

over:

```text
silent partial success
```

False success can create:

- bad backups;
- inconsistent manifests;
- incorrect serving state;
- misleading recovery reports;
- future verification failures.

Fail-closed behavior is intentional in integrity-sensitive paths.

---

# 83. Trust Conflicts

When trusted evidence disagrees, the disagreement itself is a failure state.

For example:

```text
expected SHA-256 = X
current trusted metadata = Y
```

The project should not resolve that conflict by simply choosing whichever value matches the current file.

Possible causes include:

- wrong mapping;
- stale metadata;
- changed upstream object;
- mixed release state;
- incorrect alias/provenance relationship.

---

# 84. Known-Asset Acceptance Checklist

A strongly validated known asset should satisfy the applicable conditions:

- [ ] logical identity is correct;
- [ ] Mirror-relative destination is correct;
- [ ] managed filesystem path/object is safe;
- [ ] physical file exists;
- [ ] expected size matches;
- [ ] authoritative SHA-256 matches where available;
- [ ] supplemental content validation passes where required;
- [ ] frozen manifest/index state is authentic;
- [ ] dynamic/server relationships are compatible where applicable;
- [ ] no conflicting trusted metadata exists;
- [ ] independent full Verifier passes.

---

# 85. Recovered-Asset Acceptance Checklist

A recovered asset should satisfy the applicable conditions:

- [ ] runtime request is valid for controlled discovery;
- [ ] request is permitted for automatic recovery;
- [ ] acceptable HTTPS acquisition relationship is established;
- [ ] hosts-file feedback loop is absent;
- [ ] managed destination is safe;
- [ ] candidate bytes are bounded and validated;
- [ ] measured size is recorded;
- [ ] measured SHA-256 is recorded;
- [ ] authoritative SHA-256 is checked when available;
- [ ] provenance is durably preserved;
- [ ] classification is stable;
- [ ] Discovered Inventory or Discovered Assets is valid;
- [ ] Server Assets is reconciled where required;
- [ ] Error.txt is not falsely marked Fixed;
- [ ] full Verifier passes;
- [ ] Repeater is restarted and application behavior is retested.

---

# 86. Backup Trust Point

Preferred backup point:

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

The backup should preserve the coordinated project state, not only physical model files.

---

# 87. What to Preserve in a Trusted Backup

Important state includes:

- current Creator source;
- `TopazServer/Mirror/`;
- frozen snapshot manifests;
- Manifest Index;
- install selection;
- Discovered Inventory;
- Discovered Assets;
- Server Assets;
- generated Downloader/Verifier/Repeater;
- generated platform launchers;
- relevant recovery/report state.

Certificate state can be regenerated, but preserving the complete verified project tree simplifies recovery and audit.

---

# 88. Restore Trust

A restored backup should be revalidated.

Recommended sequence:

```text
restore
   ↓
run current/matching Creator
   ↓
migration / reconciliation
   ↓
Downloader if required
   ↓
full Verifier
   ↓
certificate/network setup
   ↓
server test
```

A successful filesystem copy does not independently prove that the restored repository is coherent.

---

# 89. Core Trust Invariants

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
certificate trusted
≠
repository verified
```

```text
Verifier PASS
≠
future repository completeness
```

---

# 90. Trust Model in One Sentence

> **Repository state is accepted only when its logical identity, managed filesystem object, physical bytes, manifest relationships, provenance, route ownership, certificate/network role where applicable, and current integrity rules agree—and independent verification confirms the repository state.**

---

# 91. Responsibility Summary

| Layer | Primary responsibility |
| --- | --- |
| **Creator** | Generate, migrate, recover, classify, and reconcile project state |
| **Downloader** | Acquire, repair, resume, and safely install physical assets |
| **SHA-256 Verifier** | Independently validate frozen, dynamic, server, selection, and physical state |
| **Manifest Index** | Anchor the frozen snapshot set |
| **Frozen Snapshots** | Preserve known application/version reference inventory |
| **Install Selection** | Define active optional frozen physical requirements |
| **Discovered Inventory** | Preserve recovered model/package state |
| **Discovered Assets** | Preserve recovered support/static state |
| **Server Assets** | Preserve explicit server-visible support/resource relationships |
| **Recovery system** | Convert approved runtime observations into durable reconciled state |
| **Repeater** | Serve explicit owned routes and report approved unresolved observations |
| **Root CA / leaf** | Establish the local HTTPS trust endpoint without replacing asset integrity checks |
| **Error.txt / reports** | Preserve unresolved operational state; never act as inventory authority |

---

# 92. Where to Go Next

The next page documents the current filesystem layout and where each trust domain is stored:

**[13. Directory Structure](Directory-Structure)**

Related pages:

- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Directory Structure](Directory-Structure)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Known Limitations](Known-Limitations)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**

## Next Page

**[13. Directory Structure](Directory-Structure)**
