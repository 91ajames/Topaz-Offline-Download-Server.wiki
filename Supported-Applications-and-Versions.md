# Supported Applications & Versions

> This page documents the Topaz applications, application generations, model-delivery hosts, and compatibility states known to the **Topaz Offline Download Server**.

For system design, see **[Architecture / How It Works](Architecture-and-How-It-Works)**.

---

# 1. Compatibility Overview

Compatibility with the Topaz Offline Download Server involves more than whether an application launches.

For a Topaz application to use the offline repository successfully, the required path generally looks like:

```text
Topaz application starts
        ↓
Application requests model/resource
        ↓
Topaz hostname resolves to local server
        ↓
Local HTTPS connection succeeds
        ↓
Repeater recognizes the route
        ↓
Required asset exists in repository
        ↓
Asset passes repository integrity requirements
        ↓
Application accepts locally served resource
```

A version can therefore be compatible at one layer while still exposing a missing resource, new route, or other requirement at another.

The current stable offline-server baseline documented on this page is:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

---

# 2. Compatibility Status Definitions

The following terms are used throughout this page.

## Verified

The exact application version has completed the applicable offline workflow against the current project architecture, including representative runtime model/resource requests.

A **Verified** result can include:

- repository verification;
- local hostname routing;
- local HTTPS;
- representative model requests;
- application acceptance of local resources;
- recovery/reverification where required.

Verified does not mean that every possible application feature has been exhaustively exercised.

---

## Tested

The exact application version was directly involved in project testing and important model-delivery behavior was exercised.

This is stronger than simply observing traffic, but the test may not have covered every feature or model family.

---

## Observed

Relevant application behavior has been seen, such as:

- model requests;
- hostnames;
- URLs;
- resource names;
- application-specific traffic.

Observed behavior does not by itself establish full version compatibility.

---

## Legacy

The project preserves infrastructure associated with an older Topaz application generation.

Legacy support can include:

- older hostnames;
- historical URL layouts;
- preserved model files;
- request aliases;
- compatibility mappings.

---

## Partial

Important functionality works, but one or more known limitations remain.

---

## Not Yet Verified

The project contains relevant infrastructure or resources, but the exact application version has not completed the current end-to-end validation process.

A version that is not yet verified should not automatically be interpreted as unsupported.

---

# 3. Current Compatibility Summary

The following application versions and generations are established project reference points for Build 262.

| Application / Generation | Version or Range | Current Status | Notes |
| --- | --- | --- | --- |
| **Topaz Gigapixel** | 1.3.1 | Verified reference | Explicitly represented in project testing and current repository coverage. |
| **Topaz Gigapixel** | Legacy 8.x line | Legacy / Observed | The Gigapixel 8.x line is **older** than the later reset 1.x generation. |
| **Topaz Photo AI** | 1.6.1 | Verified reference | Explicitly represented in project testing and inventory work. |
| **Topaz Photo AI** | Later application generations | Observed | Later Photo AI model/traffic behavior has been examined; exact point-release status remains version-specific. |
| **Topaz Video** | 1.6.1 | Verified reference | Explicitly represented in project development and video-model coverage. |
| **Topaz Sharpen AI** | 4.1.0 | Verified reference | Explicitly represented in project testing, including HTTP-to-HTTPS model behavior. |
| **Legacy image-model infrastructure** | Older generations | Legacy | Older model hosts, URL layouts, and preserved assets remain represented where required. |
| **Legacy Video Enhance AI / VEAI infrastructure** | Historical generations | Legacy | Historical VEAI model hosts and request patterns remain represented where preserved. |

---

# 4. Important Gigapixel Version-Numbering Note

Gigapixel's product numbering changed.

The historical order relevant to this project is:

```text
Gigapixel 8.x
      ↓
older / legacy generation

later product-number reset
      ↓
Gigapixel 1.x
```

Therefore:

> **Gigapixel 8.x is older than the later Gigapixel 1.x generation.**

The lower `1.x` number does **not** mean that the 1.x generation predates Gigapixel 8.x.

This distinction is important when interpreting historical inventory, request behavior, and compatibility notes.

The exact tested Gigapixel reference currently documented by the project is:

```text
Gigapixel 1.3.1
```

---

# 5. Current Build 262 Validation Matrix

| Topaz Application | Exact Version / Generation | Repository Coverage | Local HTTPS / Serving | Status |
| --- | --- | --- | --- | --- |
| **Gigapixel** | 1.3.1 | Covered by current repository and integrity model | Supported | Verified reference |
| **Gigapixel** | Legacy 8.x line | Preserved where legacy assets/routes exist | Supported where mapped | Legacy / Observed |
| **Photo AI** | 1.6.1 | Covered by current repository and integrity model | Supported | Verified reference |
| **Photo AI** | Later application generations | Covered where required assets/routes have been identified | Supported by current architecture | Observed |
| **Topaz Video** | 1.6.1 | Covered by current video repository infrastructure | Supported | Verified reference |
| **Sharpen AI** | 4.1.0 | Covered, including known legacy request behavior | Supported, including required aliases | Verified reference |
| **Legacy image infrastructure** | Historical generations | Covered where preserved assets exist | Supported where routes are represented | Legacy |
| **Legacy VEAI infrastructure** | Historical generations | Covered where preserved video assets exist | Supported through legacy host/path handling | Legacy |

These entries describe the compatibility baseline represented by **Build 262**.

A later application point release can still introduce:

- a new model;
- a new hostname;
- a new URL;
- a new archive;
- a changed redirect;
- a new supporting resource.

Such a change may require dynamic discovery and recovery even when the application remains compatible with the overall server architecture.

---

# 6. Why Exact Versions Matter

Topaz application behavior can change between releases.

A version update can alter:

```text
model filenames
model revisions
hostnames
URL paths
redirect behavior
request ordering
support files
archive layouts
configuration endpoints
```

Therefore:

```text
same Topaz product
        ≠
identical model-delivery behavior
```

and:

```text
one version works
        ≠
every later version automatically works
```

The dynamic recovery system helps the repository adapt to newly observed resources, but exact application compatibility remains version-specific.

---

# 7. Known Topaz Hostnames

The project has handled model/support infrastructure involving:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

Not every application uses every hostname.

Different Topaz products and generations can use different combinations of hosts and URL layouts.

---

# 8. Hostname Roles

| Hostname | General Role |
| --- | --- |
| `models.topazlabs.com` | General Topaz model-delivery infrastructure used by multiple application generations. |
| `image-models.topazlabs.com` | Image-model delivery associated with image-processing products and generations. |
| `models-r2.topazlabs.com` | Additional model/object delivery infrastructure used by portions of the Topaz ecosystem. |
| `video-models.topazlabs.com` | Video-model delivery infrastructure. |
| `veai-models.topazlabs.com` | Historical Video Enhance AI / VEAI model infrastructure. |
| `et.topazlabs.com` | Supporting Topaz application/service traffic represented by project observations. |
| `api.topaz-labs.net` | API/support-resource traffic represented in project infrastructure. |

A known hostname does **not** mean that every path on the hostname is locally served.

The Repeater serves only routes represented by the current known or recovered project state.

---

# 9. Hostname Changes Across Generations

Topaz applications can migrate between infrastructure over time.

Conceptually:

```text
Older application generation
        ↓
legacy model host
        ↓
historical URL layout
```

while a later generation may use:

```text
Later application generation
        ↓
different model host
        ↓
different route or object layout
```

The offline server therefore preserves request identity instead of assuming that every Topaz product permanently uses one host.

---

# 10. Topaz Gigapixel

Gigapixel is one of the primary applications represented by the offline repository.

Known project coverage includes:

```text
Gigapixel 1.3.1
Legacy Gigapixel 8.x behavior
Older image-model infrastructure
```

Again, the version chronology is:

```text
legacy 8.x
      ↓
later reset 1.x generation
```

The 8.x line should not be described as newer than Gigapixel 1.x.

---

## Gigapixel Resource Coverage

Depending on application version and selected enhancement model, Gigapixel can request:

- AI model files;
- model metadata;
- configuration files;
- supporting resources;
- assets shared with other Topaz image applications.

A successful application launch does not prove that every model family is already represented locally.

---

## Representative Gigapixel Test

A practical offline test can exercise more than one available model:

```text
Launch Gigapixel
      ↓
Select first AI model
      ↓
Confirm local request succeeds
      ↓
Select another model
      ↓
Confirm local request succeeds
      ↓
Watch Repeater for unknown resources
```

If Gigapixel requests an unknown in-scope resource, use the standard recovery workflow.

---

# 11. Topaz Photo AI

Known project coverage includes:

```text
Photo AI 1.6.1
```

as an explicit project reference version.

Later Photo AI application/model behavior has also been observed during development.

Photo AI can exercise several independent AI subsystems, so compatibility cannot be established merely by opening an image.

---

## Photo AI Resource Types

Depending on the application version and workflow, Photo AI can request resources related to:

- denoise;
- sharpening;
- upscale;
- face recovery;
- subject detection;
- masking;
- model metadata;
- supporting configuration.

---

## Representative Photo AI Test

Where available:

```text
Open image
   │
   ├── Denoise
   ├── Sharpen
   ├── Upscale
   ├── Face recovery
   └── Other AI-dependent operation
```

The purpose is to exercise different model families rather than testing only application startup.

---

# 12. Topaz Video

Known project coverage includes:

```text
Topaz Video 1.6.1
```

along with historical video-model and VEAI infrastructure.

Video assets can be significantly larger than image-model resources, making repository integrity and partial-download behavior especially important.

---

## Video Resource Types

Video-related resources can include:

- enhancement models;
- interpolation models;
- stabilization-related resources;
- specialized recovery models;
- model runners;
- dependency packages;
- supporting archives;
- configuration/metadata files.

---

## Large Video Assets

Large files make several project protections particularly important:

```text
partial-download handling
resume policy
expected size
SHA-256 validation
retry handling
disk-space availability
```

File size does not weaken the integrity requirement.

A multi-gigabyte file with the wrong SHA-256 is still an invalid repository file.

---

## Representative Video Test

A useful runtime test exercises multiple model families where available:

```text
Enhancement
Interpolation
Stabilization
Specialized recovery / other model
```

A **Verified** reference means representative offline model delivery has been exercised; it does not claim exhaustive testing of every application feature.

---

# 13. Legacy Video Enhance AI / VEAI

The project preserves awareness of historical infrastructure including:

```text
veai-models.topazlabs.com
```

Older Video Enhance AI releases can use request patterns that differ from later Topaz Video releases.

Legacy compatibility can therefore depend on preserving:

- historical model URLs;
- old filenames;
- legacy hostnames;
- route aliases;
- archived model files.

A legacy hostname should not be discarded merely because a later application generation no longer uses it.

---

# 14. Topaz Sharpen AI

Known project coverage includes:

```text
Sharpen AI 4.1.0
```

Sharpen AI was also important during development because its model behavior exposed useful HTTP/HTTPS compatibility cases.

---

# 15. Sharpen AI HTTP-to-HTTPS Behavior

A historical Sharpen request can use:

```text
HTTP model URL
```

while the same asset is available through an approved:

```text
HTTPS equivalent
```

The offline project can preserve the application-facing HTTP identity while preferring HTTPS for acquisition/recovery.

Conceptually:

```text
Sharpen requests HTTP route
        ↓
project knows approved HTTPS twin
        ↓
asset acquired through HTTPS
        ↓
asset validated
        ↓
original HTTP route preserved locally
```

This allows compatibility with older application behavior without treating HTTP as the preferred first trust source.

---

# 16. Legacy Image Infrastructure

Older Topaz image applications can use infrastructure different from current application generations.

Differences can include:

- model filenames;
- request paths;
- hostnames;
- metadata;
- archive layout;
- protocol behavior.

The project preserves older image-model infrastructure where it is required by the repository and known applications.

A modern application working successfully does not automatically prove a historical version still works, and the reverse is also true.

---

# 17. Shared Assets

Some assets can be shared between logical application requests.

For example:

```text
Gigapixel logical URL ──┐
                        │
Photo AI logical URL ───┼──► same validated physical file
                        │
Legacy image URL ───────┘
```

This means:

```text
multiple logical inventory entries
        ↓
one unique physical file
```

That is expected.

The project deliberately distinguishes:

- logical routes;
- logical assets;
- aliases;
- unique physical files.

---

# 18. Same Filename Does Not Mean Same Asset

Two requests can use the same filename while representing different resources.

Identity can depend on:

```text
protocol
hostname
URL path
application family
expected size
expected SHA-256
manifest relationship
```

Therefore:

```text
same filename
      ≠
automatically same asset
```

The Repeater and manifests preserve route identity rather than resolving files by filename alone.

---

# 19. Compatibility Has Multiple Layers

A version can succeed at one layer and fail at another.

## Application Layer

Does the application itself start normally?

Application startup is mostly outside the Offline Download Server's responsibility.

---

## Hostname Layer

Do supported Topaz hostnames resolve to the intended local or LAN server?

```text
Topaz hostname
      ↓
local/LAN Repeater
```

If not, the application never reaches the offline server.

---

## TLS Layer

Can the application establish the expected HTTPS connection?

This depends on:

- certificate trust;
- hostname handling;
- SNI;
- current Repeater TLS state.

---

## Route Layer

Does the Repeater recognize the exact request?

---

## Repository Layer

Does the required physical resource exist?

---

## Integrity Layer

Does the file satisfy the project's applicable integrity requirements?

---

## Application-Acceptance Layer

Does the Topaz application successfully consume the resource returned by the Repeater?

---

## Recovery Layer

If the resource was not known previously, can it be:

```text
discovered
recovered
validated
reconciled
verified
served
```

correctly?

---

# 20. What “Works Offline” Means

For this project, offline compatibility refers specifically to local delivery of the model and support resources represented by the repository.

It does not automatically mean that every Topaz service works without Internet access.

Separate Topaz functionality can involve:

- account login;
- licensing;
- activation;
- subscription state;
- update checking;
- cloud services;
- other vendor APIs.

Therefore:

```text
offline model serving works
        ≠
every Topaz online service is replaced
```

The project is not intended to bypass licensing or activation systems.

---

# 21. Newer Application Versions

A later Topaz release can remain compatible with the server architecture while requesting an asset that is not yet present in the repository.

Example:

```text
new application version
        ↓
same known hostname
        ↓
new model URL
        ↓
Repeater records unknown approved request
        ↓
recovery workflow
        ↓
repository expanded
```

This is not automatically a compatibility failure.

It may simply mean the newer version requires an additional resource.

---

# 22. Unknown Resource Recovery

When a newer application requests an unknown in-scope resource:

```text
Application request
        ↓
Repeater cannot resolve known asset
        ↓
Error.txt / discovery state
        ↓
Creator rerun with Internet available
        ↓
candidate source identified
        ↓
asset recovered
        ↓
integrity/provenance established
        ↓
Server Assets and Discovered Assets reconciled
        ↓
Verifier run
        ↓
Repeater restarted
        ↓
application retested
```

A resource is not considered fully integrated merely because a download succeeded.

---

# 23. Application Version vs. Repository Completeness

These are separate concepts.

A Topaz version can be compatible with the architecture but expose an asset not yet present locally.

For example:

```text
Application version works with Repeater
        ↓
one new model is requested
        ↓
model is recovered
        ↓
same application now has broader offline coverage
```

The application did not necessarily become “supported” only after the recovery; rather, the repository became more complete for that version.

---

# 24. Resource Availability vs. Compatibility

Another important distinction is between:

```text
compatibility
```

and:

```text
source availability
```

A required resource may be architecturally supported but no longer recoverable from its upstream source.

Example:

```text
application requests known-compatible resource
        ↓
resource not preserved locally
        ↓
upstream copy no longer exists
```

That is fundamentally different from:

```text
Repeater cannot understand the request
```

Verified backups are therefore important for long-term compatibility.

---

# 25. Integrity Availability

Not every historical asset necessarily has an externally authoritative SHA-256.

Where authoritative SHA-256 exists:

```text
expected SHA-256
      ↓
primary byte-identity authority
```

Where it does not, the project can use other evidence such as:

- measured SHA-256;
- known file size;
- recovery provenance;
- ZIP structural validation where appropriate;
- consistent manifest relationships.

A measured recovery hash is useful for future local consistency, but it should not be misrepresented as an externally authoritative hash if no independent reference existed.

---

# 26. Telemetry and Non-Model Requests

Topaz applications can make network requests unrelated to model delivery.

Examples may include:

- telemetry;
- analytics;
- account services;
- update checks;
- licensing;
- API calls;
- model downloads.

The Offline Download Server does not automatically turn every observed Topaz-related request into repository inventory.

Only requests within the project's approved serving/recovery scope should become model/support assets.

---

# 27. A New Hostname Does Not Automatically Mean a New Model Host

If a new application version contacts an unfamiliar hostname, the hostname needs to be understood before it is added to offline-serving infrastructure.

It could represent:

```text
model delivery
support resource
telemetry
licensing
account service
unrelated API
```

The project intentionally avoids converting arbitrary application traffic into trusted local routes.

---

# 28. Cross-Platform Server Compatibility

Application compatibility and server-platform compatibility are related but separate.

The server is designed for:

```text
Windows
Linux
macOS
```

Platform-specific integration can differ because of:

- Python command naming;
- certificate trust stores;
- privilege elevation;
- hosts-file handling;
- filesystem case sensitivity;
- launcher format.

A repository that verifies on one platform should retain the same asset integrity, but platform-specific serving behavior still needs the appropriate local setup.

---

# 29. Windows

Windows has been a primary project development and validation environment.

Relevant compatibility areas include:

- Python execution;
- generated `.bat` launcher;
- certificate installation;
- UAC behavior;
- local hosts/network setup;
- Downloader;
- Verifier;
- Repeater;
- supported Topaz application runtime.

---

# 30. Linux

Linux support primarily concerns running the offline-server toolchain.

Relevant areas include:

- `python3`;
- Downloader;
- Verifier;
- Repeater;
- generated shell launcher;
- system certificate installation;
- trust-store refresh;
- `sudo` ordering;
- privilege drop;
- LAN serving.

Normal Repeater operation should not require leaving the entire server running as root.

---

# 31. macOS

macOS support includes:

- Python 3 execution;
- Downloader;
- Verifier;
- Repeater;
- generated `.command` launcher;
- certificate trust installation;
- hostname routing;
- local/LAN serving.

---

# 32. Hardware and Platform Profiles

Topaz applications can choose different resources depending on hardware or runtime profile.

Possible differences can involve:

```text
x64
ARM64
CPU capabilities
GPU vendor
application-specific acceleration
```

A model set exercised on one machine does not automatically prove that every hardware-dependent request has been observed.

This is another reason dynamic discovery remains useful even with a verified repository.

---

# 33. Large Video-Model Considerations

Video applications can expose especially large assets.

Compatibility testing for those resources also depends on the repository successfully handling:

- large downloads;
- partial transfers;
- safe resume behavior;
- disk capacity;
- authoritative size;
- SHA-256 verification.

Large size does not change the trust standard.

---

# 34. Legacy Compatibility

Long-term preservation is one of the reasons the project retains older infrastructure.

Legacy support can include:

```text
old hostname
old route
old model filename
old request alias
old application-specific resource
```

Removing a route solely because current applications no longer use it could break preserved historical applications.

Legacy behavior is therefore retained where there is concrete repository or runtime evidence for it.

---

# 35. Stable Build vs. Development Builds

The compatibility baseline on this page applies to:

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

Development candidates and internal test revisions are engineering checkpoints.

They are not separate public compatibility baselines unless explicitly released as such.

---

# 36. Current Historical Reference Versions

The main exact application versions represented in the current project history are:

```text
Topaz Gigapixel   1.3.1
Topaz Photo AI    1.6.1
Topaz Video       1.6.1
Topaz Sharpen AI  4.1.0
```

In addition, the repository and architecture preserve relevant behavior associated with:

```text
legacy Gigapixel 8.x
older image-model infrastructure
legacy Video Enhance AI / VEAI infrastructure
later observed Photo AI behavior
```

The Gigapixel chronology should always be interpreted correctly:

```text
8.x = older legacy generation
1.x = later reset generation
```

---

# 37. How to Interpret a Version Not Listed Here

If a Topaz version is not explicitly listed, that does **not** automatically mean it is incompatible.

The practical possibilities are:

```text
same existing routes and assets
        ↓
works immediately
```

or:

```text
same architecture
+
one or more new resources
        ↓
recovery required
```

or:

```text
new network/protocol behavior
        ↓
server update required
```

The Repeater output and recovery system help distinguish these cases.

---

# 38. Testing a Newer Topaz Version

Before testing a newly installed Topaz release:

```text
Run current Verifier
        ↓
confirm repository is clean
        ↓
start current Repeater
        ↓
launch new application version
        ↓
exercise representative AI features
        ↓
watch for unknown requests
```

If unknown in-scope resources appear, complete the normal recovery workflow and run the Verifier again before treating the expanded repository as known-good.

This gives the test a clean before-and-after state.

---

# 39. Diagnosing a Compatibility Problem

If an application feature does not work, identify the layer where it fails.

```text
Did the application make the request?
        │
        ├── No
        │     └── application/feature behavior
        │
        ▼
Did hostname resolve locally?
        │
        ├── No
        │     └── hosts/DNS problem
        │
        ▼
Did TLS succeed?
        │
        ├── No
        │     └── certificate/SNI problem
        │
        ▼
Did Repeater recognize the route?
        │
        ├── No
        │     └── discovery/route problem
        │
        ▼
Does the local asset exist?
        │
        ├── No
        │     └── repository/recovery problem
        │
        ▼
Does the asset verify?
        │
        ├── No
        │     └── integrity/repair problem
        │
        ▼
Did application accept it?
        │
        ├── No
        │     └── application/resource compatibility problem
        │
        ▼
PASS
```

This is much more useful than treating every failure as simply:

```text
unsupported
```

---

# 40. Compatibility Information

This page is the canonical application-compatibility reference for the current stable Topaz Offline Download Server release.

Compatibility can vary by:

- application version;
- application generation;
- operating system;
- model family;
- hardware-dependent resource selection;
- required hostname;
- URL path;
- repository completeness;
- newly discovered resources.

A version not marked **Verified** should be treated as **not yet fully verified**, not automatically unsupported.

The project is specifically designed so compatible application coverage can expand through the **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)** workflow without weakening the repository's integrity requirements.

---

# 41. Current Known Application Families

The project currently covers or preserves infrastructure associated with:

```text
Topaz Gigapixel
Topaz Photo AI
Topaz Video
Topaz Sharpen AI
Legacy Gigapixel / image-model infrastructure
Legacy Video Enhance AI / VEAI infrastructure
```

Other Topaz products should be considered covered only when concrete repository or runtime evidence exists for them.

---

# 42. Where to Go Next

The next page documents the program that generates the project tools, manifests, helpers, and recovery state:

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