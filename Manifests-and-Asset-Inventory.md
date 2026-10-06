# Manifests & Asset Inventory

> How the project represents frozen authority, selected requirements, dynamic discovery, server-visible assets, repair state, and collision/probing knowledge.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Why Manifests Exist

The repository needs durable answers to questions that filenames cannot provide: expected size/hash, owning URL, logical aliases, application/version membership, dynamic provenance, and which support assets may be served.

# 3. Main State Classes

| State | Role |
| --- | --- |
| Manifest Index + V2 snapshots | Frozen Build 263 authority |
| Install Selection v3 | Active optional application groups |
| Discovered Inventory | Dynamic model/package-like resources |
| Discovered Assets | Dynamic support/static resources |
| Server Assets | Explicit server-visible support ownership |
| SHA Repair | Authenticated primary-failure repair request |
| Destination/Probing Collisions | Deterministic mapping/alternate-route knowledge |
| Error.txt | Operational unresolved/fixed report state |

# 4. Frozen V2 Inventory

Build 263 contains **13 pinned snapshot manifests**. The Manifest Index authenticates the expected snapshot list and payload identities.

Strict frozen totals:

```text
3,245 logical entries
3,072 unique physical files
358.71 GiB known logical
319.18 GiB known unique physical
```

# 5. Overall Static Inventory

One retained Video AI 7.1.5 captured package path lacks authoritative size/SHA-256 metadata. Including that preserved path gives:

```text
3,246 logical entries
3,073 physical paths
```

It contributes no fabricated bytes to the known-size totals.

# 6. Snapshot Coverage

The frozen set represents current/legacy Gigapixel, Photo/Photo AI, Video/Video AI, Sharpen AI, Raw Models, and associated preserved package inventories.

Notable Build 263 additions are Video 1.7.1, Gigapixel 5.5.2, and Video AI 3.1.8 OpenVINO + ONNX GPU.

# 7. Logical vs. Physical Identity

A logical entry carries request/inventory identity. Physical records are deduplicated by destination and integrity.

Two URLs can share one physical file when their expected size/SHA-256 agree; two files with the same basename are not automatically the same asset.

# 8. Manifest Index Authority

The Manifest Index pins the frozen snapshot set. It is not a journal for runtime recovery.

```text
runtime discovery never rewrites frozen V2 snapshots/index
```

Dynamic state lives in separate mutable manifests with their own canonical checksums and validation.

# 9. Install Selection v3

The current profile is stored under:

```text
TopazServer/Config/Topaz_Offline_Download_Creator_Install_Selection.json
```

Current schema v3 includes `selection_payload_sha256`. Selection controls active physical requirements but does not alter the frozen reference inventory.

# 10. Dynamic Inventory

`Topaz_Offline_Download_Creator_Discovered_Inventory.v2.json` stores approved recovered model/package-like resources with established size, SHA-256, path, and provenance.

Records must remain compatible with frozen ownership and cannot create conflicting integrity for an existing physical destination.

# 11. Dynamic Assets and Server Assets

`Discovered Assets` stores recovered support/static content. `Server Assets` separately describes support files that the Repeater may expose.

A support recovery is not complete when only one side has been written; rerun reconciliation repairs valid one-sided durable state.

# 12. SHA Repair Schema 3

`Topaz_Offline_Download_Creator_SHA256_Repair.json` contains primary frozen inventory failures suitable for Downloader repair.

Build 263 schema 3 binds the repair request to build/inventory/failure-payload identity so stale or edited repair lists fail validation.

# 13. Probing Collisions

`Topaz_Offline_Download_Creator_Probing_Collisions.txt` is deterministic Config data describing approved alternate retrieval relationships for known authoritative assets.

It is **not** a manifest that authorizes new bytes. Any successful alternate must still satisfy the frozen expected identity.

# 14. Destination Collisions

The destination-collision report records cases where logical sources converge on a physical destination and need explicit integrity/ownership reasoning. It exists to make deduplication decisions visible rather than silently flattening filenames.

# 15. Error.txt

Error.txt is an operational bridge between runtime observation, Verifier failure reporting, and Creator recovery. It is bounded, parsed narrowly, and uses explicit statuses such as unresolved URL, `REPORTED-FIXED`, `REPORTED-REJECTED`, and selection-related state.

It is not a frozen trust database.

# 16. Canonical Payload Hashing

Mutable and frozen JSON payloads use deterministic serialization for checksum validation. Canonical payload hashes detect changes to structured state without relying on whitespace or object-order accidents.

# 17. Cross-Manifest Rules

Validation enforces relationships such as:

- one physical path cannot carry conflicting integrity;
- dynamic Inventory/Assets classification cannot silently flip;
- stronger frozen/base ownership takes precedence over stale dynamic duplication;
- selected manifests must exist in the authenticated frozen set;
- Server Assets must remain compatible with discovered/support state.

# 18. What to Back Up

Back up the entire `TopazServer/` tree plus the matching Creator, not only `Mirror/`. The files explain the bytes; the manifests, selection, provenance, and certificate/recovery history explain how the environment is reconstructed.

# 19. Related Pages

See **[Integrity & Trust Model](Integrity-and-Trust-Model)** for trust interpretation and **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)** for how mutable records are created.

## Previous Page

**[9. Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**

## Next Page

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
