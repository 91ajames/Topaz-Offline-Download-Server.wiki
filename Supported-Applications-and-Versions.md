# Supported Applications & Versions

"Captured" means a version or resource group is represented in the inventory. It **does not** claim that every application feature has passed an end-to-end test. Installation selection controls the active set without changing the frozen reference set.

## Application inventories

| Group | Logical records | Selection |
| --- | ---: | --- |
| **Current** | | |
| Video 1.6.1 | 127 | Current Video alternative |
| Video 1.7.1 (includes Starlight 2.6) | 332 | Current Video alternative |
| Photo 1.6.1 | 126 | Optional |
| Gigapixel 1.3.1 | 97 | Optional |
| **Legacy** | | |
| Video AI 3.1.8 OpenVINO + ONNX GPU | 2,041 | Legacy Video AI alternative |
| Video AI 7.1.5 extra packages | 6 | Legacy Video AI alternative |
| Gigapixel 5.5.2 | 96 | Legacy Gigapixel alternative |
| Gigapixel 8.4.4 | 87 | Legacy Gigapixel alternative |
| Photo AI 4.0.1 | 98 | Optional |
| Sharpen AI 4.1.0 | 98 | Optional |
| **Shared and extra resources** | | |
| Raw Models | 132 | **Mandatory** |
| RAW Algorithm Models | 1,004 | **Optional (off by default)** |
| Video 1.6.1 extra packages | 5 | Associated captured packages |
| Starlight 2.5 extra package | 1 | Associated captured package |

The group rows total **4,250 logical entries**. These are logical counts, not an estimate of unique disk files. Exact overall storage and manifest counts are maintained on [Manifests & Asset Inventory](Manifests-and-Asset-Inventory).

## Version alternatives

A current selection-v4 profile chooses at most one current Video version (**1.6.1 or 1.7.1**), one legacy Gigapixel version (**5.5.2 or 8.4.4**), and one legacy Video AI version (**3.1.8 or 7.1.5**). The version numbers span product-line changes: Gigapixel 1.3.1 belongs to the newer line, not a historical predecessor of 5.5.2.

## Two important inventory boundaries

- Gigapixel 5.5.2 has **96 authoritative files**. Its additional **24 restricted GHC references** are preserved for investigation but are **not** trusted inventory.
- One Video AI 7.1.5 package, `astra_support/20250825/models.zip`, retains its captured route without authoritative size/SHA-256 metadata. Its path is kept in overall static accounting without fabricated known bytes.

## What support does not mean

An inventory snapshot preserves identified requirements; it is not a guarantee of activation, cloud functionality, future compatibility, or full runtime test coverage. See [Known Limitations](Known-Limitations).

---

**Previous:** [3. Architecture / How It Works](Architecture-and-How-It-Works) · **Next:** [5. Offline Download Creator](Offline-Download-Creator)
