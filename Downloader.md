# Downloader

> Builds and repairs the selected physical repository without treating network success as integrity success.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

Generated location:

```text
TopazServer/Config/Topaz_Offline_Download_Creator_Downloader.py
```

# 2. Core Responsibility

The Downloader authenticates the complete build metadata, resolves the active selection, checks existing physical files, acquires missing/invalid requirements, and leaves final independent confirmation to the Verifier.

It does not decide arbitrary new route authority or rewrite the frozen Manifest Index.

# 3. Inventory and Selection Inputs

The full frozen build is authenticated before selected physical requirements are resolved. Build 263 consumes the SHA-256-sealed selection-v3 profile under `Config/`, with Raw Models and dynamic state mandatory.

If no profile exists, the generated tool retains a backward-compatible full-install fallback rather than assuming nothing is required.

# 4. Network Preflight

Acquisition is blocked when target Topaz hostnames are still redirected to the local server in the system hosts file. This prevents the Downloader from mistaking the Repeater's local bytes for an upstream response.

Restore normal upstream resolution before downloading or repair.

# 5. Transfer Tool Isolation

Where external transfer tools are used, integrity-sensitive execution is isolated from user configuration:

```text
curl -q
wget --no-config --no-netrc
```

Local proxy/credential/config files should not silently change trusted acquisition semantics.

# 6. Bounded Acquisition

Writes are bounded while data is arriving, not only after transfer completion. Known-size files use size-aware limits; unknown-size acquisition has a hard ceiling of **8,000,000,000 bytes**.

This protects disk/resource use against unexpectedly large responses.

# 7. Managed Staging

Fresh downloads are written to managed staging/partial objects rather than directly overwriting the trusted destination. The program checks regular-file/link conditions and holds the file object it intends to write.

External transfer output is pumped into that managed object instead of letting the tool reopen an arbitrary path independently.

# 8. Resume Policy

A partial's existence is not enough to resume it.

- authoritative SHA-pinned files can resume under the expected final identity;
- first-time hashless recovery can resume across runs only when an authenticated checkpoint binds the retained bytes to the accepted HTTPS object;
- legacy/unbound hashless partials are restarted;
- stalled or rejected resume can fall back to a clean download.

# 9. Full-Size Partials

A `.part` file that already has the expected size is still validated before promotion. Size alone never converts a partial into trusted final content.

# 10. SHA-256 and Content Validation

For authoritative records, final SHA-256 must match the expected digest. For no-hash ZIP content, structural/CRC checks can provide supplemental validation under bounded archive limits.

Build 263 can run no-hash ZIP validation **only when the corresponding unresolved Error.txt entry actually calls for it**, avoiding repeated unnecessary scans.

# 11. Report-Driven No-Hash ZIP Replacement

If a reported no-hash ZIP is structurally invalid, the Downloader can make one normal managed replacement attempt when downloads are available. The replacement must pass ZIP validation before promotion and before the report entry becomes fixed.

# 12. Mismatch Quarantine

When a complete authoritative acquisition has the wrong SHA-256, the failure can be preserved as:

```text
<destination>.FAILED-SHA-BYTE
```

This keeps concrete evidence instead of discarding the unexpected bytes or overwriting the trusted destination.

# 13. Probing Aliases

For eligible known authoritative files, Build 263 can try approved alternate endpoints described by the probing-collision data after permitted primary-source failures such as 403/404.

An alternate succeeds only if the resulting bytes satisfy the original frozen integrity. Probing is retrieval flexibility, not new authority.

# 14. Resource-Failure Precedence

When several attempts fail differently, terminal resource conditions such as disk-full are preserved as the decisive failure instead of being masked by an earlier HTTP or mismatch result.

# 15. Safe Promotion

Promotion follows the pattern:

```text
acquire managed candidate
→ validate candidate
→ verify object identity
→ replace destination
→ validate installed destination
```

Atomic replacement protects the replacement operation; it does not eliminate the need for pre/post identity checks.

# 16. Repair Mode

The Verifier can produce the schema-3 SHA repair file. Repair mode consumes only authenticated, applicable repair state and does not reinterpret unrelated Server Asset or supplemental failures as primary frozen-inventory repair requests.

# 17. Error.txt Interaction

Downloader-related unresolved requests can be reported without duplicating already fixed entries. Build 263 also supports grouped/de-duplicated Verifier failure sections and `Selection needed` states for known files excluded by the active profile.

# 18. CLI

```text
python Topaz_Offline_Download_Creator_Downloader.py [--launcher-mode] [--repair-only] | --repair-network-check | --validate-only
```

Normal users typically invoke it through the generated launcher. `--validate-only` checks configuration/manifest state without downloading.

# 19. Exit Semantics

```text
0   SUCCESS
1   INCOMPLETE
2   FAILED
130 CANCELLED
```

A cancelled run is not silently converted into a retry/success state.

# 20. Related Pages

See **[SHA-256 Verifier](SHA-256-Verifier)** for independent confirmation, **[Integrity & Trust Model](Integrity-and-Trust-Model)** for the filesystem/integrity rationale, and **[Troubleshooting](Troubleshooting)** for failure diagnosis.

## Previous Page

**[5. Offline Download Creator](Offline-Download-Creator)**

## Next Page

**[7. SHA-256 Verifier](SHA-256-Verifier)**
