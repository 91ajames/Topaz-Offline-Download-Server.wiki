# Certificates & Local HTTPS

Redirecting a hostname to a local machine does not by itself make HTTPS trustworthy. The generated certificate system provides a short-lived local issuer and TLS server certificate for the captured Topaz hostnames.

## Certificate lifecycle

| Certificate | Maximum lifetime | Renewal window | Who uses it? |
| --- | --- | --- | --- |
| **Topaz Offline Root CA** | 4 hours | 31 minutes | Public cert trusted by clients |
| **CA-signed server leaf** | 30 minutes | 5 minutes | Presented by the Repeater |

Clients install the **public Root CA**, not the rotating server leaf. Routine leaf renewal does not require reimporting the same Root CA; **Root CA rollover does**.

## Files and trust helpers

- `TopazServer/CA/` holds the Root CA certificate and **private key**; that key must remain server-side.
- `TopazServer/Certs/` holds the active `cert.pem`/`key.pem` and certificate history.
- `TopazServer/Client-CA/` contains the **public** `.cer` and Windows/macOS/Linux install/remove helpers.
- `TopazServer/Client-CA/History/` records authenticated managed Root CA rollover history for cleanup.

Trust-store operations may require elevation; normal Unix Repeater runtime should not be launched as root. Client key material must not be distributed with the public certificate package.

## Hostnames and common errors

Certificates cover the configured captured resource names, including `video-models-blue.topazlabs.com`. SNI handling is connection-local, and the exact request owner is still enforced after TLS succeeds.

| Symptom | Check first |
| --- | --- |
| TLS/certificate warning | Current public Root CA, SAN/hostname, client trust |
| Worked before Root CA rotated | Client needs refreshed Root CA |
| HTTPS succeeds but 404 | Exact route ownership, not the certificate |

See [Installation & Quick Start](Installation-and-Quick-Start) and [HTTPS Server / Repeater](HTTPS-Server-and-Repeater).

---

**Previous:** [8. HTTPS Server / Repeater](HTTPS-Server-and-Repeater) · **Next:** [10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)
