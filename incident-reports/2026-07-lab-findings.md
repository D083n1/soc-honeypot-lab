← [Back to project overview](../README.md)

```
-----------------------------------------------------------
███████╗██╗███╗   ██╗██████╗ ██╗███╗   ██╗ ██████╗ ███████╗
██╔════╝██║████╗  ██║██╔══██╗██║████╗  ██║██╔════╝ ██╔════╝
█████╗  ██║██╔██╗ ██║██║  ██║██║██╔██╗ ██║██║  ███╗███████╗
██╔══╝  ██║██║╚██╗██║██║  ██║██║██║╚██╗██║██║   ██║╚════██║
██║     ██║██║ ╚████║██████╔╝██║██║ ╚████║╚██████╔╝███████║
╚═╝     ╚═╝╚═╝  ╚═══╝╚═════╝ ╚═╝╚═╝  ╚═══╝ ╚═════╝ ╚══════╝
-----------------------------------------------------------
          Lab findings  ·  25 June – 21 July 2026
```

![Incidents](https://img.shields.io/badge/incidents-5-0B1F3A)
![Source](https://img.shields.io/badge/source-Cowrie_%2B_Wazuh-0B1F3A)
![Framework](https://img.shields.io/badge/framework-MITRE_ATT%26CK-0B1F3A)

---

## Summary

| # | Incident | Severity | MITRE ATT&CK |
|---|---|---|---|
| 1 | [Bots that only check passwords](#1-bots-that-only-check-passwords) | ![Low](https://img.shields.io/badge/-Low-2E86C1) | T1110.001 |
| 2 | [RedTail malware dropper](#2-redtail-malware-dropper) | ![High](https://img.shields.io/badge/-High-C0392B) | T1098.004 |
| 3 | [A backdoor chain in 25 seconds](#3-a-backdoor-chain-in-25-seconds) | ![High](https://img.shields.io/badge/-High-C0392B) | T1003.008, T1098.004 |
| 4 | [Same SSH key from 4 different IPs](#4-same-ssh-key-from-4-different-ips) | ![Medium](https://img.shields.io/badge/-Medium-D68910) | T1098.004 |
| 5 | [A false positive: my own traffic](#5-a-false-positive-my-own-traffic) | ![Info](https://img.shields.io/badge/-Info-7F8C8D) | — |

**Severity levels**
- **High:** the attacker tries to install malware or a backdoor
- **Medium:** the attacker only tries to add an SSH key
- **Low:** password checking only
- **Info:** not an attack

---

## The numbers

| Metric | Value |
|---|---|
| Period | 25 June – 21 July 2026 |
| Successful logins | 52,146 |
| Fastest burst | 143 connections in one second, from one IP (`187.191.2.213`, 9 July) |
| Common credentials | `admin/admin`, `support/support`, weak `root` passwords |
| Typical first command | `echo -e "\x6F\x6B"` (prints `ok`), `echo OK`, `uname` |

> The honeypot accepts almost any password. This is why the numbers are so high.
> They show how many bots try to log in, not how hard it is to break into a real server.

---

## 1. Bots that only check passwords

![Low](https://img.shields.io/badge/severity-Low-2E86C1)
[![T1110.001](https://img.shields.io/badge/MITRE-T1110.001-0B1F3A)](https://attack.mitre.org/techniques/T1110/001/)

**What happened:** One IP (`185.144.27.63`) logged in 5,290 times in about 40 minutes (25–26 June). After almost every login it ran one command, `echo -e "\x6F\x6B"`, which prints `ok`. Then it left: a session lasted 0.4 seconds on average. Later another IP (`45.85.180.221`) did the same thing 26,801 times in about 13 hours (11–12 July), with sessions of about 1 second.

**How I noticed:** Many logins, always the same small command, very short sessions.

**What it means:** These bots do nothing else after the login. They only test which passwords work and save the good ones, probably to sell them or use them later.

---

## 2. RedTail malware dropper

![High](https://img.shields.io/badge/severity-High-C0392B)
[![T1098.004](https://img.shields.io/badge/MITRE-T1098.004-0B1F3A)](https://attack.mitre.org/techniques/T1098/004/)

**What happened:** The IP `130.12.180.51` uploaded 6 files: two scripts and four versions of a program called `redtail`, one for each CPU type (32-bit and 64-bit ARM and x86). It ran the scripts, deleted them, replaced the `authorized_keys` file with its own SSH key, and locked the file with `chattr +ai`.

**How I noticed:** File upload events in the logs, with the same file hashes every time. The same IP did this four times: on 25 June, 29 June, 3 July and 14 July.

**What it means:**
- It sends all CPU versions because it is a bot that attacks many machines without checking them first.
- Deleting the scripts makes the attack harder to investigate.
- `chattr +ai` locks the file, so even root cannot delete the key until the lock is removed.

**Confirmation:**
- SANS Internet Storm Center (checked 2026-12-14) links `130.12.180.51` to a DShield diary about RedTail (January 2026). Its threat feed lists the IP from 2026-01-07 to 2026-10-26.
- On VirusTotal all 6 files are flagged as malicious (26 to 39 vendors each). The four binaries are labelled as **coin miners** (XMRig), which matches RedTail, a malware that uses the victim's CPU to mine cryptocurrency.
- VirusTotal's Code Insights also explain the two scripts: `setup.sh` picks the right binary for the CPU and runs it, and `clean.sh` removes other miners and cleans cron jobs, so RedTail can keep the machine for itself.

---

## 3. A backdoor chain in 25 seconds

![High](https://img.shields.io/badge/severity-High-C0392B)
[![T1003.008](https://img.shields.io/badge/MITRE-T1003.008-0B1F3A)](https://attack.mitre.org/techniques/T1003/008/)
[![T1098.004](https://img.shields.io/badge/MITRE-T1098.004-0B1F3A)](https://attack.mitre.org/techniques/T1098/004/)

**What happened:** The IP `156.239.42.225` opened 9 sessions in 25 seconds and followed these steps:

```mermaid
flowchart LR
    S1["1. Read<br/>/etc/shadow"] --> S2["2. Test file<br/>in /tmp"]
    S2 --> S3["3. Check tools<br/>perl, nc, python3"]
    S3 --> S4["4. Reverse<br/>shell script"]
    S4 --> S5["5. Add<br/>SSH key"]

    classDef navy fill:#0B1F3A,stroke:#4FA3D1,stroke-width:2px,color:#FFFFFF
    class S1,S2,S3,S4,S5 navy
```

**How I noticed:** Same IP, one step per session, all inside 25 seconds.

**What it means:** The timing is consistent with an automated script, not a person typing. The script follows a checklist: steal password hashes, test the server, check which tools are available, install a way back in.

**Note:** In every session the attacker's SSH client first offered a public key, then logged in with `support/support`. This key is not the one it added to `authorized_keys`, so it was probably just the default key on the attacker's machine. The last session only offered this key and closed without logging in.

---

## 4. Same SSH key from 4 different IPs

![Medium](https://img.shields.io/badge/severity-Medium-D68910)
[![T1098.004](https://img.shields.io/badge/MITRE-T1098.004-0B1F3A)](https://attack.mitre.org/techniques/T1098/004/)

**What happened:** 4 different IPs logged in with `support/support` and added the same SSH key, with the label `sysguard`, to `authorized_keys`. Some of them also ran `grep -c "sysguard"` to check that the key was really there.

**How I noticed:** I searched the commands for `authorized_keys` and found the same key coming from four different IPs.

**What it means:** An attacker can change IP easily, but the key stays the same. Only the owner of the matching private key can use it to log in. So the same key probably means the same attacker using different machines, or a shared tool or infrastructure.

---

## 5. A false positive: my own traffic

![Info](https://img.shields.io/badge/severity-Info-7F8C8D)

**What happened:** One IP looked like an attacker at first.

**How I noticed:** It used a real OpenSSH client, an Italian language setting and a normal terminal, and it typed at human speed. Bots don't do this.

**What it means:** It was me, testing the honeypot. I removed it from the statistics and hid the IP.

---

## Indicators and OSINT check

**Checked on:** 14 December 2026, by hand, on AbuseIPDB, VirusTotal, SANS ISC and Google. This is months after the attacks, and reputation scores change over time, so the results show what is known on that date.

For every result I also wrote down how fresh the data is:
- **AbuseIPDB, last report:** when someone last reported the IP.
- **VirusTotal, last analysis:** when VirusTotal last scanned the IP or file. Dates with `~` are approximate, because VirusTotal only shows "2 months ago" or "4 months ago".

### IP addresses

| IP | Incident | AbuseIPDB score | AbuseIPDB last report | VirusTotal | VirusTotal last analysis | Provider and country |
|---|---|---|---|---|---|---|
| `185.144.27.63` | 1 | 93%, 701 reports | 2026-12-14 | 8/92 | 2026-12-13 | Eurofiber, France |
| `45.85.180.221` | 1 | 28%, 14 reports | 2026-12-11 | 0/92 | 2026-12-03 | ONERED, Dominican Republic |
| `130.12.180.51` | 2 | 100%, 9,769 reports | 2026-12-14 | 13/92 | 2026-12-02 | Netiface, Netherlands |
| `156.239.42.225` | 3 | 66%, 339 reports | 2026-12-11 | 8/92 | 2026-12-07 | Fastmos, USA \* |
| `3.26.222.39` | 4 | 0%, no reports | — | 0/92 | ~2026-10 | Amazon AWS, Australia |
| `203.255.78.89` | 4 | 0%, 48 reports \*\* | 2026-07-23 | 0/92 | 2026-12-11 | Chungbuk National University, South Korea |
| `178.105.177.190` | 4 | 17%, 106 reports | 2026-12-12 | 2/92 | 2026-12-03 | Hetzner, Germany |
| `83.217.9.235` | 4 | 14%, 9 reports | 2026-11-26 | 2/92 | ~2026-11 | Global Connectivity Solutions, Turkey |

\* AbuseIPDB places this IP in the USA, VirusTotal in the Seychelles. Location data for an IP is not always reliable.

\*\* This IP was reported 48 times in July 2026, the same month it attacked my honeypot. The score is now 0% because AbuseIPDB lowers the score when there are no new reports.

### Files (RedTail, incident 2)

| File | SHA-256 | VirusTotal | VirusTotal last analysis | Main label |
|---|---|---|---|---|
| `clean.sh` | `197c74408e15bd1168105f564f96aace4fd4819961b724630bf5a6be4878daf8` | 29/61 | 2026-12-03 | Trojan (shell script) |
| `setup.sh` | `783adb7ad6b16fe9818f3e6d48b937c3ca1994ef24e50865282eeedeab7e0d59` | 26/59 | ~2026-08 | Trojan downloader |
| `redtail.arm7` | `3625d068896953595e75df328676a08bc071977ac1ff95d44b745bbcb7018c6f` | 35/62 | ~2026-08 | Coin miner |
| `redtail.arm8` | `dbb7ebb960dc0d5a480f97ddde3a227a2d83fcaca7d37ae672e6a0a6785631e9` | 36/64 | ~2026-11 | Coin miner |
| `redtail.i686` | `048e374baac36d8cf68dd32e48313ef8eb517d647548b1bf5f26d2d0e2e3cdc7` | 38/64 | ~2026-11 | Coin miner |
| `redtail.x86_64` | `59c29436755b0778e968d49feeae20ed65f5fa5e35f9f7965b8ed93420db91e5` | 39/63 | 2026-12-13 | Coin miner |

### Other indicators

| Type | Value | Incident | Result |
|---|---|---|---|
| SSH key (`sysguard`) | `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPazfwbdgy0GyIIj0tq6nFTg60Eh/KnVdpA++0m/9vvm` | 4 | No public results on Google (2026-12-14) |
| Reverse shell target | `156.239.42[.]225:14001` | 3 | The attacker's own IP (see above) |

### What the OSINT check shows

- The RedTail IP and files are well known: high scores everywhere.
- All four `sysguard` IPs have a low or zero score today, and they come from very different places (a cloud provider, a university, hosting companies). Without the shared SSH key, nothing would link them. The key is the real clue, not the IPs.
- `45.85.180.221` made 26,801 logins on my honeypot, but VirusTotal shows 0/92. A clean reputation does not mean an IP is safe.

---

## What I learned

- Almost all the traffic is automated bots, not people.
- An IP address is a weak clue because it changes easily. File hashes, SSH keys and behaviour are better clues.
- Reputation sites help, but they are not complete. Some IPs that attacked me have no reports at all.
- Each event has two timestamps: the time Cowrie saw it, and the time Wazuh received it. When the monitoring VM is off, logs arrive late, so I use the Cowrie time to know when an attack really happened.
- Cowrie shows what the attacker tries to do, not what would happen on a real server.

---

## Limits

- The honeypot accepts almost any password, so the login numbers are high.
- I did not analyse the malware files themselves, only their hashes.
- The SIEM runs on a local VM that is not always on, so there are gaps in the data.
- All numbers come from the Cowrie JSON logs (every daily file), not from the SIEM, because the SIEM has gaps when the VM is off.

---

← [Back to project overview](../README.md)
