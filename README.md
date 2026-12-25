# Rogério Filho

Cybersecurity student at ISCTE (BSc in Digital Technologies and Information Security), Lisboa.
Focused on defensive security, threat detection and Security Operations Center (SOC) workflows.
Currently building open-source security tools from scratch to develop a deep understanding of how enterprise-grade systems work internally,  going beyond tool usage into system design and implementation.


## Current Projects

**[SIEM Dashboard](https://github.com/Roger-try/siem-dashboard)** — Open-source Security Information and Event Management platform
Built from scratch in Python/FastAPI. Includes a multi-source log ingestion pipeline, event normalization schema, YAML-configurable correlation rule engine with brute force and port scan detection, dynamic risk scoring (0–100), automated alerting system and REST API for security event querying and analysis.

[SIEM Use Cases Based on MITRE ATT&CK](https://github.com/Roger-try/siem-use-cases-mitre-attack) — Detection engineering project for a mid-sized company without a SOC. Mapped three insider and account-compromise incidents to 15 MITRE ATT&CK techniques and turned them into 15 Wazuh use cases with objective prioritization (ITIL impact × urgency, NIST SP 800-61 criteria), a NIST-based incident response playbook and a phased 4-month rollout. Includes a deployable 
implementation of one use case: Sysmon deployed by GPO and custom Wazuh detection rules for archive creation (T1560).

[Secure Cloud Storage](https://github.com/Roger-try/secure-cloud-storage) — End-to-end encrypted file storage platform. Client-side AES-256-GCM encryption with RSA-4096 key wrapping and PBKDF2 key derivation, a separate keyserver for wrapped file keys, and encrypted files split across three MinIO nodes. FastAPI backend with JWT authentication, email MFA and recovery-key-based password reset, PostgreSQL and Docker Compose.

**Enterprise Network Design** — Multi-site corporate network simulation (Cisco Packet Tracer)
Designed and implemented network infrastructure for 400+ devices across 5 locations with VLAN segmentation, centralized DHCP, inter-VLAN routing and wireless access. Protocol analysis across OSI layers (ARP, DHCP, DNS, HTTP).

---

## Technical Skills

**Defensive Security**
`SIEM` `Log Analysis` `Threat Detection` `Incident Response` `Blue Team` `SOC Operations` `IDS/IPS` `IOC Analysis`

**Development**
`Python` `FastAPI` `SQLAlchemy` `REST APIs` `Docker` `Git/GitHub` `JavaScript` `C` `PostgreSQL` `SQLite`

**Networking & Systems**
`TCP/IP` `VLAN` `DNS` `DHCP` `Linux` `Windows` `Wireshark` `Cisco Packet Tracer`

---

## Academic Background

**BSc in Digital Technologies and Information Security**
ISCTE — Instituto Universitário de Lisboa | 2024 – Present

Relevant coursework: Network Security, Computer Networks, Programming, Information Systems Security

---

## Certifications

Claude 101 — Anthropic (2026)
AI Fluency: Framework & Foundations — Anthropic (2026)
Planned: BTL1 (Blue Team Labs Level 1) 

---

## Contact

- LinkedIn: [RogerioeaFilho](https://linkedin.com/in/RogerioeaFilho)
- Email: reaffilho@gmail.com
- Location: Lisboa, Portugal
