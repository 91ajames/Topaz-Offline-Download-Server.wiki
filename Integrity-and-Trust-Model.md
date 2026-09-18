# Integrity & Trust Model

> The **Integrity & Trust Model** defines what evidence the **Topaz Offline Download Server** requires before it treats a file, manifest, recovered resource, route, or repository state as trusted.

This page ties together the integrity behavior of the **[Offline Download Creator](Offline-Download-Creator)**, **[Downloader](Downloader)**, **[SHA-256 Verifier](SHA-256-Verifier)**, **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**, **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**, and **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 1. Current Release Baseline

This page documents the trust model used by the current project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The implementation can evolve over time, but the central trust principles described here are architectural requirements rather than incidental output formatting.

---

# 2. The Core Rule

The project follows one central rule:

> **Presence is not proof.**

A file is not trusted merely because:

- it exists;
- it has the expected filename;
- it came from the expected URL;
- the transfer completed;
- the application accepted it;
- its byte count looks reasonable;
- it appears in a report;
- it appears in one manifest;
- it was found during recovery.

The project deliberately separates:

```text
exists
```

from:

```text
expected
```

from:

```text
validated
```

from:

```text
trusted
```

---

# 3. Trust Is Layered

Trust in this project is established through multiple layers.

A useful high-level model is:

```text
Source identity
      ↓
Transport / retrieval policy
      ↓
Physical file validation
      ↓
Manifest consistency
      ↓
Cross-manifest consistency
      ↓
Independent verification
      ↓
Trusted repository state
```

No single layer replaces all of the others.

---

# 4. Trust Hierarchy

The project uses different kinds of evidence.

A practical hierarchy is:

```text
Strongest ordinary file evidence
--------------------------------
Authoritative SHA-256 match
+
Expected size match
+
Expected logical identity
+
Trusted manifest state
+
Independent Verifier PASS

Strong recovery evidence
------------------------
Approved source/provenance
+
Measured SHA-256
+
Measured size
+
Reconciled manifests
+
Independent Verifier PASS

Supplemental evidence
---------------------
ZIP structure / CRC
Known route relationship
Repeated identical retrieval
Expected content type

Weak evidence by itself
-----------------------
Filename
HTTP 200
File exists
Application accepted file
Same byte count only
Same extension
```

The exact combination required depends on the type of asset and the metadata available.

---

# 5. Authoritative vs. Observational Evidence

The project distinguishes two broad evidence classes.

## Authoritative evidence

Known in advance and used to validate expected state.

Examples:

```text
authoritative expected SHA-256
authoritative expected size
trusted manifest identity
known logical asset mapping
```

## Observational evidence

Learned during runtime or recovery.

Examples:

```text
observed URL
measured SHA-256
measured size
recovery source
runtime request
```

Observational evidence can become part of trusted project state, but it does not automatically have the same status as preexisting authoritative metadata.

---

# 6. Authoritative SHA-256

Where available, authoritative SHA-256 is the strongest ordinary integrity authority for a known asset.

Conceptually:

```text
expected SHA-256
        ↓
calculate actual SHA-256
        ↓
match?
   ┌────┴────┐
   │         │
  Yes       No
   │         │
   ▼         ▼
 accept     reject
```

A successful match establishes exact byte identity with the byte sequence represented by the expected digest. It does not, by itself, prove authorship, publisher identity, or a digital signature.

---

# 7. Why SHA-256 Matters

SHA-256 checks the complete contents of the file.

That means:

```text
same filename
```

or:

```text
same size
```

cannot substitute for:

```text
same SHA-256
```

Two different files can share:

- the same name;
- the same extension;
- the same byte count;

while containing different bytes.

---

# 8. Expected Size

Expected size is useful as an integrity and completeness check.

Example:

```text
Expected:
2,147,483,648 bytes

Actual:
2,147,400,000 bytes
```

The file is incomplete or incorrect.

Expected size is especially useful for:

- rejecting truncated downloads quickly;
- detecting incomplete partials;
- validating large model files;
- avoiding unnecessary hashing when size is already wrong.

---

# 9. Size Is Not Cryptographic Identity

A matching byte count is not sufficient proof.

Conceptually:

```text
Size A = 100 MB
Size B = 100 MB
```

does not mean:

```text
Bytes A = Bytes B
```

Therefore:

```text
size match
     ≠
content match
```

Where authoritative SHA-256 is available, the hash remains the stronger test.

---

# 10. Filename Is Weak Evidence

A filename is part of asset identity, but it is not enough to establish trust.

Example:

```text
model.tz
```

could refer to different:

- hosts;
- application generations;
- versions;
- model revisions;
- contents.

The project therefore uses richer identity.

---

# 11. Logical Asset Identity

Useful asset identity can include:

```text
protocol
hostname
full URL
URL path
application family
local path
expected size
expected SHA-256
alias relationship
manifest record
```

Trust decisions should be based on the full known relationship rather than one filename.

---

# 12. Same Filename Does Not Mean Same Asset

This rule is fundamental:

```text
same filename
      ≠
same logical asset
```

Two hosts can both expose:

```text
model.bin
```

while referring to unrelated content.

The repository should not collapse them unless trusted metadata establishes that they are aliases of the same bytes.

---

# 13. Same SHA-256 Can Support Deduplication

The reverse can also be true.

Two distinct logical requests can legitimately refer to the same physical bytes.

Example:

```text
URL A ─┐
       ├──► SHA-256 X
URL B ─┘
```

If the project explicitly recognizes this relationship, both logical records can map to one physical file.

This is controlled deduplication.

---

# 14. Deduplication Requires Trusted Relationships

Safe deduplication:

```text
explicit alias relationship
+
matching trusted integrity
```

Unsafe deduplication:

```text
same filename
therefore reuse same file
```

The project should never infer equivalence from superficial similarity alone.

---

# 15. Physical File State

A physical file is trusted only after its current bytes satisfy the required integrity state.

Conceptually:

```text
manifest expects asset
        ↓
physical path resolved
        ↓
file exists
        ↓
size valid
        ↓
SHA-256 valid
        ↓
trusted current file
```

If any required step fails, the file remains untrusted.

---

# 16. Existing Files Must Still Be Validated

A file that has been sitting in the repository for months is not automatically exempt from checks.

Possible changes include:

- corruption;
- accidental overwrite;
- manual replacement;
- incomplete restore;
- stale version.

The Downloader and Verifier can re-check existing files against current expectations.

---

# 17. Network Transfer Success Is Weak Evidence

A successful transfer can still return the wrong content.

Examples:

- HTML error page;
- access-denied page;
- CDN placeholder;
- stale binary;
- different model version;
- truncated content.

Therefore:

```text
HTTP 200
      ≠
trusted asset
```

---

# 18. HTTPS Is Transport Security, Not File Identity

HTTPS helps establish a protected transport path.

However:

```text
HTTPS succeeded
      ≠
file matches expected asset
```

A server can legitimately return a different file over HTTPS.

The project therefore separates:

```text
transport trust
```

from:

```text
content integrity
```

---

# 19. HTTP-to-HTTPS Preference

Where a legacy HTTP request has an approved HTTPS equivalent, the project can prefer HTTPS for recovery.

This improves transport integrity without breaking the application-facing identity.

Conceptually:

```text
legacy HTTP alias
        ↓
approved HTTPS twin
        ↓
recover via HTTPS
        ↓
preserve HTTP alias locally
```

---

# 20. HTTP Alias Is Not Trust Authority

An application-facing HTTP alias can remain valid for compatibility while the actual recovery authority is HTTPS.

This distinction should be preserved in provenance.

---

# 21. Redirect Trust

Redirects can alter:

- hostname;
- protocol;
- path;
- source.

A redirect is therefore part of the trust decision.

The project should not blindly follow any redirect chain and then treat the final bytes as equivalent to the original expected source.

---

# 22. HTTPS-to-HTTP Downgrade

An unapproved downgrade is especially important.

Unsafe:

```text
HTTPS source
      ↓
redirect
      ↓
HTTP
      ↓
accept automatically
```

The current recovery policy should reject or explicitly handle such transitions rather than silently weakening transport trust.

---

# 23. HTML Rejection

A binary asset endpoint that returns HTML is a strong sign of failure.

Possible causes:

- 404 page;
- access denied;
- authentication page;
- proxy error;
- CDN notice.

The project rejects obvious HTML/error content where appropriate.

---

# 24. Binary Is Not Automatically Correct

Rejecting HTML is only a supplemental filter.

A binary file can still be wrong.

Therefore:

```text
not HTML
      ≠
trusted
```

The stronger checks remain:

- expected size;
- authoritative SHA-256;
- provenance;
- manifest consistency.

---

# 25. Partial Files Are Untrusted State

A partial file represents an interrupted or incomplete acquisition.

It should not be treated as final trusted content.

Conceptually:

```text
.partial
      =
candidate transfer state
```

not:

```text
accepted repository asset
```

---

# 26. Partial Provenance Matters

A partial may contain bytes from:

- a valid interrupted HTTPS transfer;
- a failed HTTP transfer;
- a redirect response;
- an earlier source;
- a previous project build.

The project therefore cannot assume that every nonempty partial is safe to resume.

---

# 27. Mixed-Provenance Partials

Unsafe example:

```text
first half:
source A

second half:
source B

final file:
labeled as B
```

Even if the final hash later matches an authoritative expected value, the source-history claim would still be inaccurate if provenance was recorded incorrectly.

When source boundaries change, the project should restart or otherwise re-establish trust.

---

# 28. Redirect Failure Can Leave Bytes

A rejected transfer can still leave data on disk.

Therefore:

```text
policy rejected request
      ≠
partial is empty
```

A later attempt must evaluate whether the existing partial is safe to reuse.

---

# 29. Temporary Candidate Promotion

A safe download/repair pattern is:

```text
download candidate
      ↓
validate candidate
      ↓
promote to final path
```

rather than:

```text
overwrite final trusted file immediately
      ↓
validate afterward
```

This reduces the risk of replacing valid state with a failed candidate.

---

# 30. Repair Must Meet the Same Trust Standard

A repaired asset is not allowed to use weaker validation merely because the original file was already known to be bad.

The rule is:

```text
repair candidate
      ↓
same required integrity checks
      ↓
accept only if valid
```

Repair should restore trusted state, not just create a different file.

---

# 31. Found Is Not Trusted

A report can say a resource was found.

That only means the project located:

- a file;
- a source;
- a record;
- a candidate.

It does not automatically mean the item is valid.

Therefore:

```text
Found
≠
Trusted
```

---

# 32. Fixed Is Stronger Than Found

`Fixed` should indicate that a previously unresolved condition has been corrected.

But even then, the recommended final step is independent verification.

Conceptually:

```text
Found
      ↓
repair/recovery
      ↓
Fixed
      ↓
Verifier PASS
      ↓
trusted final state
```

---

# 33. Authoritative Manifest State

The project does not trust manifests merely because they parse.

Trusted manifest use requires:

- expected file identity;
- expected integrity;
- current schema;
- authenticated bytes;
- valid relationships.

Conceptually:

```text
valid JSON
      ≠
trusted manifest
```

---

# 34. Manifest Index as Trust Anchor

The Manifest Index helps anchor the current generated manifest set.

It can establish:

```text
which manifest files are expected
```

and:

```text
which bytes are expected
```

before downstream records are used.

---

# 35. Manifest TOCTOU Protection

A manifest should not be:

```text
hashed as file A
```

then:

```text
replaced
```

then:

```text
parsed as file B
```

The project's trust property is:

> The same manifest bytes that are authenticated must be the bytes that are parsed and trusted.

This closes a time-of-check/time-of-use gap.

---

# 36. Why TOCTOU Matters Beyond Security

Even without malicious interference, TOCTOU-style replacement can occur through:

- concurrent regeneration;
- sync software;
- manual editing;
- another process writing the manifest.

The protection therefore improves both security and state correctness.

---

# 37. Server Assets Trust

Server Assets represents server-visible asset state.

A trusted Server Asset relationship requires consistency with:

- logical request identity;
- local path;
- integrity metadata;
- physical file;
- discovered provenance where applicable.

The Repeater should not invent trusted Server Asset entries on its own.

---

# 38. Discovered Assets Trust

A Discovered Assets record is trusted only after the current recovery policy establishes:

- valid source relationship;
- valid physical bytes;
- measured integrity;
- expected provenance;
- schema compatibility;
- required cross-manifest consistency.

Existing JSON by itself is not proof.

---

# 39. Two-Manifest Trust Invariant

For a recovered asset that is required to exist in both roles:

```text
Discovered Assets
        +
Server Assets
        +
physical file
```

must describe one compatible state.

If any required part disagrees, the recovery is incomplete.

---

# 40. Partial Manifest Commit Is Untrusted

Example:

```text
Discovered Assets updated
Server Assets not updated
```

This is not an acceptable final state.

The recovery system must detect and reconcile it on retry.

---

# 41. False-Fixed State

A particularly dangerous state is:

```text
Error.txt says fixed
```

while:

```text
Server Assets / Discovered Assets disagree
```

The project is designed to prevent this by requiring complete state reconciliation before the recovery is treated as finished.

---

# 42. Error.txt Is Not Trusted Inventory

`Topaz_Offline_Download_Creator_Error.txt` records unresolved requests.

It can trigger recovery, but it does not establish:

- file trust;
- URL trust;
- manifest trust;
- provenance.

It is operational input, not authoritative asset state.

---

# 43. Reports Are Not Trust Anchors

Likewise, repair or discovery reports can describe state but do not replace:

```text
manifests
+
physical files
+
Verifier
```

A report is evidence of workflow, not final authority.

---

# 44. Recovery Trust Model

A recovered resource should pass a chain like:

```text
approved request
      ↓
acceptable source
      ↓
safe transport
      ↓
candidate retrieved
      ↓
size measured
      ↓
SHA-256 measured
      ↓
authoritative hash checked if available
      ↓
provenance recorded
      ↓
Discovered Assets updated
      ↓
Server Assets updated
      ↓
Manifest Index refreshed
      ↓
Verifier PASS
```

This is substantially stronger than merely downloading a file.

---

# 45. Measured SHA-256

For a discovered asset without prior authoritative hash data, the project can calculate and preserve its SHA-256 after recovery.

This provides:

- exact byte fingerprint;
- future consistency checks;
- backup verification;
- migration continuity.

It does **not** retroactively become a preexisting authoritative vendor hash.

---

# 46. Trust Language Matters

The trust model distinguishes:

```text
authoritative SHA-256
```

from:

```text
measured SHA-256
```

and:

```text
verified against authoritative SHA-256
```

from:

```text
consistent with previously recovered SHA-256
```

These are not identical claims.

---

# 47. ZIP Trust Model

ZIP archives use the same hierarchy.

## If authoritative SHA-256 exists

```text
authoritative hash match
      ↓
exact archive byte identity
```

## If no authoritative SHA-256 exists

Supplemental checks can include:

- archive opens;
- central directory is valid;
- CRCs pass;
- expected members exist.

ZIP validation is therefore conditional rather than universal.

---

# 48. Why ZIP CRC Is Weaker Than SHA-256

ZIP CRCs are designed primarily for error detection, not strong cryptographic identity.

Therefore:

```text
CRC passes
```

is useful but weaker than:

```text
authoritative SHA-256 matches
```

The project prefers the stronger evidence where available.

---

# 49. Embedded Assets Trust

Project-owned embedded assets differ from mirrored upstream assets.

Their trust comes from:

- Creator generation;
- generated package integrity;
- expected local route behavior;
- self-test.

They are still part of the generated project state and should not be manually modified casually.

---

# 50. Supplemental Assets Trust

Supplemental assets can have:

- authoritative SHA-256;
- known size;
- known archive structure;
- explicit project association.

They should use the strongest available integrity evidence just like ordinary model files.

---

# 51. Independent Verification

The SHA-256 Verifier is the final independent trust checkpoint.

It should not simply trust Downloader success.

The intended separation is:

```text
Downloader:
"acquisition/repair completed"

Verifier:
"current repository independently matches expectations"
```

This independence increases confidence.

---

# 52. Why Independent Verification Is Necessary

A Downloader can encounter bugs in:

- transfer logic;
- promotion logic;
- reporting;
- partial handling;
- repair state.

If the same program both repairs and declares final trust without an independent pass, one defect can affect both stages.

The Verifier reduces that risk.

---

# 53. Verifier PASS Is Repository-Level Evidence

A clean Verifier result establishes that the current repository state satisfies the checks implemented by the current release.

It does not mean:

- future unknown assets cannot exist;
- every Topaz feature has been runtime tested;
- licensing/account services are offline.

It means:

> Current known repository state is internally consistent and passes the current integrity checks.

---

# 54. Application Acceptance Is Not Repository Verification

An application can sometimes accept data that is not the expected authoritative byte sequence.

Therefore:

```text
Topaz accepted the model
      ≠
repository integrity proved
```

Runtime compatibility and repository integrity are separate dimensions.

---

# 55. TLS Trust Is Not Repository Trust

Similarly:

```text
TLS handshake succeeded
```

only proves the local HTTPS relationship succeeded.

It does not prove:

- the served file is correct;
- the file matches authoritative SHA-256;
- the manifests are consistent.

The project keeps these trust layers separate.

---

# 56. Route Trust

A route is trusted when the generated server state explicitly recognizes:

```text
protocol
hostname
path
asset mapping
```

An arbitrary matching path should not automatically be served under every host/protocol.

This prevents route collision.

---

# 57. HTTPS-Only Route Trust

A route marked HTTPS-only should remain HTTPS-only.

If the HTTP handler can accidentally serve it, the route trust boundary has been violated.

The project includes targeted regression coverage for this behavior.

---

# 58. SNI Trust

SNI preserves hostname identity at TLS connection time.

Correct state is:

```text
SSLSocket A
↔ Host A
```

```text
SSLSocket B
↔ Host B
```

Host context must remain connection-local.

---

# 59. Certificate Trust

Certificate trust requires several independent conditions.

Conceptually:

```text
certificate exists
+
certificate is current
+
certificate is trusted locally
+
hostname context matches
+
server-auth EKU is present
+
Repeater actually loads it
=
working local TLS trust
```

Missing any required layer can break HTTPS.

---

# 60. Certificate Trust Does Not Validate Asset Bytes

Even perfect certificate state cannot substitute for repository integrity.

The certificate proves the local TLS endpoint, not the model content.

---

# 61. Trusted LAN Scope

The Repeater is intended for:

```text
localhost
```

or:

```text
trusted LAN
```

The trust model is not designed as a public Internet service.

Exposing the Repeater publicly would change the threat model substantially.

---

# 62. Privilege Trust

System-level privilege should be used only where needed.

Examples:

- trust-store installation;
- hosts file modification.

Normal Creator/Downloader/Verifier/Repeater runtime should remain unprivileged where practical.

This reduces the impact of defects.

---

# 63. Least Privilege

The expected principle is:

```text
normal user by default
      ↓
temporary elevation only for required system operation
      ↓
return to normal user
```

This is especially important on Linux certificate workflows.

---

# 64. Trust and Backups

A repository backup is most trustworthy when taken after:

```text
Downloader complete
+
Verifier PASS
+
no unresolved recovery state
```

This gives the backup a known integrity baseline.

---

# 65. Backup Includes Metadata

Backing up only model files is incomplete.

Preserve:

- manifests;
- Manifest Index;
- Discovered Assets;
- Server Assets;
- current Creator;
- generated tools;
- recovery state;
- relevant reports.

The metadata explains why the files are trusted and how they map to requests.

---

# 66. Restore Trust

A restored backup should be reverified.

Why?

Because restoration can introduce:

- missing files;
- truncated files;
- stale manifests;
- mixed release generations;
- path changes.

Therefore:

```text
restore
      ↓
Verifier
      ↓
PASS
```

before normal serving.

---

# 67. Mixed Release State Is Untrusted

Do not casually mix:

```text
Creator from Build A
Downloader from Build B
Verifier from Build C
manifests from Build D
```

The generated package is a matched release set.

Mixed state can create false failures or false assumptions.

---

# 68. Current Build Trust Baseline

For the current release baseline:

```text
Creator 7.0.3
Build 262
```

should be treated as the matched set for:

- generated programs;
- manifests;
- helpers;
- self-test expectations.

Internal development test numbers should not be mixed into public runtime state.

---

# 69. Debug Flags and Trust

Developer flags can intentionally bypass or alter checks.

Example:

```text
DEBUG_SKIP_FILE_SHA256_SCAN
```

Such a mode is useful for controlled testing, but:

```text
debug result
      ≠
normal trusted verification result
```

Normal repository trust requires the full intended integrity path.

---

# 70. A Debug PASS Is Not a Production PASS

If a repository passes only because a strong check was disabled:

```text
repository is not fully verified
```

Debugging should help identify the problem, not redefine correctness.

---

# 71. Trust and Self-Test

The Creator self-test checks whether generated behaviors accept valid inputs and reject invalid inputs correctly.

This includes expected rejection cases.

A correct rejection can therefore increase trust.

---

# 72. Expected REJECTED Behavior

Example:

```text
known-invalid test file
      ↓
integrity check
      ↓
REJECTED
      ↓
test PASS
```

The project should explicitly distinguish:

```text
expected rejection
```

from:

```text
unexpected failure
```

---

# 73. Why Negative Tests Matter

A system that only tests valid inputs can accidentally accept invalid inputs without detection.

Negative tests prove that the trust boundary is actually enforced.

Examples:

- wrong SHA-256;
- invalid route ownership;
- stale manifest;
- malformed recovery state.

---

# 74. Trust and Reproducibility

Generated artifacts should be reproducible enough that unexpected changes can be detected.

This supports:

- release review;
- diff auditing;
- dead-code cleanup validation;
- migration safety;
- generated-artifact comparison.

Unexpected drift is a reason to investigate.

---

# 75. Deterministic State Increases Trust

If the same Creator and same preserved state produce different semantic manifests unexpectedly, that weakens confidence.

Stable generation helps distinguish:

```text
intentional change
```

from:

```text
accidental drift
```

---

# 76. Trust and Migration

Migration must preserve valid prior state without blindly trusting everything old.

Useful checks include:

- schema compatibility;
- file integrity;
- provenance;
- alias relationships;
- cross-manifest consistency.

Migration is therefore both a preservation and validation process.

---

# 77. Old State Is Not Automatically Trusted Forever

A record trusted under an older build can become invalid because:

- physical file changed;
- schema changed;
- relationship changed;
- stronger current rule detects inconsistency.

Current validation rules should be applied after migration.

---

# 78. Trust and Idempotence

A trustworthy recovery/regeneration process should be safe to rerun.

Example:

```text
run interrupted
      ↓
partial state remains
      ↓
rerun detects current state
      ↓
repairs missing parts
      ↓
final state consistent
```

Reruns should not create duplicate or contradictory trust records.

---

# 79. False Success Is Worse Than Visible Failure

The project prefers:

```text
clear unresolved failure
```

over:

```text
silent partial success
```

because visible failure can be repaired.

False success can cause:

- broken future verification;
- bad backups;
- misleading compatibility claims;
- stale serving state.

---

# 80. Trust States for Known Assets

A known asset can be modeled with states such as:

```text
EXPECTED
MISSING
PRESENT-UNVERIFIED
VALID
INVALID
REPAIRING
REPAIRED
VERIFIED
```

The exact code may use different labels, but the conceptual progression matters.

---

# 81. Trust States for Discovered Assets

A discovered asset can be modeled as:

```text
OBSERVED
APPROVED-FOR-RECOVERY
CANDIDATE-FOUND
RECOVERED
INTEGRITY-MEASURED
DISCOVERED-RECORDED
SERVER-RECORDED
RECONCILED
VERIFIED
```

The asset should not jump directly from:

```text
OBSERVED
```

to:

```text
TRUSTED
```

---

# 82. Trust State for Partials

A partial file should remain:

```text
INCOMPLETE / CANDIDATE STATE
```

until the final file is validated.

It should never be served as the final asset merely because its filename resembles the expected file.

---

# 83. Trust State for Manifests

A manifest can be:

```text
MISSING
PRESENT-UNAUTHENTICATED
AUTHENTICATED
PARSED
CONSISTENT
TRUSTED
```

Parsing belongs after authentication.

Consistency belongs after parsing.

---

# 84. Trust State for Routes

A route can be:

```text
unknown
known
approved alias
HTTPS-only
HTTP-owned
recovery-eligible
```

The Repeater should use the explicit route state rather than guessing.

---

# 85. Trust State for Certificates

A certificate can be:

```text
missing
generated
installed
trusted
current
stale
expired
```

A certificate file existing on disk is only one stage.

---

# 86. Acceptance Criteria for a Known Hashed Asset

A strongly verified known asset should satisfy:

- [ ] correct logical identity;
- [ ] expected local path;
- [ ] physical file exists;
- [ ] expected size matches;
- [ ] authoritative SHA-256 matches;
- [ ] relevant manifest is trusted;
- [ ] cross-manifest state is consistent where applicable;
- [ ] independent Verifier passes.

---

# 87. Acceptance Criteria for a Recovered Asset

A recovered asset without authoritative hash should satisfy as much as applicable:

- [ ] request is approved for discovery;
- [ ] recovery source is acceptable;
- [ ] transport policy is satisfied;
- [ ] candidate content is plausible;
- [ ] actual size is recorded;
- [ ] measured SHA-256 is recorded;
- [ ] provenance is recorded;
- [ ] Discovered Assets is updated;
- [ ] Server Assets is updated where required;
- [ ] Manifest Index reflects current state;
- [ ] recovery is reconciled;
- [ ] Error.txt is not falsely marked fixed;
- [ ] Verifier passes;
- [ ] runtime retest succeeds.

---

# 88. Acceptance Criteria for a ZIP Without Authoritative Hash

Where no authoritative SHA-256 exists, additional evidence can include:

- [ ] source/provenance is acceptable;
- [ ] archive opens;
- [ ] ZIP central directory is valid;
- [ ] CRC checks pass;
- [ ] expected members are present;
- [ ] measured SHA-256 is recorded;
- [ ] size is recorded;
- [ ] manifests are reconciled;
- [ ] Verifier accepts current state.

---

# 89. Rejection Criteria

An asset should be rejected or remain unresolved if required checks fail.

Examples:

- authoritative SHA-256 mismatch;
- expected size mismatch;
- unsafe partial provenance;
- unapproved redirect downgrade;
- malformed archive when ZIP validation is required;
- one-sided recovery state;
- untrusted manifest;
- physical file missing;
- conflicting trusted metadata.

---

# 90. Trust Conflict

A trust conflict occurs when trusted evidence disagrees.

Example:

```text
Manifest A:
SHA-256 = X

Manifest B:
SHA-256 = Y

same exact logical asset
```

This should not be resolved by silently choosing whichever value matches the current file.

The conflict itself must be investigated.

---

# 91. Source Conflict

Likewise:

```text
expected source A
```

but recovery produces:

```text
source B with unrelated relationship
```

This can indicate:

- moved resource;
- wrong mapping;
- new version;
- incorrect alias.

The project should preserve the difference rather than forcing equivalence.

---

# 92. Integrity Conflict vs. Availability Failure

These are different.

## Integrity conflict

A file exists but contradicts trusted expectations.

## Availability failure

The required source/file cannot currently be obtained.

Availability failure does not justify weakening the integrity rules.

---

# 93. Availability Does Not Override Trust

If an authoritative asset is no longer downloadable, the correct result may be:

```text
missing / unresolved
```

rather than:

```text
accept a different untrusted file
```

Long-term preservation depends on maintaining this distinction.

---

# 94. Trust and Legacy Preservation

Legacy support can include old assets whose original authoritative metadata is incomplete.

The project should preserve:

- measured integrity;
- provenance;
- historical route identity;
- discovered state.

Legacy status does not mean "skip integrity."

It means use the strongest evidence still available.

---

# 95. Trust and New Application Versions

A new Topaz version can introduce unknown assets.

The system should not weaken trust merely because the application is newer.

Instead:

```text
new request
      ↓
normal discovery/recovery trust path
```

The same integrity principles continue to apply.

---

# 96. Trust and Repository Completeness

A repository can be:

```text
fully internally verified
```

while still being:

```text
incomplete for a future application feature
```

These are different concepts.

Verification proves current known state.

Discovery expands known state when new requirements appear.

---

# 97. Trust and Compatibility

A Topaz version can be compatible with the server architecture but still request an asset not yet preserved.

Therefore:

```text
server compatibility
```

and:

```text
repository completeness
```

are separate concepts and should be evaluated separately.

---

# 98. Trust and Current Runtime State

Even after a clean Verifier PASS, later changes can invalidate trust.

Examples:

- manual file edit;
- antivirus quarantine;
- filesystem corruption;
- restore from old backup;
- manifest replacement.

Run the Verifier after significant repository changes.

---

# 99. Trust and Long-Lived Servers

The Repeater can run for long periods.

Its runtime availability does not mean the repository should never be reverified.

Periodic verification is reasonable after:

- repairs;
- upgrades;
- storage migration;
- backup restore;
- recovery events.

---

# 100. Trust and Reports

Reports should use precise language.

Good distinctions:

```text
Found
Fixed
Missing
Rejected
Invalid
Verified
Unresolved
```

Avoid collapsing these into a generic:

```text
OK
```

when they represent different states.

---

# 101. Trust and Error Handling

A good failure mode preserves evidence.

Examples:

```text
keep Error.txt unresolved
preserve bad hash
preserve source URL
preserve one-sided manifest state for reconciliation
```

Deleting evidence can make recovery harder.

---

# 102. Trust and Manual Intervention

Manual intervention should be conservative.

Avoid:

- editing hashes to match current files;
- deleting unresolved reports prematurely;
- copying unknown files into trusted paths;
- forcing HTTP where HTTPS is expected;
- disabling verification;
- mixing release artifacts.

Manual work should preserve the ability to audit what happened.

---

# 103. Developer Testing and Trust

Controlled developer tests can intentionally violate normal trust assumptions.

Examples:

- inject wrong SHA-256;
- replace manifest after hash;
- simulate second-write failure;
- leave mixed-source partial;
- remove certificate trust.

These tests are valuable because they prove the system rejects bad state.

But the resulting test repository should not be treated as production-valid until restored and reverified.

---

# 104. Release Trust

A release should not be trusted solely because the source compiles.

A stronger release confidence chain is:

```text
Creator source review
      ↓
generated artifact comparison
      ↓
targeted regression tests
      ↓
self-test
      ↓
Downloader validation
      ↓
Verifier validation
      ↓
Repeater / TLS validation
      ↓
full application test
```

Each layer tests a different class of failure.

---

# 105. Trust and Safe Cleanup

A source cleanup can be trusted as behavior-preserving when:

- only dead code is removed;
- no references remain;
- generated active logic is unchanged;
- generated artifacts compare as expected;
- full tests still pass.

This is different from a functional integrity change.

---

# 106. Trust and Functional Changes

Any change affecting:

- recovery;
- manifest loading;
- partial handling;
- SHA-256 validation;
- route ownership;
- TLS/SNI;
- migration;

should receive targeted regression testing because it changes a trust boundary.

---

# 107. Trust Principles Summary

The project's central principles can be summarized as:

```text
1. Presence is not proof.
2. Filename is not identity.
3. Size is useful but not cryptographic identity.
4. Authoritative SHA-256 is the strongest ordinary file check.
5. HTTPS protects transport but does not prove file identity.
6. Observed URLs are not automatically trusted.
7. Recovery must preserve provenance.
8. Partials must not cross unsafe source boundaries.
9. Manifests must be authenticated before use.
10. The same manifest bytes checked must be the bytes parsed.
11. Related manifests must agree.
12. Found is not fixed.
13. Fixed is not final until independent verification passes.
14. Debug bypasses do not establish production trust.
15. False success is worse than visible failure.
```

---

# 108. Trust Model Diagram

```text
                         ┌──────────────────────┐
                         │ Expected Asset State │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Trusted Manifest Set │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Physical File Exists │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Size / SHA-256 Check │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Provenance / Alias   │
                         │ State Valid          │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Cross-Manifest State │
                         │ Consistent           │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Independent Verifier │
                         │ PASS                 │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Trusted Repository   │
                         │ State                │
                         └──────────────────────┘
```

---

# 109. Recovery Trust Diagram

```text
Unknown approved request
        ↓
Error.txt
        ↓
Source selection
        ↓
HTTPS preferred where appropriate
        ↓
Candidate retrieval
        ↓
Reject bad content / unsafe partials
        ↓
Measure size
        ↓
Calculate SHA-256
        ↓
Check authoritative hash if available
        ↓
Record provenance
        ↓
Discovered Assets
        ↓
Server Assets
        ↓
Manifest Index refresh
        ↓
Reconciliation
        ↓
Verifier PASS
        ↓
Trusted recovered state
```

---

# 110. File Trust Checklist

Before treating a known file as trusted:

- [ ] Correct logical identity is known.
- [ ] Correct local path is known.
- [ ] File exists.
- [ ] Expected size matches where available.
- [ ] Authoritative SHA-256 matches where available.
- [ ] Manifest state is trusted.
- [ ] Alias relationships are explicit.
- [ ] No conflicting metadata exists.
- [ ] Verifier passes.

---

# 111. Manifest Trust Checklist

Before treating a manifest as trusted:

- [ ] Expected manifest identity is known.
- [ ] Expected schema/version is recognized.
- [ ] Integrity anchor/index is valid.
- [ ] Same bytes are authenticated and parsed.
- [ ] Required fields are valid.
- [ ] Duplicate/conflicting records are absent.
- [ ] Cross-manifest invariants hold.
- [ ] Current Creator release matches the manifest set.

---

# 112. Recovery Trust Checklist

Before treating a recovered resource as fully trusted:

- [ ] Request is approved for discovery.
- [ ] Source is acceptable.
- [ ] Redirect policy is satisfied.
- [ ] HTTPS twin used where appropriate.
- [ ] Unsafe partials are not reused.
- [ ] Candidate file is valid.
- [ ] Size is recorded.
- [ ] SHA-256 is recorded.
- [ ] Authoritative SHA-256 checked if available.
- [ ] Provenance is preserved.
- [ ] Discovered Assets is correct.
- [ ] Server Assets is correct.
- [ ] Manifest Index is current.
- [ ] Error state is not falsely marked fixed.
- [ ] Verifier passes.
- [ ] Repeater retest succeeds.

---

# 113. Certificate Trust Checklist

For local HTTPS trust:

- [ ] Certificate is current.
- [ ] Certificate has TLS Web Server Authentication EKU.
- [ ] Requested hostname is represented correctly.
- [ ] SNI mapping is correct.
- [ ] Certificate is installed/trusted in the client context.
- [ ] Repeater loaded the current certificate.
- [ ] System date/time is correct.
- [ ] HTTPS-only route tests pass.

---

# 114. Release Trust Checklist

For a stable release:

- [ ] Creator source compiles.
- [ ] Generated tools compile.
- [ ] Generated artifact comparison passes.
- [ ] Manifest integrity tests pass.
- [ ] TOCTOU tests pass.
- [ ] Downloader integrity tests pass.
- [ ] partial-file regression tests pass.
- [ ] recovery atomicity tests pass.
- [ ] cross-manifest tests pass.
- [ ] Verifier tests pass.
- [ ] route ownership tests pass.
- [ ] SNI/TLS tests pass.
- [ ] certificate install/remove tests pass.
- [ ] full Creator self-test passes.
- [ ] representative application tests pass.

---

# 115. Troubleshooting: File Exists but Is Rejected

Possible reasons:

- size mismatch;
- SHA-256 mismatch;
- wrong logical identity;
- stale manifest;
- file from another version;
- wrong local path.

Do not force acceptance merely because the file is present.

---

# 116. Troubleshooting: Size Matches but Hash Fails

Treat the file as invalid.

The correct response is:

```text
repair or investigate
```

not:

```text
accept because size matches
```

---

# 117. Troubleshooting: Hash Matches but Route Fails

This is probably not a file-integrity problem.

Investigate:

- Server Assets;
- hostname;
- URL path;
- alias mapping;
- Repeater generation.

A perfectly valid file can still be unreachable if route state is wrong.

---

# 118. Troubleshooting: TLS Works but Model Fails

TLS success proves transport only.

Investigate:

- file integrity;
- route mapping;
- application/model compatibility;
- wrong asset version;
- missing dependency.

---

# 119. Troubleshooting: Recovery Says Found but Verifier Fails

Treat the Verifier result as the final integrity signal.

Investigate:

- incomplete manifest commit;
- wrong hash;
- wrong local path;
- stale Manifest Index;
- one-sided reconciliation.

Do not let `Found` override a verification failure.

---

# 120. Troubleshooting: Recovery Says Fixed but Request Still Unknown

Possible causes:

- stale Repeater;
- missing Server Assets record;
- alias not recorded;
- wrong hostname/path identity;
- current generated server not restarted.

Run the Verifier, regenerate/restart, and inspect the exact request identity.

---

# 121. Troubleshooting: Manifest Parses but Is Rejected

Parsing proves syntax only.

Check:

- Manifest Index;
- expected hash;
- schema;
- release mismatch;
- concurrent replacement;
- manual edit.

---

# 122. Troubleshooting: ZIP Opens but Hash Fails

The archive is still invalid relative to the authoritative expected bytes.

A ZIP can be structurally valid and still be the wrong file.

Authoritative SHA-256 wins.

---

# 123. Troubleshooting: Application Works with Wrong Hash

Do not redefine the expected hash based on application acceptance alone.

Investigate why the bytes differ.

The application's willingness to consume the file does not establish that it matches the repository's expected bytes, provenance, or integrity state.

---

# 124. Troubleshooting: Different Hash After Upstream Update

Preserve:

- old trusted hash;
- new observed hash;
- source URL;
- sizes;
- application version;
- date.

Then determine whether the asset legitimately changed or the mapping is wrong.

Do not silently overwrite historical trust evidence.

---

# 125. Troubleshooting: Debug Mode Passes, Normal Mode Fails

The normal mode result is the meaningful trust result.

Debug mode may intentionally skip or alter checks.

Fix the underlying failure before treating the repository as verified.

---

# 126. Troubleshooting: Backup Restore Has Mixed Builds

Use a consistent current release set.

Recommended recovery:

```text
restore repository
      ↓
run matching/current Creator
      ↓
regenerate manifests/tools
      ↓
run Downloader
      ↓
run Verifier
```

Do not assume mixed metadata is trustworthy.

---

# 127. Trust Model in One Sentence

The project trusts a repository state only when:

> **the expected logical identity, physical bytes, manifest relationships, provenance, and current release rules all agree, and the independent Verifier confirms that agreement.**

---

# 128. Responsibility Summary

| Layer | Primary Trust Responsibility |
| --- | --- |
| **Creator** | Generate current expected state and preserve/migrate valid prior state |
| **Downloader** | Acquire and repair files without weakening integrity requirements |
| **Verifier** | Independently confirm final repository and manifest consistency |
| **Manifest Index** | Anchor expected manifest state |
| **Server Assets** | Describe server-visible trusted resource relationships |
| **Discovered Assets** | Preserve validated runtime discoveries and provenance |
| **Recovery subsystem** | Convert observations into reconciled trusted state |
| **Repeater** | Serve only known/reconciled local state and record approved unknown requests |
| **Certificate system** | Establish local TLS endpoint trust |
| **Reports / Error.txt** | Describe unresolved or workflow state without replacing trust anchors |

---

# 129. Where to Go Next

The next page documents the project directory layout, generated configuration, repository storage, reports, partial files, certificates, and support resources:

**[13. Directory Structure](Directory-Structure)**

Related pages:

- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**

## Next Page

**[13. Directory Structure](Directory-Structure)**