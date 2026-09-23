# Developer / Engineering Notes

> This page documents the engineering methodology, design invariants, important defect classes, review practices, and maintenance rules behind the **Topaz Offline Download Server**.

This is the most development-focused page in the wiki. It concentrates on why the architecture is built the way it is rather than repeating normal operating instructions.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The Creator and its generated programs, manifests, launchers, and support files are intended to operate as one coordinated release set.

---

# 2. Engineering Goal

The project is not simply a downloader or local web server.

It coordinates:

```text
asset identity
+
physical file integrity
+
manifest consistency
+
recovery state
+
provenance
+
filesystem safety
+
route ownership
+
local HTTPS
+
cross-platform behavior
```

A successful transfer or apparently working application is therefore not enough to establish that the complete system is correct.

---

# 3. Conservative Change Policy

Once a release candidate is functioning correctly, working code should not be changed without a concrete reason.

A proposed functional change should answer:

```text
What exact defect exists?

Can it be reproduced or established from source?

What trust boundary is affected?

What is the smallest correct fix?

What neighboring behavior must remain unchanged?
```

Style preferences, speculative hardening, or the possibility of reorganizing working code are not automatically release-blocking reasons to edit it.

---

# 4. Narrow-Fix Workflow

The preferred engineering sequence is:

```text
concrete finding
      ↓
source analysis
      ↓
safe reproduction
      ↓
narrow correction
      ↓
targeted regression
      ↓
control tests
      ↓
neighboring tests
      ↓
full self-test
      ↓
generated-artifact comparison
```

This reduces the chance that a fix to one trust boundary creates an unrelated regression elsewhere.

---

# 5. Generated Code Is First-Class Code

The Creator emits significant executable behavior.

Important generated artifacts include:

```text
Downloader
SHA-256 Verifier
Server Repeater
platform launchers
certificate helpers
manifests
support resources
```

Therefore:

```text
Creator compiles
      ≠
generated package is correct
```

Generated programs must be reviewed and tested directly.

---

# 6. Creator Runtime vs. Generated Source

A function appearing in the Creator can be:

```text
code executed by the Creator
```

or:

```text
text embedded into a generated program
```

These are different namespaces.

Two similarly named definitions in Creator source do not automatically represent duplicate live functions.

Before removing an apparent duplicate, determine:

1. where each definition executes;
2. whether one belongs to a generated source template;
3. whether either is referenced indirectly;
4. whether generated output changes after removal.

---

# 7. Artifact Comparison

Generated-artifact comparison is one of the most useful tools for narrow source changes.

It helps answer:

```text
Did the source change alter runtime behavior?
```

This is especially valuable after:

* dead-code removal;
* equivalent source cleanup;
* comment edits inside templates;
* formatting changes;
* generated-definition cleanup;
* help/output changes.

A source-only diff does not always reveal the complete runtime impact.

---

# 8. Core Engineering Invariants

Several rules repeatedly guide design decisions.

```text
file exists
≠
file is valid
```

```text
same filename
≠
same asset
```

```text
same size
≠
same bytes
```

```text
transfer succeeded
≠
integrity succeeded
```

```text
parseable JSON
≠
trusted manifest
```

```text
file recovered
≠
recovery complete
```

```text
Found
≠
Fixed
```

```text
pathname checked earlier
≠
same filesystem object later
```

```text
backing file exists
≠
authorized route exists
```

These distinctions account for much of the project's later engineering work.

---

# 9. SHA-256 Semantics

Where an authoritative SHA-256 exists, a matching digest establishes that the current bytes match the expected reference byte sequence.

It does not independently prove:

* publisher authorship;
* digital-signature validity;
* original source ownership.

The precise statement is:

```text
authoritative SHA-256 match
=
expected byte identity relative to that digest
```

This wording avoids overstating what hashing proves.

---

# 10. Downloader / Verifier Separation

The project deliberately separates mutation from independent confirmation.

```text
Downloader
=
acquire / repair / install
```

```text
Verifier
=
independently inspect final state
```

Both programs originate from the same Creator, so this is operational independence rather than an independent software supply chain.

It still prevents the download path from being the only component declaring its own result correct.

---

# 11. Manifest Trust Chain

The manifest trust model is conceptually:

```text
Manifest Index
      ↓
expected manifest identity
      ↓
expected manifest bytes
      ↓
validate exact bytes
      ↓
parse those exact bytes
      ↓
validate relationships
      ↓
use trusted records
```

A valid JSON parser result is only one step.

---

# 12. Manifest Check/Use Defect Class

One important integrity defect class involved validating one manifest state and later consuming another.

Unsafe sequence:

```text
hash manifest A
      ↓
pathname changes
      ↓
open manifest B
      ↓
parse B
      ↓
accept B using A's validation
```

The required property is:

```text
bytes validated
      =
bytes parsed
```

The implementation therefore binds parsing to the byte sequence already accepted by the integrity check rather than simply reopening a mutable path afterward.

---

# 13. Why Manifest Replacement Matters

This problem is relevant even without a malicious actor.

A manifest can change because of:

* concurrent Creator execution;
* synchronization software;
* manual editing;
* another process;
* filesystem replacement.

The protection therefore addresses both security and ordinary state consistency.

---

# 14. Recovery Is a State Transaction

Dynamic recovery can involve:

```text
physical recovered asset
+
Discovered Assets
+
Server Assets
+
Manifest Index
+
Error.txt state
+
reports
```

These operations are logically related but are not one atomic filesystem transaction.

Engineering therefore has to account for interruption between writes.

---

# 15. Partial Recovery Commit

A representative failure class is:

```text
write Discovered Assets
        ↓
SUCCESS

write Server Assets
        ↓
FAILURE
```

The first write may survive even though the complete recovery operation did not.

That surviving state must not be mistaken for evidence that the whole transaction completed.

---

# 16. False-Fixed Hazard

A dangerous retry sequence is:

```text
existing discovery record found
        ↓
physical bytes appear valid
        ↓
early success path
        ↓
Error.txt marked fixed
        ↓
related server state still missing
```

The repository can then look repaired while remaining logically inconsistent.

The current design requires required related state to reconcile before recovery is considered complete.

---

# 17. Recovery Completion Rule

Conceptually:

```text
valid physical file
+
valid discovered state
+
valid server state
+
current manifest relationship
+
required provenance
=
recovery complete
```

Only then should an unresolved recovery entry become resolved.

---

# 18. Idempotent Recovery

Recovery must tolerate rerunning after interruption.

A safe rerun should:

```text
inspect surviving state
      ↓
validate reusable parts
      ↓
repair missing relationships
      ↓
avoid duplicate records
      ↓
preserve provenance
      ↓
complete reconciliation
```

This is preferable to either discarding all prior progress or blindly trusting every surviving record.

---

# 19. Provenance Is Repository State

A recovered resource is not only:

```text
filename + hash
```

Useful provenance can include:

* original application-facing request;
* actual retrieval URL;
* hostname;
* protocol;
* redirect relationship;
* measured size;
* measured SHA-256;
* local alias relationship.

This matters because the application-facing URL and the URL supplying the physical bytes can differ.

---

# 20. Request URL vs. File Source

Some resources exposed an important mapping distinction:

```text
application request
      ↓
known resource mapping
      ↓
actual file-source URL
      ↓
stored physical asset
```

The engineering problem is maintaining the correct relationship between those identities.

It is not necessary for every application-facing URL to be identical to its acquisition URL.

---

# 21. Partial Files Are a Trust Boundary

A partial file is persistent candidate state.

It can contain bytes left by:

* a valid interrupted transfer;
* a failed transfer;
* a rejected redirect;
* an earlier source;
* an older run.

Therefore:

```text
nonempty partial
≠
safe resumable partial
```

Resume eligibility must be established rather than inferred from file presence.

---

# 22. Partial Provenance

If the acquisition relationship changes incompatibly, the existing partial should not simply be appended to.

Conceptually:

```text
partial from source A
      +
continuation from source B
```

requires proof that both sets of bytes belong to the same accepted object.

Otherwise the safer operation is to restart.

---

# 23. Hashless Cross-Run Partials

Where no authoritative final SHA-256 exists, a retained partial cannot be validated against the expected completed object with the same strength.

For that reason, hashless cross-run partial state is treated more conservatively and can require restart instead of blind resume.

The goal is not maximum resume percentage.

The goal is preserving confidence in the resulting bytes.

---

# 24. Remote Object Identity

Where available, strong remote identity such as an appropriate strong ETag can provide additional confidence that a resumed range belongs to the same remote object.

Resume logic should not rely only on:

```text
local partial size
```

because a remote object can change while retaining a compatible length.

---

# 25. Rejected Transfers Can Leave Bytes

Network policy rejection does not imply that nothing was written.

For example:

```text
response begins
      ↓
bytes reach partial
      ↓
later redirect/source condition rejected
```

Therefore:

```text
request rejected
≠
partial empty
```

Subsequent attempts must inspect retained state accordingly.

---

# 26. Downloader Write Surface

A deeper Downloader review expanded the question from:

```text
Can a bad file be promoted?
```

to:

```text
Can any managed write touch an unintended filesystem object
before final integrity validation occurs?
```

That required reviewing operations involving:

* partial files;
* destination files;
* repair cleanup;
* reports;
* recovery state;
* staging files;
* support assets;
* temporary files.

This exposed filesystem identity as a separate trust boundary from final SHA-256 validation.

---

# 27. Descriptor-Bound Transfers

Ordinary transfer data is written through a file object already opened by the Downloader.

Conceptually:

```text
validate managed destination
        ↓
open intended partial
        ↓
hold descriptor
        ↓
transfer backend writes to descriptor
```

This is stronger than allowing an external transfer program to independently reopen a mutable destination pathname.

---

# 28. Hard-Linked Partials

A managed partial is expected to be owned by that transfer.

If a partial has multiple filesystem links, writing through it could alter another pathname referring to the same underlying object.

Therefore unsafe linked partial state is rejected where exclusive ownership is required.

---

# 29. Symlink / Junction / Reparse Protection

Managed repository paths are checked for redirection through link-like filesystem objects.

Relevant examples include:

```text
symbolic links
Windows junctions
reparse points
```

The intent is that a managed repository path continues to refer to the intended repository hierarchy rather than silently escaping through a substituted component.

---

# 30. Filesystem Identity

Where a file object has been established, later operations can compare the expected identity with the object currently associated with the pathname.

Useful identity information can include platform-appropriate file identifiers such as:

```text
device / inode
file handle identity
link count
regular-file state
```

The exact mechanism differs by platform.

The invariant is more important than the representation:

> **Do not reacquire authority over an arbitrary replacement merely because it now occupies the same pathname.**

---

# 31. Promotion Identity

A validated completed partial should remain the same object that is promoted.

The project therefore carries expected identity through relevant promotion/finalization paths rather than forgetting which object was actually validated.

If the source path is substituted before promotion, the replacement must not inherit the original candidate's trust.

---

# 32. Installed-File Identity

The same reasoning continues after promotion.

A successful installation can publish the identity of the object actually installed.

Later finalization can require that the destination still corresponds to that installed object before:

* calculating final SHA-256;
* declaring success;
* authorizing mismatch cleanup.

This prevents a later pathname substitution from acquiring cleanup authority merely because it occupies the destination name.

---

# 33. Cleanup Is a Mutation

Deletion must receive the same kind of care as writing.

Unsafe sequence:

```text
decide object A should be removed
        ↓
pathname replaced by object B
        ↓
blind unlink removes B
```

Where identity is known, cleanup should remain tied to the object that actually earned deletion authority.

---

# 34. Transfer Size as a Resource Boundary

Expected size is useful before final validation as well as afterward.

For a known-size transfer, the remaining expected bytes provide a natural write budget.

Conceptually:

```text
expected final size
-
validated existing partial size
=
maximum remaining transfer bytes
```

If the sender exceeds that boundary, the transfer should not continue indefinitely and rely only on a later size check.

Unknown-size paths require a separate bounded acquisition policy.

---

# 35. Filesystem Claims Should Remain Precise

The project should not claim:

```text
all possible filesystem races are impossible
```

unless that has actually been established.

A better engineering statement is:

> Covered Downloader operations use path checks, descriptor-bound writing, object-identity validation, and guarded promotion/cleanup appropriate to those operations.

Platform filesystem semantics differ, and native testing remains necessary.

Specific guarantees are more useful than broad security claims.

---

# 36. Install Selection Architecture

The installation-selection system allows the complete preserved inventory to coexist with a smaller active installation requirement.

Conceptually:

```text
full frozen inventory
        ↓
validate complete inventory
        ↓
load selected profile
        ↓
derive active physical requirements
        ↓
Downloader / Verifier use same selection
```

Selection must not alter the trust standard for the assets that remain active.

---

# 37. Selection State Is Validated State

The saved selection profile is structured project state rather than arbitrary configuration text.

Validation includes:

* expected schema;
* expected group keys;
* Boolean values;
* mandatory dynamic recovery groups;
* incompatible selection prevention;
* safe storage path.

Malformed selection data fails closed.

---

# 38. Full Inventory vs. Active Inventory

A critical distinction is:

```text
full preserved inventory
```

versus:

```text
currently selected installation
```

The complete embedded/frozen inventory remains structurally validated.

The active selection determines which optional physical assets the Downloader and Verifier currently require.

This allows reduced installation size without redefining the preserved reference inventory.

---

# 39. Inventory Accounting

Several metrics describe different things:

```text
logical inventory entries
exact URL owners
aliases
duplicate routes
unique physical files
```

These values must not be collapsed into one count.

A single physical object can satisfy multiple explicitly recognized logical routes.

Likewise, identical filenames do not establish equivalence.

---

# 40. ZIP Validation Hierarchy

Archive validation follows the available evidence.

```text
authoritative SHA-256 exists
        ↓
use hash as primary byte-identity authority
```

Otherwise:

```text
no authoritative SHA-256
        ↓
supplement with ZIP structure / CRC / expected content
```

The design avoids performing expensive archive scans that add no stronger identity evidence when an authoritative digest already establishes the expected bytes.

---

# 41. Error.txt Is Not an Authority

`Topaz_Offline_Download_Creator_Error.txt` is operational input.

It can describe a request that requires investigation or recovery.

It does not independently establish:

* trusted source;
* trusted file;
* trusted route;
* trusted manifest record.

Recovery must convert observation into validated repository state.

---

# 42. Error Input Resource Limits

Runtime-generated recovery input also requires practical resource limits.

Relevant engineering concerns include:

* malformed entries;
* excessive URL counts;
* unexpected input growth;
* invalid hosts;
* invalid paths;
* unsupported sources.

Failing closed on unreasonable recovery input is preferable to allowing an error-report mechanism to become an unrestricted ingestion channel.

---

# 43. Route Ownership

The Repeater does not expose every physical backing file.

Serving depends on generated route ownership.

For ordinary exact known model routes, local serving can be protocol-neutral where the current route model explicitly permits it.

Separately, designated probe or support routes can remain explicitly HTTPS-only.

This distinction matters:

```text
ordinary model compatibility
≠
special route policy
```

---

# 44. Local Serving vs. Upstream Acquisition

Local application compatibility and upstream retrieval policy are different layers.

A resource may be served locally through a route permitted by the Repeater while the Downloader still requires the approved protected acquisition path upstream.

Therefore:

```text
local route supports protocol X
≠
upstream acquisition may use any protocol
```

The two policies should not be conflated.

---

# 45. Deny-by-Default Serving

The Repeater should resolve:

```text
known authorized routes
```

rather than:

```text
anything that happens to exist below Mirror
```

This prevents storage layout from automatically becoming public route layout.

A direct backing-file request can therefore fail even though the physical asset exists and an authorized logical route successfully serves it.

---

# 46. SNI Is Connection-Local State

Several local hostnames can share one HTTPS listener.

SNI state therefore belongs to the TLS connection:

```text
connection A ↔ hostname A
connection B ↔ hostname B
```

It must not be stored in a way that allows one connection to inherit stale hostname information from another.

Connection-local state must also be cleaned up when the connection closes.

---

# 47. Certificate Engineering

The local certificate system includes several independent requirements:

```text
valid certificate
+
correct hostname coverage
+
TLS Web Server Authentication EKU
+
local trust
+
current certificate state
+
Repeater actually using it
```

A certificate file merely existing is not enough.

The certificate lifecycle is handled as platform integration rather than as a permanent static artifact.

---

# 48. Least-Privilege Platform Integration

System elevation should occur only when required for operations such as:

* certificate trust installation;
* hosts-file modification.

The preferred sequence is:

```text
normal user
      ↓
request user consent
      ↓
elevate for required system operation
      ↓
return to ordinary runtime
```

The server itself should not remain privileged merely because setup required elevation.

---

# 49. Platform-Specific Engineering

Cross-platform behavior cannot be inferred entirely from common Python source.

Separate review is necessary for:

* Windows batch behavior;
* UAC;
* NTFS junction/reparse semantics;
* Linux shell behavior;
* `sudo`;
* Linux trust stores;
* POSIX filesystem semantics;
* macOS `.command` launchers;
* macOS certificate trust;
* Python invocation differences.

A platform claim should be backed by testing on the relevant platform.

---

# 50. Interrupt Handling

A user interruption is not an ordinary transfer error.

Correct behavior is:

```text
user interrupts
      ↓
stop active work
      ↓
do not begin fallback/retry chain
      ↓
preserve coherent partial state
      ↓
propagate interruption
```

The conventional process result used by the relevant paths is:

```text
130
```

Swallowing the interruption and continuing recovery would violate user intent.

---

# 51. Deterministic Generation

Equivalent input state should produce semantically equivalent generated output.

Important watched state includes:

* manifests;
* Manifest Index;
* generated programs;
* route tables;
* launchers;
* selected configuration state where applicable.

Unexpected drift can reveal:

* unstable ordering;
* stale migration state;
* nondeterministic generation;
* accidental source effects.

---

# 52. Generated Comments Can Matter

A comment inside ordinary Creator code may be nonfunctional.

A comment inside an embedded generated-source template changes the generated artifact.

Therefore:

```text
comment-only Creator diff
≠
guaranteed identical generated package
```

Artifact comparison determines the actual effect.

---

# 53. Generated-Program Integrity

The generated runtime programs and launchers form a matched set.

Release testing can deliberately alter a copied generated program and verify that the package's integrity checks reject it.

This provides protection against accidentally combining mismatched generated artifacts.

---

# 54. Static Analysis

Static analysis is used as a review aid rather than a release scorecard.

Findings can represent:

* concrete defects;
* platform-analysis false positives;
* accepted complexity;
* stale suppressions;
* behavior-preserving cleanup opportunities.

Therefore:

```text
lint warning
≠
demonstrated runtime defect
```

and:

```text
perfect lint score
≠
runtime correctness proof
```

Context matters.

---

# 55. Complexity vs. Auditability

Some integrity-sensitive code naturally contains more branches than ordinary application code.

Refactoring solely to reduce complexity metrics can make trust decisions harder to inspect.

A complexity warning should therefore be evaluated against:

```text
readability
auditability
correctness
actual defect risk
```

rather than the metric alone.

---

# 56. Dead-Code Removal Standard

Before removing a function as unused, verify:

* no direct calls exist;
* no indirect references exist;
* no string-based lookup exists;
* no generated template uses it;
* no emitted artifact depends on it.

Only then is removal safely classified as dead-code cleanup.

---

# 57. Review Calibration

External or automated review is useful as a second engineering pass, but its reasoning must match the implementation.

A favorable conclusion based on an incorrect assumption is not strong evidence.

For example, if a review claims:

```text
partials are never resumed
```

while the actual Downloader contains supported resume behavior, the review must be corrected even if its overall verdict is positive.

The quality of the reasoning matters as much as the conclusion.

---

# 58. Concrete Findings vs. Speculation

A high-value defect report contains:

```text
specific code path
+
specific starting state
+
specific transition
+
specific failure
+
specific consequence
```

For example:

```text
first related state write succeeds
second write fails
retry trusts surviving side
unresolved entry becomes fixed
Verifier later detects inconsistency
```

That is actionable.

A vague statement that something "might possibly be unsafe" is not enough by itself to justify release-candidate churn.

---

# 59. Reproduction Standard

Where practical, suspected defects should be reproduced using isolated state such as:

```text
temporary directories
temporary manifests
temporary partial files
synthetic servers
copied repositories
controlled route fixtures
```

The only verified production repository should not be intentionally corrupted merely to prove a hypothesis.

---

# 60. Control Tests

A negative reproducer should have a valid control whenever practical.

Example:

```text
manifest substituted
      ↓
REJECTED
```

paired with:

```text
manifest unchanged
      ↓
ACCEPTED
```

This establishes that the reproducer is exercising the intended condition instead of failing for an unrelated reason.

---

# 61. Expected Rejection

Testing is not complete if only valid state is exercised.

The project intentionally supplies invalid states such as:

* wrong SHA-256;
* malformed manifest;
* unsafe recovery state;
* unauthorized route;
* altered generated program.

Correct rejection is a passing test condition.

This verifies that the trust boundary rejects bad state instead of only proving that good state works.

---

# 62. Role Separation

Keeping responsibilities distinct makes failures easier to reason about.

```text
Creator
→ defines/reconciles expected metadata state

Downloader
→ mutates physical asset state

Verifier
→ independently reports final integrity

Repeater
→ serves known routes and observes unknown requests

Error/report files
→ communicate workflow state
```

No report should silently become a substitute for the trust authority belonging to another layer.

---

# 63. Migration Is Validation

Migration across Creator revisions must balance two requirements:

```text
do not lose valid preserved state
```

and:

```text
do not blindly trust stale state
```

Migration therefore includes validation and reconciliation rather than simply copying old files forward.

This is especially important for discovered and server-visible asset state.

---

# 64. Migration Direction Matters

State synchronization is not automatically symmetric.

Reasoning must distinguish:

```text
server state → discovered state
```

from:

```text
discovered state → server state
```

A system that repairs only one direction can leave the repository partially reconciled.

Cross-manifest validation is therefore still necessary after migration.

---

# 65. Runtime State Must Be Durable

A discovery that exists only in process memory is not durable repository state.

Validated runtime discoveries should survive:

* Creator rerun;
* Repeater restart;
* operating-system restart;
* release migration;
* repository backup/restore.

Persistent manifests and recovery state provide that continuity.

---

# 66. Reporting vs. Trusted-State Mutation

One engineering principle is to separate:

```text
report what is wrong
```

from:

```text
change trusted state
```

This prevents diagnostic code from silently becoming mutation authority.

It also makes recovery failures easier to audit.

---

# 67. Documentation Must Match the Code

Release documentation should describe actual behavior rather than the intention behind an older implementation.

Areas that have historically required precise wording include:

* partial resume;
* repair-only behavior;
* route ownership;
* source mapping;
* integrity validation;
* recovery state;
* filesystem protections.

Documentation drift is an engineering defect when it causes users or maintainers to reason incorrectly about the implementation.

---

# 68. Public and Engineering Documentation

The public operational pages should explain:

```text
what the project does
how to use it
what trust guarantees apply
```

Developer notes should explain:

```text
why the architecture exists
what defect classes shaped it
how changes are reviewed
what invariants must survive future work
```

Development chronology should remain in archived source/review material rather than making the active wiki depend on temporary candidate names.

---

# 69. Developer Workflow for a New Finding

When investigating a new issue:

```text
1. Preserve exact source and generated artifacts.
2. Preserve relevant manifests/reports.
3. Establish the actual failure.
4. Identify the affected trust boundary.
5. Build the smallest safe reproducer.
6. Add a valid control.
7. Apply the narrowest correct fix.
8. Rerun the reproducer.
9. Rerun neighboring controls.
10. Run the full self-test.
11. Compare generated artifacts.
12. Promote only when the result is clean.
```

---

# 70. Recovery Defect Capture

For recovery problems, preserve:

* Error.txt entry;
* original request URL;
* actual retrieval URL;
* partial-file state;
* expected and actual hash/size;
* Discovered Assets state;
* Server Assets state;
* Manifest Index state;
* retry behavior;
* final Verifier result.

Recovery defects are often state-machine defects, so the complete state transition matters.

---

# 71. Manifest Defect Capture

For manifest problems, preserve:

* Manifest Index;
* expected digest;
* exact validated bytes;
* exact parser input;
* path/replacement timing;
* cross-manifest relationships;
* final trusted state.

For replacement races, use isolated temporary manifests rather than production state.

---

# 72. Downloader Defect Capture

For Downloader issues, preserve:

* logical source;
* actual retrieval source;
* redirect behavior;
* expected size;
* expected SHA-256;
* partial size/provenance;
* filesystem object identity where relevant;
* transfer backend;
* promotion result;
* cleanup result;
* final installed hash.

This distinguishes network, integrity, and filesystem-mutation failures.

---

# 73. Repeater Defect Capture

For Repeater problems, preserve:

* protocol;
* TLS/SNI hostname;
* Host header;
* request path;
* expected route mapping;
* actual status code;
* physical backing relationship;
* concurrent connection context where relevant.

A route problem cannot be diagnosed reliably from the filename alone.

---

# 74. Certificate Defect Capture

For certificate problems, preserve:

* operating system;
* certificate validity times;
* EKU;
* requested hostname;
* SNI hostname;
* certificate actually presented;
* local trust status;
* privilege/elevation sequence;
* launcher result.

TLS failures can originate from several independent layers.

---

# 75. Portability Defect Capture

For platform-specific failures, record:

```text
OS and version
Python version
architecture
shell
filesystem
privilege context
exact command
generated launcher used
```

A portability fix should remain scoped to the actual platform difference where possible.

---

# 76. Preserve Exact Source Identity

When several engineering candidates have similar filenames, preserve the SHA-256 of the Creator source being reviewed.

This makes it possible to establish exactly which bytes produced a result.

A Creator source hash is an engineering identifier.

It should not be confused with authoritative model-file integrity metadata.

---

# 77. Separate Stable and Destructive Test State

A practical engineering layout keeps separate areas for:

```text
stable repository
development source
temporary test repositories
generated-artifact comparisons
audit results
```

Destructive testing should not occur against the only trusted copy of a large offline repository.

---

# 78. Release Freeze

Once:

* targeted regressions pass;
* controls pass;
* full self-test passes;
* generated artifacts match expectations;
* native platform-sensitive checks are complete;
* no concrete release blocker remains;

continued speculative editing can reduce rather than increase release confidence.

At that point:

```text
freeze
```

is a valid engineering decision.

---

# 79. Future Recovery Invariant

Any new recovery behavior should preserve:

```text
observation
      ↓
approved source relationship
      ↓
safe acquisition
      ↓
integrity measurement
      ↓
provenance
      ↓
manifest reconciliation
      ↓
independent verification
```

Do not shortcut the chain merely because a file became available.

---

# 80. Future Manifest Invariant

Any future manifest format should preserve:

```text
establish expected identity
      ↓
validate exact bytes
      ↓
parse those same bytes
      ↓
validate relationships
      ↓
only then trust records
```

---

# 81. Future Partial Invariant

Any resume optimization must establish that retained bytes remain compatible with the object currently being acquired.

Speed or bandwidth savings do not override provenance.

---

# 82. Future Filesystem Invariant

Any new write, promotion, or cleanup path should ask:

```text
What object was validated?

What object is being modified now?

Can the pathname have changed?

Can a link/junction redirect the operation?

Can an unrelated object inherit mutation authority?
```

Final SHA-256 checking does not replace safe filesystem mutation.

---

# 83. Future Route Invariant

Any new route family should preserve explicit ownership.

Ordinary protocol compatibility should be modeled deliberately.

Special protocol restrictions should remain explicit.

Unlisted physical backing files should remain unavailable by default.

---

# 84. Future Certificate Invariant

Certificate changes should preserve:

* user consent;
* least privilege;
* correct hostname behavior;
* correct EKU;
* current-state detection;
* platform-specific trust verification.

---

# 85. Future Selection Invariant

Any expansion of install selection should preserve:

```text
full inventory remains valid
+
selection schema remains validated
+
Downloader and Verifier agree
+
mandatory recovery state remains enabled
+
selected assets use unchanged integrity rules
```

Selection is an installation policy, not an integrity bypass.

---

# 86. Future Testing Invariant

A concrete defect that is fixed should leave behind either:

```text
automated regression coverage
```

or:

```text
a reproducible targeted control
```

that can be repeated against future revisions.

The best long-term result of finding a defect is not only correcting it once, but making recurrence easier to detect.

---

# 87. Engineering Principles Summary

```text
1. Preserve correct working behavior by default.

2. Require concrete evidence before functional changes.

3. Prefer the narrowest correct fix.

4. Treat generated artifacts as first-class code.

5. Validate the exact bytes that are consumed.

6. Keep physical and manifest recovery state coherent.

7. Never equate Found with Fixed.

8. Preserve truthful provenance.

9. Never resume incompatible partial state blindly.

10. Treat filesystem object identity as a trust boundary.

11. Bind writes and cleanup to intended managed objects where applicable.

12. Bound network acquisition by known resource expectations.

13. Keep storage layout separate from route authority.

14. Keep SNI state connection-local.

15. Separate local serving compatibility from upstream acquisition policy.

16. Keep Downloader mutation separate from Verifier confirmation.

17. Validate selection state without weakening asset integrity.

18. Test platform-specific behavior on the relevant platform.

19. Compare generated artifacts after Creator changes.

20. Freeze a release when no concrete blocker remains.
```

---

# 88. Release-Engineering Checklist

Before freezing a future release:

* [ ] exact Creator source identified;
* [ ] source compiles;
* [ ] `tabnanny` passes;
* [ ] generated Python programs compile;
* [ ] generated launchers are valid;
* [ ] no unexplained executable diff remains;
* [ ] manifest integrity checks pass;
* [ ] manifest replacement controls pass;
* [ ] cross-manifest checks pass;
* [ ] Downloader valid/invalid controls pass;
* [ ] partial/resume controls pass;
* [ ] filesystem path/object-identity controls pass;
* [ ] transfer-budget controls pass;
* [ ] recovery partial-commit controls pass;
* [ ] false-Fixed controls pass;
* [ ] Verifier passes;
* [ ] route ownership controls pass;
* [ ] unowned backing paths remain denied;
* [ ] designated protocol-specific routes retain their restrictions;
* [ ] SNI tests pass;
* [ ] certificate tests pass;
* [ ] install-selection tests pass;
* [ ] deterministic-generation tests pass;
* [ ] expected rejection tests pass;
* [ ] platform-sensitive checks pass;
* [ ] full Creator self-test passes;
* [ ] generated artifacts match expectations;
* [ ] no concrete release-blocking defect remains.

---

# 89. Final Engineering Perspective

The project became substantially more complex because the engineering question changed over time.

The early question was essentially:

```text
Can these resources be hosted locally?
```

The mature questions became:

```text
Are these the correct bytes?

Is this the correct logical resource?

Does the metadata agree?

Can interrupted recovery reconcile safely?

Can a partial be resumed truthfully?

Is the program still writing to the object it validated?

Can an unrelated filesystem object inherit cleanup authority?

Is this route actually authorized?

Does the generated package remain internally consistent?

Can the result be independently verified?
```

Those questions are what turned the project from a local hosting experiment into an integrity-aware offline preservation system.

---

# 90. Wiki Navigation

For user-facing operation:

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

## Next Page

**[20. Project Origin & Engineering Rationale](Project-Origin-and-Engineering-Rationale)**

## Return to Home

**[Home / Project Overview](Home)**
