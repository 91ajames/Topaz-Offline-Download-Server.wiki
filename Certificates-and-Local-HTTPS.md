# Certificates & Local HTTPS

> The managed local PKI that lets supported Topaz HTTPS hostnames terminate at the Repeater without trusting the rotating server certificate as a root.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Why HTTPS Needs Its Own Layer

Redirecting a hostname to the local machine only changes where the connection goes. HTTPS also requires the client to trust the issuer and the presented leaf to cover the requested hostname.

```text
name resolution ≠ certificate trust
```

Both must be correct.

# 3. Two-Tier Architecture

```text
Topaz Offline Root CA
      ↓ signs
short-lived server leaf
      ↓ presented by
Repeater
```

Clients trust the public Root CA. The rotating server leaf is **not** installed as a trusted root.

# 4. Root CA Policy

Current Root CA policy:

```text
maximum lifetime: 4 hours
renewal window:   31 minutes
```

The CA is self-issued, `CA=TRUE`, path length 0, and uses the managed `Topaz Offline Mirror / Topaz Offline Root CA` identity. Its private key remains server-side.

# 5. Server Leaf Policy

Current leaf policy:

```text
maximum lifetime: 30 minutes
renewal window:    5 minutes
```

The leaf must be `CA=FALSE`, allow TLS server authentication, match its private key, chain to the current Root CA, and cover every required hostname.

# 6. Required DNS Names

Current certificate coverage includes:

```text
models.topazlabs.com
downloads.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
models-bal.topazlabs.com
video-models.topazlabs.com
video-models-blue.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
topazlabs.com
api.topaz-labs.net
```

`video-models-blue.topazlabs.com` is part of the current Build 263 host/certificate set.

# 7. Leaf Rotation vs. Root CA Rollover

Routine leaf rotation keeps the same trusted Root CA when the CA remains valid. Root CA rollover creates a new trust anchor, so clients that need HTTPS must install the refreshed public Root CA.

Do not treat those two events as the same maintenance operation.

# 8. Client-CA Package

`TopazServer/Client-CA/` contains the public Root CA and platform install/remove helpers. The Root CA private key is never distributed to clients.

Build 263 retains authenticated public rollover history under `Client-CA/History/` so old managed roots can later be identified and removed safely.

# 9. Windows Trust Integration

Windows helpers operate on the Local Machine Root store and elevate only when required. Installation verifies the embedded Root CA identity before trusting it.

Removal locates the expected store entry and verifies that the certificate bytes still match managed history before deleting it.

# 10. macOS Trust Integration

macOS `.command` helpers operate on the System keychain and request authorization for trust-store changes. Normal Repeater runtime remains separate from those privileged trust operations.

# 11. Linux Trust Integration

Supported Linux helpers cover common Debian/Ubuntu and Fedora/RHEL trust-store families. The install path is checked for unsafe link/non-file state, installation is staged/atomic, and the resulting trust anchor is expected to be mode `0644`.

Normal server runtime should not be launched as root.

# 12. Private-Key Safety

Both CA and server-leaf private keys are sensitive managed state. Unix permissions are hardened (normally `0600`), Windows ACL handling is restricted, and unsafe linked/non-regular key paths fail closed.

# 13. SHA-1 vs. SHA-256 in Cleanup

Certificate cleanup can use:

```text
SHA-1   → locate/store addressing
SHA-256 → verify exact managed certificate bytes
```

That SHA-1 usage is unrelated to model-file integrity.

# 14. SNI

The leaf covers several hostnames, but the Repeater still uses connection-local SNI/Host routing to decide which logical route owns a request. Certificate coverage alone never grants resource ownership.

# 15. Same-Machine Setup

For local use:

1. generate/validate current certificate state;
2. install the public Root CA when required;
3. redirect the supported hostnames to the local machine;
4. start the Repeater;
5. test HTTPS using the actual application hostname.

# 16. LAN Clients

A remote trusted-LAN client needs:

- hostname resolution to the server machine;
- the current public Root CA installed in its trust store;
- network/firewall access to the Repeater.

When the Root CA rolls over, client trust must be refreshed.

# 17. Common Failure Meanings

| Symptom | Likely layer |
| --- | --- |
| Connection goes to Internet | name resolution |
| Connection reaches server but TLS warns | Root CA/leaf/SAN trust |
| TLS succeeds but route is 404 | route ownership/path/case |
| Works until CA rollover | client still trusts old Root CA |
| Helper refuses install/remove | unsafe path, expired/unauthenticated CA, or privilege issue |

# 18. Related Pages

See **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)** for route/SNI behavior and **[Installation & Quick Start](Installation-and-Quick-Start)** for the operational order.

## Previous Page

**[8. HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**

## Next Page

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
