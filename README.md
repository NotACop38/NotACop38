# Tyler Graves

**Cybersecurity AI Engineer** with a background in AI security, detection engineering, incident response, OT/ICS security, and reverse engineering.

[LinkedIn](https://www.linkedin.com/in/tyler-graves-security)

## Currently building

- **GPU weight integrity monitor.** Re-hashes LLM weights in GPU memory with hand-written PTX and checks them against a signed BLAKE3 Merkle manifest, or a load-time baseline where the server repacks tensors. A flipped bit is traced to the tensor and byte, and the monitor can alert, restore the weights, or stop serving. The library is hand-written x86-64 assembly.
- **UEFI media-inspection kiosk.** Checks USB drives before they go into an isolated control network, with no operating system involved. It boots as one UEFI application, never exits boot services, and reads the drive through its own GPT, FAT and exFAT parsers: fuzzed C11 with no malloc and no recursion. Hashing is SHA-NI assembly and the policy is Ed25519-signed.
- **Air-gap red-team toolkit.** Jumps air gaps over audio (FSK with Reed-Solomon) and screen-to-camera QR. Then it works the OT network: discovery, exploitation, credential harvesting and persistence, with C2 and exfil tunneled through Modbus registers. Built for authorized engagements.

The source for these projects is currently private.

**Languages:** Python, C, Rust, PowerShell, x86-64 assembly
