# Supported Applications & Versions

> This page documents the application generations, exact versions, and supplemental inventory currently represented by the **Topaz Offline Download Server**.

For setup instructions, see **[Installation & Quick Start](Installation-and-Quick-Start)**.

For system design, see **[Architecture / How It Works](Architecture-and-How-It-Works)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The current Creator contains a preserved inventory spanning both newer application lines and older legacy generations.

The installation-selection system allows only the application/version groups actually needed by a user to be active, while the complete frozen inventory remains part of the project reference state.

---

# 2. What "Supported" Means Here

This page distinguishes several different ideas that should not be collapsed into one status.

## Represented in the inventory

The project contains a captured manifest, embedded inventory, or other explicit repository definition for that version or resource group.

## Selectable

The current Creator allows that application/version group to be included or excluded from the active installation profile.

## Runtime verified

The exact application version has completed an end-to-end test using the current server/repository workflow.

## Observed / historical

Relevant traffic, hosts, paths, model behavior, or older infrastructure is preserved, but that fact alone does not prove a current full application compatibility test.

Therefore:

```text
manifest exists
      ≠
application fully verified
```

and:

```text
asset can be served
      ≠
every application feature tested
```

---

# 3. Current Application Selection

The current installation profile exposes the following application choices.

## Current application line

- **Gigapixel 1.3.1**
- **Photo 1.6.1**
- **Video 1.6.1**
- **Video 1.7.0**

For Video, the Creator asks for one current version:

```text
1.6.1
```

or:

```text
1.7.0
```

The two current Video selections are mutually exclusive in the installation profile.

## Legacy application line

Legacy selection can include:

- **Gigapixel 8.4.4**
- **Photo AI 4.0.1**
- **Video AI 7.1.5**
- **Sharpen AI 4.1.0**

## Always-enabled project state

The selection system also retains required shared/dynamic state such as:

- Raw Models;
- Error.txt recovery;
- Discovered Inventory;
- Discovered Assets.

These are not treated as ordinary optional application toggles.

---

# 4. Important Gigapixel Versioning Note

Topaz reset the Gigapixel version numbering.

Therefore:

> **Gigapixel 8.4.4 belongs to the older legacy generation, while Gigapixel 1.3.1 belongs to the later post-reset line.**

Do not interpret:

```text
8.x
```

as newer than:

```text
1.x
```

for these two generations.

The version number alone does not describe their chronology.

---

# 5. Current Frozen Inventory

The current Creator represents the following main application inventories:

| Application / Inventory | Files | Known Size | Selection Role |
| --- | ---: | ---: | --- |
| **Video 1.6.1** | 127 | 14.51 GB | Current, selectable |
| **Video 1.7.0** | 322 | 49.88 GB | Current, selectable |
| **Gigapixel 1.3.1** | 97 | 22.89 GB | Current, selectable |
| **Gigapixel 8.4.4** | 87 | 13.12 GB | Legacy, selectable |
| **Photo 1.6.1** | 126 | 40.11 GB | Current, selectable |
| **Photo AI 4.0.1** | 98 | 12.18 GB | Legacy, selectable |
| **Sharpen AI 4.1.0** | 98 | 6.95 GB | Legacy, selectable |
| **Raw Models** | 132 | 32.02 GB | Shared / required reference inventory |

The figures above describe the individual inventory groups.

They should not simply be added together to estimate required disk space because logical records can overlap physical files.

---

# 6. Supplemental Package Inventories

The Creator also contains supplemental package groups.

| Supplemental Inventory | Files | Known Size |
| --- | ---: | ---: |
| **Video AI 7.1.5 Extra Packages** | 6 | 10.16 GB |
| **Video 1.6.1 Extra Packages** | 5 | 21.30 GB |
| **Starlight 2.5 Extra Packages** | 1 | 6.79 GB |

These are repository support/package inventories rather than separate application products in the installation menu.

Their inclusion is controlled by the current generated inventory/selection relationships.

---

# 7. Full Inventory Accounting

For the current frozen project state:

```text
Snapshot Manifests          : 11
Logical Inventory Entries   : 1099
Known Logical Inventory Size: 229.91 GB
Unique Physical Files       : 927
Known Unique Physical Size  : 197.20 GB
```

The distinction between logical and physical inventory is important.

```text
logical route / inventory record
      ≠
unique file stored on disk
```

Multiple known routes can intentionally resolve to the same physical file.

---

# 8. Active Installation Size Can Be Smaller

The full frozen inventory is broader than the active installation a user may choose.

Conceptually:

```text
full preserved inventory
        ↓
application/version selection
        ↓
active required inventory
        ↓
Downloader / Verifier
```

This is why the current Creator can avoid requiring the entire full repository when a user only needs particular application generations.

The actual selected size depends on:

- selected applications;
- shared assets;
- physical-file overlap;
- supplemental packages;
- previously discovered assets.

---

# 9. Gigapixel 1.3.1

**Gigapixel 1.3.1** belongs to the later post-reset Gigapixel line.

Current repository representation:

```text
Files: 97
Known size: 22.89 GB
```

The version is independently selectable in the current installation profile.

Relevant resources can include:

- upscale/model files;
- supporting model metadata;
- shared Raw Models;
- host/path aliases used by the application.

Because some physical resources can be shared, the inventory count does not imply 97 unique files exclusive to Gigapixel.

---

# 10. Legacy Gigapixel 8.4.4

**Gigapixel 8.4.4** is retained as a legacy generation.

Current repository representation:

```text
Files: 87
Known size: 13.12 GB
```

It is independently selectable when legacy support is enabled.

This generation should always be described as older than the later reset 1.x line.

---

# 11. Photo 1.6.1

**Photo 1.6.1** is represented as a current selectable application group.

Current repository representation:

```text
Files: 126
Known size: 40.11 GB
```

This is separate from the legacy **Photo AI 4.0.1** inventory.

That distinction matters because the two names/version lines represent different captured application generations in the current project.

---

# 12. Legacy Photo AI 4.0.1

**Photo AI 4.0.1** remains available as a legacy selectable group.

Current repository representation:

```text
Files: 98
Known size: 12.18 GB
```

Do not merge this entry with **Photo 1.6.1** when documenting or selecting the installation.

They have separate inventory identities.

---

# 13. Video 1.6.1

**Video 1.6.1** is one of the current selectable Video versions.

Main captured inventory:

```text
Files: 127
Known size: 14.51 GB
```

The project also contains:

```text
Video 1.6.1 Extra Packages
Files: 5
Known size: 21.30 GB
```

Video resources can include large model files and supporting packages, making correct partial/resume and SHA-256 behavior especially important.

---

# 14. Video 1.7.0

**Video 1.7.0** is also represented by the current frozen inventory.

Main captured inventory:

```text
Files: 322
Known size: 49.88 GB
```

It can be selected instead of Video 1.6.1 in the current installation profile.

The presence of this complete captured inventory means the Creator, Downloader, and Verifier understand its current repository requirements.

That statement should not be confused with claiming that every Video 1.7.0 feature has undergone exhaustive runtime testing.

---

# 15. Video 1.6.1 vs. Video 1.7.0

The two Video inventories are separate captured application states.

They should not be treated as:

```text
same inventory with a different version label
```

Video 1.7.0 has a substantially larger captured inventory than Video 1.6.1.

The installation profile therefore asks which current Video generation should be active rather than requiring both.

When comparing the two versions, account for:

- exact matching resources;
- changed resources;
- newly introduced resources;
- removed resources;
- shared physical files;
- version-specific package relationships.

---

# 16. Legacy Video AI 7.1.5

The legacy selection system includes:

```text
Video AI 7.1.5
```

The project preserves relevant application-state/model infrastructure and a supplemental package inventory for this generation.

Supplemental package inventory:

```text
Files: 6
Known size: 10.16 GB
```

This is distinct from the newer **Video 1.x** line.

---

# 17. Legacy Sharpen AI 4.1.0

**Sharpen AI 4.1.0** remains represented as a legacy selectable application.

Current repository representation:

```text
Files: 98
Known size: 6.95 GB
```

Sharpen is also historically important to the project because its observed request behavior helped establish the distinction between:

```text
application-facing request URL
```

and:

```text
actual retrieval source URL
```

The local route can preserve the application-facing relationship while acquisition uses the appropriate known source.

---

# 18. Raw Models

The Creator contains a shared embedded **Raw Models** inventory:

```text
Files: 132
Known size: 32.02 GB
```

Raw Models are treated as required shared reference state rather than an ordinary optional application toggle.

Individual applications can depend on shared model infrastructure, so this inventory should not be assigned exclusively to one product based only on filenames.

---

# 19. Starlight 2.5

The project contains a supplemental:

```text
Starlight 2.5
```

package inventory.

Current representation:

```text
Files: 1
Known size: 6.79 GB
```

Starlight is handled as supplemental package state rather than as a standalone application-selection entry.

---

# 20. Legacy Host Infrastructure

Historical application generations can use hostnames or URL structures that differ from newer products.

Known host families represented by the project include:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

The generated route data is the authority for the current package.

Older application generations should not be assumed to use the same host/path structure as later ones.

---

# 21. Compatibility Is Feature-Dependent

An application can launch successfully without exercising every model dependency.

For example, an image application can have separate resources for:

- denoise;
- sharpen;
- upscale;
- face recovery;
- subject detection;
- masking;
- supporting metadata.

A Video application can expose different resources when using:

- enhancement;
- interpolation;
- stabilization;
- recovery/specialized models;
- large supplemental packages.

Therefore:

```text
application opened
      ≠
all offline dependencies tested
```

---

# 22. Runtime Compatibility Status

When recording an exact application version, use evidence-based status labels.

## Verified

The exact application version completed the intended end-to-end offline workflow, including representative runtime feature testing.

## Tested

The exact version was exercised successfully, but the test was narrower than the project's full verification standard.

## Partial

Important functionality works, but a known limitation or untested area remains.

## Observed

Traffic, models, manifests, URLs, or other behavior from the version/generation has been captured without a complete current runtime test.

## Not Yet Verified

The project contains relevant repository support, but current end-to-end runtime verification has not been established.

## Legacy

The version belongs to an older preserved application generation.

`Legacy` can be combined conceptually with another evidence level; it describes generation age, not by itself the quality of testing.

---

# 23. Repository Coverage vs. Runtime Verification

For documentation purposes, keep these statements separate:

```text
Version exists in current frozen inventory.
```

```text
Version is selectable by the current Creator.
```

```text
Version completed a current runtime compatibility test.
```

The first two can be established directly from the generated project.

The third requires actual application runtime evidence.

This distinction keeps the compatibility table accurate as new manifests are incorporated before full application testing is finished.

---

# 24. Recommended Compatibility Test

When validating an exact version:

```text
Verify repository first
        ↓
start Repeater
        ↓
confirm Root CA / TLS
        ↓
confirm local hostname routing
        ↓
launch exact application version
        ↓
exercise representative model families
        ↓
review unknown requests
        ↓
recover if required
        ↓
rerun Verifier
        ↓
retest application
```

Do not change application versions partway through the same compatibility test without recording the change.

---

# 25. New Unknown Requests

A version can already be represented in the inventory and still reveal a new dependency when an untested feature is used.

If that occurs:

```text
unknown approved request
        ↓
Error.txt / discovery state
        ↓
Creator recovery
        ↓
Downloader if required
        ↓
Verifier
        ↓
Repeater restart
        ↓
application retest
```

The compatibility record should not be finalized until that recovery state is resolved or documented as a limitation.

---

# 26. Testing a Newly Added Version

Before marking a newly added application version supported:

1. capture or construct the inventory;
2. validate manifest structure;
3. generate current Creator state;
4. run the Downloader;
5. run the Verifier;
6. confirm route ownership;
7. confirm local TLS;
8. test representative application features;
9. review discovery output;
10. resolve/reconcile approved unknown requests;
11. rerun the Verifier;
12. record the exact runtime result.

Adding a manifest is only part of this process.

---

# 27. Compatibility Record Template

```text
Application:
Version:
Generation: Current / Legacy
Operating System:
Offline Creator: 7.0.3 Build 262
Test Date:

Present in frozen inventory:
    YES / NO

Selected installation:
    YES / NO

Repository downloaded:
    PASS / FAIL

Repository verified before runtime test:
    PASS / FAIL

Root CA / TLS:
    PASS / FAIL

Hostname / route handling:
    PASS / FAIL

Application launch:
    PASS / FAIL

Representative features tested:
    -

Unknown approved requests:
    None / Details

Recovery required:
    YES / NO

Recovery completed:
    PASS / FAIL / Not applicable

Verifier after recovery:
    PASS / FAIL / Not applicable

Final application retest:
    PASS / FAIL

Compatibility status:
    Verified / Tested / Partial / Observed / Not Yet Verified

Notes:
```

---

# 28. Inventory Figures Are a Snapshot

The figures on this page describe the current frozen Build 262 inventory.

They can change when:

- a new application/version manifest is added;
- supplemental package inventory changes;
- logical aliases are added or corrected;
- physical-file deduplication relationships change.

Dynamic discovered inventory is separate and can also grow at runtime.

Therefore the Creator's current inventory summary remains the final authority for the exact repository being generated.

---

# 29. Current Coverage Summary

| Application / Resource | Version | Generation | In Current Frozen Inventory | User Selectable |
| --- | --- | --- | --- | --- |
| **Gigapixel** | 1.3.1 | Current | Yes | Yes |
| **Gigapixel** | 8.4.4 | Legacy pre-reset | Yes | Yes |
| **Photo** | 1.6.1 | Current | Yes | Yes |
| **Photo AI** | 4.0.1 | Legacy | Yes | Yes |
| **Video** | 1.6.1 | Current | Yes | Yes, one current Video choice |
| **Video** | 1.7.0 | Current | Yes | Yes, one current Video choice |
| **Video AI** | 7.1.5 | Legacy | Yes / supporting inventory | Yes |
| **Sharpen AI** | 4.1.0 | Legacy | Yes | Yes |
| **Raw Models** | Shared inventory | Shared | Yes | Required |
| **Starlight** | 2.5 | Supplemental | Yes | Managed as supplemental inventory |

This table describes project coverage and selection behavior.

It deliberately does not assign a blanket **Verified** runtime status merely from inventory presence.

---

# 30. Where to Go Next

The next page documents the program that generates and reconciles the full project package:

**[5. Offline Download Creator](Offline-Download-Creator)**

Related pages:

- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Testing & Self-Test](Testing-and-Self-Test)**

---

## Previous Page

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**

## Next Page

**[5. Offline Download Creator](Offline-Download-Creator)**
