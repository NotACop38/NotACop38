# Tyler Graves

**Cybersecurity AI Engineer** with a background in AI security, detection engineering, incident response, OT/ICS security, and reverse engineering.

[LinkedIn](https://www.linkedin.com/in/tyler-graves-security)

## CVEs

<!-- Order by severity, highest first. -->

- **[CVE-2026-125657](https://github.com/ash-project/ash_graphql/security/advisories/GHSA-f6hw-6rgq-76gr)** (High, CVSS 8.7) in AshGraphql, the GraphQL extension for the Elixir framework Ash. The Relay `node` query bypassed the configured depth limit, allowing denial of service through a single deeply nested request. Fixed in 1.13.1.
- **[CVE-2026-137446](https://github.com/ash-project/ash/security/advisories/GHSA-q472-8jmg-pv57)** (Low, CVSS 2.1) in Ash itself. Generic actions ran their transaction hooks before authorization, so hook code executed for callers the policies deny. Fixed in 3.39.2.

## Currently building

- **GPU weight integrity monitor.** Re-hashes LLM weights in GPU memory with a hand-written PTX kernel and checks them against a signed BLAKE3 Merkle manifest, or against a baseline captured at load time when the serving stack repacks tensors. A flipped bit is traced to the tensor and byte, and the monitor can alert, restore the weights, or stop serving. The host library is x86-64 assembly, BLAKE3 included.
- **UEFI media-inspection kiosk.** Checks USB drives before they enter an isolated control network. It boots as one UEFI application with no operating system, never exits boot services, and reads the drive through its own GPT, FAT, and exFAT parsers: fuzzed C11 with no malloc and no recursion. Hashing is SHA-NI assembly and the policy is Ed25519-signed.
- **Air-gap red-team toolkit.** Jumps air gaps over audio (FSK with Reed-Solomon) and screen-to-camera QR. Then it works the OT network: discovery, exploitation, credential harvesting, and persistence, with C2 and exfil tunneled through Modbus registers. Built for authorized engagements.

The source for these projects is private.

**Languages:** Python, C, Rust, PowerShell, x86-64 assembly
