# Testing & Self-Test

> The regression model used to prove both that valid state works and that invalid state is rejected for the right reason.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Testing Principle

A useful release test is not just “good input succeeded.” It also proves unsafe or inconsistent input is refused.

```text
expected rejection + actual rejection = test PASS
```

A `REJECTED` result is therefore not automatically a failed project test.

# 3. Running the Creator Self-Test

Windows:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(263).py" --self-test
```

Linux/macOS:

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(263).py" --self-test
```

The self-test is a development/release regression harness, not a replacement for normal repository/application verification.

# 4. Nine Top-Level Categories

The consolidated harness retains these categories:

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

Specific checks inside a category can evolve without changing the public category model.

# 5. Manifest / Database Tests

These validate frozen bundle checksums, 13-snapshot relationships, logical/physical totals, source pinning, canonical payload hashes, dynamic schemas, and check/use behavior so authenticated manifest bytes cannot be swapped before parsing.

# 6. Selection Tests

Current tests cover selection-v3 schema/checksum behavior, v1/v2 migration, mandatory Raw Models/dynamic state, and mutual exclusion of the current/legacy version pairs.

The full frozen inventory must remain authenticated before selected requirements are resolved.

# 7. Route Ownership Tests

Route tests exercise owner/non-owner host combinations, canonical case, dual local HTTP/HTTPS model routes, HTTPS-only special probes, unlisted physical-file denial, and current host relationships including `video-models-blue.topazlabs.com`.

# 8. HTTP / Range Tests

The harness checks normal GET/HEAD behavior, satisfiable ranges, ranged HEAD, and `416` unsatisfiable ranges. Correct range semantics must not bypass safe owned-file access.

# 9. Recovery Tests

Recovery coverage includes request parsing/authorization, HTTP-observation-to-HTTPS acquisition, redirect rules, alias verification, partial durable commits, report closure ordering, hosts-file feedback blocking, and cancellation behavior.

# 10. Build 263 Probing Tests

Newer targeted controls exercise approved probing aliases, GET-status handling, mismatch quarantine cleanup, and resource-failure precedence so a terminal disk/resource error is not masked by an earlier mismatch.

# 11. Partial and Resume Tests

The suite covers fresh exclusive partial creation, safe resume, authenticated hashless checkpoints, legacy/unbound restart, oversized cleanup, full-size partial validation, stalled-resume restart, and final promotion.

# 12. Filesystem Substitution Tests

Negative controls replace or redirect managed objects around validation/promotion and verify that descriptor/object identity protections detect the substitution.

Cleanup tests also confirm that an unrelated replacement object is not blindly deleted merely because it occupies the same pathname.

# 13. Transfer Budget Tests

The Downloader and recovery paths are tested for write-time size limits, including the Build 263 **8,000,000,000-byte** unknown-size ceiling.

# 14. ZIP Validation Tests

ZIP tests cover bounded member/expansion limits, unsupported methods, structural/CRC failure, report-driven no-hash validation, and managed replacement before report closure.

# 15. Verifier / Error Report Tests

Tests cover repair-schema integrity, grouped/de-duplicated failure sections, selection-needed behavior, Server Asset verification, and the distinction between SHA-256 result and broader file/content integrity result.

# 16. Certificate Tests

Certificate-code tests distinguish:

- 4-hour Root CA / 31-minute renewal window;
- 30-minute server leaf / 5-minute renewal window;
- CA vs. leaf constraints;
- SAN/serverAuth coverage;
- key/cert pairing and chain validation;
- authenticated rollover/removal history;
- private-key permissions.

The consolidated self-test does **not** install/remove live system trust-store entries.

# 17. Generated Program Tests

The actual emitted Downloader, Verifier, and Repeater are compiled/validated. Launcher hash checks verify that an altered or stale generated program is rejected instead of silently combined with the current set.

# 18. Determinism Tests

Repeated generation from unchanged trusted inputs is compared for stable manifests, runtime programs, launchers, and related state. Unexplained output drift is treated as release evidence, not harmless noise.

# 19. Platform Validation

Self-test does not prove every native platform integration. Real release validation also checks Windows/macOS/Linux launchers, trust stores, elevation, hosts behavior, permissions, and Repeater startup on the relevant platform.

# 20. What a Clean Self-Test Proves

A clean self-test means the current harness behaved as expected **on that environment**. It does not prove every filesystem, upstream endpoint, future application version, GPU path, or possible concurrency interleaving.

The final operational proof remains full Verifier PASS plus a successful server/application test.

# 21. Release Gate

A concrete defect should leave behind a targeted regression/control. Stable code is not churned merely to improve a lint metric or satisfy speculative concerns with no demonstrated failure consequence.

# 22. Related Pages

See **[Developer / Engineering Notes](Developer-and-Engineering-Notes)** for release methodology and **[Known Limitations](Known-Limitations)** for what the tests intentionally do not claim.

## Previous Page

**[15. Troubleshooting](Troubleshooting)**

## Next Page

**[17. Known Limitations](Known-Limitations)**
