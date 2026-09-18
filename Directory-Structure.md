# Directory Structure

> This page documents the file and directory layout used by the **Topaz Offline Download Server**, including the Creator source, generated configuration, manifests, certificates, reports, partial files, and mirrored Topaz resources.

The exact layout can evolve between releases, but the roles described here apply to the current **Topaz Offline Download Creator 7.0.3, Build 262** release baseline.

---

# 1. Current Release Baseline

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The project should be treated as a coordinated directory tree rather than a collection of unrelated Python files.

At a high level:

```text
TopazServer
│
├── Creator source
├── generated configuration/tooling area
├── certificate area
├── mirrored Topaz host/resource trees
├── reports / recovery state
└── generated platform helpers
```

The exact filenames and subdirectories can vary by release and platform.

---

# 2. Recommended Server Root

Choose one permanent directory to act as the project root.

Example on Windows:

```text
C:\TopazServer
```

Example on Linux:

```text
/home/user/TopazServer
```

Example on macOS:

```text
/Users/user/TopazServer
```

Throughout this page, the root is represented as:

```text
<TopazServer>
```

---

# 3. Why a Stable Root Matters

The project uses several components that refer to the same repository state:

- Creator;
- Downloader;
- Verifier;
- Repeater;
- manifests;
- certificates;
- reports;
- local resource paths.

Moving individual subdirectories around independently can create path disagreements.

A stable root helps preserve:

```text
generated configuration
+
repository paths
+
manifest relationships
+
recovery state
```

---

# 4. High-Level Layout

A conceptual installation can look like:

```text
<TopazServer>\
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
├── Config\
│   ├── Topaz_Offline_Download_Creator_Downloader.py
│   ├── Topaz_Offline_Download_Creator_SHA256_Verifier.py
│   ├── Topaz_Offline_Download_Creator_Server_Repeater.py
│   ├── manifest files
│   ├── inventory files
│   ├── reports
│   ├── generated helpers
│   └── recovery state
│
├── Certs\
│   ├── generated certificate material
│   ├── trust-install helpers
│   └── removal helpers
│
├── models.topazlabs.com\
├── image-models.topazlabs.com\
├── models-r2.topazlabs.com\
├── video-models.topazlabs.com\
├── veai-models.topazlabs.com\
├── et.topazlabs.com\
├── api.topaz-labs.net\
│
└── additional generated support files
```

This is a conceptual map. The exact generated file locations should always follow the current Creator output.

---

# 5. Root-Level Creator Source

The Creator source normally lives at the project root.

Example:

```text
<TopazServer>\
└── Topaz_Offline_Download_Creator-7.0.3(262).py
```

The Creator is the development/build source that generates the rest of the current package.

It should be preserved with the repository so the generated environment can be recreated later.

---

# 6. Why Keep the Creator with the Repository

Keeping the Creator alongside the generated project provides:

- release identity;
- reproducibility;
- regeneration capability;
- migration logic;
- recovery logic;
- matching generated-program source.

A repository backup without the Creator loses useful information about how the current state was produced.

---

# 7. Config Directory

The `Config` directory is the main generated configuration and tooling area in the current project layout.

Conceptually:

```text
<TopazServer>\
└── Config\
```

It contains the programs and metadata used to construct, validate, and serve the repository.

The exact generated layout remains controlled by the current Creator.

---

# 8. Generated Downloader

Typical generated file:

```text
Config\
└── Topaz_Offline_Download_Creator_Downloader.py
```

Purpose:

- download known assets;
- validate existing files;
- repair damaged files;
- retry eligible failures;
- process current inventory.

See **[Downloader](Downloader)**.

---

# 9. Generated SHA-256 Verifier

Typical generated file:

```text
Config\
└── Topaz_Offline_Download_Creator_SHA256_Verifier.py
```

Purpose:

- independently verify the repository;
- check physical files;
- check SHA-256 values;
- validate manifest relationships;
- detect missing/inconsistent state.

See **[SHA-256 Verifier](SHA-256-Verifier)**.

---

# 10. Generated Server Repeater

Typical generated file:

```text
Config\
└── Topaz_Offline_Download_Creator_Server_Repeater.py
```

Purpose:

- serve local HTTP/HTTPS requests;
- handle Topaz hostnames;
- use TLS/SNI;
- map URLs to repository files;
- record unresolved approved requests.

See **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 11. Generated Programs Should Stay Together

The generated core programs form a matched release set.

Keep together:

```text
Downloader
Verifier
Repeater
manifests
helpers
```

Avoid intentionally mixing generated files from different Creator builds.

---

# 12. Manifest Files

The generated configuration area contains the current manifest/inventory state.

Important roles include:

```text
Manifest Index
Server Assets
Discovered Assets
```

The exact generated filenames are defined by the current Creator release.

Do not treat a particular manifest filename as a permanent API.

---

# 13. Manifest Index Location

Conceptually:

```text
<TopazServer>\
└── Config\
    └── [Manifest Index]
```

The Manifest Index anchors the expected generated manifest state.

Do not edit it manually during normal use.

---

# 14. Server Assets Location

Conceptually:

```text
<TopazServer>\
└── Config\
    └── [Server Assets manifest]
```

This manifest describes server-visible resources.

The Repeater uses this state to map:

```text
host + URL path
```

to:

```text
local repository file
```

---

# 15. Discovered Assets Location

Conceptually:

```text
<TopazServer>\
└── Config\
    └── [Discovered Assets manifest]
```

This manifest preserves trusted runtime discoveries and recovered asset provenance.

It should remain synchronized with Server Assets where the current schema requires a recovered resource in both roles.

---

# 16. Do Not Treat Manifest Filenames as Permanent API

The exact filename can change with:

- schema version;
- project version;
- generated format.

The important part is the manifest role.

Always prefer the files generated by the current Creator over manually recreating old names.

---

# 17. Error.txt

The dynamic-recovery error file is:

```text
Topaz_Offline_Download_Creator_Error.txt
```

This file records unresolved approved runtime requests.

It appears in the working area used by the current generated tools.

Its exact location should be taken from the current Creator/Repeater behavior.

---

# 18. Error.txt Role

`Error.txt` is:

```text
recovery input / unresolved state
```

not:

```text
authoritative manifest
```

Do not delete it simply because the referenced file now exists.

The associated recovery must be reconciled and verified.

---

# 19. Repair Reports

The project can generate repair-oriented reports containing information such as:

- assets requiring repair;
- SHA-256 repair state;
- found resources;
- fixed resources;
- unresolved resources.

The exact generated report filename is defined by the current release.

Repair reports are workflow artifacts, not substitutes for the manifest set.

---

# 20. Other Generated Reports

Depending on release and current repository state, the project may create reports for:

- found assets;
- fixed assets;
- missing assets;
- unknown assets;
- collision detection;
- recovery state;
- manifest summary;
- SHA-256 repair state.

These should generally remain with the project until the issue they describe is resolved.

---

# 21. Certs Directory

Certificate material is kept in a dedicated certificate area in the current project layout.

Conceptually:

```text
<TopazServer>\
└── Certs\
```

This helps separate TLS material from model/repository data.

The actual generated location remains controlled by the current Creator.

---

# 22. Certificate Material

The certificate area can contain:

- current generated server certificate;
- certificate/private-key material;
- install helpers;
- removal helpers;
- platform-specific certificate scripts.

Private certificate material should not be shared publicly or included in source examples.

---

# 23. Certificate Install Helpers

Platform-specific helpers can be generated for:

```text
Windows
Linux
macOS
```

These helpers coordinate trust-store installation.

The exact names can vary.

Use the generated current helper rather than manually recreating the commands.

---

# 24. Certificate Removal Helpers

The certificate area can also contain removal/cleanup helpers.

These are preferred over manually deleting arbitrary certificates from system stores.

The helper should target only the certificate state created for this project.

---

# 25. Mirrored Host Directories

The physical repository can mirror Topaz hostnames as directory roots.

Examples include:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

This layout keeps remote request identity visible in the local filesystem.

---

# 26. Why Hostname Directories Are Useful

A hostname-oriented layout helps preserve:

- source identity;
- route ownership;
- legacy/new infrastructure distinction;
- path mapping;
- troubleshooting context.

Example:

```text
<TopazServer>\
└── models.topazlabs.com\
    └── path\
        └── model.tz
```

This makes it easier to map:

```text
https://models.topazlabs.com/path/model.tz
```

to the expected local resource.

---

# 27. Path Mirroring

The repository can preserve the URL path beneath the host directory.

Conceptually:

```text
Remote:
https://host.example/a/b/file

Local:
<TopazServer>\host.example\a\b\file
```

The exact mapping logic is controlled by the current manifest and Repeater.

Do not assume every URL is mirrored literally without consulting current project state.

---

# 28. Hostname Path Collisions

Two different hosts can have the same path:

```text
host-a/path/model.tz
host-b/path/model.tz
```

Keeping host directories separate prevents accidental collisions.

This supports the rule:

```text
same filename/path text
      ≠
same logical asset
```

---

# 29. Shared Physical Files

Some logical records can map to one physical file.

The project may therefore use an internal relationship that avoids storing duplicate bytes even when several logical URLs exist.

Do not manually duplicate or deduplicate files solely based on names.

Let the manifest define the relationship.

---

# 30. Logical vs. Physical Layout

Conceptually:

```text
Logical URL A ─┐
               ├──► Physical file X
Logical URL B ─┘
```

The filesystem may therefore contain fewer unique physical files than logical inventory entries.

This is normal.

---

# 31. Application-Specific Resources

Some directories may contain assets associated with particular product families.

Examples:

```text
Gigapixel
Photo AI
Video
Sharpen AI
legacy VEAI
```

The exact application association is stored primarily in manifest/inventory metadata rather than inferred only from directory names.

---

# 32. Large Video Assets

Video-model resources can be significantly larger than image-model resources.

These files can include:

- large model archives;
- dependency packages;
- runner packages;
- enhancement/interpolation models.

Plan the repository filesystem accordingly.

---

# 33. Supplemental ZIP Files

The project may include supplemental ZIP archives.

Examples from project development have included categories such as:

```text
dependencies.zip
runner.zip
```

These should stay in the repository path defined by the current inventory.

Do not extract and replace the ZIP unless the project explicitly requires extracted content.

---

# 34. Embedded Local Resources

Some small resources are generated/embedded by the project rather than downloaded from Topaz infrastructure.

Examples include:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

These are used for local route and Downloader/self-test behavior.

---

# 35. Embedded Resource Storage

The exact on-disk location of embedded resources is controlled by the generated server layout.

Treat them as generated assets.

Do not manually edit them unless performing controlled development.

---

# 36. Partial Download Files

The Downloader can retain partial files when an interrupted transfer is eligible for safe resume.

Depending on implementation, these may use:

- temporary extensions;
- temporary names;
- sidecar state;
- intermediate paths.

The exact naming is implementation-specific.

---

# 37. Partial Files Are Not Final Assets

A partial file is:

```text
incomplete acquisition state
```

not:

```text
trusted repository content
```

Do not manually rename a partial into the final expected filename.

---

# 38. Do Not Move Partials Between Assets

A partial is tied to its source/provenance and expected target.

Copying one partial to another asset path can create unsafe mixed state.

Let the Downloader manage partial ownership.

---

# 39. Temporary Replacement Files

Repairs may use a temporary/replacement candidate before promotion.

Conceptually:

```text
candidate temp file
      ↓
validate
      ↓
promote to final path
```

Do not assume every temporary file left by an interrupted run is safe to delete immediately if you are actively troubleshooting.

---

# 40. Unknown / Collision Reports

The project can generate reports for unexpected local files or request/path collisions.

These are useful for identifying:

- stale old-release files;
- duplicate logical mappings;
- unexpected repository content;
- route conflicts.

Do not treat every reported unknown file as garbage.

Investigate first.

---

# 41. Old Release Artifacts

A long-lived project directory can accumulate:

- old Creator sources;
- old generated tools;
- old reports;
- stale manifests;
- old partials;
- retired model assets.

Keep old Creator releases in a clearly separated archive if you want historical preservation.

Avoid leaving obsolete generated programs mixed into the active `Config` directory.

---

# 42. Optional Release Archive

If you preserve historical releases, keep them clearly separated from the active runtime tree.

A conceptual arrangement is:

```text
Archive\
├── previous-stable-release\
├── older-release\
└── development-history\
```

The active runtime directory should remain unambiguous.

Do not move the active generated layout merely to match this example.

---

# 43. Current vs. Historical Creator Sources

It is reasonable to preserve previous Creator source files for engineering history.

Example:

```text
Archive\
├── previous Creator source
└── older Creator source
```

The active root should clearly identify the current stable Creator.

---

# 44. Development Builds

Development candidates belong in a developer/test archive rather than normal user-facing runtime paths.

This avoids confusing:

```text
current stable build
```

with:

```text
development candidate
```

Keep internal development artifacts separate from the stable generated package.

---

# 45. Generated Artifact Archive

During release engineering, it can be useful to preserve generated artifacts for comparison.

Conceptually:

```text
Artifacts\
├── previous-release\
└── current-release\
```

This supports:

- diffing;
- regression review;
- reproducibility checks.

It is not required for ordinary users.

---

# 46. Backup Layout

A complete backup should preserve the entire project state.

Recommended conceptual backup:

```text
Backup\
└── TopazServer\
    ├── Creator
    ├── Config
    ├── Certs
    ├── mirrored hosts
    ├── manifests
    ├── reports
    └── recovery state
```

Do not back up only model files if long-term recoverability matters.

---

# 47. What Must Be Included in a Trusted Backup

At minimum, preserve:

- physical repository assets;
- current Creator;
- matching generated Downloader;
- matching Verifier;
- matching Repeater;
- Manifest Index;
- Server Assets;
- Discovered Assets;
- unresolved/fixed recovery state;
- relevant reports.

Certificate material can be regenerated, but preserving current configuration can still be useful.

---

# 48. Backup After Verification

Best backup point:

```text
Downloader complete
      +
Verifier PASS
      +
no unresolved recovery
```

This creates a known-good snapshot.

---

# 49. Restore Layout

Restore the directory tree intact where possible.

After restore:

```text
run Verifier
```

before depending on the repository.

A successful file copy does not prove that all files and manifests still match.

---

# 50. Moving the Repository

If you move the entire repository to another filesystem:

1. preserve directory structure;
2. preserve case where applicable;
3. preserve all manifests;
4. preserve generated tools;
5. rerun Verifier;
6. retest Repeater.

Do not assume all internal path relationships survive a partial move.

---

# 51. Case Sensitivity

Windows filesystems are commonly case-insensitive.

Linux filesystems are commonly case-sensitive.

Therefore:

```text
Model.tz
```

and:

```text
model.tz
```

can behave differently across platforms.

Keep generated path names exactly as produced.

---

# 52. Path Separators

Generated Python code should handle platform path separators appropriately.

Conceptually:

```text
Windows: \
Linux/macOS: /
```

Users should not manually rewrite manifest paths unless the current format explicitly requires platform-specific editing.

---

# 53. Spaces in Paths

The project can work from directories containing spaces if paths are quoted correctly.

Example:

```powershell
cd "C:\My Topaz Server"
```

However, a simple stable path such as:

```text
C:\TopazServer
```

reduces command-line mistakes.

---

# 54. Parentheses in Creator Filename

The Creator filename includes parentheses around the build number.

Example:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

In PowerShell, quote the filename:

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

---

# 55. Permissions

The project root should be writable by the normal user running:

- Creator;
- Downloader;
- Verifier;
- Repeater.

Administrative privileges should be needed only for narrow platform tasks such as:

- system certificate installation;
- hosts-file changes.

---

# 56. Do Not Run the Entire Repository as Administrator/Root by Default

Normal repository files should remain owned/managed by the ordinary user where practical.

Running everything elevated can create:

- root-owned files on Linux;
- permission mismatches;
- unnecessary security exposure.

Use privilege only when the generated helper requests it for a system-level operation.

---

# 57. Linux Ownership

On Linux, check ownership if later normal-user runs cannot write generated files.

Example:

```bash
ls -l
```

If a previous elevated run created root-owned project files, correct ownership deliberately before continuing.

---

# 58. Windows File Locking

On Windows, files can be temporarily locked by:

- antivirus;
- text editors;
- running Python processes;
- backup software.

A locked manifest or generated program can cause regeneration or replacement failure.

Close unnecessary processes before retrying.

---

# 59. Antivirus / Endpoint Security

Large model files and generated scripts can be scanned by endpoint security.

This may cause:

- temporary file locks;
- slower hashing;
- quarantine;
- delayed rename/promotion.

If a file unexpectedly disappears, check security-software history before assuming the Downloader deleted it.

---

# 60. Filesystem Choice

A repository containing very large assets benefits from a filesystem that supports:

- large files;
- long paths where needed;
- stable metadata;
- reliable permissions.

Avoid filesystems with restrictive maximum file sizes.

---

# 61. FAT32 Warning

FAT32 has a 4 GB per-file size limit.

Some Topaz video/support assets can exceed that.

Therefore FAT32 is not appropriate for a complete large repository.

Use a filesystem that supports the largest expected asset.

---

# 62. Network Filesystems

A network-mounted repository can work differently from a local disk.

Potential issues include:

- file locking;
- latency;
- partial-write semantics;
- rename behavior;
- permission mapping.

If integrity-sensitive operations behave unexpectedly, test on local storage to isolate filesystem effects.

---

# 63. SSD vs. HDD

The directory structure is the same on SSD or HDD.

Performance differs.

Operations most affected include:

- SHA-256 scans;
- large ZIP reads;
- repository verification;
- large file repair.

SSD storage generally improves verification and access speed.

---

# 64. Free Space Planning

Allow space for:

```text
final repository
+
partials
+
temporary repair candidates
+
reports
+
backups if local
```

Do not plan free space based only on the final expected physical-file size.

---

# 65. Large Temporary Files

A repair can temporarily require:

```text
old file
+
new candidate
```

at the same time.

For multi-gigabyte assets, this can significantly increase temporary space requirements.

---

# 66. Cleaning Partial Files

Do not routinely delete partial files while the Downloader is running.

After a clean verified repository is established, stale partials can be reviewed.

If uncertain whether a partial is active, preserve it until the current run finishes.

---

# 67. Cleaning Old Reports

Old reports can be useful for engineering history.

For normal users, reports can be archived after:

- issue resolved;
- Verifier passes;
- backup created.

Do not delete unresolved recovery evidence prematurely.

---

# 68. Cleaning Old Error.txt

Only remove or archive Error.txt after:

- referenced recovery is complete;
- manifests are reconciled;
- Verifier passes;
- current application test succeeds.

Do not use deletion as a way to silence unresolved state.

---

# 69. Cleaning Old Certificates

Use the generated certificate-removal helper.

Do not simply delete certificate files while leaving stale trust-store entries installed.

Filesystem cleanup and system trust cleanup are separate operations.

---

# 70. Active vs. Generated Files

The project contains several file classes.

## Source

Example:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

## Generated programs

```text
Downloader
Verifier
Repeater
```

## Generated metadata

```text
Manifest Index
Server Assets
Discovered Assets
```

## Runtime state

```text
Error.txt
reports
partials
```

## Repository assets

```text
models
archives
configuration resources
```

## Platform state

```text
certificates
launchers
trust helpers
```

Understanding these classes helps avoid accidental deletion.

---

# 71. Files That Can Usually Be Regenerated

The Creator can regenerate much of the project machinery, including:

- generated Python tools;
- launch helpers;
- embedded support resources;
- current manifests from current inventory and preserved state.

However, regeneration is not a reason to casually delete valid discovered/recovered metadata.

---

# 72. Files That Are Expensive to Recreate

Large repository assets can require substantial download time.

Examples:

- video models;
- multi-gigabyte ZIPs;
- old upstream assets.

Back these up carefully.

---

# 73. Files That May Be Impossible to Recreate

Historical assets can disappear upstream.

Once gone, the only remaining trusted copy may be:

- your repository;
- your backup;
- another preserved trusted source.

Long-term preservation is a core reason for maintaining the full repository.

---

# 74. Files That Should Be Treated as Evidence

During troubleshooting, preserve:

- Error.txt;
- bad hash reports;
- one-sided manifests;
- partial files involved in a defect;
- logs;
- exact Creator version.

These can help reproduce and diagnose state-consistency defects.

---

# 75. Directory Structure and Recovery

The recovery subsystem depends on consistent locations for:

- Error.txt;
- discovered manifests;
- server manifests;
- recovered file path;
- reports.

Moving only one of those pieces can make an otherwise valid recovery appear incomplete.

---

# 76. Directory Structure and Verifier

The Verifier expects the current manifest-to-file mapping.

If a file is moved manually:

```text
physical file exists somewhere
```

but:

```text
not at expected path
```

the Verifier can correctly report it as missing.

The correct fix is to restore the expected mapping, not alter verification arbitrarily.

---

# 77. Directory Structure and Repeater

The Repeater serves the path defined by current Server Assets.

If a file is moved without updating generated state:

```text
route exists
+
file path missing
=
serve failure
```

Keep repository movement controlled.

---

# 78. Directory Structure and Downloader

The Downloader uses the same manifest mapping to determine where to write or repair an asset.

This shared mapping is what keeps:

```text
Downloader
Verifier
Repeater
```

aligned.

---

# 79. Directory Structure and Certificates

Certificates are operationally separate from repository assets.

Moving model directories should not require certificate reinstallation.

Likewise, certificate rotation does not require redownloading model assets.

---

# 80. Directory Structure and Hosts/DNS

Hosts/DNS routing points hostnames to the local server IP.

It does not depend on the internal filesystem layout directly.

The Repeater bridges:

```text
network request
```

to:

```text
filesystem path
```

using current manifest state.

---

# 81. Developer Workspace

For engineering work, a useful conceptual separation is:

```text
Project\
├── stable\
├── development\
├── generated-artifacts\
├── test-repositories\
└── notes\
```

This prevents a development test from modifying the only trusted repository.

This is an optional engineering organization, not the required runtime directory layout.

---

# 82. Test Repository Copies

When testing destructive integrity scenarios, use a copy or temporary repository where possible.

Examples:

- TOCTOU manifest replacement;
- partial-file mixing;
- simulated manifest write failure;
- bad SHA-256 injection.

Do not intentionally corrupt the only known-good repository.

---

# 83. Temporary Test Manifests

Targeted tests should use temporary manifest files where possible.

This allows reproduction of failure conditions without changing production state.

After testing, the temporary directory can be removed safely.

---

# 84. Stable and Development Build Separation

Stable release files should remain clearly identifiable from archived development artifacts.

Development candidates should not be mistaken for the stable public runtime package.

Archive development artifacts separately.

---

# 85. Suggested Root Naming

Simple names reduce errors.

Good examples:

```text
C:\TopazServer
D:\TopazServer
/home/user/TopazServer
```

Avoid unnecessarily deep paths if possible.

---

# 86. Long Path Considerations

Some mirrored URLs can create deep directory structures.

On Windows, long-path behavior can depend on system configuration and Python/runtime behavior.

A short project root reduces risk.

---

# 87. Symbolic Links

Do not introduce symlinks or junctions casually into integrity-sensitive repository paths.

They can complicate:

- path identity;
- backups;
- archive validation;
- security review.

Use them only if the current project explicitly supports the arrangement.

---

# 88. Archive / ZIP Safety

When storing release bundles or test artifacts:

- avoid path traversal entries;
- avoid unexpected symlinks;
- validate archive structure;
- preserve generated relative paths.

Release engineering should verify ZIP CRC and safe path behavior where applicable.

---

# 89. File Encoding

Generated Python and JSON files should remain in the encoding produced by the Creator.

Manual re-saving in another encoding can change:

- byte-level hash;
- parsing behavior;
- line endings.

Avoid unnecessary text-editor rewrites of generated files.

---

# 90. Newline Differences

Windows and Unix platforms can use different newline conventions.

Generated files should be treated as exact artifacts when integrity or generated-output comparison matters.

A text editor that silently rewrites line endings can cause unexpected diffs.

---

# 91. File Timestamps

Timestamps can help troubleshooting but are not integrity authority.

Do not trust a file solely because its timestamp looks correct.

Use SHA-256 and manifest state.

---

# 92. File Extensions

Extensions help identify file type but are not trust authority.

Examples:

```text
.zip
.tz
.json
.xml
.py
```

A file with the correct extension can still contain wrong bytes.

---

# 93. Protecting the Config Directory

The generated configuration area contains integrity-sensitive state.

Avoid allowing unrelated programs to:

- rewrite manifests;
- clean temporary files blindly;
- sync-conflict JSON files;
- auto-format generated Python.

Treat it as application configuration, not a general scratch directory.

---

# 94. Cloud Sync Considerations

Putting the active project under a cloud-sync folder can introduce:

- concurrent file replacement;
- conflict copies;
- delayed writes;
- timestamp changes;
- TOCTOU-like manifest replacement.

If using cloud backup, prefer backing up a known-good snapshot rather than actively syncing the live integrity-sensitive directory during operations.

---

# 95. Antivirus Exclusions

Do not disable security software globally.

If endpoint scanning demonstrably interferes with large files or generated scripts, use the narrowest appropriate local configuration and understand the risk.

Preserve integrity verification regardless.

---

# 96. Repository Read-Only Archives

A verified archival copy can be stored read-only where practical.

Benefits:

- protects against accidental modification;
- preserves historical state;
- provides rollback source.

Use a working copy for active updates.

---

# 97. Versioned Backups

A useful strategy is:

```text
Backups\
├── previous-release\
├── 7.0.3-262\
└── future-release\
```

Each snapshot should preserve the matching manifest/tool set.

---

# 98. Backup Naming

Include:

```text
version
build
date
verification state
```

Example:

```text
TopazServer-7.0.3-262-VERIFIED-2026-09-17
```

This makes later restoration less ambiguous.

---

# 99. Verification Marker

If you maintain a manual backup note, record:

```text
Verifier PASS
date
Creator version
Build
```

Do not treat a filename marker alone as proof; rerun the Verifier after restore.

---

# 100. Current Directory State Checklist

A healthy active installation should have:

- [ ] current Creator source;
- [ ] current generated Downloader;
- [ ] current generated Verifier;
- [ ] current generated Repeater;
- [ ] current Manifest Index;
- [ ] current Server Assets;
- [ ] current Discovered Assets if applicable;
- [ ] repository host/resource directories;
- [ ] certificate helpers;
- [ ] no unresolved accidental build mixing;
- [ ] Error.txt reviewed if present;
- [ ] enough free disk space.

---

# 101. Backup Checklist

Before backup:

- [ ] Downloader completed.
- [ ] Verifier passed.
- [ ] Recovery state is resolved or intentionally preserved.
- [ ] Current Creator is included.
- [ ] Generated configuration area is included.
- [ ] Mirrored host directories are included.
- [ ] Relevant reports are included.
- [ ] Certificate/config helpers are included if preserving full runtime state.

---

# 102. Restore Checklist

After restore:

- [ ] Directory tree restored intact.
- [ ] Current/matching Creator identified.
- [ ] Generated configuration files belong to the same release set.
- [ ] File permissions are correct.
- [ ] No partial copy remains.
- [ ] Verifier is run.
- [ ] Certificate state is checked.
- [ ] Repeater is restarted.
- [ ] Application test is repeated.

---

# 103. Cleanup Checklist

Before deleting any file:

- [ ] Determine whether it is current, stale, or unresolved.
- [ ] Check whether it is referenced by a manifest.
- [ ] Check whether it is part of recovery evidence.
- [ ] Check whether it is needed for legacy support.
- [ ] Confirm a verified backup exists if the file is valuable.
- [ ] Prefer generated cleanup helpers where available.

---

# 104. Directory Troubleshooting: File Exists but Tool Cannot Find It

Check:

- exact path;
- case;
- host directory;
- manifest local-path mapping;
- current working directory;
- release mismatch.

Do not move the file blindly until you know the expected location.

---

# 105. Directory Troubleshooting: Repeater Cannot Serve File

Check:

```text
Server Assets mapping
      ↓
local path
      ↓
physical file
```

If the route resolves but the file is absent, run Downloader and Verifier.

---

# 106. Directory Troubleshooting: Verifier Reports Missing After Move

The move likely changed the expected path relationship.

Restore the directory layout or regenerate/reconcile with the current Creator if the project officially supports the new root.

---

# 107. Directory Troubleshooting: Permission Denied

Check:

- user ownership;
- file mode;
- Windows ACL;
- read-only flag;
- antivirus lock;
- root/admin-owned files from previous elevated run.

Correct permissions rather than permanently running everything elevated.

---

# 108. Directory Troubleshooting: Duplicate Config Files

If you have multiple similarly named copies of a generated manifest or configuration file, do not assume which one is active.

Use the current generated configuration and Manifest Index to identify the expected file.

Archive extras outside the active generated configuration area.

---

# 109. Directory Troubleshooting: Multiple Error.txt Files

If several project copies exist, make sure the Creator is reading the Error.txt produced by the active Repeater.

A stale Error.txt in another directory can create confusion.

---

# 110. Directory Troubleshooting: Old Repeater Starts

If launching the server starts an older build:

- inspect launcher path;
- inspect active generated configuration;
- remove/archive obsolete generated files;
- regenerate with the current Creator.

---

# 111. Directory Troubleshooting: Wrong Certificate Helper

Use the helper generated with the current Repeater release.

Old certificate helpers can implement different lifecycle behavior.

---

# 112. Directory Troubleshooting: Backup Too Small

A suspiciously small backup may have excluded large host/resource directories.

Compare:

- unique physical file count;
- total repository size;
- directory list;
- Verifier result after restore.

---

# 113. Directory Troubleshooting: FAT32 Copy Fails

If copying to FAT32 and a large file fails around 4 GB, use a filesystem that supports larger files.

Do not split repository files manually unless the project explicitly supports split storage.

---

# 114. Directory Troubleshooting: Cloud Sync Creates Conflict Copies

Stop active sync while resolving the project state.

Identify the current trusted manifest set using the matching Creator/Manifest Index, then run the Verifier.

Avoid merging JSON conflict files manually.

---

# 115. Directory Troubleshooting: Hash Changes After Text Editor Save

Generated JSON/Python can change bytes due to:

- newline conversion;
- encoding;
- formatting;
- trailing whitespace.

Restore/regenerate the file rather than editing the expected hash to match.

---

# 116. Directory Structure Principles

The project follows several directory-management principles.

## Principle 1

```text
Keep one clear active project root.
```

## Principle 2

```text
Keep generated tools and manifests from the same build together.
```

## Principle 3

```text
Preserve hostname/path identity in the repository.
```

## Principle 4

```text
Do not treat partial/temp files as final assets.
```

## Principle 5

```text
Preserve reports and recovery evidence until resolved.
```

## Principle 6

```text
Back up metadata with physical assets.
```

## Principle 7

```text
Archive development/test builds separately from stable runtime state.
```

---

# 117. Directory Tree Example

A more complete conceptual tree:

```text
<TopazServer>\
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
├── Config\
│   ├── Topaz_Offline_Download_Creator_Downloader.py
│   ├── Topaz_Offline_Download_Creator_SHA256_Verifier.py
│   ├── Topaz_Offline_Download_Creator_Server_Repeater.py
│   ├── [Manifest Index]
│   ├── [Server Assets manifest]
│   ├── [Discovered Assets manifest]
│   ├── Topaz_Offline_Download_Creator_Error.txt
│   ├── [repair reports]
│   ├── [other reports]
│   └── [platform helpers]
│
├── Certs\
│   ├── [current certificate]
│   ├── [private key / TLS material]
│   ├── [install helper]
│   └── [removal helper]
│
├── models.topazlabs.com\
│   └── ...
│
├── image-models.topazlabs.com\
│   └── ...
│
├── models-r2.topazlabs.com\
│   └── ...
│
├── video-models.topazlabs.com\
│   └── ...
│
├── veai-models.topazlabs.com\
│   └── ...
│
├── et.topazlabs.com\
│   └── ...
│
├── api.topaz-labs.net\
│   └── ...
│
└── [other generated or supplemental resources]
```

Again, use the actual current Creator output as the source of truth for exact filenames and generated locations.

---

# 118. Directory Roles Summary

| Directory / File Class | Purpose |
| --- | --- |
| **Creator source** | Generates the project package |
| **Generated configuration area** | Generated tools, manifests, reports, recovery state |
| **Certificate area** | Local TLS certificate and platform trust helpers |
| **Hostname directories** | Mirrored physical repository assets |
| **Manifest Index** | Anchors expected manifest state |
| **Server Assets** | Maps known requests to local resources |
| **Discovered Assets** | Preserves recovered/discovered state |
| **Error.txt** | Records unresolved approved runtime requests |
| **Repair reports** | Describe repair/recovery work |
| **Partials/temp files** | Intermediate acquisition state |
| **Archive/test folders** | Optional engineering/history storage |

---

# 119. Where to Go Next

The next page documents the available command-line usage, normal invocation patterns, developer flags, and example commands:

**[14. Command-Line Reference](Command-Line-Reference)**

Related pages:

- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Troubleshooting](Troubleshooting)**

---

## Previous Page

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**

## Next Page

**[14. Command-Line Reference](Command-Line-Reference)**