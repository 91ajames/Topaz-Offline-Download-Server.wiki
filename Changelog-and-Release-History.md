# Changelog / Release History

> Public release history organized by meaningful behavior changes rather than internal development checkpoint numbers.

# 1. Current Release

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

Build 263 is the current synchronized wiki baseline.

# 2. Build 263 — Inventory Expansion

The frozen reference set expands to **13 snapshot manifests / 3,245 logical entries / 3,072 unique physical files**.

Major additions:

- Video 1.7.1 — 332 logical / 330 unique;
- Gigapixel 5.5.2 — 96 authoritative frozen files plus 24 restricted historical references;
- Video AI 3.1.8 OpenVINO + ONNX GPU — 2,041 frozen files.

# 3. Build 263 — Selection v3

Installation selection moves to `TopazServer/Config/` and becomes schema v3 with canonical SHA-256 sealing.

Current v3 enforces mutually exclusive version pairs for legacy Gigapixel, legacy Video AI, and current Video while preserving controlled migration from v1/v2 profiles.

# 4. Build 263 — Current Video and Host Changes

Video 1.7.1 replaces 1.7.0 in the current selectable newer Video slot. Build 263 also preserves the current `video-models-blue.topazlabs.com` relationships in routing and certificate coverage where captured.

# 5. Build 263 — Probing Collisions

A deterministic `Topaz_Offline_Download_Creator_Probing_Collisions.txt` file now describes approved alternate retrieval relationships for known authoritative assets.

Probing can recover expected bytes after eligible primary-source failures without changing frozen size/SHA-256 authority.

# 6. Build 263 — Selection-Aware Recovery

Known frozen resources outside the active profile can report **`Selection needed`** rather than being treated as unknown dynamic discovery. The correct fix is to enable the owning group and regenerate the selected requirement set.

# 7. Build 263 — Failed-Byte Quarantine

Complete authoritative downloads that fail SHA-256 can be preserved as `.FAILED-SHA-BYTE` evidence instead of being silently deleted or promoted. Successful later probing can clean up only the matching managed quarantine state.

# 8. Build 263 — Repair and Error Reporting

The SHA repair file moves to **schema 3**, binding repair state to build/inventory/failure-payload identity.

Verifier failures in Error.txt are grouped/de-duplicated so repeated scans do not produce an unreadable append-only report.

# 9. Build 263 — No-Hash ZIP Workflow

No-hash ZIP validation becomes report-driven. Existing archives are validated only when unresolved report state requires it; invalid reported ZIPs can receive one managed replacement attempt and close only after successful content validation.

# 10. Build 263 — Resource Limits and Failure Precedence

Unknown-size acquisition is capped at **8,000,000,000 bytes**. Terminal resource failures such as disk-full are preserved as the decisive final failure rather than being hidden behind earlier HTTP/integrity results.

# 11. Build 262 — Selection and Trust Hardening

Build 262 introduced the first persistent install-selection model, separation between full frozen authentication and selected physical requirements, stronger recovery commit ordering, authenticated hashless resume checkpoints, descriptor-bound writes, and expanded filesystem-object identity checks.

It also clarified local dual HTTP/HTTPS ordinary model routes while keeping upstream recovery policy stricter.

# 12. Build 262 — Certificate Architecture

The mature two-tier certificate design became explicit:

- Root CA: 4-hour maximum, 31-minute renewal window;
- server leaf: 30-minute maximum, 5-minute renewal window;
- public Root CA trusted by clients;
- rotating leaf excluded from Root trust;
- authenticated public CA rollover history for later cleanup.

# 13. Build 261 — Previous Stable Foundation

Build 261 established much of the modern architecture: separate Downloader/Verifier roles, authoritative SHA-256 verification, two-pass repair, local HTTPS, SNI-aware serving, cross-platform launchers, supplemental package validation, dynamic recovery foundations, Manifest Index, and logical-vs-physical inventory accounting.

# 14. Earlier Milestones

Earlier work progressed from Windows local serving to cross-platform launchers, host-aware routing, provenance-aware recovery, large-file resume, and increasingly explicit integrity/route ownership.

That progression turned the project from an offline downloader into a local preservation environment.

# 15. Upgrade Guidance

When moving between builds:

```text
stop Repeater
→ full Verifier
→ preserve known-good backup
→ replace Creator
→ regenerate complete matched package
→ migrate/reconcile state
→ Downloader/repair
→ full Verifier
→ certificate/network check
→ server/application test
```

Do not mix generated runtime programs from different builds.

# 16. Compatibility Principle

Existing correct preserved bytes do not need to be discarded merely because the Creator evolves. New builds migrate/reconcile compatible persistent state and let the current Verifier confirm the result.

# 17. Release History vs. Engineering History

This page records **what changed publicly**. Detailed defect classes, regression rationale, and source-review methodology live in **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**.

# 18. Current Baseline

For new installations and upgrades, the public release identity is:

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

Use the Creator and generated package as one matched set.

# 19. Related Pages

See **[Supported Applications & Versions](Supported-Applications-and-Versions)** for current inventory and **[Developer / Engineering Notes](Developer-and-Engineering-Notes)** for the reasoning behind the hardening work.

## Previous Page

**[17. Known Limitations](Known-Limitations)**

## Next Page

**[19. Developer / Engineering Notes](Developer-and-Engineering-Notes)**
