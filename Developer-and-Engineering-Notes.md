# Developer / Engineering Notes

> This page documents the engineering methodology, internal release-candidate history, design invariants, defect classes, and review practices behind the **Topaz Offline Download Server**.

This is the most development-focused page in the wiki. It intentionally goes deeper than the normal user documentation and includes internal test-series context that is not needed for ordinary installation or operation.

---

# 1. Current Engineering Baseline

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The stable public release identifier is:

```text
Topaz Offline Download Creator 7.0.3 (262)
```

Internal development labels such as:

```text
test20
test21
...
test28
```

are engineering checkpoints, not public version numbers.

---

# 2. Engineering Goal

The project is not merely a downloader.

It is a coordinated system that must preserve:

```text
asset identity
+
file integrity
+
manifest consistency
+
provenance
+
route ownership
+
local HTTPS behavior
+
cross-platform portability
```

The engineering standard is therefore higher than:

```text
"the file downloaded"
```

or:

```text
"the application appears to work"
```

A change is evaluated against the complete trust model.

---

# 3. Release Engineering Principle

The project uses a conservative release-candidate rule:

> **Do not change working release-candidate code unless a concrete functional, security, integrity, availability, or portability defect has been established.**

This rule exists to prevent late-stage churn.

A proposed change should answer:

```text
What actual defect exists?
How can it be reproduced or established from source?
What is the smallest correct fix?
What neighboring behavior must remain unchanged?
```

Style-only refactors, speculative hardening, and unnecessary cleanup are not treated as release blockers.

---

# 4. Narrow-Fix Policy

The preferred sequence is:

```text
concrete finding
      ↓
reproduce / establish
      ↓
narrow source change
      ↓
targeted regression test
      ↓
neighboring control tests
      ↓
full self-test
      ↓
artifact comparison
```

This is intentionally different from broad refactoring during a release candidate.

---

# 5. Build 261 to Build 262

Build 261 established the mature cross-platform architecture.

Build 262 primarily hardened that architecture against:

- manifest TOCTOU;
- inconsistent recovery commits;
- false `Fixed` state;
- unsafe partial-file provenance;
- HTTP→HTTPS recovery ambiguity;
- stale or redundant generated definitions;
- source cleanup issues that could obscure the active implementation.

Conceptually:

```text
Build 261:
feature-complete mature baseline

Build 262:
state-integrity and recovery-hardening release
```

---

# 6. Matched Generated Release Set

The Creator generates a coordinated release set:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
platform launchers
certificate helpers
manifests
embedded support resources
```

These files should be reviewed together.

A source change in the Creator can affect any of them.

---

# 7. Generated Code Is First-Class Code

The engineering review does not stop at:

```text
Creator source compiles
```

The project also inspects:

```text
generated Downloader
generated Verifier
generated Repeater
generated launchers
generated manifests
generated support files
```

This is critical because a valid Creator can still emit defective generated code.

---

# 8. Artifact Comparison

For narrow changes, generated artifacts are compared between candidate revisions.

This answers:

```text
Did this source change alter runtime behavior?
```

Examples:

- dead Creator code removed;
- comment wording changed;
- duplicate inactive generated definition removed;
- help text reordered.

If the change is supposed to be nonfunctional, unchanged active artifacts provide strong evidence.

---

# 9. Source-Level vs. Generated-Level Definitions

The Creator can contain:

```text
Creator-runtime functions
```

and functions embedded inside:

```text
generated source strings
```

A search showing two similarly named functions does not automatically prove a duplicate runtime definition.

Engineering review must distinguish:

```text
function executed by Creator
```

from:

```text
function text emitted into generated Verifier/Repeater
```

Several apparent duplicate-definition findings were closed after this distinction was examined.

---

# 10. False-Positive Review Discipline

Not every suspicious pattern is a defect.

Examples of findings that require context:

- POSIX `os` attributes flagged under Windows static analysis;
- duplicate function names across Creator runtime and generated source templates;
- deliberate alias records;
- route twins with identical bytes;
- refactor complexity warnings.

A review should prove the failure mode before changing working code.

---

# 11. Trust-Model Invariants

Several invariants guide engineering decisions.

## File invariant

```text
exists
≠
valid
```

## Size invariant

```text
same size
≠
same bytes
```

## Hash invariant

```text
authoritative SHA-256 match
=
expected byte identity relative to the trusted digest
```

This establishes byte identity to the expected reference. SHA-256 alone is not a digital signature and does not independently establish authorship or publisher identity.

## Recovery invariant

```text
file recovered
≠
recovery complete
```

## Manifest invariant

```text
parseable JSON
≠
trusted manifest
```

## Report invariant

```text
Found
≠
Fixed
```

## Route invariant

```text
same path
≠
same route
```

---

# 12. Downloader / Verifier Separation

The project deliberately separates:

```text
Downloader:
acquire / repair

Verifier:
independently validate
```

This provides operational independence between mutation and confirmation.

It is not a fully independent software supply chain because both are generated from the same Creator, but it reduces the risk of one transfer path being the sole authority on success.

---

# 13. Manifest Trust Chain

The conceptual trust chain is:

```text
Manifest Index
      ↓
expected manifest identity/integrity
      ↓
authenticated manifest bytes
      ↓
parsed trusted records
      ↓
expected physical asset metadata
      ↓
size / SHA-256 verification
```

This chain became increasingly explicit during Build 262 development.

---

# 14. Manifest TOCTOU Defect Class

The key TOCTOU question is:

> Can the program authenticate one manifest byte sequence and then parse a different one?

Unsafe conceptual sequence:

```text
sha256_file(manifest A)
      ↓
file replaced with manifest B
      ↓
load / parse B
      ↓
B accepted under A's authentication
```

This breaks the trust boundary.

---

# 15. Authenticated-Byte Loading

The corrected property is:

```text
bytes authenticated
      =
bytes parsed
```

This can be implemented by loading trusted bytes into memory and parsing that authenticated byte sequence rather than reopening a mutable path after verification.

The exact implementation can evolve, but the invariant must remain.

---

# 16. Why Manifest TOCTOU Matters

The race is relevant even without a malicious attacker.

Possible causes include:

- Creator regeneration;
- cloud sync;
- another process writing the manifest;
- manual editing;
- filesystem replacement.

This is both a security and state-consistency problem.

---

# 17. TOCTOU Regression Testing

A strong targeted test uses:

```text
Manifest A:
trusted expected bytes

Manifest B:
different but internally valid bytes
```

Test sequence:

```text
authenticate A
      ↓
replace path with B immediately after hash step
      ↓
observe what load_manifest_index() parses
```

Correct behavior must not accept B under A's authentication.

---

# 18. Recovery Architecture

Dynamic recovery spans several pieces of state:

```text
physical recovered file
Discovered Assets
Server Assets
Manifest Index
Error.txt status
reports
```

These are logically one operation even though they may require multiple writes.

This is why recovery must be designed for interruption and rerun.

---

# 19. Partial Recovery Commit Defect

A concrete defect class was established where:

```text
record_recovered_discovery_sources()
```

could commit one manifest before another.

Conceptually:

```text
Discovered Assets write
      ↓
SUCCESS

Server Assets write
      ↓
FAILURE
```

The physical file and one manifest could survive.

That is an incomplete transaction.

---

# 20. False-Fixed Retry Hazard

On retry, existing trusted-looking discovery state could cause an early success path.

Unsafe sequence:

```text
existing Discovered record trusted
      ↓
file bytes/source appear correct
      ↓
early success
      ↓
Error.txt marked fixed
      ↓
Server Assets still missing
```

This creates a repository that is physically recovered but logically inconsistent.

---

# 21. Recovery Completion Rule

The corrected engineering rule is:

```text
physical file valid
+
Discovered Assets valid
+
Server Assets valid
+
required ownership/reconciliation valid
=
recovery complete
```

Only then should:

```text
Error.txt
```

be marked fixed.

---

# 22. Idempotent Recovery

Recovery must be safe to rerun after interruption.

A good retry path should:

```text
inspect surviving state
      ↓
validate what is still trustworthy
      ↓
repair missing related state
      ↓
avoid duplicate records
      ↓
preserve provenance
      ↓
complete reconciliation
```

Rerun safety is a central Build 262 design property.

---

# 23. Provenance Is Part of State

A recovered asset is not only:

```text
filename + hash
```

Useful provenance can include:

- original observed URL;
- actual retrieval URL;
- HTTP/HTTPS relationship;
- redirect chain;
- measured size;
- measured SHA-256;
- application-facing alias.

This matters because the application-facing request and the trusted retrieval source can differ.

---

# 24. HTTP-to-HTTPS Twin Model

Sharpen and related legacy behavior helped establish this pattern:

```text
application requests HTTP
      ↓
project identifies exact HTTPS twin
      ↓
recovery uses HTTPS
      ↓
local server preserves original HTTP alias
```

This separates:

```text
compatibility
```

from:

```text
retrieval trust
```

---

# 25. Partial-File Provenance Defect

A concrete post-261 defect involved resuming nonempty partial files across different source histories.

Unsafe example:

```text
partial created by test4 HTTP path
      ↓
later test6 HTTPS twin selected
      ↓
curl -C - resumes same partial
      ↓
final object contains mixed source history
```

Even if the final SHA-256 eventually matches, provenance must not falsely state that the entire object came from the later HTTPS source.

---

# 26. Partial Source-Boundary Rule

If source/provenance changes incompatibly:

```text
do not blindly resume
```

Instead:

```text
restart
```

or:

```text
replace the partial
```

The final file should have a truthful acquisition history.

---

# 27. Redirect Failure Can Leave Bytes

A request rejected by policy can still write bytes before the rejection is recognized.

Therefore:

```text
redirect rejected
      ≠
partial empty
```

Later retries must treat retained bytes carefully.

---

# 28. Partial Integrity Protections

Later Build 262 development added or validated protections around partial files such as:

- path/descriptor identity;
- link-count checks;
- device/inode consistency;
- link-like-path rejection;
- promotion integrity;
- sealed-root assumptions;
- strong-ETag-aware resume behavior.

These protections were reviewed as concrete integrity controls rather than generic filesystem hardening.

---

# 29. Hard-Link / Path-Substitution Review

A suspected hard-link/path-substitution issue was examined in the Build 262 development series.

Review found current protections included checks such as:

```text
st_nlink == 1
st_dev / st_ino consistency
descriptor/path identity validation
promotion integrity checks
```

The concern was not accepted as a new release-blocking defect once the implemented protections and regression coverage were considered.

---

# 30. Strong ETag Resume Work

Earlier Build 262 test development included strong-ETag-aware resume handling.

The purpose was to make resumable transfers safer by binding resumed content to a stable remote object identity where possible.

Resume behavior must not rely only on local partial size.

---

# 31. Error.txt Safety

`Topaz_Offline_Download_Creator_Error.txt` is treated as untrusted runtime input until validated.

Development work added protections around:

- malformed entries;
- size/resource limits;
- source validation;
- recovery routing;
- unsafe input handling.

The file is a recovery queue, not a trust authority.

---

# 32. Fail-Closed Recovery

Where recovery metadata is unsafe or inconsistent, the preferred behavior is:

```text
do not guess
do not silently continue
do not mark fixed
```

Instead:

```text
fail visibly
```

This is preferable to corrupting trusted state.

---

# 33. `--repair-only` Engineering Path

Build 261/262 development introduced a true repair-only traversal for the Downloader.

The intent was to let repair processing operate without pretending that the entire ordinary acquisition workflow was required.

This path still preserves the same integrity rules.

---

# 34. Offline Retry Suppression

Repair logic was refined so obviously offline conditions did not produce pointless repeated network attempts.

This is an availability/usability improvement, not a relaxation of trust.

---

# 35. ZIP Resource Limits

Build 262 development added limits for ZIP-processing paths.

The purpose was to avoid unbounded archive work or resource abuse while still validating hashless ZIPs where structural validation is needed.

---

# 36. ZIP Validation Hierarchy

Engineering policy:

```text
authoritative SHA-256 exists
      ↓
hash is primary byte-identity authority
```

If not:

```text
ZIP structure / CRC / expected members
      ↓
supplemental validation
```

This avoids expensive redundant scans of very large authoritative archives.

---

# 37. Deny-by-Default Serving

Late Build 262 testing strengthened deny-by-default behavior.

The Repeater should serve:

```text
known authorized routes
```

not:

```text
any local backing file that happens to exist
```

This separates repository storage from externally reachable route ownership.

---

# 38. Backing File Is Not Automatically a Route

A physical file can exist under the repository and still be intentionally unreachable through a request path that is not authorized.

This is a core server-side trust principle.

---

# 39. Sharpen Preservation Testing

Late release testing specifically checked legacy Sharpen behavior to ensure deny-by-default changes did not break authorized Sharpen routes.

This is important because hardening should not silently remove established compatibility.

---

# 40. Route Ownership

Route identity includes more than path text.

Conceptually:

```text
protocol
+
hostname
+
path
```

can define ownership.

Therefore:

```text
HTTPS host A /x
```

is not automatically equivalent to:

```text
HTTP host A /x
```

or:

```text
HTTPS host B /x
```

---

# 41. HTTPS-Only Regression Test

The project keeps a targeted HTTPS-only test to prove that:

```text
HTTPS-owned route
```

does not leak through:

```text
HTTP handler
```

This regression became especially important after earlier HTTP/HTTPS collision fixes.

---

# 42. SNI Engineering

The Repeater handles multiple local Topaz hostnames on one HTTPS server.

SNI must remain associated with the correct connection.

Model:

```text
SSLSocket A ↔ Host A
SSLSocket B ↔ Host B
```

Global or stale hostname state is unacceptable.

---

# 43. SNI Cleanup

Connection-local SNI state must be released after socket close.

Otherwise a long-running server could associate a new connection with stale hostname state.

---

# 44. Certificate Engineering

Certificate work evolved around several requirements:

```text
short-lived certificate
server-auth EKU
creation at server startup
CURRENT-state detection
user consent before elevation
platform-specific trust installation
```

The certificate system is a platform integration layer, not a static file copied forever.

---

# 45. 30-Minute Certificate Policy

The current Build 262 policy uses a short-lived certificate lifetime of:

```text
30 minutes
```

This ensures current Repeater startup remains responsible for current TLS state.

---

# 46. EKU Fix

The generated certificate includes:

```text
TLS Web Server Authentication
```

Extended Key Usage.

Without it, a certificate can be locally trusted yet still be unsuitable for HTTPS server authentication.

---

# 47. Linux Privilege Model

Engineering goal:

```text
normal user
      ↓
ask whether certificate install is desired
      ↓
sudo only after Yes
      ↓
perform system trust work
      ↓
drop/return to normal runtime privileges
```

This avoids unnecessary privileged operation.

---

# 48. Windows UAC Behavior

Windows helpers should distinguish:

```text
user canceled UAC
```

from:

```text
certificate installation succeeded
```

Cancellation should produce clean failure handling rather than confusing raw PowerShell output.

---

# 49. Generated Launcher `ERRORLEVEL`

An early Build 262 release-candidate issue involved stale Windows batch `ERRORLEVEL` state before interactive `SET /P` prompts.

That could make a valid user response inherit failure status from an earlier command.

The launcher was corrected to reset/handle state before all relevant prompts.

This is a good example of a small portability defect justifying a narrow fix.

---

# 50. Platform-Specific Review

Cross-platform support is not inferred from common Python code alone.

Review separately covers:

- Windows batch behavior;
- Linux shell behavior;
- macOS `.command` behavior;
- trust stores;
- privilege elevation;
- path handling;
- Python command differences.

---

# 51. Static Analysis Strategy

Pylint is used as a review aid.

Important rule:

```text
lint result
≠
functional proof
```

Warnings are classified into:

- real defect;
- platform-analysis false positive;
- accepted complexity;
- stale suppression;
- cleanup opportunity.

---

# 52. Pylint Platform Noise

Windows analysis can report POSIX-only members as `E1101` even when the code is deliberately guarded for non-Windows execution.

Such findings must be interpreted in context rather than mechanically “fixed.”

---

# 53. Accepted Complexity Findings

Some remaining refactor warnings were accepted where the complexity reflected explicit security/integrity control flow.

Reducing branches solely to improve a score can make trust logic harder to audit.

---

# 54. Suppression Hygiene

Suppressions are reviewed for:

```text
active
```

versus:

```text
useless/stale
```

A stale suppression is removed when no longer needed.

The goal is not a perfect number; it is transparent review.

---

# 55. v7.0.2 Test 24–34 Development Context

An earlier Build 262 development sequence included:

- alias-count correction;
- strong-ETag resume work;
- Error.txt resource limits;
- ZIP resource limits.

This series helped establish the hardened transfer/recovery framework used by later tests.

---

# 56. v7.0.2 Test 24

An earlier release-candidate checkpoint corrected alias counting and established a stable inventory baseline for that phase.

This confirmed that:

```text
logical routes
```

and:

```text
unique physical files
```

must be counted separately.

---

# 57. v7.0.2 Test 32

This checkpoint strengthened resume behavior using strong ETag semantics.

The broader engineering goal was safer continuation of large partial transfers.

---

# 58. v7.0.2 Test 33

This checkpoint added or refined limits around `Error.txt` processing.

The objective was fail-closed handling of potentially unsafe or excessive recovery input.

---

# 59. v7.0.2 Test 34

This checkpoint added ZIP-processing resource limits.

It was treated as the final code-changing candidate of that earlier sub-series after its regression categories passed.

---

# 60. v7.0.2 Test 39 / 40 Review Phase

The test39/test40 era involved deeper external review of:

- `curl`/`wget` acquisition;
- LAN/loopback Repeater behavior;
- hosts redirection;
- recovery;
- resume;
- manifests;
- integrity protections.

This phase also highlighted the need to calibrate automated review results against actual source behavior rather than accepting every speculative finding.

---

# 61. v7.0.2 Test 44 Review Calibration

A later audit was rejected when its “clean” rationale contained factual errors about current Downloader behavior.

Corrections included recognition that:

- nonempty partials are resumable;
- interrupted partials can be retained;
- redirect policy is explicit;
- repair paths perform size/SHA validation;
- repair-only can still download required replacements.

Engineering lesson:

> A favorable review is not useful if its explanation misunderstands the implementation.

---

# 62. v7.0.3 Test 4

Test4 was presentation-only relative to test3.

It reordered `--help` source-configuration output and added spacing.

Validation confirmed:

- `py_compile` passed;
- `--help` passed;
- no functional logic changed.

This is a useful example of a nonfunctional revision validated without unnecessary deeper churn.

---

# 63. v7.0.3 Late test20–28 Release-Candidate Series

The final Build 262 engineering series concentrated on:

- presentation cleanup;
- self-test cleanup;
- deny-by-default coverage;
- Sharpen compatibility preservation;
- Ctrl+C recovery behavior;
- dead-code removal;
- duplicate generated-definition cleanup;
- stale internal wording/comments;
- final zero-count presentation cleanup.

Public release identity remained Build 262 throughout.

---

# 64. v7.0.3 Test20

Test20 served as the baseline for the final release-candidate sequence.

The late-series review used it as the starting point for increasingly narrow changes rather than introducing new architecture.

Its importance is primarily historical:

```text
late RC baseline
```

---

# 65. v7.0.3 Test21 / Test22

These revisions were presentation-only.

They refined user-facing output without intentionally changing:

- recovery;
- manifests;
- partial handling;
- route ownership;
- integrity logic.

They were validated as nonfunctional changes.

---

# 66. v7.0.3 Test23 / Test24

These revisions focused on Self-Test cleanup.

The goal was clearer, less stale internal test output while preserving the same test semantics.

This kept:

```text
expected REJECTED
```

and other self-test outcomes easier to interpret.

---

# 67. v7.0.3 Test25 — Deny-by-Default Coverage

Test25 expanded or consolidated deny-by-default serving tests.

The review verified that unlisted repository files were not automatically exposed through the Repeater.

A key control set reported:

```text
400 / 400 unlisted files denied
```

This strongly validated the route-ownership boundary.

---

# 68. v7.0.3 Test25 — Sharpen Preservation

Deny-by-default hardening also had to preserve known Sharpen behavior.

The targeted test set reported:

```text
12 / 12 authorized Sharpen routes → HTTP 200
8 / 8 direct backing-file probes → HTTP 404
```

This demonstrated:

```text
authorized logical routes work
```

while:

```text
unowned backing paths remain inaccessible
```

---

# 69. v7.0.3 Test25 — Full Self-Test Result

The test25 review reported:

```text
all nine self-tests passed
```

and found no release-blocking defect.

At that stage, the recommendation was to keep test25 unchanged unless a concrete new defect was established.

---

# 70. v7.0.3 Test25 — Dead-Code Audit

A later source audit of test25 identified:

```text
10 zero-reference Creator helpers
3 unused recovered-assets compatibility aliases/constants
```

It also found:

- stale historical test/build wording;
- an earlier duplicate generated Repeater helper definition;
- a Windows command-cleanup path that lacked `finally`.

These became candidates for controlled cleanup/fix work rather than broad refactoring.

---

# 71. v7.0.3 Test26 — Ctrl+C Recovery Defect

Test26 fixed a concrete functional defect in SHA-pinned `Error.txt` recovery involving `Ctrl+C`.

The previous path could swallow an interrupt in fresh/resumed recovery handling.

The fix preserved the correct interrupt semantics, including:

```text
result 130
interrupted = True
```

and the relevant internal result propagation behavior.

---

# 72. v7.0.3 Test26 — Interrupt Semantics

The important property was:

```text
user presses Ctrl+C
      ↓
recovery stops cleanly
      ↓
partial/fallback behavior remains coherent
      ↓
outer process exits as interrupted
```

The fix avoided converting a user interruption into an ordinary retry/failure path.

---

# 73. v7.0.3 Test26 — Validation

The test26 review reported that:

- partial handling remained correct;
- fallback suppression remained correct;
- outer exit behavior reached 130;
- full Windows self-test passed.

Test26 therefore superseded test25 as the release candidate at that point.

---

# 74. v7.0.3 Test27 — Dead Creator Code Removal

Test27 removed the confirmed dead Creator code identified during the test25 audit.

The cleanup removed exactly the approved dead set rather than performing broad refactoring.

The active migration/recovery functions remained unchanged.

Important active functions preserved included:

```text
sync_recovered_assets_report_from_server_assets()
record_recovered_discovery_sources()
trusted_discovered_record()
recovery_curl_attempts()
```

---

# 75. v7.0.3 Test27 — Three Unused Aliases / Constants

The three approved unused compatibility aliases/constants were removed along with the ten dead helpers.

The review confirmed no remaining references to those symbols, including:

- runtime source;
- generated templates;
- string-based lookups.

This is the correct standard for dead-code removal.

---

# 76. v7.0.3 Test27 — Generated Repeater Definition Cleanup

Test27 also removed an earlier redundant generated Repeater definition so the generated output contained only the active integrity-aware implementation.

The review confirmed exactly one active:

```text
_write_platform_helpers_after_refresh()
```

definition in the generated Repeater path.

---

# 77. v7.0.3 Test27 — Historical Wording Cleanup

Stale internal historical wording/comments were removed where they no longer described the current implementation.

The goal was to stop old test/build references from misleading future source review.

This did not justify changing active logic.

---

# 78. v7.0.3 Test27 — Windows Cleanup `finally`

A Windows command cleanup path was moved into:

```text
finally
```

so cleanup would occur reliably even when the surrounding operation exited abnormally.

This was a concrete lifecycle robustness fix rather than stylistic refactoring.

---

# 79. v7.0.3 Test27 — Release-Candidate Result

The review reported:

```text
No release-blocking defect found
```

and:

```text
test27 supersedes test26 as the current release candidate
```

The narrow source review, generated-artifact comparisons, targeted controls, and full Windows self-test passed.

---

# 80. v7.0.3 Test27 — Behavior-Preservation Result

The review confirmed:

- the ten approved functions were removed;
- the three aliases/constants were removed;
- no references remained;
- active migration/recovery functions were text-identical;
- generated Repeater active implementation was unchanged;
- no unaccounted executable change was found.

This is an example of high-confidence safe cleanup.

---

# 81. v7.0.3 Test28 — Final Presentation Cleanup

Test28 was the final presentation-only cleanup candidate in the Build 262 line.

Its change suppressed zero-count discovered-package sections and summary lines based on actual record counts.

The intent was:

```text
do not print empty discovered-package sections
```

while preserving:

```text
manifests
recovery state
integrity behavior
serving behavior
```

---

# 82. v7.0.3 Test28 — No Trust-Logic Change

Test28 was deliberately not a new functional recovery revision.

It was scoped as:

```text
presentation-only
```

The public release remains:

```text
7.0.3 (262)
```

rather than exposing `test28` as a public version.

---

# 83. Test-Number Comment Review

The final cleanup phase also reviewed source comments and internal test-number references such as:

```text
test4
test62
test64
test20–test28
```

The goal was to remove stale development archaeology from active user-facing/generated code where it no longer provided engineering value.

Historical context belongs here in Developer Notes instead.

---

# 84. Why Test History Is Kept Here

Internal test numbers are useful to developers because they answer:

```text
When was this defect introduced?
Which candidate first fixed it?
Which candidate was only presentation cleanup?
Which generated artifacts changed?
```

They are not useful to ordinary users trying to run the project.

This page keeps those two audiences separate.

---

# 85. Codex Review Role

External automated review was used repeatedly as a second engineering pass.

Useful Codex tasks included:

- narrow source inspection;
- generated-artifact comparison;
- regression review;
- dead-code search;
- Pylint/static-analysis review;
- state-consistency reasoning.

Codex findings were treated as evidence to evaluate, not unquestionable authority.

---

# 86. Review Calibration

A review was accepted only when its reasoning matched the actual implementation.

If the review claimed, for example:

```text
partials are never resumed
```

when the code clearly supported resumable nonempty partials, the conclusion was not accepted even if the overall verdict was favorable.

Correct reasoning matters.

---

# 87. Concrete Findings vs. Speculation

A high-value finding has:

```text
specific code path
+
specific state
+
specific failure consequence
```

Example:

```text
first manifest write succeeds
second fails
retry trusts first side
Error.txt becomes fixed
Verifier later fails
```

That is actionable.

By contrast:

```text
maybe this could be unsafe somehow
```

is not enough for release-candidate churn.

---

# 88. Source Review Standard

A strong review should identify:

- exact function;
- exact branch;
- exact state transition;
- exact affected generated artifact;
- exact user-visible consequence.

This makes fixes smaller and tests more targeted.

---

# 89. Runtime Reproduction Standard

Where practical, source-established findings should be reproduced safely in:

```text
temporary directories
temporary manifests
controlled partial files
isolated test repositories
```

Production state should not be intentionally corrupted to prove a defect.

---

# 90. Control-Test Standard

Every negative reproducer should ideally have a control.

Example:

```text
replaced manifest → rejected
unchanged manifest → accepted
```

This proves the test itself is valid.

---

# 91. Self-Test as Release Gate

The full Creator self-test is a release gate.

A narrow fix is not enough.

After targeted tests pass:

```text
run full self-test
```

to ensure no neighboring behavior regressed.

---

# 92. Expected-Rejection Test Philosophy

The project explicitly tests that bad state is refused.

Examples:

- wrong SHA-256;
- stale manifest;
- invalid route;
- malformed recovery state.

A correct rejection should be reported clearly as:

```text
expected REJECTED behavior
```

rather than a generic failure.

---

# 93. Full Windows Self-Test

Windows has been one of the main full-system validation environments.

The self-test covers a broad sequence including:

- generated artifacts;
- manifest/database state;
- Downloader;
- Verifier;
- Repeater;
- route ownership;
- certificate behavior;
- expected rejection paths.

---

# 94. Linux Audit

Linux review includes both runtime behavior and static analysis.

Important Linux-specific concerns include:

- `python3`;
- `sudo` ordering;
- trust-store refresh;
- privilege drop;
- shell launchers;
- path/case behavior.

---

# 95. macOS Audit

macOS review includes:

- `.command` launchers;
- certificate trust;
- platform authorization;
- Python path;
- local routing;
- generated runtime behavior.

Cross-platform claims should be based on actual platform tests.

---

# 96. Inventory Accounting

The project distinguishes several counts.

Examples include:

```text
logical inventory references
exact URL owners
route aliases
unique physical files
```

These are not interchangeable.

Different development snapshots have reported different totals as the inventory evolved.

---

# 97. Build 262 Inventory Growth

Later Build 262 development grew beyond the earlier 777/606 snapshot used in portions of the self-test history.

A later inventory review reported approximately:

```text
1099 logical references
1039 unique exact URL owners
927 physical files
60 duplicate routes
112 route aliases
```

These are engineering-state counts, not permanent architectural constants.

---

# 98. Why Inventory Counts Change

Counts can change because of:

- new discovered assets;
- aliases;
- newly modeled routes;
- application coverage;
- duplicate-route accounting corrections.

A count change is not automatically a regression.

The underlying relationship must be understood.

---

# 99. Video 1.7.0 Example

A later inventory review reported Video 1.7.0 coverage with approximately:

```text
322 logical routes
321 physical files
```

including a legitimate HTTP+HTTPS twin for `slp26.zip`.

This illustrates why logical route count can exceed unique file count.

---

# 100. Sharpen `slp26.zip`

Sharpen/legacy behavior demonstrated that:

```text
HTTP request
```

and:

```text
HTTPS twin
```

can legitimately refer to the same physical content.

The project records the alias relationship rather than storing duplicate bytes unnecessarily.

---

# 101. Alias Counting Defects

Alias accounting has been a recurring engineering concern because:

```text
logical routes
```

can be mistaken for:

```text
unique physical files
```

Tests explicitly validate that those metrics remain separate.

---

# 102. Manifest Migration

Migration preserves valid prior state across Creator revisions.

It must avoid both:

```text
dropping valid discoveries
```

and:

```text
blindly trusting stale/incompatible state
```

Migration is therefore a validation process, not just a copy operation.

---

# 103. Migration Functions

Important active recovery/migration functions have included:

```text
sync_recovered_assets_report_from_server_assets()
record_recovered_discovery_sources()
trusted_discovered_record()
recovery_curl_attempts()
```

Late cleanup work specifically preserved these active paths.

---

# 104. Migration Direction Matters

The project has had to reason carefully about:

```text
Server Assets → discovery synchronization
```

and:

```text
Discovered Assets → server reconciliation
```

A migration path that only reconciles one direction can leave partial state unresolved.

This is why cross-manifest verification remains necessary.

---

# 105. Error Reporting vs. Mutation

A core engineering separation is:

```text
report what is wrong
```

versus:

```text
mutate trusted state
```

The Verifier should primarily report.

The Downloader repairs file content.

The Creator reconciles trusted metadata.

The Repeater observes runtime requests.

Keeping these roles separate makes defects easier to reason about.

---

# 106. Repair-State Architecture

The repair workflow can be summarized as:

```text
Verifier detects
      ↓
repair report
      ↓
Downloader repair processing
      ↓
Verifier confirms
```

The project does not rely on one program both changing and unilaterally certifying all state.

---

# 107. Local HTTPS Trust Boundary

Certificate trust and repository trust are separate.

A successful TLS handshake proves:

```text
local transport accepted
```

not:

```text
model bytes are valid
```

Likewise, a verified model cannot be served over HTTPS if certificate trust is broken.

---

# 108. Route Security Boundary

The Repeater should not expose every filesystem path under a served root.

Instead:

```text
manifest/route ownership
```

decides what is reachable.

This is why deny-by-default testing is important.

---

# 109. Backing-File Probe Tests

Late Sharpen tests specifically verified that direct backing-file URLs returned:

```text
404
```

while intended authorized routes still returned:

```text
200
```

This proves that storage layout and network-visible route layout are distinct.

---

# 110. Runtime State Should Be Serializable

Where recovery learns new state, that state should survive:

- Creator rerun;
- process restart;
- platform restart;
- upgrade migration.

If a discovery only lives in memory, it is not durable repository state.

---

# 111. Deterministic Generation

Stable generation is valuable for release review.

Equivalent input state should produce semantically equivalent:

- manifests;
- generated tools;
- route tables.

Unexpected drift can reveal:

- nondeterministic ordering;
- stale state;
- unintended source changes.

---

# 112. Generated Comments Matter

A comment in the Creator can still become runtime artifact text if it lives inside a source template.

Therefore:

```text
comment-only Creator diff
```

does not automatically imply:

```text
generated artifacts unchanged
```

Artifact comparison resolves that question.

---

# 113. Public vs. Internal Terminology

Stable user-facing terminology uses architectural terms such as:

```text
Build 262
Manifest Index
Server Assets
Discovered Assets
Verifier
Repeater
```

Internal archaeology such as:

```text
test62
test20
fix21
linux-fix
```

belongs in developer notes or archived review material.

---

# 114. Source Cleanup Standard

Before deleting a function as dead code, verify:

- no direct calls;
- no indirect references;
- no string-based lookup;
- no embedded-template usage;
- no generated output dependency.

Only then remove it.

---

# 115. Duplicate-Definition Cleanup Standard

Before removing an apparent duplicate:

1. determine whether both are in the same runtime namespace;
2. determine whether one is inside generated source text;
3. determine whether later definition intentionally overrides earlier one;
4. compare generated output after removal.

This avoids deleting legitimate template/runtime distinctions.

---

# 116. Windows CMD Cleanup Standard

Temporary shell/cmd resources should be cleaned even when an operation exits through an exceptional path.

Moving cleanup into:

```text
finally
```

is appropriate when the missing cleanup is concrete and reproducible.

---

# 117. Interrupt Handling Standard

`Ctrl+C` is not an ordinary network failure.

The program should preserve interruption semantics:

```text
interrupted
      ↓
stop retry/fallback
      ↓
return interrupt exit status
```

Do not swallow user interruption and continue recovery as though nothing happened.

---

# 118. Exit Status 130

The conventional interrupt result used in the relevant path is:

```text
130
```

The test26 work ensured the outer flow preserved that signal instead of converting it into ordinary failure handling.

---

# 119. Recovery Fallback Suppression

After a real user interrupt:

```text
do not continue fallback attempts
```

The user explicitly requested termination.

Continuing to alternate recovery paths would violate that intent.

---

# 120. Presentation-Only Revision Standard

A presentation-only revision should change only:

- headings;
- spacing;
- summary visibility;
- wording;
- help layout.

It should not change:

- trust decisions;
- file mutation;
- route ownership;
- manifest state.

Test21/22, test4, and test28 are examples of this class.

---

# 121. Zero-Count Section Suppression

Test28 refined report presentation so discovered-package sections with no records were omitted.

This reduces noise while keeping the underlying data model unchanged.

Engineering principle:

```text
empty UI section
```

does not need to be printed if it communicates no state.

---

# 122. Help Output Engineering

The project’s CLI/help output evolved toward compact aligned command maps.

Important distinction:

```text
public Python options
```

versus:

```text
internal BAT/SH/helper arguments
```

Internal helper switches are not part of the public CLI unless they are intentionally supported.

---

# 123. Unknown Options

Where obsolete/unsupported CLI options are rejected, the behavior should remain explicit rather than silently accepting meaningless flags.

Exit behavior such as code `2` can be appropriate for invalid argument usage.

---

# 124. Release Notes Should Match Behavior

Historical review repeatedly corrected wording that overstated or misstated what the code actually did.

Examples include ensuring that documentation accurately describes:

- resume behavior;
- repair-only downloads;
- redirect policy;
- partial retention;
- hash validation.

Documentation accuracy is part of release quality.

---

# 125. Security Claims Must Be Specific

Avoid vague claims such as:

```text
secure against all filesystem attacks
```

Prefer precise claims:

```text
partial promotion checks descriptor/path identity and rejects link-like paths in covered code paths
```

Specific claims can be tested.

---

# 126. “No Defect Found” Means What It Says

A clean review means:

```text
no concrete defect established in the reviewed scope
```

It does not mean:

```text
formal proof of zero bugs
```

This distinction is important in release notes.

---

# 127. Release Candidate Freeze

When:

- targeted controls pass;
- self-test passes;
- generated artifacts match expectations;
- no concrete blocker remains;

the correct action is often:

```text
freeze
```

rather than search indefinitely for speculative changes.

---

# 128. Why Freeze Discipline Matters

Continuous late-stage edits increase risk of:

- regressions;
- documentation drift;
- test instability;
- accidental behavior changes.

Release confidence can decrease if the candidate never stops moving.

---

# 129. Build 262 Final Engineering Position

The Build 262 line reached a state where:

- known concrete integrity defects had narrow fixes;
- recovery state consistency was strengthened;
- partial provenance was hardened;
- TOCTOU was addressed;
- deny-by-default serving was tested;
- dead Creator code was removed safely;
- generated Repeater ambiguity was cleaned up;
- presentation-only cleanup was separated from logic.

The public package is therefore documented simply as:

```text
7.0.3 (262)
```

---

# 130. Developer Workflow for a New Finding

When a new issue is reported:

```text
1. Preserve exact source/build
2. Preserve manifests/reports
3. Reproduce or establish from source
4. Identify trust boundary affected
5. Create narrow reproducer
6. Add a valid control
7. Fix smallest possible area
8. Rerun reproducer
9. Rerun neighboring tests
10. Run full self-test
11. Compare generated artifacts
12. Promote only if clean
```

---

# 131. Developer Workflow for Recovery Defects

For a recovery defect, capture:

- Error.txt entry;
- original request URL;
- selected recovery URL;
- partial-file state;
- Discovered Assets record;
- Server Assets record;
- physical file hash/size;
- retry behavior;
- final Verifier result.

Recovery bugs are often state-machine bugs, so complete state matters.

---

# 132. Developer Workflow for Manifest Defects

Capture:

- Manifest Index;
- authenticated hash;
- exact manifest bytes;
- replacement timing;
- parser input;
- resulting trusted state.

For TOCTOU work, use temporary files.

---

# 133. Developer Workflow for Downloader Defects

Capture:

- original source;
- redirect chain;
- partial provenance;
- expected size;
- expected SHA-256;
- actual size/hash;
- retry/pass number;
- final promotion result.

---

# 134. Developer Workflow for Repeater Defects

Capture:

- protocol;
- SNI host;
- Host header;
- path;
- expected route owner;
- actual response code;
- backing-file relationship;
- concurrent request context if relevant.

---

# 135. Developer Workflow for Certificate Defects

Capture:

- OS;
- certificate validity times;
- EKU;
- install status;
- trust-store result;
- SNI hostname;
- actual certificate presented;
- launcher privilege sequence.

---

# 136. Developer Workflow for Portability Defects

Capture:

- OS/version;
- Python version;
- architecture;
- shell;
- privilege context;
- filesystem;
- exact command.

A portability fix should remain narrow to the platform behavior when possible.

---

# 137. Regression-Test Naming

Prefer behavior-based names such as:

```text
recovery repairs missing Server Assets after first-write-only failure
```

rather than:

```text
test 7
```

Internal test numbers can remain useful for chronology, but descriptive behavior is better for long-term maintenance.

---

# 138. Bug Report Quality

A strong internal report includes:

```text
Build:
Source SHA-256:
Generated artifact:
Platform:
Python:
Initial state:
Reproduction:
Expected:
Actual:
Control:
Impact:
```

This makes review much faster.

---

# 139. Preserve Source Hashes

When several candidate files have similar names, record the source SHA-256.

This establishes exactly which file was reviewed.

Source hashes are engineering identifiers, not model-asset authenticity data.

---

# 140. Keep Stable and Test Trees Separate

A recommended engineering layout is conceptually:

```text
stable
development
test-repositories
generated-artifacts
audit-results
```

Do not run destructive integrity tests against the only verified repository.

---

# 141. Temporary Test Directories

Use temporary directories for:

- TOCTOU replacement;
- malformed manifests;
- partial-commit simulation;
- fake backing files;
- route denial probes.

Temporary isolation improves reproducibility and cleanup.

---

# 142. Back Up Before Destructive Testing

Before intentionally corrupting a full working repository:

```text
Verifier PASS
      ↓
backup
      ↓
test
```

Prefer smaller isolated fixtures where possible.

---

# 143. Release Artifact Archive

For major milestones, preserve:

- Creator source;
- generated Downloader;
- generated Verifier;
- generated Repeater;
- manifests;
- self-test logs;
- audit notes.

This makes future regression archaeology much easier.

---

# 144. Public Changelog vs. Engineering Archive

The public changelog should answer:

```text
What changed for users and trust behavior?
```

Engineering notes should answer:

```text
Which candidate changed it?
What defect was reproduced?
What tests proved the fix?
```

This page serves the second purpose.

---

# 145. Future Build Guidance

For any future Build 263+ work:

- preserve Build 262 behavior by default;
- only change code for a demonstrated need;
- keep recovery and two-manifest invariants explicit;
- keep partial provenance safe;
- keep manifest loading authenticated;
- keep Downloader and Verifier roles separate;
- keep route ownership deny-by-default;
- test platform-specific privilege paths;
- document public behavior without leaking unnecessary internal test labels.

---

# 146. Future Recovery Invariant

Any new recovery feature should satisfy:

```text
observation
      ↓
approved source
      ↓
safe acquisition
      ↓
integrity
      ↓
provenance
      ↓
manifest reconciliation
      ↓
Verifier PASS
```

Do not shortcut the chain.

---

# 147. Future Manifest Invariant

Any new manifest format should preserve:

```text
authenticate bytes
      ↓
parse same bytes
      ↓
validate relationships
      ↓
only then trust
```

---

# 148. Future Route Invariant

Any new route family should preserve:

```text
explicit host/protocol/path ownership
```

and deny unlisted backing files by default.

---

# 149. Future Partial Invariant

Any new resume optimization must prove:

```text
existing partial belongs to current source/object
```

before appending bytes.

Speed cannot override provenance.

---

# 150. Future Certificate Invariant

Certificate changes should preserve:

- user consent;
- least privilege;
- correct EKU;
- hostname/SNI correctness;
- clean current-state detection.

---

# 151. Future Testing Invariant

Every concrete defect fixed should leave behind:

```text
a regression test
```

or at least a reproducible targeted control that future revisions can rerun.

---

# 152. Engineering Principles Summary

```text
1. Preserve working behavior by default.
2. Fix only concrete defects.
3. Prefer narrow fixes.
4. Treat generated artifacts as first-class code.
5. Authenticate the exact bytes that are used.
6. Keep recovery state coherent across manifests.
7. Never equate Found with Fixed.
8. Preserve provenance.
9. Never resume incompatible partials blindly.
10. Keep route ownership deny-by-default.
11. Keep SNI connection-local.
12. Separate Downloader mutation from Verifier confirmation.
13. Distinguish public release numbers from internal tests.
14. Validate cleanup with artifact comparison.
15. Freeze when no release blocker remains.
```

---

# 153. Build 262 Internal Timeline Summary

| Internal phase | Main engineering focus |
| --- | --- |
| **test24** | Alias-count correction / early RC accounting |
| **test32** | Strong-ETag resume handling |
| **test33** | Error.txt resource limits |
| **test34** | ZIP resource limits |
| **test39–40** | Deep recovery/resume/manifests review |
| **test44 review** | Audit-calibration correction |
| **test4** | Presentation-only `--help` cleanup |
| **test20** | Final RC-series baseline |
| **test21–22** | Presentation-only cleanup |
| **test23–24** | Self-Test cleanup |
| **test25** | Deny-by-default coverage + Sharpen preservation |
| **test26** | Ctrl+C / interrupt recovery fix |
| **test27** | Dead-code, generated Repeater, historical wording, `finally` cleanup |
| **test28** | Final presentation-only zero-count output cleanup |

The stable public release identity remains:

```text
7.0.3 (262)
```

---

# 154. Final Release-Engineering Checklist

Before freezing a future release:

- [ ] exact source identified;
- [ ] source compiles;
- [ ] generated programs compile;
- [ ] `tabnanny` passes;
- [ ] static-analysis findings classified;
- [ ] no unexplained executable diff;
- [ ] manifests authenticate correctly;
- [ ] TOCTOU control passes;
- [ ] Downloader valid/invalid controls pass;
- [ ] partial provenance controls pass;
- [ ] recovery partial-commit controls pass;
- [ ] false-Fixed control passes;
- [ ] Verifier cross-manifest checks pass;
- [ ] deny-by-default route tests pass;
- [ ] authorized legacy routes still pass;
- [ ] HTTP/HTTPS ownership tests pass;
- [ ] SNI tests pass;
- [ ] certificate tests pass;
- [ ] Windows launcher passes;
- [ ] Linux launcher passes;
- [ ] macOS launcher passes;
- [ ] full Creator self-test passes;
- [ ] generated artifacts match expectations;
- [ ] no concrete release-blocking defect remains.

---

# 155. Wiki Navigation

This is the final page in the main wiki sequence.

For user-facing operation, return to:

**[Home / Project Overview](Home)**

For release changes:

**[Changelog / Release History](Changelog-and-Release-History)**

For testing:

**[Testing & Self-Test](Testing-and-Self-Test)**

For architecture:

**[Architecture / How It Works](Architecture-and-How-It-Works)**

For trust rules:

**[Integrity & Trust Model](Integrity-and-Trust-Model)**

For recovery:

**[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**

---

## Previous Page

**[18. Changelog / Release History](Changelog-and-Release-History)**

## Return to Home

**[Home / Project Overview](Home)**
