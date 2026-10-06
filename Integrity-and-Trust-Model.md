# Integrity & Trust Model

> The rules that determine when bytes, paths, manifests, routes, recovery state, and local TLS are accepted as trustworthy enough for their role.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Core Rule

```text
presence is not proof
```

A file can exist and still be incomplete, wrong, unsafe to access, incorrectly routed, or inconsistent with persistent project state.

# 3. Layered Trust

The project treats these as separate trust layers:

1. build/frozen metadata identity;
2. selection/configuration identity;
3. source/acquisition policy;
4. filesystem object identity;
5. byte/content integrity;
6. manifest/provenance consistency;
7. route ownership;
8. local TLS trust;
9. independent verification.

Success at one layer does not erase failure at another.

# 4. Authoritative Frozen Evidence

For a known frozen asset, strongest acceptance is the expected path/route relationship plus expected size and authoritative SHA-256 from the authenticated Build 263 inventory.

A matching SHA proves byte identity relative to that reference metadata. It is not a digital signature proving publisher authorship.

# 5. Recovered Evidence

For a first-time approved recovered resource without a preexisting digest, the acquisition workflow establishes measured size/SHA-256 and provenance after policy-valid HTTPS retrieval and post-promotion validation.

Those measurements then become persistent consistency metadata for that recovered object.

# 6. Weak Evidence by Itself

None of these is enough alone:

- filename;
- successful HTTP status;
- completed transfer;
- matching size;
- physical existence under Mirror;
- appearance in Error.txt;
- TLS success.

They answer different questions.

# 7. Logical and Physical Identity

Several logical URLs can legitimately point to one physical object. Conversely, identical basenames can represent different assets.

Deduplication requires destination/integrity compatibility, not filename flattening.

# 8. Frozen vs. Mutable State

The Manifest Index and 13 snapshots are frozen Build 263 authority. Discovered Inventory, Discovered Assets, Server Assets, Error.txt, selection, repair, and collision data are mutable operational state with separate validation rules.

Runtime recovery never edits frozen authority to make a new observation fit.

# 9. Selection Is Not a Trust Bypass

The full frozen build is authenticated before active requirements are resolved. An unselected optional group may be absent physically, but malformed or substituted frozen metadata remains a build failure.

Current selection-v3 is itself SHA-256 sealed.

# 10. Source and Transport Policy

Application-facing local HTTP and upstream acquisition trust are separate. A local HTTP route can exist while first-time recovery still requires an approved HTTPS source.

Redirects and probing aliases are accepted only when policy preserves the intended object identity.

# 11. Filesystem Object Identity

A path checked earlier can later refer to a different object. Managed mutation therefore validates not only path text but the object being written, promoted, or deleted.

Controls include no-follow opens where available, regular-file checks, link-count checks, descriptor/path identity, stable parent handling, and identity-aware cleanup.

# 12. Partials and Checkpoints

Resume is allowed only when the retained partial has a defensible relationship to the current expected object. SHA-pinned and first-time hashless cases use different evidence; legacy/unbound hashless state is not trusted merely because it exists.

# 13. Safe Promotion

The trust boundary continues through installation:

```text
candidate validates
→ managed promotion
→ installed destination validates again
```

Atomic replacement protects one replacement event; it does not create a multi-file transaction or eliminate post-install checks.

# 14. ZIP Validation

Where an authoritative SHA-256 exists, the digest is sufficient primary byte-identity proof and repeated deep ZIP scanning is unnecessary. Where no authoritative hash exists, bounded ZIP structure/CRC validation provides supplemental content evidence.

# 15. Dynamic Recovery Authority

Error.txt is observation, not authority. New URLs must pass request/source/path policy, safe acquisition, integrity establishment, classification, provenance, and persistent reconciliation before becoming trusted dynamic state.

`Found ≠ Fixed` is therefore an integrity rule, not just presentation wording.

# 16. Probing and Quarantine

Build 263 probing aliases can change **where** authoritative bytes are retrieved, not **what bytes are accepted**. Frozen expected integrity remains unchanged.

`.FAILED-SHA-BYTE` preserves mismatch evidence instead of converting an unexpected response into success.

# 17. Route Authority

A physical file does not grant a network route. Repeater ownership is explicit and canonical; wrong host, wrong case, unowned protocol, or unlisted file remains denied even when the backing bytes exist.

# 18. TLS Trust Is Separate

The Root CA/leaf system proves the local HTTPS endpoint under the managed trust model. It does not prove model-file correctness. Likewise, a correct model hash does not make an untrusted TLS endpoint acceptable.

# 19. Least Privilege and Matched Releases

Normal runtime stays unprivileged; elevation is limited to trust-store/hosts operations. Generated programs are hash-bound to their launchers, and mixing runtime files from different releases is treated as untrusted state.

# 20. Independent Final Proof

The operational trust chain ends with an independent full Verifier run plus a real server/application test. Creator/Downloader success messages are not substitutes for that confirmation.

# 21. Backup Trust Point

A known-good preservation checkpoint is:

```text
Downloader complete
→ Verifier PASS
→ server/application test PASS
→ no unresolved recovery
→ backup
```

# 22. Related Pages

See **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)** for recovery policy, **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)** for PKI, and **[Developer / Engineering Notes](Developer-and-Engineering-Notes)** for the defect classes behind these rules.

## Previous Page

**[11. Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)**

## Next Page

**[13. Directory Structure](Directory-Structure)**
