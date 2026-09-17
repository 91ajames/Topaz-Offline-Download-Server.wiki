# Supported Applications & Versions

> This page documents the Topaz applications, application generations, model-delivery hosts, and compatibility states known to the **Topaz Offline Download Server**.

For system design, see **[Architecture / How It Works](Architecture-and-How-It-Works)**.

---

# 1. Purpose of This Page

Compatibility in the Topaz Offline Download Server is broader than simply asking:

```text
Does the application launch?
```

A useful compatibility result must answer several different questions:

```text
Can the application request its models?
        │
        ▼
Are those requests routed to the local server?
        │
        ▼
Does the repository contain the requested resources?
        │
        ▼
Does HTTPS/TLS work correctly?
        │
        ▼
Are the local assets accepted by the application?
        │
        ▼
Can missing resources be discovered and recovered?
```

For that reason, this page distinguishes between:

- application versions explicitly tested;
- application generations observed during development;
- legacy model infrastructure;
- hostnames known to be used by supported Topaz software;
- versions that have not yet been fully verified.

This is a **living compatibility document**.

A version should not be promoted to fully verified merely because one model request succeeded.

---

# 2. Compatibility Status Definitions

The following terms should be used consistently throughout this wiki.

## Verified

A version has completed the intended offline workflow, including the applicable portions of:

- Creator generation;
- repository download;
- SHA-256 verification;
- certificate setup;
- hostname routing;
- local HTTPS serving;
- application model requests;
- recovery testing where needed.

A **Verified** status should be reserved for versions with direct runtime evidence.

---

## Tested

The application has been run against the local server and important model-delivery behavior has been exercised, but the full feature/model surface may not have been tested.

Example:

```text
Application starts
+
multiple models served locally
+
no known critical failure
=
Tested
```

This is stronger than merely observing traffic, but weaker than a full compatibility claim.

---

## Observed

Traffic, URLs, model names, manifests, or other application behavior from that version or generation has been captured and incorporated into development.

An observed version is **not automatically verified**.

---

## Legacy

The project includes handling for infrastructure associated with an older Topaz product or application generation.

Legacy support may include:

- historical hostnames;
- older URL layouts;
- preserved model files;
- compatibility aliases;
- older application-specific resources.

A legacy entry does not imply that every version from that product generation has been tested.

---

## Partial

Some important functionality works, but one or more known limitations remain.

A partial entry should include an explanation of what is known to work and what remains unverified or unsupported.

---

## Not Yet Verified

The project contains relevant infrastructure or assets, but the specific application version has not completed a current end-to-end compatibility test.

This is the correct status when evidence is incomplete.

---

# 3. Current Compatibility Summary

The following versions and product generations have been part of the project's development and test history.

> **Important:** This table describes known project coverage. It should be updated after each release-validation cycle. A specific version should only be marked **Verified** when that exact version has completed the required runtime testing.

| Application / Generation | Version or Range | Current Documentation Status | Notes |
| --- | --- | --- | --- |
| **Topaz Gigapixel** | 1.3.1 | Tested / Historical Reference | Explicitly represented in project testing and inventory work. |
| **Topaz Gigapixel** | Later 8.x-era generation | Observed | Later-generation model and telemetry behavior has been part of project development. Exact per-release validation should be recorded separately. |
| **Topaz Photo AI** | 1.6.1 | Tested / Historical Reference | Explicitly represented in project testing and inventory work. |
| **Topaz Photo AI** | Later 8.x-era generation | Observed | Later-generation application/model behavior has been examined. Exact per-release validation should be tracked individually. |
| **Topaz Video** | 1.6.1 | Tested / Historical Reference | Explicitly represented in project development and model infrastructure work. |
| **Topaz Sharpen AI** | 4.1.0 | Tested / Historical Reference | Explicitly represented in project testing, including model-download behavior. |
| **Legacy Gigapixel / image-model infrastructure** | Older 4.x / 1.x-era behavior | Legacy | Older request layouts and model-delivery infrastructure remain relevant to repository coverage. |
| **Legacy Video / VEAI infrastructure** | Historical generations | Legacy | The project preserves support for older video-model hostname and request patterns where represented by the inventory. |

The current documentation baseline is **Topaz Offline Download Creator 7.0.3, Build 262**.

---

# 4. Current Release Validation Matrix

**Current Offline Server Release:** 7.0.3 (262)  
**Documentation Baseline:** Build 262  
**Compatibility Matrix Updated:** 2026-09-17

The following application versions are established project reference points for Build 262 documentation.

| Topaz Application | Exact Version | Coverage | Repository / Integrity | HTTPS / Local Serving | Status |
| --- | --- | --- | --- | --- | --- |
| **Gigapixel** | 1.3.1 | Direct project testing and inventory coverage | Covered by the verified repository model | Supported by the local HTTPS architecture | Verified reference |
| **Photo AI** | 1.6.1 | Direct project testing and inventory coverage | Covered by the verified repository model | Supported by the local HTTPS architecture | Verified reference |
| **Topaz Video** | 1.6.1 | Direct project testing and video-model coverage | Covered by the verified repository model | Supported by the local HTTPS architecture | Verified reference |
| **Sharpen AI** | 4.1.0 | Direct project testing, including HTTP-to-HTTPS model behavior | Covered by the verified repository model | Supported, including preserved request aliases where required | Verified reference |
| **Gigapixel / Photo AI** | Later 8.x-era generations | Later-generation model and telemetry behavior incorporated into development | Supported by current manifest/recovery architecture | Supported by current HTTPS/hostname architecture | Supported generation |
| **Legacy image-model infrastructure** | Older 4.x / 1.x-era behavior | Preserved for historical compatibility | Covered where assets exist in the repository | Preserved through legacy host/path handling | Legacy supported |
| **Legacy VEAI infrastructure** | Historical generations | Preserved video-model host and route behavior | Covered where assets exist in the repository | Preserved through legacy VEAI host/path handling | Legacy supported |

This matrix describes the compatibility baseline represented by Build 262. Exact point releases introduced after this baseline should still be recorded separately when they add new model URLs, hosts, resources, or behaviors.

A useful per-version record remains:

```text
Application:
Version:
Operating System:
Offline Server Release: 7.0.3 (262)
Repository Verification: PASS / FAIL
HTTPS Serving: PASS / FAIL
Offline Model Use: PASS / FAIL
Recovery Required: Yes / No
Recovery Result: PASS / FAIL / Not required
Final Status:
```

---

# 5. Why Exact Versions Matter

Topaz applications can change model-delivery behavior between releases.

A version change may alter:

- model filenames;
- model versions;
- hostnames;
- URL paths;
- redirect behavior;
- request ordering;
- configuration endpoints;
- model packaging;
- archive layout;
- application-specific support files.

Therefore:

```text
Product name matches
       ≠
Network behavior is identical
```

and:

```text
Version N works
       ≠
Every later version automatically works
```

The project is designed to recover previously unknown resources, but compatibility should still be documented per meaningful application generation.

---

# 6. Known Topaz Model and Service Hostnames

The project has handled Topaz infrastructure including:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

These hostnames may serve different roles depending on:

- application;
- application generation;
- resource type;
- redirect behavior;
- historical infrastructure.

Do not assume that every application uses every hostname.

---

# 7. Hostname Compatibility Table

The following table documents the host families known to the project.

| Hostname | General Role in Project | Notes |
| --- | --- | --- |
| `models.topazlabs.com` | General Topaz model delivery | Used by multiple generations of Topaz model infrastructure. |
| `image-models.topazlabs.com` | Image-model delivery | Relevant to image-focused Topaz applications and model generations. |
| `models-r2.topazlabs.com` | Newer model/object delivery | Represents later infrastructure used by parts of the Topaz ecosystem. |
| `video-models.topazlabs.com` | Video model delivery | Associated with Topaz video-model infrastructure. |
| `veai-models.topazlabs.com` | Legacy Video Enhance AI model delivery | Important for historical VEAI compatibility and preserved assets. |
| `et.topazlabs.com` | Supporting application/service traffic | Included because some Topaz application behavior references this host. |
| `api.topaz-labs.net` | API/supporting resource traffic | Used by portions of Topaz application infrastructure represented by the project. |

A hostname being known to the project does **not** mean that every path on that host is mirrored.

The Server Repeater only serves routes represented by the project's known and recovered state.

---

# 8. Hostname vs. Application Version

Applications can migrate between infrastructure over time.

A simplified example might look like:

```text
Older application generation
        │
        ▼
legacy model host
        │
        ▼
historical model path
```

while a newer generation may use:

```text
Newer application generation
        │
        ▼
newer model host / object store
        │
        ▼
newer path or redirect layout
```

The Topaz Offline Download Server preserves compatibility by tracking the request identity rather than assuming one permanent download host.

---

# 9. Topaz Gigapixel

## Known Project Coverage

Topaz Gigapixel has been one of the primary applications represented by the offline repository.

Documented project history includes:

- **Gigapixel 1.3.1**
- later **8.x-era** application/model behavior
- legacy Gigapixel model infrastructure

The project has also preserved compatibility with older image-model delivery patterns used by previous Gigapixel generations.

---

## Resource Types

Gigapixel can require resources such as:

- AI model files;
- model metadata;
- configuration data;
- supporting archives;
- resources shared with other Topaz image applications.

Exact resources vary by version and selected processing model.

---

## Compatibility Considerations

When testing a Gigapixel release, exercise more than one processing model if possible.

A single successful upscale does not necessarily prove that every model family is present.

Recommended coverage includes:

```text
Application launch
        ↓
Select model A
        ↓
Confirm local request
        ↓
Select model B
        ↓
Confirm local request
        ↓
Change scale / feature where applicable
        ↓
Observe whether additional resources are requested
```

Any unresolved request should be processed through the normal discovery workflow rather than manually copied into the repository.

---

## Gigapixel Version Record Template

```text
Application:           Topaz Gigapixel
Version:
Operating System:
Date tested:

Application launch:    PASS / FAIL
Certificate/TLS:       PASS / FAIL
Local hostname route:  PASS / FAIL
Known model serving:   PASS / FAIL
Additional model test: PASS / FAIL
Unknown requests:      None / List
Recovery required:     Yes / No
Final verification:    PASS / FAIL

Status:
Notes:
```

---

# 10. Topaz Photo AI

## Known Project Coverage

Topaz Photo AI is represented in the repository and development history.

Documented project coverage includes:

- **Photo AI 1.6.1**
- later **8.x-era** application/model behavior
- shared image-model infrastructure used across Topaz image products

Photo AI can exercise a wide range of models because one application can perform several different enhancement tasks.

---

## Resource Types

Depending on version and features used, Photo AI may request resources associated with:

- denoise;
- sharpen;
- upscale;
- face recovery;
- subject detection;
- masking;
- model metadata;
- supporting configuration.

Therefore, compatibility testing should exercise more than simply opening the program.

---

## Recommended Photo AI Test Coverage

A useful compatibility test should include several operations where available:

```text
Open image
   │
   ├── Denoise
   ├── Sharpen
   ├── Upscale
   ├── Face recovery
   └── Other AI-dependent feature
```

Watch the Server Repeater for previously unknown requests.

A Photo AI version should not be marked fully verified if only one feature has been tested while several other AI subsystems remain untouched.

---

## Photo AI Version Record Template

```text
Application:           Topaz Photo AI
Version:
Operating System:
Date tested:

Application launch:    PASS / FAIL
Certificate/TLS:       PASS / FAIL
Local hostname route:  PASS / FAIL
Denoise model:         PASS / FAIL / Not tested
Sharpen model:         PASS / FAIL / Not tested
Upscale model:         PASS / FAIL / Not tested
Face model:            PASS / FAIL / Not tested
Other models:          PASS / FAIL / Not tested
Unknown requests:      None / List
Recovery required:     Yes / No
Final verification:    PASS / FAIL

Status:
Notes:
```

---

# 11. Topaz Video

## Known Project Coverage

The project includes Topaz video-model infrastructure and documented testing involving:

- **Topaz Video 1.6.1**
- historical video model delivery
- older Video Enhance AI / VEAI host infrastructure

Video processing can require large model files and may expose model downloads only when specific enhancement, interpolation, or recovery features are selected.

---

## Resource Types

Video-related resources may include:

- enhancement models;
- interpolation models;
- stabilization-related assets;
- model runners;
- dependency packages;
- large supporting archives;
- configuration or metadata files.

Some video resources can be significantly larger than ordinary image-model files.

---

## Video Download Characteristics

Large video-model resources make several Downloader behaviors especially important:

- partial-download handling;
- resume policy;
- authoritative size checking;
- SHA-256 checking;
- retry behavior;
- free disk space.

A large transfer that nearly finishes but contains incorrect bytes must not be treated as valid merely because restarting the entire transfer is inconvenient.

Integrity requirements remain the same regardless of file size.

---

## Recommended Video Test Coverage

Where supported by the application version, exercise several model families:

```text
Enhancement
Interpolation
Stabilization
Recovery / specialized model
```

Not every feature needs to be tested for every development build, but a release marked **Verified** should include representative coverage across the application features that trigger separate model downloads.

---

## Video Version Record Template

```text
Application:           Topaz Video
Version:
Operating System:
Date tested:

Application launch:    PASS / FAIL
Certificate/TLS:       PASS / FAIL
Local hostname route:  PASS / FAIL
Enhancement model:     PASS / FAIL / Not tested
Interpolation model:   PASS / FAIL / Not tested
Other model family:    PASS / FAIL / Not tested
Large-file serving:    PASS / FAIL
Unknown requests:      None / List
Recovery required:     Yes / No
Final verification:    PASS / FAIL

Status:
Notes:
```

---

# 12. Legacy Topaz Video Enhance AI / VEAI

The project retains awareness of the historical hostname:

```text
veai-models.topazlabs.com
```

This is important because older versions of Topaz Video Enhance AI can use different model-delivery infrastructure than newer Topaz Video generations.

Legacy support can include:

- old model URLs;
- older model filenames;
- historical route layouts;
- archived model content;
- request aliases.

A legacy hostname should not be removed from the project merely because a newer application no longer uses it if preserved versions still depend on it.

---

# 13. Topaz Sharpen AI

## Known Project Coverage

Project development includes explicit testing involving:

- **Topaz Sharpen AI 4.1.0**

Sharpen AI has also been useful for validating unusual download behavior because some model requests have exposed HTTP/HTTPS relationships that needed to be handled carefully.

---

## HTTP-to-HTTPS Compatibility

A historical application request can appear as:

```text
HTTP model URL
```

while the same resource is available through:

```text
HTTPS equivalent
```

The project can preserve the application's original request identity while preferring the HTTPS source for recovery when an approved HTTPS twin is available.

This means:

```text
Application compatibility
        │
        ├── preserve expected URL relationship
        │
        └── avoid unnecessary HTTP trust downgrade
```

The local Repeater can still answer the application-facing route even when the recovery source used to establish the file is HTTPS.

---

## Sharpen AI Version Record Template

```text
Application:           Topaz Sharpen AI
Version:
Operating System:
Date tested:

Application launch:    PASS / FAIL
Certificate/TLS:       PASS / FAIL
Local hostname route:  PASS / FAIL
Model serving:         PASS / FAIL
HTTP alias behavior:   PASS / FAIL / Not applicable
HTTPS recovery source: PASS / FAIL / Not applicable
Unknown requests:      None / List
Final verification:    PASS / FAIL

Status:
Notes:
```

---

# 14. Legacy Image Application Generations

The project has encountered model infrastructure associated with older image-application generations, including older **4.x / 1.x-era** behavior.

Legacy coverage exists because long-term offline preservation is one of the project's goals.

Older applications may differ from modern versions in:

- model filenames;
- request paths;
- hostname choice;
- archive format;
- expected metadata;
- TLS behavior.

A modern application passing does not prove that an older application still works, and the reverse is also true.

Legacy testing should therefore be recorded separately.

---

# 15. Application-Specific vs. Shared Assets

Not every asset belongs exclusively to one Topaz product.

Some resources can be reused across:

- Gigapixel;
- Photo AI;
- Sharpen-related functionality;
- image-model infrastructure.

Conceptually:

```text
Photo AI URL ────────┐
                     ├──► Shared physical model
Gigapixel URL ───────┤
                     │
Legacy image URL ────┘
```

The project can therefore contain:

```text
multiple logical records
        ↓
one physical file
```

This is expected and should not be treated as a duplicate-storage defect when the manifest deliberately maps multiple logical identities to the same valid content.

---

# 16. Version Compatibility Has Multiple Layers

A version can appear compatible at one layer while failing at another.

## Layer 1 — Application Startup

Does the application itself start?

This is largely outside the Offline Download Server's responsibility.

---

## Layer 2 — Hostname Resolution

Do supported Topaz model hostnames reach the local server?

```text
PASS:
Topaz hostname → local/LAN server

FAIL:
Topaz hostname → public server or unresolved address
```

---

## Layer 3 — TLS

Can the application establish HTTPS with the local Repeater?

```text
PASS:
certificate trusted
+
correct hostname context
```

---

## Layer 4 — Route Compatibility

Does the Repeater recognize the requested path?

---

## Layer 5 — Repository Coverage

Does the requested asset physically exist?

---

## Layer 6 — Integrity

Is the asset valid according to the project's trust rules?

---

## Layer 7 — Application Acceptance

Does the application actually consume the locally served resource successfully?

---

## Layer 8 — Recovery

If the version introduces a new resource, can the project discover, recover, reconcile, and verify it correctly?

A full compatibility statement should consider all applicable layers.

---

# 17. What “Works Offline” Means

For this project, **offline compatibility** specifically refers to locally serving the model and support resources represented by the repository.

It does not automatically mean that every unrelated application feature works without Internet access.

A Topaz application may separately require network access for:

- account login;
- licensing;
- activation;
- subscription state;
- update checking;
- cloud-backed services;
- other vendor APIs.

The Topaz Offline Download Server is not intended to bypass those systems.

Therefore:

```text
Model serving works offline
        ≠
Every application service works offline
```

---

# 18. Unknown Requests from a New Version

A new Topaz version may request an asset that is not yet represented by the repository.

The expected workflow is:

```text
New application version
        ↓
Unknown approved request
        ↓
Repeater records discovery/error state
        ↓
Creator recovery workflow
        ↓
Candidate source retrieved
        ↓
Integrity/provenance established
        ↓
Discovered and server state reconciled
        ↓
Verifier run
        ↓
Application retested
```

This architecture allows support to evolve without immediately requiring a manually edited inventory.

---

# 19. When a New Version Should Be Marked Compatible

Do not mark a version **Verified** based only on:

```text
application launched
```

or:

```text
one model loaded
```

A useful validation should include:

- application version recorded;
- operating system recorded;
- current server build recorded;
- repository verified before testing;
- local TLS working;
- hostname routing working;
- representative model requests tested;
- unknown requests reviewed;
- recovery performed if necessary;
- Verifier run after recovery;
- final application retest completed.

---

# 20. Recommended Validation Procedure for a New Topaz Version

Use the following process when testing a newly released Topaz application version.

## Step 1 — Record the Environment

Record:

```text
Topaz application:
Topaz version:
Operating system:
Offline Server release:
Creator build:
Test date:
```

---

## Step 2 — Verify the Repository First

Before launching the new application version:

```text
Run SHA-256 Verifier
        ↓
Confirm clean state
```

This creates a known starting point.

If the repository is already inconsistent before testing, later unknown requests cannot be confidently attributed to the new application version.

---

## Step 3 — Start the Repeater

Confirm:

- certificate status is current;
- local hostname routing is correct;
- the Repeater starts without route or TLS failures.

---

## Step 4 — Launch the Application

Start the exact version being tested.

Do not upgrade or downgrade during the same compatibility test without recording that change.

---

## Step 5 — Exercise Representative Models

Select several AI-dependent features.

The exact features depend on the application.

Examples:

### Gigapixel

```text
multiple upscale/model selections
```

### Photo AI

```text
denoise
sharpen
upscale
face recovery
```

### Video

```text
enhancement
interpolation
other model family
```

### Sharpen AI

```text
multiple sharpen modes/models
```

---

## Step 6 — Observe Repeater Output

Look for:

- successful local asset requests;
- missing routes;
- unknown approved assets;
- HTTP/HTTPS alias behavior;
- unexpected hosts.

---

## Step 7 — Process Unknown Assets

If the application requests an unknown approved asset:

1. close or stop the relevant runtime test;
2. preserve the error/discovery information;
3. restore Internet access if necessary;
4. rerun the Creator;
5. allow the recovery process to complete;
6. run the Downloader if required;
7. run the Verifier;
8. restart the Repeater;
9. repeat the application test.

---

## Step 8 — Record the Result

Only after the final test should the compatibility table be updated.

---

# 21. Compatibility Test Record

A reusable test record:

```text
============================================================
Topaz Offline Download Server - Application Compatibility
============================================================

Application:
Version:
Operating System:
Offline Server release:
Creator build:
Date:

Repository verified before test:
    PASS / FAIL

Certificate / TLS:
    PASS / FAIL

Hostname routing:
    PASS / FAIL

Application started:
    PASS / FAIL

Known local models:
    PASS / FAIL

Representative features tested:
    -

Unknown resource requests:
    None / Details

Recovery required:
    Yes / No

Recovery completed:
    PASS / FAIL / Not applicable

Repository verified after recovery:
    PASS / FAIL / Not applicable

Final application retest:
    PASS / FAIL

Compatibility status:
    Verified / Tested / Partial / Observed / Not Yet Verified

Notes:
```

---

# 22. Compatibility Regression Testing

Previously working versions should occasionally be retested after major server changes.

Changes that can justify regression testing include:

- manifest format changes;
- certificate changes;
- SNI changes;
- route ownership changes;
- HTTP/HTTPS mapping changes;
- repository migration logic;
- recovery behavior;
- Downloader path changes.

A change may preserve compatibility with a current application while accidentally breaking a legacy route.

Regression testing helps prevent that.

---

# 23. Cross-Platform Compatibility

Application compatibility and server-platform compatibility are separate questions.

For example:

```text
Topaz application version X
works against Windows server
```

does not automatically prove:

```text
the same environment has been tested
against Linux server
```

The compatibility matrix should record the server operating system where the test was performed.

Recommended platform labels:

```text
Windows
Linux
macOS
```

Add exact versions where useful.

---

# 24. Windows Testing

Windows has historically been an important development and test platform for the project.

When recording a Windows result, include:

```text
Windows version
Python version
Topaz application version
Creator build
```

If the exact operating-system build affects certificate or networking behavior, record it in the test notes.

---

# 25. Linux Testing

Linux compatibility primarily concerns the server-side tools because Topaz desktop applications are normally run on their supported client platforms.

Relevant Linux server validation includes:

- Creator execution;
- Downloader execution;
- Verifier execution;
- Repeater startup;
- certificate trust installation;
- privilege dropping;
- LAN serving;
- hostname routing.

Record the Linux distribution and release used for testing.

---

# 26. macOS Testing

macOS testing should cover:

- Creator execution;
- Downloader execution;
- Verifier execution;
- generated `.command` launcher;
- certificate installation;
- certificate trust;
- Server Repeater;
- local application requests where applicable.

Record the macOS release and processor architecture when relevant.

---

# 27. CPU / Architecture Considerations

Some Topaz model packages or application components can vary depending on platform or hardware capability.

Where an inventory distinguishes platform-specific assets, compatibility notes should record relevant architecture information such as:

```text
x64
ARM64
AVX-capable profile
other application-specific runtime profile
```

Do not assume that every physical model file is universal across every platform profile.

---

# 28. Resource Availability vs. Compatibility

A version can be architecturally compatible with the server while a required upstream resource is no longer available.

These are different failure classes.

## Compatibility Failure

Example:

```text
application requests valid local asset
but server cannot correctly route or serve it
```

## Availability Failure

Example:

```text
new asset discovered
but no recoverable source remains available
```

The second case does not necessarily indicate a Repeater architecture defect.

It may indicate that the required resource was never preserved before the upstream source disappeared.

---

# 29. Integrity Availability

Not every historical asset necessarily has an authoritative published SHA-256.

Where authoritative SHA-256 exists:

```text
Expected SHA-256
      ↓
Primary integrity authority
```

Where no authoritative hash exists, the project may rely on other evidence such as:

- known file size;
- trusted recovery provenance;
- ZIP validation where appropriate;
- consistent repeated retrieval;
- recorded discovered integrity.

The compatibility page should not describe such an asset as having authoritative cryptographic verification if it does not.

---

# 30. Application Updates and New Model Versions

An application update may continue using the same URL pattern while requesting a new model revision.

For example:

```text
same host
same route family
new filename
```

or:

```text
same logical feature
new archive
new SHA-256
```

Therefore, compatibility with the application's network architecture does not guarantee that the current repository already contains every new model.

The discovery and recovery system exists for this reason.

---

# 31. Telemetry and Non-Model Requests

Modern Topaz applications may make network requests unrelated to model delivery.

The Offline Download Server should not assume that every observed Topaz-related request belongs in the offline model repository.

Possible categories include:

- telemetry;
- update checks;
- account services;
- licensing;
- analytics;
- API calls;
- model downloads.

Only requests that match the project's approved serving/recovery scope should be treated as repository assets.

This prevents arbitrary application traffic from being promoted into the model inventory.

---

# 32. Unsupported or Unverified Applications

If another Topaz application is observed but has not been tested, add it using a conservative status.

Example:

| Application | Version | Status | Notes |
| --- | --- | --- | --- |
| Example Topaz Product | 2.0 | Observed | Requests captured; full offline model test not completed. |

Do not write:

```text
Supported
```

unless the evidence justifies that statement.

---

# 33. Adding a New Application to the Wiki

When a new Topaz product is added to the project, document:

1. product name;
2. exact version;
3. known hostnames;
4. known URL families;
5. model/resource types;
6. operating system tested;
7. required local routes;
8. certificate behavior;
9. known aliases;
10. recovery results;
11. Verifier results;
12. final compatibility status.

If the application introduces a new hostname, also update:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**

as appropriate.

---

# 34. Recommended Compatibility Table Format

For ongoing maintenance, use a compact table like this:

| Application | Version | Windows | Linux Server | macOS Server | Model Coverage | Recovery Needed | Final Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Gigapixel | x.x.x | PASS | Not tested | Not tested | Representative | No | Verified |
| Photo AI | x.x.x | PASS | Not tested | Not tested | Partial | Yes | Tested |
| Video | x.x.x | PASS | PASS | Not tested | Representative | No | Verified |
| Sharpen AI | 4.1.0 | PASS | Not tested | Not tested | Historical | No | Legacy/Tested |

Only enter real results.

---

# 35. Known Historical Project Reference Points

The following versions are useful historical reference points because they were explicitly involved in project development:

```text
Topaz Gigapixel   1.3.1
Topaz Photo AI    1.6.1
Topaz Video       1.6.1
Topaz Sharpen AI  4.1.0
```

Later development has also involved:

```text
Gigapixel / Photo AI 8.x-era behavior
legacy 4.x / 1.x-era image-model behavior
legacy VEAI model infrastructure
```

These entries provide historical context, but the current release-validation table should remain the authoritative statement of what has been tested against the current stable server build.

---

# 36. Compatibility Documentation Rules

To keep this page trustworthy:

## Rule 1

Record exact versions whenever possible.

Bad:

```text
Photo AI works.
```

Better:

```text
Photo AI 1.6.1 tested on Windows with local model serving.
```

---

## Rule 2

Separate direct testing from observation.

Bad:

```text
Gigapixel 8.x supported
```

when only network traffic was observed.

Better:

```text
Gigapixel 8.x-era traffic observed; exact release validation pending.
```

---

## Rule 3

Record limitations.

If one model family fails, do not hide it behind a general compatibility label.

---

## Rule 4

Re-run verification after recovery.

A new version that required newly recovered assets should not be marked verified until the repository passes verification again.

---

## Rule 5

Preserve historical results.

When a new version replaces an old one, keep the prior result in a historical table rather than deleting it.

Long-term preservation is part of the project's purpose.

---

# 37. Suggested Historical Compatibility Table

As testing grows, move old entries here.

| Application | Version | Test Era | Status at Time | Notes |
| --- | --- | --- | --- | --- |
| Gigapixel | 1.3.1 | Historical development | Tested | Used during early project coverage. |
| Photo AI | 1.6.1 | Historical development | Tested | Included in initial multi-application repository work. |
| Video | 1.6.1 | Historical development | Tested | Included in video model infrastructure work. |
| Sharpen AI | 4.1.0 | Historical development | Tested | Important reference for HTTP-to-HTTPS model recovery behavior. |

---

# 38. Current Release Section

The current documentation baseline is:

```text
Current Offline Server Release: 7.0.3 (262)
Documentation Baseline:         Build 262
Compatibility Matrix Updated:   2026-09-17
```

Future releases should update this section and preserve the previous Build 262 results in the historical compatibility record.

This prevents older evidence from being mistaken for validation of a later release.

---

# 39. Reporting a Compatibility Problem

When reporting a problem with a specific Topaz application version, include:

```text
Topaz application:
Topaz version:
Operating system:
Offline Server release:
Creator build:

What feature was used:
Requested model/resource:
Hostname:
URL/path if known:

Repeater result:
Downloader result:
Verifier result:

Was Internet available:
Was recovery attempted:

Error.txt contents relevant to request:
Other notes:
```

Do not delete the error record before the recovery investigation is complete.

---

# 40. Distinguishing Application Failure from Server Failure

If an application does not work, determine where the request path failed.

Use this sequence:

```text
Did application make request?
        │
        ├── No → application/configuration issue
        │
        ▼
Did hostname resolve locally?
        │
        ├── No → routing issue
        │
        ▼
Did TLS succeed?
        │
        ├── No → certificate/SNI issue
        │
        ▼
Did Repeater recognize route?
        │
        ├── No → route/discovery issue
        │
        ▼
Was local file found?
        │
        ├── No → repository/recovery issue
        │
        ▼
Was file served?
        │
        ├── No → server/file issue
        │
        ▼
Did application accept it?
        │
        ├── No → application/resource compatibility issue
        │
        ▼
PASS
```

This prevents unrelated problems from being grouped under the vague label:

```text
"not supported"
```

---

# 41. Compatibility and Repository Completeness

Compatibility can improve over time without changing the fundamental server architecture.

Example:

```text
Application version works
        ↓
requests one unknown model
        ↓
model recovered
        ↓
repository updated
        ↓
same server architecture now covers more features
```

This is one of the reasons the project separates:

```text
application compatibility
```

from:

```text
repository completeness
```

---

# 42. Compatibility and Release Candidates

Build 262 is the current documentation and compatibility baseline.

Future development builds and release candidates should not automatically replace the public compatibility matrix until their release validation is complete.

The recommended process for later builds is:

```text
Development build
      ↓
targeted testing
      ↓
release candidate
      ↓
full regression / self-test
      ↓
stable release
      ↓
update public compatibility matrix
```

Internal test-number history belongs primarily on **[Developer / Engineering Notes](Developer-and-Engineering-Notes)** rather than in the main compatibility table.

---

# 43. What This Page Should Eventually Contain

As the project matures, this page should become the canonical reference for:

- every explicitly tested Topaz version;
- operating systems used during testing;
- known model families exercised;
- legacy compatibility;
- known unsupported features;
- newly introduced hostnames;
- required recovery actions;
- current compatibility status.

The page should remain factual and version-specific.

---

# 44. Current Known Application Families

At a glance, the project currently covers or preserves infrastructure associated with:

```text
Topaz Gigapixel
Topaz Photo AI
Topaz Video
Topaz Sharpen AI
Legacy Gigapixel / image-model infrastructure
Legacy Video Enhance AI / VEAI infrastructure
```

Additional Topaz products should be added only when there is concrete repository or runtime evidence for them.

---

# 45. Where to Go Next

The next page documents the program that generates the complete project package:

**[5. Offline Download Creator](Offline-Download-Creator)**

Related pages:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Known Limitations](Known-Limitations)**

---

## Previous Page

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**

## Next Page

**[5. Offline Download Creator](Offline-Download-Creator)**
