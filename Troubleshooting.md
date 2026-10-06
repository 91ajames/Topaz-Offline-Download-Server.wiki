# Troubleshooting

> Diagnose by layer: source access, selection, filesystem, integrity, manifests, routing, TLS, then application behavior.

# 1. Current Implementation

```text
Topaz Offline Download Creator 7.0.3
Build 263
```

# 2. Preserve Evidence First

Before deleting or overwriting anything, save the relevant:

- console output;
- Error.txt;
- repair JSON;
- `.FAILED-SHA-BYTE` evidence;
- generated logs/configuration;
- exact Creator/build identity.

Many failure modes are intentionally preserved because they explain what went wrong.

# 3. Quick Diagnostic Order

```text
Python / working directory
→ generated-program integrity
→ selection/configuration
→ upstream network / hosts file
→ disk/filesystem
→ Downloader integrity
→ Verifier/manifests
→ certificate trust
→ route ownership
→ application behavior
```

Start at the earliest failing layer.

# 4. Python or Creator Will Not Start

Confirm Python 3.10+ and quote the Creator filename. The Creator belongs in `<ProjectRoot>/`, beside `TopazServer/`.

On Windows use `py -3`; on Unix prefer `python3`.

# 5. Selection Is Missing or Corrupt

Current selection-v3 lives in `TopazServer/Config/` and is SHA-256 sealed. A hash mismatch means the profile cannot be trusted as current state.

Rerun the Creator to migrate/regenerate selection rather than hand-editing the checksum.

# 6. `Selection needed`

This means the requested file is already known authoritative inventory but belongs to an application/version group that is not active.

Enable the owning group through the Creator, regenerate, and run the normal download/verification flow. Do not recover it as arbitrary dynamic discovery.

# 7. Downloader Cannot Reach Upstream

Check the system hosts file first. If the target Topaz hostname still resolves to the local Repeater, acquisition is intentionally blocked to prevent a feedback loop.

Restore upstream DNS/resolution before Downloader or Creator recovery.

# 8. Disk-Full or Resource Failure

Free space and preserve the partial/evidence state. Build 263 gives terminal resource failures precedence so a disk-full condition is not hidden behind an earlier HTTP or SHA mismatch.

Unknown-size acquisition is bounded at 8,000,000,000 bytes, but sufficient free space is still required for staging and replacement.

# 9. SHA-256 Mismatch

Do not replace the expected digest with the measured one merely to obtain a pass. For authoritative frozen files, the expected hash defines the accepted bytes.

Build 263 may preserve the mismatching candidate as `.FAILED-SHA-BYTE`; keep it for investigation until a correct authoritative copy is recovered.

# 10. Repeated 403/404 on a Known File

Build 263 can use approved probing aliases for eligible authoritative assets. The primary failure must be policy-eligible, and any alternate result still has to match the original expected size/SHA-256.

If all approved aliases fail, the file remains unresolved.

# 11. No-Hash ZIP Failure

If Error.txt identifies a no-hash ZIP content failure, the Downloader can run report-driven bounded ZIP validation. When invalid and network acquisition is available, one managed replacement attempt can occur.

Do not manually mark the report fixed until the replacement actually validates.

# 12. Verifier Keeps Reporting Failures

Read the grouped Error.txt category: missing, size mismatch, hash mismatch, read error, unsafe path, or content mismatch require different actions.

If primary frozen failures are repairable, use the generated schema-3 repair flow and rerun the full Verifier afterward.

# 13. Error.txt Will Not Close

`Found ≠ Fixed`. A valid file may exist while discovered/Server Asset/provenance state remains incomplete, or the final report rewrite may have failed.

Rerun the Creator and let it reconcile durable state. Do not delete unresolved entries manually.

# 14. HTTPS Certificate Warning

Separate the problem into:

1. does the hostname resolve to the local server?
2. does the client trust the current Root CA?
3. does the leaf cover the requested hostname and remain valid?
4. is the Repeater actually presenting the current leaf?

A successful route does not repair trust, and successful trust does not create a missing route.

# 15. Worked Until Root CA Rollover

Leaf rotation normally keeps the same Root CA. Root CA rollover does not. Reinstall the current public Client-CA trust on remote/local clients that still trust only the previous Root CA.

# 16. Repeater Returns 404

Check exact hostname, path, canonical case, and route class. An existing file under `Mirror/` is not automatically served, and special probe/support routes can be HTTPS-only.

Wrong-owner known routes are intentionally denied.

# 17. LAN Client Cannot Connect

Verify:

- hostname resolves to the server machine, not `127.0.0.1` on the client;
- firewall/network access allows the Repeater;
- the client trusts the current Root CA;
- the application uses a hostname covered by the leaf SANs.

# 18. Mixed Generated Files

If launchers report generated-program integrity mismatch, stop and rerun the intended Creator to regenerate the complete package. Do not copy one old Downloader/Verifier/Repeater into a newer build set.

# 19. Restore or Move Problems

After restoring/moving the project, rerun the matching/current Creator, full Verifier, certificate/network checks, and a server/application test. Permissions, trust stores, and filesystem semantics can change even when the bytes are intact.

# 20. When to Back Up Again

After a repair or recovery, create a new known-good backup only after:

```text
Verifier PASS
→ server/application test PASS
→ no unresolved recovery state
```

# 21. Related Pages

See **[Dynamic Recovery & Error Discovery](Dynamic-Recovery-and-Error-Discovery)** for recovery states, **[Certificates & Local HTTPS](Certificates-and-Local-HTTPS)** for TLS problems, and **[Testing & Self-Test](Testing-and-Self-Test)** for regression validation.

## Previous Page

**[14. Command-Line Reference](Command-Line-Reference)**

## Next Page

**[16. Testing & Self-Test](Testing-and-Self-Test)**
