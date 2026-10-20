# HTTPS Server / Repeater

The generated Repeater presents captured resources under **approved Topaz hostnames and exact paths**, rather than exposing the entire `Mirror/` directory as a public file server.

## Serving and ownership

| Request | Expected behavior on an owned file |
| --- | --- |
| `GET` | `200` with the file contents |
| `HEAD` | Headers without a body |
| Valid single byte range | `206` and `Content-Range` |
| Unsatisfiable range | `416` and the full size |

Route ownership is explicit. An unlisted file, wrong hostname, wrong-case path, or prohibited protocol does not become served merely because bytes are present on disk. Ordinary known model routes have the same owner on **local HTTP and HTTPS**; specific probe/support routes may be HTTPS-only.

The current captured host set includes `video-models-blue.topazlabs.com` as well as the established Topaz model/download hosts. Connection-local SNI/Host handling prevents a TLS connection from inheriting another connection's identity.

## Local network operation

Direct IP and `localhost` resource access are intentionally disabled. Supported application hostnames must resolve to the Repeater. HTTPS clients also need to trust the current public Root CA; hostname routing by itself is not certificate trust.

**Do not redirect upstream hostnames to the local Repeater while preparing downloads or recovery.** Serving on local HTTP never permits unsafe HTTP acquisition upstream.

## Unresolved requests

The Repeater logs eligible misses in `Topaz_Offline_Download_Creator_Error.txt`. A recorded request is only an observation; the Creator decides later whether recovery and route registration are permitted.

See [Certificates & Local HTTPS](Certificates-and-Local-HTTPS) and [Dynamic Recovery](Dynamic-Recovery-and-Error-Discovery).

---

**Previous:** [7. SHA-256 Verifier](SHA-256-Verifier) · **Next:** [9. Certificates & Local HTTPS](Certificates-and-Local-HTTPS)
