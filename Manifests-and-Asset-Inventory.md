# Manifests & Asset Inventory

> The **Manifests & Asset Inventory** subsystem describes the resources known by the **Topaz Offline Download Server**, their integrity metadata, their physical repository relationships, and the persistent state learned through runtime recovery.

These files are operational project state.

They are consumed by the **Creator**, **Downloader**, **SHA-256 Verifier**, and **Server Repeater**.

For the broader trust rules, see **[Integrity & Trust Model](Integrity-and-Trust-Model)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The current manifest architecture separates frozen reference inventory from mutable runtime-discovery state.

That separation is intentional.

---

# 2. Why the Project Uses Manifests

The repository is more than a directory containing files.

The project also needs structured information describing:

- what logical resources are known;
- which URLs refer to them;
- where those resources belong in the Mirror;
- expected file size;
- expected SHA-256;
- which logical routes share one physical file;
- which application/version snapshot owns a record;
- what the Repeater may serve;
- what was discovered later;
- what source established recovered state;
- what state must survive Creator reruns;
- what the Verifier must independently confirm.

Conceptually:

```text
physical repository
       +
inventory / manifest state
       =
usable offline repository
```

---

# 3. Five Main Manifest / Inventory Roles

The current project has five major classes of repository metadata:

```text
Frozen Snapshot Manifests
Manifest Index
Server Assets
Discovered Inventory
Discovered Assets
```

They are related but not interchangeable.

---

# 4. High-Level Relationship

```text
                    Manifest Index
                         │
                         ▼
                Frozen Snapshots
                         │
                         ▼
                Frozen Inventory
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
      Installation Selection   Physical Mirror
              │                     ▲
              ▼                     │
       Active Requirements           │
                                     │
          Discovered Inventory ──────┤
                                     │
          Discovered Assets ─────────┤
                                     │
             Server Assets ──────────┘
```

The frozen snapshots establish the preserved reference inventory.

Dynamic manifests extend or describe runtime state without rewriting those frozen snapshots.

---

# 5. Current Frozen Inventory Summary

The current frozen Build 262 inventory contains:

```text
Snapshot Manifests          : 11
Logical Inventory Entries   : 1099
Known Logical Inventory Size: 229.91 GB
Unique Physical Files       : 927
Known Unique Physical Size  : 197.20 GB
```

Dynamic discovered inventory is added separately when present.

The current Creator calculates the live totals at runtime.

---

# 6. Logical vs. Physical Inventory

The project intentionally tracks logical and physical counts separately.

Example:

```text
logical URL A ─┐
               ├──► physical file X
logical URL B ─┘
```

Therefore:

```text
logical inventory entries
      ≠
unique physical files
```

The current frozen state contains:

```text
1099 logical entries
927 unique physical files
```

The difference represents explicit shared physical relationships, not missing files.

---

# 7. Same Filename Is Not Enough

Two resources are not considered identical merely because their filenames match.

Relevant identity can include:

```text
URL
hostname
path
relative Mirror path
size
SHA-256
snapshot membership
source/provenance
```

Therefore:

```text
same filename
      ≠
same logical asset
```

and:

```text
same bytes
      ≠
same route identity
```

---

# 8. Manifests Directory

Current manifest/state files are stored beneath the generated:

```text
Manifests/
```

directory.

Important current filenames include:

```text
Topaz_Offline_Download_Creator_Manifest_Index.v2.json
Topaz_Offline_Download_Creator_Server_Assets_Manifest.json
Topaz_Offline_Download_Creator_Discovered_Inventory.v2.json
Topaz_Offline_Download_Creator_Discovered_Assets.v2.json
Topaz_Offline_Download_Creator_Install_Selection.json
Topaz_Offline_Download_Creator_SHA256_Repair.json
```

Not every file in this directory has the same trust role.

---

# 9. Frozen Snapshot Manifests

Frozen snapshot manifests describe the preserved application/version inventories built into the current Creator.

The current snapshot schema is:

```text
topaz-offline-snapshot-manifest-v2
```

with:

```text
manifest_format: 2
hash_algorithm : SHA256
```

Each snapshot represents a captured inventory group rather than mutable runtime recovery state.

---

# 10. Current Snapshot Families

The frozen inventory currently includes application/resource groups associated with:

- Gigapixel 1.3.1;
- Gigapixel 8.4.4;
- Photo 1.6.1;
- Photo AI 4.0.1;
- Video 1.6.1;
- Video 1.7.0;
- Sharpen AI 4.1.0;
- Raw Models;
- Video AI 7.1.5 supplemental packages;
- Video 1.6.1 supplemental packages;
- Starlight 2.5 supplemental inventory.

For version details, see **[Supported Applications & Versions](Supported-Applications-and-Versions)**.

---

# 11. Snapshot Records

A normal frozen record contains information conceptually equivalent to:

```json
{
  "url": "https://host/path/file",
  "relative_path": "path/file",
  "size_bytes": 123456,
  "sha256": "..."
}
```

The exact schema can contain additional snapshot/source metadata.

The important relationship is:

```text
logical URL
+
Mirror-relative path
+
expected size
+
expected SHA-256
```

---

# 12. URL and Mirror Path Must Agree

For a frozen V2 record, the URL path must correspond to the expected Mirror-relative path.

Conceptually:

```text
https://host/a/b/file.tz3
               │
               ▼
Mirror/a/b/file.tz3
```

A manifest record whose URL path and expected relative path disagree is rejected.

This protects against a record describing one network identity while silently installing somewhere unrelated.

---

# 13. Snapshot File-List Checksum

Each frozen snapshot contains a SHA-256 over its canonical file-record list.

Conceptually:

```text
files[]
   ↓
canonical JSON
   ↓
SHA-256
   ↓
files_payload_sha256
```

The Manifest Index also carries the corresponding expected snapshot payload checksum.

The snapshot and index must agree.

---

# 14. Snapshot Counts

Each snapshot records aggregate metadata such as:

```text
logical_entries
unique_physical_files
expected_total_size_bytes
```

Those stored values are recalculated and checked.

The project does not accept a snapshot merely because its individual records parse.

---

# 15. Cross-Snapshot Physical Integrity

Different snapshots can legitimately refer to the same Mirror-relative physical file.

When that occurs, the integrity metadata must agree.

Valid:

```text
Snapshot A
path X
size S
hash H

Snapshot B
path X
size S
hash H
```

Invalid:

```text
Snapshot A
path X
size/hash A

Snapshot B
path X
different size/hash B
```

Conflicting byte identity for one physical destination is rejected.

---

# 16. Host Aliases

Several logical URLs can intentionally refer to one physical path.

The Manifest Index tracks aggregate alias relationships such as approved host-alias paths.

These aliases remain logical references.

They do not create duplicate physical files merely to preserve different URLs.

---

# 17. Manifest Index

The current Manifest Index filename is:

```text
Topaz_Offline_Download_Creator_Manifest_Index.v2.json
```

Its schema is:

```text
topaz-offline-manifest-index-v2
```

and its manifest format is:

```text
2
```

The index anchors the frozen snapshot set.

---

# 18. Manifest Index Responsibilities

The Manifest Index describes and validates aggregate frozen state such as:

- expected snapshot list;
- manifest count;
- snapshot identity;
- per-snapshot payload SHA-256;
- per-snapshot logical counts;
- per-snapshot physical counts;
- complete physical inventory checksum;
- logical inventory total;
- physical-file total;
- logical byte total;
- physical byte total;
- repeated logical-path/reference counts;
- approved host-alias counts.

It is more than a filename list.

---

# 19. Manifest-List Checksum

The ordered/indexed snapshot list has its own canonical SHA-256.

Conceptually:

```text
Manifest Index.manifests[]
        ↓
canonical representation
        ↓
SHA-256
        ↓
manifests_payload_sha256
```

This detects unexpected changes to the snapshot list itself.

---

# 20. Physical Inventory Checksum

The complete deduplicated physical inventory also has a canonical SHA-256.

Conceptually:

```text
all frozen logical records
        ↓
deduplicate by physical path
        ↓
validate size/hash agreement
        ↓
canonical physical record list
        ↓
SHA-256
```

This binds the aggregate physical inventory to the expected current build.

---

# 21. Frozen Inventory Is Pinned

The generated Verifier pins:

- the Manifest Index bytes;
- each frozen index-listed snapshot's bytes.

Therefore:

```text
frozen index/snapshot state
=
generation-time pinned state
```

This is intentionally different from dynamic discovery state.

---

# 22. Validated Bytes Must Be Consumed

A critical rule is:

```text
manifest bytes validated
        =
manifest bytes parsed
```

The Verifier does not intentionally validate one manifest object and then reopen a mutable pathname and trust whatever now occupies it.

This protects the frozen manifest trust boundary from check/use replacement.

---

# 23. Dynamic Manifests Are Not Frozen Snapshots

The following files are deliberately **not** pinned as immutable frozen snapshots:

```text
Discovered Inventory
Discovered Assets
```

They can legitimately change after runtime recovery.

They are instead validated through their own:

- schema;
- schema version;
- path policy;
- count fields;
- canonical payload checksum;
- record normalization;
- provenance rules.

This allows recovery without weakening frozen inventory integrity.

---

# 24. Server Assets

Current filename:

```text
Topaz_Offline_Download_Creator_Server_Assets_Manifest.json
```

Server Assets describes explicit resources available to the serving architecture.

Its purpose is different from the frozen model snapshot inventory.

---

# 25. Server Assets Role

Server Assets can contain:

- generated embedded support assets;
- explicit support/static resources;
- recovered support resources;
- route source information;
- local relative path;
- size;
- SHA-256;
- source URL/provenance.

It helps the Repeater answer:

> Which approved local resource corresponds to this request?

---

# 26. Server Assets Schema State

The current Server Assets manifest includes fields such as:

```text
schema_version
creator_version
creator_build
mirror_relative_root
hash_algorithm
asset_count
records_payload_sha256
files
```

The current schema version is:

```text
1
```

The expected mirror root is:

```text
Mirror
```

and the hash algorithm is:

```text
SHA256
```

---

# 27. Server Assets Payload Checksum

The `files` records are canonicalized and protected by:

```text
records_payload_sha256
```

The stored:

```text
asset_count
```

must also match the number of records.

A structurally parseable Server Assets JSON document is not accepted when its payload checksum or count is inconsistent.

---

# 28. Server Assets Is Rebuilt and Reconciled

The Creator does not simply reuse every record from the previous Server Assets file.

During rebuild it can combine:

```text
current embedded support
+
valid surviving dynamic support
+
current Discovered Assets
```

while pruning state that is now owned elsewhere.

---

# 29. Ownership Precedence

A dynamic Server Assets record should not survive when its physical destination is now owned by stronger current project state such as:

```text
embedded baseline
frozen V2 inventory
Discovered Inventory
```

This prevents stale recovery provenance from overriding the current inventory owner.

---

# 30. Discovered Inventory

Current filename:

```text
Topaz_Offline_Download_Creator_Discovered_Inventory.v2.json
```

Schema:

```text
topaz-offline-discovered-inventory-v2
```

Schema version:

```text
2
```

This manifest stores recovered model/package inventory not already owned by the frozen/base inventory.

---

# 31. What Belongs in Discovered Inventory

Discovered Inventory is intended for runtime-learned inventory-like resources such as model/package files that were not part of the original frozen snapshot set.

A record can preserve:

- Mirror-relative path;
- size;
- SHA-256;
- primary source URL;
- additional source aliases;
- source classification;
- recovery provenance.

The exact record structure is generated and normalized by the Creator.

---

# 32. Discovered Inventory Count Semantics

Current Discovered Inventory tracks:

```text
logical_entries
unique_physical_files
```

For current normalized records:

```text
one discovered physical path
=
one discovered inventory entry
```

Additional source URLs are provenance/route aliases for that physical record.

They do not inflate the current logical inventory count.

---

# 33. Accepted Discovered Inventory Types

The Creator applies a controlled extension/resource policy to Discovered Inventory.

The accepted extension list is persisted and validated as part of the discovered-inventory schema.

This prevents arbitrary support/static content from silently being classified as model/package inventory.

---

# 34. Discovered Inventory Promotion

If a later Creator build incorporates a previously discovered physical path into the frozen/base inventory:

```text
Discovered Inventory
        ↓
now owned by frozen inventory
        ↓
remove duplicate side record
```

The frozen/base inventory becomes the stronger owner.

This prevents the same physical path from remaining duplicated across frozen and discovered inventory roles.

---

# 35. Discovered Assets

Current filename:

```text
Topaz_Offline_Download_Creator_Discovered_Assets.v2.json
```

Schema:

```text
topaz-offline-discovered-assets-v2
```

Schema version:

```text
2
```

This manifest stores recovered support/static assets rather than model/package inventory.

---

# 36. What Belongs in Discovered Assets

Typical Discovered Assets state can describe:

- recovered support text;
- static resources;
- XML/JSON/support files;
- other approved runtime-discovered server assets.

This role remains separate from Discovered Inventory so model/package accounting is not mixed with support/static serving state.

---

# 37. Discovered Assets Count Semantics

Discovered Assets uses:

```text
asset_count
```

rather than the model/package inventory count fields.

The stored count must match the number of normalized asset records.

---

# 38. Discovered Manifest Payload Checksums

Both discovered manifests store:

```text
records_payload_sha256
```

over a canonical representation of their `files` records.

On load:

```text
read records
      ↓
canonicalize
      ↓
calculate SHA-256
      ↓
compare with records_payload_sha256
```

A mismatch rejects the manifest.

---

# 39. Discovery Partition Rule

One physical path must not simultaneously belong to:

```text
Discovered Inventory
```

and:

```text
Discovered Assets
```

The Creator checks for cross-manifest path overlap.

If an overlap exists:

```text
FAIL
```

rather than guessing which side owns the file.

---

# 40. Discovery Provenance Rule

Current trusted discovered state requires an authenticated acceptable source relationship.

Legacy discovery state whose trust was established only through an unauthenticated HTTP acquisition is not allowed to become normal trusted runtime state.

A record that also has an independently established acceptable HTTPS source can retain an HTTP alias relationship where policy permits.

The acquisition authority remains distinct from the alias.

---

# 41. Dynamic State Can Be Absent

If a discovered side has no records, its manifest does not need to exist merely to contain an empty array.

Conceptually:

```text
no discovered records
      ↓
no discovered side manifest required
```

The Creator and generated tools treat absence of optional empty dynamic state differently from corruption of a manifest that should contain records.

---

# 42. Discovered State Survives Reruns

Valid discovered state is persistent.

A normal Creator rerun should not erase it merely because it was not part of the original embedded snapshots.

The expected lifecycle is:

```text
runtime discovery
      ↓
validated recovery
      ↓
discovered manifest
      ↓
future Creator rerun
      ↓
validate / migrate / reconcile
      ↓
preserve if still valid
```

---

# 43. Discovered Assets and Server Assets Must Agree

A support asset represented in Discovered Assets can also require a corresponding Server Assets relationship.

Conceptually:

```text
Discovered Assets
        ↓
validated support identity/provenance
        ↓
Server Assets
        ↓
serving relationship
```

The Verifier checks these relationships.

A record surviving on only one required side is incomplete state.

---

# 44. Recovery Is Not a Multi-File Transaction

A recovery can update:

```text
physical file
Discovered Inventory / Assets
Server Assets
Manifest Index or generated state
Error.txt/report state
```

These are separate filesystem operations.

Therefore:

```text
one write succeeded
      ≠
whole recovery committed
```

The Creator uses reconciliation on future runs to repair partial state.

---

# 45. Per-File Atomic Staging

Manifest writers use staged temporary files and replacement for important generated JSON state.

Conceptually:

```text
create stage
      ↓
write complete JSON
      ↓
flush
      ↓
replace destination
```

This protects one manifest replacement from being published as a partially written JSON file.

It is not a transaction across several different manifest files.

---

# 46. Installation Selection

Current filename:

```text
Topaz_Offline_Download_Creator_Install_Selection.json
```

Schema:

```text
topaz-offline-install-selection-v1
```

Schema version:

```text
1
```

This file is stored beside manifest state but has a different role.

It does **not** redefine the frozen inventory.

---

# 47. What Installation Selection Does

The selection profile determines which optional frozen application/version groups are active.

Conceptually:

```text
complete frozen inventory
        ↓
validated install selection
        ↓
active snapshot subset
        ↓
Downloader / Verifier
```

The complete frozen inventory is still authenticated first.

---

# 48. Mandatory Selection State

Current selection requires:

```text
Raw Models = enabled
```

and mandatory dynamic project state remains enabled for:

```text
Error.txt recovery
Discovered Inventory
Discovered Assets
```

These cannot be disabled as ordinary optional application groups.

---

# 49. Selection Does Not Delete Inventory

If an application/version is not selected:

```text
not active requirement
```

does not mean:

```text
remove its frozen manifest
```

or:

```text
delete its already-preserved physical files
```

The selection controls active requirements, not historical/reference inventory ownership.

---

# 50. Missing Selection Compatibility

Generated consumers retain a compatibility fallback for installations that predate the selection file.

If the selection file does not exist:

```text
historical full-install profile
```

can be used.

If the file exists but is malformed or unsafe, it is rejected rather than silently replaced with guessed values.

---

# 51. SHA-256 Repair State

Current filename:

```text
Topaz_Offline_Download_Creator_SHA256_Repair.json
```

This is operational repair state, not a normal inventory manifest.

It tells the Downloader which actionable primary inventory failures were reported by the Verifier.

The repair file is tied to the current build/inventory identity.

---

# 52. Repair State Is Not Inventory Authority

A repair request does not become a new source of expected SHA-256 values.

Conceptually:

```text
trusted inventory
      ↓
Verifier detects mismatch
      ↓
repair request references trusted expectation
```

not:

```text
repair file invents new expected integrity
```

---

# 53. Error.txt Is Not a Manifest

The runtime bridge:

```text
Topaz_Offline_Download_Creator_Error.txt
```

records approved unresolved runtime requests.

It is operational evidence.

It is not:

- frozen inventory;
- Server Assets;
- Discovered Inventory;
- Discovered Assets;
- Manifest Index.

The Creator decides whether an Error.txt observation can be converted into validated persistent state.

---

# 54. Destination Collision Report Is Not a Manifest

The generated destination-collision report is an audit/report artifact.

It helps identify logical routes that converge on a physical destination.

It does not itself authorize:

- deduplication;
- serving;
- expected SHA-256;
- recovery.

The authoritative relationship remains in the generated inventory/manifests.

---

# 55. Manifest Index vs. Dynamic State

A useful distinction is:

```text
Manifest Index
      ↓
pins frozen snapshots
```

while:

```text
dynamic manifests
      ↓
change through validated recovery/reconciliation
```

The dynamic files are intentionally excluded from the frozen snapshot pin set.

Otherwise a legitimate recovery update would invalidate the generated Verifier merely because discovered state changed.

---

# 56. Current Live Inventory Accounting

The Creator calculates current live totals as:

```text
frozen logical inventory
+
Discovered Inventory entries
```

and:

```text
frozen unique physical files
+
Discovered Inventory physical files
```

Discovered Assets are reported separately because they are support/server assets rather than model/package inventory.

---

# 57. Server Asset Counts Are Separate

Server Assets maintains its own:

```text
asset_count
```

because it describes server-visible support resources, not the selected/frozen model inventory count.

This is why these values should not be added together casually:

```text
Logical Inventory Entries
Server Asset Files
Discovered Asset Files
```

They describe different roles.

---

# 58. Authoritative Size and SHA-256

Frozen records require valid expected:

```text
size_bytes
SHA-256
```

under the current V2 snapshot model.

For discovered state, the project records validated/measured size and SHA-256 as part of the recovered identity.

The wording matters:

```text
preexisting authoritative SHA-256
```

and:

```text
SHA-256 measured from recovered bytes
```

are both useful, but they are not historically the same source of evidence.

---

# 59. Source URLs Are Provenance and Route State

A recovered record can contain:

```text
source_url
```

and, where needed:

```text
source_urls
```

Multiple source URLs can describe acceptable aliases/provenance for one physical recovered object.

They do not automatically create several physical inventory entries.

---

# 60. Manifest Migration

New Creator releases can change:

- schema handling;
- validation requirements;
- frozen inventory;
- route ownership;
- recovery fields;
- selection behavior.

Migration should preserve valid learned state while applying current rules.

Conceptually:

```text
old valid state
      +
current Creator rules
      ↓
validate
      ↓
normalize
      ↓
prune stale ownership
      ↓
reconcile
      ↓
current state
```

---

# 61. Promotion Into Frozen Inventory

A future Creator can incorporate a previously discovered resource into the frozen/base inventory.

When this happens:

```text
dynamic side ownership
      ↓
frozen ownership established
      ↓
stale duplicate dynamic ownership removed
```

This prevents two competing authorities for one physical path.

---

# 62. Invalid Previous Server Assets

When prior Server Assets state fails its schema/count/payload validation, it is not trusted merely because it came from an earlier Creator run.

Invalid prior dynamic provenance is ignored/rejected and current state is rebuilt from stronger valid sources.

This prevents corrupted historical state from becoming current serving authority.

---

# 63. Reconciliation of Interrupted Support Recovery

Authenticated Discovered Assets are re-imported into Server Assets during rebuild where appropriate.

This is important when an earlier recovery was interrupted after:

```text
Discovered Assets write
```

but before:

```text
Server Assets write
```

The later Creator run can restore the missing serving relationship instead of treating the one-sided state as permanently fixed.

---

# 64. Verifier Manifest Responsibilities

The Verifier:

1. authenticates the pinned Manifest Index;
2. authenticates the complete frozen snapshot set;
3. validates aggregate frozen counts/checksums;
4. loads the active install selection;
5. derives selected physical requirements;
6. validates Discovered Inventory;
7. validates Discovered Assets;
8. validates Server Assets;
9. checks cross-manifest relationships;
10. validates required physical files.

This is why a Verifier failure can represent metadata inconsistency even when every visible model file appears to exist.

---

# 65. Downloader Manifest Responsibilities

The Downloader consumes generated inventory state to determine:

- what selected physical files are required;
- where they belong;
- expected size;
- expected SHA-256;
- recovery/discovered requirements;
- repair targets.

It does not invent expected integrity from the bytes it happens to download.

---

# 66. Repeater Manifest Responsibilities

The Repeater uses generated route and Server Asset state to decide what can be served.

It does not use:

```text
scan Mirror
      ↓
publish everything
```

as its authorization model.

Manifest/route ownership remains explicit.

---

# 67. Manual Editing

Normal users should avoid manually editing:

- Manifest Index;
- frozen snapshot manifests;
- Server Assets;
- Discovered Inventory;
- Discovered Assets;
- Install Selection;
- SHA-256 Repair state.

A syntactically valid JSON edit can still invalidate:

- payload checksums;
- aggregate counts;
- provenance;
- cross-manifest ownership;
- frozen pinning;
- selected inventory behavior.

Use the Creator to regenerate or reconcile state.

---

# 68. Backup Requirements

A preservation backup should include:

- physical Mirror files;
- frozen snapshot manifests;
- Manifest Index;
- Server Assets;
- Discovered Inventory;
- Discovered Assets;
- install-selection state;
- current Creator;
- generated Downloader;
- generated Verifier;
- generated Repeater;
- relevant recovery/report state.

Backing up only the physical files loses important identity and provenance information.

---

# 69. Strong Backup Point

Recommended:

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

At that point the physical repository and its metadata have been checked together.

---

# 70. Restore Workflow

After restoring a preserved repository:

```text
restore files + manifest state
        ↓
run matching/current Creator
        ↓
migrate / reconcile
        ↓
run Downloader if required
        ↓
run Verifier
        ↓
server test
```

Do not assume a file-copy operation alone proves that all manifest relationships survived intact.

---

# 71. Manifest Failure Classes

## Frozen snapshot failure

Examples:

```text
snapshot bytes changed
index checksum mismatch
aggregate count mismatch
cross-snapshot physical conflict
```

Response:

```text
restore/regenerate matching Creator state
```

## Dynamic manifest failure

Examples:

```text
payload checksum mismatch
invalid schema
duplicate path
bad provenance
one-sided discovery/server state
```

Response:

```text
Creator reconciliation / recovery
```

## Physical file failure

Examples:

```text
missing selected file
size mismatch
SHA-256 mismatch
```

Response:

```text
Downloader
      ↓
Verifier
```

---

# 72. Do Not Repair Metadata by Changing the Expected Hash

If a physical file does not match the frozen expected SHA-256:

```text
current bytes
      ≠
expected inventory bytes
```

The normal response is to repair the physical file.

Do not modify the frozen digest merely to make the current file pass.

That would reverse the trust relationship.

---

# 73. Do Not Promote Unknown Requests Manually

An Error.txt URL should not be copied directly into a manifest merely because it looks plausible.

The recovery workflow establishes:

- request eligibility;
- acceptable source;
- physical path;
- byte identity;
- provenance;
- manifest partition;
- serving relationship.

Manual promotion bypasses those checks.

---

# 74. Inventory Principles

```text
Frozen reference state stays frozen.
```

```text
Dynamic recovery state stays separately mutable.
```

```text
Selection changes active requirements, not frozen authority.
```

```text
Logical routes and physical files are counted separately.
```

```text
One physical path cannot have conflicting byte identity.
```

```text
Discovered Inventory and Discovered Assets cannot own the same path.
```

```text
Server Assets does not override stronger frozen/discovered ownership.
```

```text
Payload checksums protect manifest record sets.
```

```text
A parseable JSON file is not automatically trusted state.
```

---

# 75. Responsibility Summary

| State | Primary role |
| --- | --- |
| **Frozen Snapshot Manifests** | Preserve application/version reference inventory |
| **Manifest Index** | Anchor and summarize the frozen snapshot set |
| **Server Assets** | Describe explicit server-visible support/resource state |
| **Discovered Inventory** | Preserve recovered model/package inventory |
| **Discovered Assets** | Preserve recovered support/static asset state |
| **Install Selection** | Define active optional frozen requirements |
| **SHA-256 Repair** | Carry actionable Verifier repair requests to the Downloader |
| **Error.txt** | Record approved unresolved runtime observations |
| **Destination Collision Report** | Audit logical routes sharing physical destinations |

---

# 76. Where to Go Next

The next page documents how unresolved runtime requests are converted into validated discovered state:

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**

Related pages:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Directory Structure](Directory-Structure)**
- **[Testing & Self-Test](Testing-and-Self-Test)**

---

## Previous Page

**[9. Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**

## Next Page

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
