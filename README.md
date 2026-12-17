```
-------------------------------------------------------
███████╗ ██████╗  ██████╗    ██╗      █████╗ ██████╗
██╔════╝██╔═══██╗██╔════╝    ██║     ██╔══██╗██╔══██╗
███████╗██║   ██║██║         ██║     ███████║██████╔╝
╚════██║██║   ██║██║         ██║     ██╔══██║██╔══██╗
███████║╚██████╔╝╚██████╗    ███████╗██║  ██║██████╔╝
╚══════╝ ╚═════╝  ╚═════╝    ╚══════╝╚═╝  ╚═╝╚═════╝
-------------------------------------------------------
             Cowrie honeypot -> Wazuh SIEM
```

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?logo=oracle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Cowrie](https://img.shields.io/badge/Cowrie-honeypot-6B4E9B)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-005571)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)

**Author:** Domenico Pisicoli · **Last updated:** 2026-12-17

A self-built home lab that catches **real attacks from the internet** with a Cowrie honeypot on Oracle Cloud, and sends the logs to a **Wazuh SIEM** running on a local Ubuntu VM through an encrypted Tailscale tunnel. No simulated or synthetic data.

---

## Objectives

1. Build hands-on SOC experience end-to-end: deployment, log collection, custom detection rules and analysis.
2. Learn to turn real attack logs into clear, simple findings.

---

## Architecture

The exposed honeypot and the SIEM are kept separate. The SIEM is never on the public internet: logs reach it only through an encrypted tunnel.

```mermaid
flowchart TD
    A["Internet<br/>real attack traffic"] --> B

    subgraph OCI["Oracle Cloud VPS (exposed)"]
        B["Cowrie honeypot<br/>(Docker)"] --> C["Wazuh agent"]
    end

    B -- "HTTPS log sharing" --> G["SANS ISC DShield<br/>community threat feed"]

    C -- "Tailscale encrypted tunnel" --> D

    subgraph LAB["Local Ubuntu VM (private)"]
        D["Wazuh manager<br/>rules and alerts"] --> E["Wazuh indexer<br/>stores the logs"]
        E --> F["Wazuh dashboard<br/>investigation"]
    end

    classDef navy fill:#0B1F3A,stroke:#4FA3D1,stroke-width:2px,color:#FFFFFF
    classDef threat fill:#3A0B0B,stroke:#E05252,stroke-width:2px,color:#FFFFFF
    class B,C,D,E,F,G navy
    class A threat
    style OCI fill:#13294B,stroke:#4FA3D1,color:#FFFFFF
    style LAB fill:#13294B,stroke:#4FA3D1,color:#FFFFFF
```

| Part | Where it runs | What it does |
|---|---|---|
| Cowrie | Oracle Cloud VPS, Docker | Fake SSH/Telnet server that records every attack |
| Wazuh agent | Oracle Cloud VPS | Forwards the Cowrie logs to the SIEM |
| Tailscale | Between VPS and VM | Encrypted tunnel, keeps the SIEM off the internet |
| Wazuh manager, indexer, dashboard | Ubuntu VM on UTM (macOS), Docker | Detection rules, storage and investigation |
| SANS ISC DShield | SANS Internet Storm Center | Receives the Cowrie logs (attacker IPs, usernames, passwords) and adds them to its public threat feed. Active since 17 December 2026 |

---

## Incident Reports

| Report | Period | Highlights |
|---|---|---|
| [Lab Findings](./incident-reports/2026-07-lab-findings.md) | June – July 2026 | Credential-checking bots, a RedTail malware dropper confirmed with SANS ISC data, an automated backdoor chain, one SSH key shared by 4 IPs, and a false positive from my own testing |

---

## Screenshots

These screenshots show Wazuh alerts, not Cowrie sessions, so the numbers are different from the reports 
(see Scope and Limitations).


**Threat Hunting dashboard:** alert totals, alert levels over time and the top MITRE ATT&CK techniques.

<img width="3024" height="1652" alt="threat-hunting-dashboard" src="https://github.com/user-attachments/assets/a96d5a20-6a3f-4b3c-b724-c1997d9a168d" />
<br/><br/><br/>

**Events view:** Cowrie events as they arrive, classified by my custom rules.

<img width="3024" height="1652" alt="threat-hunting-events" src="https://github.com/user-attachments/assets/659aa250-bcca-4cec-ac0d-3e5a6f1e183f" />
<br/><br/><br/>

**MITRE ATT&CK view:** the same alerts grouped by tactic and technique.

<img width="3024" height="1652" alt="mitre-attack" src="https://github.com/user-attachments/assets/8dfba45f-171e-4162-8f60-e878967f9472" />
<br/><br/><br/>

---

## Hands-On Experience

- Deployed and administered a Wazuh SIEM stack (manager, indexer, dashboard) with Docker Compose, including agent enrollment and troubleshooting log ingestion
- Wrote custom XML detection rules for Cowrie's JSON logs
- Filtered and reviewed the honeypot logs to find attack patterns
- Built correlation rules that link events from the same attacker and tested every rule with Wazuh Ruleset Test
- Caught false positive 
- Hardened the lab
- Set up the infrastructure
- Connected Cowrie to SANS ISC DShield to share attack data with the security community

---

## Scope and Limitations

- Cowrie only emulates an SSH/Telnet server: it records commands and uploaded files, but the malware never runs.
- The honeypot accepts almost any password, so the login numbers show bot activity, not how easy it is to break into a real server.
- The SIEM runs on a local VM that is not always on, so there are gaps in the data.

---

## Responsible Use

The honeypot runs in an isolated container on infrastructure I own. It only receives connections that other people start. The lab never scans or attacks any outside system. It only sends the Cowrie logs to my own SIEM and SANS ISC DShield.

---

Feedback and suggestions are welcome via GitHub Issues :)
