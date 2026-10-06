# Offline Download Creator

> The generator and reconciliation layer that turns one source file into the matched offline-server package.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. What the Creator Owns

The Creator owns package generation and persistent-state reconciliation. It produces or maintains:

- frozen manifests and Manifest Index;
- install-selection state;
- dynamic discovered state and Server Assets;
- Downloader, Verifier, Repeater;
- platform launchers;
- certificate/Client-CA helpers;
- collision/probing data;
- recovery/report state.

It does not replace the Downloader's transfer job, the Verifier's independent repository scan, or the Repeater's runtime serving job.

# 3. Normal Creator Flow

```text
validate embedded/frozen data
      ↓
inspect/migrate existing project state
      ↓
resolve installation selection
      ↓
reconcile recovery/dynamic state
      ↓
write manifests/configuration
      ↓
generate runtime programs + launchers/helpers
      ↓
validate generated output
```

# 4. Frozen Inventory Generation

Build 263 embeds a validated 13-snapshot V2 bundle. The Creator writes the pinned snapshots and Manifest Index deterministically and verifies payload hashes/count relationships before treating them as build authority.

Runtime discovery never modifies these frozen files.

# 5. Installation Selection v3

The Creator stores the active profile at:

```text
TopazServer/Config/Topaz_Offline_Download_Creator_Install_Selection.json
```

Current v3 state is canonicalized and sealed with `selection_payload_sha256`. Legacy v1/v2 profiles can migrate in memory and then be rewritten in the current form.

Current v3 rules prevent choosing both members of the legacy Gigapixel, legacy Video AI, or current Video version pairs.

# 6. Selected Size Calculation

After recovery/selection resolution, the Creator calculates the deduplicated known physical size required by the active profile. If selected resources have unknown authoritative sizes, that uncertainty is displayed instead of being hidden inside a fabricated byte total.

# 7. Dynamic Recovery Coordination

The Creator reads unresolved approved Error.txt entries and applies recovery policy. It distinguishes known frozen routes, known-but-unselected files, existing discovered state, and genuinely new candidates.

A known file outside the active profile can produce `Selection needed` rather than being automatically downloaded as dynamic discovery.

# 8. Probing Collisions

Build 263 generates:

```text
TopazServer/Config/Topaz_Offline_Download_Creator_Probing_Collisions.txt
```

This is deterministic alternate-route knowledge for eligible authoritative files. Probing can find another copy after allowed primary failures, but it does not create a new expected hash or weaken frozen authority.

# 9. Mismatch Quarantine

When a recovery candidate reaches complete bytes but fails authoritative integrity, Build 263 can preserve the exact evidence as a `.FAILED-SHA-BYTE` object.

If a later approved probing alias supplies the exact expected bytes, stale quarantine created by that same managed attempt is cleaned up safely.

# 10. Resource-Failure Precedence

Recovery remembers the most important terminal failure. For example, a later disk-full condition must not be hidden behind an earlier integrity mismatch or HTTP status. This keeps the final diagnosis actionable.

# 11. Dynamic Manifest Reconciliation

Recovered model/package-like files belong in Discovered Inventory; support/static assets belong in Discovered Assets and may also require Server Assets ownership.

The Creator reconciles one-sided durable state on rerun rather than pretending the dynamic manifests are one global transaction.

# 12. Embedded and Server Assets

Known small support/test resources can be reconstructed from embedded bytes. Server Assets are separately integrity tracked and explicitly served only where route policy assigns ownership.

# 13. Generated Programs

The Creator emits stable public filenames under `TopazServer/Config/`:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

Launchers carry expected SHA-256 values for these generated programs so mixed or altered runtime files are rejected.

# 14. Certificate Package Generation

The Creator prepares the Root CA/leaf environment and platform helpers used by the Repeater workflow. Root CA rollover history is kept separately from rotating leaf history so trust cleanup remains attributable.

# 15. Deterministic Output

Given unchanged trusted inputs, regenerated authoritative/configuration output should remain stable. Determinism makes source review, hashes, backups, and regression diagnosis meaningful.

# 16. CLI

Public Creator interface:

```text
(no arguments)   normal generation/reconciliation
-h, --help       help
--self-test      consolidated regression harness
```

Obsolete profile/variant command-line options are rejected instead of silently changing behavior.

# 17. Exit Semantics

```text
0   SUCCESS
1   INCOMPLETE
2   FAILED
130 CANCELLED
```

Cancellation remains distinct from an ordinary failure so launchers and users can tell whether work failed or was intentionally interrupted.

# 18. When to Rerun the Creator

Rerun after:

- changing the installation profile;
- receiving new recovery observations;
- replacing/upgrading the Creator;
- restoring a repository backup;
- repairing dynamic state;
- regenerating missing runtime programs/helpers.

# 19. Related Pages

See **[Downloader](Downloader)** for transfer behavior, **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)** for recovery policy, and **[Testing & Self-Test](Testing-and-Self-Test)** for the regression harness.

## Previous Page

**[4. Supported Applications & Versions](Supported-Applications-and-Versions)**

## Next Page

**[6. Downloader](Downloader)**
