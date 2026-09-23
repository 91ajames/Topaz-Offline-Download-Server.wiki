# Testing & Self-Test

> Testing verifies that the **Topaz Offline Download Server** does more than compile: generated programs, manifests, downloads, recovery state, routes, certificates, and failure handling must behave correctly together.

The project uses both built-in self-tests and targeted regression testing because no single test can cover every trust boundary.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

Testing covers both the Creator itself and the files it generates.

---

# 2. Why Testing Is Important

The project manages several interacting forms of state:

```text
Creator source
+
generated programs
+
manifests
+
physical files
+
recovery state
+
route ownership
+
certificates
+
platform launchers
```

A change can appear correct in one component while breaking another.

For example:

```text
Creator compiles
      ≠
generated Downloader works
```

and:

```text
Downloader succeeds
      ≠
Verifier passes
```

and:

```text
Repeater starts
      ≠
route ownership is correct
```

Testing therefore examines the system at multiple levels.

---

# 3. Testing Layers

A useful testing model is:

```text
source validation
       ↓
generated artifact validation
       ↓
targeted regression tests
       ↓
consolidated self-test
       ↓
Downloader / Verifier validation
       ↓
Repeater / TLS validation
       ↓
platform validation
       ↓
application testing
```

Each layer catches a different class of defect.

---

# 4. Creator Self-Test

The Creator provides a consolidated developer self-test:

```text
--self-test
```

The self-test exercises generated behavior rather than only inspecting Creator source.

It is intended primarily for release and engineering validation.

---

# 5. Running the Self-Test

## Windows

```powershell
py ".\Topaz_Offline_Download_Creator-7.0.3(262).py" --self-test
```

If the Python launcher is unavailable:

```powershell
python ".\Topaz_Offline_Download_Creator-7.0.3(262).py" --self-test
```

## Linux / macOS

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py" --self-test
```

The self-test should be run from a controlled development or release-validation environment.

---

# 6. Normal Creator Validation vs. Full Self-Test

Not every Creator run performs the entire developer regression suite.

Essential validation remains part of normal generation, including checks around:

* source/generated syntax;
* inventory structure;
* manifest structure;
* generated launcher structure;
* required generated artifacts.

The detailed runtime regression suite is explicitly requested with:

```text
--self-test
```

This keeps normal generation practical while retaining a deeper release-validation path.

---

# 7. Consolidated Self-Test Categories

The consolidated self-test is organized into nine major categories:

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

A successful overall result requires the required checks in those categories to pass.

---

# 8. Manifest / Database Tests

Manifest testing verifies that the project's structured state is internally valid.

Coverage includes areas such as:

* manifest schemas;
* inventory relationships;
* Manifest Index integrity;
* expected records;
* duplicate/conflicting records;
* logical/physical relationships;
* migration behavior;
* cross-manifest consistency.

The basic rule being tested is:

```text
parseable JSON
      ≠
trusted manifest
```

---

# 9. Manifest Byte-Identity Testing

One important regression class verifies that the manifest bytes checked for integrity are the same bytes later parsed.

Unsafe behavior:

```text
validate manifest A
        ↓
replace path with manifest B
        ↓
parse B
        ↓
trust B using A's result
```

Correct behavior preserves:

```text
bytes validated
      =
bytes consumed
```

This protects against both deliberate replacement and ordinary concurrent state changes.

---

# 10. Cross-Manifest Testing

Recovery can involve several related state files.

Tests verify that relationships such as:

```text
physical file
+
Discovered Assets
+
Server Assets
+
Manifest Index
```

remain compatible.

A one-sided update must not be interpreted as fully completed recovery.

---

# 11. Route Ownership Tests

The Repeater is tested using explicit route identity:

```text
protocol
+
hostname
+
path
```

Testing verifies that a physical file is not automatically exposed under unrelated hosts or routes.

This includes positive tests for authorized routes and negative tests for routes that must remain unavailable.

---

# 12. Deny-by-Default Testing

An important route test creates files that physically exist in the repository but have no authorized serving relationship.

Expected behavior:

```text
file exists
      ↓
no owned route
      ↓
request denied
```

This verifies:

```text
physical presence
      ≠
serving permission
```

---

# 13. HTTP / HTTPS Route Separation

HTTP and HTTPS behavior is tested separately where route policy distinguishes them.

The test system checks that:

* authorized local routes resolve correctly;
* HTTPS-only probe/support routes remain HTTPS-only;
* wrong-host access is denied;
* case changes do not bypass route ownership;
* application-facing route behavior remains separate from upstream acquisition policy.

---

# 14. HTTP / Range Behavior

The self-test also checks HTTP serving behavior such as:

* ordinary GET handling;
* expected status codes;
* byte-range requests;
* invalid ranges;
* route-specific behavior.

Range handling is important for large files because applications may request only part of an asset.

---

# 15. Recovery Tests

Recovery testing exercises the transition from:

```text
unknown approved runtime request
```

to:

```text
reconciled repository state
```

Coverage includes:

* source selection;
* recovered files;
* discovered inventory;
* Server Assets;
* Error.txt handling;
* rerun behavior;
* provenance;
* final verification relationships.

---

# 16. Recovery Must Be Rerunnable

Recovery is intentionally tested after partially completed state.

Example:

```text
one state write succeeds
        ↓
later write fails
        ↓
rerun
        ↓
surviving state inspected
        ↓
missing state repaired
```

A rerun must not create duplicate or contradictory records.

---

# 17. Found / Fixed Testing

The project explicitly tests the distinction:

```text
Found
≠
Fixed
```

A file being located or downloaded must not automatically mark an unresolved report as fixed.

Required related state must first be established successfully.

---

# 18. Expected Rejection Tests

Some self-test output intentionally contains:

```text
FAILED
```

or:

```text
REJECTED
```

because the supplied test input is intentionally invalid.

For example:

```text
known-invalid candidate
        ↓
integrity check
        ↓
REJECTED
        ↓
self-test PASS
```

A correct rejection demonstrates that the trust boundary works.

---

# 19. Negative Testing

Positive tests answer:

```text
Does valid state work?
```

Negative tests answer:

```text
Does invalid state fail correctly?
```

Both are required.

Negative cases can include:

* wrong SHA-256;
* wrong size;
* malformed manifest;
* stale manifest state;
* invalid route ownership;
* invalid recovery state;
* unsafe partial reuse;
* conflicting manifest relationships;
* altered generated programs;
* invalid command-line input.

A system that only tests valid inputs can accidentally accept invalid state without detection.

---

# 20. Downloader Tests

Downloader regression testing covers important acquisition states such as:

```text
missing file
valid existing file
invalid existing file
wrong size
wrong SHA-256
retry
partial transfer
resume
repair
promotion
reporting
```

The objective is not simply to prove that a file can be downloaded.

It is to prove that only acceptable resulting state is installed.

---

# 21. Existing File Preservation

Repair testing verifies that an existing destination is not unnecessarily destroyed before a replacement candidate is ready.

Conceptually:

```text
existing file
      ↓
replacement acquisition
      ↓
replacement validation
      ↓
controlled promotion
```

If the candidate fails validation, the system must not pretend that repair succeeded.

---

# 22. Partial-File Testing

Partial handling is tested because large assets can survive interrupted transfers.

Important cases include:

* valid resumable partial;
* hashless retained partial;
* full-size partial;
* partial larger than expected;
* stalled resume;
* resume rejection;
* interrupted transfer;
* final promotion.

The central invariant is:

```text
partial exists
      ≠
partial is safe to reuse
```

---

# 23. Descriptor-Bound Transfer Testing

The Downloader now writes transfer data through an already-open file object rather than simply handing unrestricted pathname ownership to the transfer backend.

Tests verify that:

```text
opened partial object
       ↓
backend writes bytes
       ↓
named path still identifies same object
```

If the pathname changes during the operation, the result must not be promoted as though nothing happened.

---

# 24. Hard-Link Testing

Managed partial and staging behavior includes tests for hard-link conditions.

A test can create:

```text
managed filename
      ↔
same underlying object
      ↔
unrelated second filename
```

and verify that Downloader behavior does not modify an unintended peer through a managed partial or staging operation.

Where exclusive ownership is required, unsafe linked state is rejected.

---

# 25. Link / Junction / Reparse Testing

Filesystem safety testing also considers path redirection through objects such as:

* symbolic links;
* Windows junctions;
* reparse points.

The intended invariant is:

```text
managed repository path
        ↓
must remain inside managed repository
```

A link-like component must not silently redirect acquisition, promotion, or cleanup outside that boundary.

Platform-specific filesystem tests should be executed on the operating system that implements the relevant filesystem behavior.

---

# 26. Cleanup-Race Testing

Cleanup itself is tested as a state-changing operation.

Unsafe sequence:

```text
program decides to delete A
        ↓
pathname replaced with B
        ↓
program blindly deletes B
```

Correct behavior ties cleanup to the expected managed object where identity is available.

This prevents a stale pathname decision from becoming deletion of an unrelated replacement.

---

# 27. Transfer-Budget Testing

The Downloader limits how many bytes a transfer can write.

Tests verify:

```text
expected remaining bytes
       ↓
transfer write budget
       ↓
endpoint exceeds budget
       ↓
transfer stopped / rejected
```

This helps prevent oversized or unexpected responses from continuing indefinitely into managed storage.

---

# 28. Install-Selection Testing

The current project can persist a selected application/version profile rather than requiring every optional application generation to be downloaded.

Testing verifies that the selection data:

* uses the expected schema;
* contains valid Boolean selections;
* cannot disable mandatory dynamic recovery state;
* references valid inventory groups;
* cannot select incompatible mutually exclusive choices;
* produces the intended selected Downloader/Verifier inventory.

The complete underlying frozen inventory remains validated even when only a selected subset is active.

---

# 29. Selection Does Not Weaken Integrity

Selecting fewer optional application groups changes:

```text
which optional physical assets are required
```

It does not change:

```text
how selected assets are validated
```

A selected file must still satisfy the same integrity rules as it would under the full installation profile.

---

# 30. Embedded Asset Tests

Project-owned embedded support resources are tested separately.

The checks verify that generated embedded assets:

* contain the expected bytes;
* are created in the expected locations;
* map to the intended local routes;
* survive regeneration correctly.

These tests distinguish project-owned support data from externally mirrored model assets.

---

# 31. Server Assets Tests

Server Assets testing validates the state used to construct the Repeater's serving relationships.

It checks that:

* expected records exist;
* paths are valid;
* integrity metadata is coherent;
* route ownership is consistent;
* discovered/recovered relationships remain compatible.

This helps prevent:

```text
valid file
+
invalid serving metadata
```

from appearing as a healthy server state.

---

# 32. Generated Program Tests

The project tests the generated:

```text
Downloader
SHA-256 Verifier
Server Repeater
platform launchers
```

rather than assuming that valid Creator source guarantees valid generated output.

Generated checks can include:

* Python compilation;
* indentation validation;
* startup/help behavior;
* invalid-argument behavior;
* integrity bindings;
* generated file identity;
* runtime validation.

---

# 33. Generated Program Integrity

The launchers and Creator-managed runtime state can verify expected generated-program bytes.

Release testing intentionally alters a copied generated artifact and verifies that the integrity check detects the change.

Conceptually:

```text
expected generated program
        ↓
bytes modified
        ↓
integrity check
        ↓
REJECT
```

This detects accidental or unintended mixing of generated tools.

---

# 34. Compile Validation

Python compilation remains an early release gate.

Example:

```powershell
py -m py_compile ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

and for generated Python programs:

```powershell
py -m py_compile ".\Config\Topaz_Offline_Download_Creator_Downloader.py"
py -m py_compile ".\Config\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
py -m py_compile ".\Config\Topaz_Offline_Download_Creator_Server_Repeater.py"
```

Linux/macOS can use:

```bash
python3 -m py_compile ...
```

Compilation proves syntax validity.

It does not prove runtime correctness.

---

# 35. Indentation Validation

Python's:

```text
tabnanny
```

is also useful for detecting ambiguous indentation.

Example:

```powershell
py -m tabnanny ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Generated Python programs should also pass the same check.

---

# 36. Certificate Code Tests

Certificate tests validate the implementation without requiring the consolidated self-test to modify the operating system trust store.

Coverage can include:

* certificate generation;
* expected lifetime;
* TLS Web Server Authentication EKU;
* certificate/key consistency;
* regeneration/rotation behavior;
* trust-store command construction;
* platform-specific validation logic;
* unsafe certificate-path rejection.

Actual installation/removal behavior should additionally be tested on the target operating system when certificate code changes.

---

# 37. Self-Test Does Not Replace Platform Testing

A synthetic certificate check cannot fully prove:

```text
Windows trust-store behavior
Linux CA integration
macOS System keychain behavior
```

on another operating system.

Likewise, Windows junction behavior cannot be completely validated by a Linux filesystem.

Platform-specific functionality should therefore receive native testing.

---

# 38. Determinism Tests

Equivalent Creator inputs should produce stable semantic output.

Determinism testing watches generated state such as:

* manifests;
* Manifest Index;
* Server Assets;
* discovered state where applicable;
* generated programs;
* launchers.

Unexpected differences between equivalent runs require investigation.

---

# 39. Why Determinism Matters

Deterministic generation makes it easier to distinguish:

```text
intentional change
```

from:

```text
unexpected drift
```

It also improves:

* source review;
* generated-artifact comparison;
* release auditing;
* backup comparison;
* regression analysis.

---

# 40. Self-Test Isolation

Destructive tests should not operate on the user's verified production repository.

The project uses temporary or dedicated self-test workspaces for tests involving:

* fake downloads;
* corrupt files;
* recovery state;
* temporary manifests;
* route probes;
* altered generated programs.

Testing should create disposable state whenever practical.

---

# 41. Operational State vs. Synthetic Fixtures

A regression fixture is allowed to create controlled temporary state.

The real generated programs are not allowed to become less strict merely to make that synthetic fixture easier to pass.

This distinction is important:

```text
test fixture isolation
      ≠
production validation weakening
```

The production Verifier and Downloader must retain their normal validation rules.

---

# 42. Static Analysis

Static analysis is another release-review layer.

Tools such as Pylint can identify:

* unreachable or unused code;
* suspicious exception handling;
* variable mistakes;
* platform-related issues;
* structural complexity;
* stale suppressions.

A numeric lint score is not itself the release goal.

The important question is whether a finding exposes a concrete:

```text
functional
security
integrity
portability
```

defect.

---

# 43. Static Analysis Is Not Runtime Proof

A clean static-analysis result does not prove:

* network behavior;
* filesystem behavior;
* TLS behavior;
* subprocess behavior;
* route ownership;
* recovery consistency.

Likewise, a style or complexity warning does not automatically mean runtime behavior is wrong.

Static analysis and runtime testing complement each other.

---

# 44. Narrow Fixes and Regression Testing

Once the project is stable, changes should normally respond to concrete defects.

The preferred process is:

```text
demonstrate defect
       ↓
identify exact path
       ↓
apply narrow correction
       ↓
run targeted regression
       ↓
run neighboring controls
       ↓
run full self-test
```

This avoids changing working code simply because another refactor is possible.

---

# 45. Behavior-Preserving Cleanup

Source cleanup can still require validation.

Examples include:

* removing unused definitions;
* simplifying equivalent expressions;
* renaming local variables;
* removing redundant exception entries;
* formatting long lines.

For a behavior-preserving change, useful checks include:

```text
source diff
+
AST/semantic comparison where useful
+
generated artifact comparison
+
compile
+
static analysis
+
full self-test
```

A cleanup should not silently alter integrity or recovery decisions.

---

# 46. Generated Templates Require Extra Care

The Creator contains code that generates other code.

Therefore:

```text
small Creator edit
```

can become:

```text
large generated-program change
```

A change inside an embedded template must be validated in the generated artifact as well as in the Creator source.

This is why generated-program comparisons are an important release gate.

---

# 47. Testing After Downloader Changes

At minimum, Downloader changes should exercise:

* valid existing file;
* missing file;
* invalid file;
* wrong SHA-256;
* repair;
* retry;
* partial resume;
* hashless restart behavior;
* transfer limits;
* path/object identity;
* promotion;
* cleanup;
* reporting.

Filesystem-related changes should additionally test the relevant native platform behaviors.

---

# 48. Testing After Manifest Changes

Manifest changes should exercise:

* schema loading;
* Manifest Index integrity;
* validated-byte loading;
* replacement/TOCTOU control;
* duplicate/conflicting records;
* cross-manifest consistency;
* migration;
* deterministic regeneration.

---

# 49. Testing After Recovery Changes

Recovery changes should exercise:

* approved request handling;
* source selection;
* actual retrieval mapping;
* provenance;
* interruption;
* partial state;
* manifest reconciliation;
* Error.txt state;
* rerun idempotence;
* final Verifier behavior.

A recovered physical file by itself is not sufficient evidence of a successful recovery test.

---

# 50. Testing After Repeater Changes

Repeater changes should exercise:

* HTTP;
* HTTPS;
* host separation;
* SNI;
* route ownership;
* HTTPS-only routes;
* deny-by-default behavior;
* byte-range behavior;
* unknown approved discovery;
* concurrent connections.

---

# 51. Testing After Certificate Changes

Certificate changes should exercise:

* generation;
* validity period;
* EKU;
* key/certificate matching;
* installation;
* current-state detection;
* rotation;
* removal;
* user cancellation;
* privilege ordering;
* platform-specific trust verification.

Native operating-system testing remains important.

---

# 52. Testing After Install-Selection Changes

Selection changes should verify:

* schema validation;
* saved profile reload;
* invalid profile rejection;
* optional group inclusion/exclusion;
* mandatory dynamic state remains enabled;
* mutually exclusive choices remain enforced;
* Downloader and Verifier agree on the same selected inventory;
* full frozen inventory validation remains intact.

---

# 53. Testing After Repository Recovery

After a newly discovered asset is integrated:

```text
Creator recovery
      ↓
Downloader if required
      ↓
SHA-256 Verifier
      ↓
Repeater restart
      ↓
application retest
```

This confirms both repository integrity and runtime compatibility.

---

# 54. Testing After Backup Restore

After restoring a repository:

```text
restore
   ↓
run matching/current Creator
   ↓
reconcile generated state
   ↓
run Downloader if required
   ↓
run Verifier
   ↓
server test
```

A backup that copied successfully is not automatically proven intact.

---

# 55. Testing After Repository Move

After moving the repository to another drive or system, verify:

* paths;
* permissions;
* filesystem behavior;
* manifests;
* SHA-256;
* Repeater serving;
* certificates where applicable.

A storage move can preserve file contents while changing path or permission behavior.

---

# 56. Testing After Python Upgrade

A different Python version can expose compatibility issues even when the project files are unchanged.

Useful checks include:

```text
compile
tabnanny
Creator self-test
Downloader validation
Verifier
Repeater
```

Record the operating system, architecture, and Python version when investigating interpreter-specific failures.

---

# 57. Testing After OS Upgrade

Operating-system upgrades can affect:

* certificate stores;
* security policy;
* firewall behavior;
* Python availability;
* shell behavior;
* filesystem behavior;
* elevation;
* hosts-file access.

Repository SHA-256 values may remain correct while platform integration changes.

---

# 58. Performance Testing

Performance testing is useful for:

* Downloader throughput;
* large-file resume;
* full repository SHA-256 scans;
* ZIP validation;
* Creator startup;
* self-test runtime;
* storage performance.

Performance improvements must preserve the same acceptance criteria.

For example:

```text
faster
```

must not be achieved by silently changing:

```text
verified
```

into:

```text
assumed valid
```

---

# 59. Release Validation Chain

A stable release should establish:

```text
Creator source valid
        ↓
generated programs valid
        ↓
generated artifacts consistent
        ↓
targeted regressions pass
        ↓
consolidated self-test passes
        ↓
Downloader behavior passes
        ↓
Verifier behavior passes
        ↓
Repeater / TLS behavior passes
        ↓
platform checks pass
        ↓
representative application tests pass
```

No single stage replaces the others.

---

# 60. Repository Known-Good Point

A repository reaches a strong known-good point after:

```text
Downloader complete
        ↓
Verifier PASS
        ↓
server test PASS
        ↓
no unresolved recovery state
```

That is also the preferred point for creating a full backup.

---

# 61. Testing Principles

The testing model can be summarized as:

```text
1. Compilation is only the first gate.

2. Generated artifacts must be tested.

3. Valid state must succeed.

4. Invalid state must be rejected.

5. Expected REJECTED behavior can mean test PASS.

6. Downloader and Verifier remain separate validation layers.

7. Manifest bytes validated must be the bytes consumed.

8. Recovery must survive interrupted state.

9. Partials must not cross unsafe trust boundaries.

10. Managed filesystem paths must remain bound to intended objects.

11. Route ownership must remain explicit.

12. HTTP and HTTPS behavior must remain policy-correct.

13. SNI state must remain connection-local.

14. Certificate behavior must be tested on relevant platforms.

15. Install selection must not weaken selected-asset integrity.

16. Generated output must remain reproducible.

17. Concrete defects receive narrow fixes.

18. Full regression follows trust-boundary changes.
```

---

# 62. Release Checklist

Before treating a release as stable:

* [ ] Creator compiles.
* [ ] Creator passes `tabnanny`.
* [ ] Generated Downloader compiles.
* [ ] Generated Verifier compiles.
* [ ] Generated Repeater compiles.
* [ ] Generated launchers are valid.
* [ ] Manifest/database validation passes.
* [ ] Manifest replacement/TOCTOU controls pass.
* [ ] Downloader valid-file checks pass.
* [ ] Downloader repair checks pass.
* [ ] Downloader partial/resume checks pass.
* [ ] Downloader filesystem/object-identity controls pass.
* [ ] Transfer-limit controls pass.
* [ ] Recovery reconciliation passes.
* [ ] Error.txt state transitions are correct.
* [ ] Route ownership passes.
* [ ] Deny-by-default route controls pass.
* [ ] HTTP/range behavior passes.
* [ ] Embedded Assets checks pass.
* [ ] Server Assets checks pass.
* [ ] Generated-program integrity checks pass.
* [ ] Certificate code checks pass.
* [ ] Install-selection checks pass.
* [ ] Determinism checks pass.
* [ ] Expected rejection tests pass.
* [ ] Static-analysis findings are reviewed.
* [ ] Native platform-sensitive checks pass where required.
* [ ] Full consolidated self-test passes.
* [ ] SHA-256 Verifier passes on the final repository.
* [ ] Server test passes.
* [ ] No unresolved recovery state remains.

---

# 63. What a Self-Test PASS Means

A complete self-test PASS means that the current generated package satisfied the regression controls exercised by the self-test environment.

It does **not** mean:

* every possible network condition has been tested;
* every filesystem implementation behaves identically;
* every Topaz application version has been exercised;
* every operating-system trust store has been modified and tested;
* future unknown resources cannot exist.

The self-test is a strong regression gate, not a claim of infinite coverage.

---

# 64. Final Principle

The purpose of the project's testing system is not simply to produce:

```text
PASS
```

at the end of a script.

Its purpose is to establish that:

> **valid state is accepted, invalid state is rejected, interrupted state can be recovered safely, generated components agree with each other, and a change has not weakened the integrity boundaries the project depends on.**

---

# 65. Where to Go Next

The next page documents current limitations and boundaries:

**[17. Known Limitations](Known-Limitations)**

Related pages:

* **[Downloader](Downloader)**
* **[SHA-256 Verifier](SHA-256-Verifier)**
* **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
* **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
* **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
* **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
* **[Integrity & Trust Model](Integrity-and-Trust-Model)**
* **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[15. Troubleshooting](Troubleshooting)**

## Next Page

**[17. Known Limitations](Known-Limitations)**
