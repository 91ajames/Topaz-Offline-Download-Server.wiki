# Changelog / Release History

A short public history of functional milestones. Low-level internal test identifiers, trial filenames, and individual experimental fixes are intentionally omitted.

## Version 7.0.3 — Build 263

- Expanded preserved inventory to **14 frozen snapshots**; added an **optional 1,004-entry RAW Algorithm Models** group while keeping the original 132 Raw Models mandatory.
- Added captured coverage for **Video 1.7.1**, **Video AI 3.1.8 OpenVINO + ONNX GPU**, and **Gigapixel 5.5.2**.
- Updated interactive application/version selection with sealed v4 state, current/legacy version alternatives, and selection-aware recovery.
- Hardened safe large-file acquisition, `.part` resume, frozen-byte validation, approved probing aliases, and mismatch quarantine.
- Refined `Error.txt`/repair reporting, no-hash ZIP validation, and dynamic manifest reconciliation.
- Continued managed local HTTP/HTTPS route ownership, Root CA and server-leaf rotation, and cross-platform generated tooling.

The overall preserved static inventory is **4,250 logical entries / 4,077 physical paths**; see [Manifests & Asset Inventory](Manifests-and-Asset-Inventory) for strict frozen versus supplemental accounting.

## Earlier 7.0.x development

The preceding builds established matched Creator/Downloader/Verifier/Repeater generation, application selection, authenticated inventory, protected recovery, and the current short-lived two-tier certificate design. Build 263 incorporates further inventory and safety improvements on that foundation.

## Version 7.0.0 and before

Version **7.0.0** was the major architectural rebuild from **6.2.0**, shifting from a simpler download/mirror workflow toward an explicitly verified, routable local resource environment.

## Upgrade principle

Keep the **matching Creator and generated package together**. When moving to a new build, stop the server, back up the known-good state, regenerate, verify, and retest. See [Installation & Quick Start](Installation-and-Quick-Start) and [Developer & Engineering Notes](Developer-and-Engineering-Notes).

---

**Previous:** [17. Known Limitations](Known-Limitations) · **Next:** [19. Developer & Engineering Notes](Developer-and-Engineering-Notes)
