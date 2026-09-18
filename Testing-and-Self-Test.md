# Testing & Self-Test

> The **Testing & Self-Test** system validates the **Topaz Offline Download Server** at multiple layers: Creator generation, generated artifacts, repository integrity, recovery behavior, TLS/route behavior, platform launchers, and full end-to-end operation.

The goal is not merely to prove that valid inputs succeed. The test strategy also verifies that invalid, inconsistent, or unsafe state is **rejected correctly**.

---

# 1. Current Release Baseline

This page documents the testing model used by the current project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

This page describes the stable release behavior.

Detailed development-test chronology belongs primarily on:

**[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

rather than on this user-facing page.

---

# 2. Testing Philosophy

The project uses layered validation.

A build is not considered trustworthy merely because:

```text
the Creator source compiles
```

or because:

```text
the Downloader completed
```

or because:

```text
the Repeater starts
```

A stronger model is:

```text
Creator source validation
        ↓
generated artifact validation
        ↓
self-test
        ↓
Downloader validation
        ↓
Verifier validation
        ↓
Repeater / TLS validation
        ↓
platform validation
        ↓
application/runtime validation
```

Each layer catches a different class of defect.

---

# 3. Why Multiple Test Layers Are Necessary

A Python program can compile while still containing a functional defect.

A Downloader can complete while producing incorrect repository state.

A Verifier can pass one class of file check while missing a manifest-consistency issue.

A Repeater can start while serving the wrong host or protocol.

Therefore:

```text
one PASS
    ≠
complete release validation
```

The project intentionally uses multiple independent checks.

---

# 4. Positive and Negative Testing

The test suite includes both:

```text
positive tests
```

and:

```text
negative tests
```

## Positive test

Confirms valid state is accepted.

Example:

```text
correct file
      ↓
expected SHA-256
      ↓
PASS
```

## Negative test

Confirms invalid state is rejected.

Example:

```text
wrong file
      ↓
SHA-256 mismatch
      ↓
REJECTED
      ↓
test PASS
```

Both are required.

---

# 5. Expected REJECTED Behavior

One of the most important concepts in the project is:

> **An expected rejection is a successful test result.**

Conceptually:

```text
known-invalid test input
        ↓
integrity check
        ↓
REJECTED
        ↓
self-test PASS
```

The word:

```text
REJECTED
```

should not automatically be interpreted as a project failure.

The surrounding test context determines whether rejection was expected.

---

# 6. REJECTED vs. FAILED

These states mean different things.

## REJECTED

Can mean:

```text
invalid input was correctly refused
```

## FAILED

Can mean:

```text
the test itself did not behave as expected
```

Example:

```text
Expected result: REJECTED
Actual result:   REJECTED
Test result:     PASS
```

versus:

```text
Expected result: REJECTED
Actual result:   ACCEPTED
Test result:     FAIL
```

---

# 7. Why Negative Tests Matter

A system that only proves:

```text
good data works
```

can still contain a serious defect that allows:

```text
bad data also works
```

Negative testing verifies the actual trust boundary.

Examples include intentionally testing:

- wrong SHA-256;
- wrong size;
- stale manifest;
- invalid route ownership;
- bad recovery state;
- unsafe partial reuse;
- incomplete manifest commit.

---

# 8. Creator Self-Test

The Creator includes self-test behavior intended to validate its generated package.

The self-test can exercise areas such as:

- generated program syntax;
- embedded resource generation;
- known valid paths;
- expected rejection paths;
- manifest/database state;
- Downloader behavior;
- Verifier behavior;
- Repeater behavior.

A self-test should be run as part of release validation.

---

# 9. Creator Self-Test Is More Than Syntax

A syntax check only asks:

```text
Can Python parse this?
```

The Creator self-test asks broader questions such as:

```text
Does the generated behavior work?
Does invalid content get rejected?
Do generated files agree?
Do embedded resources behave correctly?
```

This is a much stronger test.

---

# 10. Generated Artifact Validation

The project does not test only the Creator source.

It also tests what the Creator actually emits.

Important generated artifacts include:

```text
Downloader
SHA-256 Verifier
Server Repeater
platform launchers
manifests
embedded resources
certificate helpers
```

This catches defects in generation templates even when the Creator itself is syntactically valid.

---

# 11. Why Generated Artifact Testing Matters

A Creator can compile perfectly while generating broken Python text.

Therefore:

```text
Creator compiles
      ≠
generated Downloader compiles
```

and:

```text
Creator compiles
      ≠
generated Repeater works
```

The generated output must be validated independently.

---

# 12. Python Compile Tests

A basic release check is to compile the source and generated Python files.

Windows example:

```powershell
py -m py_compile ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
py -m py_compile ".\Config\Topaz_Offline_Download_Creator_Downloader.py"
py -m py_compile ".\Config\Topaz_Offline_Download_Creator_SHA256_Verifier.py"
py -m py_compile ".\Config\Topaz_Offline_Download_Creator_Server_Repeater.py"
```

Linux/macOS:

```bash
python3 -m py_compile "Topaz_Offline_Download_Creator-7.0.3(262).py"
python3 -m py_compile "./Config/Topaz_Offline_Download_Creator_Downloader.py"
python3 -m py_compile "./Config/Topaz_Offline_Download_Creator_SHA256_Verifier.py"
python3 -m py_compile "./Config/Topaz_Offline_Download_Creator_Server_Repeater.py"
```

---

# 13. What Compile Tests Prove

Compile tests prove that:

```text
Python syntax is valid
```

They can detect:

- syntax errors;
- malformed generated code;
- indentation/syntax breakage;
- missing delimiters;
- some source-generation corruption.

They do **not** prove runtime correctness.

---

# 14. What Compile Tests Do Not Prove

Compilation does not verify:

- correct hashes;
- working downloads;
- manifest consistency;
- TLS behavior;
- certificate trust;
- route ownership;
- recovery semantics;
- platform launcher behavior.

It is an early gate, not the final gate.

---

# 15. `tabnanny`

Python’s `tabnanny` can detect ambiguous indentation.

Windows:

```powershell
py -m tabnanny ".\Topaz_Offline_Download_Creator-7.0.3(262).py"
```

Linux/macOS:

```bash
python3 -m tabnanny "Topaz_Offline_Download_Creator-7.0.3(262).py"
```

It is especially useful when reviewing generated or heavily edited Python source.

---

# 16. Static Analysis

Developer validation has also used static analysis such as:

```text
Pylint
```

Static analysis can identify:

- unreachable/dead code;
- undefined names;
- platform-specific attribute assumptions;
- refactor complexity;
- unused suppressions;
- suspicious constructs.

It is useful, but it remains supplementary.

---

# 17. Static Analysis Is Not Functional Validation

A program can achieve an excellent lint score and still contain:

- incorrect recovery logic;
- TOCTOU issue;
- bad partial resume behavior;
- manifest inconsistency;
- route collision.

Therefore:

```text
Pylint PASS
      ≠
functional release PASS
```

---

# 18. Suppression Hygiene

When static-analysis suppressions are used, they should be:

- intentional;
- local where possible;
- still necessary;
- not hiding unrelated defects.

Release review can check for:

```text
active suppressions
```

and:

```text
useless suppressions
```

A useless suppression can indicate that the source changed and the suppression is now stale.

---

# 19. Generated Artifact Comparison

An important release-engineering technique is comparing generated output between revisions.

This can establish whether a source change affected runtime behavior.

Example:

```text
test A generated Repeater
vs.
test B generated Repeater
```

If a change was supposed to be Creator-only cleanup, the generated runtime artifacts may be expected to remain identical.

---

# 20. Behavior-Preserving Cleanup Validation

Suppose a development revision removes dead Creator functions.

The validation question is:

```text
Did generated runtime behavior change?
```

Useful evidence includes:

- removed symbols have no references;
- active recovery functions remain unchanged;
- generated tools compare identically;
- self-test still passes.

This distinguishes safe cleanup from a functional change.

---

# 21. Whole-Source Accounting

For narrow release changes, whole-source comparison can confirm that only intended code changed.

Useful questions:

```text
What executable statements changed?
What generated templates changed?
What manifests changed?
What output changed?
```

This is particularly useful near a release candidate.

---

# 22. Self-Test Embedded Resource

The project includes small embedded resources for controlled tests.

Examples include:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

These provide a predictable test target without depending on a multi-gigabyte model.

---

# 23. Why Small Test Resources Matter

A small embedded resource helps isolate:

```text
local serving
```

from:

```text
upstream model availability
```

Example:

```text
embedded test PASS
model download FAIL
```

suggests:

```text
local Repeater path works
upstream acquisition has a separate problem
```

---

# 24. Downloader Test Resource

The Downloader test resource allows the project to exercise expected download/serve behavior using controlled content.

A valid test can verify:

- local route;
- known content;
- correct transfer;
- integrity check;
- expected rejection of altered content.

---

# 25. Manifest / Database Test

The self-test can independently validate:

```text
Manifest / Database
```

This is separate from physical repository verification.

A result such as:

```text
Manifest / Database : PASSED
```

means the generated metadata layer passed its own checks.

It does not automatically mean every physical model file exists.

---

# 26. Physical Repository Test

The Downloader/Verifier layer checks:

```text
expected files
      ↓
actual files
      ↓
size / SHA-256
```

This is distinct from metadata-only validation.

---

# 27. Downloader Validation

Downloader tests should confirm:

- missing file acquisition;
- existing valid file retention;
- invalid file rejection;
- repair behavior;
- retry behavior;
- final promotion;
- integrity reporting.

The Downloader must not weaken integrity merely because a transfer succeeded.

---

# 28. Existing Valid File Test

A useful test is:

```text
known valid file already exists
      ↓
run Downloader
      ↓
file retained
      ↓
no unnecessary redownload
```

This validates repeatability and repository preservation.

---

# 29. Missing File Test

```text
remove one known test file
      ↓
run Downloader
      ↓
file reacquired
      ↓
integrity passes
```

This validates ordinary repair/acquisition.

---

# 30. Wrong-Hash Test

```text
replace known file with wrong bytes
      ↓
same or different size
      ↓
run Downloader / Verifier
      ↓
REJECTED
```

This proves content integrity is enforced.

---

# 31. Same-Size Wrong-Hash Test

This is especially important.

Create:

```text
wrong file
same byte count
different bytes
```

Expected result:

```text
size PASS
SHA-256 FAIL
overall reject
```

This proves the system does not rely on size alone.

---

# 32. Two-Pass Retry Test

A retry test can simulate a transient failure.

Expected behavior:

```text
Pass 1
      ↓
eligible item fails
      ↓
other work continues
      ↓
Pass 2
      ↓
failed item retried
```

The retry must use the same integrity requirements as the original attempt.

---

# 33. Repair Reporting Test

The test should distinguish:

```text
Found
```

from:

```text
Fixed
```

A simulated repair that does not actually reach valid final state must not increment the fixed count incorrectly.

---

# 34. Partial-Download Test

A partial transfer test should verify:

```text
interrupted valid transfer
      ↓
safe partial retained
      ↓
compatible resume
      ↓
final integrity PASS
```

---

# 35. Mixed-Provenance Partial Test

A stronger negative test is:

```text
partial begins from source A
      ↓
later retry uses source B
      ↓
project must not blindly mix provenance
```

The expected result is controlled restart/replacement or equivalent safe behavior.

---

# 36. Redirect-Failure Partial Test

A request may write bytes before a redirect/policy failure.

Test:

```text
write partial bytes
      ↓
reject redirect
      ↓
retry through approved source
```

The project must not assume the old partial is safe merely because the previous request was rejected.

---

# 37. HTML Rejection Test

A test endpoint can return:

```text
HTTP success
+
HTML body
```

for a request expected to be a binary asset.

Expected result:

```text
reject as asset
```

This validates content sanity.

---

# 38. Binary Wrong-Content Test

The project should also test a binary file that is not HTML but still wrong.

Expected result with authoritative hash:

```text
SHA-256 mismatch
      ↓
REJECTED
```

This proves HTML detection is only supplemental.

---

# 39. ZIP Validation Test

For an archive without authoritative hash, test:

- ZIP opens;
- central directory is valid;
- CRC is valid;
- expected content exists.

For a ZIP with authoritative SHA-256:

```text
hash match
```

remains the primary byte-identity check.

---

# 40. Large ZIP Regression Test

Large supplemental archives should not be redundantly deep-scanned on every run when an authoritative SHA-256 already exists.

A performance regression test can confirm that:

```text
authoritative hash path
```

does not unnecessarily invoke expensive ZIP content scanning.

---

# 41. Verifier Validation

Verifier tests should cover:

- valid repository;
- missing file;
- wrong size;
- wrong hash;
- stale manifest;
- cross-manifest inconsistency;
- recovered asset consistency.

---

# 42. Missing-File Verifier Test

```text
manifest expects file
      ↓
physical file removed
      ↓
Verifier
      ↓
Missing / FAIL
```

This validates expected-file presence checks.

---

# 43. Wrong-Hash Verifier Test

```text
physical file altered
      ↓
expected size may still match
      ↓
SHA-256 mismatch
      ↓
FAIL
```

---

# 44. Manifest Integrity Test

A generated manifest can be intentionally modified.

Expected:

```text
Manifest Index expectation
      ↓
manifest bytes changed
      ↓
Verifier rejects manifest
```

This proves parseable JSON is not automatically trusted.

---

# 45. Manifest TOCTOU Test

A targeted test can authenticate temporary manifest A, then replace it with internally valid manifest B immediately after hashing.

Unsafe behavior:

```text
hash A
      ↓
replace with B
      ↓
parse B
      ↓
accept
```

Correct behavior:

```text
authenticate and parse the same bytes
```

This regression test protects manifest trust.

---

# 46. Why the TOCTOU Test Is Important

The issue can arise from:

- malicious replacement;
- concurrent Creator write;
- cloud synchronization;
- manual editing;
- another process.

The test therefore protects both security and ordinary state consistency.

---

# 47. Cross-Manifest Test

A recovered asset can be intentionally placed in:

```text
Discovered Assets
```

while omitted from:

```text
Server Assets
```

Expected:

```text
Verifier FAIL
```

This proves incomplete recovery cannot masquerade as a valid repository.

---

# 48. Reverse Cross-Manifest Test

Where current schema requires discovery provenance, test:

```text
Server Assets has recovered item
Discovered Assets missing expected record
```

Expected result should follow the current schema invariant.

---

# 49. Recovery Atomicity Test

A critical targeted test simulates:

```text
Discovered Assets write succeeds
Server Assets write fails
```

Then recovery is rerun.

Correct behavior:

```text
detect existing valid discovered state
      ↓
repair missing server state
      ↓
reconcile
      ↓
only then mark Error.txt fixed
```

---

# 50. False-Fixed Regression Test

The test should specifically prove that:

```text
existing discovered record
```

does **not** cause:

```text
Error.txt fixed
```

while required Server Assets state is still missing.

This is a high-value state-consistency regression test.

---

# 51. Recovery Idempotence Test

Run the same valid recovery more than once.

Expected:

```text
no duplicate record explosion
no provenance loss
no unnecessary redownload
same final trusted state
```

---

# 52. Recovery File-Reuse Test

Simulate:

```text
physical file recovered successfully
manifest write later fails
```

On rerun:

```text
existing physical file validated
      ↓
reuse if trustworthy
      ↓
finish manifest state
```

This prevents unnecessary redownloads while preserving integrity.

---

# 53. Error.txt Resolution Test

A recovery test should verify:

```text
Error.txt remains unresolved
```

until:

```text
file valid
+
manifest state complete
+
reconciliation complete
```

Only then should the item be reported fixed.

---

# 54. Recovery Source Test

Recovery tests should preserve:

- original observed URL;
- actual retrieval URL;
- protocol;
- alias relationship.

This proves provenance remains accurate.

---

# 55. HTTP-to-HTTPS Twin Test

Simulate a legacy HTTP request with an approved HTTPS equivalent.

Expected:

```text
HTTP alias observed
      ↓
HTTPS twin selected for retrieval
      ↓
validated file
      ↓
HTTP alias preserved for local serving
```

---

# 56. HTTPS Downgrade Rejection Test

Simulate:

```text
HTTPS source
      ↓
redirect to HTTP
```

when such a downgrade is not approved.

Expected:

```text
reject / do not silently downgrade
```

---

# 57. Repeater Route Test

Repeater tests should confirm that:

```text
host + protocol + path
```

resolve to the expected local asset.

Test more than one host family.

---

# 58. Host Separation Test

Example:

```text
models.topazlabs.com/path/x
```

and:

```text
video-models.topazlabs.com/path/x
```

must not be confused merely because the path text matches.

---

# 59. HTTP/HTTPS Route Ownership Test

A route defined for HTTPS must not automatically become accessible over HTTP.

Test:

```text
HTTPS request → expected PASS
HTTP request  → expected rejection/not-owned
```

where the route is intentionally HTTPS-only.

---

# 60. HTTPS-Only Route Self-Test

The project includes a targeted HTTPS-only route test.

Its purpose is to prove that HTTP and HTTPS routing remain distinct after server changes.

This protects against handler-collision regressions.

---

# 61. SNI Test

Open TLS connections for multiple hostnames.

Expected:

```text
SSLSocket A
↔ Host A

SSLSocket B
↔ Host B
```

The requested host context must not cross connections.

---

# 62. Concurrent SNI Test

A stronger test uses concurrent TLS connections.

This validates that:

- connection-local state is isolated;
- SNI lookup is safe;
- one request cannot inherit another host context.

---

# 63. SNI Cleanup Test

After a connection closes:

```text
stale hostname state
```

should not remain associated with future sockets.

This protects long-running server correctness.

---

# 64. Certificate Generation Test

The certificate test should confirm:

- certificate can be generated;
- validity interval is correct;
- host context is appropriate;
- required EKU is present.

---

# 65. Certificate Lifetime Test

The current Build 262 policy uses a **30-minute certificate lifetime**.

A test should confirm the generated certificate follows that current lifetime policy and rotates when required.

---

# 66. EKU Test

Verify that the certificate includes:

```text
TLS Web Server Authentication
```

Without the correct EKU, a certificate may be trusted but still unsuitable for server use.

---

# 67. Certificate Rotation Test

Test:

```text
current certificate
      ↓
expires/becomes stale
      ↓
server startup
      ↓
replacement generated
```

The Repeater should load current certificate state.

---

# 68. Certificate CURRENT Test

After successful installation:

```text
rerun launcher
      ↓
Certificate Installation (Local): CURRENT
```

should avoid unnecessary reinstall work.

---

# 69. Windows Certificate Install Test

Validate:

```text
prompt first
      ↓
user chooses Yes
      ↓
UAC
      ↓
install
      ↓
local verification
```

---

# 70. Windows UAC Cancellation Test

Cancel the UAC prompt intentionally.

Expected:

```text
clean cancellation/failure
```

not:

```text
false installation success
```

---

# 71. Windows Certificate Removal Test

Use the generated removal helper and confirm:

- intended project certificate removed;
- unrelated certificates remain;
- rerun recognizes installation is required.

---

# 72. Linux Certificate Install Test

Validate:

```text
normal user launch
      ↓
question appears
      ↓
user says Yes
      ↓
sudo prompt
      ↓
trust-store update
      ↓
installation verified
      ↓
runtime returns to normal user
```

---

# 73. Linux Prompt-Ordering Test

The user must be asked before sudo.

Expected:

```text
Install the certificate now? (Y/N)
```

before:

```text
sudo password
```

This is a specific regression test.

---

# 74. Linux Privilege-Drop Test

After privileged setup:

```text
server runtime
```

should operate as the normal user where possible.

The test should confirm that the Repeater does not remain unnecessarily root.

---

# 75. Linux Trust-Store Warning Test

Distribution tools can print warnings during certificate refresh.

The test should distinguish:

```text
nonfatal system warning
```

from:

```text
installation verification failure
```

Final trust verification determines success.

---

# 76. macOS Certificate Test

Validate:

- prompt;
- administrator authorization;
- trust installation;
- local verification;
- rerun state;
- removal helper.

---

# 77. Platform Launcher Test

Each generated launcher should be tested on its intended platform.

Expected logical order:

```text
[1/3] Local HTTPS Setup
[2/3] Network / Hosts Setup
[3/3] Repeater Server
```

The exact text can vary.

---

# 78. Launcher User-Experience Test

Testing should also verify:

- prompts appear in logical order;
- blank lines/console output remain readable;
- system messages do not obscure final project state;
- cancellation is handled cleanly.

Operational clarity matters because certificate and privilege workflows are interactive.

---

# 79. Windows Launcher Test

Validate:

- batch file launches correctly;
- does not require Python invocation of `.bat`;
- certificate setup works;
- hosts/network setup works;
- Repeater starts.

---

# 80. Linux Launcher Test

Validate:

- shell helper executable;
- sudo ordering;
- trust-store behavior;
- privilege drop;
- Repeater startup.

---

# 81. macOS Launcher Test

Validate:

- `.command` helper runs;
- trust authorization works;
- network setup works;
- Repeater starts.

---

# 82. Full Creator Self-Test

The full Creator self-test should be treated as a release gate.

A release candidate should not be promoted if the self-test exposes an unresolved functional or integrity failure.

---

# 83. Full Windows Self-Test

Windows is one of the primary validation environments.

A full Windows run can validate:

- Creator generation;
- generated tool syntax;
- Downloader behavior;
- Verifier behavior;
- Repeater behavior;
- certificate helper;
- platform launcher;
- expected rejection cases.

---

# 84. Linux Validation

Linux validation should cover:

- generated Python;
- Downloader;
- Verifier;
- Repeater;
- certificate trust workflow;
- sudo ordering;
- privilege drop;
- launcher behavior.

---

# 85. macOS Validation

macOS validation should cover the equivalent generated paths and trust workflow.

Cross-platform support should be tested as behavior, not inferred from Windows success alone.

---

# 86. Cross-Platform Test Principle

A common Python core reduces platform differences, but system integration still differs.

Platform-specific areas include:

- Python command name;
- certificate store;
- elevation;
- hosts-file path;
- launcher format;
- permissions;
- filesystem case sensitivity.

Therefore:

```text
Windows PASS
      ≠
automatic Linux/macOS PASS
```

---

# 87. Inventory Validation

A release test should check inventory accounting.

Useful categories:

```text
Logical Inventory Entries
Unique Physical Files
Found
Missing
Fixed
Integrity conflicts
```

The exact numbers are release-specific.

---

# 88. Logical vs. Physical Count Test

Test that multiple aliases can map correctly to one physical file.

The project should not falsely report a missing physical duplicate when the manifest intentionally shares content.

---

# 89. Missing Inventory Test

Remove or omit a known asset.

Expected:

```text
Missing count increases
```

and the Downloader/Verifier should identify the expected resource.

---

# 90. Repair Count Test

Introduce a known repairable failure.

Expected:

```text
Found
```

and:

```text
Fixed
```

should reflect the actual workflow semantics.

---

# 91. Unknown File Test

Place an unexpected file in a controlled test repository.

Expected behavior should follow current unknown-file reporting rules.

The project should not automatically trust the file.

---

# 92. Collision Test

Test multiple logical resources that could collide if the server used only a filename or path.

Expected:

```text
host/protocol/path identity preserved
```

---

# 93. Same-Filename Different-Asset Test

Example:

```text
host A / model.bin
host B / model.bin
```

with different expected hashes.

Expected:

```text
treated as distinct logical assets
```

---

# 94. Same-Hash Alias Test

Use two logical URLs with the same trusted SHA-256.

Expected:

```text
explicit alias relationship
      ↓
one valid physical file may satisfy both
```

where the manifest defines the relationship.

---

# 95. Manifest Schema Test

A schema/version test should verify:

- current schema accepted;
- unsupported/malformed schema rejected;
- migration path works where supported.

---

# 96. Migration Test

Start from a previous valid generated state.

Run the new Creator.

Verify:

- valid prior discoveries preserved;
- current schema generated;
- aliases preserved;
- provenance preserved;
- Server Assets/Discovered Assets reconciled;
- Verifier passes.

---

# 97. Migration Should Not Blindly Trust Old State

Test an old record whose physical file is altered.

Expected:

```text
migration/reverification detects mismatch
```

rather than blindly preserving stale trust.

---

# 98. Migration Preservation Test

Use a valid recovered asset from an older release.

Expected:

```text
new Creator
      ↓
preserves/reconciles valid state
      ↓
Verifier PASS
```

---

# 99. Creator Rerun Idempotence Test

Run the Creator twice with no meaningful input changes.

Expected:

```text
same semantic generated state
```

Unexpected drift should be investigated.

---

# 100. Generated Manifest Determinism Test

Compare current manifests across repeated equivalent Creator runs.

Useful for detecting:

- random ordering;
- nondeterministic timestamps where not intended;
- unstable record generation;
- accidental duplicate insertion.

---

# 101. Duplicate Definition Test

Generated runtime files should not accidentally contain multiple active definitions of the same helper when only one is intended.

Source cleanup and template generation should be audited for duplicate functions.

---

# 102. Dead-Code Cleanup Test

When removing unused Creator-only functions:

- confirm exact symbols removed;
- confirm no references remain;
- confirm generated behavior unchanged;
- run full self-test.

This allows safe source simplification without runtime churn.

---

# 103. Recovery Regression Test

Every release that touches recovery logic should test:

- source selection;
- HTTPS twin;
- partial handling;
- Discovered Assets;
- Server Assets;
- error resolution;
- rerun idempotence;
- Verifier cross-check.

---

# 104. Manifest Regression Test

Every release that touches manifest logic should test:

- authentication;
- parsing;
- TOCTOU;
- write/reload;
- migration;
- partial commit;
- index regeneration.

---

# 105. Downloader Regression Test

Every release that touches download logic should test:

- missing file;
- valid existing file;
- invalid existing file;
- retry;
- partial resume;
- source change;
- final promotion;
- reporting.

---

# 106. Repeater Regression Test

Every release that touches serving logic should test:

- HTTP;
- HTTPS;
- SNI;
- host separation;
- route ownership;
- unknown request;
- embedded test routes;
- concurrent connections.

---

# 107. Certificate Regression Test

Every release that touches TLS/certificate logic should test:

- generation;
- lifetime;
- EKU;
- first install;
- current state;
- rotation;
- removal;
- cancellation;
- platform-specific privilege flow.

---

# 108. Performance Testing

Performance tests can monitor:

- Downloader throughput;
- SHA-256 scan time;
- ZIP validation time;
- startup time;
- large-file resume;
- memory use.

Performance improvements must not weaken integrity.

---

# 109. Avoid Performance “Fixes” That Remove Trust

Examples of unsafe optimization:

```text
skip SHA-256 permanently
```

or:

```text
trust existing file without validation
```

A performance change should preserve the same acceptance criteria.

---

# 110. ZIP Performance Testing

For huge ZIPs with authoritative SHA-256:

```text
hash once
```

is often preferable to:

```text
deep archive scan every run
```

A regression test can confirm this policy remains intact.

---

# 111. SHA-256 Performance Testing

Measure full scan time on representative storage.

Record:

```text
repository size
storage type
OS
Python version
elapsed time
```

This creates useful performance baselines.

---

# 112. Test Repository Isolation

Destructive tests should use:

```text
temporary directory
```

or:

```text
copied test repository
```

where possible.

Do not intentionally corrupt the only verified repository.

---

# 113. Temporary Manifest Tests

TOCTOU, malformed-manifest, and partial-commit tests should use temporary files whenever practical.

This prevents testing itself from damaging production state.

---

# 114. Backup Before Destructive Testing

Before a test that intentionally modifies trusted state:

```text
Verifier PASS
      ↓
backup
      ↓
test
```

This gives a known-good recovery point.

---

# 115. Test Artifact Preservation

For a reproduced defect, preserve:

- failing source;
- generated artifact;
- manifests;
- console log;
- test command;
- actual vs. expected result.

Once the defect is fixed and documented, temporary test artifacts can be archived or removed.

---

# 116. Test Evidence Should Be Reproducible

A strong engineering finding should be reproducible from:

```text
known initial state
+
specific command
+
specific mutation/input
=
same failure
```

This is stronger than a vague observation.

---

# 117. Source Inspection vs. Runtime Reproduction

Both are useful.

## Source inspection

Can identify a concrete consistency problem in code paths.

## Runtime reproduction

Confirms the defect actually manifests under controlled conditions.

For release-blocking findings, runtime reproduction is especially valuable when practical.

---

# 118. Targeted Control Tests

A good defect test also includes a control.

Example:

```text
bad manifest replacement → rejected
normal unchanged manifest → accepted
```

This proves the test itself is meaningful.

---

# 119. Regression Test After Fix

After correcting a defect:

```text
original reproducer
      ↓
must now PASS
```

Then run:

```text
neighboring controls
```

and:

```text
full self-test
```

A narrow fix should not break unrelated behavior.

---

# 120. Narrow Fix Principle

The project’s engineering approach favors:

```text
smallest correct fix
```

for a concrete functional/integrity defect.

Avoid unrelated code churn during a release candidate.

This makes regression review easier.

---

# 121. Release-Blocking Defect Definition

A defect can be release-blocking when it can produce:

- incorrect file acceptance;
- incorrect manifest trust;
- unsafe recovery;
- false `Fixed` state;
- broken TLS/route behavior;
- platform startup failure;
- inconsistent repository state.

Style-only or speculative concerns are not necessarily release blockers.

---

# 122. Non-Blocking Cleanup

Examples that may be safe after validation:

- dead code removal;
- unused alias removal;
- stale comment cleanup;
- redundant inactive definition removal.

Such changes still need behavior-preservation checks.

---

# 123. Avoid Test-Driven Churn

Not every hypothetical concern requires source modification.

A useful release rule is:

```text
concrete defect
      ↓
narrow fix
```

rather than:

```text
speculative hardening
      ↓
continuous churn
```

Stable working code should remain stable when no actual defect is demonstrated.

---

# 124. Test Comments and Historical Notes

Internal test comments can become stale as code evolves.

During a release review:

- search nearby comments;
- check references to older test numbers;
- remove misleading test-only notes from public runtime code where appropriate;
- preserve meaningful engineering history separately.

---

# 125. Stable Build vs. Internal Development Identifiers

The stable release identity is:

```text
Build 262
```

Internal development identifiers are engineering checkpoints rather than separate user releases. Public compatibility and release documentation should refer to the stable version/build unless a developer investigation specifically needs an internal checkpoint.

---

# 126. Release Candidate Validation

A release candidate should undergo:

```text
source review
generated artifact review
targeted regression controls
full Creator self-test
Downloader validation
Verifier validation
Repeater validation
platform checks
```

before public promotion.

---

# 127. Final Stable Release Validation

The final stable package should establish that:

- Creator source is the intended release source;
- generated tools match it;
- manifests are current;
- self-test passes;
- expected rejection tests pass;
- Downloader behaves correctly;
- Verifier passes;
- Repeater behaves correctly;
- platform helpers work.

---

# 128. Known-Good Baseline

Once all required validation passes, that repository/build can become a:

```text
known-good baseline
```

This baseline is useful for:

- backups;
- future diffs;
- upgrade testing;
- recovery tests.

---

# 129. Testing After a New Asset Recovery

After a newly discovered resource is integrated:

```text
Creator recovery
      ↓
Downloader if needed
      ↓
Verifier
      ↓
Repeater restart
      ↓
application retest
```

This is a targeted compatibility test in addition to repository verification.

---

# 130. Testing After a Backup Restore

Run at minimum:

```text
Verifier
      ↓
certificate status
      ↓
Repeater
      ↓
representative application test
```

This verifies both file integrity and runtime viability.

---

# 131. Testing After Moving the Repository

Run:

```text
Verifier
      ↓
Repeater
      ↓
known test route
```

This catches path/case/permission problems introduced by the move.

---

# 132. Testing After Python Upgrade

Record:

- Python version;
- OS;
- architecture.

Then run:

```text
compile checks
Creator self-test
Downloader control
Verifier
Repeater
```

A new interpreter can expose compatibility problems.

---

# 133. Testing After OS Upgrade

Retest platform-sensitive behavior:

- certificate trust;
- privilege flow;
- hosts setup;
- firewall;
- launcher execution;
- Python availability.

Repository bytes may remain valid even while platform integration changes.

---

# 134. Testing After Certificate Removal

Use the generated removal helper, then validate the entire first-install path.

Expected:

```text
missing/not-current
      ↓
prompt
      ↓
install
      ↓
verify
      ↓
CURRENT on rerun
```

---

# 135. Testing After Network Change

If LAN IP or DNS setup changes:

- verify hostname resolution;
- verify TCP reachability;
- verify TLS;
- verify Repeater logs;
- test application request.

---

# 136. Test Logging

Useful test logs should include:

```text
timestamp
build/version
platform
Python version
test name
expected result
actual result
PASS/FAIL
```

This makes later comparison much easier.

---

# 137. Test Naming

Use descriptive test names.

Better:

```text
Verifier rejects replaced manifest after authentication
```

than:

```text
test 12
```

Internal numerical test identifiers can still exist, but the descriptive behavior should be recorded.

---

# 138. Test PASS Criteria

A test should have explicit success criteria.

Example:

```text
Test:
Simulate Discovered Assets first-write success,
Server Assets second-write failure.

PASS:
Rerun repairs Server Assets and does not mark Error.txt fixed early.
```

Without explicit criteria, a green result can be ambiguous.

---

# 139. Test FAIL Criteria

Similarly:

```text
FAIL:
Error.txt becomes fixed while Server Assets remains missing.
```

This makes regression detection objective.

---

# 140. Release Report

A useful final release report can summarize:

```text
Creator self-test: PASS
Downloader validation: PASS
Verifier validation: PASS
Repeater validation: PASS
Platform checks: PASS
Known release blockers: none
```

Detailed internal evidence can remain in engineering notes.

---

# 141. Test Result Wording

Prefer precise terms:

```text
PASS
FAIL
REJECTED (expected)
REJECTED (unexpected)
SKIPPED
NOT APPLICABLE
```

Avoid ambiguous words such as:

```text
seems okay
```

for release validation.

---

# 142. Expected Failure vs. Unexpected Failure

A test can intentionally trigger a failure condition.

Example:

```text
certificate install canceled
```

Expected:

```text
clean failure / no false success
```

The operation failed, but the test passed because the program handled it correctly.

---

# 143. Test Independence

Where possible, one test should not rely on hidden state left by another.

Use:

- temporary directories;
- clean generated artifacts;
- reset certificate state when needed;
- explicit setup/teardown.

This improves reproducibility.

---

# 144. Test Cleanup

After destructive tests:

- remove temporary files;
- restore known-good manifests;
- regenerate if required;
- rerun Verifier.

Do not leave a production repository in an intentionally broken test state.

---

# 145. Release Artifact Integrity

A release bundle itself can also be validated.

Useful checks include:

- archive CRC;
- safe paths;
- no unintended symlinks;
- expected files present;
- generated artifacts match release source.

---

# 146. Archive Path Safety

A release ZIP should not contain entries such as:

```text
../../outside-file
```

or unsafe absolute paths.

Archive extraction should remain inside the intended destination.

---

# 147. Symlink Safety

Unexpected symlinks inside a release archive can create portability or security problems.

Release validation should confirm whether symlinks are expected.

---

# 148. Source SHA-256

For engineering/release tracking, recording the Creator source SHA-256 can identify the exact file reviewed.

This is useful when several files have similar names.

---

# 149. Generated File SHA-256

Likewise, generated artifact hashes can support:

- release comparison;
- reproducibility review;
- audit trails.

They should not be confused with Topaz model asset hashes.

---

# 150. Test Repository vs. Production Repository

Keep these concepts distinct.

## Test repository

May intentionally contain:

- corrupted file;
- partial manifest;
- invalid hash;
- fake route;
- temporary certificate state.

## Production repository

Should represent:

```text
known-good verified state
```

Do not cross-contaminate them.

---

# 151. User-Level Health Check

A normal user does not need to run the full developer test suite.

A useful health check is:

```text
1. Run Downloader
2. Run Verifier
3. Start Repeater
4. Confirm certificate CURRENT
5. Test one or more application features
```

---

# 152. Developer-Level Health Check

A developer release check should additionally include:

```text
compile
tabnanny
static analysis
generated artifact comparison
targeted regression tests
full self-test
platform tests
```

---

# 153. Self-Test Failure Response

If the self-test fails:

```text
do not promote release
```

Instead:

- preserve output;
- identify exact failing stage;
- reproduce narrowly;
- fix only confirmed defect;
- rerun targeted test;
- rerun full self-test.

---

# 154. Verifier Failure Response

If Verifier fails after all other tests pass:

```text
release/repository is not fully trusted
```

Resolve the integrity/state inconsistency first.

---

# 155. Repeater Failure Response

If repository verification passes but Repeater tests fail, the problem is in:

- serving;
- routing;
- TLS;
- certificate;
- platform integration.

Do not alter correct repository hashes to fix a server problem.

---

# 156. Platform Failure Response

If Windows passes but Linux fails, isolate the platform-specific code path.

Possible areas:

- shell script;
- sudo;
- trust store;
- path handling;
- permissions.

Do not assume common Python logic is the only cause.

---

# 157. Test Matrix

A useful release matrix can look like:

| Area | Windows | Linux | macOS |
| --- | --- | --- | --- |
| Creator generation | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Downloader | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Verifier | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Repeater HTTP | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Repeater HTTPS | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| SNI | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Certificate install | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Certificate rerun | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Removal helper | PASS / FAIL | PASS / FAIL | PASS / FAIL |
| Launcher | PASS / FAIL | PASS / FAIL | PASS / FAIL |

Use this matrix when recording current-release validation results; do not treat placeholder `PASS / FAIL` cells as completed test evidence.

---

# 158. Application Compatibility Test Matrix

Representative runtime tests can record:

```text
Application
Version
OS
Model/feature exercised
Known request or recovered request
Repository result
Repeater result
Final compatibility result
```

This information belongs primarily on:

**[Supported Applications & Versions](Supported-Applications-and-Versions)**

---

# 159. Test Coverage Categories

The project’s test coverage can be divided into:

```text
source correctness
generation correctness
file integrity
manifest integrity
recovery consistency
transport security
route correctness
platform integration
runtime compatibility
```

A release should cover all categories relevant to its changes.

---

# 160. Tests Required After Recovery Changes

At minimum:

- recovery source test;
- HTTP→HTTPS twin test;
- partial provenance test;
- partial-commit test;
- false-fixed test;
- rerun idempotence test;
- Verifier cross-manifest test.

---

# 161. Tests Required After Manifest Changes

At minimum:

- current schema load;
- index integrity;
- TOCTOU control;
- cross-manifest relationship;
- migration;
- deterministic regeneration.

---

# 162. Tests Required After Downloader Changes

At minimum:

- clean existing file;
- missing file;
- wrong hash;
- retry;
- partial resume;
- source change;
- final promotion.

---

# 163. Tests Required After Repeater Changes

At minimum:

- HTTP route;
- HTTPS route;
- HTTPS-only route;
- host separation;
- SNI;
- concurrent connection;
- unknown discovery request.

---

# 164. Tests Required After Certificate Changes

At minimum:

- generation;
- EKU;
- lifetime;
- install;
- current-state rerun;
- rotation;
- removal;
- cancellation;
- privilege ordering.

---

# 165. Tests Required After Launcher Changes

At minimum:

- clean first run;
- existing/current run;
- user declines install;
- elevation canceled;
- server startup;
- platform-specific error handling.

---

# 166. Tests Required After Dead-Code Cleanup

At minimum:

- removed symbols have no references;
- active generated templates unchanged;
- generated artifacts compare;
- full self-test passes.

---

# 167. Tests Required After Comment-Only Change

Normally:

```text
compile
generated artifact comparison
```

may be enough to establish no runtime behavior changed, depending on what the comment is embedded in.

If the comment occurs inside a generated string/template, compare the generated artifact as well.

---

# 168. Test Comments Inside Generated Templates

A comment in Creator source can still alter generated output if it lives inside an embedded template.

Therefore:

```text
comment-only source change
```

does not always mean:

```text
no artifact change
```

Generated output comparison resolves the question.

---

# 169. Test Result Retention

Keep final release evidence long enough to support:

- changelog creation;
- regression analysis;
- future release comparison.

Do not burden the public runtime directory with every test artifact.

Archive them separately.

---

# 170. Testing Principles Summary

```text
1. Compile success is only the first gate.
2. Generated artifacts must be tested.
3. Valid inputs must pass.
4. Invalid inputs must be rejected.
5. Expected REJECTED can mean test PASS.
6. Downloader and Verifier remain independent.
7. Manifest bytes checked must be the bytes used.
8. Recovery must survive partial commits safely.
9. Partials must not cross unsafe provenance boundaries.
10. HTTP and HTTPS routes must remain distinct.
11. SNI state must remain connection-local.
12. Certificate privilege flow must remain platform-correct.
13. Cross-platform behavior must be tested, not assumed.
14. Fix concrete defects narrowly.
15. Run the full self-test after targeted fixes.
```

---

# 171. Release Validation Checklist

Before declaring a stable release:

- [ ] Creator source compiles.
- [ ] Creator passes `tabnanny`.
- [ ] Generated Downloader compiles.
- [ ] Generated Verifier compiles.
- [ ] Generated Repeater compiles.
- [ ] Generated platform helpers are present.
- [ ] Static-analysis review is acceptable.
- [ ] Embedded resource tests pass.
- [ ] Expected rejection tests pass.
- [ ] Manifest/database tests pass.
- [ ] Downloader valid-file test passes.
- [ ] Downloader repair test passes.
- [ ] Downloader retry test passes.
- [ ] partial-file tests pass.
- [ ] Verifier valid-repository test passes.
- [ ] Verifier wrong-hash test passes.
- [ ] Manifest TOCTOU test passes.
- [ ] cross-manifest test passes.
- [ ] recovery atomicity test passes.
- [ ] false-fixed regression test passes.
- [ ] recovery rerun/idempotence test passes.
- [ ] HTTP→HTTPS twin test passes.
- [ ] HTTP/HTTPS route ownership test passes.
- [ ] SNI tests pass.
- [ ] certificate generation test passes.
- [ ] certificate install/rerun test passes.
- [ ] platform launcher tests pass.
- [ ] full Creator self-test passes.
- [ ] representative application tests pass.
- [ ] no known release-blocking defect remains.

---

# 172. Post-Release Validation Checklist

After installing the stable release on a normal repository:

- [ ] Run Creator.
- [ ] Review migration/recovery output.
- [ ] Run Downloader.
- [ ] Run Verifier.
- [ ] Confirm certificate state.
- [ ] Start Repeater.
- [ ] Test representative applications.
- [ ] Back up verified state.

---

# 173. Regression Test Checklist After a Fix

For each concrete fix:

- [ ] reproduce old failure first;
- [ ] apply narrow fix;
- [ ] rerun original reproducer;
- [ ] run a valid control case;
- [ ] run neighboring behavior tests;
- [ ] compare generated artifacts if applicable;
- [ ] run full self-test;
- [ ] run Verifier;
- [ ] confirm no unrelated behavior changed.

---

# 174. Test Failure Reporting Template

A useful internal report can follow:

```text
Test:
Expected:
Actual:
Result:
Platform:
Python:
Creator build:
Generated artifact:
Repository state:
Relevant hashes:
Relevant manifest state:
Reproduction steps:
Control result:
```

This keeps findings concrete.

---

# 175. Final Health Model

A fully healthy release/repository state is:

```text
Creator generation: PASS
      +
Generated artifacts: PASS
      +
Downloader: PASS
      +
Verifier: PASS
      +
Repeater/TLS: PASS
      +
Platform integration: PASS
      +
Application test: PASS
```

The exact application coverage can expand over time, but the internal integrity chain should remain clean.

---

# 176. Where to Go Next

The next page documents limitations, boundaries, unsupported assumptions, and cases where the project intentionally does not claim full coverage:

**[17. Known Limitations](Known-Limitations)**

Related pages:

- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Troubleshooting](Troubleshooting)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[15. Troubleshooting](Troubleshooting)**

## Next Page

**[17. Known Limitations](Known-Limitations)**