# Supported Applications & Versions

> What application generations are represented, selectable, shared, or merely preserved as historical evidence.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. What “Supported” Means

This wiki uses several distinct statuses:

- **represented** — explicit preserved inventory exists;
- **selectable** — the current profile can enable/disable the group;
- **runtime verified** — the exact application completed an end-to-end current workflow test;
- **observed/historical** — relevant traffic or infrastructure is preserved, without claiming current full compatibility.

```text
manifest exists ≠ every application feature has been verified
```

# 3. Current Selection Choices

Current application line:

- Gigapixel 1.3.1;
- Photo 1.6.1;
- Video 1.6.1 **or** Video 1.7.1.

Legacy line:

- Gigapixel 5.5.2 **or** 8.4.4;
- Photo AI 4.0.1;
- Video AI 3.1.8 OpenVINO + ONNX GPU **or** Video AI 7.1.5;
- Sharpen AI 4.1.0.

Raw Models and dynamic recovery state remain mandatory.

# 4. Frozen Inventory Summary

The strict frozen V2 Manifest Index contains **13 snapshots**.

| Application / Inventory | Frozen entries | Known size | Role |
| --- | ---: | ---: | --- |
| Video 1.6.1 | 127 | 14.51 GiB | Current, selectable |
| Video 1.7.1 | 332 logical / 330 unique | 66.40 GiB logical / 52.23 GiB unique | Current, selectable |
| Gigapixel 1.3.1 | 97 | 22.89 GiB | Current, selectable |
| Gigapixel 5.5.2 | 96 authoritative | 8.19 GiB | Legacy, selectable |
| Gigapixel 8.4.4 | 87 | 13.12 GiB | Legacy, selectable |
| Photo 1.6.1 | 126 | 40.11 GiB | Current, selectable |
| Photo AI 4.0.1 | 98 | 12.18 GiB | Legacy, selectable |
| Video AI 3.1.8 OpenVINO + ONNX GPU | 2,041 | 104.09 GiB | Legacy, selectable |
| Sharpen AI 4.1.0 | 98 | 6.95 GiB | Legacy, selectable |
| Raw Models | 132 | 32.02 GiB | Shared, mandatory |

The remaining snapshots cover supplemental package inventories associated with preserved Video generations.

# 5. Overall Static Totals

Strict frozen totals:

```text
3,245 logical entries
3,072 unique physical files
358.71 GiB known logical
319.18 GiB known unique physical
```

Overall static totals add one retained Video AI 7.1.5 package path with no authoritative size/SHA metadata:

```text
3,246 logical entries
3,073 physical paths
```

# 6. Video 1.7.1

Video 1.7.1 replaces 1.7.0 as the current captured newer Video generation in Build 263. Its inventory contains **332 logical entries / 330 unique physical files**.

The capture also preserves approved host relationships involving `video-models.topazlabs.com` and `video-models-blue.topazlabs.com` where observed.

# 7. Video 1.6.1

Video 1.6.1 remains selectable and carries its associated supplemental package relationships, including the retained Starlight package inventory.

A current v3 profile selects Video 1.6.1 **or** 1.7.1, not both.

# 8. Video AI 3.1.8

The legacy Video AI 3.1.8 OpenVINO + ONNX GPU snapshot preserves **2,041 frozen files / 104.09 GiB** and retains its historical HTTP provenance.

It is mutually exclusive with legacy Video AI 7.1.5 in a current v3 selection profile.

# 9. Video AI 7.1.5

Video AI 7.1.5 remains represented with captured package history. One retained package path lacks authoritative size/SHA-256 metadata and is therefore counted in overall static path totals without contributing authoritative known bytes.

# 10. Gigapixel 5.5.2

Gigapixel 5.5.2 contributes **96 authoritative frozen files / 8.19 GiB**.

An additional **24 GHC candidates** are retained as restricted, non-authoritative historical references. They are not counted as trusted frozen files.

# 11. Gigapixel Versioning

The preserved numbering crosses a product-line reset:

```text
5.5.2 = historical legacy generation
8.4.4 = later legacy pre-reset generation
1.3.1 = current post-reset line
```

Do not infer chronology from the major number alone.

# 12. Shared Raw Models

Raw Models are mandatory because they are shared project state rather than an optional single-product generation. Selection does not allow them to be disabled.

# 13. Logical vs. Physical Counts

A logical entry represents an approved request/inventory identity. A physical file represents one unique stored byte object. Several logical routes can legitimately converge on one physical file when integrity metadata agrees.

Therefore application totals should not be blindly added to estimate disk use.

# 14. Selection Compatibility

The current selection format is schema v3 under `TopazServer/Config/` and includes a canonical payload SHA-256. Older v1/v2 profiles can migrate; newly introduced choices default safely rather than being silently enabled.

# 15. What Version Support Does Not Guarantee

Represented resources do not guarantee:

- licensing/account services;
- every cloud-dependent feature;
- compatibility with future app releases;
- every GPU/backend combination;
- continued upstream availability for resources not already preserved.

# 16. Related Pages

See **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)** for snapshot authority and **[Offline Download Creator](Offline-Download-Creator)** for how selection is generated and stored.

## Previous Page

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**

## Next Page

**[5. Offline Download Creator](Offline-Download-Creator)**
