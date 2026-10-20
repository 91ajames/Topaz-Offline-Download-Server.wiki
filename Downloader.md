# Downloader

The generated Downloader acquires and repairs the **selected physical files**. A completed network transfer is not a successful repository result until the relevant integrity checks pass.

## Selection and acquisition

The Downloader validates its embedded inventory and selection profile to determine which physical files are required. **Optional RAW Algorithm Models** are downloaded when selected, or when exact files are explicitly authorized for one-time `Error.txt` recovery. It refuses to download from a source hostname redirected back to the local Repeater.

Allowed upstream acquisition is HTTPS-controlled. Known alternate hosts/paths can be tried only under explicit policy; a successful alternative must still satisfy the original expected bytes.

## Resuming and validating files

Downloads use managed staging and bounded writes. SHA-pinned `.part` files can resume without a saved checkpoint but must pass final expected size/SHA-256 validation. Hashless Downloader partials restart across runs; first-time hashless Creator recovery instead requires authenticated checkpoints. Unrelated HTTP partial data is not mixed into an HTTPS replacement. Reported ZIP packages without an expected hash receive content/CRC validation when applicable.

A failed hash match can be preserved as `.FAILED-SHA-BYTE` evidence rather than silently promoted. Successful recovery through a later alias can clean up its own failed candidate safely. Disk-full and other terminal resource errors retain priority over an earlier recoverable response.

## Repair and output

The full Verifier may create a **schema-3 SHA repair file**; the Downloader's repair mode consumes only compatible repair state. After repair, run the full Verifier again—do not rely on the Downloader's status alone.

| Mode | Purpose |
| --- | --- |
| No arguments | Normal standalone download workflow |
| `--validate-only` | Validate metadata/configuration without transfer |
| `--repair-only` | Repair applicable Verifier-identified files |
| `--repair-network-check` | Local transfer-backend preflight, **not** an upstream reachability test; exit `3` means no actionable repair list |
| `--launcher-mode` | Coordinated launcher use |

See [Command-Line Reference](Command-Line-Reference), [SHA-256 Verifier](SHA-256-Verifier), and [Integrity & Trust Model](Integrity-and-Trust-Model).

---

**Previous:** [5. Offline Download Creator](Offline-Download-Creator) · **Next:** [7. SHA-256 Verifier](SHA-256-Verifier)
