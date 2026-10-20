# Developer & Engineering Notes

The principal engineering rule is **no shortcut may silently turn uncertain bytes, files, URLs, or runtime state into trusted authority**. The public Wiki describes behavioral contracts; the exact implementation is in the matching source and manifests.

## Build and state invariants

- Creator-generated Downloader, Verifier, Repeater, launchers, and pinned snapshots form one **matched release**.
- Frozen V2 snapshots/index do not change during dynamic recovery. Selection-v4 chooses the active physical set; optional RAW Algorithm Models remain off unless selected.
- Dynamic Inventory, Assets, and Server Assets must reconcile before an unresolved report becomes fixed.
- One physical destination cannot silently acquire conflicting expected integrity from multiple logical routes.

## Acquisition and storage boundaries

- Local HTTP serving and approved HTTPS upstream acquisition are deliberately different policies.
- Approved probing alternatives cannot change the original frozen size/hash expectation.
- Authenticated partial continuation and bounded file writes prevent unrelated data from being resumed as a trusted download.
- Descriptor/file-object identity, rejection of link-like paths, safe promotion, and careful cleanup limit path-substitution races.
- Terminal failures such as disk exhaustion must not be masked by earlier less severe candidate failures.

## Request and TLS boundaries

Exact route owner, protocol policy, canonical path, and connection-local SNI/Host context determine what may be served. Root CA trust, leaf validity, and file-route authorization are separate decisions.

## Review and release discipline

Changes that look like refactoring can alter generated source, scripts, and their hashes. Require regression evidence covering relevant paths, negative cases, repeatability, and supported platform differences before promoting a new matched build. A successful self-test is necessary evidence, not a universal compatibility guarantee.

See [Architecture](Architecture-and-How-It-Works), [Integrity Model](Integrity-and-Trust-Model), [Testing](Testing-and-Self-Test), and [Changelog](Changelog-and-Release-History).

---

**Previous:** [18. Changelog / Release History](Changelog-and-Release-History) · **Next:** [20. Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)
