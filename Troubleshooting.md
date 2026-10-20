# Troubleshooting

**Preserve `Error.txt`, partial-file evidence, and manifests before retrying.** A missing download and a failed integrity check can look similar to an application, but require different fixes.

## Quick diagnosis

| Symptom | Check / next step |
| --- | --- |
| Creator will not start | Python **3.10+**, quoted filename, matching files |
| Downloader cannot reach upstream | Remove temporary local Topaz hostname redirects during acquisition |
| Download stops or disk fills | Free space; preserve valid `.part` state; retry under Downloader policy |
| SHA-256 mismatch | Do not force-promote; inspect preserved `.FAILED-SHA-BYTE`/repair evidence |
| Reported ZIP fails | Inspect ZIP content/CRC error; allow verified replacement only |
| `Selection needed` | Enable the owner group in Creator, regenerate, retry |
| 403/404 on an upstream known file | Approved fallback may help, but expected bytes must still match |
| Local Repeater returns 404 | Exact hostname, path, case, protocol and selected route owner |
| HTTPS warning | Current public Root CA, hostname/SAN, client trust, CA rollover |
| Verifier still fails | Resolve repair report, rerun full Verifier; do not trust validate-only |
| `Error.txt` remains unresolved | Recovery is not fixed until durable inventory/asset state reconciles |
| Previously worked but stopped after moving files | Recheck permissions, generated component match, paths, certificate trust |

## Recovery sequence

1. Stop the Repeater if upstream recovery or host mapping changes are needed.
2. Rerun the Creator for revised selection or approved recovery.
3. Run Downloader/repair and **full Verifier**.
4. Restore local hostname routing and test one relevant application request.
5. Back up only after the result is clean and stable.

Do not delete an unresolved report entry merely to make a summary look successful. See [Dynamic Recovery](Dynamic-Recovery-and-Error-Discovery), [Certificates](Certificates-and-Local-HTTPS), and [Installation](Installation-and-Quick-Start).

---

**Previous:** [14. Command-Line Reference](Command-Line-Reference) · **Next:** [16. Testing & Self-Test](Testing-and-Self-Test)
