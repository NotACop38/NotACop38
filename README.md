# Tyler Graves

**Detection engineering · DFIR · Reverse engineering**

Boise, Idaho · [LinkedIn](https://www.linkedin.com/in/tyler-graves-security) · [Credentials](#credentials)

I build defensive security tools with reproducible tests and results that analysts can trace to rules, events, or bytes.

## Selected projects

### Detection engineering

**[Sigma-Forge](https://github.com/NotACop38/Sigma-Forge)** is a detection-as-code toolkit and rule set for Windows and LLM gateway logs. The rules compile to Splunk SPL and Microsoft KQL, and their logic is tested offline: each must fire on synthetic attack events and stay silent on benign and near-miss events. A local LLM can also draft new rules with their own test events; drafts are saved only if they pass the same checks.

**[PromptHound](https://github.com/NotACop38/PromptHound)** is an experimental detection pack for LLM applications and AI agents. Its Sigma rules, mapped to the OWASP LLM Top 10 and to MITRE ATLAS or ATT&CK, target attacks such as prompt injection, jailbreaks, and agent tool abuse. The generated SPL and KQL queries are checked on synthetic data in Splunk Enterprise and the Kusto emulator: they must raise exactly the alerts the rules raise offline.

**[SubStation](https://github.com/NotACop38/SubStation)** is a detection pack for industrial protocols (Modbus, DNP3, and Siemens S7), with Sigma and Zeek rules mapped to MITRE ATT&CK for ICS. Its simulator turns attack and benign scenarios into packet captures and event logs, so the rules can be tested without a PLC lab. Zeek and CISA ICSNPP parsers cross-check every generated capture against the simulator's event log.

### Digital forensics & incident response

**[PhishBowl](https://github.com/NotACop38/PhishBowl)** triages reported phishing emails (`.eml` and `.msg`) and stays offline unless OSINT enrichment is enabled. It extracts and defangs indicators, unwraps URLs rewritten by Microsoft Safe Links and Proofpoint URL Defense, and explains its risk score rule by rule with the supporting evidence. It flags incomplete analysis and exports a self-contained HTML report plus Cortex XSOAR and Microsoft Sentinel playbook drafts.

**[Casebound](https://github.com/NotACop38/Casebound)** merges output from Hayabusa, Chainsaw, Velociraptor, Plaso, and other DFIR tools into one ATT&CK-tagged timeline and case report. An LLM can propose the narrative's claims, but a deterministic verifier checks each one against its cited events. Accepted claims appear as sentences built from those events, and an audit lists the rejected ones.

### Reverse engineering

**[Sextant](https://github.com/NotACop38/Sextant)** is a Rust CLI that infers the structure of unknown binary file formats and network protocols from samples. It parses the samples with candidate layouts to find the best fit, reports per-field confidence, and can export the chosen layout as a Kaitai Struct spec, Wireshark Lua dissector, ImHex pattern, or 010 Editor template.

## Tools & languages

- **Detection:** Splunk Enterprise Security (SPL), Microsoft Sentinel (KQL), Sigma.
- **Response:** Microsoft Defender, Cortex XSOAR.
- **Languages:** Python, Rust, PowerShell, C, x86 assembly.

## Credentials

- [**GASAE** · GIAC AI Security Automation Engineer](https://www.credly.com/badges/6d6e1209-86d2-4f20-9baa-c582cda7ca97)
- [**GCIH** · GIAC Certified Incident Handler](https://www.credly.com/badges/ab370d73-0529-4eb6-b8c9-c5e956928e2b)
- [**GSEC** · GIAC Security Essentials Certification](https://www.credly.com/badges/6ca3d309-d4db-4c88-9f33-c03faf5802ad)
- [**GFACT** · GIAC Foundational Cybersecurity Technologies](https://www.credly.com/badges/0c45243e-0307-43f4-8be4-bc48d9997773)

Member of the [GIAC Advisory Board](https://www.credly.com/badges/7c37c225-46ab-4ea6-b5db-d299f7020d91).
