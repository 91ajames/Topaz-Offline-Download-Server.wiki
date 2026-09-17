# Manifests & Asset Inventory

> The **Manifests & Asset Inventory** subsystem describes what the **Topaz Offline Download Server** knows, what it expects to exist, what it has discovered at runtime, and how logical Topaz requests map to physical files in the local repository.

The manifests are generated and maintained by the **[Offline Download Creator](Offline-Download-Creator)** and are consumed by the **[Downloader](Downloader)**, **[SHA-256 Verifier](SHA-256-Verifier)**, and **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 1. Current Documentation Baseline

This page documents the manifest and inventory model used by the current project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The exact manifest filenames and schema fields can evolve between releases, but the architectural roles described on this page remain the same.

---

# 2. Why the Project Uses Manifests

The repository is more than a directory full of model files.

The project also needs structured metadata describing:

- what assets are known;
- which hostnames and URLs refer to them;
- where those assets belong locally;
- whether multiple URLs refer to the same physical file;
- which assets have authoritative size information;
- which assets have authoritative SHA-256 information;
- which assets were recovered dynamically;
- where recovered assets came from;
- which assets are eligible to be served;
- which state must agree across manifests.

The manifests provide that structure.

Conceptually:

```text
Physical files
      +
Manifest / inventory metadata
      =
Usable offline repository
```

---

# 3. The Three Core Manifest Roles

The project architecture revolves around three major manifest roles:

```text
Manifest Index
Server Assets
Discovered Assets
```

They are related, but they do not serve identical purposes.

At a high level:

```text
                  ┌────────────────────┐
                  │   Manifest Index   │
                  └─────────┬──────────┘
                            │
               ┌────────────┴────────────┐
               │                         │
               ▼                         ▼
     ┌──────────────────┐      ┌────────────────────┐
     │   Server Assets  │      │ Discovered Assets  │
     └─────────┬────────┘      └──────────┬─────────┘
               │                          │
               └────────────┬─────────────┘
                            ▼
                 ┌─────────────────────┐
                 │ Physical Repository │
                 └─────────────────────┘
```

---

# 4. Manifest Index

The **Manifest Index** acts as an integrity-aware reference point for the generated manifest set.

A current release may use a filename such as:

```text
Topaz_Offline_Download_Creator_Manifest_Index.v2.json
```

The index is intended to tell the project:

```text
which generated manifest state should be trusted
```

rather than blindly accepting any JSON file with a familiar name.

---

# 5. Manifest Index Responsibilities

The Manifest Index can provide information used to establish:

- expected manifest identity;
- expected manifest version;
- expected integrity;
- current generated state;
- relationships among authoritative manifest files.

Conceptually:

```text
Manifest Index
      │
      ├── identifies manifest A
      ├── identifies manifest B
      └── anchors their integrity
```

The Verifier can use this state before trusting downstream records.

---

# 6. Why the Manifest Index Matters

Without an index or equivalent integrity anchor, a user or process could accidentally replace:

```text
current generated manifest
```

with:

```text
older or modified manifest
```

and the rest of the project might still parse it successfully.

But:

```text
valid JSON
      ≠
trusted manifest
```

The Manifest Index helps separate syntax from trust.

---

# 7. Manifest Trust Comes Before Manifest Use

The safe order is:

```text
locate manifest
      ↓
authenticate expected state
      ↓
parse trusted bytes
      ↓
use records
```

not:

```text
parse first
      ↓
hope it was the correct file
```

This is especially important for integrity-sensitive metadata.

---

# 8. TOCTOU and Manifest Loading

A manifest integrity check is only meaningful if the project later parses the **same bytes** it authenticated.

Unsafe pattern:

```text
hash file A
      ↓
file replaced
      ↓
parse file B
```

This is a classic time-of-check/time-of-use problem.

The intended property is:

```text
bytes authenticated
        =
bytes parsed
```

The Verifier therefore treats manifest loading itself as an integrity-sensitive operation.

---

# 9. Server Assets

The **Server Assets** manifest represents assets that are part of the local server’s usable known state.

This is the manifest role most directly tied to the Repeater.

A Server Asset record can describe:

- request hostname;
- request URL;
- URL path;
- local repository path;
- expected file size;
- SHA-256;
- aliases;
- source information;
- application association;
- physical-file identity;
- serving metadata.

---

# 10. What Server Assets Means

A record in Server Assets generally means:

```text
the local server understands this asset
```

and, when the physical file is available and valid:

```text
the Repeater can map the corresponding request
to the local repository
```

That does not mean the Repeater itself created the trust state.

The Creator owns generation/reconciliation of Server Assets.

---

# 11. Discovered Assets

The **Discovered Assets** manifest preserves valid state learned through application runtime behavior and the recovery workflow.

It exists because the original embedded inventory cannot necessarily predict every asset every application version will ever request.

Conceptually:

```text
Application requests unknown approved asset
        ↓
Repeater records discovery/error state
        ↓
Creator recovery
        ↓
Recovered asset measured and recorded
        ↓
Discovered Assets updated
```

---

# 12. Discovery Is Not Automatic Trust

A request being observed is only evidence that:

```text
the application asked for something
```

It does not prove:

- the URL is safe;
- the file exists;
- the bytes are correct;
- the source is trustworthy;
- the asset belongs in Server Assets;
- the recovery is complete.

Therefore:

```text
Observed
   ≠
Trusted
```

The recovery workflow bridges that gap.

---

# 13. Why Server Assets and Discovered Assets Are Separate

The two roles preserve an important distinction.

Server Assets answers:

```text
What does the server currently know how to serve?
```

Discovered Assets answers:

```text
What trusted/recovered state was learned dynamically?
```

Keeping them separate allows the project to preserve runtime discoveries without making every observation automatically authoritative.

---

# 14. The Two-Manifest Relationship

For a recovered asset that has become part of the serving state, the project may require:

```text
Discovered Assets
        ↕
Server Assets
        ↕
Physical file
```

to agree.

This relationship is verified explicitly.

A one-sided state can represent incomplete recovery.

---

# 15. Incomplete Recovery Example

Suppose recovery writes:

```text
Discovered Assets:
    asset present
```

but fails before writing:

```text
Server Assets:
    asset present
```

Then the state is inconsistent.

Even if the physical file exists:

```text
file recovered
        ≠
recovery fully committed
```

The Verifier should report the inconsistency.

---

# 16. Reverse Inconsistency

The reverse can also be problematic:

```text
Server Assets:
    recovered asset present

Discovered Assets:
    expected recovery provenance missing
```

Whether this is valid depends on the record’s origin and schema role.

The key rule is:

> Related state must match the invariants defined by the current release.

The manifests are not independent piles of JSON.

---

# 17. Reconciliation

Reconciliation ensures related manifest roles agree after:

- recovery;
- migration;
- Creator regeneration;
- partial prior writes;
- import of previous state.

Conceptually:

```text
Previous Server Assets
        +
Previous Discovered Assets
        +
Current embedded inventory
        +
Recovered runtime state
        ↓
Reconciliation
        ↓
Current consistent manifest set
```

---

# 18. Creator Regeneration

A Creator rerun should preserve valid discovered/recovered state while writing the current generated package.

The intended goal is:

```text
new Creator release
      +
valid previous discoveries
      =
current complete state
```

rather than:

```text
new Creator release
      ↓
erase runtime discoveries
```

This makes the repository progressively more complete over time.

---

# 19. Migration

Migration is the process of carrying valid state from an older generated format or release into the current one.

Migration can be needed when:

- schema fields change;
- manifest versions change;
- recovery metadata expands;
- provenance fields are added;
- server/discovery relationships become stricter.

The Creator should migrate only state that remains valid under the current rules.

---

# 20. Logical Inventory Entries

The project counts **logical inventory entries** separately from **unique physical files**.

A logical entry represents a distinct inventory/request identity.

Example:

```text
models.topazlabs.com/path/a/model.tz
```

and:

```text
image-models.topazlabs.com/path/b/model.tz
```

can be separate logical records even if they ultimately map to identical bytes.

---

# 21. Unique Physical Files

A physical-file count describes the actual unique stored file objects represented by the repository.

Example:

```text
Logical entry A ─┐
                 ├──► Physical file X
Logical entry B ─┘
```

Therefore:

```text
logical inventory count
      ≠
unique physical file count
```

This is expected behavior.

---

# 22. Why Logical and Physical Counts Matter

These counts answer different questions.

## Logical inventory count

```text
How many request/inventory identities are represented?
```

## Unique physical file count

```text
How many actual unique files must be stored?
```

Both are useful.

A repository can have hundreds of logical aliases without storing hundreds of duplicate copies.

---

# 23. Known Build 262 Inventory Scale

The current project lineage has operated with a large inventory, including hundreds of logical entries and hundreds of unique physical files.

The exact counts can change as:

- new assets are discovered;
- aliases are added;
- inventory is updated;
- recovered resources are incorporated.

For this reason, the wiki should treat counts as **release-specific metadata**, not permanent architectural constants.

---

# 24. Asset Identity

A filename alone is not sufficient to identify an asset.

Useful identity can include:

```text
protocol
hostname
URL
URL path
application family
local path
expected size
SHA-256
manifest record
```

This prevents the system from assuming two unrelated files are equivalent merely because both are named:

```text
model.tz
```

---

# 25. Canonical Identity vs. Alias Identity

Some resources can have:

```text
canonical source identity
```

and one or more:

```text
application-facing aliases
```

Example:

```text
HTTPS canonical source
        ↕
legacy HTTP alias
```

Both logical identities can map to the same validated physical file.

The manifest records preserve that relationship explicitly.

---

# 26. Alias Relationships

Aliases should be defined by project metadata.

Safe:

```text
manifest explicitly says A and B map to same physical asset
```

Unsafe:

```text
A and B have same filename
therefore assume they are identical
```

The Downloader, Verifier, and Repeater should all use the explicit relationship.

---

# 27. URL Identity

The project preserves URLs because application behavior depends on them.

Useful URL metadata can include:

- full source URL;
- request path;
- hostname;
- protocol;
- redirect target;
- alias relationship.

URL identity matters even when the final bytes are shared.

---

# 28. Local Path Identity

The manifest also defines where a resource lives locally.

The same mapping must be understood by:

```text
Downloader
Verifier
Repeater
```

Conceptually:

```text
remote logical identity
        ↓
manifest mapping
        ↓
local repository path
```

If these components disagree about the path, the repository becomes inconsistent.

---

# 29. Expected File Size

Where known, the manifest can store an authoritative expected byte count.

This supports:

- fast existing-file checks;
- early rejection of incomplete downloads;
- Verifier size checks;
- repair decisions.

Example:

```text
expected_size = 123456789
```

A mismatch means the physical file cannot be the expected byte-for-byte asset.

---

# 30. Expected SHA-256

Where authoritative SHA-256 is available, the manifest can store:

```text
expected_sha256
```

This becomes the strongest ordinary byte-identity check used by the project.

Conceptually:

```text
expected SHA-256
        ↓
calculate current SHA-256
        ↓
compare
```

A mismatch means the file is not the expected authoritative content.

---

# 31. Authoritative vs. Measured Hashes

The manifest model should distinguish between:

```text
authoritative expected SHA-256
```

and:

```text
SHA-256 measured from a recovered file
```

The first is known before retrieval and can authenticate the expected bytes.

The second records the exact recovered bytes and supports future consistency checks.

Both are valuable, but they represent different trust histories.

---

# 32. Provenance

Provenance records where an asset came from and how it entered the repository.

Useful fields can include:

- original observed URL;
- recovery source URL;
- HTTP alias;
- HTTPS twin;
- discovered source;
- measured size;
- measured SHA-256;
- recovery status.

For discovered assets, provenance is particularly important because there may be no original authoritative hash.

---

# 33. Recovery Source Identity

An application can request:

```text
http://legacy-host/path/file
```

while recovery uses:

```text
https://secure-host/path/file
```

The manifest should preserve both concepts where relevant:

```text
application-facing identity
```

and:

```text
actual recovery source
```

This avoids misrepresenting how the bytes were obtained.

---

# 34. HTTP-to-HTTPS Twin Mapping

The manifest architecture can preserve a relationship such as:

```text
HTTP alias
      ↕
HTTPS canonical/twin source
```

This allows:

- secure retrieval;
- correct provenance;
- compatibility with legacy request behavior;
- local serving through the expected alias.

---

# 35. Redirect Relationships

A known asset can also involve redirect behavior.

Useful metadata can preserve:

```text
requested URL
      ↓
approved redirect
      ↓
final source URL
```

The project should not erase that relationship if it matters to trust or compatibility.

---

# 36. Inventory Source Categories

Assets can originate from different inventory classes.

Examples:

```text
embedded known inventory
recovered discovered asset
supplemental resource
local embedded support asset
```

These classes can use different trust rules.

The manifest should preserve enough metadata to distinguish them.

---

# 37. Embedded Assets

Some resources are project-owned local embedded assets rather than mirrored upstream models.

Examples include:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

These are useful for:

- self-test;
- route validation;
- Downloader behavior;
- Repeater testing.

They still participate in the generated package state.

---

# 38. Supplemental Assets

The project can include supplemental archives or support files required by specific application families.

These can be represented in the inventory even when they are not directly discovered from ordinary runtime requests.

Where authoritative integrity exists, it should be recorded.

---

# 39. ZIP Assets

ZIP archives can have several forms of validation metadata.

Preferred hierarchy:

```text
authoritative SHA-256
      ↓
primary byte-identity authority
```

If no authoritative hash exists:

```text
ZIP structure / CRC / expected content
      ↓
supplemental validation
```

The manifest can record the strongest available integrity evidence.

---

# 40. Why ZIP Validation Is Not Always Needed

If a ZIP has an authoritative SHA-256 and it matches:

```text
the entire archive bytes match the expected file
```

Reopening and rescanning every ZIP is therefore redundant for byte identity.

ZIP-specific validation becomes more useful when no authoritative hash exists.

---

# 41. Missing Authoritative Hash

Not every historical or discovered asset necessarily has a preexisting authoritative hash.

In that case, the manifest can preserve:

- measured size;
- measured SHA-256;
- source provenance;
- archive validation;
- recovery history.

The documentation should not label such a measured hash as authoritative if it was created only after recovery.

---

# 42. Physical File State

A manifest record does not guarantee that the physical file currently exists.

The system separates:

```text
expected logical state
```

from:

```text
current physical state
```

The Downloader and Verifier are responsible for checking the physical repository.

---

# 43. Manifest Record Without Physical File

Possible state:

```text
Server Assets record exists
        ↓
physical file missing
```

The Repeater cannot successfully serve the asset.

The correct response is typically:

```text
run Downloader
      ↓
run Verifier
```

---

# 44. Physical File Without Manifest Record

Possible state:

```text
file exists on disk
        ↓
no current manifest record
```

That file should not automatically become a trusted server asset.

It may be:

- stale;
- manually copied;
- orphaned;
- from an older release;
- an incomplete recovery artifact.

The project should not silently promote it.

---

# 45. Orphan Files

An orphan file is physical content that is not currently represented by the expected inventory relationship.

Orphans are not necessarily malicious or wrong, but they should be investigated.

Possible explanations:

- old release artifact;
- retired model;
- manual copy;
- failed migration;
- incomplete recovery;
- temporary file.

---

# 46. Unknown Files

Unknown files should be reported separately from trusted inventory.

The project can maintain unknown-file or collision reporting so that unexpected physical content is visible without automatically deleting it.

This preserves evidence during troubleshooting.

---

# 47. Manifest Versioning

The manifest schema can evolve.

A version marker such as:

```text
v2
```

can help the project determine which loading and validation rules apply.

Schema versioning allows the Creator to migrate old state deliberately rather than guessing.

---

# 48. Why Schema Versioning Matters

Without schema versioning:

```text
old field meaning
```

and:

```text
new field meaning
```

could be confused.

A version marker gives the Creator and Verifier an explicit basis for compatibility.

---

# 49. Backward Migration

When an older manifest is recognized, the Creator can:

```text
load previous state
      ↓
validate compatible fields
      ↓
migrate to current schema
      ↓
write current manifest
```

Migration should not simply copy every old field blindly.

---

# 50. Forward Incompatibility

An older tool may not understand a newer manifest schema.

For this reason:

> Keep the Creator, Downloader, Verifier, Repeater, and manifests from the same release set.

Mixing builds can create misleading results.

---

# 51. Manifest Generation Order

The exact internal implementation can evolve, but related state should be written in an order that preserves recoverability.

If a multi-manifest operation fails partway through, the project must be able to detect and repair the inconsistent state later.

---

# 52. Partial Manifest Commit

A partial commit occurs when one related manifest write succeeds and another fails.

Example:

```text
write Discovered Assets
      ↓
success

write Server Assets
      ↓
failure
```

The next run must not assume the operation was fully completed.

---

# 53. Why Partial Commit Detection Matters

If retry logic sees the already-written Discovered record and immediately concludes:

```text
recovery already succeeded
```

it can incorrectly mark the error fixed while Server Assets remains incomplete.

The project therefore needs explicit consistency checks and reconciliation.

---

# 54. Trusted Discovered Records

A discovered record can be considered trusted only when it satisfies the current project’s required evidence.

That can include:

- matching file bytes;
- matching source/provenance;
- expected local path;
- current schema;
- consistent manifest relationships.

A trusted discovered record is not simply:

```text
a JSON object that already exists
```

---

# 55. Recovery Idempotence

A good recovery workflow should be safe to rerun.

Conceptually:

```text
run 1 partially succeeds
      ↓
run 2 detects current state
      ↓
repairs missing side
      ↓
final state consistent
```

Rerunning should not:

- duplicate records endlessly;
- erase valid provenance;
- incorrectly mark incomplete work fixed.

---

# 56. Idempotent Manifest Regeneration

The Creator should also be safe to rerun without introducing unnecessary drift.

For unchanged valid state:

```text
rerun Creator
      ↓
same logical manifest state
```

Generated ordering or formatting may be normalized, but the semantic inventory should remain stable unless the release or repository state changed.

---

# 57. Deterministic Generation

Deterministic generated state is useful because it makes release comparisons meaningful.

If two runs use the same:

- Creator source;
- input inventory;
- preserved valid state;

then unexpected manifest differences can reveal a real issue.

---

# 58. Stable Record Ordering

Stable ordering is valuable for:

- diffing;
- release review;
- reproducibility;
- troubleshooting.

A manifest should not randomly reorder records on every run unless the schema explicitly treats order as irrelevant and the generator normalizes it consistently.

---

# 59. Duplicate Records

Duplicate logical records can create ambiguity.

The Creator should avoid writing accidental duplicates that refer to the same logical identity but disagree on:

- path;
- size;
- hash;
- provenance.

A deliberate alias is not the same as an accidental duplicate.

---

# 60. Alias vs. Duplicate

Alias:

```text
two known request identities
        ↓
intentionally map to one physical file
```

Duplicate:

```text
same logical identity appears twice
with conflicting metadata
```

The first can be valid.

The second requires investigation.

---

# 61. Conflicting SHA-256 Values

If two trusted records claim different authoritative SHA-256 values for the same exact logical asset:

```text
hash A
≠
hash B
```

that is an integrity conflict.

The project should not silently choose one.

Possible causes include:

- stale manifest;
- upstream asset changed;
- wrong alias relationship;
- migration defect;
- manual edit.

---

# 62. Conflicting Sizes

Likewise, if the same logical identity has:

```text
expected size A
≠
expected size B
```

the conflict should be resolved before the asset is treated as trusted.

---

# 63. Same Hash Across Different Logical Records

The same SHA-256 can legitimately appear across multiple logical records.

That can indicate:

```text
different URLs
      ↓
same exact physical content
```

This can support safe deduplication when the project explicitly recognizes the relationship.

---

# 64. Deduplication

The repository can avoid redundant physical copies when multiple logical records are known to refer to the same bytes.

Safe deduplication should be based on trusted inventory relationships and integrity, not just:

- filename;
- file extension;
- approximate size.

---

# 65. Manifest and Repository Portability

A complete repository backup should preserve both:

```text
physical files
```

and:

```text
manifest/inventory state
```

Copying only model files loses:

- URL mapping;
- integrity expectations;
- provenance;
- discovery state;
- server-visible identity.

For long-term preservation, keep the metadata with the assets.

---

# 66. Backup Integrity

Best backup point:

```text
Downloader complete
+
Verifier PASS
+
no unresolved recovery state
```

A backup taken at that point preserves a known-good relationship between manifests and physical files.

---

# 67. Restoring a Backup

After restoring:

```text
restore physical repository
      +
restore matching manifests/tools
      ↓
run Verifier
```

Do not assume the backup is still consistent simply because extraction or file copy succeeded.

---

# 68. Mixing Backup Generations

Avoid combining:

```text
physical files from backup A
```

with:

```text
manifests from backup B
```

unless you intentionally run the current Creator/Downloader/Verifier to reconcile the result.

Mixed-generation state can produce misleading failures.

---

# 69. Manual Manifest Editing

For normal use:

> Do not edit the manifests manually.

Manual edits can create inconsistencies between:

- logical identity;
- hash;
- size;
- physical path;
- aliases;
- Server Assets;
- Discovered Assets;
- Manifest Index.

Use the Creator and recovery workflow.

---

# 70. Developer-Level Manifest Editing

During controlled development, direct edits can be useful for testing.

If doing so:

- work on copies;
- preserve original files;
- expect Manifest Index validation to detect modifications;
- regenerate afterward;
- run targeted tests;
- run the full Verifier before trusting the repository again.

---

# 71. Manifest Integrity and JSON Formatting

Changing only whitespace or key order can still alter the file’s SHA-256.

Therefore, even a semantically equivalent manual JSON formatting change can invalidate a manifest integrity check.

This is expected.

Generated manifests should be treated as generated artifacts.

---

# 72. Newline / Encoding Stability

Manifest generation should use stable text encoding and newline behavior.

This matters because byte-level integrity checks depend on exact bytes.

The current Creator is responsible for producing the expected format consistently.

---

# 73. Manifest Reports vs. Manifests

A report file is not necessarily a trusted manifest.

Reports can summarize:

- found files;
- fixed files;
- missing files;
- repair candidates;
- recovered assets.

Do not substitute a report for the actual manifest state.

---

# 74. SHA-256 Repair Report

The project can generate SHA-256 repair-oriented data, for example a repair JSON report.

Such a report can identify assets requiring repair but does not replace:

```text
Server Assets
Discovered Assets
Manifest Index
```

It is a workflow artifact.

---

# 75. Error.txt Is Not a Manifest

Likewise:

```text
Topaz_Offline_Download_Creator_Error.txt
```

is a discovery/recovery trigger, not an authoritative manifest.

It can tell the Creator:

```text
this request needs processing
```

but not:

```text
this asset is already trusted
```

---

# 76. Manifest and Error.txt Workflow

The relationship is:

```text
Repeater
      ↓
Error.txt
      ↓
Creator recovery
      ↓
Discovered Assets
      ↓
Server Assets
      ↓
Verifier
```

Error.txt begins the process.

The manifests represent the reconciled structured state.

---

# 77. Manifest and Downloader Workflow

The Downloader consumes the current inventory to determine:

- what files should exist;
- where they should be stored;
- what sizes are expected;
- what SHA-256 values are expected;
- which sources are eligible.

Conceptually:

```text
manifest record
      ↓
Downloader action
      ↓
physical file
```

---

# 78. Manifest and Verifier Workflow

The Verifier uses the same current state to independently check:

```text
expected record
      ↕
physical file
```

and:

```text
Server Assets
      ↕
Discovered Assets
```

This prevents the Downloader from being the sole authority on whether a build succeeded.

---

# 79. Manifest and Repeater Workflow

The Repeater uses Server Assets to answer:

```text
which local file corresponds to this request?
```

Conceptually:

```text
host + path
      ↓
Server Assets lookup
      ↓
local file
      ↓
serve
```

---

# 80. Manifest and Certificate Separation

The manifests describe repository/resource state.

Certificates describe local TLS identity and trust.

They are separate layers.

A manifest cannot fix a TLS problem, and a valid certificate cannot fix a missing asset.

---

# 81. Inventory Counts and Reporting

A release can report several distinct counts:

```text
Logical Inventory Entries
Unique Physical Files
Found
Missing
Fixed
```

These should not be collapsed into one number.

Each represents a different dimension of repository state.

---

# 82. Found Count

A `Found` count usually describes assets or records located during inventory/recovery processing.

It does not necessarily mean:

```text
all found items required repair
```

or:

```text
all found items are unique physical files
```

Read the report context.

---

# 83. Fixed Count

A `Fixed` count describes items whose previously unresolved state was successfully corrected.

A correct fixed result should reflect completed remediation, not merely an attempted operation.

---

# 84. Missing Count

A missing count identifies expected state that cannot currently be satisfied by the physical repository.

It can be caused by:

- file never downloaded;
- file deleted;
- recovery incomplete;
- upstream unavailable;
- path mismatch.

---

# 85. Inventory Evolution

The repository can grow over time.

Possible causes:

- new Topaz versions;
- new model families;
- newly discovered runtime requests;
- additional aliases;
- supplemental assets;
- legacy preservation work.

The manifest system is designed to allow controlled expansion.

---

# 86. Inventory Reduction

The project should be conservative about removing previously known assets.

Reasons to preserve historical records can include:

- legacy application support;
- long-term offline preservation;
- old model availability;
- aliases still used by older versions.

Removing an entry should be a deliberate compatibility decision.

---

# 87. Current vs. Historical Assets

It can be useful to distinguish:

```text
currently requested by modern applications
```

from:

```text
preserved for historical/legacy compatibility
```

Both can remain valid repository inventory.

---

# 88. Host Families

Known host families include:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

Manifest records can preserve which host family owns or aliases a given request.

---

# 89. Application Associations

A record can also be associated with one or more application families, such as:

```text
Gigapixel
Photo AI
Video
Sharpen AI
legacy VEAI
```

This can help compatibility analysis without forcing separate physical copies of shared files.

---

# 90. Shared Assets

A shared asset can legitimately serve multiple application families.

Example:

```text
Photo AI logical record ─┐
                         ├──► shared physical model
Gigapixel logical record ─┘
```

The manifest can preserve both logical identities while storing one physical file.

---

# 91. Manifest Validation Checklist

A healthy generated manifest set should satisfy:

- [ ] Manifest Index is present.
- [ ] Expected manifest versions are recognized.
- [ ] Manifest integrity checks pass.
- [ ] Server Assets parses correctly.
- [ ] Discovered Assets parses correctly.
- [ ] Required fields are present.
- [ ] Logical identities are unique where required.
- [ ] Explicit aliases are consistent.
- [ ] Expected sizes do not conflict.
- [ ] Expected SHA-256 values do not conflict.
- [ ] Cross-manifest relationships are consistent.
- [ ] Local paths resolve correctly.
- [ ] No unresolved partial recovery state is being treated as complete.

---

# 92. Repository Consistency Checklist

For each expected asset:

- [ ] Logical identity is known.
- [ ] Local path is defined.
- [ ] Physical file exists where required.
- [ ] Expected size matches where available.
- [ ] Authoritative SHA-256 matches where available.
- [ ] Alias relationship is explicit if shared.
- [ ] Recovery provenance exists for discovered assets.
- [ ] Server/discovery state agrees where required.

---

# 93. Recovery Consistency Checklist

For a recovered asset:

- [ ] Original request is preserved.
- [ ] Approved recovery source is known.
- [ ] HTTP/HTTPS alias relationship is recorded if applicable.
- [ ] File size is recorded.
- [ ] SHA-256 is recorded.
- [ ] Discovered Assets contains the record.
- [ ] Server Assets contains the reconciled serving record.
- [ ] Manifest Index reflects current generated state.
- [ ] Verifier passes.
- [ ] Error.txt state is cleared/marked fixed only after complete success.

---

# 94. Upgrade Consistency Checklist

After a Creator upgrade:

- [ ] Current schema version is generated.
- [ ] Previous valid discoveries are preserved.
- [ ] Server Assets migrated correctly.
- [ ] Discovered Assets migrated correctly.
- [ ] Aliases remain intact.
- [ ] Provenance remains intact.
- [ ] Manifest Index reflects the new generated state.
- [ ] Downloader completes.
- [ ] Verifier passes.
- [ ] Repeater serves known assets correctly.

---

# 95. Troubleshooting: Manifest Rejected

Possible causes:

- stale file;
- manual edit;
- partial Creator generation;
- wrong release;
- corrupted file;
- unexpected replacement;
- incompatible backup.

Preferred response:

```text
preserve evidence
      ↓
regenerate with matching Creator
      ↓
run Downloader if required
      ↓
run Verifier
```

---

# 96. Troubleshooting: Server Assets Missing Recovered Record

If Discovered Assets contains a valid record but Server Assets does not:

- preserve both manifests;
- preserve Error.txt if related;
- rerun the current Creator;
- allow reconciliation to complete;
- rerun Verifier.

Do not simply copy the record manually unless performing controlled development.

---

# 97. Troubleshooting: Discovered Assets Missing

If a recovered asset exists physically and appears in Server Assets but expected discovery provenance is absent:

- confirm whether the asset was originally authoritative or discovered;
- inspect migration/recovery output;
- rerun Creator reconciliation;
- verify current schema expectations.

The correct state depends on the asset’s origin.

---

# 98. Troubleshooting: Duplicate Records

Investigate whether they are:

```text
intentional aliases
```

or:

```text
accidental duplicate identities
```

Compare:

- hostname;
- URL;
- path;
- SHA-256;
- size;
- provenance.

Do not delete one solely because the filenames match.

---

# 99. Troubleshooting: Conflicting Hashes

If two records for the same logical identity disagree:

1. preserve both records;
2. verify the physical file;
3. identify the authoritative source of the expected hash;
4. check migration history;
5. check alias mapping;
6. regenerate/reconcile only after the cause is understood.

Do not choose whichever hash matches the current file without establishing trust.

---

# 100. Troubleshooting: Physical File Exists but Verifier Says Missing

Possible causes:

- wrong local path;
- case sensitivity;
- filename mismatch;
- manifest from another build;
- alias points elsewhere;
- file stored under wrong host directory.

Use the manifest mapping to identify the expected exact path.

---

# 101. Troubleshooting: Too Many Physical Files

If storage contains more files than the current inventory expects:

- look for old-release artifacts;
- stale partials;
- manual copies;
- retired models;
- unknown files.

Do not delete them until you determine whether they are needed for legacy compatibility.

---

# 102. Troubleshooting: Too Few Physical Files

If the physical count is lower than expected:

- run Downloader;
- inspect missing report;
- confirm aliases are not being miscounted;
- confirm unique physical-file count rather than logical-entry count.

---

# 103. Troubleshooting: Manifest Diff After Rerun

Some differences are expected if:

- inventory changed;
- new assets were recovered;
- schema changed;
- provenance changed.

Unexpected differences with unchanged inputs should be investigated.

Stable generation is useful for release auditing.

---

# 104. Manifest Security / Integrity Principles

The manifest system follows several principles.

## Principle 1

```text
Valid JSON is not automatically trusted JSON.
```

## Principle 2

```text
Authenticate the same bytes that are parsed.
```

## Principle 3

```text
Observed requests are not automatically server assets.
```

## Principle 4

```text
Logical identity is richer than filename.
```

## Principle 5

```text
Alias relationships must be explicit.
```

## Principle 6

```text
Recovered state must be reconciled across required manifests.
```

## Principle 7

```text
Manifest state and physical file state must agree.
```

## Principle 8

```text
Reports and Error.txt do not replace trusted manifests.
```

---

# 105. Manifest State Machine

A simplified recovered-asset state model:

```text
                  ┌─────────────────┐
                  │ Unknown Request │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Error/Discovery │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Recover Candidate│
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Validate / Hash │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │Discovered Assets│
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │  Server Assets  │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Reconciliation  │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │    Verifier     │
                  └────────┬────────┘
                           │
                           ▼
                         PASS
```

---

# 106. Manifest System in the Full Project

```text
Creator
   ↓
generates/reconciles manifests
   ↓
Downloader
   ↓
uses inventory to acquire files
   ↓
Verifier
   ↓
checks manifests + physical files
   ↓
Repeater
   ↓
uses Server Assets to serve requests
   ↓
unknown request
   ↓
Error.txt
   ↓
Creator recovery
   ↓
Discovered Assets + Server Assets
```

The manifest system is therefore the structured state layer connecting every major component.

---

# 107. Responsibility Summary

| Area | Manifest / Inventory Responsibility |
| --- | --- |
| **Manifest Index** | Anchor expected generated manifest state |
| **Server Assets** | Describe server-visible known resources |
| **Discovered Assets** | Preserve trusted runtime discoveries and recovery state |
| **Logical identity** | Distinguish request/asset identities |
| **Physical mapping** | Map logical records to repository files |
| **Expected size** | Provide byte-count integrity metadata |
| **Expected SHA-256** | Provide cryptographic integrity metadata where authoritative |
| **Aliases** | Preserve explicit alternate request identities |
| **Provenance** | Record where recovered assets came from |
| **Migration** | Carry valid previous state forward |
| **Reconciliation** | Ensure related manifests agree |
| **Reporting support** | Enable accurate found/missing/fixed accounting |

---

# 108. Where to Go Next

The next page documents how runtime discoveries, `Error.txt`, trusted recovery sources, and manifest reconciliation work together:

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**

Related pages:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Directory Structure](Directory-Structure)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[9. Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**

## Next Page

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
