# Known Limitations

This project preserves a defined **captured resource-delivery environment**. Its scope and guarantees should not be confused with all services a Topaz application may need.

## Coverage and availability

- Captured inventory does **not** prove that every feature of every supported application has been exercised.
- A source removed upstream cannot necessarily be recovered later; the historical route may still be worth retaining.
- One Video AI 7.1.5 package, `astra_support/20250825/models.zip`, remains documented without authoritative size/SHA-256 metadata.
- The extra 24 Gigapixel 5.5.2 GHC references are restricted candidates, not trusted frozen files.
- Optional RAW Algorithm Models increase storage/download demands when selected. Probing and host aliases are reference/route data, not extra verified files by default.

## What the Repeater does not replace

- Licensing, activation, account services, remote compute, cloud services, application updates, or arbitrary Internet hosts.
- A general transparent proxy or an unrestricted web root.
- A valid HTTPS client trust setup on every machine simply by running the server.

Direct IP or `localhost` resource access is intentionally disabled. Normal local hostname routing and current Root CA trust are required where applicable.

## Operational boundaries

Downloads still depend on available approved HTTPS sources, disk space, and working certificates. A full Verifier pass applies to the **actual selected scope**; it does not certify optional files that were not installed. Filesystem and OS trust behavior can vary by platform; a backup remains necessary.

See [Supported Applications & Versions](Supported-Applications-and-Versions), [Integrity & Trust Model](Integrity-and-Trust-Model), and [Troubleshooting](Troubleshooting).

---

**Previous:** [16. Testing & Self-Test](Testing-and-Self-Test) · **Next:** [18. Changelog / Release History](Changelog-and-Release-History)
