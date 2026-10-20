# Directory Structure

The Creator resides in the parent project directory. Generated programs, physical files, inventory metadata, and certificate state live under `TopazServer/` as a **matched package**.

## Main layout

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator.py
└── TopazServer/
    ├── Mirror/            captured physical resource files
    ├── Manifests/         frozen V2 snapshots, dynamic assets, repair state
    ├── Config/            generated tools, launchers, selection, route reports
    ├── CA/                server-side Root CA certificate + private key
    ├── Certs/             rotating server leaf + history
    ├── Client-CA/         public Root CA + platform trust helpers
    │   └── History/       authenticated CA-rollover metadata
    └── Topaz_Offline_Download_Creator_Error.txt
```

## Files worth recognizing

| Directory | Important contents |
| --- | --- |
| `Manifests/` | `Topaz_Offline_Download_Creator_Manifest_Index.v2.json`; 14 `*.v2.json` snapshots; Discovered Inventory/Assets, Server Assets, SHA repair |
| `Config/` | `Topaz_Offline_Download_Creator_Downloader.py`, `...SHA256_Verifier.py`, `...Server_Repeater.py`; `...Install_Selection.json` |
| `Config/` | `...Destination_Collisions.txt`, `...Probing_Collisions.txt`, platform `7.0.3` launchers |
| `Client-CA/History/` | `Client_CA_History.v1.json` and `Client_CA_History.v1.sig` |

Names shortened with `...` use the shared `Topaz_Offline_Download_Creator_` prefix. Snapshot manifests live **directly under `Manifests/`**; there is no extra `Manifests/V2/` level. **Selection v4 is in `Config/`**, not `Manifests/`.

## Backup and safety

Keep the **matching Creator plus the complete `TopazServer/` directory**. Saving `Mirror/` alone loses provenance, route rules, dynamic state, and certificate history. Do not manually promote `.part` or `.FAILED-SHA-BYTE` files, copy private CA keys to clients, or casually relocate generated components independently.

See [Manifests & Asset Inventory](Manifests-and-Asset-Inventory) and [Installation & Quick Start](Installation-and-Quick-Start).

---

**Previous:** [12. Integrity & Trust Model](Integrity-and-Trust-Model) · **Next:** [14. Command-Line Reference](Command-Line-Reference)
