# Known Limitations

> This page documents the known boundaries, non-goals, environmental dependencies, and trust limitations of the **Topaz Offline Download Server**.

The project is designed to preserve and locally serve supported Topaz model/support resources with strong integrity controls. It does **not** claim to emulate every Topaz network service, predict every future application change, or eliminate every platform/environment dependency.

---

# 1. Current Release Baseline

This page documents the known limitations of the current public project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The exact set of limitations can evolve as:

- Topaz applications change;
- new resource hosts appear;
- upstream assets move;
- operating systems change;
- certificate behavior changes;
- new application versions are tested.

---

# 2. The Project Is Not a General-Purpose Proxy

The Server Repeater is intentionally limited.

It is not designed to behave like:

```text
arbitrary request
      ↓
forward to Internet
      ↓
return remote response
```

Instead, it is designed around:

```text
known local assets
+
approved recovery discovery
+
controlled routing
```

This is a deliberate security and integrity boundary.

---

# 3. The Project Does Not Emulate All Topaz Services

The project focuses on model and support-resource delivery represented by the offline repository.

It does not automatically emulate unrelated services such as:

- licensing;
- account login;
- subscriptions;
- activation;
- cloud processing;
- telemetry backends;
- analytics;
- arbitrary application APIs;
- update services.

Therefore:

```text
offline model serving works
      ≠
every application feature works without Internet
```

---

# 4. Licensing and Activation Are Outside Scope

The project does not claim to bypass or replace:

- product licensing;
- license validation;
- account authentication;
- activation flows.

A supported application may still require its normal licensing state independently of model serving.

---

# 5. Cloud-Dependent Features Can Still Require Internet

Some Topaz features can depend on services beyond downloadable local models.

If a feature relies on:

- remote compute;
- account APIs;
- cloud orchestration;
- server-side processing;

the local Repeater does not automatically provide that service.

---

# 6. Support Is Based on Observed Infrastructure

The project can only support resource behavior that has been:

- identified;
- preserved;
- mapped;
- tested;
- or safely recovered.

A future Topaz release can introduce new infrastructure without warning.

Examples:

```text
new hostname
new URL pattern
new content format
new protocol behavior
new request semantics
```

The project may require an update or recovery cycle.

---

# 7. Future Application Versions Are Not Automatically Guaranteed

A later version can still be structurally compatible with the project while requesting assets not yet in the repository.

Therefore:

```text
architecture still works
```

does not imply:

```text
repository already contains everything that version needs
```

New versions should be tested.

---

# 8. Compatibility Is Not a Permanent Promise

Compatibility can change because the vendor may modify:

- hosts;
- resource paths;
- certificates;
- transport behavior;
- file formats;
- model packaging;
- request sequencing.

The project cannot guarantee indefinite compatibility with future releases.

---

# 9. Known-Compatible Does Not Mean Exhaustively Tested

A version can be considered supported based on representative tests.

That does not necessarily mean:

```text
every feature
every model
every workflow
every platform
```

has been exhaustively exercised.

Compatibility matrices should be interpreted as tested coverage, not mathematical proof of every possible path.

---

# 10. Application Support Can Be Feature-Dependent

Within one application version:

```text
feature A
```

may use only known assets while:

```text
feature B
```

requests a newly discovered resource.

So the application can appear:

```text
partially compatible
```

until the new resource is recovered.

---

# 11. Repository Completeness Is Dynamic

The repository is designed to grow.

A verified repository means:

```text
all current known state passes validation
```

It does not mean:

```text
no unknown future request can ever occur
```

Dynamic recovery exists specifically because completeness can evolve.

---

# 12. Unknown Requests Require Review

An unknown request is not automatically downloaded and trusted.

This can make the first run of a newly supported application less seamless.

The tradeoff is intentional:

```text
less automatic
      ↓
more controlled trust
```

---

# 13. Dynamic Recovery Requires Internet Availability

When an unknown approved asset is not already preserved locally, recovery can require temporary Internet access.

Conceptually:

```text
offline runtime discovers missing resource
      ↓
Internet restored
      ↓
Creator recovery
      ↓
repository updated
      ↓
return to offline use
```

If the upstream source is gone, recovery may not be possible.

---

# 14. Upstream Assets Can Disappear

A major long-term preservation limitation is that vendor-hosted assets may eventually be:

- removed;
- moved;
- replaced;
- blocked;
- renamed.

Once the source disappears, the only remaining usable copy may be a previously verified backup.

This is why verified backups matter.

---

# 15. Upstream Assets Can Change In Place

A URL can later serve different bytes.

That can create:

```text
same URL
+
different SHA-256
```

The project cannot automatically know whether that represents:

- a legitimate upstream update;
- CDN variation;
- a wrong mapping;
- corruption.

Such changes require investigation.

---

# 16. Authoritative SHA-256 Is Not Available for Every Asset

Some resources may lack a known authoritative hash.

In those cases, the project can still preserve:

- measured SHA-256;
- size;
- provenance;
- archive validity;
- source relationship.

But this is a different trust level from:

```text
preexisting authoritative SHA-256 match
```

---

# 17. Measured SHA-256 Does Not Retroactively Prove Authenticity

If the project first sees a file and then calculates:

```text
SHA-256 = X
```

that hash is useful for future consistency.

It does not, by itself, establish who authored or published the recovered file. If trusted reference metadata existed independently of the recovered bytes, a matching digest can establish byte identity to that reference, but SHA-256 alone is not a digital signature or proof of publisher identity.

---

# 18. ZIP Structural Validation Is Supplemental

If no authoritative hash exists, ZIP validation can establish:

- archive readability;
- CRC validity;
- expected members.

But:

```text
valid ZIP
      ≠
cryptographically authenticated vendor archive
```

This distinction remains.

---

# 19. CRC Is Not a Cryptographic Trust Anchor

ZIP CRC is useful for detecting accidental corruption.

It is not equivalent to SHA-256.

A structurally valid archive can still be the wrong archive.

---

# 20. HTTPS Does Not Prove Correct Content

HTTPS protects transport.

It does not prove:

```text
the returned bytes are the expected model
```

A valid HTTPS source can still return:

- a newer file;
- a different file;
- a binary error object;
- unexpected content.

Content integrity checks remain necessary.

---

# 21. HTTP Legacy Behavior Can Still Exist

Some legacy application behavior may use HTTP.

The project can preserve an HTTP-facing alias while preferring HTTPS for recovery where possible.

This means the runtime environment can still intentionally expose selected HTTP routes for compatibility.

---

# 22. HTTP Is Not Preferred as First Trust Authority

Where an approved HTTPS twin exists, HTTP should not be the first choice for establishing trusted recovery bytes.

The project keeps application compatibility and retrieval trust separate.

---

# 23. Redirect Behavior Can Change Upstream

Recovery logic can depend on redirect handling.

A vendor can change:

```text
original URL
      ↓
redirect target
```

at any time.

That can require a project update or manual review if the new redirect crosses an unapproved trust boundary.

---

# 24. Partial Files Have Provenance Risk

Partial-transfer resume is inherently stateful.

A partial can become unsafe if:

- source changes;
- protocol changes;
- redirect target changes;
- prior attempt was rejected.

The project mitigates this, but partial handling remains a complex trust boundary.

---

# 25. Interrupted Transfers Can Leave Residual State

An interrupted or rejected transfer can leave:

- partial file;
- temporary candidate;
- report state.

That is not itself a defect.

The important requirement is that residual state not be silently promoted as trusted content.

---

# 26. Recovery Is Not a Single Atomic Filesystem Transaction

Recovery can involve several separate state writes:

```text
physical file
Discovered Assets
Server Assets
Manifest Index
Error.txt status
```

A crash or write failure can interrupt the sequence.

The project uses reconciliation and verification to recover from these partial states.

---

# 27. Power Failure Can Leave Incomplete State

A machine shutdown during:

- download;
- manifest write;
- recovery;
- certificate update;

can leave incomplete state.

The normal response is to rerun:

```text
Creator
Downloader
Verifier
```

as appropriate.

---

# 28. Filesystem Reliability Still Matters

The project cannot protect against every underlying storage failure.

Possible issues include:

- bad sectors;
- filesystem corruption;
- controller problems;
- disconnected network volume;
- unreliable removable media.

SHA-256 can detect many content changes, but it cannot prevent hardware failure.

---

# 29. Disk Space Must Be Sufficient

Large assets require significant space.

Repairs can temporarily require:

```text
old file
+
new candidate
```

at the same time.

Running out of disk space can interrupt otherwise valid operations.

---

# 30. FAT32 Is Not Suitable for a Full Large Repository

FAT32 has a per-file size limit of approximately 4 GB.

Some model/support archives can exceed that.

Use a filesystem capable of storing large files.

---

# 31. Network Filesystems Can Behave Differently

A repository stored on SMB/NFS or another network filesystem can expose differences in:

- locking;
- rename semantics;
- latency;
- partial writes;
- permissions.

The project is most predictable on a local filesystem.

---

# 32. Cloud-Synced Live Directories Can Cause Races

Running the active project inside a cloud-synchronized folder can introduce:

- conflict copies;
- concurrent replacements;
- delayed writes;
- file renames;
- TOCTOU-like behavior.

Prefer backing up verified snapshots rather than actively synchronizing integrity-sensitive working files during operation.

---

# 33. Case Sensitivity Differs Across Platforms

Windows commonly treats filenames case-insensitively.

Linux commonly does not.

A path that works on Windows may fail on Linux if case differs.

Use generated paths exactly.

---

# 34. Path-Length Behavior Can Differ

Deep mirrored URL paths can create long filesystem paths.

On Windows especially, long-path behavior can depend on OS and runtime configuration.

A short project root reduces this risk.

---

# 35. File Permissions Can Break Cross-Platform Moves

Moving a repository between systems can alter:

- ownership;
- execute bits;
- ACLs;
- read/write permissions.

After migration, rerun the Verifier and platform setup.

---

# 36. Python Availability Is an External Dependency

The project requires a working Python environment.

Possible platform issues include:

- Python not installed;
- wrong launcher;
- Microsoft Store alias;
- incompatible path;
- incorrect interpreter selected.

The project cannot repair a broken Python installation by itself.

---

# 37. `curl` Availability Is an External Dependency

The Downloader has used `curl` for transfer operations.

If `curl` is unavailable or broken, downloads can fail even though the generated Python code is correct.

---

# 38. Pylint Is Not a Runtime Dependency

Pylint is used for development/static analysis.

A missing Pylint installation does not mean the runtime tools are unusable.

---

# 39. Operating-System Trust Stores Differ

Certificate installation behavior differs across:

- Windows;
- Linux distributions;
- macOS.

A helper that works on one platform does not prove equivalent trust behavior on another.

---

# 40. Linux Trust-Store Layout Varies by Distribution

Different Linux distributions can use different certificate-management tools and paths.

The generated workflow targets supported environments, but unusual distributions may require adaptation.

---

# 41. Application Trust Stores Can Differ from OS Trust Stores

A client application may use:

- the system trust store;
- its own embedded trust store;
- certificate pinning.

If an application uses a separate trust mechanism, OS-level certificate installation may not be sufficient.

---

# 42. Certificate Pinning Can Break Local HTTPS

If a future application version pins a vendor certificate or public key, a locally trusted replacement certificate may no longer be accepted.

The project cannot guarantee compatibility with future pinning behavior.

---

# 43. Short-Lived Certificate Rotation Is Intentional

The project’s short-lived certificate policy means certificate regeneration can happen frequently.

This can surprise users expecting one permanent certificate.

It is not inherently a fault.

---

# 44. Certificate Trust Is Machine-Specific

Installing trust on the server machine does not automatically trust the certificate on another LAN client.

Each client trust context may need appropriate setup.

---

# 45. LAN Routing Requires Stable Addressing

A server IP change can break client hostname mappings.

Users may need:

- DHCP reservation;
- static IP;
- updated hosts entries.

The project cannot guarantee LAN addressing remains stable.

---

# 46. Firewalls Can Block Correctly Configured Servers

Even with correct:

```text
hosts
certificate
Repeater
```

a firewall can prevent client connectivity.

Firewall behavior is external to repository integrity.

---

# 47. Public Internet Exposure Is Not a Supported Deployment Model

The Repeater is intended for:

```text
localhost
```

or:

```text
trusted LAN
```

It is not designed as a hardened public Internet service.

---

# 48. NAT / Router Port Forwarding Is Not Recommended

Publishing the Repeater through a router changes the threat model substantially.

The local certificate and route architecture are not intended for public hosting.

---

# 49. Multiple Repeater Instances Can Conflict

Running more than one Repeater on the same ports can produce:

- bind errors;
- stale certificate presentation;
- confusing logs;
- wrong build serving.

Use one intended active instance.

---

# 50. Multiple Creator Runs Can Race

Running multiple Creators against the same active project state can race while writing:

- manifests;
- generated tools;
- reports.

Use one active Creator operation at a time.

---

# 51. Multiple Downloaders Can Race

Concurrent Downloader processes can interfere with:

- partial files;
- temporary candidates;
- final promotion;
- repair reporting.

Use one active Downloader per repository unless explicitly supported by a future release.

---

# 52. Manual Manifest Editing Is Unsupported for Normal Use

Generated manifests are integrity-sensitive.

Manual changes can break:

- Manifest Index;
- schema assumptions;
- cross-manifest invariants;
- recovery provenance.

Use the Creator for normal state changes.

---

# 53. Manual Hash Replacement Is Not a Valid Repair

If a file hash differs from the expected value, changing the expected hash to match the current file does not establish trust.

The cause of the mismatch must be understood.

---

# 54. Manual Error.txt Cleanup Can Hide Problems

Deleting unresolved entries can make the project appear cleaner without actually fixing:

- missing asset;
- missing manifest record;
- recovery conflict.

Do not use deletion as a substitute for recovery.

---

# 55. Manual File Copying Can Bypass Provenance

Copying an unknown file into the expected path can create a file that:

```text
exists
```

but has no trusted source relationship.

The Downloader/Verifier may reject it, and the project should not silently promote it.

---

# 56. Same Filename Is Not Sufficient Identity

This limitation is especially important when manually organizing repository content.

Two resources can share a filename but differ by:

- host;
- path;
- application;
- hash;
- size.

Do not merge them based on name alone.

---

# 57. Same Hash Does Not Automatically Establish Semantic Identity

Two files with identical bytes are physically identical.

But the project can still preserve multiple logical request identities.

Deduplication should not erase useful route/provenance context.

---

# 58. Logical Inventory Count Can Exceed Physical File Count

This is not an error.

Aliases and shared assets can produce:

```text
many logical records
      ↓
fewer unique physical files
```

Users should not expect the two counts to match.

---

# 59. Found Count Can Differ from Fixed Count

This is also expected.

`Found` means the system located the relevant target/state.

`Fixed` means the unresolved condition was actually corrected.

---

# 60. Verifier PASS Does Not Mean Future Requests Are Covered

A clean Verifier proves current known state.

It cannot predict a future application request that has never been observed.

---

# 61. Verifier PASS Does Not Prove Licensing Works

The Verifier checks repository integrity.

It does not validate:

- account state;
- subscription state;
- license activation;
- vendor backend availability.

---

# 62. Repeater PASS Does Not Prove Repository Integrity

A server can successfully serve a file even if that file was later altered.

Use the Verifier after repository changes.

---

# 63. TLS PASS Does Not Prove Model Correctness

A successful TLS handshake proves local transport trust.

It does not prove the served model bytes match expected integrity.

---

# 64. Application Acceptance Does Not Prove Authenticity

An application may accept content that does not match the project’s authoritative hash.

The project intentionally treats application acceptance as weaker evidence than integrity verification.

---

# 65. Static Analysis Does Not Prove Runtime Correctness

A high Pylint score is useful.

It does not prove:

- recovery correctness;
- no TOCTOU;
- no route bug;
- no partial-file bug.

Functional tests remain necessary.

---

# 66. Self-Test Coverage Is Finite

The self-test covers known behaviors.

It cannot prove the absence of every possible bug.

A new environment or application version can still expose an untested edge case.

---

# 67. Regression Tests Reflect Known Defects

Targeted tests are strongest for issues already understood.

Unknown classes of defects can still exist.

This is normal for any complex software system.

---

# 68. Release Validation Cannot Guarantee Future Environments

A release can be clean on:

```text
current Windows
current Linux
current macOS
```

while a future OS update changes:

- certificate behavior;
- Python compatibility;
- trust store;
- permissions.

Retesting after major environment changes is appropriate.

---

# 69. Python Version Changes Can Expose New Issues

A future Python release can change:

- warnings;
- SSL behavior;
- subprocess behavior;
- path handling;
- deprecated APIs.

A working build should be retested when moving to a significantly newer interpreter.

---

# 70. Windows Store Python Can Behave Differently

The Microsoft Store alias/install path can confuse command resolution.

The project cannot guarantee:

```text
python
```

always launches the intended interpreter.

Users may need:

```text
py
```

instead.

---

# 71. Linux May Not Provide `python`

Some Linux systems only expose:

```text
python3
```

This is normal.

---

# 72. macOS Python Environment Can Differ

macOS system/runtime changes can affect Python and certificate tooling.

Use a known working Python 3 environment.

---

# 73. Certificate Removal Can Require Elevation

Removing a project certificate is a system-level action.

If elevation is canceled, cleanup remains incomplete.

---

# 74. Certificate File Deletion Does Not Remove Trust

Deleting a certificate file from the project directory is not equivalent to removing it from the operating-system trust store.

Use the generated removal helper.

---

# 75. Restoring `Certs` Does Not Restore System Trust

A filesystem backup does not necessarily preserve operating-system certificate-store entries.

After a restore or machine migration, trust installation may need to be repeated.

---

# 76. System Clock Can Break TLS

If system time is wrong, a valid generated certificate may appear:

- expired;
- not yet valid.

The project cannot compensate safely for a badly incorrect system clock.

---

# 77. DNS Caching Can Delay Routing Changes

Even after hosts/DNS changes, the application or OS may retain stale resolution.

Users may need to:

- flush DNS;
- restart application;
- restart client machine in stubborn cases.

---

# 78. Application-Level DNS Caching Can Persist

Some applications cache network information independently.

The Repeater cannot force another process to discard its cache.

---

# 79. Antivirus Can Interfere

Endpoint security can:

- quarantine generated scripts;
- lock files;
- delay file promotion;
- scan huge archives;
- slow SHA-256 operations.

The project cannot fully control third-party endpoint-security behavior.

---

# 80. Antivirus Exclusions Carry Risk

If an exclusion is required for performance or false positives, it should be narrow and intentional.

The project does not recommend disabling security globally.

---

# 81. Backup Software Can Interfere with Live State

Concurrent backup software can read or temporarily lock:

- manifests;
- partials;
- large files.

Prefer backing up a stable verified snapshot where possible.

---

# 82. Backup Restore Can Produce Mixed Generations

If a restore combines:

```text
old manifests
+
new files
+
different generated tools
```

the repository may fail verification.

Restore matched sets or rerun the current Creator.

---

# 83. Old Backups May Not Contain Later Discoveries

A backup taken before later runtime recovery will naturally lack those assets.

After restoring an older backup, new unknown requests may reappear.

---

# 84. Historical Assets Can Be Irreplaceable

An old model may no longer be available upstream.

If no backup exists, dynamic recovery cannot recover bytes that no longer exist at any approved source.

---

# 85. The Project Cannot Create Missing Vendor Assets

The Creator can map, preserve, and recover known resources.

It cannot reconstruct an unavailable model from metadata alone.

---

# 86. Hashes Do Not Reconstruct Files

Knowing:

```text
SHA-256 = X
```

does not allow the project to regenerate the original file.

Hashes verify bytes; they do not contain the bytes.

---

# 87. Manifest Metadata Is Not a Backup of the Model

A manifest can preserve:

- URL;
- size;
- SHA-256;
- path.

But without the physical asset or an available source, the actual file cannot be restored.

---

# 88. Recovery Can Fail Permanently

Some recovery items can remain unresolved if:

- source is gone;
- source changed incompatibly;
- asset cannot be authenticated;
- request falls outside supported scope.

Visible unresolved state is preferable to false success.

---

# 89. Not Every Error Should Be Auto-Repaired

Some failures require human review.

Examples:

- authoritative hash conflict;
- new hostname;
- new redirect behavior;
- incompatible manifest state;
- unknown source.

Automation stops where trust becomes ambiguous.

---

# 90. New Hostnames Require Deliberate Review

A newly observed hostname could represent:

- model infrastructure;
- telemetry;
- licensing;
- unrelated service.

It should not automatically be added to the Repeater/certificate scope.

---

# 91. New Protocols May Require New Design

If a future application uses:

- HTTP/2-specific behavior;
- QUIC/HTTP/3;
- another transport;
- custom protocol;

the current Repeater architecture may require modification.

The project should not claim support until tested.

---

# 92. WebSocket or Streaming APIs Are Not Automatically Supported

The Repeater is designed around the resource-serving behavior represented in the project.

A future feature using persistent bidirectional or streaming APIs may fall outside current behavior.

---

# 93. Dynamic API Semantics Are Not Equivalent to Static Asset Serving

A model file request is usually well suited to local mirroring.

A dynamic API response may depend on:

- user account;
- server state;
- request body;
- time;
- cloud logic.

The project does not generically emulate such services.

---

# 94. Compressed / Encoded HTTP Variants Can Change Behavior

If a future resource server uses content negotiation or dynamic encoding in a new way, local mapping may require updates.

Byte-level identity must still remain clear.

---

# 95. CDN Behavior Can Vary by Region

A CDN can serve different:

- redirects;
- hostnames;
- headers;
- edge behavior;

depending on region.

A recovery path observed in one location may not be identical everywhere.

The project should rely on integrity and approved source logic rather than assumptions about CDN uniformity.

---

# 96. Proxy/VPN Environments Can Change Network Behavior

A corporate proxy, VPN, filtering DNS service, or security gateway can alter:

- DNS;
- redirects;
- TLS;
- HTTP responses.

Such environments can interfere with both download and local serving behavior.

---

# 97. Captive Portals Can Return HTML

A network that requires browser sign-in can return HTML to asset requests.

The project can reject obvious wrong content, but the underlying network must still be corrected.

---

# 98. Offline Mode Can Mask Missing Assets Until a Feature Is Used

A repository can appear complete for days until a rarely used feature requests a resource not yet preserved.

This is expected in a discovery-based environment.

---

# 99. Application Caches Can Hide Missing Requests

If a model is already cached locally by the application, the Repeater may not see the request during testing.

This can make compatibility testing less exhaustive than it appears.

---

# 100. Application Cache Can Also Hide Successful Recovery

After recovery, an application may continue using cached failure/response state.

Restarting the application can be necessary.

---

# 101. Runtime Behavior Can Differ by OS

The same Topaz application version can potentially:

- request different support files;
- use different paths;
- behave differently under Windows vs. macOS.

Cross-platform application testing is therefore valuable.

---

# 102. Runtime Behavior Can Differ by Hardware

Some applications can choose models/features based on:

- GPU;
- CPU;
- architecture;
- available acceleration.

That can alter which assets are requested.

A repository tested on one hardware profile may not exercise every request path.

---

# 103. AVX / Platform Profiles Can Affect Asset Selection

Certain application generations can use platform-specific or hardware-specific resources.

A repository should not assume that one hardware profile exercises all possible asset variants.

---

# 104. GPU Vendor Differences Can Expose Different Paths

A system with NVIDIA, AMD, Intel, or Apple hardware may trigger different model/runtime dependencies.

This can affect compatibility testing.

---

# 105. Large Repositories Are I/O Intensive

Full verification can take significant time.

This is an unavoidable consequence of reading large files to calculate cryptographic hashes.

The project prioritizes correctness over instant verification.

---

# 106. First Verification Can Be Slower Than Later Runs

Filesystem cache can make later runs faster.

Timing differences do not necessarily indicate a logic change.

---

# 107. Very Large Archives Can Be Expensive to Validate

The project avoids redundant deep ZIP scans when authoritative hashes exist, but some unpinned archives still require structural validation.

This can be time-consuming.

---

# 108. Debug Modes Weaken Assurance

Development controls such as:

```text
DEBUG_SKIP_FILE_SHA256_SCAN
```

exist for engineering scenarios.

A run performed with integrity checks bypassed should not be represented as a fully verified repository.

---

# 109. Development Test Builds Are Not Stable Releases

Internal development candidates are engineering checkpoints rather than separate stable user releases.

They can contain:

- experimental fixes;
- diagnostic code;
- temporary comments;
- not-yet-final behavior.

Public users should use the stable Build 262 package.

---

# 110. Internal Test Number Does Not Equal Version Number

The public version/build identifies the release.

Internal test numbers describe development iterations.

These should not be confused.

---

# 111. Developer Artifacts Can Become Stale

Old:

- test outputs;
- generated scripts;
- manifests;
- launchers;

can accidentally remain in the active directory.

Users should keep the active runtime set unambiguous.

---

# 112. Generated Tools Should Not Be Mixed Across Builds

The generated programs share assumptions about:

- manifests;
- paths;
- schema;
- recovery behavior.

Mixing them can produce undefined or misleading results.

---

# 113. Generated Tools Are Not Intended for Independent Manual Evolution

If the Downloader needs a functional change, the preferred fix is normally:

```text
update Creator/template
      ↓
regenerate Downloader
```

not:

```text
hand-edit generated Downloader permanently
```

---

# 114. The Creator Is a Single Point of Generation Logic

Because the Creator emits multiple related tools and manifests, a Creator defect can propagate across generated artifacts.

This is why generated artifact comparison and self-test are required.

---

# 115. Independent Verifier Is Operationally Independent, Not Supply-Chain Independent

The Downloader and Verifier are separate generated programs.

That provides useful operational separation.

However, both originate from the same Creator release.

Therefore, this is not equivalent to two completely independent software supply chains.

---

# 116. Self-Verification Cannot Eliminate All Shared-Code Risk

If the same incorrect assumption is embedded in both:

```text
Downloader
```

and:

```text
Verifier
```

they could theoretically agree on the wrong rule.

Targeted tests and source review help reduce this risk.

---

# 117. External Authoritative Metadata Remains Valuable

Where trustworthy external:

- SHA-256;
- size;
- release metadata;

exists, it strengthens the project beyond purely self-generated evidence.

---

# 118. There Is No Guarantee of Bit-for-Bit Reproducibility Across Every Environment

Generated source/manifests can often be deterministic, but environmental differences can affect:

- newline handling;
- paths;
- platform helpers;
- certificate material;
- timestamps.

Reproducibility claims should be scoped carefully.

---

# 119. Certificate Material Is Expected to Differ

Because certificates are generated dynamically and expire/rotate, certificate files should not be expected to remain byte-identical forever.

That does not imply the rest of the generated package changed.

---

# 120. Platform Helpers Are Intentionally Different

Windows, Linux, and macOS launchers have different syntax and privilege mechanisms.

Generated helper files should not be expected to match across platforms.

---

# 121. Exact Console Output Can Evolve

Exact console wording can evolve; behavior and meaning are the stable reference points.

Minor changes in:

- spacing;
- wording;
- progress display;

can occur without changing behavior.

---

# 122. Do Not Script Against Cosmetic Output Without Need

Automation based on exact console strings can break if wording changes.

Where possible, use structured reports or final exit behavior instead.

---

# 123. Exit-Code Semantics Can Be More Stable Than Text

For development automation, structured exit status is generally a better signal than matching a cosmetic sentence.

However, users should follow the current release behavior rather than assume undocumented exit codes.

---

# 124. Not Every Diagnostic Warning Is Fatal

Operating-system tools can emit warnings during:

- trust-store updates;
- network operations;
- filesystem operations.

The final verified state matters more than the presence of any one warning line.

---

# 125. Not Every PASS Means Everything Passed

A tool can print a PASS for one section while another section fails.

Always read the final summary.

---

# 126. Not Every REJECTED Means Failure

An intentionally invalid self-test item can be rejected as expected.

Context matters.

---

# 127. Not Every Missing File Is a Defect in the Tool

A missing asset can result from:

- upstream removal;
- unavailable network;
- incomplete repository;
- restored older backup.

The tool can report the problem correctly even if it cannot fix it.

---

# 128. Not Every Unknown Request Is a Bug

A new application version can legitimately request a previously unseen resource.

The discovery/recovery system exists for this case.

---

# 129. Not Every New Request Should Become Inventory

The request may be unrelated to offline model serving.

Human or rule-based scope review is still needed.

---

# 130. Not Every Compatibility Problem Is Recoverable

If the application changes its protocol or trust model fundamentally, adding one more asset may not solve the problem.

A code update may be required.

---

# 131. Not Every Upstream Change Should Be Accepted Automatically

If a known asset changes hash, the safe response is investigation.

Blindly accepting every upstream change would weaken long-term preservation.

---

# 132. Historical Preservation Can Conflict with “Latest Only” Behavior

The project intentionally preserves older assets for legacy compatibility.

This can increase:

- storage use;
- inventory size;
- complexity.

That is a tradeoff for long-term offline support.

---

# 133. Storage Deduplication Has Limits

Only resources proven safe to share should map to one physical file.

Some seemingly duplicate assets may need to remain separate because their logical relationships differ.

---

# 134. Manifest Complexity Grows with Discovery

As the project learns more aliases and recovered assets, manifest state becomes more complex.

This increases the importance of:

- reconciliation;
- deterministic generation;
- independent verification.

---

# 135. Backups Can Become Large

A complete verified repository can consume substantial storage.

Keeping multiple versioned backups can require much more capacity than the active repository alone.

---

# 136. Backup Frequency Is a User Tradeoff

Frequent backups improve preservation but consume storage and time.

A practical strategy is to snapshot after meaningful verified changes, especially:

- new recovered assets;
- stable release upgrades;
- large repair events.

---

# 137. External Drive Backups Have Their Own Risks

Removable storage can fail or be accidentally disconnected.

Use the Verifier after restoration.

For irreplaceable historical assets, more than one verified backup is prudent.

---

# 138. No Backup Strategy Is Perfect

The project provides integrity verification but not automatic redundancy management.

Users remain responsible for:

- backup media;
- retention;
- off-machine copies;
- storage health.

---

# 139. The Project Does Not Automatically Monitor Drive Health

SMART monitoring, RAID health, filesystem scrubbing, and media replacement are outside project scope.

They can still be valuable for large preservation repositories.

---

# 140. The Project Does Not Automatically Encrypt the Repository

At-rest encryption is an operating-system/storage decision.

The project focuses on asset integrity and local serving.

---

# 141. Encryption Can Affect Performance

Using encrypted volumes can reduce throughput on some systems.

The integrity model still works, but hashing/download speed can change.

---

# 142. The Project Does Not Manage User Accounts

There is no general multi-user account system for Repeater access.

Deployment assumes a trusted local machine or LAN.

---

# 143. The Project Does Not Provide Public Authentication

Because the Repeater is not intended for public Internet exposure, it does not aim to be a hardened authenticated public file server.

---

# 144. LAN Clients Share the Same Repository State

A LAN deployment serves one repository state to multiple clients.

If those clients require different incompatible asset versions under the same exact logical identity, additional design may be needed.

---

# 145. Multi-Version Application Coexistence Can Expose Conflicts

Different application versions can occasionally expect different resources at the same or related paths.

The manifest/alias model can handle many cases, but true logical conflicts may require explicit version-aware handling.

---

# 146. Same URL with Different Required Bytes Is a Hard Conflict

If two application versions require:

```text
same protocol
same hostname
same path
```

but genuinely different bytes, simple static serving cannot satisfy both simultaneously without additional context.

This is an inherent routing limitation.

---

# 147. Version-Aware Routing Is Not Assumed Everywhere

The current architecture primarily uses request identity such as:

- protocol;
- hostname;
- path.

It should not be assumed to have access to the calling application’s exact version for every request.

---

# 148. User-Agent-Based Routing Would Have Tradeoffs

If future compatibility required using headers such as User-Agent to distinguish versions, that would need explicit design and testing.

It should not be introduced casually because it changes route identity semantics.

---

# 149. Request Bodies Can Complicate Dynamic APIs

Static GET-style resource serving is straightforward.

If future endpoints rely on request bodies or dynamic POST semantics, current routing may not be sufficient.

---

# 150. Signed URLs Can Expire

If Topaz introduces short-lived signed asset URLs, long-term direct recovery may become harder.

The project would need a strategy that preserves stable logical identity separately from temporary query tokens.

---

# 151. Query Parameters Can Matter

Two URLs differing only by query string can either:

- represent the same asset;
- represent different responses.

The project must treat query normalization carefully.

Do not assume query parameters are always irrelevant.

---

# 152. CDN Tokenization Can Complicate Identity

Temporary CDN signatures can make observed URLs look unique even when content is shared.

Recovery logic must distinguish stable asset identity from ephemeral delivery tokens.

---

# 153. HTTP Headers Can Matter

Future upstream behavior could depend on headers such as:

- authorization;
- range;
- accept-encoding;
- user-agent.

The current project should not be assumed to reproduce every possible header-dependent service.

---

# 154. Range Requests Can Affect Large Assets

Large file transfers may use ranges.

Server behavior must remain compatible with the application’s expectations where ranges are used.

Unusual future range semantics may require additional testing.

---

# 155. Resume Semantics Depend on Source Stability

A range-based resume assumes the remote object has not changed underneath the partial.

If the upstream object changes mid-transfer, a safe client should re-establish integrity rather than blindly concatenate bytes.

---

# 156. Content-Length Is Not Enough

A correct content length does not prove:

- correct file;
- correct version;
- correct bytes.

SHA-256 remains stronger where available.

---

# 157. MIME Type Is Not Enough

A server can send a plausible MIME type for wrong content.

Do not treat content type as an integrity authority.

---

# 158. File Extension Is Not Enough

A `.zip`, `.tz`, `.json`, or `.xml` suffix does not prove content correctness.

---

# 159. File Timestamps Are Not Trust Evidence

Modification times can be copied, preserved, or altered independently of content.

Use hashes and manifests.

---

# 160. File Ownership Is Not Trust Evidence

A file owned by the expected user can still contain incorrect bytes.

Permissions are operational metadata, not cryptographic identity.

---

# 161. Repeater Logs Are Not Integrity Proof

A log line saying a file was served proves only that the Repeater attempted/served that path.

It does not independently prove the file remains valid.

---

# 162. Reports Are Not Authoritative Inventory

Repair and recovery reports help explain workflow state.

They do not replace:

```text
Manifest Index
Server Assets
Discovered Assets
Verifier
```

---

# 163. Error.txt Is Not an Allowlist

A URL appearing in `Error.txt` does not automatically make it approved for permanent recovery.

The Creator/rules still determine whether it belongs in scope.

---

# 164. Recovery Reruns Depend on Preserved State

If users manually delete:

- Discovered Assets;
- Error.txt;
- recovered reports;

the Creator may lose information needed to reconcile a previous partial recovery.

Preserve state until verification completes.

---

# 165. Migration Can Reject Old State

A newer Creator can refuse to carry forward old state if it no longer satisfies current rules.

This is intentional.

Migration is not unconditional acceptance.

---

# 166. Old Manifests Are Not Permanent Authorities

A manifest once trusted can become stale relative to:

- current schema;
- current repository;
- current recovery state.

Use the current release’s generated state.

---

# 167. The Manifest Index Cannot Prevent All External Modification

The index can detect mismatches.

It cannot physically prevent another process from modifying files.

Filesystem permissions and environment security still matter.

---

# 168. TOCTOU Mitigation Does Not Eliminate All Concurrency Risks

Authenticating and parsing the same bytes closes a specific manifest race.

Other concurrent operations can still cause problems if multiple project tools modify the same active state at once.

Use serialized operations.

---

# 169. The Verifier Is Read-Heavy

Full verification can create substantial disk I/O.

On systems with limited storage performance, this can affect other applications.

---

# 170. Full Reverification Is Not Instant

The project intentionally favors strong integrity evidence over minimal runtime cost.

Users should plan time for large repository scans.

---

# 171. Verification Frequency Is a Tradeoff

Running the Verifier after every read-only server request is unnecessary and expensive.

A practical cadence is after:

- repository changes;
- repairs;
- recovery;
- upgrades;
- restores.

---

# 172. Runtime Serving Does Not Rehash Every File on Every Request

The architecture relies on the repository being verified separately.

Rehashing multi-gigabyte files on every request would be prohibitively expensive.

---

# 173. Post-Verification Modification Is Still Possible

If another process alters a file after the Verifier finishes, the Repeater can later read changed bytes.

This is why protecting the repository and reverifying after changes matters.

---

# 174. Read-Only Storage Can Improve Preservation

A verified archival copy can be made read-only.

However, the active working repository must remain writable for:

- recovery;
- repair;
- manifest updates.

---

# 175. The Project Does Not Automatically Sandbox Topaz Applications

The Repeater controls local resource serving.

It does not restrict what other network connections the application may attempt.

Host/DNS rules and external firewall policy remain separate.

---

# 176. The Project Does Not Automatically Block Telemetry

Unless explicitly configured elsewhere, model serving does not imply every unrelated remote request is blocked.

Do not assume “offline models” equals “all network activity disabled.”

---

# 177. The Project Does Not Guarantee Privacy Against the Application

If a Topaz application sends unrelated network traffic and the network allows it, the Repeater does not automatically stop that traffic.

---

# 178. Hosts File Changes Affect the Whole System

Redirecting Topaz hostnames through the system hosts file affects all applications on that machine using those hostnames.

Use this intentionally.

---

# 179. Misconfigured Hosts Entries Can Break Normal Online Access

If a hostname is left pointing locally when the Repeater is not running, normal access to that host can fail.

The user must understand whether the machine is in offline-server mode.

---

# 180. DNS Override Can Affect Other Topaz Products

A hostname shared across products can route all matching requests to the local server.

The manifest/repeater must therefore know which paths it owns.

---

# 181. Unknown Paths on Known Hosts Can Still Occur

A host being supported does not mean every path is known.

Unknown-path handling remains important.

---

# 182. Route Ownership Must Be Maintained as Inventory Grows

As more routes are added, accidental overlap becomes possible.

Regression tests are needed to ensure HTTP/HTTPS and host-specific ownership remains correct.

---

# 183. Embedded Test Routes Are Project-Specific

Routes such as:

```text
/v1/downloader-test.txt
/v1/brisque.xml
```

are local test/support mechanisms.

They should not be mistaken for proof that arbitrary upstream paths are supported.

---

# 184. Test Resources Do Not Exercise Every Large-File Behavior

A small embedded file can validate routing and basic transfer.

It does not reproduce every condition associated with:

- multi-gigabyte downloads;
- partial resume;
- disk exhaustion;
- long hash scans.

Large-file tests remain useful.

---

# 185. Release Test Environments Are Finite

No release can practically test:

```text
every OS version
every Python version
every filesystem
every network stack
every Topaz version
every hardware profile
```

Compatibility claims are limited to environments that have actually been tested or otherwise verified.

---

# 186. “No Known Release-Blocking Defect” Is Not a Guarantee of No Bugs

A release can pass extensive testing while still containing unknown defects.

This is normal software engineering.

The project’s approach is to:

```text
reproduce concrete issue
      ↓
apply narrow fix
      ↓
add regression test
```

---

# 187. User Reports Can Reveal New Edge Cases

Real-world environments can expose:

- unusual storage;
- uncommon Linux distributions;
- enterprise proxies;
- new Topaz hosts;
- new model paths.

Such reports can expand future test coverage.

---

# 188. Cross-Version Changelog Is Not a Formal Security Audit

The changelog records known engineering changes.

It should not be interpreted as an exhaustive proof that every line of code has undergone formal security certification.

---

# 189. Static Analysis Is Not Formal Verification

Pylint and source review improve quality.

They are not mathematical proofs of program correctness.

---

# 190. Hash Integrity Is Not Code-Signing

SHA-256 can prove byte equality to an expected digest.

It does not itself identify who published the file unless the expected digest comes from a trusted source.

---

# 191. Local Certificates Are Not Public CA Certificates

The project’s local TLS certificate is for the controlled offline environment.

It should not be treated as a general-purpose publicly trusted certificate.

---

# 192. Private Key Protection Still Matters

Anyone with access to the local private key material can potentially impersonate the local Repeater within that trust context.

Protect the `Certs` area and machine appropriately.

---

# 193. Shared LAN Trust Increases Exposure

Installing the local certificate on multiple client machines expands the trust footprint.

Do so only for intended clients on a trusted LAN.

---

# 194. Certificate Cleanup Is Per Client

Removing trust from the server does not automatically remove trust from every LAN client where the certificate was installed.

Each trust store may need cleanup.

---

# 195. Machine Cloning Can Duplicate Trust State

Cloning a machine can copy:

- project files;
- certificate stores;
- hosts entries.

Review trust/network configuration on the cloned system.

---

# 196. Virtual Machines Add Another Networking Layer

VMs can introduce:

- NAT;
- bridged networking;
- host-only networking;
- separate trust stores.

A working host setup does not automatically transfer into the VM.

---

# 197. Containers Are Not a Tested Replacement for Host Integration

A container could theoretically run parts of the project, but:

- host networking;
- certificate trust;
- hosts/DNS;
- filesystem mapping;

make this a separate deployment model.

Do not assume container support unless specifically tested.

---

# 198. Remote Access Tools Can Change Network Context

Running the server on one machine while controlling it remotely does not change the need for correct:

- client DNS;
- certificate trust;
- LAN reachability.

---

# 199. Sleep/Hibernate Can Interrupt Long Transfers

A machine entering sleep can interrupt:

- downloads;
- verification;
- serving.

Resume behavior depends on the operating system and current transfer state.

---

# 200. Sudden Reboot Can Leave Partials

After an unexpected reboot:

```text
run current tools again
```

rather than assuming the previous operation finished.

---

# 201. Repeater Availability Depends on the Host Staying Awake

A LAN client cannot use the server while the host machine is powered off or asleep.

---

# 202. Certificate Rotation Can Interact with Long-Lived Connections

A client with an existing TLS session may continue using that connection while the server later rotates certificate state for new sessions.

Restarting server/client can simplify debugging.

---

# 203. Short Certificate Lifetime Can Make Manual Testing Time-Sensitive

Build 262 uses a 30-minute certificate lifetime. A certificate can therefore expire during a long debugging session even when nothing else is wrong.

Restart the current launcher when needed so the normal certificate lifecycle can create current material.

---

# 204. System Time Synchronization Is Important

Large clock drift can make certificate debugging misleading.

Correct the clock before changing certificate code.

---

# 205. Trust-Store Caches Can Delay Certificate Changes

Some operating systems/applications may cache certificate decisions.

A restart may be needed after removal or replacement.

---

# 206. Application Restart Can Be Required After Certificate Changes

An already running application can retain open connections or cached trust state.

Restart the application when testing a newly installed certificate.

---

# 207. Application Restart Can Be Required After Recovery

If the application caches a failed model request, it may not immediately retry after the repository is fixed.

Restart/retry the feature.

---

# 208. Repeater Restart Is Required After Generated State Changes

After:

- Creator regeneration;
- manifest change;
- recovery;
- route update;

restart the Repeater to ensure it is using current state.

---

# 209. There Is No Guarantee of Hot-Reload for Every Generated Change

Do not assume the running server notices every manifest/helper update automatically.

A restart is the safe path.

---

# 210. Local Name Resolution Changes Are Not Always Instant

Even after hosts file updates, cached resolution can persist.

Flush/restart as needed.

---

# 211. Error Reporting Can Be Platform-Specific

Subprocesses and operating-system tools can print different wording across platforms.

Troubleshoot by semantics rather than expecting identical console text.

---

# 212. Exact Pylint Scores Can Change Across Pylint Versions

Static-analysis scoring depends on:

- Pylint version;
- Python version;
- enabled messages.

A numerical score should not be treated as a permanent project invariant.

---

# 213. Lint Warnings Can Be Platform-Specific

For example, POSIX-only `os` members can be flagged under Windows analysis even when they are intentionally guarded for non-Windows use.

Source review should interpret warnings in context.

---

# 214. Warning-Free Is Not the Same as Bug-Free

A clean lint run can coexist with a logic defect.

Use targeted runtime tests.

---

# 215. Release ZIP Validation Has Limits

Archive validation can prove:

- CRC;
- path safety;
- expected files.

It does not prove every contained program is functionally correct.

---

# 216. Safe Extraction Does Not Equal Trusted Content

A ZIP can be path-safe but still contain the wrong program.

Artifact comparison and hashes remain useful.

---

# 217. User-Modified Copies Are Outside the Stable Baseline

Once a user changes:

- Creator;
- generated scripts;
- manifests;
- route logic;

the result is a custom fork.

Its behavior can therefore differ from the stable Build 262 baseline described here.

---

# 218. Custom Forks Should Change Versioning Clearly

If maintaining custom behavior, use distinct naming/version metadata to avoid confusing it with the stable Build 262 release.

---

# 219. Conceptual Examples

Some directory names, manifest filenames, or launcher names are shown as conceptual patterns when exact generated names can vary.

The current Creator output remains the source of truth.

---

# 220. Exact Manifest Filenames Can Evolve

The architectural roles:

```text
Manifest Index
Server Assets
Discovered Assets
```

are more stable than every exact filename.

Do not build external automation around guessed names.

---

# 221. Exact Report Filenames Can Evolve

Repair/recovery report naming can change.

Use the filename printed/generated by the current release.

---

# 222. Exact Console Formatting Can Evolve

Spacing, separators, and wording can change without changing behavior.

The important signal is the behavior and meaning, not cosmetic formatting.

---

# 223. Exact Inventory Counts Can Evolve

Counts can change as:

- new assets are discovered;
- aliases are added;
- inventory is updated.

Do not treat historical counts as permanent constants.

---

# 224. Repository Size Can Evolve

New application versions and recovered assets can increase storage requirements.

Plan extra capacity.

---

# 225. Legacy Support Increases Maintenance Cost

Preserving older applications means retaining:

- legacy hosts;
- aliases;
- assets;
- route behavior.

This makes the project more complex than a latest-version-only mirror.

---

# 226. Not Every Legacy Version Is Guaranteed Forever

If a future OS/Python change makes an old application or route impossible to test, legacy support may become best-effort.

Preserved assets still retain historical value.

---

# 227. Some Legacy Sources Can Be HTTP-Only

If no HTTPS equivalent exists, the project may face a weaker source environment.

When no HTTPS equivalent exists, the resulting weaker source environment remains an explicit limitation.

---

# 228. Historical Provenance May Be Incomplete

Older assets recovered before newer provenance fields existed may have less metadata than modern recoveries.

Migration can preserve what is known but cannot invent historical facts.

---

# 229. The Project Cannot Invent Missing Authoritative Metadata

If no trusted expected hash was ever published or captured, the project cannot retroactively create one.

It can only record measured integrity.

---

# 230. Trust Strength Can Differ Between Assets

A repository can contain:

- strongly pinned assets;
- measured recovered assets;
- supplemental validated archives.

These distinctions are preserved as part of the trust model.

---

# 231. “Verified Repository” Is Not One Uniform Provenance Class

A Verifier PASS means each asset satisfies the rules applicable to its metadata class.

It does not necessarily mean every file had an external authoritative hash.

---

# 232. Trust Rules Must Stay Explicit

A future change to acceptance rules is a trust-model change and must remain explicit; silent weakening would undermine preservation confidence.

---

# 233. Error Recovery Can Be Conservative by Design

A conservative recovery path may refuse a candidate that appears usable.

That is preferable to silently accepting ambiguous state.

---

# 234. False Negatives Are Sometimes Safer Than False Positives

In integrity-sensitive preservation:

```text
reject uncertain candidate
```

is often safer than:

```text
accept uncertain candidate as trusted
```

The project intentionally favors visible unresolved state over false trust.

---

# 235. Manual Override Is a Developer Responsibility

A developer can intentionally override trust rules during controlled testing.

That custom decision is outside normal user guarantees.

---

# 236. Current Stable Baseline Is a Snapshot

Build 262 represents the current stable release state. Later builds can add support, remove limitations, or change workflows, so behavior and instructions are build-specific.

---

# 237. Summary of Non-Goals

The project does **not** promise to:

- emulate every Topaz service;
- bypass licensing or activation;
- act as a public proxy;
- automatically trust every unknown request;
- guarantee every future application version;
- reconstruct removed upstream files from hashes;
- eliminate the need for backups;
- remove all platform dependencies;
- make every asset externally authoritative;
- provide public Internet-grade authentication;
- guarantee zero bugs.

---

# 238. Summary of Operational Limitations

Users should expect that:

- Internet may be required for initial download/recovery;
- new versions may require discovery;
- storage can be very large;
- verification can take time;
- certificates require platform trust setup;
- LAN clients need their own routing/trust configuration;
- upstream resources can disappear;
- manual edits can invalidate state;
- matched generated tools should stay together;
- backups remain important.

---

# 239. Summary of Trust Limitations

The strongest ordinary trust is available when:

```text
authoritative SHA-256 exists
+
size matches
+
manifest is trusted
+
Verifier passes
```

For dynamically recovered assets without an external hash:

```text
provenance
+
measured SHA-256
+
size
+
reconciled manifests
+
Verifier PASS
```

provides strong local consistency, but it is not identical to externally pinned authenticity.

---

# 240. Limitation Checklist for New Environments

When deploying on a new machine, verify:

- [ ] supported Python works;
- [ ] `curl` works;
- [ ] filesystem supports large files;
- [ ] enough free space exists;
- [ ] project directory is writable;
- [ ] certificate install works;
- [ ] hostname routing works;
- [ ] firewall permits intended local/LAN use;
- [ ] Verifier passes;
- [ ] Repeater starts;
- [ ] representative application feature works.

---

# 241. Limitation Checklist for New Topaz Versions

Before claiming support for a new application version:

- [ ] application launches normally;
- [ ] known model requests map correctly;
- [ ] no unexpected new hostname is required;
- [ ] no unexpected protocol behavior appears;
- [ ] unknown requests are reviewed;
- [ ] required assets are recovered;
- [ ] Verifier passes;
- [ ] representative features work;
- [ ] any remaining online-only services are documented separately.

---

# 242. Limitation Checklist for Recovery

When recovery cannot complete, determine whether the limitation is:

- [ ] source unavailable;
- [ ] no approved HTTPS source;
- [ ] hash conflict;
- [ ] unsupported redirect;
- [ ] invalid partial provenance;
- [ ] unsupported hostname;
- [ ] manifest inconsistency;
- [ ] missing disk space;
- [ ] platform/network restriction.

Do not collapse all recovery failures into “download failed.”

---

# 243. Limitation Checklist for LAN Use

For another machine to use the server:

- [ ] server is reachable on LAN;
- [ ] hostname resolves to server IP;
- [ ] firewall allows traffic;
- [ ] client trusts local certificate;
- [ ] requested routes exist;
- [ ] server remains awake;
- [ ] LAN address remains stable.

---

# 244. Limitation Checklist for Backups

A good backup strategy should account for:

- [ ] large repository size;
- [ ] irreplaceable legacy assets;
- [ ] manifest metadata;
- [ ] Discovered Assets;
- [ ] current Creator;
- [ ] generated tools;
- [ ] recovery state;
- [ ] post-restore verification.

---

# 245. When a Limitation Becomes a Defect

A limitation becomes a software defect when the current documented behavior says the project should handle a condition, but the implementation does not.

Example:

```text
documented:
partial source change is handled safely

actual:
mixed-source partial is promoted incorrectly
```

That is a concrete defect.

By contrast:

```text
future unknown protocol not supported
```

is a limitation until support is claimed.

---

# 246. When a Limitation Becomes a Feature Request

A limitation can motivate new functionality.

Examples:

- broader Linux trust-store support;
- new hostname family;
- version-aware routing;
- new transport;
- improved backup tooling.

Such work should be added deliberately rather than silently changing trust rules.

---

# 247. Final Limitation Principle

The project intentionally prefers:

```text
clear boundary
+
visible unresolved state
```

over:

```text
automatic behavior
+
uncertain trust
```

That tradeoff is central to the project’s design.

---

# 248. Where to Go Next

The next page records the major release history and the evolution from Build 261 to the current Build 262 baseline:

**[18. Changelog / Release History](Changelog-and-Release-History)**

Related pages:

- **[Supported Applications & Versions](Supported-Applications-and-Versions)**
- **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Troubleshooting](Troubleshooting)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Developer / Engineering Notes](Developer-and-Engineering-Notes)**

---

## Previous Page

**[16. Testing & Self-Test](Testing-and-Self-Test)**

## Next Page

**[18. Changelog / Release History](Changelog-and-Release-History)**