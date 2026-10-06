# Known Limitations

> Boundaries of what Build 263 preserves, verifies, serves, and can reasonably claim.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Not a General-Purpose Proxy

The Repeater serves explicit known/dynamic approved routes. It is intentionally not a transparent proxy for arbitrary Internet traffic or every URL under a Topaz hostname.

# 3. Not a Complete Topaz Service Emulator

The project focuses on resource delivery represented by the preserved repository. Account systems, licensing, activation, commerce, cloud processing, updates, and unrelated APIs remain separate.

# 4. Licensing and Activation

Offline model/resource serving does not bypass or replace product licensing/activation requirements. The applications themselves remain responsible for those behaviors.

# 5. Coverage Is Captured, Not Infinite

The frozen inventory reflects known captured application generations and supporting resources. A future version can introduce new hosts, paths, formats, packages, or service assumptions that are not automatically covered.

# 6. Runtime Verification Is Version-Specific

A represented manifest proves that project inventory exists for that generation, not that every feature of every build/hardware combination has completed a current end-to-end application test.

# 7. Dynamic Recovery Depends on Availability

Recovery can only succeed when an approved usable source still exists. If every permitted source is gone, the project can preserve the unresolved request and diagnostics but cannot manufacture the missing bytes.

# 8. Probing Is Bounded

Build 263 probing aliases are predetermined relationships for known authoritative resources. They do not search the entire Internet and do not authorize arbitrary alternate content.

# 9. Selection Does Not Shrink Reference Authority

Selecting fewer application groups reduces active physical requirements, but the Creator/Verifier still authenticate the complete frozen Build 263 metadata. Selection is not a lightweight mode that ignores the rest of the reference set.

# 10. Large Storage Requirements Remain

The preserved static inventory is hundreds of GiB. Selected installations can be much smaller, but Video/Video AI packages can still require substantial disk space plus staging headroom for repair/replacement.

# 11. Bandwidth and Time

Initial acquisition, large-file repair, and full SHA-256 scans can be lengthy. Resume helps, but integrity verification still requires reading the final bytes.

# 12. Local HTTP Does Not Mean Insecure Upstream Recovery

Ordinary known routes can be locally dual-protocol for application compatibility. This does not imply arbitrary upstream HTTP acquisition is allowed; first-time recovery remains policy-controlled and HTTPS-oriented.

# 13. Certificate Trust Must Be Installed per Client

A remote LAN client does not inherit the server machine's trust store. It must trust the current public Root CA itself, and Root CA rollover can require reinstalling trust.

# 14. Privileged System Changes Remain Necessary

Hosts-file and trust-store integration can require administrator/root authorization. The project minimizes elevated scope but cannot make those operating-system protections disappear.

# 15. Platform Support Is Explicit

Windows, macOS, and common Linux trust-store families are handled intentionally. Unusual distributions, shells, filesystems, enterprise trust policies, or locked-down endpoints can require manual investigation rather than guessed behavior.

# 16. Filesystem Guarantees Are Not Universal

The project hardens managed paths against link/substitution hazards using the primitives available on the platform. It does not claim formal security against every exotic filesystem, network share, kernel race, or hostile administrator.

# 17. Self-Test Is Not Formal Proof

A passing regression harness demonstrates expected tested behavior on that environment. It is not a mathematical proof that no defect exists.

# 18. Backups Are Still Required

Integrity controls detect many problems but do not replace backups. Hardware failure, accidental deletion, filesystem corruption, or loss of rare upstream resources can still destroy an otherwise valid repository.

# 19. Manual Review Can Still Be Necessary

Unknown observations, new resource classes, unusual redirects, or future application changes may require human analysis before the project should expand its trust model.

# 20. Related Pages

See **[Supported Applications & Versions](Supported-Applications-and-Versions)** for represented generations, **[Testing & Self-Test](Testing-and-Self-Test)** for validation scope, and **[Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)** for the project's intended boundary.

## Previous Page

**[16. Testing & Self-Test](Testing-and-Self-Test)**

## Next Page

**[18. Changelog / Release History](Changelog-and-Release-History)**
