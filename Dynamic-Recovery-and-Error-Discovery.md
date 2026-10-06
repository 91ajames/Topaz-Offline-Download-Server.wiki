# Dynamic Recovery & Error Discovery

> How unresolved runtime requests become either rejected observations or durable validated repository state.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Why Recovery Exists

A frozen capture cannot guarantee that every resource used by every feature was observed in advance. The Repeater therefore records eligible unresolved runtime requests so the Creator can investigate them later under controlled policy.

This extends known state without turning the server into an unrestricted proxy.

# 3. Error.txt as the Operational Bridge

```text
TopazServer/Topaz_Offline_Download_Creator_Error.txt
```

The report can contain unresolved request URLs and grouped Verifier failures. It preserves diagnostics and fixed/rejected statuses across runs.

The parser is bounded by report-size, URL-length, and entry-count limits.

# 4. Observation Is Not Authorization

A known Topaz hostname is not blanket permission to retrieve arbitrary paths. Recovery validates scheme, host, port, path shape, route ownership, resource class, and current project policy.

API/telemetry/unrelated traffic can be recognized yet remain ineligible for automatic recovery.

# 5. Known Route Classification

For known frozen paths, recovery distinguishes:

- **owned** — exact approved route;
- **denied** — known path through wrong host/scheme/case;
- **unknown** — no known frozen route identity.

Wrong-owner known routes are rejected rather than being promoted into dynamic aliases.

# 6. `Selection needed`

Build 263 recognizes a known authoritative file that belongs to a valid but currently unselected application group. Instead of treating it as unknown discovery or silently downloading it, the report can indicate that the owning selection must be enabled first.

# 7. Hosts-File Feedback Guard

Before network recovery, the Creator checks whether the target hostname is redirected locally. If so, recovery is blocked to avoid retrieving the Repeater's own replayed bytes as if they came from upstream.

Restore upstream resolution first.

# 8. HTTP Observation, HTTPS Acquisition

For approved first-time HTTP observations, the project can preserve the HTTP application identity while constructing the equivalent approved HTTPS source for acquisition.

If that HTTPS relationship cannot be established, the request stays unresolved. There is no plaintext fallback bootstrap for new trusted hashless bytes.

# 9. Redirect Policy

Redirects are treated as changes in source identity. Approved Topaz-controlled redirects, including captured authenticated R2 capability patterns where explicitly modeled, can be accepted; unrelated off-policy destinations are rejected.

# 10. Probing Aliases

Build 263 adds deterministic probing aliases for known authoritative files. After eligible primary failures such as 403/404, approved alternate hosts/paths can be tried.

The alternate route does not change the expected authoritative size/SHA-256. Exact bytes remain the acceptance condition.

# 11. Mismatch Quarantine

A complete authoritative candidate with the wrong digest can be preserved as:

```text
<destination>.FAILED-SHA-BYTE
```

This keeps concrete evidence for diagnosis. Managed cleanup removes only the quarantine object whose identity belongs to the successful recovery sequence.

# 12. Resource-Failure Precedence

Recovery can encounter several failures in one probing sequence. Build 263 preserves terminal resource conditions such as disk-full instead of reporting an earlier, less actionable HTTP or integrity result as the final cause.

# 13. Safe Destination Mapping

Recovery decodes and normalizes URL paths conservatively, rejecting malformed percent escapes, encoded slash/backslash, dot/dotdot, colon components, traversal, unsafe Mirror link components, and non-canonical known paths.

# 14. Existing Trusted Destination Aliases

When a new URL appears to refer to an already trusted recovered destination, the project does not simply add the alias.

It downloads an isolated candidate and requires exact byte identity with the existing destination before expanding provenance.

# 15. SHA-Pinned Partial Resume

For known authoritative files, resume can use the expected final digest as the final-object identity check, together with safe filesystem state and transfer bounds.

A full-size partial is still verified before promotion.

# 16. First-Time Hashless Resume

A first-time hashless partial can survive across runs only when a policy-validated authenticated HTTPS checkpoint binds its source URL, partial size/SHA, total size, and remote continuation identity where available.

Legacy/unbound hashless partials restart from zero.

# 17. Report-Driven No-Hash ZIP Recovery

If Error.txt identifies a no-hash ZIP that needs content validation, Build 263 can validate the existing archive under bounded ZIP rules. If invalid and downloading is available, one managed replacement attempt can be made and must validate before report closure.

# 18. Classification and Persistent Commit

Recovered model/package-like files go to Discovered Inventory; support/static files go to Discovered Assets and may require Server Assets reconciliation.

The durable order is conceptually:

```text
physical recovery
→ discovered/provenance commit
→ Server Assets reconciliation if required
→ Error.txt REPORTED-FIXED
```

# 19. Found Is Not Fixed

```text
Found ≠ Fixed
```

A valid file or source can exist while related manifests/ownership/report state remain incomplete. The report closes only after the required durable state is coherent.

# 20. Interrupted and One-Sided State

Dynamic recovery spans several files, not one global transaction. If one write succeeds and a later write fails, the valid durable side remains. The next Creator run authenticates surviving state and reconciles the missing side without unnecessary redownload.

Ctrl+C is deferred only during the narrow final durable commit when needed to avoid an avoidable half-commit, then re-raised as cancellation.

# 21. Recovery Completion Test

After recovery:

```text
run full Verifier
→ restart Repeater
→ retest application feature
```

Do not manually clear Error.txt or invent dynamic records to force a clean result.

# 22. Related Pages

See **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)** for persistent state, **[Downloader](Downloader)** for transfer mechanics, and **[Troubleshooting](Troubleshooting)** for unresolved failures.

## Previous Page

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**

## Next Page

**[12. Integrity & Trust Model](Integrity-and-Trust-Model)**
