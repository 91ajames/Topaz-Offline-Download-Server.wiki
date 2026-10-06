# Directory Structure

> The canonical Build 263 layout and the role of each persistent directory/file group.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. High-Level Layout

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator-7.0.3(263).py
└── TopazServer/
    ├── Mirror/
    ├── Manifests/
    ├── Config/
    ├── Certs/
    ├── CA/
    ├── Client-CA/
    └── Topaz_Offline_Download_Creator_Error.txt
```

The Creator lives **beside** `TopazServer/`, not inside it.

# 3. `Mirror/`

`TopazServer/Mirror/` is the physical repository. It contains resource paths such as `v1/`, `v2/`, `v3/`, `_test/`, and other captured structures.

Do **not** create top-level hostname folders such as `models.topazlabs.com/`. Host ownership is logical route metadata, not physical root layout.

# 4. `Manifests/`

This directory stores the frozen V2 snapshots/Manifest Index and mutable manifest-style state such as:

```text
Topaz_Offline_Download_Creator_Manifest_Index.v2.json
*.v2.json frozen snapshots
Topaz_Offline_Download_Creator_Discovered_Inventory.v2.json
Topaz_Offline_Download_Creator_Discovered_Assets.v2.json
Topaz_Offline_Download_Creator_Server_Assets_Manifest.json
Topaz_Offline_Download_Creator_SHA256_Repair.json
```

There is no extra `Manifests/V2/` subdirectory.

# 5. `Config/`

`TopazServer/Config/` contains the generated runtime programs, launchers, selection-v3 state, and deterministic mapping reports.

Important files include:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
Topaz_Offline_Download_Creator_Install_Selection.json
Topaz_Offline_Download_Creator_Destination_Collisions.txt
Topaz_Offline_Download_Creator_Probing_Collisions.txt
```

# 6. Generated Launchers

Platform launchers also live in `Config/`:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

They verify the generated Downloader/Verifier/Repeater hashes before normal coordinated use.

# 7. `Certs/`

`TopazServer/Certs/` contains the active server leaf:

```text
cert.pem
key.pem
History/
Topaz_Offline_Download_Creator_Certificate_Thumbprints.txt
```

Removal helpers for the local server certificate/trust cleanup also live in this certificate area where generated.

# 8. `CA/`

`TopazServer/CA/` is server-side private CA state:

```text
Topaz_Offline_Root_CA.pem
Topaz_Offline_Root_CA.key.pem
```

The private Root CA key must remain on the server and is not copied into the Client-CA package.

# 9. `Client-CA/`

This directory contains the public Root CA and platform helpers used by remote/local clients:

```text
Topaz_Offline_Root_CA.cer
Install_Client_CA.bat / Remove_Client_CA.bat
Install_Client_CA.command / Remove_Client_CA.command
Install_Client_CA.sh / Remove_Client_CA.sh
```

# 10. `Client-CA/History/`

Authenticated public Root-CA rollover history is stored under:

```text
Client-CA/History/
├── Client_CA_History.v1.json
└── Client_CA_History.v1.sig
```

This history supports safe cumulative cleanup of managed prior Root CAs without distributing historical private keys.

# 11. Error Report

The runtime/recovery bridge is:

```text
TopazServer/Topaz_Offline_Download_Creator_Error.txt
```

It is operational state and should be preserved with backups until all intended recovery is resolved.

# 12. Selection File

Build 263 stores selection under `Config/`, not `Manifests/`:

```text
Config/Topaz_Offline_Download_Creator_Install_Selection.json
```

Current v3 files are SHA-256 sealed.

# 13. Repair File

Primary Verifier repair state remains under `Manifests/`:

```text
Manifests/Topaz_Offline_Download_Creator_SHA256_Repair.json
```

It is temporary operational state tied to current build/inventory failures.

# 14. Collision Reports

`Destination_Collisions.txt` explains logical-source convergence on physical destinations. `Probing_Collisions.txt` describes approved deterministic alternate retrieval relationships for known authoritative files.

Neither file should be confused with a generic URL allowlist.

# 15. Staging and Temporary Files

Managed transfer/recovery can create `.part`, stage, candidate, checkpoint, or `.FAILED-SHA-BYTE` files near their managed destinations. Their lifecycle is controlled by the Downloader/Creator; users should not manually promote them into trusted final files.

# 16. Root-Level Certificate Helpers

Generated install helpers can exist directly beneath `TopazServer/`, while corresponding remove helpers can live under `Certs/`. Their placement is part of the generated package and should not be reorganized casually.

# 17. Portable Paths

The Creator derives paths from its own location, so the project tree can be moved as a unit. After moving across filesystems/platforms, rerun the Creator/Verifier and retest permissions, path semantics, and trust setup.

# 18. Backup Scope

For a full preservation backup, keep:

```text
matching Creator
+ complete TopazServer/
```

Backing up only `Mirror/` preserves bytes but loses selection, manifests, dynamic provenance, certificate history, launchers, and recovery state.

# 19. Related Pages

See **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)** for file semantics and **[Installation & Quick Start](Installation-and-Quick-Start)** for how the tree is created.

## Previous Page

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**

## Next Page

**[14. Command-Line Reference](Command-Line-Reference)**
