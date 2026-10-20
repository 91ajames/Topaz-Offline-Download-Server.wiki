# Manifests & Asset Inventory

Manifest files describe **which resource is expected, where it belongs, what bytes are trusted, and which application/version owns it**. They are more important than a filename list alone.

## Inventory accounting

| Metric | Preserved total |
| --- | ---: |
| Frozen V2 snapshot manifests | **14** |
| Frozen logical / unique physical records | **4,249 / 4,076** |
| Overall static logical / physical paths | **4,250 / 4,077** |
| Known logical size | **452.31 GiB** |
| Known unique physical size | **412.78 GiB** |
| Probing entries (separate route data) | 1,937 |

Sizes use binary GiB (1,073,741,824 bytes), labeled "GB" by the program’s console. The overall static set adds one retained Video AI 7.1.5 package path without authoritative size/SHA-256 metadata; its bytes are **not invented**. Multiple logical URLs may converge on one physical file where identity and integrity agree. The optional **RAW Algorithm Models** snapshot contributes **1,004 frozen logical/physical records**, separate from mandatory Raw Models.

## Where state belongs

| State | Location / role |
| --- | --- |
| `Topaz_Offline_Download_Creator_Manifest_Index.v2.json` + `*.v2.json` | Pinned frozen authority under `Manifests/` |
| `Topaz_Offline_Download_Creator_Install_Selection.json` | Current sealed v4 selection under `Config/` |
| `...Discovered_Inventory.v2.json` | Accepted dynamically recovered model/package records |
| `...Discovered_Assets.v2.json` | Accepted dynamically recovered support/static records |
| `...Server_Assets_Manifest.json` | Explicit server-visible support assets |
| `...SHA256_Repair.json` | Schema-3 repair state from verification |
| `Destination_Collisions.txt` / `Probing_Collisions.txt` | Deterministic reports under `Config/` |
| `Topaz_Offline_Download_Creator_Error.txt` | Operational unresolved/fixed reporting at `TopazServer/` root |

The names abbreviated with `...` have the shared `Topaz_Offline_Download_Creator_` prefix. Frozen snapshots are kept **directly in `TopazServer/Manifests/`**, not a `Manifests/V2/` directory.

## Trust and change rules

The frozen Manifest Index/snapshots are immutable release references; runtime discovery is saved in separate mutable manifests. A current selection determines what to install, not what frozen bytes are expected. Collision/reference candidates do not automatically become authoritative inventory. The **24 restricted Gigapixel 5.5.2 GHC candidates** are excluded from frozen totals.

See [Supported Applications & Versions](Supported-Applications-and-Versions) for per-group counts and [Integrity & Trust Model](Integrity-and-Trust-Model) for validation rules.

---

**Previous:** [9. Certificates & Local HTTPS](Certificates-and-Local-HTTPS) · **Next:** [11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)
