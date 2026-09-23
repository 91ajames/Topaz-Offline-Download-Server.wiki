# Developer / Engineering Notes

> This page documents the engineering methodology, design invariants, defect classes, review standards, and release practices behind the **Topaz Offline Download Server**.

It is intentionally more technical than the operational pages.

Internal development checkpoint names are not part of the public wiki. Engineering history is organized here by the problem being solved rather than by temporary test labels.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

This is the engineering baseline described by the current wiki.

---

# 2. Engineering Goal

The project is not merely a downloader.

It must preserve:

```text
asset identity
+
physical byte integrity
+
manifest integrity
+
provenance
+
route ownership
+
local HTTPS behavior
+
recovery state
+
cross-platform portability
```

A change is therefore evaluated against the entire trust model, not only whether a file can be downloaded or an application appears to run.

---

# 3. Release Engineering Principle

The project follows a conservative late-release rule:

> **Change stable release-candidate code only when a concrete functional, integrity, security, availability, or portability defect has been established.**

Before changing source, answer:

```text
What actual defect exists?
How is it established or reproduced?
What is the smallest correct fix?
What neighboring behavior must remain unchanged?
```

Style-only cleanup, speculative hardening, or score-driven refactoring does not automatically justify another source revision.

---

# 4. Narrow-Fix Workflow

Preferred sequence:

```text
concrete finding
      ↓
source proof or safe reproducer
      ↓
smallest correct change
      ↓
targeted regression
      ↓
valid control
      ↓
neighboring tests
      ↓
full self-test
      ↓
generated-artifact comparison
```

The objective is to improve correctness without destabilizing unrelated behavior.

---

# 5. Current Project Layout

The Creator source lives in the parent project directory:

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator-7.0.3(262).py
└── TopazServer/
```

The generated runtime package is built beneath:

```text
<ProjectRoot>/TopazServer/
```

This distinction matters during source review because the Creator is the generator while `TopazServer/` is generated/runtime state.

---

# 6. Matched Generated Release Set

The Creator produces a coordinated set including:

```text
TopazServer/Config/
├── Topaz_Offline_Download_Creator_Downloader.py
├── Topaz_Offline_Download_Creator_SHA256_Verifier.py
├── Topaz_Offline_Download_Creator_Server_Repeater.py
└── platform launchers
```

plus:

- manifests;
- installation-selection state;
- certificate helpers;
- Client-CA helpers;
- embedded resources;
- route data;
- recovery support state.

These artifacts must be reviewed as one generated system.

---

# 7. Generated Code Is First-Class Code

A valid Creator does not prove that its generated Python is valid.

Engineering review therefore covers:

```text
Creator source
      ↓
generated Downloader
generated Verifier
generated Repeater
generated launchers
generated manifests
generated helpers
```

A source template defect can exist even when the Creator itself compiles.

---

# 8. Source Layer vs. Generated Source Layer

The Creator contains both:

```text
functions executed by the Creator
```

and:

```text
Python source text embedded for generated programs
```

Two similarly named functions can legitimately exist at different layers.

Before declaring a duplicate or missing function, determine whether it belongs to:

```text
Creator runtime namespace
```

or:

```text
generated Downloader / Verifier / Repeater source
```

This distinction prevents false-positive cleanup.

---

# 9. Generated Artifact Comparison

For narrow revisions, generated outputs are compared before and after the source change.

This answers:

```text
Did the source change alter runtime behavior?
```

Artifact comparison is especially useful for:

- dead-code removal;
- comment cleanup inside templates;
- presentation-only output changes;
- duplicate-definition cleanup;
- help-text changes;
- refactoring.

---

# 10. False-Positive Review Discipline

Suspicious-looking code is not automatically defective.

Examples requiring context include:

- platform-specific `os` members reported by static analysis;
- similarly named functions at different generator layers;
- deliberate logical aliases;
- multiple logical routes sharing one physical file;
- complexity warnings around explicit trust logic.

A finding should identify a concrete failure consequence before working code is changed.

---

# 11. Trust Invariants

Several invariants guide all engineering work.

```text
file exists
≠
file is valid
```

```text
same size
≠
same bytes
```

```text
same filename
≠
same asset
```

```text
file recovered
≠
recovery complete
```

```text
parseable JSON
≠
trusted manifest
```

```text
Found
≠
Fixed
```

```text
physical file exists
≠
route is authorized
```

---

# 12. SHA-256 Claim Boundary

For authoritative inventory:

```text
expected SHA-256 match
=
current bytes match the reference digest
```

That is byte-identity/integrity evidence.

It is not independently a digital signature or proof of publisher authorship.

Documentation and engineering reports should preserve that distinction.

---

# 13. Downloader / Verifier Separation

The project deliberately separates:

```text
Downloader
=
acquire / repair / install
```

from:

```text
Verifier
=
independently inspect / compare / report
```

Both are generated from the same Creator, so this is not a separate software supply chain.

It is still an important operational separation between mutation and confirmation.

---

# 14. Frozen Manifest Trust Chain

The frozen inventory trust chain is conceptually:

```text
Manifest Index
      ↓
expected frozen snapshot identity
      ↓
authenticated snapshot bytes
      ↓
parsed trusted records
      ↓
expected physical metadata
      ↓
size / SHA-256 verification
```

The Manifest Index anchors the frozen snapshot set.

---

# 15. Dynamic Manifest Trust Is Separate

Mutable runtime state includes:

```text
Discovered Inventory
Discovered Assets
Server Assets
```

These are not made immutable by the Manifest Index.

They use their own:

- schema/version rules;
- canonical payload checksums;
- count validation;
- path policy;
- provenance policy;
- cross-manifest consistency.

This frozen/dynamic separation is a core Build 262 architectural rule.

---

# 16. Manifest TOCTOU Defect Class

The critical question is:

> Can the program authenticate one manifest byte sequence and later parse a different sequence from the same pathname?

Unsafe sequence:

```text
authenticate manifest A
      ↓
path replaced
      ↓
parse manifest B
      ↓
trust B under A's authentication
```

That breaks the trust boundary.

---

# 17. Authenticated-Byte Loading Invariant

Correct property:

```text
bytes authenticated
      =
bytes parsed
```

The implementation can evolve, but the invariant must remain.

Reopening an independently mutable pathname after authentication requires equivalent protection.

---

# 18. Why Manifest TOCTOU Matters

The race is relevant even without a hostile attacker.

Possible triggers include:

- Creator regeneration;
- cloud synchronization;
- another process;
- manual edits;
- filesystem replacement;
- backup/restore tooling.

It is both a security and state-consistency problem.

---

# 19. Manifest TOCTOU Regression Standard

A strong control uses:

```text
Manifest A:
expected trusted bytes

Manifest B:
different but internally valid bytes
```

Then:

```text
authenticate A
      ↓
replace path with B
      ↓
continue load
```

Correct result:

```text
B is not accepted under A's authentication
```

A matching valid-control case must also pass.

---

# 20. Installation Selection Architecture

Build 262 introduced persistent application/version selection.

The engineering model is:

```text
authenticate complete frozen inventory
      ↓
validate saved selection
      ↓
derive active selected physical requirements
```

Selection is not permission to ignore malformed frozen inventory.

---

# 21. Mandatory Selection State

Current selection keeps:

```text
Raw Models
```

mandatory.

Dynamic state remains required for:

```text
Error recovery
Discovered Inventory
Discovered Assets
```

These are project-state requirements rather than optional application groups.

---

# 22. Current Video Selection

The normal current Video profile selects:

```text
Video 1.6.1
```

or:

```text
Video 1.7.0
```

not both simultaneously.

Video 1.6.1 carries its associated supplemental package relationships.

---

# 23. Selection Backward Compatibility

If the selection file is absent, generated runtime tools retain the historical full-install fallback.

This is safer than interpreting a missing new-format profile as:

```text
nothing required
```

The Creator should normally regenerate an explicit current selection.

---

# 24. Selection and Repair State

A repair request belongs to a particular active physical requirement set.

If the install profile changes, stale repair state may no longer be valid for the new selection.

The Creator therefore reconciles or clears inapplicable repair state rather than blindly reusing it.

---

# 25. Recovery Is a State Machine

Dynamic recovery is not just:

```text
download missing URL
```

It can involve:

```text
runtime observation
      ↓
authorization
      ↓
source selection
      ↓
safe acquisition
      ↓
integrity establishment
      ↓
classification
      ↓
provenance commit
      ↓
manifest reconciliation
      ↓
report closure
```

Most difficult recovery defects are therefore state-machine defects.

---

# 26. Error.txt Is Input, Not Authority

The recovery report:

```text
Topaz_Offline_Download_Creator_Error.txt
```

records unresolved runtime observations.

It is not trusted inventory merely because a URL appears in it.

Recovery still validates:

- URL structure;
- scheme;
- host;
- port;
- path;
- resource class;
- route ownership;
- source relationship.

---

# 27. Error.txt Resource Bounds

The recovery parser is intentionally bounded.

Current policy includes limits for:

- total report size;
- maximum URL length;
- maximum URL entry count.

This prevents Error.txt from becoming an unbounded ingestion mechanism.

---

# 28. Recovery Recognition vs. Authorization

A request can belong to a known Topaz hostname and still be:

```text
Not permitted
```

for automatic recovery.

Recognition is broader than authorization.

This separation prevents an approved hostname from becoming blanket permission to retrieve arbitrary content.

---

# 29. Wrong-Owner Known Routes

A known frozen path requested through the wrong owner should not become a dynamic alias.

The correct outcome can be:

```text
REPORTED-REJECTED
```

This preserves explicit route ownership.

---

# 30. Recovery Durable-State Model

A completed recovery can involve:

```text
physical file
Discovered Inventory or Discovered Assets
Server Assets
provenance/checkpoint state
Error.txt
```

These are not one filesystem transaction.

Engineering must therefore reason about interruption between writes.

---

# 31. Partial Recovery Commit Defect Class

A concrete failure class is:

```text
Discovered Assets write succeeds
      ↓
Server Assets write fails
```

The surviving first write can be valid durable state while the complete recovery remains incomplete.

The next Creator run must reconcile rather than incorrectly closing the report.

---

# 32. False-Fixed Retry Hazard

Unsafe sequence:

```text
existing discovered record trusted
      ↓
file bytes look correct
      ↓
early success
      ↓
Error.txt marked Fixed
      ↓
required Server Assets still absent
```

This produces a physically valid file with logically inconsistent serving state.

Build 262 treats that as incomplete.

---

# 33. Recovery Completion Rule

For support/static recovery requiring both sides:

```text
physical file valid
+
Discovered Assets valid
+
Server Assets valid
+
provenance valid
=
recovery state complete
```

Only then can report closure truthfully claim `Fixed`.

---

# 34. Idempotent Recovery

A recovery path should survive interruption and rerun.

Preferred retry logic:

```text
inspect surviving durable state
      ↓
authenticate what remains valid
      ↓
repair missing related state
      ↓
avoid duplicate records
      ↓
preserve provenance
      ↓
complete reconciliation
```

Rerun safety is a major Build 262 design requirement.

---

# 35. Report Closure Ordering

Durable state comes first:

```text
physical recovery
      ↓
discovered/provenance commit
      ↓
Server Assets reconciliation
      ↓
REPORTED-FIXED
```

A reporting write is the final acknowledgement, not the trust anchor.

---

# 36. Report Update Failure After Commit

If physical and manifest state are already durably correct but Error.txt cannot be updated:

```text
keep durable recovery state
      ↓
leave report unresolved
      ↓
reconcile on next run
```

Do not destroy valid recovered state just to recreate the report transition.

---

# 37. Cancellation During Final Recovery Commit

A validated completed recovery entering its final durable commit should not be needlessly left half-written because Ctrl+C arrives during that narrow window.

The commit can finish coherently before the pending interruption is re-raised.

This is different from swallowing user cancellation during ordinary network acquisition.

---

# 38. Interrupt Semantics

Outside a required final atomicity window:

```text
Ctrl+C
      ↓
stop retry/fallback
      ↓
preserve safe state
      ↓
return CANCELLED
```

The project uses exit status:

```text
130
```

for cancellation.

User interruption must not be converted into ordinary retry behavior.

---

# 39. Provenance Is Part of Trusted Recovery State

A recovered file is not only:

```text
path + digest
```

Useful provenance can include:

- observed application URL;
- actual retrieval URL;
- HTTP/HTTPS relationship;
- redirect relationship;
- measured size;
- measured SHA-256;
- alias ownership.

The application-facing route and the accepted retrieval source can differ.

---

# 40. HTTP Observation / HTTPS Acquisition

Legacy application behavior can expose an HTTP request while the project intentionally retrieves the bytes using HTTPS.

Model:

```text
application requests HTTP
      ↓
approved same-host/path HTTPS relationship
      ↓
acquire through HTTPS
      ↓
preserve observed HTTP identity for local compatibility
```

Compatibility and retrieval trust are separate.

---

# 41. No First-Time Plaintext Bootstrap

If an acceptable HTTPS relationship cannot be established for first-time hashless HTTP discovery:

```text
leave unresolved
```

Do not silently establish trusted bytes from arbitrary plaintext HTTP.

---

# 42. Redirects Are Trust-Boundary Events

A redirect can alter:

```text
scheme
host
path
capability identity
```

The transfer utility being able to follow a redirect does not make that redirect acceptable.

Policy must approve the resulting source relationship.

---

# 43. New Alias Verification

A new URL does not automatically become provenance for an existing trusted destination.

Preferred process:

```text
download isolated candidate
      ↓
measure candidate
      ↓
compare with existing trusted destination
      ↓
add provenance only if identical
```

If the candidate differs, preserve the existing trusted file and leave the request unresolved.

---

# 44. Partial Files Are Trust-Sensitive State

A `.part` file can contain valuable transfer progress.

It can also contain bytes from:

- an old source;
- a rejected redirect;
- a different object version;
- a previous policy;
- an interrupted first-time discovery.

Therefore:

```text
partial exists
≠
safe to resume
```

---

# 45. SHA-Pinned Resume

When authoritative final SHA-256 is known, final-object validation provides a strong end-state check.

Resume still requires:

- safe filesystem object;
- bounded transfer;
- expected size behavior;
- final authoritative hash;
- safe promotion.

---

# 46. Authenticated Hashless Resume

Current first-time hashless recovery can retain/resume bytes across runs only when an authenticated checkpoint binds the partial to the accepted HTTPS object relationship.

The checkpoint can bind:

- source URL;
- partial size;
- partial SHA-256;
- total size;
- remote continuation identity.

If remote continuation identity cannot be proven:

```text
discard/restart from zero
```

---

# 47. Legacy/Unbound Partial Rule

A hashless partial without the current authenticated checkpoint is not considered safe resumable state.

It can be discarded and reacquired.

This prevents bytes from one acquisition history being silently attributed to another.

---

# 48. Descriptor-Bound Transfer Writes

Integrity-sensitive acquisition should not ask an external tool to reopen a mutable managed pathname independently.

Current safer model:

```text
validate/open managed partial
      ↓
hold descriptor
      ↓
transfer process stdout
      ↓
write into held descriptor
```

The program retains control of the destination object identity.

---

# 49. Filesystem Object Identity

Engineering must distinguish:

```text
pathname
```

from:

```text
filesystem object
```

Where meaningful, controls include:

- device/inode identity;
- regular-file requirement;
- link count;
- no-follow opens;
- parent-path validation;
- descriptor/path comparison;
- promotion checks.

Filesystem object identity is part of the trust boundary.

---

# 50. Symlink / Junction / Reparse Policy

Managed paths are not intended to transparently follow arbitrary link-like redirection.

Relevant paths can reject:

- symbolic links;
- Windows junctions;
- unsafe reparse points;
- linked parent directories.

A validated relative path must remain inside the intended managed tree.

---

# 51. Hard-Link Policy

For managed partial state requiring exclusive ownership:

```text
link count > 1
```

can be rejected.

One pathname does not prove exclusive control of the underlying file object.

---

# 52. Fresh Partial vs. Resume

Fresh creation and resume are different operations.

Fresh partial:

```text
create new exclusive managed object
```

Resume:

```text
open previously known managed object
+
revalidate its identity/provenance
```

The distinction prevents accidental reuse of pre-planted state.

---

# 53. Write-Time Acquisition Budgets

Transfer limits are enforced while bytes are being written.

Unsafe model:

```text
download unlimited bytes
      ↓
check size afterward
```

Current model:

```text
stream through bounded pump
      ↓
stop when active limit is exceeded
```

This bounds disk/resource exposure.

---

# 54. Pre-Promotion Validation

Before a candidate becomes the destination:

- size must be acceptable;
- SHA-256 must match where authoritative;
- supplemental content checks must pass where required;
- filesystem identity must still be safe.

A complete-looking candidate is still not trusted merely because transfer finished.

---

# 55. Promotion Is Not the End

After managed promotion, installed bytes are validated again where required.

This catches:

```text
candidate validated
      ↓
replacement occurs
      ↓
installed object substituted/changed
```

False report success must not follow a post-install mismatch.

---

# 56. Identity-Aware Cleanup

Deletion is also integrity-sensitive.

Unsafe pattern:

```text
decide to delete object A
      ↓
path now names object B
      ↓
blind unlink deletes B
```

Cleanup should verify expected object identity or fail closed.

---

# 57. Transfer Tool Configuration Isolation

User-level transfer settings must not silently modify integrity-sensitive acquisition.

Current generated behavior includes:

```text
curl -q
```

and:

```text
wget --no-config --no-netrc
```

This reduces interference from local config, proxy, or credential files.

---

# 58. Hosts-File Feedback Loop

Local serving intentionally redirects Topaz hostnames to the Repeater.

That same mapping must not be allowed to impersonate upstream acquisition.

Before download/recovery:

```text
if target hostname is locally redirected
      ↓
block acquisition
```

Upstream DNS must be temporarily restored.

---

# 59. ZIP Validation Hierarchy

Engineering policy:

```text
authoritative SHA-256 exists
      ↓
use digest as primary byte-identity authority
```

If no authoritative hash exists:

```text
ZIP structure / CRC / content limits
      ↓
supplemental validation
```

Avoid redundant deep archive scans when a trusted digest already proves expected bytes.

---

# 60. Route Ownership Model

Current local route ownership distinguishes different route classes.

For ordinary exact known model routes:

```text
same host/path owner
      ↓
local HTTP + HTTPS
```

For special deterministic probe/support routes:

```text
explicit HTTPS-only ownership
```

Some captured application/API routes can be host-owned without being scheme-locked.

Route policy is data-backed and explicit.

---

# 61. Local HTTP Does Not Weaken Upstream Policy

The existence of a local HTTP-compatible model route does not authorize:

```text
plaintext upstream acquisition
```

Local serving protocol policy and upstream acquisition trust are separate.

---

# 62. Deny-by-Default Serving

The Repeater serves:

```text
explicit owned routes
```

not:

```text
every physical file under Mirror
```

This separates repository storage from network-visible authority.

---

# 63. Backing File Is Not a Route

A file can physically exist under:

```text
TopazServer/Mirror/
```

and still return `404` for an unowned URL.

That is expected deny-by-default behavior.

---

# 64. Case Is Part of Canonical Route Identity

Route tests deliberately prevent alternate-case path variants from becoming accidental aliases, including on case-insensitive filesystems.

Filesystem path permissiveness must not weaken logical route ownership.

---

# 65. SNI Is Connection-Local

Model:

```text
SSLSocket A ↔ hostname A
SSLSocket B ↔ hostname B
```

A concurrent plain HTTP socket must not inherit hostname/SNI authority from another TLS connection.

SNI state is tied to the live SSL socket and cleaned up when the connection closes.

---

# 66. Range Serving

The Repeater implements application-facing range semantics for owned resources.

Relevant behaviors include:

```text
200  full GET
206  satisfiable single range
206  HEAD range headers
416  unsatisfiable range
```

Range support must remain subordinate to route ownership and safe-file opening.

---

# 67. Local HTTPS Trust Is a Separate Domain

A successful TLS handshake proves:

```text
client accepts local HTTPS endpoint
```

not:

```text
model bytes are correct
```

Likewise, verified model bytes do not guarantee HTTPS trust configuration.

Repository integrity and certificate trust must be tested separately.

---

# 68. Two-Tier Certificate Architecture

Current TLS architecture:

```text
Topaz Offline Root CA
      ↓ signs
server leaf certificate
```

The Root CA is the trust anchor.

The rotating leaf is the server endpoint identity.

The leaf is not installed as a trusted root.

---

# 69. Root CA Policy

Current Root CA policy:

```text
maximum lifetime: 4 hours
renewal window:   31 minutes
```

The Root CA private key stays server-side under:

```text
TopazServer/CA/
```

The public Root CA is exported to the Client-CA package.

---

# 70. Server Leaf Policy

Current leaf policy:

```text
maximum lifetime: 30 minutes
renewal window:    5 minutes
```

The leaf must satisfy:

- CA=false;
- server-auth EKU;
- expected issuer;
- expected SAN hostnames;
- matching private key;
- valid chain to the current Root CA.

---

# 71. Root CA Rollover

Leaf rotation and Root CA rollover are different events.

```text
leaf rotates
      ↓
same Root CA may remain trusted
```

```text
Root CA rolls
      ↓
clients need refreshed public Root CA trust
```

Engineering and troubleshooting must not conflate them.

---

# 72. Authenticated Client-CA History

Before replacing a valid managed Root CA during rollover, the project preserves authenticated public CA history.

The history allows future cleanup helpers to identify historical managed trust anchors without keeping historical private keys.

This is a cleanup-provenance mechanism.

---

# 73. Certificate Removal Identity

For managed trust-store cleanup:

```text
SHA-1
=
locate expected certificate entry
```

```text
SHA-256
=
verify expected certificate bytes
```

This use of SHA-1 is unrelated to model-file integrity.

---

# 74. Certificate Private-Key Safety

Certificate private keys are treated as sensitive managed state.

Relevant controls include:

- normal file requirement;
- restrictive Unix permissions;
- restricted Windows ACL behavior;
- rejection of unsafe linked paths;
- key/certificate pairing validation.

---

# 75. Least Privilege

Normal flow begins as the regular user.

Only narrow system tasks should elevate:

```text
certificate trust-store mutation
hosts/network setup
```

The Repeater itself should not remain privileged unnecessarily.

---

# 76. Windows Elevation Behavior

Windows helpers distinguish:

```text
user canceled UAC
```

from:

```text
operation succeeded
```

A canceled elevation must not produce false CURRENT/success state.

---

# 77. Unix Elevation Behavior

Linux/macOS launchers begin unprivileged.

Prompt/authorization ordering should remain:

```text
ask first
      ↓
user approves
      ↓
elevate only required system operation
      ↓
return to normal runtime
```

Do not start the full normal launcher as root.

---

# 78. Linux Trust-Store Families

Generated Linux helpers explicitly support common:

- Debian/Ubuntu-family;
- Fedora/RHEL-family;

trust-store layouts.

Unknown layouts should fail visibly rather than guessing a system trust path.

---

# 79. Generated Program Integrity

The generated platform launcher carries expected identities for the generated:

```text
Downloader
Verifier
Repeater
```

Before execution it verifies that the current generated program bytes match the expected release set.

This reduces mixed-release execution.

---

# 80. Public Filenames vs. Display Aliases

Compact output forms such as:

```text
~Downloader.py
~SHA256_Verifier.py
~Server_Repeater.py
```

are presentation aliases.

Engineering review should use the actual generated portable filenames under `TopazServer/Config/`.

---

# 81. Static Analysis Strategy

Pylint and similar analysis are review aids.

Rule:

```text
lint result
≠
functional proof
```

Findings are classified as:

- real defect;
- platform-analysis false positive;
- accepted complexity;
- stale suppression;
- cleanup opportunity.

---

# 82. Conventions

Code conventions exist to make trust-sensitive paths easier to audit.

Useful conventions include:

- explicit role-specific names;
- consistent path normalization;
- stable manifest field naming;
- clear separation of Creator/runtime/generated-source layers;
- explicit error/result vocabulary;
- descriptive regression names;
- comments that describe current invariants rather than historical archaeology.

A convention change is worthwhile when it materially improves correctness, auditability, or maintenance.

It does not justify release-candidate churn by itself.

---

# 83. Naming Conventions

Names should communicate role and authority.

Prefer distinctions such as:

```text
expected_sha256
measured_sha256
source_url
observed_url
relative_path
server_asset
discovered_asset
```

over ambiguous names that collapse different trust states.

This is especially important in recovery code.

---

# 84. Result Vocabulary

Public and engineering output should distinguish:

```text
PASS
FAIL
REJECTED
INCOMPLETE
CANCELLED
Found
Fixed
```

These terms describe different states.

Ambiguous success wording can conceal a real state transition error.

---

# 85. Comment Conventions

Comments should explain:

```text
why the invariant exists
```

rather than only:

```text
what this line does
```

Stale internal test chronology should be removed from active source comments once it stops helping maintenance.

Historical detail belongs in archived engineering material, not in operational code.

---

# 86. Refactoring Policy

Refactoring is evaluated more strictly near release freeze.

A refactor should have a concrete benefit such as:

- reducing duplicated active logic;
- making a trust boundary clearer;
- eliminating proven dead code;
- correcting unsafe lifecycle behavior;
- improving portability;
- making a defect easier to test.

Avoid broad structural refactors whose primary benefit is aesthetic while the release candidate is otherwise stable.

---

# 87. Safe Refactor Standard

Before a refactor:

```text
identify current behavior
      ↓
capture generated artifacts
      ↓
define invariants
```

After:

```text
compare source behavior
      ↓
compare generated artifacts
      ↓
run targeted controls
      ↓
run full self-test
```

A refactor is not behavior-preserving merely because the source looks equivalent.

---

# 88. Dead-Code Removal Standard

Before deleting a function or constant as unused, verify:

- no direct references;
- no indirect references;
- no string-based lookup;
- no template interpolation;
- no generated-source dependency;
- no migration compatibility dependency.

Only then remove it.

---

# 89. Duplicate-Definition Review

Before removing an apparent duplicate:

1. determine whether both definitions share one runtime namespace;
2. determine whether one is inside generated source;
3. determine whether an intentional later override exists;
4. compare generated output after cleanup.

This prevents deleting legitimate generator-layer definitions.

---

# 90. Accepted Complexity

Some trust-sensitive functions remain branch-heavy because they encode explicit failure-state logic.

Reducing branch count solely for a refactor metric can make integrity behavior harder to audit.

Complexity should be reduced when it improves correctness/maintainability without hiding state transitions.

---

# 91. Suppression Hygiene

Static-analysis suppressions should be:

```text
needed
```

not:

```text
historical residue
```

When a warning no longer exists, the stale suppression should be removed.

The goal is transparent review rather than a particular score.

---

# 92. Presentation-Only Changes

A presentation-only change should affect only things such as:

- wording;
- spacing;
- headings;
- help layout;
- empty-section visibility.

It should not alter:

- route ownership;
- recovery decisions;
- file mutation;
- manifest state;
- trust decisions.

Generated-artifact comparison is still useful because presentation text can live inside generated templates.

---

# 93. Help / CLI Engineering

The project distinguishes:

```text
public CLI
```

from:

```text
launcher/helper internal modes
```

Internal coordination arguments are not automatically user-facing commands.

Unsupported arguments should fail explicitly rather than being silently ignored.

---

# 94. Deterministic Generation

Equivalent trusted inputs should produce semantically equivalent generated:

- manifests;
- programs;
- route tables;
- helpers.

Unexpected drift can reveal:

- unstable ordering;
- stale state;
- hidden input;
- unintended source changes.

Determinism is both a testing aid and an audit property.

---

# 95. Consolidated Self-Test

The current Creator self-test groups checks into:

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

The consolidated self-test validates certificate code without performing live trust-store installation/removal.

---

# 96. Expected Rejection Testing

Invalid state must be tested deliberately.

Examples:

- wrong SHA-256;
- wrong route owner;
- malformed dynamic manifest;
- unsafe linked path;
- substituted partial;
- invalid certificate;
- false recovery closure.

If rejection is expected:

```text
REJECTED
=
test PASS
```

---

# 97. Control Tests

A negative reproducer should have a valid control whenever practical.

Example:

```text
replaced manifest
→ rejected

unchanged manifest
→ accepted
```

Without a control, a failing reproducer can be misleading.

---

# 98. Temporary Test State

Use isolated temporary state for destructive tests involving:

- manifest replacement;
- recovery partial commits;
- filesystem substitution;
- malformed Error.txt;
- synthetic route ownership;
- partial resume;
- certificate helper input.

Do not corrupt the only verified preservation repository to prove a defect.

---

# 99. Source Identity During Review

When multiple candidate source files exist, record:

```text
source SHA-256
```

This proves exactly which Creator bytes were reviewed.

That engineering hash is an identity aid for the source file; it is not a model-asset authenticity claim.

---

# 100. Review Calibration

Automated review is useful only when its explanation matches the actual implementation.

A favorable conclusion based on false premises is not reliable evidence.

Review findings should be checked against:

- source layer;
- generated layer;
- runtime behavior;
- regression controls.

---

# 101. Concrete Finding Standard

A high-value finding identifies:

```text
specific code path
+
specific starting state
+
specific transition
+
specific incorrect consequence
```

Example:

```text
first durable write succeeds
second write fails
retry trusts first side
report closes early
Verifier later rejects state
```

That is actionable.

---

# 102. Speculation Standard

A statement such as:

```text
this might be unsafe somehow
```

is not sufficient reason for release-candidate churn.

The next step should be:

```text
establish the failure mode
```

not:

```text
immediately rewrite the subsystem
```

---

# 103. Developer Workflow — New Finding

Recommended workflow:

```text
1. Identify exact Build/source bytes.
2. Preserve relevant manifests/reports.
3. Establish the defect from source or safe runtime reproduction.
4. Identify the affected trust boundary.
5. Create the narrowest reproducer.
6. Add a valid control.
7. Implement the smallest correct fix.
8. Rerun the reproducer.
9. Run neighboring controls.
10. Run the full self-test.
11. Compare generated artifacts.
12. Promote only when clean.
```

---

# 104. Developer Workflow — Recovery Defect

Capture:

- Error.txt entry;
- observed request URL;
- selected acquisition URL;
- hosts-file state;
- redirect state;
- partial/checkpoint state;
- Discovered Inventory/Assets record;
- Server Assets record;
- physical size/SHA-256;
- retry behavior;
- final Verifier result.

Recovery bugs are often multi-state bugs.

---

# 105. Developer Workflow — Manifest Defect

Capture:

- Manifest Index where frozen state is involved;
- exact manifest bytes;
- expected payload checksum;
- authentication step;
- replacement timing;
- parser input;
- resulting trusted state;
- dynamic cross-manifest relationships where applicable.

TOCTOU tests should use temporary files.

---

# 106. Developer Workflow — Downloader Defect

Capture:

- logical source;
- actual acquisition URL;
- redirect chain;
- hosts-file state;
- partial/checkpoint provenance;
- expected size;
- expected SHA-256;
- actual size/SHA-256;
- transfer backend;
- retry/pass;
- promotion result;
- post-install result.

---

# 107. Developer Workflow — Repeater Defect

Capture:

- protocol;
- SNI hostname;
- Host header;
- path/case;
- expected route owner;
- actual response code;
- Range header if applicable;
- physical backing-file relationship;
- concurrent connection context.

Route bugs are often identity bugs.

---

# 108. Developer Workflow — Certificate Defect

Capture separately for Root CA and leaf:

- OS;
- validity interval;
- renewal state;
- subject/issuer;
- Basic Constraints;
- EKU;
- SANs;
- chain result;
- install/current status;
- trust-store result;
- SNI hostname;
- certificate actually presented;
- launcher privilege sequence.

Do not report “certificate lifetime” without specifying which certificate.

---

# 109. Developer Workflow — Portability Defect

Capture:

- OS/version;
- Python version;
- architecture;
- shell;
- privilege context;
- filesystem type;
- exact command;
- working directory;
- generated launcher/helper involved.

A portability fix should remain platform-specific when the defect is platform-specific.

---

# 110. Regression Naming

Use behavior-based names such as:

```text
recovery reconciles Server Assets after one-sided durable commit
```

or:

```text
Verifier rejects manifest replaced after authentication
```

Behavior names remain meaningful after internal development labels are obsolete.

---

# 111. Bug Report Template

A useful internal report includes:

```text
Release/build:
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
Relevant paths:
Relevant hashes:
Relevant manifest state:
```

This makes external and later review substantially easier.

---

# 112. Release Artifact Archive

For significant stable releases preserve:

- Creator source;
- generated Downloader;
- generated Verifier;
- generated Repeater;
- platform launchers;
- frozen manifests;
- dynamic schema examples;
- self-test results;
- audit notes.

This makes future regression archaeology possible without exposing transient development labels in the public runtime package.

---

# 113. Public Changelog vs. Engineering Notes

The changelog answers:

```text
What changed in the released behavior?
```

Developer Notes answer:

```text
Why does the architecture have this invariant?
What defect class justified the design?
How should future changes be reviewed?
```

These are different documentation jobs.

---

# 114. Documentation Is Part of Release Quality

Incorrect documentation can cause unsafe manual intervention even when the source is correct.

High-impact facts that must stay synchronized include:

- `<ProjectRoot>/TopazServer/` layout;
- actual generated filenames;
- install-selection semantics;
- frozen vs. dynamic manifest roles;
- HTTP/HTTPS route policy;
- upstream acquisition policy;
- Root CA vs. leaf lifetime;
- partial-resume policy;
- Found vs. Fixed;
- backup checkpoint.

---

# 115. Security Claims Must Be Specific

Avoid broad statements such as:

```text
secure against all filesystem attacks
```

Prefer testable claims such as:

```text
managed partial creation rejects link-like paths,
requires expected object identity,
and validates the installed destination after promotion
```

Specific engineering claims can be reviewed and regression-tested.

---

# 116. “No Defect Found”

A clean review means:

```text
no concrete defect established in the reviewed scope
```

It does not mean:

```text
formal proof of zero defects
```

This distinction keeps release conclusions technically accurate.

---

# 117. Freeze Discipline

When:

- targeted controls pass;
- generated artifacts match expectations;
- full self-test passes;
- platform-sensitive behavior is acceptable;
- no concrete release blocker remains;

the correct action can be:

```text
freeze the candidate
```

Continuing speculative edits can reduce release confidence.

---

# 118. Why Freeze Discipline Matters

Late-stage source churn increases risk of:

- regression;
- documentation drift;
- unreviewed generated changes;
- test instability;
- new portability defects.

A mature release process needs a stopping rule.

---

# 119. Future Recovery Invariant

Any future recovery feature should preserve:

```text
observation
      ↓
authorization
      ↓
approved acquisition source
      ↓
safe transfer
      ↓
integrity
      ↓
provenance
      ↓
classification
      ↓
manifest reconciliation
      ↓
report closure
      ↓
Verifier PASS
```

Do not shortcut the chain.

---

# 120. Future Manifest Invariant

Any future frozen or dynamic manifest design should preserve:

```text
authenticate applicable state
      ↓
parse the same accepted bytes
      ↓
validate schema
      ↓
validate ownership/relationships
      ↓
only then trust
```

Frozen and dynamic state may use different trust anchors, but neither should rely on parseability alone.

---

# 121. Future Route Invariant

Any new route family should explicitly define:

```text
host
path
local protocol policy
asset owner
```

and remain deny-by-default for unlisted physical files.

---

# 122. Future Partial Invariant

Any future resume optimization must prove:

```text
existing partial
belongs to
the current accepted remote object/source relationship
```

before appending bytes.

Bandwidth efficiency cannot override provenance.

---

# 123. Future Filesystem Invariant

Any new mutation path should preserve:

> A path validated before mutation must still identify the object that is written, promoted, or deleted.

Atomic replacement protects one replacement event.

It does not replace object-identity checks or provide a global multi-file transaction.

---

# 124. Future Certificate Invariant

Certificate work should preserve:

- two-tier Root CA / leaf roles;
- short-lived current policy;
- CA=false on leaf;
- server-auth EKU;
- correct SANs/SNI;
- key/cert matching;
- authenticated Root CA rollover history;
- least privilege;
- consent before system mutation;
- safe cleanup identity.

---

# 125. Future Selection Invariant

Any future application/version group should define:

- optional vs. mandatory status;
- dependencies/supplemental groups;
- physical deduplication behavior;
- backward-compatible selection fallback;
- effect on repair state;
- Verifier requirements.

Unknown future hash-pinned groups should not be silently omitted by older selection maps.

---

# 126. Future Testing Invariant

Every concrete defect fixed should leave behind either:

```text
a permanent regression test
```

or:

```text
a reproducible targeted control
```

that exercises the exact trust boundary.

---

# 127. Engineering Principles Summary

```text
1. Preserve working behavior by default.
2. Fix concrete defects, not speculation.
3. Prefer narrow changes.
4. Treat generated artifacts as first-class code.
5. Distinguish Creator runtime from generated source layers.
6. Authenticate the exact manifest bytes that are used.
7. Keep frozen and dynamic trust models distinct.
8. Keep recovery state coherent across durable writes.
9. Never equate Found with Fixed.
10. Preserve truthful provenance.
11. Resume partials only across proven object/source continuity.
12. Treat filesystem object identity as part of the trust boundary.
13. Keep local route ownership explicit and deny unlisted files.
14. Separate local protocol compatibility from upstream acquisition trust.
15. Keep SNI connection-local.
16. Separate Downloader mutation from Verifier confirmation.
17. Keep Root CA and server-leaf roles distinct.
18. Use least privilege for system integration.
19. Validate refactors with generated-artifact comparison.
20. Freeze when no concrete release blocker remains.
```

---

# 128. Release-Engineering Checklist

Before freezing a future release:

- [ ] exact Creator source identified;
- [ ] source compiles;
- [ ] generated programs compile;
- [ ] generated programs match intended release identities;
- [ ] static-analysis findings classified;
- [ ] no unexplained executable diff;
- [ ] frozen manifests authenticate;
- [ ] dynamic manifests validate;
- [ ] install selection validates;
- [ ] manifest TOCTOU control passes;
- [ ] Downloader valid/invalid controls pass;
- [ ] hosts-file feedback control passes;
- [ ] transfer-config isolation remains active;
- [ ] partial/checkpoint controls pass;
- [ ] filesystem substitution controls pass;
- [ ] write-time acquisition budgets pass;
- [ ] recovery partial-commit controls pass;
- [ ] false-Fixed control passes;
- [ ] cross-manifest reconciliation passes;
- [ ] deny-by-default route tests pass;
- [ ] ordinary local HTTP/HTTPS model-route tests pass;
- [ ] HTTPS-only special-route tests pass;
- [ ] HTTP Range tests pass;
- [ ] SNI isolation tests pass;
- [ ] Root CA tests pass;
- [ ] server-leaf tests pass;
- [ ] Root CA rollover/history tests pass;
- [ ] Windows launcher/helpers pass;
- [ ] Linux launcher/helpers pass;
- [ ] macOS launcher/helpers pass;
- [ ] consolidated Creator self-test passes;
- [ ] full Verifier passes;
- [ ] representative application test passes;
- [ ] no concrete release-blocking defect remains.

---

# 129. Verified Repository Checkpoint

For preservation work, the preferred operational checkpoint remains:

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

Engineering tests should not replace that repository-level verification checkpoint.

---

# 130. Where to Go Next

The next page explains how the project originated and why these engineering choices became necessary:

**[20. Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)**

Related pages:

- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
- **[Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Changelog / Release History](Changelog-and-Release-History)**

---

## Previous Page

**[18. Changelog / Release History](Changelog-and-Release-History)**

## Next Page

**[20. Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)**
