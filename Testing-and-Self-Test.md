# Testing & Self-Test

> The **Testing & Self-Test** system validates the **Topaz Offline Download Server** at multiple layers: Creator generation, generated artifacts, frozen/dynamic manifests, Downloader behavior, Verifier behavior, route ownership, recovery, local HTTPS code, platform launchers, and deterministic regeneration.

The goal is not merely to prove that valid input succeeds.

The project must also prove that invalid, inconsistent, substituted, unsafe, or incomplete state is **rejected correctly**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

This page documents the public testing model for the current implementation.

Internal development checkpoint names are intentionally omitted.

---

# 2. Testing Philosophy

A trustworthy release is not established by one successful command.

For example:

```text
Creator compiles
      ≠
generated package is correct
```

```text
Downloader completes
      ≠
repository is verified
```

```text
Repeater starts
      ≠
route ownership is correct
```

A stronger model is:

```text
source validation
      ↓
generated artifact validation
      ↓
Creator self-test
      ↓
Downloader validation
      ↓
Verifier validation
      ↓
Repeater / route / TLS validation
      ↓
platform validation
      ↓
representative application test
```

---

# 3. Positive and Negative Testing

The test strategy includes both:

```text
positive tests
```

and:

```text
negative tests
```

A positive test proves valid state is accepted.

A negative test proves invalid state is rejected.

Both are required.

---

# 4. Expected REJECTED Behavior

An expected rejection is a successful test result.

Example:

```text
known-invalid file
      ↓
integrity check
      ↓
REJECTED
      ↓
test PASS
```

`REJECTED` does not automatically mean the project test failed.

The expected outcome determines whether the test passed.

---

# 5. REJECTED vs. FAILED

These terms describe different layers.

```text
REJECTED
=
invalid test state was correctly refused
```

```text
FAILED
=
the test did not produce the expected behavior
```

Example:

```text
Expected: REJECTED
Actual:   REJECTED
Result:   PASS
```

versus:

```text
Expected: REJECTED
Actual:   ACCEPTED
Result:   FAIL
```

---

# 6. Why Negative Tests Matter

A system that only proves:

```text
good data works
```

can still contain a defect where:

```text
bad data also works
```

Negative testing exercises the actual trust boundaries.

Examples include:

- wrong SHA-256;
- same-size wrong bytes;
- stale or replaced manifest;
- invalid route owner;
- unsafe filesystem substitution;
- malformed dynamic state;
- incorrect recovery closure;
- untrusted partial reuse;
- invalid certificate state.

---

# 7. Running the Creator Self-Test

From the parent project directory:

## Windows

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(262).py" --self-test
```

## Linux / macOS

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(262).py" --self-test
```

The self-test is intended for development/release validation rather than ordinary installation.

---

# 8. Consolidated Self-Test Categories

The current Creator reports nine top-level regression categories:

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

Each category contains multiple targeted checks.

---

# 9. Self-Test Does Not Modify the Trust Store

The consolidated self-test validates certificate-generation and helper logic without performing live certificate trust-store installation/removal.

That is important because a release regression test should not silently mutate system trust merely to test certificate code.

Live trust-store behavior remains a separate platform integration test.

---

# 10. Manifest / Database Category

This category validates the frozen and generated inventory relationships.

It covers behavior such as:

- embedded manifest parsing;
- expected schemas;
- manifest/index relationships;
- aggregate counts;
- logical/physical relationships;
- payload checksums;
- deterministic inventory generation;
- invalid manifest rejection.

The exact tests can evolve while the category remains the same.

---

# 11. Frozen Manifest Authentication

The release tests should establish that:

```text
Manifest Index
      ↓
expected frozen snapshots
      ↓
expected snapshot bytes
      ↓
valid records
```

remain consistent.

A parseable JSON file is not sufficient.

---

# 12. Check/Use Manifest Replacement

A critical negative control is the manifest replacement boundary.

Unsafe behavior would be:

```text
authenticate manifest A
      ↓
replace pathname with manifest B
      ↓
parse B
      ↓
accept B under A's validation
```

Testing must confirm that the bytes authenticated are the bytes actually parsed/used.

---

# 13. Install-Selection Testing

Current selection testing should confirm:

- complete frozen inventory remains authenticated;
- Raw Models stays mandatory;
- mandatory dynamic state cannot be disabled;
- selected optional frozen groups resolve correctly;
- the current Video selection does not choose both 1.6.1 and 1.7.0 simultaneously;
- missing selection state falls back safely for backward compatibility;
- unsafe selection-file paths are rejected.

---

# 14. Selection Is Not a Trust Bypass

A useful regression invariant is:

```text
unselected
      ≠
unvalidated frozen metadata
```

The test suite should continue to prove that installation selection changes active physical requirements without weakening frozen manifest trust.

---

# 15. Route Ownership Category

Route tests verify that the Repeater serves only explicit owners.

Important dimensions include:

```text
scheme
hostname
path
canonical case
asset mapping
```

A physical file under `Mirror/` does not automatically create route ownership.

---

# 16. Ordinary Model Route Protocol Tests

Current ordinary exact known model routes are locally dual-protocol.

Testing should confirm:

```text
same known host/path
      ↓
HTTP owner
+
HTTPS owner
```

for the generated ordinary model-route set.

This local behavior must not alter upstream acquisition policy.

---

# 17. Special HTTPS-Only Route Tests

The deterministic probe/support routes remain exact HTTPS-only routes.

Negative controls should confirm rejection for:

- HTTP downgrade;
- wrong hostname;
- alternate-case path;
- non-owner authority.

These are expected rejections.

---

# 18. Case-Sensitivity Route Tests

Even on filesystems that are normally case-insensitive, route ownership must remain canonical.

A route test should confirm that changing path case does not create an unintended alias.

---

# 19. Non-Owner Host Tests

Known physical paths must not become available from every known host.

A route-owner test should verify:

```text
known path
+
wrong host
=
404 / denied ownership
```

unless an explicit alias relationship exists.

---

# 20. Unlisted Mirror File Tests

An important server invariant is:

```text
file physically exists under Mirror
      ≠
file automatically served
```

Testing should include an unlisted physical file and confirm that it remains inaccessible through ordinary server routes.

---

# 21. SNI Isolation Tests

HTTPS route authority depends on connection-local SNI state.

Regression testing should confirm that:

```text
TLS socket A / host A
```

cannot cause:

```text
socket B
```

to inherit host A's authority.

A concurrent HTTP connection must not inherit TLS/SNI state merely because network tuple details happen to overlap.

---

# 22. HTTP / Range Behavior Category

This category validates application-facing HTTP semantics.

Current owned-file behavior includes:

```text
GET
HEAD
single byte ranges
```

with the correct status/headers for valid and invalid requests.

---

# 23. Full GET Test

For a normal owned file:

```text
GET
      ↓
200
      ↓
full body
```

The returned byte count must correspond to the current physical file.

---

# 24. HEAD Test

For a normal owned file:

```text
HEAD
      ↓
same applicable response headers
      ↓
no body
```

This ensures applications can inspect metadata without forcing content transfer.

---

# 25. Satisfiable Range Test

A valid single range should produce:

```text
206 Partial Content
```

with a correct:

```text
Content-Range
```

and the requested byte sequence.

---

# 26. HEAD Range Test

A ranged HEAD request should return the appropriate `206` range headers without transmitting the body.

This keeps GET and HEAD semantics consistent.

---

# 27. Unsatisfiable Range Test

An invalid/unsatisfiable byte range should produce:

```text
416 Requested Range Not Satisfiable
```

with:

```text
Content-Range: bytes */<size>
```

rather than silently returning unrelated/full content.

---

# 28. Recovery Category

Recovery tests validate the complete transition from unresolved observation to durable trusted state.

The important rule is:

```text
Found
≠
Fixed
```

---

# 29. Error.txt Parsing Tests

Recovery tests should confirm that Error.txt processing:

- reads only eligible unresolved URL entries;
- deduplicates exact requests;
- preserves unrelated diagnostics;
- rejects malformed or oversized input;
- does not promote arbitrary text into recovery authority.

---

# 30. Recovery Authorization Tests

A recognized Topaz hostname does not automatically mean every unknown request is recoverable.

Tests should exercise:

- approved static/model paths;
- blocked API/telemetry paths;
- unsafe URL forms;
- wrong-owner known routes;
- unsupported resource classes.

---

# 31. Wrong-Owner Route Recovery Test

For a known frozen path requested through an invalid owner:

```text
request
      ↓
route relationship rejected
      ↓
REPORTED-REJECTED
```

The test passes only if no discovered alias is created to legitimize the wrong owner.

---

# 32. Hosts-File Feedback Test

Upstream acquisition must not loop back into the local Repeater.

Regression testing should verify that an active hosts-file override causes download/recovery to block visibly rather than accepting local replay bytes as upstream recovery.

---

# 33. HTTP Observation / HTTPS Recovery Test

A first-time HTTP-facing runtime observation can be preserved as application identity while the actual acquisition is performed using the approved HTTPS twin.

Testing should confirm:

```text
observed HTTP
      ↓
HTTPS acquisition
      ↓
no plaintext trust bootstrap
```

---

# 34. HTTPS Twin Failure Test

If a first-time HTTP discovery cannot establish the approved HTTPS twin:

```text
request remains unresolved
```

The correct test result is not to fall back to arbitrary plaintext bytes.

---

# 35. Redirect Policy Test

Downloader/recovery redirects should remain within the allowed protocol/source policy.

A redirect that violates the current trust relationship must be rejected rather than followed simply because the transfer tool supports it.

---

# 36. Existing-File Alias Verification Test

When a new URL is proposed for an existing trusted recovered destination:

```text
download isolated candidate
      ↓
compare candidate with existing destination
```

Testing should confirm:

- matching bytes permit provenance expansion;
- differing bytes preserve the existing trusted destination;
- differing bytes do not become an alias.

---

# 37. Partial Recovery Commit Test

Recovery persistence spans multiple files.

A regression test should simulate cases such as:

```text
Discovered Assets commit succeeds
Server Assets commit fails
```

The next Creator run must reconcile the missing side rather than falsely marking Error.txt fixed.

---

# 38. Report-Closure Ordering Test

A recovery should not become:

```text
REPORTED-FIXED
```

until required persistent state is durable.

Testing should verify ordering such as:

```text
physical recovery
      ↓
provenance/discovered state
      ↓
Server Assets where required
      ↓
Error.txt closure
```

---

# 39. Report-Update Failure Test

If durable recovery state succeeds but the Error.txt update fails:

```text
keep durable state
+
leave report unresolved
```

The next run should reconcile/close the report without requiring needless redownload.

---

# 40. Cancellation During Final Commit

A targeted test should confirm that Ctrl+C during the narrow final recovery commit does not leave avoidable half-committed persistent state.

The completed durable commit can finish before the pending cancellation is re-raised.

---

# 41. Partial-Download Tests

Partials are a major integrity boundary.

Tests should cover:

- fresh exclusive creation;
- regular-file requirement;
- link-like path rejection;
- hard-link rejection where exclusive ownership is required;
- safe resume;
- oversized partial cleanup;
- stalled resume restart;
- full-size partial validation;
- final promotion.

---

# 42. Authenticated Hashless Resume Tests

Current recovery supports cross-run hashless resume only when retained bytes are bound to authenticated recovery checkpoint state.

Tests should confirm:

- valid checkpoint can resume;
- source mismatch invalidates checkpoint;
- range/remote-object mismatch restarts from zero;
- legacy/unbound partial is not trusted.

---

# 43. Write-Time Transfer Budget Tests

Both generated Downloader acquisition and Creator recovery enforce write-time byte limits.

A regression test intentionally produces more data than the allowed budget and confirms the child transfer is stopped at the boundary rather than being allowed to grow indefinitely.

---

# 44. Filesystem Substitution Tests

The current suite should continue testing object-identity races around:

- partial creation;
- transfer;
- validation;
- promotion;
- cleanup;
- report mutation.

The invariant is:

```text
validated path earlier
      ≠
permission to trust any later object at that pathname
```

---

# 45. Pre-Promotion Substitution Test

One negative control replaces the partial after SHA validation but before promotion.

Expected result:

```text
substitution detected
      ↓
candidate not installed
      ↓
test PASS
```

The test fails if substituted bytes become the destination.

---

# 46. Post-Promotion Substitution Test

Another negative control substitutes installed bytes immediately after managed promotion.

Expected result:

```text
post-install validation rejects changed bytes
```

The report must not become successful merely because the pre-promotion candidate had once passed.

---

# 47. Identity-Aware Cleanup Test

Cleanup tests should confirm the program does not delete an unexpected replacement object merely because it now occupies the same pathname as a failed managed partial/candidate.

Failing closed is preferable to deleting unrelated data.

---

# 48. Embedded Assets Category

The Creator contains deterministic embedded support/test resources.

Tests validate:

- expected bytes;
- expected size;
- expected SHA-256;
- generated destination;
- route ownership where applicable.

Embedded content must remain deterministic across regeneration.

---

# 49. Server Assets Category

Server Assets tests verify:

- schema;
- payload checksum;
- count;
- explicit server-visible ownership;
- interaction with stronger frozen/discovered ownership;
- recovery reconciliation.

Server Assets does not authorize a file merely because it physically exists.

---

# 50. Discovery Partition Tests

A physical path must not silently belong to both:

```text
Discovered Inventory
```

and:

```text
Discovered Assets
```

Regression testing should preserve the classification boundary.

---

# 51. Stronger-Owner Promotion Tests

If a formerly discovered path becomes part of stronger current frozen/base state, testing should confirm stale dynamic ownership is removed or reconciled instead of overriding the new owner.

---

# 52. Generated Programs Category

The Creator tests the actual programs it emits:

```text
Topaz_Offline_Download_Creator_Downloader.py
Topaz_Offline_Download_Creator_SHA256_Verifier.py
Topaz_Offline_Download_Creator_Server_Repeater.py
```

Testing generated output is necessary because:

```text
Creator source compiles
      ≠
generated Python compiles
```

---

# 53. Generated Program Syntax

Generated programs should be parsed/compiled during release validation.

This catches:

- broken templates;
- quoting errors;
- generated indentation errors;
- missing substitutions;
- invalid generated Python.

---

# 54. Generated Program Validation Modes

Release validation should also exercise supported metadata/preflight modes, including:

```text
Downloader --validate-only
Verifier --validate-only
```

These check generated configuration/manifests without substituting for the full runtime scan.

---

# 55. Launcher Integrity Tests

Generated platform launchers include expected SHA-256 values for the generated Downloader, Verifier, and Repeater.

Testing should confirm:

- authentic generated program is accepted;
- altered generated program is rejected;
- one program cannot be replaced with a stale/mismatched release copy silently.

---

# 56. Transfer-Tool Isolation Tests

Generated Downloader behavior should be checked for transfer-config isolation:

```text
curl -q
wget --no-config --no-netrc
```

This guards against a user's local transfer configuration silently changing integrity-sensitive acquisition semantics.

---

# 57. Certificate Code Category

Certificate tests must model the current two-tier design:

```text
Topaz Offline Root CA
      ↓ signs
server leaf
```

The Root CA and leaf have different roles and different lifetimes.

---

# 58. Root CA Policy Test

Current Root CA policy:

```text
validity:       4 hours
renewal window: 31 minutes
```

Testing should reject a current active CA that does not satisfy the expected CA role, key/certificate relationship, identity, or lifetime policy.

---

# 59. Server Leaf Policy Test

Current server leaf policy:

```text
validity:       30 minutes
renewal window: 5 minutes
```

Testing should confirm:

- leaf is not a CA;
- issuer is the managed Root CA;
- chain validates;
- key and certificate match;
- server-authentication usage is valid;
- required SAN hostnames are present.

---

# 60. Root CA vs. Leaf Trust Test

A core certificate invariant is:

```text
public Root CA
=
client trust anchor
```

while:

```text
server leaf
=
rotating endpoint certificate
```

The leaf must not be installed as the trusted root.

---

# 61. Root CA Rollover Tests

Certificate-code testing should cover:

- valid current CA reuse;
- safe CA rollover;
- preservation of authenticated public historical CAs;
- refusal to lose cleanup provenance when old state cannot be authenticated;
- regeneration of Client-CA package state.

---

# 62. Certificate Removal Identity Tests

Removal helpers must not delete unrelated certificates by display name alone.

Testing should preserve the identity relationship:

```text
SHA-1
=
locate expected store entry
```

```text
SHA-256
=
verify expected certificate bytes
```

before managed removal.

---

# 63. Private-Key Permission Tests

Platform-sensitive certificate testing should verify restrictive private-key handling.

Examples include:

- Unix private key as regular non-link file with mode `0600`;
- Windows private-key ACL restricted to the appropriate user context;
- unsafe replacement/link conditions rejected.

---

# 64. Linux Trust-Anchor Safety Tests

Linux helper tests should reject:

- symlink trust-anchor destination;
- non-file trust-anchor destination;
- unauthenticated existing certificate bytes.

Successful install should verify the installed Root CA bytes and refresh the supported system trust store.

---

# 65. Certificate Self-Test vs. Live Platform Test

The Creator self-test validates certificate **code paths and generated helpers**.

It does not replace a real platform test of:

```text
prompt
      ↓
elevation
      ↓
trust-store install
      ↓
HTTPS validation
      ↓
removal / reinstallation
```

Those operations are intentionally separated.

---

# 66. Determinism Category

Determinism testing checks that repeated generation from unchanged trusted inputs does not silently mutate authoritative/generated state.

Relevant state can include:

- frozen V2 manifests;
- Manifest Index;
- Server Assets;
- generated programs;
- selected deterministic artifacts.

Unexpected drift is a release concern.

---

# 67. Why Determinism Matters

Without deterministic generation:

```text
same source
+
same preserved inputs
```

could produce unexplained different output.

That makes:

- code review;
- hashing;
- backup comparison;
- regression diagnosis;

much harder.

Determinism turns unexplained output drift into visible evidence.

---

# 68. Static Analysis

Static analysis is useful but separate from runtime correctness.

Tools such as Pylint can identify:

- unreachable/dead code;
- suspicious variable use;
- refactor candidates;
- portability warnings;
- style problems.

A higher lint score is not itself a reason to change stable behavior.

Concrete correctness/integrity findings take priority over score chasing.

---

# 69. Compile and Parser Checks

Useful release checks include:

```text
Python compile
tabnanny / indentation validation
generated Python compilation
```

These are necessary but not sufficient.

Passing them proves syntax/structure, not full functional correctness.

---

# 70. Platform Validation

Release validation should cover:

```text
Windows
Linux
macOS
```

where practical.

Platform-sensitive areas include:

- Python invocation;
- generated launcher execution;
- certificate trust integration;
- elevation/authorization;
- hosts-file setup;
- path semantics;
- executable permissions;
- private-key permissions.

---

# 71. Windows Validation

Useful Windows checks include:

- Creator invocation with quoted parentheses;
- generated `.bat` launcher;
- Python launcher selection;
- local-machine Root CA install/remove;
- UAC cancellation behavior;
- hosts-file setup;
- generated-program hash checks;
- Repeater startup.

---

# 72. Linux Validation

Useful Linux checks include:

- `python3`;
- generated `.sh` launcher;
- normal-user startup;
- sudo only after consent/when required;
- supported trust-store family detection;
- trust-anchor permissions;
- private-key mode;
- Repeater running non-root.

---

# 73. macOS Validation

Useful macOS checks include:

- `python3`;
- generated `.command` launcher;
- System keychain Root CA integration;
- authorization flow;
- hosts setup;
- Repeater startup;
- removal/reinstallation.

---

# 74. Application-Facing Runtime Test

Repository validation should eventually be followed by a representative application request.

A good runtime check confirms:

```text
hostname resolves locally
      ↓
TLS / HTTP connection succeeds
      ↓
correct route owner selected
      ↓
correct local bytes served
      ↓
application accepts resource
```

This tests behavior beyond filesystem integrity.

---

# 75. New Recovery Regression Test

After integrating a newly discovered resource:

```text
Creator recovery
      ↓
Downloader if required
      ↓
full Verifier
      ↓
restart Repeater
      ↓
retest application feature
```

A recovery test is not complete at “download succeeded.”

---

# 76. Backup Restore Test

After restoring a backup:

```text
run current/matching Creator
      ↓
reconcile
      ↓
Downloader if required
      ↓
Verifier PASS
      ↓
certificate/network check
      ↓
Repeater test
```

This verifies both preserved bytes and regenerated runtime state.

---

# 77. Repository Move Test

After moving the project to another filesystem/path, retest:

- Creator path derivation;
- Verifier;
- permissions;
- case sensitivity;
- generated launcher paths;
- Repeater route access.

The current hierarchy is:

```text
<ProjectRoot>/
├── Creator
└── TopazServer/
```

---

# 78. Python Upgrade Test

After changing Python versions, record:

- Python version;
- OS;
- architecture.

Then run:

```text
compile checks
Creator self-test
Downloader validation
Verifier
Repeater
```

The current requirement is Python 3.10 or newer.

---

# 79. OS Upgrade Test

After an operating-system upgrade, prioritize retesting:

- certificate trust;
- privilege flow;
- hosts/network setup;
- firewall behavior;
- launcher execution;
- Python availability;
- filesystem semantics.

Repository bytes can remain valid while platform integration changes.

---

# 80. Test Logging

Useful test evidence records:

```text
timestamp
version/build
platform
Python version
test description
expected result
actual result
PASS / FAIL / expected rejection
```

The descriptive behavior matters more than an internal sequence number.

---

# 81. Descriptive Test Names

Prefer:

```text
Verifier rejects manifest replaced after authentication
```

over an unexplained numeric label.

Public documentation should describe the invariant being tested.

---

# 82. Explicit PASS Criteria

A targeted regression should state what success means.

Example:

```text
Setup:
Discovered Assets write succeeds.
Server Assets write fails.

PASS:
Next Creator run restores compatible Server Assets
without prematurely marking Error.txt fixed.
```

---

# 83. Explicit FAIL Criteria

The same test should define the failure condition.

Example:

```text
FAIL:
Error.txt becomes REPORTED-FIXED
while required Server Assets state is still missing.
```

Objective criteria prevent ambiguous “looks okay” results.

---

# 84. Test Independence

Where practical, targeted tests should use:

- temporary directories;
- isolated generated artifacts;
- explicit setup;
- explicit teardown;
- controlled network stubs;
- controlled filesystem substitution.

One test should not silently depend on hidden residue from another.

---

# 85. Destructive-Test Cleanup

After an intentionally destructive test:

- remove temporary state;
- restore/regenerate manifests as appropriate;
- regenerate generated programs when needed;
- rerun the full Verifier.

Do not leave the production preservation tree in a deliberately damaged test state.

---

# 86. Release Artifact Validation

The release bundle itself can be checked for:

- archive CRC;
- safe extraction paths;
- absence of unintended symlinks;
- expected files;
- generated-artifact consistency;
- exact reviewed Creator identity.

This is distinct from repository model-file verification.

---

# 87. Source and Generated SHA-256

For engineering audit work, SHA-256 of the Creator and generated artifacts can identify the exact bytes reviewed.

This is useful for:

- reproducibility;
- diff review;
- audit evidence;
- avoiding confusion among similarly named local copies.

These engineering hashes should not be confused with model-inventory authority.

---

# 88. Release-Blocking Findings

A release-blocking test finding should be concrete.

Examples:

- incorrect file acceptance;
- incorrect manifest trust;
- route-owner escape;
- unsafe filesystem mutation;
- incomplete recovery falsely marked Fixed;
- broken generated program;
- incorrect TLS/certificate behavior;
- platform startup failure;
- inconsistent persistent state.

---

# 89. Non-Blocking Cleanup

Examples that can be non-blocking after validation:

- dead code;
- stale comments;
- harmless naming cleanup;
- lint-only refactor opportunity;
- redundant inactive branch.

Stable working code should not be churned merely because another stylistic cleanup is possible.

---

# 90. Regression Fix Rule

A useful engineering rule is:

```text
concrete defect
      ↓
narrow fix
      ↓
targeted regression
      ↓
full validation
```

rather than:

```text
speculative concern
      ↓
broad refactor
      ↓
new uncertainty
```

---

# 91. Final Release Validation

Before treating a package as the stable baseline, establish that:

- intended Creator source is being used;
- generated tools match it;
- frozen/dynamic manifests are valid;
- consolidated self-test passes;
- expected rejection cases reject;
- Downloader validation passes;
- full Verifier passes;
- Repeater route behavior passes;
- certificate code passes;
- platform launchers/helpers behave correctly.

---

# 92. Known-Good Baseline

Once required validation succeeds, the state can become a known-good baseline for:

- backups;
- later diffs;
- upgrade testing;
- recovery testing;
- regression comparison.

---

# 93. Trusted Backup Point

The preferred backup checkpoint remains:

```text
Downloader complete
        ↓
Verifier PASS
        ↓
server test PASS
        ↓
no unresolved recovery state
        ↓
backup
```

A self-test PASS by itself does not replace repository verification or runtime testing.

---

# 94. Interpreting a Clean Self-Test

A clean consolidated self-test means:

> the current Creator's built-in regression checks behaved as expected under the tested environment.

It does not prove:

- every hardware/filesystem combination;
- every future Topaz version;
- every external network condition;
- every application feature;
- every possible concurrency race.

Those boundaries remain covered by targeted/platform/runtime testing.

---

# 95. Testing Responsibility Summary

| Area | Primary validation |
| --- | --- |
| **Creator source** | Compile/static review/self-test |
| **Manifest / Database** | Frozen/dynamic schema, checksums, identity, consistency |
| **Route Ownership** | Exact host/path/scheme authority and deny-by-default behavior |
| **HTTP / Range** | GET/HEAD/range/status/header behavior |
| **Recovery** | Authorization, HTTPS acquisition, provenance, reconciliation, report closure |
| **Filesystem safety** | Descriptor/object identity, links, promotion, cleanup |
| **Embedded Assets** | Deterministic bytes/size/hash/placement |
| **Server Assets** | Explicit server-visible ownership and payload consistency |
| **Generated Programs** | Syntax, validation modes, launcher hash checks |
| **Certificate Code** | Root CA, leaf, chain, helpers, rollover/removal identity |
| **Determinism** | Stable output under unchanged trusted inputs |
| **Verifier** | Independent final repository validation |
| **Platform integration** | Launchers, trust store, privilege flow, hosts setup |
| **Application runtime** | Real local request/response compatibility |

---

# 96. Where to Go Next

The next page documents boundaries and non-goals that remain even when all current validation passes:

**[17. Known Limitations](Known-Limitations)**

Related pages:

- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Troubleshooting](Troubleshooting)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[15. Troubleshooting](Troubleshooting)**

## Next Page

**[17. Known Limitations](Known-Limitations)**
