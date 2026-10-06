# Installation & Quick Start

> The shortest supported path from the Creator source to a verified local repository and running Repeater.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

Requires **Python 3.10 or newer**.

# 2. Before You Begin

Plan for a permanent project location, substantial disk space, and temporary Internet access while required resources are being acquired. Do not begin by redirecting Topaz hostnames to the local machine; upstream access is needed until downloading/recovery is complete.

# 3. Project Layout

Place the Creator in the parent project directory:

```text
<ProjectRoot>/
├── Topaz_Offline_Download_Creator-7.0.3(263).py
└── TopazServer/          ← generated/runtime tree
```

Do not place the Creator inside `TopazServer/`.

# 4. Run the Creator

Windows:

```powershell
py -3 ".\Topaz_Offline_Download_Creator-7.0.3(263).py"
```

Linux/macOS:

```bash
python3 "Topaz_Offline_Download_Creator-7.0.3(263).py"
```

The Creator validates/generates the matched package and prompts for the installation profile.

# 5. Choose the Installation Profile

The current v3 selection supports current and legacy application families while keeping Raw Models and dynamic state mandatory. Current Video is **1.6.1 or 1.7.1**; legacy Gigapixel is **5.5.2 or 8.4.4**; legacy Video AI is **3.1.8 or 7.1.5**.

The profile is written to:

```text
TopazServer/Config/Topaz_Offline_Download_Creator_Install_Selection.json
```

and protected by a canonical SHA-256. Older v1/v2 profiles can migrate under controlled rules.

# 6. Run the Generated Launcher

Use the launcher under `TopazServer/Config/` for the normal coordinated workflow:

```text
Topaz_Offline_Download_Creator_7.0.3.bat
Topaz_Offline_Download_Creator_7.0.3.sh
Topaz_Offline_Download_Creator_7.0.3.command
```

It coordinates generated-program integrity checks, validation, downloading/repair, verification, certificate/network preparation, and server startup.

# 7. Downloader Phase

The Downloader authenticates the build inventory, resolves the selected physical set, checks current files, and acquires only what is required.

Do not add local hosts-file redirects before this phase is complete. The Downloader deliberately blocks acquisition when a target hostname resolves back to the local Repeater.

# 8. Verifier Phase

A full Verifier run must pass after download/repair. The Verifier independently scans the selected repository, dynamic state, supplemental content, and Server Assets rather than trusting the Downloader's completion message.

A clean result should show successful SHA-256/file-content integrity with no unresolved primary inventory failures.

# 9. Configure Local HTTPS

The generated environment creates a managed Root CA and short-lived server leaf. The local machine must trust the public Root CA before HTTPS requests can validate normally.

Use the generated platform helper instead of manually importing `cert.pem` as a root certificate. The rotating server leaf is **not** the trust anchor.

# 10. Configure Hostname Resolution

After acquisition/verification, the supported Topaz hostnames used by the Repeater can be redirected to the local server. Hostname routing and certificate trust are separate: both must be correct for HTTPS.

For remote LAN clients, install the public Client-CA trust on those clients and direct their hostname resolution to the server machine.

# 11. Start the Repeater

The Repeater serves explicit owned routes from `TopazServer/Mirror/`. Ordinary known model routes can answer local HTTP and HTTPS requests; special probe/support routes retain their explicit protocol policy.

A file merely existing under `Mirror/` does not make it network-visible.

# 12. Test an Application

Launch a supported application and exercise a feature that needs local resources. A useful validation chain is:

```text
hostname resolves locally
→ TLS/HTTP connection succeeds
→ correct route owner is selected
→ correct local bytes are served
→ application accepts resource
```

# 13. Handle New Runtime Requests

If the Repeater records an approved unresolved request in Error.txt, stop the local redirection as required, rerun the Creator recovery workflow, then rerun the Verifier before returning the server to normal use.

Do not manually delete Error.txt entries to create a false clean state.

# 14. Updating the Selection

Rerun the Creator to change the active application profile. Build 263's v3 selection is integrity sealed, and repair state that no longer belongs to the new profile is reconciled instead of blindly reused.

# 15. Updating the Creator

For a newer Creator build:

1. stop the Repeater;
2. verify and back up the current known-good repository;
3. replace the Creator in `<ProjectRoot>`;
4. run the new Creator and allow migration/reconciliation;
5. regenerate the full matched package;
6. run Downloader and full Verifier;
7. retest the server/application.

Do not mix generated programs from different builds.

# 16. Common First-Run Problems

| Symptom | First check |
| --- | --- |
| Python command fails | Python 3.10+ and quoted Creator filename |
| Downloader cannot reach source | Remove/comment local hosts redirects |
| HTTPS warning | Root CA trust and hostname/SNI |
| 404 from Repeater | Exact route owner, host, path, and case |
| SHA mismatch | Preserve evidence; do not overwrite blindly |
| `Selection needed` | Enable the owning application/version and regenerate |
| Disk-full failure | Free space before retry; terminal resource failures take precedence |

# 17. Known-Good Backup

Back up only after the full chain is clean:

```text
Downloader complete → Verifier PASS → server test PASS → no unresolved recovery → backup
```

# 18. Related Pages

Use **[Downloader](Downloader)** and **[SHA-256 Verifier](SHA-256-Verifier)** for acquisition/verification details, **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)** for trust setup, and **[Troubleshooting](Troubleshooting)** when the normal flow breaks.

## Previous Page

**[1. Home / Project Overview](Home)**

## Next Page

**[3. Architecture / How It Works](Architecture-and-How-It-Works)**
