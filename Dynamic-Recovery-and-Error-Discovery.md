# Dynamic Recovery & Error Discovery

The local Repeater may observe resource requests that were not included in the captured inventory. **Observing a request does not authorize downloading it.** Recovery is a controlled process that records why new bytes were accepted.

## From request to verified file

1. The Repeater records an eligible unresolved URL in `Topaz_Offline_Download_Creator_Error.txt`.
2. The Creator checks route ownership, application selection, approved hosts/paths, and safe destination mapping.
3. Eligible acquisition uses controlled HTTPS sources; eligible known frozen files may try approved alternate routes.
4. The file is validated, classified as inventory or support asset, and recorded with measured size, SHA-256, source URL, path, and provenance.
5. Dynamic manifests and any required Server Assets state are reconciled **before** the request is marked fixed.

`REPORTED-FIXED` means a verified resolution, not merely a successful HTTP response. `REPORTED-REJECTED` preserves a rejected request. `Selection needed` means the owning application/version is not enabled, so its files are not silently fetched. For eligible selection-deferred files, the Creator can offer a one-time `Error.txt` retry without selecting the full application; accepted exact paths, including failed retries, remain required in final SHA-256 verification.

## Integrity and retry limits

Known frozen files retain their original expected hashes regardless of which approved retrieval endpoint supplies them. For first-time hashless recovery, a measured SHA-256 documents the recovered bytes **without pretending it is a vendor-published expected hash**. ZIP content/CRC validation applies where appropriate.

SHA-pinned `.part` continuation does not require a saved checkpoint but must pass final size/SHA-256 checks; first-time hashless Creator recovery uses authenticated checkpoints. Mismatching full-size bytes may be held as `.FAILED-SHA-BYTE`. Disk-full and other terminal resource failures are surfaced rather than masked. The Creator also refuses recovery through host mappings that loop back to the local Repeater.

## Persistent state

Accepted new records live in **Discovered Inventory**, **Discovered Assets**, and reconciled **Server Assets**, not in the frozen Manifest Index. Interrupted multi-file updates can leave report work unresolved until a later reconciliation; editing Error.txt by hand does not create trusted state.

See [Manifests & Asset Inventory](Manifests-and-Asset-Inventory), [Downloader](Downloader), and [Troubleshooting](Troubleshooting).

---

**Previous:** [10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory) · **Next:** [12. Integrity & Trust Model](Integrity-and-Trust-Model)
