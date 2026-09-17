# Architecture / How It Works

> This page explains the internal architecture of the **Topaz Offline Download Server** and how the Creator, Downloader, Verifier, manifests, recovery system, and HTTPS Server / Repeater work together.

For installation instructions, see **[Installation & Quick Start](Installation-and-Quick-Start)**.

---

# 1. Architectural Overview

The Topaz Offline Download Server is not a single program.

It is a coordinated system made up of several generated tools, manifest files, repository data, platform helpers, and runtime services.

At a high level, the system performs six jobs:

1. **Describe** the known Topaz asset inventory.
2. **Download** required assets into a local repository.
3. **Verify** the physical repository against integrity metadata.
4. **Serve** those assets through locally controlled HTTP/HTTPS endpoints.
5. **Observe** previously unknown application requests.
6. **Recover and reconcile** newly discovered assets without silently weakening repository integrity.

The overall architecture is:

```text
                    ┌─────────────────────────┐
                    │ Offline Download Creator│
                    └────────────┬────────────┘
                                 │
              Generates tools, manifests, helpers
                                 │
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
          ▼                      ▼                      ▼
┌─────────────────┐   ┌─────────────────────┐   ┌────────────────────┐
│    Downloader   │   │   SHA-256 Verifier │   │ Server / Repeater  │
└────────┬────────┘   └──────────┬──────────┘   └─────────┬──────────┘
         │                       │                        │
         │ writes/checks         │ reads/checks           │ serves
         ▼                       ▼                        ▼
┌────────────────────────────────────────────────────────────────────┐
│                     Offline Asset Repository                       │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
                               ▼
                 ┌──────────────────────────┐
                 │ Manifest / Inventory Data│
                 └────────────┬─────────────┘
                              │
                ┌─────────────┴──────────────┐
                │                            │
                ▼                            ▼
     ┌────────────────────┐       ┌──────────────────────┐
     │ Known Server Assets│       │ Discovered Assets    │
     └────────────────────┘       └──────────┬───────────┘
                                             │
                                             ▼
                                   Recovery / Reconciliation
```

---

# 2. Design Principle: Separate Generation, Download, Verification, and Serving

A central design choice is that the project does **not** put every responsibility into one large runtime program.

Instead, each major function is separated.

## Creator

The Creator is responsible for generating the current project state.

It produces:

- the Downloader;
- the SHA-256 Verifier;
- the Server Repeater;
- manifest and inventory files;
- embedded support assets;
- platform helpers;
- certificate helpers;
- launchers;
- other generated configuration.

The Creator is therefore the source of the generated package structure.

---

## Downloader

The Downloader is responsible for constructing and repairing the physical asset repository.

It performs tasks such as:

- downloading known assets;
- validating existing files;
- checking expected sizes;
- checking SHA-256 values;
- resuming or replacing eligible downloads;
- retrying failures;
- performing repair downloads;
- updating download-related reports.

The Downloader does not replace the Verifier.

---

## SHA-256 Verifier

The Verifier independently checks the resulting repository.

Its purpose is to answer:

> Does the physical repository agree with the integrity state described by the current project manifests and inventory?

It validates the completed repository independently of the Downloader's normal transfer path.

---

## Server / Repeater

The Server Repeater is the application-facing component.

Its responsibilities include:

- accepting local requests;
- handling supported Topaz hostnames;
- serving HTTPS;
- matching URL paths to local files;
- serving known resources;
- detecting unresolved requests;
- recording recovery information;
- preserving route and host distinctions where required.

This separation reduces the chance that a transfer success is mistaken for a verification success, or that runtime serving logic becomes responsible for rewriting repository trust state.

---

# 3. Creator as the Package Generator

The Creator is the starting point for the generated system.

Conceptually:

```text
Creator source
     │
     ├── embeds inventory
     ├── embeds configuration
     ├── embeds platform logic
     ├── embeds generated program templates
     └── embeds support resources
             │
             ▼
      Generated project package
```

The generated tools are intended to work together as one release set.

That means the following should normally come from the same Creator run:

```text
Downloader
Verifier
Server Repeater
Manifest Index
Server Assets
Discovered Assets
Platform launchers
Certificate helpers
Embedded support files
```

Mixing generated tools from different Creator revisions can create inconsistent expectations about:

- manifest format;
- file locations;
- integrity rules;
- recovery behavior;
- route ownership;
- certificate behavior.

For that reason, the generated package should be treated as a coordinated release unit.

---

# 4. The Offline Repository

The offline repository contains the physical files that will eventually be served to Topaz applications.

These can include:

- AI model files;
- ZIP archives;
- configuration resources;
- XML files;
- application support files;
- test resources;
- recovered runtime assets.

The repository is not trusted merely because files exist on disk.

Each file may have associated metadata such as:

```text
Logical identity
Source URL
Local path
Expected size
Expected SHA-256
Application association
Host association
Discovery provenance
Recovery state
```

The repository and the manifests together form the usable offline system.

---

# 5. Logical Assets vs. Physical Files

One important architectural distinction is the difference between a **logical asset record** and a **physical file**.

Multiple logical inventory entries can sometimes refer to the same underlying physical content.

Conceptually:

```text
Logical URL A ─┐
               ├──► Physical file X
Logical URL B ─┘
```

This means repository accounting can involve separate counts for:

- logical inventory entries;
- physical files;
- found files;
- missing files;
- repaired files.

A logical inventory count should therefore not automatically be interpreted as the number of unique files stored on disk.

This distinction is important when reading Downloader or Verifier reports.

---

# 6. Asset Identity

An asset can be identified by more than its filename.

Depending on the resource, meaningful identity may include:

```text
Hostname
URL path
Filename
Application family
Expected size
Expected SHA-256
Manifest record
```

Two URLs with the same filename are not necessarily interchangeable.

Likewise:

```text
same filename
      ≠
same logical asset
```

and:

```text
same byte content
      ≠
same request identity
```

The server therefore preserves URL and host relationships rather than flattening every resource into one undifferentiated filename pool.

---

# 7. Manifest Architecture

The project uses manifest/inventory files to describe the repository.

The architecture intentionally separates different classes of information.

At a high level:

```text
                  Manifest Index
                       │
           ┌───────────┴────────────┐
           │                        │
           ▼                        ▼
     Server Assets            Discovered Assets
           │                        │
           └──────────┬─────────────┘
                      ▼
              Physical Repository
```

The exact file formats are documented on **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**.

---

# 8. Server Assets

The Server Assets inventory describes assets that the local server can recognize as part of its known serving state.

A Server Asset record may contain information such as:

- request URL;
- hostname;
- local path;
- size;
- SHA-256;
- aliases;
- source information;
- resource metadata.

The Server Assets inventory is a key part of the runtime serving architecture because the Repeater needs a structured way to determine:

> What known local resource corresponds to this incoming Topaz request?

---

# 9. Discovered Assets

The Discovered Assets inventory records resources learned dynamically from application behavior or recovery activity.

This solves an important real-world problem:

> The original inventory cannot always know every resource that every application version may request.

A discovered record can preserve information about:

- the observed request;
- the recovered source;
- file integrity;
- provenance;
- relationship to the server inventory.

Discovered state is intentionally separate from the original known inventory because:

```text
Observed
   ≠
Automatically trusted
```

The recovery system exists to bridge that gap.

---

# 10. Why Two Manifest Roles Exist

The project uses separate server and discovery roles so that runtime discovery does not automatically rewrite the known server inventory without validation.

Conceptually:

```text
Unknown request
      │
      ▼
Discovered state
      │
      ▼
Recovery
      │
      ▼
Integrity established
      │
      ▼
Reconciliation
      │
      ▼
Server-visible state
```

This allows the project to distinguish between:

- a URL that was merely observed;
- a file that was downloaded;
- a file whose integrity was measured;
- a file whose provenance is known;
- a record that has been reconciled into the serving state.

That distinction is especially important when recovering assets after application runtime errors.

---

# 11. Manifest Index

The Manifest Index acts as an integrity-aware reference point for the manifest set.

Its purpose is to prevent the rest of the project from blindly trusting arbitrary manifest content.

Conceptually:

```text
Manifest Index
      │
      ├── identifies expected manifest
      ├── identifies integrity state
      └── anchors manifest loading
```

The Verifier and other components can use the index to ensure they are working with the expected generated manifest state.

This becomes important when detecting:

- accidental edits;
- stale files;
- inconsistent generated state;
- unexpected manifest replacement.

---

# 12. Download Architecture

The Downloader follows a validation-oriented workflow rather than a simple:

```text
GET URL → write file → done
```

The intended flow is closer to:

```text
Inventory record
      │
      ▼
Determine expected local path
      │
      ▼
Does file already exist?
      │
   ┌──┴───┐
   │      │
  Yes     No
   │      │
   ▼      ▼
Validate  Download
existing      │
file          ▼
   │      Transfer completed?
   │          │
   │       ┌──┴───┐
   │       │      │
   │      Yes     No
   │       │      │
   ▼       ▼      ▼
Integrity checks Retry / Report
   │
   ▼
Accept or repair
```

---

# 13. Existing-File Validation

The Downloader should not automatically redownload a file simply because the inventory references it.

Instead, if an expected file is already present, the Downloader can validate it against available authoritative metadata.

Where authoritative SHA-256 exists:

```text
Existing file
      │
      ▼
Size check
      │
      ▼
SHA-256 check
      │
   ┌──┴───┐
   │      │
 Match   Fail
   │      │
   ▼      ▼
 Keep    Repair
```

This allows a large repository to be reused efficiently without sacrificing integrity.

---

# 14. Download Acceptance

A successful HTTP transfer is only one step.

Where authoritative metadata is available, the file should pass the relevant integrity tests before it is accepted as the expected asset.

Conceptually:

```text
Transfer succeeded
       │
       ▼
Expected size available?
       │
       ▼
Size matches?
       │
       ▼
Expected SHA-256 available?
       │
       ▼
SHA-256 matches?
       │
       ▼
Accept asset
```

If the authoritative SHA-256 does not match, the file should not be accepted simply because:

- the server returned HTTP 200;
- the file has the expected name;
- the file has a plausible size;
- the transfer completed without a network error.

---

# 15. Partial Downloads

Partial-file behavior is a particularly sensitive part of the architecture.

A partial file can represent:

- an interrupted valid transfer;
- bytes from a failed source;
- bytes written before a redirect was rejected;
- bytes from an older transport path;
- stale data from a previous attempt.

Therefore:

```text
Partial file exists
       ≠
Safe to resume automatically
```

Resume behavior must preserve source and trust boundaries.

A valid implementation should avoid constructing a final file from bytes whose provenance cannot be safely combined.

Conceptually:

```text
Partial bytes from source A
        +
Remaining bytes from source B
        ≠
Automatically trustworthy final asset
```

The Downloader's current behavior is designed to avoid treating mixed-provenance content as a valid authenticated result.

This subject is covered in more detail on **[Integrity & Trust Model](Integrity-and-Trust-Model)**.

---

# 16. HTTP and HTTPS Source Relationships

Some Topaz application traffic historically exposes relationships where an application may encounter:

```text
HTTP URL
   ↕
HTTPS equivalent
```

The project can preserve an HTTP-to-HTTPS relationship without making HTTP the first trust authority.

Conceptually:

```text
Observed HTTP request
       │
       ▼
Known HTTPS twin?
       │
    ┌──┴───┐
    │      │
   Yes     No
    │      │
    ▼      ▼
Prefer     Follow approved
HTTPS      recovery policy
```

Where an HTTPS equivalent is known and usable, the project can retrieve and validate content using HTTPS while preserving the original request alias needed for serving compatibility.

This keeps transport compatibility separate from trust establishment.

---

# 17. Retry and Repair Architecture

The Downloader distinguishes between ordinary download attempts and repair behavior.

A typical repair flow is:

```text
Expected asset
      │
      ▼
Missing or invalid
      │
      ▼
Download attempt
      │
      ▼
Integrity failure?
      │
   ┌──┴───┐
   │      │
  No     Yes
   │      │
   ▼      ▼
Accept   Retry / repair path
             │
             ▼
       Validate replacement
```

Repair should result in a file that passes the same required integrity standard as a normal accepted asset.

A repair does not mean:

```text
downloaded something new
```

It means:

```text
replaced invalid/missing state
with validated expected state
```

---

# 18. Independent Verification Architecture

The SHA-256 Verifier exists because the project does not rely solely on the Downloader's own success state.

The Verifier performs an independent pass over the repository.

Conceptually:

```text
Manifest Index
      │
      ▼
Load expected manifests
      │
      ▼
Validate manifest relationships
      │
      ▼
Enumerate expected assets
      │
      ▼
Check physical files
      │
      ▼
Check size / SHA-256
      │
      ▼
Check discovered/server consistency
      │
      ▼
Report final repository state
```

This gives the project an independent integrity boundary between:

```text
Downloader says it succeeded
```

and:

```text
Repository independently verifies
```

---

# 19. Why Independent Verification Matters

Independent verification can detect problems that a transfer-oriented process may not expose clearly.

Examples include:

- stale files;
- wrong files at correct paths;
- hash mismatches;
- manifest inconsistency;
- discovered assets missing from server state;
- server records missing required integrity information;
- unexpected physical-file state;
- incomplete recovery.

The Verifier is therefore part of the repository architecture, not merely a debugging utility.

---

# 20. Server Repeater Architecture

The Server Repeater is the runtime component that interacts with Topaz applications.

Its high-level flow is:

```text
Incoming request
      │
      ▼
Determine protocol / host
      │
      ▼
Match route
      │
      ▼
Resolve known asset
      │
   ┌──┴────┐
   │       │
 Found   Unknown
   │       │
   ▼       ▼
Serve    Recovery / error path
```

The Repeater must preserve enough information about the request to distinguish:

- hostname;
- path;
- protocol;
- route ownership;
- known aliases;
- approved recovery candidates.

---

# 21. Hostname Architecture

Topaz software can use multiple hostnames.

Known project handling has included hosts such as:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

These hostnames are not simply cosmetic.

Different hosts can represent:

- different product generations;
- different model families;
- different request paths;
- different historical infrastructure.

The server therefore preserves hostname-aware routing rather than flattening every request into one generic endpoint.

---

# 22. Local Name Resolution

For the Repeater to receive a Topaz request, the supported hostname must resolve to the machine running the local server.

The normal path is:

```text
Topaz application
      │
      ▼
DNS / hosts lookup
      │
      ▼
Local or LAN server address
      │
      ▼
Server Repeater
```

The generated platform helpers can assist with the required hosts/network configuration.

This mechanism is separate from HTTPS certificate trust.

Both must be correct:

```text
Hostname resolves locally
        +
TLS certificate is trusted
        =
Application can establish local HTTPS request
```

---

# 23. HTTPS Architecture

The Repeater supports HTTPS because supported Topaz applications expect TLS-protected endpoints.

The HTTPS architecture includes:

- local certificate generation;
- certificate installation;
- server-name handling;
- local trust validation;
- certificate rotation/replacement;
- platform-specific trust-store handling.

Conceptually:

```text
Topaz application
      │
      ▼
TLS connection for Topaz hostname
      │
      ▼
Local certificate presented
      │
      ▼
Certificate trusted by OS
      │
      ▼
HTTPS session established
      │
      ▼
Repeater serves local resource
```

---

# 24. SNI and Host-Specific TLS Handling

Modern TLS clients can send the requested hostname using Server Name Indication, or SNI.

The Repeater uses the hostname associated with the TLS connection to select the appropriate local serving context.

Conceptually:

```text
TLS ClientHello
      │
      └── SNI: models.topazlabs.com
                       │
                       ▼
              Repeater TLS handler
                       │
                       ▼
            Host-aware local certificate
```

Correct SNI association is important when one Repeater handles multiple Topaz hostnames.

The connection identity must remain associated with the correct socket/request context rather than being confused with another simultaneous connection.

---

# 25. HTTP and HTTPS Route Ownership

The project can expose both HTTP and HTTPS behavior where required, but route ownership must remain explicit.

A resource that is intentionally HTTPS-only should not become accidentally available through an HTTP route simply because a similar path exists.

Conceptually:

```text
Request
   │
   ├── HTTP  ──► HTTP route table
   │
   └── HTTPS ──► HTTPS route table
```

A route should be served only by the protocol/host combination that owns it.

This protects expected behavior and prevents accidental cross-protocol collisions.

---

# 26. Request-to-File Mapping

Once a request reaches the Repeater, the server must map it to the correct local resource.

Conceptually:

```text
Host + URL path
       │
       ▼
Normalize request identity
       │
       ▼
Search known server asset records
       │
       ▼
Resolve local repository path
       │
       ▼
Validate serving eligibility
       │
       ▼
Return file
```

The mapping logic must preserve the distinction between:

- aliases;
- canonical source URLs;
- recovered URLs;
- local paths;
- physical files.

---

# 27. Embedded Local Resources

Some project resources are intentionally embedded and served locally rather than downloaded as normal Topaz model assets.

These can include self-test or support resources.

Examples used by the project have included:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

Embedded resources allow the project to test parts of the local serving and download path without depending on a large external model asset.

They also help distinguish:

```text
server route works
```

from:

```text
upstream model download works
```

---

# 28. Runtime Unknown-Asset Detection

If an approved application request reaches the Repeater but cannot be resolved to a known repository asset, the server can enter the discovery/recovery path.

Conceptually:

```text
Incoming request
      │
      ▼
Known route?
      │
   ┌──┴───┐
   │      │
  Yes     No
   │      │
   ▼      ▼
Serve   Is request approved
        for discovery?
             │
          ┌──┴───┐
          │      │
         Yes     No
          │      │
          ▼      ▼
      Record    Reject /
      recovery  ignore
      state
```

Not every unknown request should automatically become a downloadable asset.

The recovery system operates only within the project's approved discovery rules.

---

# 29. Error.txt as a Recovery Trigger

The file:

```text
Topaz_Offline_Download_Creator_Error.txt
```

acts as an operational bridge between runtime serving and later Creator recovery.

Conceptually:

```text
Repeater sees unresolved approved request
             │
             ▼
         Error.txt
             │
             ▼
      Creator rerun
             │
             ▼
      Recovery analysis
             │
             ▼
   Asset retrieval / validation
```

This keeps runtime serving from silently mutating the repository while the application is active.

Instead, unresolved requests are captured and processed through a controlled recovery step.

---

# 30. Recovery Architecture

The recovery system attempts to convert an observed request into a validated repository asset.

The full path is closer to:

```text
Observed request
      │
      ▼
Normalize / classify
      │
      ▼
Determine candidate source
      │
      ▼
Prefer trusted HTTPS source where applicable
      │
      ▼
Download candidate
      │
      ▼
Measure file size
      │
      ▼
Calculate SHA-256
      │
      ▼
Record provenance
      │
      ▼
Write discovered state
      │
      ▼
Write server-visible state
      │
      ▼
Reconcile both manifests
      │
      ▼
Mark recovery fixed only when consistent
```

Recovery is therefore both a file operation and a state-management operation.

---

# 31. Recovery Atomicity and Consistency

A recovery is not complete if only part of the required state was written.

For example:

```text
Discovered Assets updated
        +
Server Assets not updated
        =
Incomplete recovery state
```

Likewise:

```text
File recovered
        +
Manifest state inconsistent
        =
Not fully fixed
```

The architecture therefore requires recovery logic to reconcile the relevant state before an unresolved report is considered fixed.

This prevents a later Verifier run from discovering that a recovered asset exists in one manifest but not the other.

---

# 32. Reconciliation

Reconciliation ensures that the repository's related records agree after migration, recovery, or regeneration.

Conceptually:

```text
Existing Server Assets
        │
        ├────────────┐
        │            │
        ▼            ▼
Current generated   Discovered Assets
inventory            state
        │            │
        └──────┬─────┘
               ▼
          Reconciliation
               │
               ▼
       Consistent manifest set
```

Reconciliation is especially important across Creator reruns because generated data and recovered runtime data can originate at different times.

---

# 33. Creator Reruns and Migration

A Creator rerun should preserve valid recovered state while generating the current release's files.

The high-level goal is:

```text
Previous valid runtime discoveries
             +
Current Creator inventory
             =
Current consistent project state
```

A Creator update should not casually discard previously recovered assets merely because they were not part of the original embedded inventory.

Likewise, old records should not be trusted without validating their relationship to current repository data.

Migration and reconciliation logic exists to bridge these states.

---

# 34. Provenance

Provenance describes where an asset came from and how it became trusted.

Useful provenance information can include:

```text
Original observed URL
Recovered URL
HTTP alias
HTTPS source
File size
SHA-256
Discovery origin
Recovery time/state
```

This is particularly important for assets that were not present in the original authoritative inventory.

For an authoritative asset, trust may be anchored by a known expected SHA-256.

For a discovered asset, provenance and measured integrity become part of the evidence supporting later reuse.

---

# 35. ZIP Validation

Some resources are ZIP archives.

Where an authoritative SHA-256 is available, cryptographic verification is the primary integrity authority.

ZIP-content validation is most useful when no authoritative hash exists.

Conceptually:

```text
Authoritative SHA-256 available?
           │
       ┌───┴───┐
       │       │
      Yes      No
       │       │
       ▼       ▼
Use hash     Supplemental
as primary   ZIP structure/content
authority    validation may apply
```

This avoids redundant archive scanning when stronger authoritative integrity information already exists.

---

# 36. Reporting Architecture

The project generates reports so that integrity and recovery state can be reviewed separately from console output.

Reports may describe:

- missing files;
- found files;
- fixed files;
- repair state;
- SHA-256 repair candidates;
- recovery results;
- manifest state;
- error/discovery state.

The exact report names and formats are documented on the relevant component pages.

The important architectural principle is that reporting is not the same as state mutation.

A report can describe:

```text
what is wrong
```

without silently changing:

```text
what is trusted
```

---

# 37. Self-Test Architecture

The Creator includes self-test behavior that validates critical parts of the generated project.

The self-test can exercise behavior such as:

- expected acceptance;
- expected rejection;
- generated tool validity;
- local routes;
- HTTPS behavior;
- Downloader behavior;
- Verifier behavior;
- manifest/database integrity.

A good self-test should validate both:

```text
things that should succeed
```

and:

```text
things that should be rejected
```

For this reason, an expected rejection can itself be a successful test result.

Example:

```text
Bad test file
      │
      ▼
Integrity check
      │
      ▼
REJECTED
      │
      ▼
Self-test PASS
```

The rejection is successful because the system refused an intentionally invalid input.

---

# 38. Platform Architecture

The project supports:

- Windows;
- Linux;
- macOS.

The core Python logic is shared, while platform helpers handle operating-system-specific tasks such as:

- launching;
- certificate installation;
- certificate removal;
- privilege elevation;
- hosts/network configuration;
- path handling.

Conceptually:

```text
Shared Python core
      │
      ├── Windows helper
      ├── Linux helper
      └── macOS helper
```

This allows repository semantics to remain consistent while OS-specific administration is handled separately.

---

# 39. Privilege Separation

The architecture avoids running the entire server with elevated privileges when elevation is only needed for a narrow administrative task.

For example, on Linux:

```text
Normal user
    │
    ├── runs Creator
    ├── runs Downloader
    ├── runs Verifier
    └── runs Repeater
             │
             └── requests sudo only when
                 system trust-store work is required
```

The same principle applies conceptually on other platforms.

Administrative access should be scoped to the operation that requires it.

---

# 40. Certificate Lifecycle

The project-generated TLS certificate has a controlled lifecycle.

Conceptually:

```text
Server start
    │
    ▼
Check certificate state
    │
    ├── current ──► use existing certificate
    │
    └── missing / stale
              │
              ▼
         generate replacement
              │
              ▼
         offer installation
```

The certificate is generated for local serving and is not intended to behave as a permanent public certificate.

Certificate details are covered on **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**.

---

# 41. Trust Boundaries

The architecture contains several distinct trust boundaries.

## Network transfer boundary

```text
Remote response
      ≠
Trusted asset
```

The content must pass the required validation.

---

## Existing-file boundary

```text
File already on disk
      ≠
Trusted asset
```

Existing files still require integrity validation when authoritative metadata exists.

---

## Discovery boundary

```text
Application requested URL
      ≠
Trusted asset
```

Observation alone is not enough.

---

## Recovery boundary

```text
Recovery download succeeded
      ≠
Recovery fully committed
```

Manifest and repository state must remain consistent.

---

## Manifest boundary

```text
JSON parses successfully
      ≠
Manifest is trusted
```

The manifest must match the expected generated/integrity state.

---

# 42. Failure Containment

The architecture tries to keep failures local rather than allowing one bad state to silently contaminate the entire repository.

Examples:

```text
Bad download
    → reject/repair file

Unknown request
    → record recovery state

Manifest inconsistency
    → Verifier failure

Certificate problem
    → HTTPS setup failure

Missing route
    → unresolved request instead of arbitrary file serving
```

This makes failures visible and recoverable.

---

# 43. Typical Known-Asset Request Flow

A normal known asset request looks like:

```text
Topaz application
      │
      ▼
Requests:
https://models.topazlabs.com/path/model.tz
      │
      ▼
Local name resolution
      │
      ▼
Repeater receives TLS request
      │
      ▼
SNI / host identified
      │
      ▼
Path matched to Server Assets
      │
      ▼
Local repository path resolved
      │
      ▼
File returned to application
```

No upstream download is required if the repository already contains the validated asset.

---

# 44. Typical Missing-Asset Flow

A missing asset request looks more like:

```text
Topaz application
      │
      ▼
Requests unknown approved resource
      │
      ▼
Repeater cannot resolve local asset
      │
      ▼
Record Error.txt / discovery state
      │
      ▼
Creator rerun with Internet available
      │
      ▼
Recovery logic evaluates source
      │
      ▼
Asset downloaded
      │
      ▼
Integrity measured/validated
      │
      ▼
Discovered + server state reconciled
      │
      ▼
Verifier confirms consistency
      │
      ▼
Repeater restarted
      │
      ▼
Application request now resolves locally
```

---

# 45. Typical Damaged-File Flow

A damaged known file looks like:

```text
Expected file exists
      │
      ▼
Integrity check
      │
      ▼
SHA-256 mismatch
      │
      ▼
File rejected as authoritative asset
      │
      ▼
Repair download
      │
      ▼
Replacement validated
      │
      ▼
Verifier confirms repository
```

The system should not keep serving a file as trusted merely because the filename is correct.

---

# 46. Typical Project Update Flow

When the Creator is updated:

```text
Existing repository
      │
      ▼
New Creator release
      │
      ▼
Generate current tools/manifests
      │
      ▼
Migrate/reconcile preserved state
      │
      ▼
Run Downloader
      │
      ▼
Acquire new/changed assets
      │
      ▼
Run Verifier
      │
      ▼
Start new Repeater
      │
      ▼
Retest applications
```

This allows the repository to evolve without requiring a complete rebuild from scratch every time.

---

# 47. What the Architecture Intentionally Avoids

The project is designed to avoid several unsafe simplifications.

It does not intentionally rely on:

```text
"file exists, therefore valid"
```

It does not intentionally treat:

```text
"HTTP 200, therefore trusted"
```

It does not intentionally treat:

```text
"application asked for it, therefore approved"
```

It does not intentionally treat:

```text
"one manifest was updated, therefore recovery is complete"
```

And it does not intentionally assume:

```text
"Downloader passed, therefore independent verification is unnecessary"
```

These distinctions are fundamental to the system's design.

---

# 48. Component Responsibility Summary

| Component | Primary Responsibility | Should Not Be Relied On Alone For |
| --- | --- | --- |
| **Creator** | Generate current project state | Proving all physical repository files are valid |
| **Downloader** | Acquire and repair assets | Independent final repository verification |
| **Verifier** | Validate repository and manifest consistency | Serving application requests |
| **Server Repeater** | Serve local assets and detect unknown requests | Establishing trust for arbitrary recovered content |
| **Server Assets** | Describe server-visible known assets | Recording every unvalidated runtime observation |
| **Discovered Assets** | Preserve recovered/discovered state | Automatically granting authoritative trust |
| **Error.txt** | Record unresolved recovery work | Acting as a trusted manifest by itself |

---

# 49. Architecture In One Diagram

The complete high-level system can be summarized as:

```text
                               ┌──────────────────────┐
                               │     Creator Source   │
                               └──────────┬───────────┘
                                          │
                                          ▼
                              ┌────────────────────────┐
                              │ Generated Project State│
                              └──────────┬─────────────┘
                                         │
                  ┌──────────────────────┼──────────────────────┐
                  │                      │                      │
                  ▼                      ▼                      ▼
         ┌────────────────┐    ┌──────────────────┐   ┌──────────────────┐
         │   Downloader   │    │     Verifier     │   │ Server Repeater  │
         └───────┬────────┘    └────────┬─────────┘   └────────┬─────────┘
                 │                      │                      │
                 ▼                      ▼                      │
         ┌────────────────────────────────────────────┐       │
         │            Offline Repository              │◄──────┘
         └───────────────────┬────────────────────────┘
                             │
                             ▼
                  ┌────────────────────────┐
                  │ Manifest / Inventory   │
                  └───────────┬────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
             ┌──────────────┐    ┌────────────────┐
             │Server Assets │    │Discovered Assets│
             └──────┬───────┘    └────────┬───────┘
                    │                     │
                    │                     ▼
                    │             ┌────────────────┐
                    │             │ Recovery Logic │
                    │             └────────┬───────┘
                    │                      │
                    └──────────────┬───────┘
                                   ▼
                           ┌───────────────┐
                           │Reconciliation │
                           └───────┬───────┘
                                   │
                                   ▼
                          Consistent repository
                                   │
                                   ▼
                         Verified local serving
```

---

# 50. Where to Go Next

The next page documents application and version compatibility:

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**

For deeper detail about individual architectural areas:

- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**

---

## Previous Page

**[2. Installation & Quick Start](Installation-and-Quick-Start)**

## Next Page

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**
