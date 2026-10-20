# Testing & Self-Test

The Creator's built-in regression harness checks whether its coordinated components preserve their intended relationships. **Passing self-tests is not the same as confirming every application workflow on every machine.**

## Run the consolidated test

```powershell
py -3 ".\Topaz_Offline_Download_Creator.py" --self-test
```

The harness checks matching generated tools and important success and failure paths. **Build 263 Windows and Linux self-test passes have been recorded**, but Linux execution of the exact source supplied for the documentation audit was not established. These results do not prove every application/version workflow or macOS configuration.

## What the tests cover

- Frozen manifest/index identity, inventory accounting, collision maps, and selected-versus-optional file sets.
- Selection migration and integrity sealing, including optional RAW Algorithm Models.
- Request ownership, local HTTP/HTTPS policy, GET/HEAD and byte ranges.
- Recovery decisions, `Error.txt` state, approved probing, SHA mismatch quarantine, and repair behavior.
- Resume/checkpoint validation, transfer limits, ZIP-content checks, and filesystem substitution defenses.
- Root CA/leaf lifecycles, trust-helper expectations, matched generated programs, and repeatable output.

Optional RAW Algorithm Models are **never auto-included** by selection merely because their frozen manifest exists. A full Verifier run is still necessary for installed bytes.

## Before trusting an installation

A practical acceptance sequence is: **generate → download → full Verifier PASS → serve/test supported routes → confirm no unresolved recovery → back up**. Preserve evidence on failures; do not promote a build solely because unit tests passed.

See [Integrity & Trust Model](Integrity-and-Trust-Model) and [Command-Line Reference](Command-Line-Reference).

---

**Previous:** [15. Troubleshooting](Troubleshooting) · **Next:** [17. Known Limitations](Known-Limitations)
