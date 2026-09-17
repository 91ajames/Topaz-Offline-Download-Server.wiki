# Certificates & Local HTTPS

> The **Certificates & Local HTTPS** subsystem allows the **Topaz Offline Download Server** to answer supported Topaz HTTPS requests locally while preserving the hostname and TLS behavior expected by the application.

The certificate workflow is generated and managed by the current **[Offline Download Creator](Offline-Download-Creator)** and **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)** release.

---

# 1. Current Documentation Baseline

This page documents certificate and local HTTPS behavior for the current project baseline:

```text
Topaz Offline Download Creator
Version: 7.0.3
Build:   262
```

The certificate workflow is not a separate unrelated utility.

It is part of the generated Repeater environment and should be used with the matching:

- Server Repeater;
- platform launcher;
- certificate helper;
- manifests;
- current project configuration.

---

# 2. Why a Local Certificate Is Required

Supported Topaz applications can request model and support files over HTTPS.

A local server therefore needs more than:

```text
hostname → local IP
```

It also needs:

```text
TLS handshake
+
certificate accepted by the operating system
+
hostname context preserved
```

Without that, the application may reach the local machine but refuse the HTTPS connection.

Conceptually:

```text
Topaz application
      ↓
https://models.topazlabs.com/...
      ↓
hostname resolves locally
      ↓
TLS handshake
      ↓
local certificate presented
      ↓
certificate trusted
      ↓
Repeater serves local resource
```

---

# 3. Local HTTPS Is a Separate Layer from Hostname Routing

Two things must work independently:

## Name resolution

The requested Topaz hostname must resolve to the local or LAN server.

## TLS trust

The client must accept the certificate presented by the local Repeater.

Therefore:

```text
correct hosts/DNS
      ≠
working HTTPS
```

and:

```text
trusted certificate
      ≠
correct hostname routing
```

Both must be correct.

---

# 4. Local HTTPS Architecture

The HTTPS path can be summarized as:

```text
Topaz application
      ↓
requests supported Topaz hostname
      ↓
local hosts/DNS mapping
      ↓
Repeater accepts TCP connection
      ↓
TLS ClientHello
      ↓
SNI identifies hostname
      ↓
Repeater presents local certificate
      ↓
OS/client trust validation
      ↓
HTTPS request proceeds
      ↓
local repository asset served
```

The certificate is therefore one part of a larger host-aware serving system.

---

# 5. SNI and the Certificate

SNI stands for **Server Name Indication**.

During the TLS handshake, the client can indicate the hostname it expects to reach.

Example:

```text
SNI:
models.topazlabs.com
```

The Repeater uses the requested hostname context while establishing the local HTTPS connection.

This allows one local Repeater to handle several Topaz hostnames without flattening them into one anonymous TLS endpoint.

---

# 6. Known Hostnames

The project has handled local HTTPS requests for infrastructure including:

```text
models.topazlabs.com
image-models.topazlabs.com
models-r2.topazlabs.com
video-models.topazlabs.com
veai-models.topazlabs.com
et.topazlabs.com
api.topaz-labs.net
```

The current release determines the actual hostname set used by the generated server.

Do not manually add unrelated hostnames to the certificate/server configuration unless you are intentionally modifying the project.

---

# 7. Certificate Creation Happens at Server Startup

The active certificate lifecycle is tied to Repeater startup rather than being permanently fixed at Creator generation time.

Conceptually:

```text
Start Repeater
      ↓
check certificate state
      ↓
current?
   ┌──┴───┐
   │      │
  Yes     No
   │      │
   ▼      ▼
use     create/replace
current certificate
```

This allows the server to keep its local TLS material current automatically.

---

# 8. Short-Lived Certificate Policy

The project uses short-lived local certificates rather than treating one generated certificate as permanent.

The current project policy has used a **30-minute certificate lifetime**.

That means the Repeater can periodically need to create a replacement certificate.

This is expected behavior.

The short lifetime helps ensure:

- stale certificate state does not persist indefinitely;
- certificate generation remains testable;
- startup logic remains responsible for current TLS state;
- replacement behavior is exercised regularly.

---

# 9. Certificate Rotation Does Not Mean Reinstallation Every Time

The project distinguishes between:

```text
certificate file generation
```

and:

```text
system trust installation state
```

The platform helper can determine whether the expected local certificate installation is already current.

A healthy rerun may report:

```text
Certificate Installation (Local): CURRENT
```

When the installed state is current, the launcher should avoid unnecessary reinstall behavior.

---

# 10. Current Certificate Status

A normal preflight should establish whether the local certificate state is:

```text
CURRENT
```

or whether installation/update is required.

This helps prevent repetitive privilege prompts on every Repeater launch.

The expected user experience is:

```text
Start launcher
      ↓
inspect local certificate state
      ↓
CURRENT
      ↓
continue to network/server startup
```

when no trust-store action is required.

---

# 11. Extended Key Usage

The generated server certificate includes the appropriate TLS server usage.

The relevant EKU is:

```text
TLS Web Server Authentication
```

This matters because a certificate can exist and even be trusted while still being unsuitable for server authentication if the expected usage is missing.

Conceptually:

```text
certificate trusted
+
hostname context correct
+
server-auth EKU present
=
usable local TLS certificate
```

---

# 12. Why EKU Matters

A certificate without appropriate server-auth usage can be rejected by clients or operating systems.

Therefore:

```text
certificate exists
      ≠
certificate is valid for HTTPS server use
```

The current generated certificate logic includes the server-authentication purpose required by the Repeater.

---

# 13. Certificate Installation Prompt

The project intentionally asks the user before performing local trust-store installation.

Expected sequence:

```text
Certificate not current / not installed
        ↓
Install the certificate now? (Y/N)
        ↓
user chooses
```

The user should remain in control of whether the system trust store is modified.

---

# 14. Privilege Elevation Happens After Consent

A key behavior of the launcher is:

```text
ask first
      ↓
request elevation only after Yes
```

It should not ask for:

- UAC approval;
- sudo password;
- administrator authorization;

before the user has chosen to install the certificate.

This keeps privileged actions predictable and scoped.

---

# 15. Windows Certificate Installation

On Windows, certificate installation may require administrator elevation.

The normal flow is:

```text
launcher starts
      ↓
certificate state checked
      ↓
Install the certificate now? (Y/N)
      ↓
Yes
      ↓
UAC prompt
      ↓
certificate installation
      ↓
local installation verification
```

A successful install should then allow later runs to recognize the current state.

---

# 16. Windows UAC Cancellation

If the user cancels the Windows UAC prompt:

```text
certificate installation
      ↓
not completed
```

The helper should report the result cleanly.

A canceled elevation request must not be treated as:

```text
certificate installed successfully
```

The user can rerun the generated helper or launcher later.

---

# 17. Windows Rerun Behavior

After successful installation, a later run should normally recognize:

```text
Certificate Installation (Local): CURRENT
```

and continue without another unnecessary UAC prompt.

If Windows repeatedly requests installation despite successful prior setup, see the troubleshooting section below.

---

# 18. Windows Certificate Removal

The project generates a Windows certificate-removal helper.

Use the generated removal helper when intentionally cleaning up the local certificate.

This is preferable to manually deleting certificates from Windows stores because:

- the helper targets the project-managed certificate state;
- manual removal can target the wrong entry;
- the helper provides a repeatable cleanup path.

---

# 19. Linux Certificate Installation

On Linux, the certificate can require installation into the system trust store.

The expected flow is:

```text
launcher starts as normal user
      ↓
certificate state checked
      ↓
Install the certificate now? (Y/N)
      ↓
Yes
      ↓
sudo requested
      ↓
trust-store update
      ↓
installation verified
      ↓
server continues under normal user context
```

The important point is:

> `sudo` should be requested only when a system-level trust operation actually requires it.

---

# 20. Linux sudo Ordering

The expected sequence is deliberately:

```text
question first
sudo second
```

not:

```text
sudo password first
question second
```

This prevents needless privilege prompts if the user intends to answer No.

---

# 21. Linux Privilege Drop

After privileged certificate work is complete, the server should not remain unnecessarily elevated.

The project has explicitly validated behavior where the server reports returning to the ordinary user context.

Conceptually:

```text
privileged trust-store operation
        ↓
complete
        ↓
server privileges dropped
        ↓
normal Repeater runtime
```

This follows the principle of least privilege.

---

# 22. Linux Trust-Store Update Messages

Linux certificate installation can invoke distribution trust-store tools.

These tools may print their own system messages.

For example, a trust-store refresh can produce warnings about files that are intentionally not processed as individual certificates.

Such output should be interpreted in context.

A system warning does not automatically mean the project certificate failed to install.

The important final checks are:

```text
installation command result
+
local certificate verification
```

---

# 23. Linux Rerun Behavior

After a correct installation, a later Linux run should recognize the current local certificate state and avoid repeated installation work.

If the launcher requests sudo every run, investigate:

- trust-store location;
- generated certificate state;
- installation verification;
- certificate rotation;
- stale helper state.

---

# 24. Linux Certificate Removal

Use the generated Linux removal helper where available.

A clean removal should:

- remove the project-managed certificate from the expected trust location;
- refresh the trust store where required;
- leave unrelated certificates unchanged.

Avoid manually deleting arbitrary CA files unless you are certain which entry belongs to the project.

---

# 25. macOS Certificate Installation

On macOS, local certificate installation can require administrator authorization.

The generated platform helper should coordinate:

- certificate state check;
- user consent;
- system trust installation;
- verification;
- Repeater startup.

As on other platforms, the user should be asked before privileged trust-store modification occurs.

---

# 26. macOS Certificate Removal

Use the generated macOS removal helper where provided.

The goal is to remove only the certificate state created for the Topaz Offline Download Server.

Do not remove unrelated trusted certificates.

---

# 27. Local Trust Verification

After installation, the project verifies that the certificate is available in the expected local trust context.

The useful result is not simply:

```text
install command returned
```

but:

```text
Local certificate installation verified.
```

This catches cases where a command was attempted but the trust state did not actually become usable.

---

# 28. Installation Verification vs. TLS Verification

These are related but distinct checks.

## Installation verification

Confirms the expected certificate is installed in the local trust environment.

## TLS verification

Confirms an actual application/client can establish HTTPS with the Repeater.

A full setup should ultimately pass both.

---

# 29. Server Certificate vs. Public Internet Certificate

The project certificate is a **local serving certificate** for the offline environment.

It is not intended to replace or impersonate a public certificate on the Internet.

Its purpose is:

```text
trusted local Topaz hostname
      ↓
local Repeater
```

inside the user's controlled machine or trusted LAN.

---

# 30. Trusted Local Scope

The certificate/server system is intended for:

```text
localhost
```

or:

```text
trusted LAN
```

It is not designed as a public Internet-facing certificate deployment.

Do not expose the Repeater and its local trust model to untrusted networks unnecessarily.

---

# 31. Certificate and LAN Clients

For LAN operation, the client machine must trust the local certificate state used by the server.

It is not enough for the server machine itself to trust its certificate.

Conceptually:

```text
Server:
Repeater running
        +
Client:
hostname points to server
        +
Client:
certificate trusted
        =
LAN HTTPS works
```

The exact installation workflow depends on how the current generated helpers are used.

---

# 32. Certificate and Hostname Matching

The TLS client expects the certificate/server context to match the hostname it requested.

Example:

```text
requested:
models.topazlabs.com
```

The local HTTPS environment must be prepared for that hostname.

A certificate that is trusted but does not match the requested hostname can still fail validation.

---

# 33. Hostname Mismatch

Typical failure:

```text
certificate trusted
+
wrong hostname coverage
=
TLS failure
```

This is why hostname handling, SNI, and certificate generation belong to one coordinated Repeater design.

---

# 34. SNI Context Must Stay Connection-Local

The Repeater may handle several TLS connections concurrently.

Each connection can request a different hostname.

Correct behavior:

```text
SSLSocket A
    ↔
models.topazlabs.com

SSLSocket B
    ↔
video-models.topazlabs.com
```

One connection's hostname must not overwrite another's state.

---

# 35. SNI State Cleanup

When a TLS connection closes, connection-specific SNI state should be released.

This prevents stale hostname context from accidentally affecting later connections.

Correct cleanup is especially important for a long-running local server.

---

# 36. HTTP Does Not Require TLS

Plain HTTP requests do not use the local certificate.

Therefore:

```text
HTTP route works
```

does not prove:

```text
HTTPS certificate works
```

Always test HTTPS independently.

---

# 37. HTTPS-Only Routes

Some routes are intentionally HTTPS-only.

A successful certificate/TLS setup is therefore necessary to test those routes correctly.

The project includes self-test/regression coverage for HTTPS-only behavior so an HTTP handler does not accidentally serve the same route.

---

# 38. Certificate Rotation Lifecycle

A simplified lifecycle is:

```text
Repeater starts
      ↓
check existing certificate
      ↓
still current?
  ┌───┴────┐
  │        │
 Yes       No
  │        │
  ▼        ▼
Use it   generate new certificate
             ↓
      local trust current?
          ┌──┴───┐
          │      │
         Yes     No
          │      │
          ▼      ▼
       continue  ask user to install
```

The exact internal implementation can evolve, but the operational goal remains the same.

---

# 39. Certificate Expiration

Because the certificate is short-lived, expiration is expected if the server has not refreshed it.

A stale certificate can produce TLS errors.

The correct response is normally:

```text
restart current Repeater/launcher
```

so the current certificate lifecycle logic can run.

Do not manually extend certificate dates.

---

# 40. System Clock Matters

Certificate validation depends on time.

If the operating-system clock is significantly wrong, a certificate can appear:

- not yet valid;
- already expired.

If TLS unexpectedly fails, confirm system date/time before assuming the generated certificate logic is broken.

---

# 41. Certificate Files Should Not Be Shared Publicly

The generated certificate material belongs to the user's local offline-server environment.

Do not publish private certificate material as part of public wiki documentation or release examples.

Documentation can show:

- filenames;
- status;
- installation steps;

without exposing private key contents.

---

# 42. Do Not Reuse Unrelated Certificates

Avoid substituting:

- arbitrary self-signed certificates;
- certificates from another project;
- certificates generated for unrelated hostnames.

The current Repeater expects certificate behavior coordinated with its own host/SNI logic.

---

# 43. Do Not Disable TLS Verification Just to Make It Work

If HTTPS fails, the correct response is to fix:

- certificate generation;
- hostname matching;
- trust installation;
- SNI;
- system time;
- client trust;

rather than globally disabling certificate verification.

Disabling TLS verification weakens the trust model and hides the actual configuration problem.

---

# 44. Do Not Disable HTTPS

If a supported Topaz application expects HTTPS, replacing the path with plain HTTP is not equivalent.

The project specifically preserves HTTPS behavior so the application can continue using the protocol it expects.

---

# 45. Certificate Removal Use Cases

Use the removal helper when:

- decommissioning the offline server;
- cleaning up a test machine;
- replacing a broken local trust state;
- validating clean first-run installation behavior;
- preparing a machine for a fresh certificate test.

Removal should be intentional.

---

# 46. Clean Reinstallation Test

A useful certificate regression test is:

```text
remove project certificate
      ↓
start launcher
      ↓
certificate reported missing/not current
      ↓
user chooses Yes
      ↓
platform elevation
      ↓
installation verified
      ↓
restart
      ↓
status becomes CURRENT
```

This tests both first-install and rerun paths.

---

# 47. Windows Clean Reinstallation Test

A Windows validation can include:

```text
1. Remove project certificate using helper
2. Start launcher
3. Confirm install prompt appears
4. Approve UAC
5. Confirm local installation verification
6. Restart launcher
7. Confirm CURRENT
```

Optional negative test:

```text
cancel UAC
```

and confirm the helper reports failure cleanly.

---

# 48. Linux Clean Reinstallation Test

A Linux validation can include:

```text
1. Remove project certificate using helper
2. Start launcher as normal user
3. Confirm question appears before sudo
4. Answer Yes
5. Enter sudo credentials
6. Confirm trust-store refresh
7. Confirm local certificate verification
8. Confirm runtime returns to normal user privileges
9. Restart launcher
10. Confirm CURRENT
```

---

# 49. macOS Clean Reinstallation Test

A macOS validation can include:

```text
1. Remove project certificate using helper
2. Start generated launcher
3. Confirm install prompt
4. Approve administrator authorization
5. Confirm local trust verification
6. Restart launcher
7. Confirm current state
```

---

# 50. Certificate Status Messages

Useful certificate status output can include states such as:

```text
CURRENT
```

or installation-required information.

The exact wording can evolve.

The important distinction is:

```text
current trusted state
```

vs.

```text
action required
```

---

# 51. Repeater Startup Ordering

A healthy launcher should perform certificate work before declaring the HTTPS server ready.

Conceptually:

```text
certificate preflight
      ↓
local trust setup
      ↓
local certificate verified
      ↓
network/hosts setup
      ↓
Repeater startup
```

This avoids starting an HTTPS endpoint that the client cannot trust.

---

# 52. Certificate Prompt Placement

The install question should appear at a predictable point before the local HTTPS setup proceeds.

It should not be buried after unrelated server output or shown only after an unexpected privilege request.

Predictable prompt placement helps users understand why the system is asking for elevation.

---

# 53. Blank-Line / Console Formatting

Certificate setup output should remain readable.

For example:

```text
certificate update done.

Local certificate installation verified.
```

Clear spacing matters because trust-store tools can print their own messages.

The user should be able to distinguish:

- operating-system output;
- project status;
- final verification result.

---

# 54. Certificate Removal Helper Output

Removal helpers should also fail cleanly.

Examples of useful states:

```text
removed
```

```text
not present
```

```text
operation canceled
```

```text
administrator authorization failed
```

A raw shell/PowerShell stack of unrelated error text should not be the only signal.

---

# 55. Troubleshooting: Certificate Install Prompt Appears Every Run

Possible causes:

- install never completed;
- wrong trust store;
- verification cannot find the installed certificate;
- generated certificate rotated and current one is not trusted;
- stale certificate remains installed but does not match current state;
- helper lacks permissions;
- platform trust refresh failed.

Recommended sequence:

```text
review current status
      ↓
use project removal helper
      ↓
perform clean reinstall
      ↓
restart launcher
      ↓
confirm CURRENT
```

---

# 56. Troubleshooting: Windows UAC Prompt Keeps Returning

Check:

- whether the previous installation was canceled;
- whether the certificate really appears in the expected Windows store;
- whether installation verification succeeded;
- whether the current generated certificate changed;
- whether endpoint security removed it.

Do not assume the repeated prompt is harmless if the installation never becomes `CURRENT`.

---

# 57. Troubleshooting: Linux sudo Appears Before the Question

That is not the intended flow.

The correct behavior is:

```text
ask first
sudo second
```

If a build reverses the order, treat it as a launcher/certificate-flow defect.

---

# 58. Troubleshooting: Linux Asks for sudo Twice

Possible causes include:

- separate privileged operations;
- expired sudo credential cache;
- failed first privileged step;
- trust-store refresh requiring another invocation;
- launcher defect.

Review the output to determine whether both prompts correspond to legitimate separate operations.

A stable current workflow should minimize unnecessary elevation.

---

# 59. Troubleshooting: Linux Trust Warning

A Linux trust-store tool can emit a warning that is not fatal.

Evaluate:

```text
final command status
+
local certificate verification
```

rather than treating every system-generated warning as project failure.

If installation verification fails, then the warning becomes relevant to investigate.

---

# 60. Troubleshooting: Certificate Installed but Browser/Client Rejects It

Check:

- hostname match;
- SNI;
- EKU;
- system time;
- trust-store location;
- whether the application uses the same OS trust store;
- whether the application performs certificate pinning;
- whether an old certificate is cached.

The Repeater's own local installation check may pass even if a particular client uses a different trust mechanism.

---

# 61. Troubleshooting: Wrong Certificate Presented

Check:

- current Repeater process;
- certificate path;
- stale server instance;
- old process still bound to the HTTPS port;
- SNI mapping;
- certificate regeneration state.

Stop old Repeater instances before retesting.

---

# 62. Troubleshooting: Certificate Expired

Restart the current generated launcher/Repeater.

The certificate lifecycle should create a current replacement when necessary.

If it does not, preserve the startup output for investigation.

---

# 63. Troubleshooting: Certificate Not Yet Valid

Check system clock first.

If the system time is correct, regenerate/restart using the current Repeater.

---

# 64. Troubleshooting: TLS Works for One Host but Not Another

Likely areas include:

- hostname coverage;
- SNI mapping;
- route/certificate context;
- client cache;
- hosts/DNS mapping.

Test the failing hostname independently.

---

# 65. Troubleshooting: HTTP Works but HTTPS Does Not

This usually points to:

```text
certificate / TLS / SNI / HTTPS listener
```

rather than repository content.

Check:

- HTTPS port;
- certificate status;
- trust;
- hostname;
- SNI;
- Repeater logs.

---

# 66. Troubleshooting: HTTPS Works Locally but Not from LAN Client

Check:

- LAN client hosts/DNS mapping;
- firewall;
- server LAN IP;
- certificate trust on the client;
- client hostname;
- HTTPS port reachability.

The server machine's trust state does not automatically apply to another client.

---

# 67. Troubleshooting: Application Uses a New Hostname

A new Topaz version can introduce a hostname not represented by the current server/certificate configuration.

Do not manually trust or add it blindly.

Use the normal project workflow:

```text
observe request
      ↓
review scope
      ↓
update Creator/Reapter configuration if appropriate
      ↓
regenerate
      ↓
test certificate/SNI
```

---

# 68. Troubleshooting: Stale DNS / Hosts Cache

After changing local hostname routing, the client may continue using a cached public address.

Possible remedies:

- restart the application;
- flush the platform DNS cache;
- confirm hosts file;
- confirm local IP.

A TLS failure can be misleading if the client is actually reaching the public server rather than the Repeater.

---

# 69. Troubleshooting: Multiple Repeater Instances

Two Repeater instances can cause:

- port conflicts;
- stale certificate presentation;
- confusing logs;
- one process using old generated state.

Before certificate debugging, confirm only the intended current Repeater instance is active.

---

# 70. Certificate and Repository Integrity Are Separate

A perfectly valid certificate does not prove the repository is valid.

Likewise, a perfectly verified repository cannot be used over HTTPS if the certificate setup fails.

The complete trusted path is:

```text
verified repository
        +
correct hostname routing
        +
trusted certificate
        +
correct SNI
        =
successful local HTTPS serving
```

---

# 71. Certificate and Recovery Are Separate

An unknown resource request can arrive over a perfectly healthy TLS connection.

That does not mean the requested asset is trusted.

The flow remains:

```text
TLS succeeds
      ↓
request reaches Repeater
      ↓
asset unknown
      ↓
Error.txt / recovery workflow
```

TLS authenticates the local serving channel; it does not automatically validate unknown repository content.

---

# 72. Certificate and HTTP-to-HTTPS Recovery

A legacy application can request an HTTP URL while the project retrieves the asset from an HTTPS twin.

The local certificate is relevant to the local HTTPS serving path, while source selection remains part of recovery.

These are distinct trust layers.

---

# 73. Certificate Security Principles

The certificate subsystem follows several principles.

## Principle 1

```text
Use HTTPS where the application expects HTTPS.
```

## Principle 2

```text
Ask before modifying the system trust store.
```

## Principle 3

```text
Request elevation only when necessary.
```

## Principle 4

```text
Keep normal server runtime unprivileged where possible.
```

## Principle 5

```text
Preserve hostname/SNI identity.
```

## Principle 6

```text
Verify installation rather than assuming it succeeded.
```

## Principle 7

```text
Rotate short-lived local certificate state instead of depending on stale permanent material.
```

---

# 74. Local Trust Boundaries

The certificate system sits at several trust boundaries.

## OS trust boundary

```text
certificate file exists
      ≠
certificate is trusted
```

## Hostname boundary

```text
certificate trusted
      ≠
certificate matches requested hostname
```

## Usage boundary

```text
certificate trusted
      ≠
certificate valid for server authentication
```

## Runtime boundary

```text
certificate installed
      ≠
Repeater actually loaded that certificate
```

All applicable layers matter.

---

# 75. Certificate State Machine

A simplified state model:

```text
                   ┌─────────────────────┐
                   │ Repeater / Launcher │
                   └──────────┬──────────┘
                              │
                              ▼
                     ┌─────────────────┐
                     │Certificate Current?│
                     └───────┬─────────┘
                          Yes│No
                             │
                 ┌───────────┘ └────────────┐
                 ▼                          ▼
              USE CURRENT            CREATE/ROTATE
                                            │
                                            ▼
                                 ┌────────────────────┐
                                 │Trusted Locally?    │
                                 └────────┬───────────┘
                                      Yes│No
                                         │
                              ┌──────────┘ └─────────┐
                              ▼                      ▼
                           CONTINUE             ASK USER
                                                    │
                                              Yes   │   No
                                                    │
                                           ┌────────┘ └──────┐
                                           ▼                 ▼
                                    REQUEST ELEVATION      CONTINUE
                                    INSTALL / VERIFY       WITHOUT INSTALL
```

The exact runtime behavior depends on current platform and release logic.

---

# 76. Certificate in the Full System

```text
Creator
   ↓
generates Repeater + platform helpers
   ↓
Launcher
   ↓
certificate preflight
   ↓
local trust established
   ↓
hostname routing
   ↓
Repeater starts
   ↓
Topaz application
   ↓
TLS/SNI
   ↓
local repository served
```

---

# 77. Normal Day-to-Day Certificate Behavior

After successful setup, normal startup should be simple:

```text
start launcher
      ↓
certificate status checked
      ↓
CURRENT
      ↓
continue
```

The user should not have to manually reinstall the certificate every time.

---

# 78. When Certificate Work Is Expected

Certificate work is expected when:

- first installing the project;
- the current short-lived certificate needs regeneration;
- trust state was removed;
- the machine was restored or changed;
- a clean certificate test is being performed;
- platform trust state became inconsistent.

---

# 79. When Certificate Work Is Not Expected

Repeated manual certificate installation should not be needed simply because:

- the Downloader ran;
- the Verifier ran;
- a model file changed;
- a new repository asset was downloaded.

Certificate state is tied to local HTTPS, not individual repository content.

---

# 80. Certificate Maintenance Checklist

- [ ] Use the generated current launcher/helpers.
- [ ] Keep the Repeater matched to the current Creator build.
- [ ] Confirm certificate status at startup.
- [ ] Install only when prompted and intended.
- [ ] Confirm local installation verification.
- [ ] Keep normal runtime unprivileged.
- [ ] Use generated removal helpers for cleanup.
- [ ] Avoid manually modifying certificate contents.
- [ ] Check system clock when TLS validity looks wrong.
- [ ] Restart the Repeater after certificate rotation.

---

# 81. Windows Validation Checklist

- [ ] First-run prompt appears.
- [ ] UAC occurs only after user agrees.
- [ ] Install succeeds.
- [ ] Local installation verifies.
- [ ] Repeater starts.
- [ ] HTTPS request succeeds.
- [ ] Rerun reports `CURRENT`.
- [ ] Removal helper works.
- [ ] UAC cancellation is handled cleanly.

---

# 82. Linux Validation Checklist

- [ ] Launcher begins as normal user.
- [ ] Install question appears before sudo.
- [ ] sudo is requested only after Yes.
- [ ] Trust-store installation succeeds.
- [ ] Local installation verifies.
- [ ] Server returns to normal user privileges.
- [ ] HTTPS request succeeds.
- [ ] Rerun recognizes current state.
- [ ] Removal helper cleans up correctly.

---

# 83. macOS Validation Checklist

- [ ] Generated launcher runs.
- [ ] Install question appears.
- [ ] Administrator authorization is requested only after consent.
- [ ] Certificate trust installation succeeds.
- [ ] Local installation verifies.
- [ ] HTTPS request succeeds.
- [ ] Rerun recognizes current state.
- [ ] Removal helper works.

---

# 84. Release Validation Checklist

For a stable project release:

- [ ] Certificate generation succeeds.
- [ ] Certificate lifetime policy is correct.
- [ ] TLS Web Server Authentication EKU is present.
- [ ] Supported hostname context is correct.
- [ ] SNI mapping works.
- [ ] concurrent SNI connections remain isolated.
- [ ] connection cleanup works.
- [ ] first-install path works.
- [ ] current-state path works.
- [ ] rotation path works.
- [ ] Windows install works.
- [ ] Windows removal works.
- [ ] Windows UAC cancellation is clean.
- [ ] Linux install works.
- [ ] Linux prompt precedes sudo.
- [ ] Linux privilege drop works.
- [ ] Linux removal works.
- [ ] macOS install works.
- [ ] macOS removal works.
- [ ] HTTPS-only route test passes.
- [ ] HTTP/HTTPS collision regression test passes.
- [ ] full Repeater HTTPS self-test passes.

---

# 85. Certificate Responsibility Summary

| Area | Responsibility |
| --- | --- |
| **Generation** | Create current local TLS certificate material |
| **Lifetime** | Use the current short-lived certificate policy |
| **EKU** | Include TLS Web Server Authentication usage |
| **SNI** | Preserve requested hostname per TLS connection |
| **Installation** | Add project certificate to local trust when approved |
| **Verification** | Confirm local installation actually succeeded |
| **Rotation** | Replace stale/expired certificate state |
| **Windows** | Coordinate UAC and Windows trust-store behavior |
| **Linux** | Coordinate sudo/trust-store update and privilege drop |
| **macOS** | Coordinate administrator authorization and local trust |
| **Removal** | Provide generated cleanup helper |
| **Rerun** | Recognize and report current trusted state |

---

# 86. Where to Go Next

The next page documents the repository manifests, inventory roles, and how logical asset state maps to physical files:

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**

Related pages:

- **[HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**
- **[Architecture / How It Works](Architecture-and-How-It-Works)**
- **[Offline Download Creator](Offline-Download-Creator)**
- **[Downloader](Downloader)**
- **[SHA-256 Verifier](SHA-256-Verifier)**
- **[Troubleshooting](Troubleshooting)**
- **[Testing & Self-Test](Testing-and-Self-Test)**

---

## Previous Page

**[8. HTTPS Server / Repeater](HTTPS-Server-and-Repeater)**

## Next Page

**[10. Manifests & Asset Inventory](Manifests-and-Asset-Inventory)**
