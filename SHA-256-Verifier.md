# SHA-256 Verifier

> Independently checks the repository that the Downloader/Creator built, including frozen, dynamic, supplemental, and Server Asset state.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

Generated location:

```text
TopazServer/Config/Topaz_Offline_Download_Creator_SHA256_Verifier.py
```

# 2. Why a Separate Verifier Exists

A Downloader that writes files should not be the only component declaring those files correct. The Verifier reloads current state and checks the repository independently of the transfer result.

# 3. Full Build Authentication vs. Selected Scan

The Verifier authenticates the complete frozen build metadata first, then resolves the selected physical set.

```text
full frozen metadata authentication
      ↓
selection-v3 validation
      ↓
selected repository scan
```

Unselected optional groups do not need to be physically present, but malformed frozen metadata is still a build failure.

# 4. Selection v3

The profile is loaded from `TopazServer/Config/` and current v3 payloads require their canonical `selection_payload_sha256` to match. Legacy v1/v2 profiles can be interpreted for migration compatibility.

Raw Models and dynamic state remain mandatory.

# 5. Frozen Inventory Checks

For each selected frozen physical record the Verifier checks safe path state, expected size, and authoritative SHA-256. Logical references are counted separately from unique physical files so shared bytes are not rescanned needlessly.

# 6. Supplemental Content

Supplemental package records are verified according to the metadata available. Where authoritative hashes exist they dominate; no-hash ZIPs can use bounded structural/CRC validation rather than pretending an absent hash exists.

# 7. Dynamic Inventory and Assets

Discovered Inventory and Discovered Assets are mutable state, so the Verifier validates their schemas, canonical payload checksums, counts, approved hosts/paths, integrity fields, and classification relationships.

Dynamic files do not become frozen Manifest Index entries.

# 8. Server Assets

Server Assets are verified separately because they represent explicit server-visible support/static files rather than the primary model/package inventory. Their own SHA-256 result is shown separately in the summary.

# 9. SHA-256 Repair Schema 3

Primary frozen-inventory failures can produce:

```text
TopazServer/Manifests/Topaz_Offline_Download_Creator_SHA256_Repair.json
```

Build 263 uses schema 3, binding repair state to the build/inventory and a canonical failure payload. This prevents a stale or hand-edited failure list from silently becoming current repair authority.

# 10. Error.txt Failure Sections

Verifier failure reporting is grouped and de-duplicated by reason instead of appending repeated lines indefinitely. Typical categories include missing, size mismatch, hash mismatch, read error, unsafe path, and content mismatch.

Known requirements outside the active selection can be represented as `Selection needed` rather than misclassified as unknown corruption.

# 11. No-Hash ZIP Reporting

When a no-hash ZIP requires content validation/replacement, the Verifier/Downloader workflow uses Error.txt as the operational bridge. Once the ZIP validates successfully, the corresponding unresolved report entry can be closed.

# 12. Filesystem Safety

Verification rejects link-like/unsafe managed paths and treats read errors as integrity failures. It does not follow arbitrary filesystem indirection merely because the resulting target contains plausible bytes.

# 13. Summary Output

The full summary separates:

- Logical Inventory Entries;
- Unique Physical Files;
- Server Asset Files;
- Reported Found / Reported Fixed;
- Verified File Set;
- Inventory SHA-256 Verified;
- Server Asset SHA-256 Verified;
- SHA-256 Integrity Result;
- File/Content Integrity Result.

This prevents one high-level “PASS” from hiding which layer actually succeeded.

# 14. Result Meaning

`SHA-256 Integrity Result` fails on authoritative hash/read failures or incomplete expected SHA coverage. `File/Content Integrity Result` is broader and includes non-hash failures such as missing/unsafe/content-invalid state.

# 15. Validate-Only Mode

```text
--validate-only
```

checks the frozen/dynamic/supplemental/Server Asset configuration without scanning the Mirror contents. Launchers use this as a preflight; it is not a replacement for full verification.

# 16. Repair Workflow

```text
Verifier detects primary failures
      ↓
write authenticated repair schema 3
      ↓
Downloader repair-only
      ↓
Verifier full scan again
```

Do not manually fabricate repair JSON to force a download.

# 17. Exit Semantics

Unsupported arguments fail explicitly. Normal operational exit meanings remain `0 SUCCESS`, `1 INCOMPLETE`, `2 FAILED`, and `130 CANCELLED` where cancellation applies in the coordinated workflow.

# 18. Related Pages

See **[Downloader](Downloader)** for mutation/repair, **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)** for data authority, and **[Integrity & Trust Model](Integrity-and-Trust-Model)** for what SHA-256 does and does not prove.

## Previous Page

**[6. Downloader](Downloader)**

## Next Page

**[8. HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
