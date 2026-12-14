# SOC & Honeypot Lab
 
**Author:** Domenico Pisicoli
 
**Project Status:** 🟡 Paused
 
**Last Updated:** 2026-12-14
 
**Stack:** Cowrie SSH/Telnet Honeypot (Oracle Cloud) → Wazuh SIEM (local, self-hosted) → Evidence-based incident analysis
 
## About This Project
 
This repository documents a self-built, ongoing home lab combining a **Cowrie SSH/Telnet honeypot** (exposed on Oracle Cloud Infrastructure) with a **Wazuh SIEM stack** (running locally, connected over a Tailscale encrypted overlay network) to capture, detect, and analyze real, unsolicited attack traffic from the internet — no simulated or synthetic data.
 
The goal is twofold:
 
1. Build hands-on SOC / detection-engineering experience end-to-end — deployment, log ingestion, custom detection rules, and analysis — not just a checklist of tools.
2. Learn to turn real attack logs into clear, simple findings.
 
## Responsible Use & Ethics
 
This honeypot runs in an isolated Docker environment on infrastructure I own and control (Oracle Cloud Always Free tier), exposed solely to capture unsolicited, real-world attack traffic for defensive research and learning. No systems outside this isolated lab are targeted, scanned, or interacted with. All source IPs analyzed in this repository belong to inbound connections initiated by external parties against the honeypot — none were contacted by the lab. One source IP identified as the analyst's own testing traffic has been redacted from published reports as a matter of OPSEC practice.
 
## 📁 Incident Reports
 
- **Lab Findings (June–August 2026):** credential-checking bots, a RedTail malware dropper confirmed with SANS ISC data, an automated backdoor chain, one SSH key shared by 4 IPs, and a false positive from my own testing → [read the report](./incident-reports/lab-findings.md)
 
## Architecture
 
Infrastructure follows a Zero-Trust isolation principle, decoupling the public-facing attack surface from the analysis engine via an encrypted tunnel.
 
**Cloud Environment (Exposed Segment)**
 
- Oracle Cloud Infrastructure (OCI) VPS
- Ubuntu Server + Docker
- Cowrie SSH/Telnet Honeypot
 
**Monitoring Environment (Local/On-Premise)**
 
- Local Hypervisor (UTM on macOS)
- Ubuntu Server VM (wazuh-docker / single-node stack: manager, indexer, dashboard)
 
```
   Internet
       │
       ▼
+-----------------------+
| Oracle Cloud VPS       |
| (Public IP: Exposed)   |
| 1. Docker              |
| 2. Cowrie Honeypot     |
| 3. Wazuh Agent (007)   |
+-----------------------+
       │
   Tailscale overlay tunnel
       │
       ▼
+-----------------------+
| Local Ubuntu VM        |
| (Private IP: NAT)      |
| 1. Wazuh Manager       |
| 2. Wazuh Indexer       |
| 3. Wazuh Dashboard     |
+-----------------------+
```
 
Agent traffic between the honeypot and the local Wazuh manager is carried over a Tailscale encrypted overlay network, keeping the SIEM itself off the public internet.
 
## Hands-On Experience
 
This is what I actually did building and analyzing this lab — described as concrete actions rather than skill labels, since I'm still early in my career and would rather be precise than oversell:
 
- Deployed and administered a Wazuh SIEM stack (manager, indexer, dashboard) via Docker Compose, including agent enrollment and troubleshooting log ingestion issues along the way
- Wrote custom XML detection rules for Cowrie's JSON logs
- Filtered and reviewed the honeypot logs to find attack patterns
- Caught and down-graded a likely false positive in my own data instead of reporting it as a real compromise, and redacted personal source IPs before publishing
- Set up the underlying infrastructure: OCI free-tier provisioning, Docker, UTM virtualization, Tailscale networking
 
Feedback and detection-engineering suggestions are welcome via GitHub Issues.
 
