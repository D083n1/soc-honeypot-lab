███████╗ ██████╗  ██████╗    ██╗      █████╗ ██████╗
██╔════╝██╔═══██╗██╔════╝    ██║     ██╔══██╗██╔══██╗
███████╗██║   ██║██║         ██║     ███████║██████╔╝
╚════██║██║   ██║██║         ██║     ██╔══██║██╔══██╗
███████║╚██████╔╝╚██████╗    ███████╗██║  ██║██████╔╝
╚══════╝ ╚═════╝  ╚═════╝    ╚══════╝╚═╝  ╚═╝╚═════╝

 Cowrie honeypot  ->  Wazuh SIEM  |  real attacks, real logs
 ---

![Status](https://img.shields.io/badge/status-paused-yellow)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?logo=oracle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Cowrie](https://img.shields.io/badge/Cowrie-honeypot-6B4E9B)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-005571)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)

**Author:** Domenico Pisicoli · **Last updated:** 2026-12-14

A self-built home lab that catches **real attacks from the internet** with a Cowrie honeypot on Oracle Cloud, and sends the logs to a **Wazuh SIEM** running on my own machine through an encrypted Tailscale tunnel. No simulated or synthetic data.

> **Status:** collection paused. The infrastructure is intact and analysis resumes in batches.

---

##  Goals

1. Build hands-on SOC experience end-to-end: deployment, log collection, custom detection rules and analysis.
2. Learn to turn real attack logs into clear, simple findings.

---

##  Architecture

The exposed honeypot and the SIEM are kept separate. The SIEM is never on the public internet: logs reach it only through an encrypted tunnel.

```mermaid
flowchart TD
    A[" Internet<br/>real attack traffic"] --> B

    subgraph OCI[" Oracle Cloud VPS (exposed)"]
        B["Cowrie honeypot<br/>(Docker)"] --> C["Wazuh agent"]
    end

    C -- " Tailscale encrypted tunnel" --> D

    subgraph LAB[" Local Ubuntu VM (private)"]
        D["Wazuh manager<br/>rules and alerts"] --> E["Wazuh indexer<br/>stores the logs"]
        E --> F["Wazuh dashboard<br/>investigation"]
    end
```

| Part | Where it runs | What it does |
|---|---|---|
| Cowrie | Oracle Cloud VPS, Docker | Fake SSH/Telnet server that records every attack |
| Wazuh agent | Oracle Cloud VPS | Collects the Cowrie logs and sends them on |
| Tailscale | Between VPS and VM | Encrypted tunnel, keeps the SIEM off the internet |
| Wazuh manager, indexer, dashboard | Ubuntu VM on UTM (macOS) | Detection rules, storage and investigation |

---

## 📁 Incident Reports

| Report | Period | Highlights |
|---|---|---|
| [Lab Findings](./incident-reports/lab-findings.md) | June – August 2026 | Credential-checking bots, a RedTail malware dropper confirmed with SANS ISC data, an automated backdoor chain, one SSH key shared by 4 IPs, and a false positive from my own testing |

---

##  Hands-On Experience

- Deployed and administered a Wazuh SIEM stack (manager, indexer, dashboard) with Docker Compose, including agent enrollment and troubleshooting log ingestion
- Wrote custom XML detection rules for Cowrie's JSON logs
- Filtered and reviewed the honeypot logs to find attack patterns
- Caught a false positive in my own data instead of reporting it as a real attack, and hid personal IPs before publishing
- Set up the infrastructure: Oracle Cloud free tier, Docker, UTM virtualization, Tailscale networking

---

##  Responsible Use

The honeypot runs in an isolated Docker container on infrastructure I own (Oracle Cloud Always Free tier). It only receives connections that other people start. The lab never scans or contacts any outside system. My own testing IP is hidden in the published reports.

---

Feedback and suggestions are welcome via GitHub Issues.
