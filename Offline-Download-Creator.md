# Offline Download Creator

> The **Offline Download Creator** is the generation, migration, recovery, and reconciliation engine for the **Topaz Offline Download Server**.

It produces the coordinated runtime package used to build, verify, and serve the offline repository.

For the overall system design, see **[Architecture / How It Works](Architecture-and-How-It-Works)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

Release-style source filename:

```text
Topaz_Offline_Download_Creator-7.0.3(262).py
```

The public project should be identified by version and build rather than by internal development filenames.

---

# 2. What the Creator Owns

The Creator is responsible for establishing the current coordinated project state.

Its major responsibilities are:

- validate the preserved inventory;
- load and validate existing persistent state;
- collect the application/version installation profile;
- derive active download/verification requirements;
- process approved runtime recovery information;
- migrate and reconcile previous valid state;
- generate manifests;
- generate the Downloader;
- generate the SHA-256 Verifier;
- generate the Server Repeater;
- generate platform launchers and helpers;
- generate certificate support files;
- generate embedded support resources;
- validate important generated behavior.

The Creator is therefore more than a script generator.

It is the component that defines how the pieces of the current release fit together.

---

# 3. What the Creator Does Not Own

The Creator does not replace the other major components.

```text
Creator
=
define / generate / migrate / reconcile
```

```text
Downloader
=
acquire / repair / install physical assets
```

```text
Verifier
=
independently validate final repository state
```

```text
Repeater
=
serve approved local routes
```

A successful Creator run does not prove that every selected physical asset is already present.

---

# 4. Why Generate the Package

The project could distribute unrelated copies of the Downloader, Verifier, Repeater, and manifests.

Instead, one Creator generates the coordinated set.

This keeps assumptions synchronized across:

- inventory;
- schemas;
- paths;
- integrity rules;
- install selection;
- recovery state;
- route ownership;
- platform helpers;
- certificate behavior.

Conceptually:

```text
one Creator release
       ↓
one coordinated generated state
```

rather than:

```text
unrelated Downloader
+
unrelated Verifier
+
unrelated Repeater
+
stale manifests
```

---

# 5. High-Level Creator Flow

A normal Creator run follows this general sequence:

```text
start Creator from <ProjectRoot>
      ↓
establish <ProjectRoot>/TopazServer/
      ↓
load / validate preserved inventory
      ↓
inspect existing generated project state
      ↓
collect installation selection
      ↓
save / validate selection
      ↓
process approved recovery state
      ↓
migrate / reconcile manifests
      ↓
generate current runtime package
      ↓
validate generated state
      ↓
offer to run generated launcher
```

The exact console wording can evolve, but these responsibilities remain distinct.

The Creator source remains in the parent project directory while the generated runtime package is built beneath:

```text
<ProjectRoot>/TopazServer/
```

---

# 6. Running the Creator

The current directory relationship is:

```text
<ProjectRoot>/
│
├── Topaz_Offline_Download_Creator-7.0.3(262).py
│
└── TopazServer/
    ├── Mirror/
    ├── Config/
    ├── Manifests/
    ├── Certs/
    ├── CA/
    └── Client-CA/
```

`TopazServer/` is generated beneath the directory containing the Creator.

The Creator itself does **not** need to be placed inside an already-existing `TopazServer/` directory.

## Windows

Example:

```powershell
cd C:\TopazProject
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

If the Python launcher is unavailable:

```powershell
python ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

The filename should be quoted because it contains parentheses.

## Linux / macOS

Example:

```bash
cd /path/to/topaz-project
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

After a successful generation, the major generated runtime areas are:

```text
TopazServer/Config/
TopazServer/Manifests/
TopazServer/Mirror/
TopazServer/Certs/
TopazServer/CA/
TopazServer/Client-CA/
```

For the complete layout, see **[Directory Structure](Directory-Structure)**.

---

# 7. Full Preserved Inventory

The Creator validates the complete frozen project inventory independently of the user's active installation selection.

Current frozen inventory summary:

```text
Snapshot Manifests          : 11
Logical Inventory Entries   : 1099
Known Logical Inventory Size: 229.91 GB
Unique Physical Files       : 927
Known Unique Physical Size  : 197.20 GB
```

These totals describe the preserved reference inventory.

They do not mean every user must download the entire set.

---

# 8. Why Logical and Physical Counts Differ

The Creator distinguishes:

```text
logical inventory entry
```

from:

```text
unique physical file
```

Multiple approved logical routes can map to one physical file.

Therefore:

```text
1099 logical entries
      ≠
1099 unique files
```

The current frozen state represents 927 unique physical files before dynamic discovered additions.

---

# 9. Installation Selection

The Creator asks which optional application/version groups are being installed.

The current selection model includes choices such as:

## Current

- Gigapixel 1.3.1;
- Photo 1.6.1;
- Video 1.6.1 **or** Video 1.7.0.

## Legacy

- Gigapixel 8.4.4;
- Photo AI 4.0.1;
- Video AI 7.1.5;
- Sharpen AI 4.1.0.

Shared Raw Models and mandatory recovery/discovery state remain enabled as required project state.

---

# 10. Video Selection

The current Video installation selection is mutually exclusive.

If Video is enabled, the Creator asks for one of:

```text
1.6.1
```

or:

```text
1.7.0
```

The active profile does not select both current Video inventories simultaneously.

This prevents the normal installation path from requiring both large Video generations when only one is intended.

---

# 11. Gigapixel Generation Note

The Creator treats:

```text
Gigapixel 8.4.4
```

as legacy and:

```text
Gigapixel 1.3.1
```

as the later post-reset line.

The numbering was reset, so 8.x should not be described as newer than 1.x.

---

# 12. Persistent Selection State

The resolved install profile is written as persistent generated state.

That allows the Downloader and Verifier to derive the same active requirements.

Conceptually:

```text
Creator selection
       ↓
saved validated profile
       ↓
Downloader requirements
       +
Verifier requirements
```

The two programs should not independently guess which application groups are active.

---

# 13. Selection Validation

The install profile is validated before use.

Important rules include:

- expected schema;
- expected keys;
- Boolean group selections;
- Raw Models required;
- dynamic recovery state required;
- incompatible current Video combinations rejected.

Malformed or incomplete selection state fails closed rather than being silently guessed.

---

# 14. Selected Size

After resolving the install profile, the Creator can calculate the known selected physical size.

This provides a more useful estimate than assuming the full frozen repository must always be downloaded.

Conceptually:

```text
selected application groups
        ↓
resolve shared physical files
        ↓
calculate selected known size
```

Unknown-size records, where present, are reported separately rather than being silently treated as zero-cost.

---

# 15. Selection Changes and Repair State

A saved SHA-256 repair list belongs to a particular required repository state.

If the installation selection changes, stale repair state may no longer describe the active requirements.

The Creator therefore removes incompatible stale repair state when the changed selection makes it unsafe to reuse.

This prevents an old repair plan from being applied blindly to a new active installation profile.

---

# 16. Full Inventory Still Gets Validated

Selection reduces active requirements, but it does not make excluded frozen inventory structurally irrelevant.

The Creator still validates the complete preserved inventory.

This keeps the project reference set coherent even when the user downloads only part of it.

Therefore:

```text
not selected for active download
      ≠
ignored by Creator inventory validation
```

---

# 17. Main Generated Runtime Programs

The Creator generates three primary Python runtime roles beneath:

```text
TopazServer/Config/
```

Current portable generated filenames are:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

Creator console output can also display compact aliases such as:

```text
~Downloader.py
~SHA256_Verifier.py
~Server_Repeater.py
```

Those compact names are presentation aliases for the generated roles.

They should not be treated as alternate files that the user needs to create manually.

---

# 18. Downloader Generation

The generated Downloader receives the inventory and integrity data required to:

- validate existing files;
- download selected missing assets;
- repair invalid assets;
- handle partial/resume state;
- enforce transfer limits;
- stage and promote candidates;
- process applicable recovery/discovered inventory;
- report unresolved acquisition state.

See **[Downloader](Downloader)**.

---

# 19. Verifier Generation

The generated SHA-256 Verifier receives the current integrity and manifest state needed to:

- derive the same selected requirements;
- inspect required physical files;
- check expected size;
- check authoritative SHA-256;
- validate manifest relationships;
- validate recovered/discovered state;
- report final repository consistency.

See **[SHA-256 Verifier](SHA-256-Verifier)**.

---

# 20. Repeater Generation

The generated Repeater receives the current local serving state needed to:

- listen for supported local requests;
- identify host/path relationships;
- handle local HTTP/HTTPS behavior;
- maintain SNI-aware HTTPS connections;
- serve known repository files;
- deny unowned routes;
- record approved unresolved runtime requests.

See **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 21. Generated Programs Are a Matched Set

Do not intentionally combine:

```text
current Creator
+
old Downloader
+
different Verifier
+
stale Repeater
+
unrelated manifests
```

unless performing a controlled developer experiment.

The generated components can share assumptions about:

- schema;
- inventory;
- install selection;
- manifest integrity;
- path layout;
- recovery behavior;
- route ownership;
- certificate state.

For normal use, regenerate the coordinated package with the current Creator.

---

# 22. Manifest Generation

The Creator generates and reconciles the structured state used by the runtime programs beneath:

```text
TopazServer/Manifests/
```

Important roles include:

```text
Manifest Index
Server Assets
Discovered Inventory
Discovered Assets
captured / frozen application inventories
```

These are operational inputs, not merely documentation.

They help define:

- what resources are known;
- what integrity metadata applies;
- what physical path is expected;
- what local routes are owned;
- what recovered state must survive reruns.

---

# 23. Manifest Index

The Manifest Index acts as an integrity-aware anchor for the expected manifest set.

The important relationship is:

```text
expected manifest identity
      ↓
expected manifest bytes
      ↓
validate
      ↓
consume those same bytes
```

This prevents a different manifest from inheriting trust merely because it later occupies the same pathname.

See **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**.

---

# 24. Server Assets

Server Assets represents known server-visible resource relationships.

It can associate:

- hostname;
- request path/URL;
- local path;
- size;
- SHA-256;
- alias relationships;
- provenance.

The Creator reconciles this state so the Repeater has an explicit route/resource map rather than exposing arbitrary repository files.

---

# 25. Discovered Inventory

Discovered Inventory preserves recovered model/package inventory that was not part of the original frozen application manifests.

This allows runtime discoveries to persist without rewriting the frozen inventory as though the new records had always been present.

The Creator validates and carries this state forward when it remains compatible.

---

# 26. Discovered Assets

Discovered Assets preserves recovered support/static asset state and its integrity/provenance relationships.

A discovered record is not automatically authoritative merely because it exists.

The Creator must reconcile it with the physical repository and any required server-visible state.

---

# 27. Error.txt Recovery Bridge

The runtime recovery bridge is:

```text
Topaz_Offline_Download_Creator_Error.txt
```

The Repeater can record approved unresolved requests there.

On a later Creator run:

```text
Error.txt
   ↓
classify request
   ↓
evaluate source
   ↓
recover when possible
   ↓
measure / validate
   ↓
update persistent state
   ↓
reconcile
```

See **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**.

---

# 28. Recovery Is More Than Downloading

A recovered file is only part of the recovery operation.

A complete recovery can require:

- acceptable request identity;
- acceptable retrieval source;
- safe installation path;
- measured size;
- measured or authoritative SHA-256;
- provenance;
- Discovered Inventory or Discovered Assets;
- Server Assets where required;
- Manifest Index update;
- correct unresolved-report transition.

Therefore:

```text
bytes downloaded
      ≠
recovery complete
```

---

# 29. Found vs. Fixed

The Creator preserves the distinction:

```text
Found
≠
Fixed
```

A resource can be found without the related repository state being fully reconciled.

An unresolved item should not be treated as fixed until the required state has been completed successfully.

---

# 30. Rerunnable Recovery

Recovery is designed to survive interruption between state writes.

On rerun, the Creator must be able to:

```text
inspect surviving state
      ↓
validate reusable parts
      ↓
repair missing relationships
      ↓
avoid duplicate records
      ↓
complete reconciliation
```

This is important because a multi-file recovery update is not one atomic filesystem transaction.

---

# 31. Request Identity vs. Retrieval Source

The application-facing request and the file-source URL do not always have to be identical.

The Creator can preserve:

```text
application-facing route
```

while recording:

```text
actual accepted retrieval source
```

This is especially useful for legacy resources where an exact HTTPS retrieval source differs from the URL used by the application.

The mapping must remain explicit.

---

# 32. Provenance

For recovered state, useful provenance can include:

- observed request URL;
- actual retrieval URL;
- protocol relationship;
- local alias;
- measured size;
- measured SHA-256;
- recovery classification.

A measured SHA-256 provides exact-byte evidence for the recovered file.

It should not be described as a preexisting publisher-authoritative digest unless it actually was one.

---

# 33. Migration

A Creator rerun can carry valid state forward from an older generated installation.

Migration may be required when:

- schemas change;
- generated fields change;
- recovery records evolve;
- integrity metadata becomes stronger;
- route/state relationships change.

The goal is:

```text
preserve valid learned state
+
apply current rules
=
current consistent state
```

Migration is not blind copying.

---

# 34. Reconciliation

Reconciliation resolves state that may have been produced at different times.

Conceptually:

```text
current frozen inventory
        +
previous valid Server Assets
        +
previous valid discovered state
        +
current repository
        ↓
reconciliation
        ↓
current coherent manifests
```

A record appearing on only one required side can indicate incomplete state.

---

# 35. Existing Physical Repository

Rerunning the Creator from `<ProjectRoot>` does not require deleting the existing `TopazServer/Mirror/` physical repository.

The intended model is:

```text
existing repository
      ↓
Creator validates/reconciles metadata
      ↓
new generated package
      ↓
Downloader keeps valid files
      ↓
only missing/invalid/newly selected assets require work
```

This is essential for a large preserved repository.

---

# 36. Missing Physical Resources

The Creator can know that a file belongs in the active repository even when the physical file is absent.

Responsibility remains separated:

```text
Creator:
defines expected state

Downloader:
obtains / repairs physical state

Verifier:
confirms final state
```

The Creator does not need to transfer every normal model asset itself.

---

# 37. Supplemental Inventory

The Creator also carries supplemental package inventories associated with particular application/model families.

Current examples include:

- Video AI 7.1.5 extra packages;
- Video 1.6.1 extra packages;
- Starlight 2.5 supplemental package state.

These records are included in the inventory and integrity model rather than being treated as arbitrary extra downloads.

---

# 38. ZIP Validation Policy

Where authoritative SHA-256 exists:

```text
authoritative SHA-256
=
primary expected byte-identity check
```

Deep ZIP validation is mainly useful where no authoritative digest exists.

This avoids repeatedly scanning large archives when a stronger expected-byte check already exists.

---

# 39. Embedded Local Resources

The Creator generates controlled local support/test resources.

Examples include routes such as:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

These resources allow local routing and Downloader/Repeater behavior to be tested without depending on a large upstream model.

They should be regenerated by the Creator rather than manually recreated.

---

# 40. Platform Helpers

The Creator generates platform-specific integration for:

```text
Windows
Linux
macOS
```

The main interactive launchers are generated beneath:

```text
TopazServer/Config/
```

and currently follow the release-version naming pattern:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

Additional certificate install/remove helpers are generated in the appropriate `TopazServer/`, `Certs/`, and `Client-CA/` locations.

Platform integration can include:

- launchers;
- certificate installation helpers;
- certificate removal helpers;
- hosts/network setup;
- privilege/elevation handling.

The core repository semantics remain shared while system integration differs by platform.

---

# 41. Certificate Support Generation

The current local HTTPS architecture uses:

```text
Topaz Offline Root CA
        ↓
CA-signed server certificate
```

The Creator-generated environment supports:

- public Root CA distribution/install helpers;
- server-side private key protection;
- local trust checks;
- short Root CA lifetime;
- rotating server-leaf certificate;
- authenticated removal helpers.

The Root CA is valid for up to approximately four hours.

The server certificate rotates approximately every 30 minutes.

See **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**.

---

# 42. Private Key Boundary

Client/trust installation helpers should contain only the public Root CA material required for trust.

The Root CA private key remains server-side.

Conceptually:

```text
client helper
=
public CA only
```

not:

```text
client helper
=
CA private key
```

This boundary is checked by the generated package validation.

---

# 43. Generated Launcher

The Creator generates the platform launcher used to enter the normal download/verify/setup/server flow.

Current launcher location:

```text
TopazServer/Config/
```

Current release-version filenames are:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

The launcher coordinates work such as:

```text
generated-program validation
        ↓
Downloader / repair handling
        ↓
Verifier
        ↓
Local HTTPS Setup
        ↓
Network / Hosts Setup
        ↓
Repeater Server
```

Use the launcher produced by the current Creator instead of a copied helper from another release.

---

# 44. Creator Output

A normal Creator run can display:

- loaded inventory groups;
- file counts and known sizes;
- logical/physical inventory totals;
- approved host alias totals;
- collision-report location;
- generated program paths;
- generated launcher path;
- installation selection;
- selected known size;
- recovery results;
- validation failures.

The exact presentation can evolve without changing the underlying architecture.

---

# 45. Collision Reporting

Logical routes can converge on local destinations.

The Creator generates a destination-collision report so these relationships can be audited instead of silently flattening URL identity.

Current report location:

```text
TopazServer/Config/
Topaz_Offline_Download_Creator_Destination_Collisions.txt
```

Creator console output can use a shorter display form, but the generated report retains the full filename above.

The report is an audit artifact.

It does not itself authorize deduplication, route ownership, or expected file integrity.

---

# 46. Self-Test

The Creator contains a consolidated developer/release self-test.

It exercises major categories such as:

```text
Manifest / Database
Route Ownership
HTTP / Range Behavior
Recovery
Embedded Assets
Server Assets
Generated Programs
Certificate Code
Determinism
```

The self-test is a deeper release-validation mode and is not required for every ordinary user regeneration.

See **[Testing & Self-Test](Testing-and-Self-Test)**.

---

# 47. Expected Rejection

Some self-test cases intentionally provide invalid state.

Correct behavior can be:

```text
invalid test input
      ↓
REJECTED
      ↓
self-test PASS
```

The important question is whether the rejection was expected by that test.

A rejection is not automatically a Creator failure.

---

# 48. Generated Artifact Validation

Creator source validity alone is not enough because the Creator emits executable programs.

Release validation checks the generated package as well.

Important generated artifacts include:

- Downloader;
- Verifier;
- Repeater;
- launchers;
- manifests;
- embedded resources;
- certificate helpers.

A change in Creator templates can affect generated behavior even when the surrounding Creator runtime logic is unchanged.

---

# 49. Deterministic Generation

Equivalent project state should produce semantically equivalent generated output.

Determinism helps distinguish:

```text
intentional change
```

from:

```text
unexpected generated drift
```

It is particularly useful when comparing release candidates and proving that a source cleanup did not alter generated runtime behavior.

---

# 50. What a Successful Creator Run Means

A successful normal Creator run establishes that a coherent current package was generated and its required generation checks completed.

It does **not** establish that:

```text
every selected physical file is already present
```

The complete user workflow remains:

```text
Creator
   ↓
Downloader
   ↓
Verifier
   ↓
Repeater / application test
```

---

# 51. Creator Success vs. Repository Success

These are different milestones.

```text
Creator success
=
current project state generated/reconciled
```

```text
Downloader complete
=
required physical acquisition/repair completed
```

```text
Verifier PASS
=
selected repository independently validates
```

```text
server test PASS
=
local serving behavior validated
```

Do not use one result as a substitute for the others.

---

# 52. When to Rerun the Creator

Rerun the Creator when:

- installing the project initially;
- upgrading the Creator;
- changing the application/version selection;
- processing approved Error.txt recovery;
- regenerating missing project files;
- migrating/reconciling older state;
- recovering from generated-package damage.

A rerun should normally preserve valid physical and learned state.

---

# 53. Changing the Installation Profile

To add or remove an optional application/version group:

```text
rerun Creator
      ↓
choose new install profile
      ↓
save / validate profile
      ↓
generate/reconcile
      ↓
run Downloader
      ↓
run Verifier
```

Removing an application from the selected profile does not inherently require deleting its already-preserved physical files.

---

# 54. Upgrade Workflow

A safe project upgrade is:

```text
verify old repository
      ↓
create backup
      ↓
run current Creator
      ↓
select desired profile
      ↓
migrate/reconcile preserved state
      ↓
run current Downloader
      ↓
run current Verifier
      ↓
restart current Repeater
      ↓
retest applications
```

Do not discard old known-good state until the new generated environment has been validated.

---

# 55. Backup Point

The preferred repository backup point is not merely the end of Creator generation.

Use:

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

Preserve the Creator and generated metadata together with the physical repository.

---

# 56. Avoid Manual Manifest Editing

Normal users should not repair project state by manually editing:

- expected SHA-256;
- discovered records;
- Server Assets;
- Manifest Index;
- install-selection state.

Manual edits can create state that appears plausible but no longer satisfies the project's integrity relationships.

Rerun the Creator and allow migration/reconciliation to perform the supported repair path.

---

# 57. Creator Failure Handling

If generation fails:

1. preserve the console output;
2. preserve the existing repository;
3. preserve current manifests/recovery state;
4. do not delete Error.txt merely to clear the message;
5. do not mix in generated files from another release;
6. resolve the reported problem;
7. rerun the Creator.

A failed generation should remain visible rather than being converted into a false-success state.

---

# 58. User Interruption

If the user intentionally interrupts an interactive Creator operation, the operation should stop rather than silently continue into a fallback flow.

The project uses the conventional interrupted-process result:

```text
130
```

for relevant user-cancel paths.

The install-selection prompt also treats lack of interactive input as a distinct failure rather than guessing a new profile.

---

# 59. Creator Responsibility Summary

| Area | Creator responsibility |
| --- | --- |
| **Directory Layout** | Generate/manage runtime state beneath `<ProjectRoot>/TopazServer/` |
| **Frozen Inventory** | Validate the complete preserved reference inventory |
| **Install Selection** | Collect, validate, save, and resolve active requirements |
| **Downloader** | Generate the current acquisition/repair program |
| **Verifier** | Generate the matching independent integrity verifier |
| **Repeater** | Generate the current local serving runtime |
| **Manifest Index** | Generate the integrity-aware manifest anchor |
| **Server Assets** | Generate/reconcile server-visible asset state |
| **Discovered Inventory** | Preserve/reconcile recovered model/package inventory |
| **Discovered Assets** | Preserve/reconcile recovered support/static state |
| **Recovery** | Process approved unresolved runtime observations |
| **Migration** | Carry trustworthy previous state into the current format |
| **Embedded Resources** | Generate controlled local support/test resources |
| **Platform Helpers** | Generate Windows/Linux/macOS integration |
| **Certificate Helpers** | Generate current local TLS trust/cleanup support |
| **Self-Test** | Exercise important generated behaviors for release validation |

---

# 60. Where to Go Next

The next page documents the generated program responsible for physical repository acquisition and repair:

**[6. Downloader](Downloader)**

Related pages:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Supported Applications & Versions](Supported-Applications-and-Versions)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**

## Next Page

**[6. Downloader](Downloader)**
