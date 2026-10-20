# SHA-256 Verifier

The Verifier checks repository integrity **independently of the Downloader**. It authenticates the frozen reference set before validating the files required by the active installation.

## What is checked

- Frozen Manifest V2/index identities, expected size and SHA-256, and cross-manifest consistency.
- The selected physical files, plus exact files accepted for one-time `Error.txt` recovery (including optional RAW Algorithm Models without selecting their full group).
- Relevant supplemental package structure/content when authoritative hashes are unavailable.
- Dynamic Discovered Inventory, Discovered Assets, and Server Assets relationships.
- Unsafe paths or other integrity failures that make a file unsuitable for trusted use.

The complete frozen index remains authenticated even when the active selection omits some application groups. The separate one-path historical package without authoritative metadata is **not** misrepresented as fully SHA-256 verified.

## Results and repair

Full verification reports failed categories through `Error.txt` and can produce `Topaz_Offline_Download_Creator_SHA256_Repair.json` with authenticated **schema-3** repair state. Run the Downloader repair workflow and then perform a **new full verification**.

`--validate-only` checks manifest/configuration validity but **does not scan every repository file**. No arguments performs full verification. A PASS is meaningful only for the scope actually checked.

See [Integrity & Trust Model](Integrity-and-Trust-Model), [Downloader](Downloader), and [Troubleshooting](Troubleshooting).

---

**Previous:** [6. Downloader](Downloader) · **Next:** [8. HTTPS Server / Repeater](HTTPS-Server-and-Repeater)
