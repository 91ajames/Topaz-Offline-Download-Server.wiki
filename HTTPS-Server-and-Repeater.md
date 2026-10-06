# HTTPS Server / Repeater

> Serves only explicit application-facing routes from the verified local repository and records approved unresolved requests.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

Generated location:

```text
TopazServer/Config/Topaz_Offline_Download_Creator_Server_Repeater.py
```

# 2. What the Repeater Does

The Repeater maps approved request identities to local physical files, supports GET/HEAD/range behavior, presents the managed HTTPS certificate, and records eligible unresolved requests for later controlled recovery.

It is not a generic web root or transparent Internet proxy.

# 3. Name Resolution

Applications must resolve the relevant Topaz hostname to the local server before the Repeater can answer it. Hosts-file/DNS routing is therefore a separate requirement from starting the server.

For upstream downloading/recovery, those local overrides must be temporarily removed so the Downloader/Creator cannot loop back to the Repeater.

# 4. Route Ownership

Route authority is explicit. Depending on route class, ownership can include:

```text
scheme + hostname + canonical path
```

Physical existence under `Mirror/` is never sufficient by itself.

# 5. Ordinary Model Routes

Every exact known ordinary model route is generated with the same owner on local HTTP and HTTPS. This supports applications that use either form locally without weakening upstream acquisition policy.

# 6. Special Probe/Support Routes

Deterministic probe/support endpoints remain exact HTTPS-only routes where defined. Wrong host, protocol downgrade, or alternate-case path is rejected.

Some captured application/API routes are host-owned but intentionally not scheme-locked; their policy is explicit rather than inherited from generic model rules.

# 7. Current Host Set

The current environment includes model/resource hosts such as:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
models-bal.topazlabs.com
video-models.topazlabs.com
video-models-blue.topazlabs.com
veai-models.topazlabs.com
downloads.topazlabs.com
```

Additional certificate SANs cover current captured application/API identities where required.

# 8. Deny-by-Default Filesystem Serving

An unlisted file under `Mirror/`, including manifest/configuration material accidentally placed there, is not automatically served. The Repeater resolves only explicit route tables and approved dynamic ownership.

# 9. GET, HEAD, and Range Behavior

Owned files support:

- normal GET → `200` + full body;
- HEAD → applicable headers, no body;
- satisfiable single range → `206` + `Content-Range`;
- ranged HEAD → `206` headers, no body;
- unsatisfiable range → `416` + `Content-Range: bytes */<size>`.

Range support never bypasses route ownership or safe-file opening.

# 10. Safe Backing-File Access

The server refuses unsafe link-like backing paths and opens only the file associated with an approved owner. Network-facing identity is therefore separated from arbitrary filesystem traversal.

# 11. SNI and HTTPS Isolation

TLS hostname/SNI state is attached to the live SSL connection. A concurrent HTTP connection or another TLS socket cannot inherit authority simply because client addressing overlaps.

Connection-specific SNI state is cleaned up when the socket closes.

# 12. Certificate Use

The server leaf is signed by the managed Topaz Offline Root CA and includes the required SANs/server-auth usage. The leaf rotates independently of the client trust anchor.

See **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)** for the trust lifecycle.

# 13. Unknown Runtime Requests

Eligible unresolved requests can be written to `Topaz_Offline_Download_Creator_Error.txt`. Logging a request is observation, not permission to download or serve it.

The Creator later decides whether recovery is allowed.

# 14. Dynamic Ownership

Recovered resources can become approved dynamic routes only after their persistent discovered/Server Asset state is validated and reconciled. Runtime observation cannot directly turn an arbitrary path into route authority.

# 15. Local HTTP vs. Upstream Trust

Local dual-protocol model serving is a compatibility feature. First-time recovery remains HTTPS-controlled; the presence of a local HTTP owner does not grant permission to bootstrap trusted bytes from plaintext upstream HTTP.

# 16. LAN Use

The Repeater is intended for localhost or a trusted LAN, not public Internet exposure. Remote clients need both hostname routing to the server and trust in the current public Root CA.

Root CA rollover requires refreshing that trust on clients that need HTTPS access.

# 17. Logging

Runtime logs are diagnostic evidence. They can show host/path/protocol behavior and unresolved requests, but log entries are not manifest authority and should not be edited into trusted state manually.

# 18. Related Pages

See **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)** for TLS, **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)** for unresolved requests, and **[Troubleshooting](Troubleshooting)** for 404/TLS/routing failures.

## Previous Page

**[7. SHA-256 Verifier](SHA-256-Verifier)**

## Next Page

**[9. Certificates & Local HTTPS](Certificates-and-Local-HTTPS)**
