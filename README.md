# Tyler Graves

**Cybersecurity AI Engineer** with a background in AI security, detection engineering, incident response, OT/ICS security, and reverse engineering.

[LinkedIn](https://www.linkedin.com/in/tyler-graves-security)

## Current projects

- **AI model integrity.** Building a runtime monitor that continuously re-hashes LLM weights in GPU memory with hand-written PTX, measuring them against a signed BLAKE3 Merkle manifest — or a load-time baseline where the runtime repacks tensors — within a fixed memory-bandwidth budget. A single flipped bit, from silent hardware corruption or a Rowhammer attack, is localized to the tensor and byte, then alerted, repaired from the sealed copy, or used to fail the model closed.
- **Removable-media inspection.** Building an offline kiosk that boots as a single UEFI application — no operating system, no network stack, no shell — and parses hostile USB media with its own bounded C rather than any OS filesystem driver. MBR/GPT partitions and FAT/exFAT volumes are decoded by fuzzed, allocation-free code with checked arithmetic and no pointer casts over on-disk structures; each file is hashed in a single pass with SHA-NI assembly, judged against an Ed25519-signed policy, and committed to a hash-chained audit log before any verdict shows.
- **Air-gap assessment.** Building a red-team toolkit for authorized industrial (OT/ICS) engagements that defeats air gaps and models the full attack chain. It carries data across isolated boundaries over covert acoustic (Reed–Solomon-coded FSK) and optical (screen-to-camera) channels, triages the RF spectrum from `rtl_power` and `hackrf_sweep` captures, and chains discovery, credential access, persistence, and C2 — tunneling and exfiltrating over live industrial protocols such as Modbus. Every action lands in a verifiable evidence pack.

The source for these projects is currently private.

**Languages:** Python, C, Rust, PowerShell, x86-64 assembly
