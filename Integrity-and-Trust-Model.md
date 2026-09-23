<html><body>
<!--StartFragment--><html><head></head><body><h1>Integrity &amp; Trust Model</h1><blockquote><p>The <strong>Integrity &amp; Trust Model</strong> defines what evidence the <strong>Topaz Offline Download Server</strong> requires before it accepts a file, manifest, recovered resource, route, or repository state as valid.</p></blockquote><p>This model connects the behavior of the <strong>Creator</strong>, <strong>Downloader</strong>, <strong>SHA-256 Verifier</strong>, manifests, recovery system, and Server Repeater.</p><hr><h1>1. Current Implementation</h1><pre><code class="language-text">Topaz Offline Download Creator 7.0.3
Build 262
</code></pre><p>The implementation can evolve, but the trust rules documented here are architectural requirements rather than presentation details.</p><hr><h1>2. Core Rule</h1><p>The central rule is:</p><blockquote><p><strong>Presence is not proof.</strong></p></blockquote><p>A file is not accepted merely because:</p><ul><li><p>it exists;</p></li><li><p>it has the expected filename;</p></li><li><p>its size appears correct;</p></li><li><p>a server returned it successfully;</p></li><li><p>the application used it;</p></li><li><p>it appears in a manifest;</p></li><li><p>it was found during recovery.</p></li></ul><p>The project separates:</p><pre><code class="language-text">exists
  ↓
expected
  ↓
validated
  ↓
trusted
</code></pre><p>Each state requires stronger evidence.</p><hr><h1>3. Trust Is Layered</h1><p>A useful high-level model is:</p><pre><code class="language-text">logical identity
      ↓
source / retrieval policy
      ↓
filesystem destination safety
      ↓
physical byte integrity
      ↓
manifest integrity
      ↓
cross-manifest consistency
      ↓
independent verification
      ↓
trusted repository state
</code></pre><p>No single layer replaces all of the others.</p><hr><h1>4. Strong and Weak Evidence</h1><p>Strong evidence for a known asset can include:</p><pre><code class="language-text">expected logical identity
+
expected size
+
authoritative SHA-256
+
trusted manifest relationship
+
independent Verifier PASS
</code></pre><p>Strong evidence for a recovered asset can include:</p><pre><code class="language-text">approved request
+
acceptable retrieval source
+
measured size
+
measured SHA-256
+
recorded provenance
+
reconciled manifests
+
independent Verifier PASS
</code></pre><p>Weak evidence by itself includes:</p><pre><code class="language-text">filename
HTTP 200
file exists
same byte count
same extension
application accepted file
</code></pre><p>Weak evidence can support diagnosis, but it does not establish repository trust on its own.</p><hr><h1>5. Authoritative and Measured Evidence</h1><p>The project distinguishes between information known beforehand and information learned during recovery.</p><h2>Authoritative evidence</h2><p>Examples:</p><pre><code class="language-text">expected SHA-256
expected size
known manifest record
known logical route
known physical-file relationship
</code></pre><h2>Measured evidence</h2><p>Examples:</p><pre><code class="language-text">measured SHA-256
measured size
observed request URL
retrieval URL
discovered source relationship
</code></pre><p>A measured hash is valuable future integrity evidence.</p><p>It is not retroactively the same thing as a preexisting authoritative reference hash.</p><hr><h1>6. SHA-256</h1><p>Where an authoritative SHA-256 is available, it is the strongest ordinary byte-identity check used by the project.</p><pre><code class="language-text">expected SHA-256
        ↓
hash current file
        ↓
compare
   ┌────┴────┐
 match     mismatch
   │           │
 accept      reject
</code></pre><p>A matching SHA-256 establishes that the current bytes match the byte sequence represented by the expected digest.</p><p>It does <strong>not</strong>, by itself, prove publisher authorship or act as a digital signature.</p><hr><h1>7. Size Is Supporting Evidence</h1><p>Expected size remains useful for quickly detecting:</p><ul><li><p>truncation;</p></li><li><p>incomplete transfers;</p></li><li><p>oversized responses;</p></li><li><p>obviously incorrect files.</p></li></ul><p>But:</p><pre><code class="language-text">same size
   ≠
same bytes
</code></pre><p>Where authoritative SHA-256 exists, the hash remains the stronger integrity check.</p><hr><h1>8. Filename Is Not Identity</h1><p>The project does not identify an asset by filename alone.</p><p>Two unrelated resources can have the same filename.</p><p>Useful identity can include:</p><pre><code class="language-text">protocol
hostname
URL path
logical URL
application family
local path
expected size
expected SHA-256
manifest relationship
</code></pre><p>Therefore:</p><pre><code class="language-text">same filename
      ≠
same asset
</code></pre><hr><h1>9. Logical and Physical Identity</h1><p>Multiple logical routes can legitimately map to one physical file.</p><p>Example:</p><pre><code class="language-text">URL A ─┐
       ├──► one physical asset
URL B ─┘
</code></pre><p>This is valid only when the project explicitly knows that relationship.</p><p>The reverse is also true:</p><pre><code class="language-text">same-looking filename
        ≠
permission to deduplicate
</code></pre><p>Logical identity and physical storage identity remain separate concepts.</p><hr><h1>10. Network Success Is Not Integrity Success</h1><p>A successful transfer proves only that transport completed according to the transfer tool.</p><p>It does not prove that the returned bytes are the expected resource.</p><p>For example, an endpoint can return:</p><ul><li><p>an HTML error page;</p></li><li><p>an access-denied response;</p></li><li><p>stale binary data;</p></li><li><p>the wrong model version;</p></li><li><p>incomplete content;</p></li><li><p>unrelated binary content.</p></li></ul><p>Therefore:</p><pre><code class="language-text">transfer succeeded
       ≠
asset validated
</code></pre><hr><h1>11. HTTPS Is Transport Protection</h1><p>HTTPS protects the network transport relationship.</p><p>It does not independently prove the identity of the downloaded file.</p><p>Therefore:</p><pre><code class="language-text">HTTPS succeeded
      ≠
expected bytes confirmed
</code></pre><p>Transport security and file integrity are separate layers.</p><hr><h1>12. Request Route and Retrieval Source</h1><p>The route an application accesses and the URL used to obtain the corresponding physical resource do not always have to be identical.</p><p>The project can preserve:</p><pre><code class="language-text">application-facing route
</code></pre><p>while separately recording:</p><pre><code class="language-text">actual retrieval source
</code></pre><p>What matters is that the relationship is explicitly known and preserved rather than assumed.</p><hr><h1>13. Redirects Are Part of the Trust Decision</h1><p>A redirect can change:</p><ul><li><p>hostname;</p></li><li><p>path;</p></li><li><p>protocol;</p></li><li><p>source identity.</p></li></ul><p>A redirect is therefore not merely a networking detail.</p><p>The final source must remain compatible with the project's retrieval policy.</p><p>An unexpected protocol or source transition must not silently redefine the expected asset relationship.</p><hr><h1>14. Partial Files Are Candidate State</h1><p>A partial file is not a final repository asset.</p><pre><code class="language-text">.part
 =
incomplete acquisition state
</code></pre><p>not:</p><pre><code class="language-text">trusted file
</code></pre><p>A retained partial can contain bytes from a previous or interrupted transfer and must be evaluated before reuse.</p><hr><h1>15. Partial Provenance</h1><p>The important question is not merely:</p><pre><code class="language-text">Are there bytes in this partial?
</code></pre><p>It is also:</p><pre><code class="language-text">What produced these bytes?
</code></pre><p>A partial can originate from:</p><ul><li><p>an interrupted valid transfer;</p></li><li><p>an earlier rejected attempt;</p></li><li><p>a different source;</p></li><li><p>a different retrieval context;</p></li><li><p>an older run.</p></li></ul><p>The project avoids blindly combining bytes whose source history is no longer compatible.</p><hr><h1>16. Hashless Resume Boundary</h1><p>A retained partial without authoritative final SHA-256 cannot be independently confirmed as belonging to the expected final object across runs.</p><p>Such state is restarted rather than blindly continued.</p><p>This follows the broader rule:</p><pre><code class="language-text">existing bytes
      ≠
trusted resumable bytes
</code></pre><hr><h1>17. Filesystem Paths Are a Trust Boundary</h1><p>Integrity checking is not limited to network content and hashes.</p><p>The filesystem path itself can change between:</p><pre><code class="language-text">check
</code></pre><p>and:</p><pre><code class="language-text">write / replace / delete
</code></pre><p>Therefore the current project also treats filesystem object identity as part of the trust model.</p><p>A pathname that was safe earlier is not automatically assumed to still represent the same object later.</p><hr><h1>18. Managed Repository Boundary</h1><p>Managed files are expected to remain inside the intended repository hierarchy.</p><p>The project validates paths against conditions such as:</p><ul><li><p>traversal outside the repository;</p></li><li><p>symbolic links;</p></li><li><p>Windows junctions;</p></li><li><p>reparse points;</p></li><li><p>unexpected non-directory parents;</p></li><li><p>non-regular destination objects.</p></li></ul><p>Conceptually:</p><pre><code class="language-text">Mirror root
    ↓
validated parent hierarchy
    ↓
managed destination
</code></pre><p>The Downloader fails closed if the managed path no longer represents the expected repository location.</p><hr><h1>19. Link-Like Path Components</h1><p>A path component that redirects filesystem access somewhere else can violate the repository boundary.</p><p>Relevant examples include:</p><pre><code class="language-text">symbolic link
junction
reparse point
</code></pre><p>The project therefore does not intentionally follow these objects as though they were ordinary managed repository directories.</p><p>This protects both acquisition and cleanup operations from escaping the intended storage tree.</p><hr><h1>20. Hard-Linked Partial State</h1><p>A managed partial is expected to represent an object owned by that transfer.</p><p>A hard-linked partial could allow modifications through one name to alter another name referring to the same underlying file.</p><p>For this reason, linked partial state is rejected where exclusive ownership is required.</p><p>This adds another rule:</p><pre><code class="language-text">regular filename
      ≠
exclusive file ownership
</code></pre><hr><h1>21. Descriptor-Bound Writing</h1><p>Where practical, transfer data is written through a file object already opened and validated by the Downloader.</p><p>The intended relationship is:</p><pre><code class="language-text">validate/open object
       ↓
hold file descriptor
       ↓
write transfer bytes
       ↓
confirm named path still represents object
</code></pre><p>This is stronger than repeatedly trusting a mutable pathname.</p><hr><h1>22. Object Identity Must Remain Stable</h1><p>The Downloader can compare the identity of the opened file with the object currently named by the managed path.</p><p>If the pathname has changed during the operation:</p><pre><code class="language-text">expected object
      ≠
current named object
</code></pre><p>the operation is refused rather than treating the replacement as if it were the original validated object.</p><p>This protects:</p><ul><li><p>transfer completion;</p></li><li><p>partial resume;</p></li><li><p>promotion;</p></li><li><p>cleanup;</p></li><li><p>final validation.</p></li></ul><hr><h1>23. Cleanup Is Also a Trust Operation</h1><p>Deleting a failed file can be dangerous if the pathname was replaced after the program decided what should be removed.</p><p>Therefore:</p><pre><code class="language-text">decided to delete object A
        ↓
path replaced with object B
        ↓
must not blindly delete B
</code></pre><p>Where object identity has been established, cleanup is tied to the expected managed object.</p><p>If the identity no longer matches, refusing cleanup is safer than deleting an unrelated replacement.</p><hr><h1>24. Safe Promotion</h1><p>Completed downloads remain candidate state until validation is finished.</p><p>The safer sequence is:</p><pre><code class="language-text">download candidate
       ↓
validate candidate
       ↓
confirm candidate identity
       ↓
promote
       ↓
validate installed state
</code></pre><p>rather than:</p><pre><code class="language-text">overwrite destination immediately
       ↓
validate afterward
</code></pre><p>This reduces the chance that a failed transfer destroys usable repository state.</p><hr><h1>25. Write-Time Transfer Limits</h1><p>Expected file size is also useful while the transfer is being written.</p><p>A transfer should not be allowed to write indefinitely merely because the remote endpoint continues sending data.</p><p>Where a size is known, the transfer can be bounded according to the remaining expected bytes.</p><p>For unknown-size acquisition, a project-defined upper boundary is still used.</p><p>This turns size into both:</p><pre><code class="language-text">integrity evidence
</code></pre><p>and:</p><pre><code class="language-text">write-safety boundary
</code></pre><hr><h1>26. Manifest Trust</h1><p>A manifest is not trusted merely because it is valid JSON.</p><pre><code class="language-text">parseable JSON
      ≠
trusted manifest
</code></pre><p>Manifest trust can depend on:</p><ul><li><p>expected schema;</p></li><li><p>expected identity;</p></li><li><p>expected integrity;</p></li><li><p>valid fields;</p></li><li><p>valid relationships;</p></li><li><p>compatible cross-manifest state.</p></li></ul><hr><h1>27. Manifest Index</h1><p>The Manifest Index provides an integrity-aware anchor for the expected manifest set.</p><p>Conceptually:</p><pre><code class="language-text">Manifest Index
      ↓
expected manifest identity
      ↓
expected manifest bytes
      ↓
validated manifest contents
      ↓
trusted records
</code></pre><p>A manifest outside that relationship should not silently become authoritative project state.</p><hr><h1>28. Same Manifest Bytes Must Be Used</h1><p>A critical invariant is:</p><pre><code class="language-text">manifest bytes validated
        =
manifest bytes parsed
</code></pre><p>Unsafe behavior would be:</p><pre><code class="language-text">validate manifest A
        ↓
file replaced
        ↓
parse manifest B
        ↓
accept B under A's validation
</code></pre><p>The trust model prevents this check/use split by ensuring the bytes accepted by the integrity check are the bytes used for parsing.</p><hr><h1>29. Why Manifest Replacement Matters</h1><p>This boundary is relevant even without deliberate interference.</p><p>Manifest files can change because of:</p><ul><li><p>another process;</p></li><li><p>regeneration;</p></li><li><p>synchronization software;</p></li><li><p>manual editing;</p></li><li><p>filesystem replacement.</p></li></ul><p>The rule therefore protects both security and ordinary state consistency.</p><hr><h1>30. Server Assets and Discovered Assets</h1><p>The recovery system maintains different state for different roles.</p><p>Conceptually:</p><pre><code class="language-text">Discovered Assets
=
validated discovered/recovered information
</code></pre><pre><code class="language-text">Server Assets
=
server-visible trusted asset relationships
</code></pre><p>A record existing on one side does not automatically prove the other side is complete.</p><hr><h1>31. Cross-Manifest Consistency</h1><p>Where a recovered resource is required in both manifest roles:</p><pre><code class="language-text">physical file
+
Discovered Assets
+
Server Assets
</code></pre><p>must describe one compatible state.</p><p>If only part of that relationship exists, recovery remains incomplete.</p><hr><h1>32. Recovery Is Not One Filesystem Transaction</h1><p>Recovery can involve multiple independent writes:</p><pre><code class="language-text">physical file
Discovered Assets
Server Assets
Manifest Index
Error.txt state
</code></pre><p>One operation can succeed while another fails.</p><p>Therefore:</p><pre><code class="language-text">file recovered
      ≠
recovery complete
</code></pre><p>A later run must inspect the surviving state and reconcile what remains.</p><hr><h1>33. Found Is Not Fixed</h1><p>This is one of the project's most important reporting rules.</p><pre><code class="language-text">Found
≠
Fixed
</code></pre><p><code>Found</code> can mean that the project located:</p><ul><li><p>a source;</p></li><li><p>a file;</p></li><li><p>a candidate;</p></li><li><p>an expected resource relationship.</p></li></ul><p><code>Fixed</code> means that the previously unresolved condition was successfully corrected.</p><p>A physical file alone is not enough if required repository state remains inconsistent.</p><hr><h1>34. Error.txt Is Operational Input</h1><p>The runtime recovery bridge is:</p><pre><code class="language-text">Topaz_Offline_Download_Creator_Error.txt
</code></pre><p>It records unresolved runtime requests.</p><p>It does not itself establish:</p><ul><li><p>source trust;</p></li><li><p>file trust;</p></li><li><p>manifest trust;</p></li><li><p>route trust;</p></li><li><p>provenance.</p></li></ul><p>It is input to the controlled recovery process, not an authoritative inventory.</p><hr><h1>35. Recovery Trust Chain</h1><p>A recovered resource follows a chain conceptually similar to:</p><pre><code class="language-text">approved request
      ↓
acceptable source relationship
      ↓
candidate acquisition
      ↓
filesystem-safe installation
      ↓
size / SHA-256 measurement
      ↓
authoritative comparison where available
      ↓
provenance preservation
      ↓
manifest updates
      ↓
cross-manifest reconciliation
      ↓
Verifier PASS
      ↓
trusted recovered state
</code></pre><p>Skipping a required stage weakens the final claim.</p><hr><h1>36. ZIP Integrity</h1><p>ZIP validation is supplemental when stronger authoritative integrity is unavailable.</p><p>If authoritative SHA-256 exists:</p><pre><code class="language-text">SHA-256 match
      ↓
expected archive bytes confirmed
</code></pre><p>Deep archive reinspection is not required merely to prove the same byte identity again.</p><p>If no authoritative hash exists, useful supplemental checks can include:</p><ul><li><p>archive readability;</p></li><li><p>central-directory validity;</p></li><li><p>CRC checks;</p></li><li><p>expected content structure.</p></li></ul><hr><h1>37. Independent Verification</h1><p>The Downloader modifies repository state.</p><p>The Verifier independently inspects it.</p><pre><code class="language-text">Downloader
=
acquire / repair / install
</code></pre><pre><code class="language-text">Verifier
=
independently validate final state
</code></pre><p>This separation prevents the acquisition path from being the only component declaring its own work correct.</p><p>Both programs originate from the same Creator, so this is operational independence rather than an independent software supply chain.</p><hr><h1>38. What a Verifier PASS Means</h1><p>A clean Verifier result means that the current known repository state satisfies the integrity and consistency checks implemented by the current release.</p><p>It does <strong>not</strong> mean:</p><ul><li><p>every future application request is already known;</p></li><li><p>every possible Topaz version is covered;</p></li><li><p>every application feature has been tested;</p></li><li><p>licensing/account/cloud services are available offline.</p></li></ul><p>Repository integrity and repository completeness are different concepts.</p><hr><h1>39. Route Trust</h1><p>The Repeater serves explicit known routes rather than every file present beneath the repository.</p><p>Route identity includes:</p><pre><code class="language-text">protocol
+
hostname
+
path
+
asset mapping
</code></pre><p>Therefore:</p><pre><code class="language-text">file exists on disk
      ≠
file is authorized on every route
</code></pre><p>This is the basis of deny-by-default route ownership.</p><hr><h1>40. HTTP and HTTPS Ownership</h1><p>HTTP and HTTPS route ownership remain distinct.</p><p>A resource intended only for HTTPS should not become available through HTTP merely because the same pathname exists.</p><p>Likewise, an explicit application-facing HTTP route does not automatically redefine the retrieval or integrity authority for its physical file.</p><hr><h1>41. SNI and Connection Identity</h1><p>For local HTTPS, hostname identity must remain associated with the correct TLS connection.</p><p>Conceptually:</p><pre><code class="language-text">connection A
↔
hostname A
</code></pre><pre><code class="language-text">connection B
↔
hostname B
</code></pre><p>Connection-specific hostname state prevents one TLS connection from inheriting another connection's route identity.</p><hr><h1>42. Certificate Trust Is Separate</h1><p>Local certificate trust establishes the local HTTPS endpoint.</p><p>It does not validate repository bytes.</p><p>Therefore:</p><pre><code class="language-text">certificate trusted
      ≠
asset integrity verified
</code></pre><p>Likewise:</p><pre><code class="language-text">TLS works
      ≠
manifest state is correct
</code></pre><p>These trust layers intentionally remain separate.</p><hr><h1>43. Least Privilege</h1><p>System-level privileges are used only where required for platform integration, such as:</p><ul><li><p>certificate trust-store operations;</p></li><li><p>hosts-file changes.</p></li></ul><p>Normal repository acquisition, verification, and serving should run with ordinary user privileges where practical.</p><p>Reducing unnecessary elevation reduces the impact of a defect.</p><hr><h1>44. Mixed Release State</h1><p>The generated Creator, Downloader, Verifier, Repeater, manifests, and helpers are intended to operate as a matched set.</p><p>Mixing unrelated generated components can create disagreements in:</p><ul><li><p>schemas;</p></li><li><p>path expectations;</p></li><li><p>integrity rules;</p></li><li><p>recovery behavior;</p></li><li><p>route state;</p></li><li><p>reporting.</p></li></ul><p>A repository should be regenerated and validated consistently rather than assembled from arbitrary generated revisions.</p><hr><h1>45. Availability Does Not Override Integrity</h1><p>If a required authoritative resource is no longer available upstream, the correct state may be:</p><pre><code class="language-text">missing
</code></pre><p>or:</p><pre><code class="language-text">unresolved
</code></pre><p>It should not automatically become:</p><pre><code class="language-text">accept some different available file
</code></pre><p>Long-term preservation depends on retaining that distinction.</p><hr><h1>46. Compatibility and Completeness</h1><p>A server environment can be compatible with an application while the repository is still missing a resource that a particular feature later requests.</p><p>Therefore:</p><pre><code class="language-text">server compatibility
      ≠
repository completeness
</code></pre><p>A clean known repository can still discover a new legitimate requirement later.</p><p>That is what the recovery workflow is designed to handle.</p><hr><h1>47. False Success Is Worse Than Visible Failure</h1><p>The project prefers:</p><pre><code class="language-text">clear unresolved failure
</code></pre><p>over:</p><pre><code class="language-text">silent partial success
</code></pre><p>Visible failure can be investigated and repaired.</p><p>False success can lead to:</p><ul><li><p>bad backups;</p></li><li><p>inconsistent manifests;</p></li><li><p>incorrect serving state;</p></li><li><p>misleading recovery reports;</p></li><li><p>future verification failures.</p></li></ul><p>Failing closed is therefore intentional in many integrity-sensitive paths.</p><hr><h1>48. Trust Conflicts</h1><p>When trusted evidence disagrees, the disagreement itself must be investigated.</p><p>Example:</p><pre><code class="language-text">expected SHA-256 = X
current trusted metadata = Y
</code></pre><p>The project should not resolve that conflict by simply choosing whichever value matches the current file.</p><p>The cause may be:</p><ul><li><p>wrong mapping;</p></li><li><p>stale metadata;</p></li><li><p>changed upstream resource;</p></li><li><p>mixed release state;</p></li><li><p>incorrect alias relationship.</p></li></ul><p>Conflicting evidence is not a successful trust state.</p><hr><h1>49. Backup Trust Point</h1><p>A strong backup point is:</p><pre><code class="language-text">Downloader complete
        ↓
Verifier PASS
        ↓
server test PASS
        ↓
no unresolved recovery state
        ↓
backup
</code></pre><p>The backup should preserve more than physical model files.</p><p>Important state includes:</p><ul><li><p>manifests;</p></li><li><p>Manifest Index;</p></li><li><p>discovered/recovered state;</p></li><li><p>Server Assets;</p></li><li><p>generated tools;</p></li><li><p>current Creator;</p></li><li><p>relevant reports.</p></li></ul><p>The metadata explains how the physical bytes relate to the server environment.</p><hr><h1>50. Restore Trust</h1><p>A restored backup should be reverified before being assumed current.</p><p>A restore can introduce:</p><ul><li><p>missing files;</p></li><li><p>stale metadata;</p></li><li><p>partial copies;</p></li><li><p>mixed versions;</p></li><li><p>path changes;</p></li><li><p>filesystem corruption.</p></li></ul><p>Recommended sequence:</p><pre><code class="language-text">restore
   ↓
run current/matching Creator
   ↓
reconcile generated state
   ↓
run Downloader if required
   ↓
run Verifier
   ↓
server test
</code></pre><hr><h1>51. Known-Asset Acceptance</h1><p>A strongly validated known asset should satisfy the applicable conditions:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> logical identity is correct;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> local path is correct;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> managed filesystem path is safe;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> physical file exists;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> expected size matches;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> authoritative SHA-256 matches where available;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> manifest state is valid;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> required cross-manifest relationships agree;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> no conflicting trusted metadata exists;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> independent Verifier passes.</p></li></ul><hr><h1>52. Recovered-Asset Acceptance</h1><p>A recovered asset should satisfy the applicable conditions:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> runtime request is acceptable for discovery;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> retrieval source relationship is valid;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> transport policy is satisfied;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> installation path remains within the managed repository;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> candidate bytes are validated;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> actual size is recorded;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> SHA-256 is recorded;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> authoritative SHA-256 is checked where available;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> provenance is preserved;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Discovered Assets is correct;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Server Assets is correct where required;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Manifest Index represents the current state;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Error.txt is not falsely marked fixed;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Verifier passes;</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> runtime serving is retested.</p></li></ul><hr><h1>53. Core Trust Invariants</h1><p>The complete model can be reduced to a set of rules:</p><pre><code class="language-text">file exists
≠
file is trusted
</code></pre><pre><code class="language-text">same filename
≠
same asset
</code></pre><pre><code class="language-text">same size
≠
same bytes
</code></pre><pre><code class="language-text">HTTP 200
≠
integrity success
</code></pre><pre><code class="language-text">HTTPS success
≠
expected file identity
</code></pre><pre><code class="language-text">partial exists
≠
partial is safe to resume
</code></pre><pre><code class="language-text">safe pathname checked earlier
≠
same filesystem object later
</code></pre><pre><code class="language-text">parseable JSON
≠
trusted manifest
</code></pre><pre><code class="language-text">file recovered
≠
recovery complete
</code></pre><pre><code class="language-text">Found
≠
Fixed
</code></pre><pre><code class="language-text">Verifier PASS
≠
future repository completeness
</code></pre><p>These distinctions are the foundation of the project's integrity model.</p><hr><h1>54. Trust Model in One Sentence</h1><p>The project treats repository state as trusted only when:</p><blockquote><p><strong>the expected logical identity, managed filesystem object, physical bytes, manifest relationships, provenance, route state, and current integrity rules agree, and independent verification confirms that state.</strong></p></blockquote><hr><h1>55. Responsibility Summary</h1>
Layer | Primary responsibility
-- | --
Creator | Generate and reconcile expected project state
Downloader | Acquire, repair, and safely install physical assets
SHA-256 Verifier | Independently validate repository and manifest consistency
Manifest Index | Anchor expected manifest integrity
Server Assets | Describe server-visible asset relationships
Discovered Assets | Preserve validated discovered/recovered state
Recovery system | Convert runtime observations into reconciled repository state
Repeater | Serve explicit known routes and report approved unknown requests
Certificate system | Establish the local TLS endpoint
Error.txt / reports | Describe unresolved workflow state without replacing trust anchors

<hr><h1>56. Where to Go Next</h1><p>The next page documents the physical project layout and where the repository, generated programs, manifests, reports, certificates, and supporting files are stored:</p><p><strong><a>13. Directory Structure</a></strong></p><p>Related pages:</p><ul><li><p><strong><a>Downloader</a></strong></p></li><li><p><strong><a>SHA-256 Verifier</a></strong></p></li><li><p><strong><a>Manifests &amp; Asset Inventory</a></strong></p></li><li><p><strong><a>Dynamic Recovery &amp; Error Discovery</a></strong></p></li><li><p><strong><a>HTTPS Server / Repeater</a></strong></p></li><li><p><strong><a>Certificates &amp; Local HTTPS</a></strong></p></li><li><p><strong><a>Testing &amp; Self-Test</a></strong></p></li><li><p><strong><a>Developer / Engineering Notes</a></strong></p></li></ul><hr><h2>Previous Page</h2><p><strong><a>11. Dynamic Recovery &amp; Error Discovery</a></strong></p><h2>Next Page</h2><p><strong><a>13. Directory Structure</a></strong></p></body></html><!--EndFragment-->
</body>
</html>