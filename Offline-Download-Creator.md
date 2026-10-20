# Offline Download Creator

The Creator is the **coordinator**: it validates the frozen reference data, collects installation choices, handles eligible recovery, and generates a matched local environment.

## Normal workflow

1. Validate the embedded Manifest V2 snapshots and index.
2. Resolve current/legacy application selection, including optional RAW Algorithm Models.
3. Reconcile eligible `Error.txt` recovery and dynamic manifest state.
4. Generate the Downloader, Verifier, Repeater, platform launchers, certificate helpers, and mapping reports.
5. Let the generated workflow acquire, verify, and serve the selected files.

The generated programs and manifests are a **matched build set**. Do not substitute generated files from another Creator revision.

## Selection and inventory

The current profile is **schema v4** with canonical SHA-256 sealing, stored in `TopazServer/Config/`. It restricts active installation groups, not the frozen inventory itself. The mandatory 132 Raw Models are distinct from the **optional** 1,004 RAW Algorithm Models.

## Recovery and alternate sources

The Creator classifies approved unresolved requests and can probe documented alternatives for a known frozen resource. A different retrieval URL never grants permission to accept different bytes: recovered frozen files must match expected size and SHA-256. Disk exhaustion and other terminal resource failures are not hidden behind an earlier HTTP/integrity error.

Runtime discoveries go into separate inventory/asset manifests and are reconciled with Server Assets where applicable. They do **not** rewrite the frozen Manifest Index.

## Public use

Run the Creator with no arguments for normal package generation, `--help` for guidance, or `--self-test` for its regression harness. Full CLI details: [Command-Line Reference](Command-Line-Reference).

See [Downloader](Downloader), [Manifests](Manifests-and-Asset-Inventory), and [Recovery](Dynamic-Recovery-and-Error-Discovery) for the respective responsibilities.

---

**Previous:** [4. Supported Applications & Versions](Supported-Applications-and-Versions) · **Next:** [6. Downloader](Downloader)
