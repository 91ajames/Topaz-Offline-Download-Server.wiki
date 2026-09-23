# Directory Structure

> This page documents the current generated directory layout used by the **Topaz Offline Download Server**, including the Creator source, `TopazServer` runtime tree, Mirror repository, manifests, generated programs, certificate state, Client-CA helpers, reports, and temporary download state.

For setup instructions, see **[Installation & Quick Start](Installation-and-Quick-Start)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The current project should be treated as a coordinated directory tree rather than a loose collection of unrelated files.

---

# 2. Creator Directory vs. TopazServer Directory

The current Creator uses two levels:

```text
<ProjectRoot>/
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
└── TopazServer/
```

`<ProjectRoot>` is the directory containing the Creator source.

The Creator generates and manages its runtime repository beneath:

```text
<ProjectRoot>/TopazServer/
```

Therefore:

```text
Creator source directory
      ≠
TopazServer runtime directory
```

---

# 3. Example Locations

## Windows

```text
C:\TopazProject\
├── Topaz_Offline_Download_Creator-7.0.3(262).py
└── TopazServer\
```

## Linux

```text
/home/user/topaz-project/
├── Topaz_Offline_Download_Creator-7.0.3(262).py
└── TopazServer/
```

## macOS

```text
/Users/user/topaz-project/
├── Topaz_Offline_Download_Creator-7.0.3(262).py
└── TopazServer/
```

The enclosing project directory can have any sensible name.

The generated child directory is:

```text
TopazServer
```

---

# 4. Current High-Level Layout

A current generated installation is organized conceptually as:

```text
<ProjectRoot>/
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
└── TopazServer/
    │
    ├── Mirror/
    ├── Config/
    ├── Manifests/
    ├── Certs/
    ├── CA/
    ├── Client-CA/
    │
    ├── Topaz_Offline_Download_Creator_Error.txt
    │
    ├── Topaz_Offline_Download_Creator_Install_Cert.*
    │
    └── additional generated/runtime state
```

Some files appear only when their corresponding state exists.

---

# 5. Why the Separation Matters

The structure separates several trust domains:

```text
Mirror/
=
application resource bytes
```

```text
Manifests/
=
inventory / integrity / selection state
```

```text
Config/
=
generated executable tools / launchers / reports
```

```text
Certs/
CA/
Client-CA/
=
local HTTPS identity and trust state
```

```text
Error.txt
=
unresolved runtime recovery evidence
```

Keeping these roles distinct makes verification and backup behavior easier to reason about.

---

# 6. TopazServer Root

The generated runtime root is:

```text
<ProjectRoot>/TopazServer/
```

Generated Downloader, Verifier, and Repeater programs determine their common server root relative to their `Config/` directory.

Conceptually:

```text
Config/
   ↓ parent
TopazServer/
```

This is why moving only `Config/` away from the rest of the tree breaks normal path relationships.

---

# 7. Mirror Directory

The physical offline resource repository is:

```text
TopazServer/Mirror/
```

This directory contains model files, archives, captured support resources, recovered resources, and other locally served content.

The Downloader and recovery system treat this as a managed repository boundary.

---

# 8. Mirror Is Not Organized as Top-Level Host Directories

The current project does **not** require a layout such as:

```text
TopazServer/
├── models.topazlabs.com/
├── video-models.topazlabs.com/
└── image-models.topazlabs.com/
```

Instead, physical resources live under:

```text
TopazServer/Mirror/
```

Hostname ownership is maintained separately through generated logical route and manifest state.

Therefore:

```text
hostname identity
      ≠
top-level physical directory name
```

---

# 9. Mirror Path Identity

A logical URL can map to a Mirror-relative path.

Conceptually:

```text
https://host/path/to/file
        ↓
route/inventory relationship
        ↓
Mirror/path/to/file
```

The hostname remains part of the logical request identity even though it is not necessarily encoded into the physical path.

This is one reason the project must not infer asset identity from a filename alone.

---

# 10. Common Mirror Subtrees

Depending on the selected applications and captured state, `Mirror/` can contain paths such as:

```text
Mirror/
├── v1/
├── v2/
├── v3/
├── api/
├── _test/
└── additional captured resource paths/
```

Examples include:

```text
Mirror/v2/app_state/
Mirror/v2/JSON_SHARPEN/
Mirror/v3/plutus/
```

The exact contents are inventory-driven.

Do not create missing subtrees manually simply because they appear in this documentation.

---

# 11. Mirror Is Managed State

The current Downloader and recovery logic protect the Mirror as a controlled filesystem tree.

Path handling rejects or guards conditions such as:

- escape outside `Mirror/`;
- symbolic links;
- Windows junctions/reparse points;
- unsafe parent replacement;
- hard-linked partials where exclusive ownership is required;
- unexpected object replacement during mutation.

The path is part of the trust boundary.

---

# 12. Partial Files

An interrupted acquisition can temporarily create state such as:

```text
filename.part
```

A `.part` file is not a final repository asset.

It can be retained only when the current Downloader/recovery logic considers it safe for later handling.

Do not manually rename `.part` files into their final destination names.

---

# 13. Partial Checkpoint State

Authenticated recovery resume can also maintain checkpoint/support state associated with a partial transfer.

That state binds resumable bytes to the recovery source/object relationship.

It is internal working state and should not be edited manually.

If the checkpoint cannot be trusted, the recovery system can discard the partial and restart.

---

# 14. Config Directory

Generated runtime programs and launchers live under:

```text
TopazServer/Config/
```

This directory contains executable generated state rather than physical model inventory.

---

# 15. Generated Downloader

The portable generated Downloader is:

```text
TopazServer/Config/
Topaz_Offline_Download_Creator_Downloader.py
```

It builds and repairs the selected physical repository under `Mirror/`.

See **[Downloader](Downloader)**.

---

# 16. Generated SHA-256 Verifier

The portable generated Verifier is:

```text
TopazServer/Config/
Topaz_Offline_Download_Creator_SHA256_Verifier.py
```

It independently validates the current selected repository and manifest state.

See **[SHA-256 Verifier](SHA-256-Verifier)**.

---

# 17. Generated Server Repeater

The portable generated Repeater is:

```text
TopazServer/Config/
Topaz_Offline_Download_Creator_Server_Repeater.py
```

It serves approved local application routes from the verified repository.

See **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 18. Console Display Aliases

Current Creator output can display compact aliases such as:

```text
~Downloader.py
~SHA256_Verifier.py
~Server_Repeater.py
```

These are concise presentation aliases for the generated roles.

The actual portable generated files use the full filenames documented above.

Use the files generated by the current Creator rather than creating files named from the display aliases manually.

---

# 19. Platform Launchers

The current Creator generates platform launchers in `Config/`.

For version 7.0.3 they follow the pattern:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

Only the launcher appropriate to the current operating system needs to be executed.

The generated launchers coordinate the normal:

```text
validation
↓
Downloader
↓
Verifier
↓
certificate/network setup
↓
Repeater
```

workflow.

---

# 20. Destination Collision Report

The Creator can generate:

```text
TopazServer/Config/
Topaz_Offline_Download_Creator_Destination_Collisions.txt
```

This is an audit/report file.

It describes logical resources that converge on physical destinations.

It is not itself inventory authority.

The file can be absent when no collision report is required.

---

# 21. Manifests Directory

Persistent inventory and related state live under:

```text
TopazServer/Manifests/
```

This is intentionally separate from `Config/`.

---

# 22. Frozen Snapshot Manifests

Captured application/version snapshots are stored directly inside:

```text
TopazServer/Manifests/
```

Current V2 snapshots use:

```text
*.v2.json
```

There is no required additional:

```text
Manifests/V2/
```

directory in the current layout.

---

# 23. Manifest Index

The current Manifest Index is:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Manifest_Index.v2.json
```

It anchors and summarizes the frozen snapshot set.

See **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**.

---

# 24. Server Assets Manifest

Current server-visible support/resource state is stored in:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Server_Assets_Manifest.json
```

The Repeater and Verifier use this state for explicit server-resource relationships.

---

# 25. Discovered Inventory

Recovered model/package inventory is stored, when present, in:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Discovered_Inventory.v2.json
```

This file can change through validated runtime recovery.

It is not part of the immutable frozen snapshot set.

---

# 26. Discovered Assets

Recovered support/static assets are stored, when present, in:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Discovered_Assets.v2.json
```

This state is separate from Discovered Inventory.

The same physical path must not simultaneously belong to both dynamic partitions.

---

# 27. Installation Selection

The saved application/version profile is:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_Install_Selection.json
```

This file determines which optional frozen application groups are active requirements for the Downloader and Verifier.

It does not rewrite the complete frozen inventory.

---

# 28. SHA-256 Repair State

When the Verifier produces actionable primary inventory repair work, it uses:

```text
TopazServer/Manifests/
Topaz_Offline_Download_Creator_SHA256_Repair.json
```

This is temporary operational repair state.

It is not an inventory manifest and should not be preserved as permanent authority after its work is complete.

---

# 29. Legacy Manifest State

A current project tree can contain older manifest artifacts carried from previous generations or migration history.

For example, earlier SHA-256 manifest forms can exist during migration.

Do not assume every JSON file in `Manifests/` has the same current trust role.

The current Creator and Verifier determine which files are active.

---

# 30. Error Report Location

The runtime recovery bridge sits at the `TopazServer` root:

```text
TopazServer/
Topaz_Offline_Download_Creator_Error.txt
```

It is intentionally outside `Mirror/`.

It records unresolved approved runtime observations and is later processed by the Creator.

See **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**.

---

# 31. Error.txt Is Not Repository Content

Do not move Error.txt into:

```text
Mirror/
```

It is operational recovery state, not an application-facing resource.

Likewise, its URLs should not be copied manually into manifests.

---

# 32. Certs Directory

The active HTTPS server-leaf state lives under:

```text
TopazServer/Certs/
```

Current principal files include:

```text
cert.pem
key.pem
```

The private key is server-side state.

---

# 33. Certificate History

Certificate-management history can live under:

```text
TopazServer/Certs/History/
```

This supports controlled migration/cleanup of managed certificate state.

The directory is not an application resource directory.

---

# 34. Certificate Thumbprint History

The current certificate system can maintain:

```text
TopazServer/Certs/
Topaz_Offline_Download_Creator_Certificate_Thumbprints.txt
```

This supports identity-aware cleanup/migration of project-managed trust state.

Do not edit it merely to make certificate removal succeed.

---

# 35. Certificate Install-Pending State

During local trust installation, managed pending state can exist under `Certs/`.

This state supports the handoff between normal launcher execution and the narrow elevated certificate-install operation.

It is internal control state.

---

# 36. Certificate Removal Helpers

Platform-specific server-side certificate cleanup helpers can live under `Certs/`, such as:

```text
Topaz_Offline_Download_Creator_Remove_Cert.bat
Topaz_Offline_Download_Creator_Remove_Cert.sh
Topaz_Offline_Download_Creator_Remove_Cert.command
```

Use the current generated helper because it can include current managed certificate identity/history.

---

# 37. CA Directory

The local Root CA private authority lives under:

```text
TopazServer/CA/
```

Current principal files include:

```text
Topaz_Offline_Root_CA.pem
Topaz_Offline_Root_CA.key.pem
```

The `.key.pem` file is private server-side material.

Do not distribute it to client machines.

---

# 38. CA vs. Certs

The two directories have different roles:

```text
CA/
=
Root CA certificate + Root CA private key
```

```text
Certs/
=
active server leaf certificate + leaf private key + cleanup/history state
```

The Repeater's leaf is signed by the Root CA.

---

# 39. Client-CA Directory

Public client trust material and installation/removal helpers live under:

```text
TopazServer/Client-CA/
```

This area is designed for trust deployment to the local server or additional trusted LAN clients.

---

# 40. Client Root CA Certificate

The public Root CA copy used for client trust is:

```text
TopazServer/Client-CA/
Topaz_Offline_Root_CA.cer
```

This public certificate can be distributed to clients that need to trust the local Repeater.

The Root CA private key must not accompany it.

---

# 41. Client-CA Helpers

Current generated helper roles include:

```text
Install_Client_CA.bat
Remove_Client_CA.bat

Install_Client_CA.sh
Remove_Client_CA.sh

Install_Client_CA.command
Remove_Client_CA.command
```

The platform-specific helper validates and installs/removes the managed public Root CA.

See **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**.

---

# 42. Root-Level Certificate Install Helpers

The Creator can also generate local-machine certificate installation helpers at the `TopazServer` root.

Platform-specific examples follow the project naming pattern:

```text
Topaz_Offline_Download_Creator_Install_Cert.bat
Topaz_Offline_Download_Creator_Install_Cert.sh
Topaz_Offline_Download_Creator_Install_Cert.command
```

These belong to the generated runtime package.

Use the current launcher/helper rather than an older copied version.

---

# 43. What Belongs in Config

In general:

```text
Config/
=
generated executable/control state
```

Examples:

- Downloader;
- Verifier;
- Repeater;
- platform launchers;
- collision report.

Do not place model files in `Config/`.

---

# 44. What Belongs in Manifests

In general:

```text
Manifests/
=
structured repository state
```

Examples:

- frozen snapshot manifests;
- Manifest Index;
- Server Assets;
- Discovered Inventory;
- Discovered Assets;
- install selection;
- temporary repair state.

Do not place ordinary model bytes here.

---

# 45. What Belongs in Mirror

In general:

```text
Mirror/
=
application-facing physical resource bytes
```

Examples:

- model files;
- package archives;
- captured app-state data;
- support/static resources;
- recovered files approved for the repository.

Only explicit routes make those bytes servable.

---

# 46. Files Existing Under Mirror Are Not Automatically Served

The Repeater does not publish `Mirror/` as an unrestricted web root.

Therefore:

```text
file exists under Mirror
      ≠
Repeater owns a route for it
```

Serving authority comes from generated route/manifest state.

This allows unused or preserved bytes to remain on disk without becoming public local routes automatically.

---

# 47. Deselected Application Files Can Remain

Changing the installation profile does not require physically deleting files from application groups that are no longer selected.

They can remain under `Mirror/` for:

- preservation;
- later reselection;
- comparison;
- archival purposes.

The selected profile controls active requirements, not mandatory cleanup of all deselected bytes.

---

# 48. Do Not Flatten the Mirror

Avoid reorganizing resource files into one filename-only directory.

Unsafe example:

```text
Mirror/
├── model.tz3
├── model.tz3
└── ...
```

The project relies on path-aware logical relationships.

Flattening can destroy distinctions between unrelated assets.

---

# 49. Do Not Add Host Directories to "Improve" Organization

Do not manually transform:

```text
Mirror/path/file
```

into:

```text
Mirror/models.topazlabs.com/path/file
```

unless the generated inventory explicitly requires such a physical path.

Hostname identity is already represented in logical route state.

Changing the physical layout manually will normally break manifest relationships.

---

# 50. Relative Paths Matter

Generated manifests store Mirror-relative paths.

The tools resolve those paths against:

```text
TopazServer/Mirror/
```

The same relative path therefore needs to remain stable across:

- Downloader;
- Verifier;
- Repeater;
- recovery;
- restored backups.

---

# 51. Moving the Entire Project

Moving the entire `<ProjectRoot>` together can be safer than moving selected internal directories independently because the generated runtime programs derive important paths relative to their own locations.

After moving the project:

```text
run current/matching Creator
      ↓
run Downloader if needed
      ↓
run Verifier
      ↓
check certificate/network state
      ↓
restart Repeater
```

Do not assume a filesystem move is automatically a verified restore.

---

# 52. Moving Only Mirror

Do not move `Mirror/` independently and then edit random generated scripts to point at it.

The current package expects coordinated relative structure.

If storage layout changes are desired, use a project-supported mechanism rather than breaking the generated root relationship.

---

# 53. Symbolic Links and Junctions

The managed repository does not treat symbolic links, junctions, or reparse-point substitutions as ordinary transparent directory organization.

These objects can redirect writes or reads outside the validated repository tree.

Use real managed directories for active project state.

---

# 54. Hard Links

Hard links are also relevant to integrity.

A regular-looking pathname can share one underlying object with another pathname.

For transfer partials and other state requiring exclusive ownership, the project rejects unsafe hard-linked conditions instead of assuming pathname uniqueness.

---

# 55. Temporary Stage Files

During safe writes, the Creator/Downloader/Verifier can create temporary stage files beside the final destination.

Typical patterns can include temporary suffixes used for:

- atomic JSON replacement;
- candidate recovery;
- report updates;
- download staging.

These are implementation state.

Do not build automation that assumes every temporary filename is permanent API.

---

# 56. Recovery Candidate Files

When verifying whether a new source URL can own an existing recovered destination, recovery can create an isolated comparison candidate.

Conceptually:

```text
existing trusted destination
+
temporary candidate from proposed source
```

The candidate is removed after the comparison.

It is not a second permanent inventory copy.

---

# 57. Generated Files Should Not Be Mixed Across Releases

Avoid:

```text
Config/ from one release
+
Manifests/ from another release
+
Creator from a third release
```

A directory can look complete while containing mutually incompatible generated state.

Regenerate with the intended Creator release and rerun the Verifier.

---

# 58. Files to Preserve in a Backup

A strong project backup includes:

```text
Creator source
TopazServer/Mirror/
TopazServer/Config/
TopazServer/Manifests/
TopazServer/Certs/
TopazServer/CA/
TopazServer/Client-CA/
Error.txt if present
relevant generated root helpers
```

The exact certificate/private-key material to preserve depends on whether the goal is archival reproducibility or only model-byte preservation.

Keep private-key backups protected appropriately.

---

# 59. Trusted Backup Point

Preferred sequence:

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

A directory copy made before verification is only a copy, not a verified preservation checkpoint.

---

# 60. Versioned Backups

A useful archival layout outside the active project can be:

```text
Backups/
├── TopazServer-7.0.3-262-VERIFIED-YYYY-MM-DD/
└── older-verified-snapshot/
```

A human-readable backup name is useful metadata.

It does not replace rerunning the Verifier after restoration.

---

# 61. Read-Only Archives

A verified archival copy can be stored read-only where practical.

Benefits include:

- reduced accidental modification;
- preserved rollback state;
- easier historical comparison.

Use a writable working copy for active Downloader/recovery operations.

---

# 62. Restore Workflow

After restoring a backup:

```text
restore complete project tree
      ↓
identify matching/current Creator
      ↓
run Creator
      ↓
migrate/reconcile if required
      ↓
run Downloader if required
      ↓
run Verifier
      ↓
check certificate state
      ↓
restart Repeater
      ↓
application test
```

---

# 63. Cleanup Rules

Before manually deleting a project file, determine whether it belongs to:

- current frozen inventory;
- selected physical inventory;
- preserved deselected inventory;
- dynamic recovery state;
- certificate trust state;
- generated runtime state;
- temporary stale state;
- unresolved Error.txt evidence.

If uncertain, prefer a verified backup and generated cleanup/reconciliation path over manual deletion.

---

# 64. Healthy Directory Checklist

A healthy generated installation should normally have:

- [ ] current Creator source outside/above `TopazServer/`;
- [ ] `TopazServer/Config/`;
- [ ] current generated Downloader;
- [ ] current generated Verifier;
- [ ] current generated Repeater;
- [ ] current platform launcher;
- [ ] `TopazServer/Manifests/`;
- [ ] current Manifest Index;
- [ ] current install-selection state;
- [ ] Server Assets;
- [ ] Discovered Inventory/Assets when applicable;
- [ ] `TopazServer/Mirror/`;
- [ ] required selected physical assets;
- [ ] `TopazServer/Certs/`;
- [ ] `TopazServer/CA/`;
- [ ] `TopazServer/Client-CA/`;
- [ ] Error.txt reviewed if present;
- [ ] no unintended mixture of generated release sets.

---

# 65. Directory Troubleshooting: Creator Generated Files in the "Wrong" Folder

If the Creator is stored at:

```text
C:\SomeFolder\Topaz_Offline_Download_Creator-7.0.3(262).py
```

the current generated server tree is expected beneath:

```text
C:\SomeFolder\TopazServer\
```

It is not expected to overwrite the directory containing the Creator with all runtime subdirectories directly.

---

# 66. Directory Troubleshooting: Tool Cannot Find Mirror

Check that the generated tool still lives in:

```text
TopazServer/Config/
```

and the Mirror still lives in:

```text
TopazServer/Mirror/
```

The generated tools derive the server root from their `Config/` location.

---

# 67. Directory Troubleshooting: Verifier Reports Missing After Manual Move

Check:

- exact Mirror-relative path;
- filename case;
- directory case;
- whether the file was moved outside `Mirror/`;
- whether a parent became link-like;
- whether the current manifest expects a different path.

Move the file back to its generated expected location or let the Downloader repair the repository.

---

# 68. Directory Troubleshooting: Repeater Cannot Serve an Existing File

Check:

```text
route ownership
      ↓
Server Assets / generated route map
      ↓
Mirror-relative path
      ↓
physical file
```

A physical file can exist while no approved route owns it.

Do not enable unrestricted directory serving as a workaround.

---

# 69. Directory Troubleshooting: Certificate Files Were Moved

Return certificate state to the generated directory layout and rerun the generated certificate preflight/launcher.

Do not edit the Repeater to follow arbitrary certificate paths.

The current certificate system validates relationships among `Certs/`, `CA/`, `Client-CA/`, and managed trust history.

---

# 70. Directory Troubleshooting: Stale `.part` File

Do not assume a stale-looking partial can be deleted or promoted manually.

The Downloader/recovery system can determine whether:

- it is safely resumable;
- it must be discarded;
- it already contains a complete validated object;
- its checkpoint is incompatible.

Run the current generated workflow first.

---

# 71. Directory Troubleshooting: Error.txt Is Present

Error.txt being present is not itself a defect.

Inspect whether it contains unresolved:

```text
URL :
```

records.

Then use the Creator recovery workflow.

Do not move Error.txt into `Manifests/` or delete it merely to obtain a cleaner directory.

---

# 72. Directory Troubleshooting: Extra Files in Mirror

An extra physical file does not automatically create a served route or trusted inventory entry.

Determine whether it is:

- preserved deselected content;
- stale temporary state;
- manual content;
- recovered content missing metadata;
- unrelated data.

The Verifier and Creator state should determine the appropriate action.

---

# 73. Directory Structure Principles

```text
Creator source sits above the generated TopazServer tree.
```

```text
Mirror stores physical application resources.
```

```text
Config stores generated executable/control state.
```

```text
Manifests stores structured inventory and dynamic state.
```

```text
CA stores the private Root CA authority.
```

```text
Certs stores the active server leaf and certificate runtime/history state.
```

```text
Client-CA stores public client trust material and helpers.
```

```text
Error.txt stores unresolved runtime recovery evidence.
```

```text
Host identity belongs to route state, not a required top-level host directory.
```

```text
Do not break the generated relative directory relationships.
```

---

# 74. Current Structure Summary

```text
<ProjectRoot>/
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
└── TopazServer/
    │
    ├── Mirror/
    │   ├── v1/
    │   ├── v2/
    │   ├── v3/
    │   ├── api/
    │   └── ...
    │
    ├── Config/
    │   ├── Topaz_Offline_Download_Creator_Downloader.py
    │   ├── Topaz_Offline_Download_Creator_SHA256_Verifier.py
    │   ├── Topaz_Offline_Download_Creator_Server_Repeater.py
    │   ├── Topaz_Offline_Download_Creator_7.0.3.bat
    │   ├── Topaz_Offline_Download_Creator_7.0.3.sh
    │   ├── Topaz_Offline_Download_Creator_7.0.3.command
    │   └── Topaz_Offline_Download_Creator_Destination_Collisions.txt
    │
    ├── Manifests/
    │   ├── Topaz_Offline_Download_Creator_Manifest_Index.v2.json
    │   ├── *.v2.json
    │   ├── Topaz_Offline_Download_Creator_Server_Assets_Manifest.json
    │   ├── Topaz_Offline_Download_Creator_Discovered_Inventory.v2.json
    │   ├── Topaz_Offline_Download_Creator_Discovered_Assets.v2.json
    │   ├── Topaz_Offline_Download_Creator_Install_Selection.json
    │   └── Topaz_Offline_Download_Creator_SHA256_Repair.json
    │
    ├── Certs/
    │   ├── cert.pem
    │   ├── key.pem
    │   ├── History/
    │   ├── Topaz_Offline_Download_Creator_Certificate_Thumbprints.txt
    │   └── certificate cleanup state/helpers
    │
    ├── CA/
    │   ├── Topaz_Offline_Root_CA.pem
    │   └── Topaz_Offline_Root_CA.key.pem
    │
    ├── Client-CA/
    │   ├── Topaz_Offline_Root_CA.cer
    │   ├── Install_Client_CA.*
    │   └── Remove_Client_CA.*
    │
    ├── Topaz_Offline_Download_Creator_Error.txt
    └── Topaz_Offline_Download_Creator_Install_Cert.*
```

Not every optional/dynamic file is present at all times.

---

# 75. Where to Go Next

The next page documents the supported command-line entry points and normal generated launcher usage:

**[14. Command-Line Reference](Command-Line-Reference)**

Related pages:

- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Troubleshooting](Troubleshooting)**

---

## Previous Page

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**

## Next Page

**[14. Command-Line Reference](Command-Line-Reference)**
