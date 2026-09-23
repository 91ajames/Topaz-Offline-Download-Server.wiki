# Integrity & Trust Model

> The **Integrity & Trust Model** defines what evidence the **Topaz Offline Download Server** requires before it accepts a file, manifest, recovered resource, route, or repository state as valid.

This model connects the behavior of the **Creator**, **Downloader**, **SHA-256 Verifier**, manifests, recovery system, and Server Repeater.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The implementation can evolve, but the trust rules documented here are architectural requirements rather than presentation details.

---

# 2. Core Rule

The central rule is:

> **Presence is not proof.**

A file is not accepted merely because:

* it exists;
* it has the expected filename;
* its size appears correct;
* a server returned it successfully;
* the application used it;
* it appears in a manifest;
* it was found during recovery.

The project separates:

```text
exists
  ↓
expected
  ↓
validated
  ↓
trusted
```

Each state requires stronger evidence.

---

# 3. Trust Is Layered

A useful high-level model is:

```text
logical identity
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
```

No single layer replaces all of the others.

---

# 4. Strong and Weak Evidence

Strong evidence for a known asset can include:

```text
expected logical identity
+
expected size
+
authoritative SHA-256
+
trusted manifest relationship
+
independent Verifier PASS
```

Strong evidence for a recovered asset can include:

```text
approved request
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
```

Weak evidence by itself includes:

```text
filename
HTTP 200
file exists
same byte count
same extension
application accepted file
```

Weak evidence can support diagnosis, but it does not establish repository trust on its own.

---

# 5. Authoritative and Measured Evidence

The project distinguishes between information known beforehand and information learned during recovery.

## Authoritative evidence

Examples:

```text
expected SHA-256
expected size
known manifest record
known logical route
known physical-file relationship
```

## Measured evidence

Examples:

```text
measured SHA-256
measured size
observed request URL
retrieval URL
discovered source relationship
```

A measured hash is valuable future integrity evidence.

It is not retroactively the same thing as a preexisting authoritative reference hash.

---

# 6. SHA-256

Where an authoritative SHA-256 is available, it is the strongest ordinary byte-identity check used by the project.

```text
expected SHA-256
        ↓
hash current file
        ↓
compare
   ┌────┴────┐
 match     mismatch
   │           │
 accept      reject
```

A matching SHA-256 establishes that the current bytes match the byte sequence represented by the expected digest.

It does **not**, by itself, prove publisher authorship or act as a digital signature.

---

# 7. Size Is Supporting Evidence

Expected size remains useful for quickly detecting:

* truncation;
* incomplete transfers;
* oversized responses;
* obviously incorrect files.

But:

```text
same size
   ≠
same bytes
```

Where authoritative SHA-256 exists, the hash remains the stronger integrity check.

---

# 8. Filename Is Not Identity

The project does not identify an asset by filename alone.

Two unrelated resources can have the same filename.

Useful identity can include:

```text
protocol
hostname
URL path
logical URL
application family
local path
expected size
expected SHA-256
manifest relationship
```

Therefore:

```text
same filename
      ≠
same asset
```

---

# 9. Logical and Physical Identity

Multiple logical routes can legitimately map to one physical file.

Example:

```text
URL A ─┐
       ├──► one physical asset
URL B ─┘
```

This is valid only when the project explicitly knows that relationship.

The reverse is also true:

```text
same-looking filename
        ≠
permission to deduplicate
```

Logical identity and physical storage identity remain separate concepts.

---

# 10. Network Success Is Not Integrity Success

A successful transfer proves only that transport completed according to the transfer tool.

It does not prove that the returned bytes are the expected resource.

For example, an endpoint can return:

* an HTML error page;
* an access-denied response;
* stale binary data;
* the wrong model version;
* incomplete content;
* unrelated binary content.

Therefore:

```text
transfer succeeded
       ≠
asset validated
```

---

# 11. HTTPS Is Transport Protection

HTTPS protects the network transport relationship.

It does not independently prove the identity of the downloaded file.

Therefore:

```text
HTTPS succeeded
      ≠
expected bytes confirmed
```

Transport security and file integrity are separate layers.

---

# 12. Request Route and Retrieval Source

The route an application accesses and the URL used to obtain the corresponding physical resource do not always have to be identical.

The project can preserve:

```text
application-facing route
```

while separately recording:

```text
actual retrieval source
```

What matters is that the relationship is explicitly known and preserved rather than assumed.

---

# 13. Redirects Are Part of the Trust Decision

A redirect can change:

* hostname;
* path;
* protocol;
* source identity.

A redirect is therefore not merely a networking detail.

The final source must remain compatible with the project's retrieval policy.

An unexpected protocol or source transition must not silently redefine the expected asset relationship.

---

# 14. Partial Files Are Candidate State

A partial file is not a final repository asset.

```text
.part
 =
incomplete acquisition state
```

not:

```text
trusted file
```

A retained partial can contain bytes from a previous or interrupted transfer and must be evaluated before reuse.

---

# 15. Partial Provenance

The important question is not merely:

```text
Are there bytes in this partial?
```

It is also:

```text
What produced these bytes?
```

A partial can originate from:

* an interrupted valid transfer;
* an earlier rejected attempt;
* a different source;
* a different retrieval context;
* an older run.

The project avoids blindly combining bytes whose source history is no longer compatible.

---

# 16. Hashless Resume Boundary

A retained partial without authoritative final SHA-256 cannot be independently confirmed as belonging to the expected final object across runs.

Such state is restarted rather than blindly continued.

This follows the broader rule:

```text
existing bytes
      ≠
trusted resumable bytes
```

---

# 17. Filesystem Paths Are a Trust Boundary

Integrity checking is not limited to network content and hashes.

The filesystem path itself can change between:

```text
check
```

and:

```text
write / replace / delete
```

Therefore the current project also treats filesystem object identity as part of the trust model.

A pathname that was safe earlier is not automatically assumed to still represent the same object later.

---

# 18. Managed Repository Boundary

Managed files are expected to remain inside the intended repository hierarchy.

The project validates paths against conditions such as:

* traversal outside the repository;
* symbolic links;
* Windows junctions;
* reparse points;
* unexpected non-directory parents;
* non-regular destination objects.

Conceptually:

```text
Mirror root
    ↓
validated parent hierarchy
    ↓
managed destination
```

The Downloader fails closed if the managed path no longer represents the expected repository location.

---

# 19. Link-Like Path Components

A path component that redirects filesystem access somewhere else can violate the repository boundary.

Relevant examples include:

```text
symbolic link
junction
reparse point
```

The project therefore does not intentionally follow these objects as though they were ordinary managed repository directories.

This protects both acquisition and cleanup operations from escaping the intended storage tree.

---

# 20. Hard-Linked Partial State

A managed partial is expected to represent an object owned by that transfer.

A hard-linked partial could allow modifications through one name to alter another name referring to the same underlying file.

For this reason, linked partial state is rejected where
