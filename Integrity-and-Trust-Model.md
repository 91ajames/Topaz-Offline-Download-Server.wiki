# Integrity & Trust Model

The system treats **network transfer, byte integrity, physical-file safety, route ownership, and TLS trust** as separate checks. Success in one layer does not imply success in another.

## Evidence levels

| Evidence | What it establishes |
| --- | --- |
| **Frozen expected size + SHA-256** | Byte identity against the recorded trusted snapshot expectation |
| **Recovered measured size + SHA-256** | Identity of recovered bytes and their recorded provenance, **not vendor authorship by itself** |
| **Supplemental ZIP structure/CRC** | Container/member consistency where an authoritative digest is not available |
| **File presence / successful HTTP transfer** | Neither completeness nor byte correctness on its own |

One preserved Video AI package has no authoritative size/hash; its historical route remains documented without manufacturing integrity evidence.

## Isolation rules

- The **14 frozen snapshots/index** are pinned; discovery updates only separately validated mutable manifests.
- Active selection determines the required file set but does **not** bypass validation of the frozen reference set.
- Approved HTTPS retrieval and redirect/alias rules do not make a newly observed URL authoritative.
- Partial files, promotion, symlinks/link-like paths, and filesystem-object replacement are subject to fail-closed safeguards.
- A local Repeater serves only an explicitly owned hostname/path; a file in `Mirror/` is not automatically public.
- TLS certificate validity and route ownership are independent decisions.

## Completion rule

The safe checkpoint is **Downloader complete → full Verifier PASS → server/application route test PASS → unresolved recovery handled → backup**. Neither a completed transfer nor a self-test run replaces that end-to-end validation.

For mechanisms see [Downloader](Downloader), [SHA-256 Verifier](SHA-256-Verifier), and [Certificates & Local HTTPS](Certificates-and-Local-HTTPS).

---

**Previous:** [11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery) · **Next:** [13. Directory Structure](Directory-Structure)
