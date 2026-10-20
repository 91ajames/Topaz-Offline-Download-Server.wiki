# Project Origin & Engineering Rationale

The project began with a straightforward question: **could the resource-hosting environment expected by a Topaz application be recreated locally, rather than merely collecting its downloads?**

## From filenames to request identity

A model file can be perfectly valid and still be unusable if an application cannot reach it through the expected hostname and URL path. Observing application behavior, download requests, and local files showed that preservation needed to include **routes and provenance**, not just bytes.

That led to a separation between **logical resources** (which application and request identifies them) and **physical files** (the bytes stored once in the mirror). Different requests may legitimately share a single file, but similar filenames do not prove identical contents.

## Why integrity became central

A completed transfer or matching byte count does not establish correctness. Frozen expected SHA-256 values provide a byte-identity reference; independent verification and ZIP-content checks protect against incomplete or corrupted packages. New hashes measured during recovery establish what was obtained, not vendor authorship on their own.

The same thinking extends beyond hashing: partial downloads, file replacement races, unsafe paths, and recovery failures all needed controlled handling if a preservation copy was to remain trustworthy.

## Why the architecture expanded

The project evolved into distinct responsibilities: **Creator** for matched generation and selection, **Downloader** for acquisition and repair, **Verifier** for independent validation, and **Repeater** for exact local HTTP/HTTPS delivery. Runtime request discovery required a recovery layer, while HTTPS compatibility required a managed Root CA and rotating server certificate.

Application/version selection was added so users could prepare only the supported generations they need while retaining the full captured reference inventory. Optional RAW Algorithm Models continue that approach without forcing another large model set into every installation.

## What is being preserved

The central goal remains **repeatable access to originally captured Topaz resources and the information needed to locate and validate them**, even if upstream delivery changes. Unavailable historical routes are preserved as evidence rather than erased or replaced with invented metadata.

This is a **resource-preservation project**, not an attempt to change application licensing, activation, or unrelated remote services. Its distinguishing idea is simple: **preserve the bytes, preserve their identity, and preserve the way supported applications request them**.

See [Home](Home) for an overview or [Developer & Engineering Notes](Developer-and-Engineering-Notes) for the current invariants.

---

**Previous:** [19. Developer & Engineering Notes](Developer-and-Engineering-Notes) · **[Return to Home](Home)**
