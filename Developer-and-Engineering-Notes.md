# Developer / Engineering Notes

> The engineering invariants and review practices that matter when changing Build 263 or a future successor.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Engineering Rule

Late in a release cycle, change stable code only when a **concrete functional, integrity, security, availability, or portability defect** has been established.

Preferred sequence:

```text
concrete finding
→ source proof / safe reproducer
→ smallest correct fix
→ targeted regression + valid control
→ neighboring tests
→ full self-test
→ generated-artifact comparison
```

# 3. Generated Code Is First-Class Code

The Creator contains both live Creator logic and source templates for generated Downloader/Verifier/Repeater programs. Review must distinguish those layers before declaring a duplicate or unused definition.

A Creator that compiles does not prove the generated Python is valid.

# 4. Matched Release Invariant

The Creator, generated programs, launchers, manifests, selection state, and helpers form one release set. Launchers hash-check the generated runtime programs; mixing builds is intentionally rejected.

# 5. Core Trust Invariants

```text
file exists ≠ valid file
same size ≠ same bytes
same filename ≠ same asset
found ≠ fixed
parseable JSON ≠ trusted manifest
physical file ≠ authorized route
```

These distinctions should survive every refactor.

# 6. Manifest TOCTOU

The important invariant is:

```text
bytes authenticated = bytes parsed/used
```

A manifest path must not be authenticated as object A and then reopened/parsing object B under A's trust. Regression tests deliberately exercise replacement between authentication and use.

# 7. Frozen vs. Mutable Authority

The Manifest Index pins 13 frozen snapshots. Runtime recovery uses separate mutable discovered/Server Asset state with canonical payload checksums and cross-relations.

Do not “fix” recovery by rewriting frozen authority.

# 8. Selection Architecture

Selection-v3 is SHA-256 sealed and stored in Config. The complete frozen build is authenticated before active selected physical requirements are resolved.

New application choices must define mandatory/optional status, dependencies, migration defaults, repair-state implications, and mutual-exclusion rules.

# 9. Recovery Is a State Machine

Recovery spans observation, authorization, source selection, transfer, integrity, classification, provenance, persistent manifest writes, and report closure.

Most serious recovery defects are incorrect transitions between those states rather than simple “download failed” errors.

# 10. Idempotent Recovery

Dynamic state is multi-file, not one global transaction. If one durable write succeeds and a later one fails, rerun logic should authenticate surviving valid state, reconcile the missing side, avoid duplicate records, and close Error.txt only when complete.

# 11. Provenance and Aliases

A new URL is not automatically provenance for an existing trusted file. Download an isolated candidate and compare exact bytes before expanding the alias relationship.

Observed application URL and accepted retrieval URL can legitimately differ; both relationships should remain truthful.

# 12. HTTP Compatibility vs. Acquisition Trust

Local model routes can be dual HTTP/HTTPS while first-time recovery stays HTTPS-controlled. Do not collapse “the application requested HTTP” into “plaintext upstream bytes are acceptable.”

Redirects and probing aliases are source-identity events that require explicit policy.

# 13. Probing Authority

Build 263 probing collisions describe **where else to look for the already-known authoritative object**. They never define a new expected digest.

A probing implementation that accepts alternate bytes because the alternate endpoint returned `200` would violate the design.

# 14. Partial Provenance

Resume is not merely a performance feature. Existing bytes must belong to the current expected object/source relationship.

SHA-pinned and hashless first-time partials use different proof; unbound hashless state restarts instead of being silently mixed with a new transfer.

# 15. Filesystem Object Identity

Trust-sensitive mutation reasons about the object, not only the pathname. Use safe parent handling, no-follow/regular-file checks, descriptor identities, link counts where meaningful, managed staging, pre/post promotion checks, and identity-aware cleanup.

Atomic replace protects a single replacement event; it is not a global transaction.

# 16. Failure Evidence

`.FAILED-SHA-BYTE`, grouped Error.txt sections, repair schema 3, and resource-failure precedence exist to keep the diagnosis truthful.

Do not simplify them into one generic failure if doing so hides whether the problem was bytes, selection, disk resources, route ownership, or report reconciliation.

# 17. Route and SNI Invariants

Every route family should explicitly define host, path, local protocol policy, and backing owner. Unlisted physical files remain denied.

SNI authority is connection-local; one socket must never grant hostname authority to another.

# 18. Certificate Invariants

Preserve the two-tier Root CA/leaf roles, short lifetimes, serverAuth/SAN validation, private-key protections, authenticated Root CA rollover history, least privilege, and exact cleanup identity.

Do not install the rotating leaf as a trusted root.

# 19. Static Analysis and Refactoring

Lint/static analysis is evidence, not a release goal. Classify each finding as real defect, platform-analysis false positive, intentional complexity, stale suppression, or cleanup opportunity.

A refactor near freeze should have a concrete correctness/maintenance benefit and must be validated against generated artifacts.

# 20. Regression Standard

Each concrete defect should leave behind a permanent regression or reproducible targeted control that captures the exact bad transition. Negative tests need a valid control whenever practical.

Behavior-based test names are more durable than internal sequence numbers.

# 21. Freeze Discipline

When targeted controls pass, generated outputs match expectations, full self-test passes, platform-sensitive behavior is acceptable, and no concrete release blocker remains, **freeze the candidate**.

Speculative late-stage churn can reduce confidence more than it improves quality.

# 22. Related Pages

See **[Testing & Self-Test](Testing-and-Self-Test)** for the regression surface, **[Integrity & Trust Model](Integrity-and-Trust-Model)** for trust boundaries, and **[Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)** for why the architecture evolved this way.

## Previous Page

**[18. Changelog / Release History](Changelog-and-Release-History)**

## Next Page

**[20. Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)**
