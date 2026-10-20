# Architecture / How It Works

The project separates **inventory authority, physical storage, network routing, and recovery** so that a downloaded file cannot automatically become a trusted, publicly reachable resource.

## Main pipeline

```text
Creator / frozen manifests
          ↓
Selected installation profile
          ↓
Downloader → Mirror/ → independent Verifier
                        ↓
Application → Repeater → approved host + route → Mirror/ file
                        ↓
               Error.txt for eligible misses
                        ↓
                controlled recovery → dynamic manifests
```

The Creator generates matched programs and metadata; the Downloader builds the selected physical set; the Verifier checks it; the Repeater serves only authorized routes.

## Inventory and selection are different

The **14 frozen snapshots** and pinned Manifest Index describe the complete known reference inventory. The **selection-v4** profile limits which application groups are needed on a machine; it does not change that frozen authority. Optional RAW Algorithm Models are available without making them mandatory.

## Routes are not files

A logical resource includes its hostname and canonical URL path (and protocol where the route type requires it). Several logical routes may share one physical file if integrity agrees. An unlisted file under `Mirror/` is not automatically served.

Ordinary exact known model routes have the same local owner on HTTP and HTTPS. Special probe/support routes follow their own explicit rules, including HTTPS-only where defined. **Local HTTP compatibility never authorizes plaintext first-time upstream acquisition.**

## Recovery is separate

An observed request is evidence, not automatic permission. The Creator checks allowed sources, selection, safe destination mapping, provenance, and integrity before persisting recovered inventory/asset state. Frozen snapshots are not modified by runtime discovery. See [Dynamic Recovery](Dynamic-Recovery-and-Error-Discovery).

## Safety boundaries

Safe staging/resume, SHA-256 validation, ZIP-content checks, descriptor-based file identity, deny-by-default routes, and connection-local TLS/SNI handling protect different parts of the system. No single check substitutes for all the others.

See [Integrity & Trust Model](Integrity-and-Trust-Model) for the trust rules and [Directory Structure](Directory-Structure) for where each part lives.

---

**Previous:** [2. Installation & Quick Start](Installation-and-Quick-Start) · **Next:** [4. Supported Applications & Versions](Supported-Applications-and-Versions)
