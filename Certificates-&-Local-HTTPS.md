# Certificates & Local HTTPS

> This page documents the local TLS certificate architecture used by the **Topaz Offline Download Server**, including the Root CA, rotating server certificate, hostname coverage, installation, rollover, removal, and platform-specific trust-store behavior.

For the serving runtime, see **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**.

---

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 262
```

The current release uses a two-certificate architecture:

```text
Topaz Offline Root CA
        ↓ signs
short-lived HTTPS server certificate
        ↓
Server Repeater
```

The Root CA is the local trust anchor.

The server certificate is the TLS leaf presented by the Repeater.

---

# 2. Why Local HTTPS Is Required

Supported Topaz applications can request resources over HTTPS.

Local name resolution alone is therefore not sufficient.

A successful local HTTPS path requires:

```text
supported hostname resolves locally
        +
Repeater accepts HTTPS
        +
certificate covers requested hostname
        +
client trusts project Root CA
        +
TLS/SNI succeeds
        =
local HTTPS request
```

These are separate requirements.

---

# 3. Name Resolution and Certificate Trust Are Different

Correct hostname routing does not prove TLS trust.

```text
correct hosts / DNS
      ≠
working HTTPS
```

Likewise:

```text
trusted Root CA
      ≠
correct hostname routing
```

Both layers must be configured correctly.

---

# 4. Current Certificate Architecture

The current design separates long-enough trust state from rapidly rotating server state.

```text
Client trust store
      │
      ▼
Topaz Offline Root CA
      │
      │ signs
      ▼
30-minute server certificate
      │
      ▼
Repeater HTTPS listener
```

This avoids importing every rotating server certificate into the operating-system trusted-root store.

---

# 5. Topaz Offline Root CA

The managed Root CA is a self-signed local certificate created specifically for the offline server environment.

Its current identity includes:

```text
Organization: Topaz Offline Mirror
Common Name : Topaz Offline Root CA
```

The Root CA is marked as a CA certificate and is used to sign the active HTTPS server leaf.

It is not a Topaz Labs production certificate and should not be represented as one.

---

# 6. Root CA Lifetime

The current Root CA lifetime is:

```text
4 hours
```

The project begins renewal before there is too little CA lifetime remaining to support a complete new server-leaf lifetime.

The current renewal window is approximately:

```text
31 minutes
```

This means a Root CA can be replaced before its nominal four-hour expiration.

---

# 7. Server Certificate Lifetime

The HTTPS server certificate has a maximum lifetime of:

```text
30 minutes
```

The current server-leaf renewal window is approximately:

```text
5 minutes
```

The Repeater therefore replaces a leaf before it becomes too close to expiration.

Short-lived server certificates are expected behavior.

---

# 8. Why the Root CA Lasts Longer Than the Leaf

The Root CA must remain valid long enough to sign and support the full lifetime of the current server certificate.

Conceptually:

```text
Root CA lifetime
      >
server leaf lifetime
```

A Root CA approaching its renewal threshold is replaced instead of issuing a new leaf that would outlive the usable trust anchor.

---

# 9. Root CA vs. Server Leaf

The two certificates have different purposes.

| Certificate | Purpose |
| --- | --- |
| **Topaz Offline Root CA** | Local trust anchor installed on clients |
| **Server certificate** | TLS identity presented by the Repeater |

Only the public Root CA belongs in the client trusted-root store.

The rotating server leaf does not.

---

# 10. Private Keys

The Root CA private key remains server-side.

The generated Client-CA package contains the public Root CA required for trust installation, not the Root CA private key.

Conceptually:

```text
Client-CA package
=
public Root CA
+
install/remove helpers
```

not:

```text
Client-CA package
=
Root CA private key
```

The server-leaf private key likewise remains part of the server-side TLS state.

---

# 11. Private-Key Protection

The current certificate code validates and hardens private-key storage.

Certificate preparation fails closed if required key material is missing, unsafe, or incompatible with the corresponding certificate.

The project does not intentionally continue using an arbitrary replacement key merely because the expected filename exists.

---

# 12. Root CA Validation

Before reusing the active Root CA, the Repeater validates conditions including:

- certificate file is a regular managed file;
- private-key file is a regular managed file;
- certificate is self-issued;
- Basic Constraints identifies it as a CA;
- current four-hour lifetime policy is satisfied;
- sufficient lifetime remains;
- certificate and private key match;
- certificate signature/chain checks succeed.

If current Root CA state is not valid, the controlled rollover path is used.

---

# 13. Server Certificate Validation

Before reusing a server certificate, the Repeater validates conditions including:

- certificate and private key are regular files;
- Root CA is valid;
- certificate/private-key pair loads correctly for TLS;
- lifetime does not exceed the 30-minute policy;
- sufficient leaf lifetime remains;
- issuer matches the managed Root CA;
- leaf is not a CA certificate;
- required DNS names are covered;
- TLS server-authentication usage is acceptable;
- chain validation reaches the managed Root CA.

Failure causes regeneration rather than silent reuse.

---

# 14. TLS Web Server Authentication EKU

The generated server certificate includes the TLS Web Server Authentication purpose.

The relevant EKU is:

```text
id-kp-serverAuth
1.3.6.1.5.5.7.3.1
```

This is distinct from merely having a certificate with the correct hostname.

A certificate must also be suitable for the TLS server role.

---

# 15. Subject Alternative Names

The current generated server certificate covers the hostname set required by the current local server.

Current names include:

```text
models.topazlabs.com
downloads.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
models-bal.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
topazlabs.com
api.topaz-labs.net
```

The current generated certificate state is the authority for the active hostname set.

Do not manually add unrelated domains to the certificate merely to suppress a TLS error.

---

# 16. SNI and Certificate Hostname Context

SNI means **Server Name Indication**.

During the TLS handshake, the client can identify the hostname it expects.

Example:

```text
SNI:
models.topazlabs.com
```

The Repeater preserves that hostname context for the exact TLS connection.

Certificate hostname coverage and SNI route identity therefore work together.

---

# 17. SNI Is Connection-Local

TLS hostname state is associated with the live SSL socket.

```text
SSL connection A
↔
Host A
```

```text
SSL connection B
↔
Host B
```

One connection must not inherit another connection's SNI state.

Connection-local cleanup is part of correct long-running HTTPS behavior.

---

# 18. Certificate Creation Happens at Repeater Startup

The certificate lifecycle is tied to Repeater startup/preflight rather than permanently fixed at Creator generation time.

Conceptually:

```text
start launcher
      ↓
certificate preflight
      ↓
validate Root CA
      ↓
reuse or roll Root CA
      ↓
validate server leaf
      ↓
reuse or rotate leaf
      ↓
continue setup
```

This keeps TLS material current automatically.

---

# 19. Certificate Preflight

The generated launcher calls the Repeater's certificate-preparation path before normal server startup.

The preflight establishes:

- current Root CA state;
- current server certificate state;
- whether local trust installation is already current;
- whether the user must be prompted;
- whether platform elevation is required.

Internal certificate-preflight arguments are launcher implementation details and are not intended as the normal user interface.

---

# 20. Installation Status

Normal startup can report local trust state conceptually as:

```text
Certificate Installation (Local): CURRENT
```

or indicate that installation is required.

`CURRENT` means the currently managed Root CA trust state is already present where the local launcher expects it.

It does not mean the leaf will never rotate.

---

# 21. Leaf Rotation Usually Does Not Require Trust Reinstallation

Because clients trust the Root CA rather than the leaf:

```text
new 30-minute server leaf
      ↓
signed by same trusted Root CA
      ↓
client trust remains valid
```

Normal server-leaf rotation therefore does not require reinstalling the trust anchor every 30 minutes.

---

# 22. Root CA Rollover Does Require New Trust

When the Root CA is renewed:

```text
old Root CA
      ↓
new Root CA
      ↓
new public trust identity
```

Clients that need HTTPS access must trust the new public Root CA.

The generated Client-CA package is refreshed accordingly.

---

# 23. Authenticated Client-CA History

Before replacing a managed Root CA, the project preserves the previous public Root CA identity in authenticated history.

This history exists so future cleanup can identify earlier managed trust anchors.

Conceptually:

```text
current Root CA
      ↓
rollover required
      ↓
authenticate/archive old public CA
      ↓
create new Root CA
      ↓
authenticate rollover history
      ↓
generate cumulative removal helpers
```

The historical private Root CA key is not distributed to clients.

---

# 24. Why Rollover History Matters

A short-lived Root CA can result in several managed Root CAs having been trusted over time.

Without managed history, cleanup could remove only the newest CA or could be tempted to delete certificates using weak naming assumptions.

The project instead preserves authenticated public identities for managed historical Root CAs.

---

# 25. Removal Identity

Certificate removal is identity-sensitive.

The cleanup logic uses certificate fingerprints/hashes to locate and verify the specific managed certificate before removal.

Conceptually:

```text
locate expected managed certificate
      ↓
verify certificate bytes / identity
      ↓
remove
      ↓
verify absence
```

It should not delete an unrelated certificate merely because the display name looks similar.

---

# 26. SHA-1 and SHA-256 Roles in Cleanup

Platform certificate stores commonly expose certificate identity through SHA-1 thumbprints.

The project can therefore use:

```text
SHA-1
=
locate expected certificate entry
```

while also using:

```text
SHA-256
=
verify expected certificate bytes before removal
```

This is a trust-store addressing/verification mechanism, not model-file integrity logic.

---

# 27. Legacy Certificate Cleanup

Older project revisions used a self-signed short-lived server certificate as the trusted certificate.

The current cleanup logic can recognize verified managed legacy certificate state for migration/removal.

This allows the current project to clean up older managed trust material without treating arbitrary self-signed certificates as project-owned.

---

# 28. Rotating Leaf Is Excluded From Root-Store Cleanup

The current CA-signed server leaf is not a trusted Root CA.

Therefore it is not supposed to become a Root-store removal target merely because it is the current server certificate.

The cleanup model distinguishes:

```text
trusted Root CA
```

from:

```text
rotating CA-signed leaf
```

---

# 29. Client-CA Package

The generated `Client-CA` area provides public trust material and platform helpers.

Representative contents include:

```text
Topaz_Offline_Root_CA.cer
Install_Client_CA.bat
Remove_Client_CA.bat
Install_Client_CA.sh
Remove_Client_CA.sh
Install_Client_CA.command
Remove_Client_CA.command
```

The exact generated package remains authoritative.

---

# 30. Self-Contained Installation Helpers

The Client-CA install helpers embed or reconstruct the expected public Root CA material required for installation.

Before installation, the helper validates the embedded certificate identity.

This reduces dependence on an adjacent certificate file being replaced with unrelated bytes before elevation/install.

---

# 31. User Consent Before Elevation

The intended normal launcher sequence is:

```text
certificate installation required
        ↓
ask user
        ↓
Yes
        ↓
request administrator/root authorization
        ↓
install
        ↓
verify
```

Elevation should not be requested before the user agrees to the trust-store change.

---

# 32. Windows Installation

On Windows, the managed Root CA is installed into the machine trusted-root store.

The helper validates the expected public Root CA before installation and verifies that the expected certificate is present afterward.

Windows can display a UAC prompt when elevation is required.

Approve elevation only when you intentionally requested the project trust installation.

---

# 33. Windows Existing-State Detection

Before adding the Root CA, the Windows helper can check whether the exact expected certificate thumbprint is already present.

If the correct Root CA is already installed:

```text
already installed
      ↓
no duplicate trust installation required
```

The helper does not need to reinstall the same CA on every startup.

---

# 34. Windows UAC Cancellation

If the user cancels the UAC request:

```text
installation
      ↓
not completed
```

The launcher should not report a successful trust installation.

Retry later when the trust-store change is intended.

---

# 35. Windows Removal

The Windows removal helper:

1. locates each authenticated managed Root CA identity;
2. verifies the installed certificate bytes against the expected identity;
3. removes the certificate;
4. verifies that the expected entry is gone.

If the certificate at that identity does not match the authenticated expected bytes, removal fails closed rather than deleting it blindly.

---

# 36. Linux Installation

The Linux Client-CA helper supports common trust-store layouts including families based on:

```text
Debian / Ubuntu
```

and:

```text
Fedora / RHEL
```

This includes distributions using the corresponding trust-store mechanisms.

The helper determines the supported layout from the operating-system information rather than writing to every possible certificate directory.

---

# 37. Linux Trust-Store Paths

Depending on the Linux family, the generated helper uses the platform-appropriate trust-anchor location and update command.

Conceptually:

```text
Debian-family
→ local CA certificate directory
→ update-ca-certificates
```

```text
Fedora/RHEL-family
→ CA trust source/anchors
→ update-ca-trust
```

Unsupported trust-store layouts fail visibly rather than being guessed.

---

# 38. Linux Privilege Flow

The intended sequence is:

```text
launcher starts as normal user
        ↓
certificate installation required?
        ↓
ask user
        ↓
Yes
        ↓
sudo only for trust-store operation
        ↓
verify installation
        ↓
normal server runtime
```

The whole Repeater should not remain root merely because certificate installation required `sudo`.

---

# 39. Linux Trust-Anchor Path Safety

The current trust-anchor installation/removal path rejects unsafe destination state.

For example, the helper should not follow a symbolic link at the managed trust-anchor destination and overwrite or remove an unrelated target.

Trust-store mutation is treated as a filesystem safety boundary, not simply a copy command.

---

# 40. macOS Installation

The macOS Client-CA helper uses the system keychain/trust tools to install the public Root CA into the intended machine trust context.

Administrator authorization is requested only when the trust-store operation is actually needed.

The helper verifies certificate identity before using the embedded public CA material.

---

# 41. macOS Removal

The macOS removal helper uses the authenticated managed certificate identities to locate and remove managed Root CAs from the System keychain.

Historical managed Root CAs can be included in the cumulative cleanup set after rollover.

Unrelated certificates should not be deleted simply because they have a similar human-readable name.

---

# 42. Local vs. Additional Clients

The server machine can install the current Root CA through the generated launcher.

For another trusted LAN client:

```text
server
      ↓
Client-CA public package
      ↓
client installs current public Root CA
      ↓
client resolves supported hostnames to server
      ↓
client can validate Repeater HTTPS
```

Never copy the Root CA private key to client systems.

---

# 43. Root CA Renewal on LAN Clients

Because the Root CA itself is intentionally short-lived, a LAN client must receive/trust the refreshed Client-CA after Root CA renewal.

The server's new leaf cannot chain successfully to a client's expired/old trust state if the client does not trust the new Root CA.

This is different from ordinary 30-minute leaf rotation, which remains under the same current Root CA.

---

# 44. System Time Matters

Certificate validity depends on time.

Incorrect system time can cause:

- certificate not yet valid;
- certificate already expired;
- unexpected renewal;
- TLS rejection.

If certificate state appears incorrect, verify the system clock before modifying trust settings manually.

---

# 45. Certificate Trust Does Not Validate Repository Bytes

Certificate trust answers:

```text
Do I trust this local TLS endpoint?
```

It does not answer:

```text
Is this model file the expected byte sequence?
```

Therefore:

```text
TLS works
      ≠
repository integrity verified
```

The SHA-256 Verifier remains responsible for repository integrity.

---

# 46. Repository Integrity Does Not Fix TLS

The reverse is also true.

```text
Verifier PASS
      ≠
client trusts local HTTPS
```

A perfectly verified repository can still fail to serve through HTTPS if:

- Root CA is not trusted;
- leaf expired;
- hostname is missing;
- SNI is wrong;
- local routing is wrong.

The trust layers are intentionally separate.

---

# 47. Certificate Files Are Managed State

Do not manually substitute certificate/key files during normal use.

The project validates relationships among:

- Root CA;
- Root CA private key;
- server certificate;
- server private key;
- expected hostname coverage;
- trust-store identity;
- rollover history.

Manual replacement can create a state that looks plausible by filename while violating those relationships.

---

# 48. Safe Certificate Directories

The current code validates managed CA directories before writing certificate state.

A managed CA path that has become a symbolic link or an unexpected non-directory is rejected.

This applies the same broad engineering principle used elsewhere in the project:

```text
expected pathname
      ≠
automatic authority over whatever now occupies it
```

---

# 49. Root CA Generation

The Root CA is generated locally.

The current implementation can use an available OpenSSL implementation where appropriate while retaining validation of the resulting certificate/key pair.

The generated Root CA is checked before it becomes current project trust state.

---

# 50. Server Leaf Generation

The server leaf is generated using the current Root CA as issuer.

Its generated extensions include:

- non-CA Basic Constraints;
- TLS server key usage;
- Web Server Authentication EKU;
- Subject Alternative Names for required hostnames;
- issuer/subject key identifiers used by the certificate chain.

The leaf must validate against the managed Root CA before use.

---

# 51. Current-State Reuse

If the Root CA and leaf remain valid under current policy:

```text
startup
      ↓
validate current state
      ↓
reuse
```

Regeneration is not performed merely because the server restarted.

The current-state checks determine whether existing TLS material can still be used.

---

# 52. Leaf Rotation

If the server leaf is stale or too near expiration:

```text
Root CA still valid
      ↓
generate new server leaf
      ↓
validate chain / SAN / EKU
      ↓
use new leaf
```

The client trust store remains unchanged because the Root CA remains the same.

---

# 53. Root CA Rollover

If the Root CA no longer satisfies current validity requirements:

```text
authenticate current CA state
      ↓
preserve authenticated public history
      ↓
generate new Root CA
      ↓
generate refreshed Client-CA package
      ↓
generate leaf signed by new Root CA
      ↓
new Root CA trust required
```

The project refuses rollover when existing CA state cannot be authenticated safely enough to preserve cleanup provenance.

---

# 54. Removal Helpers Are Generated State

Use the removal helper generated by the current project package.

The helper can contain knowledge of:

- current managed Root CA;
- authenticated historical managed Root CAs;
- verified legacy certificate identities.

An older helper may not know about newer rollover history.

---

# 55. When to Remove the Root CA

Removal is appropriate when:

- the offline HTTPS environment is being retired;
- the server/client no longer needs to trust it;
- a clean trust-state test is being performed;
- project instructions specifically require cleanup.

Do not remove the current Root CA while expecting the same client to continue accepting the Repeater's HTTPS certificate.

---

# 56. Normal Day-to-Day Certificate Behavior

Typical startup under one still-current Root CA is:

```text
start launcher
      ↓
certificate state checked
      ↓
Root CA current
      ↓
server leaf current or rotated
      ↓
local trust CURRENT
      ↓
continue
```

Manual trust installation should not be required merely because the leaf rotated.

---

# 57. When Trust Installation Is Expected

Root CA trust installation can be required when:

- first setting up the project;
- the Root CA rolled to a new identity;
- trust was manually removed;
- a new client machine is added;
- the operating-system trust store was restored/reset;
- local trust state no longer matches the current project CA.

---

# 58. When Trust Installation Is Not Caused by Repository Content

A new model download does not inherently require a new Root CA.

Neither does:

- Downloader repair;
- Verifier execution;
- a new discovered model;
- changing install selection;
- replacing one repository asset.

Certificate state protects the local HTTPS endpoint, not individual model-file identities.

---

# 59. Troubleshooting: HTTPS Fails

Check:

- local hostname resolves to the intended server;
- Repeater is running;
- current Root CA is trusted;
- server leaf is current;
- server leaf chains to the current Root CA;
- requested hostname appears in SAN coverage;
- system time is correct;
- SNI hostname is correct;
- local firewall/listener state is correct.

Do not replace expected repository hashes to solve a TLS problem.

---

# 60. Troubleshooting: Certificate Says CURRENT but HTTPS Fails

`CURRENT` addresses the managed trust-installation state.

HTTPS can still fail because of:

- wrong hostname routing;
- expired/replaced leaf;
- SNI mismatch;
- stale running Repeater;
- application-specific trust behavior;
- wrong system time.

Separate trust-store status from the rest of the TLS path.

---

# 61. Troubleshooting: Root CA Rolled

After Root CA renewal:

1. use the refreshed Client-CA package;
2. install the new public Root CA on required clients;
3. confirm hostname routing;
4. restart/retry the Repeater if appropriate;
5. retest HTTPS.

Historical managed Root CAs can later be removed with the current cumulative removal helper.

---

# 62. Troubleshooting: Repeated Elevation Prompt

If the same still-current Root CA is already installed but every startup asks to install it again, inspect:

- trust-store status detection;
- certificate thumbprint;
- wrong user/system trust scope;
- stale generated helper;
- project copy mismatch.

Repeated elevation should not be normal when the expected trust state is already current.

---

# 63. Troubleshooting: Linux sudo Appears Before Consent

The intended flow is:

```text
prompt first
      ↓
sudo only after Yes
```

A launcher that requests `sudo` before the user consents to the trust-store change is not following the intended privilege order.

---

# 64. Troubleshooting: Removal Refuses a Certificate

A removal helper can intentionally refuse deletion when the installed certificate bytes do not match an authenticated managed identity.

That failure should be investigated.

Do not weaken the helper to delete an unrelated trust-store entry merely because it occupies an expected name/thumbprint context.

---

# 65. Certificate Security Principles

```text
Trust the Root CA, not each rotating leaf.
```

```text
Keep Root CA private key server-side.
```

```text
Verify certificate/key relationships before reuse.
```

```text
Require server-authentication capability for the TLS leaf.
```

```text
Preserve exact hostname coverage.
```

```text
Keep SNI connection-local.
```

```text
Ask before elevation.
```

```text
Run the server unprivileged where practical.
```

```text
Authenticate historical managed CA identities before cleanup.
```

```text
Fail closed on unsafe certificate/trust-store paths.
```

---

# 66. Platform Validation Checklist

## Windows

- [ ] Root CA install prompt appears only when needed.
- [ ] UAC follows user consent.
- [ ] expected Root CA installs into the machine trust store.
- [ ] installation verifies.
- [ ] current state is recognized on rerun.
- [ ] HTTPS request succeeds.
- [ ] cancellation is handled cleanly.
- [ ] cumulative removal helper verifies and removes managed identities.

## Linux

- [ ] launcher starts as normal user.
- [ ] install question appears before `sudo`.
- [ ] supported trust-store family is detected.
- [ ] trust anchor path is safe.
- [ ] Root CA installation succeeds.
- [ ] trust-store update succeeds.
- [ ] installation verifies.
- [ ] normal Repeater runtime is not unnecessarily root.
- [ ] removal verifies managed identity before deletion.

## macOS

- [ ] generated helper runs.
- [ ] authorization follows consent.
- [ ] public Root CA installs into intended System keychain trust.
- [ ] installation verifies.
- [ ] HTTPS request succeeds.
- [ ] current state is recognized.
- [ ] cumulative removal helper removes only authenticated managed identities.

---

# 67. Release Validation Checklist

For certificate/TLS changes:

- [ ] four-hour Root CA policy passes.
- [ ] Root CA renewal window is correct.
- [ ] Root CA Basic Constraints identify a CA.
- [ ] Root CA certificate/private-key pair matches.
- [ ] 30-minute leaf policy passes.
- [ ] leaf renewal behavior passes.
- [ ] leaf is not a CA.
- [ ] TLS Web Server Authentication EKU is present/accepted.
- [ ] required SAN hostnames are covered.
- [ ] leaf chains to the managed Root CA.
- [ ] SNI routing passes.
- [ ] concurrent SNI connections remain isolated.
- [ ] HTTP/HTTPS connection identity remains isolated.
- [ ] Client-CA package contains no private Root CA material.
- [ ] Client-CA rollover history authenticates correctly.
- [ ] Windows install/remove passes.
- [ ] Linux install/remove passes.
- [ ] macOS install/remove passes.
- [ ] unsafe trust-anchor paths fail closed.
- [ ] legacy managed certificate cleanup remains controlled.
- [ ] rotating CA-signed leaf is not treated as a Root-store deletion target.
- [ ] full Repeater HTTPS tests pass.

---

# 68. Responsibility Summary

| Area | Responsibility |
| --- | --- |
| **Root CA** | Provide the short-lived local trust anchor |
| **Root CA key** | Remain server-side and sign local TLS state |
| **Server leaf** | Present current HTTPS identity to clients |
| **SAN** | Cover required supported hostnames |
| **EKU** | Permit TLS Web Server Authentication |
| **SNI** | Preserve requested hostname per TLS connection |
| **Client-CA package** | Distribute only public trust material and helpers |
| **Install helpers** | Validate and install the expected Root CA |
| **Rollover history** | Preserve authenticated prior managed public CA identities |
| **Removal helpers** | Verify and remove only managed trust identities |
| **Platform launchers** | Coordinate consent, elevation, trust setup, and server startup |
| **Verifier** | Validate repository bytes separately from TLS trust |

---

# 69. Where to Go Next

The next page documents the manifests, inventories, and persistent metadata that describe the repository:

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**

Related pages:

- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Installation & Quick Start](Installation-and-Quick-Start)**
- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[Integrity & Trust Model](Integrity-and-Trust-Model)**
- **[Testing & Self-Test](Testing-and-Self-Test)**
- **[Troubleshooting](Troubleshooting)**

---

## Previous Page

**[8. HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**

## Next Page

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
