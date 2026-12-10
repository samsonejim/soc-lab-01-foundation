# SOC Lab 1: Hybrid Lab Foundation

A hybrid **home lab** that every later lab in my 12-lab SOC series builds on: a small Active Directory domain on my laptop, monitored by a **Wazuh SIEM in Oracle Cloud's free tier**, connected over a private **Tailscale** network with no SIEM ports exposed to the internet.

> Built Nov–Dec 2026 on a 12 GB RAM laptop (HDD). All activity is simulated test activity in my own lab.

![Lab 1 architecture](diagram.png)

## Objective
- Build a reusable lab with realistic Windows telemetry (Security log, Sysmon, PowerShell).
- Ship that telemetry to a cloud SIEM securely, without opening inbound ports.
- Prove the pipeline end to end: generate activity, find it in the SIEM, triage an alert, and write a custom detection.

## Architecture
| Host | Role | Where | Address |
|---|---|---|---|
| **DC01** | Windows Server 2022 **Core**: AD DS + DNS for `soclab.local` | VirtualBox (laptop) | 10.10.10.10 |
| **WS01** | Windows 11 Enterprise, domain-joined, Sysmon | VirtualBox (laptop) | 10.10.10.20 |
| **KALI** | Attacker (attack days only) | VirtualBox (laptop) | 10.10.10.99 |
| **soc-core** | Wazuh 4.14 all-in-one (manager, indexer, dashboard), Ubuntu 24.04 ARM, 2 OCPU / 12 GB | Oracle Cloud Always Free (Frankfurt) | Tailscale only |

- Lab network: VirtualBox NAT Network `SOCLAB` 10.10.10.0/24, DHCP off.
- Wazuh agents on DC01 and WS01 report to soc-core over **Tailscale (WireGuard)**.
- soc-core has **no public inbound ports**: the Oracle SSH rule was removed and all admin access (SSH, dashboard) goes over Tailscale.

## Tools
VirtualBox · Windows Server 2022 (Core) · Windows 11 Enterprise · Active Directory · Group Policy · Sysmon 15.22 (SwiftOnSecurity config) · Wazuh 4.14 · Oracle Cloud Infrastructure · Tailscale · Kali Linux · nmap · PowerShell Remoting

## Logging configured
- **GPO `SOC-Audit-Policy`** (linked to the domain): process creation with **command line in 4688**, **PowerShell script block logging**, force audit subcategory settings.
- **Advanced audit policy** (auditpol) on DC01 + WS01: Logon/Logoff, Account Logon (incl. Kerberos), Account Management, Process Creation (success + failure).
- **Sysmon** on WS01, collected by the Wazuh agent (`Microsoft-Windows-Sysmon/Operational`).

## Activity simulated (ATT&CK)
| Activity | Technique | Source of evidence |
|---|---|---|
| `whoami /all` on WS01 | **T1033** System Owner/User Discovery | Sysmon EID 1 + Security 4688 (with command line) |
| 5 wrong-password logons for `jdoe` on WS01 | **T1110** Brute Force (low volume) | WS01 4625 + DC01 4771 (Kerberos pre-auth failed) |
| `nmap -sV` from Kali against DC01 and WS01 | **T1046** Network Service Discovery | nmap output only (see findings) |

## Detections built
- **Custom Wazuh rule 100100** ([detections/100100-whoami-T1033.xml](detections/100100-whoami-T1033.xml)): alerts at level 6 when `whoami.exe` runs (Sysmon EID 1), mapped to **MITRE T1033**. Tested and firing.
- Details and queries: [docs/detections.md](docs/detections.md)

## Investigation findings
1. **Ticket SOC-LAB-001: false positive.** A level-9 alert (rules 92205 / 92066) traced to `wazuh-agent.exe` running its own SCA checks. Closed as a false positive with the evidence in [docs/report.md](docs/report.md).
2. **Failed logons correlated across two log sources.** WS01 logged 4625 and DC01 logged 4771 for the same attempts. Five attempts stayed below Wazuh's brute-force threshold, so no correlation alert fired, which is useful to know about tuning.
3. **Port scan was invisible to endpoint logs.** The nmap scan fully fingerprinted DC01 as a domain controller (53, 88, 389, 445, 636, 3268, 5985…; [docs/nmap-scan.txt](docs/nmap-scan.txt)) but produced **no Wazuh events**. Security and Sysmon logs don't see scans; a network sensor is needed (planned for Lab 5).

## Limitations (honest notes)
- The VirtualBox NAT Network can reach my home LAN (Kali could ping the home router). Acceptable for this lab (no live malware); an egress block will be added before any malware lab.
- Single small domain with test users; not production traffic.
- Laptop resources are tight (12 GB RAM, HDD), so Kali only runs on attack days.

## What I learned
- Wazuh only indexes events that match a rule with level > 0, so plain Sysmon EID 1 is invisible until a rule raises it.
- Tailscale on Server Core needs `--unattended` and a delayed-auto service start to survive reboots; MagicDNS can hijack short hostnames and break WinRM (`--accept-dns=false` fixed it).
- Removing public SSH and running everything over Tailscale is simpler *and* safer than chasing a changing home IP.
- Endpoint telemetry and network telemetry answer different questions.

## Next steps
- **Lab 2:** phishing triage (5 real `.eml` samples, L1 tickets).
- **Lab 5:** network sensor (Zeek) to catch what endpoint logs missed here, plus the home-LAN egress block.

## Screenshots
| | |
|---|---|
| Sysmon EID 1 (`whoami /all`) | ![](screenshots/04-sysmon-eid1.png) |
| Custom rule 100100 (T1033) | ![](screenshots/05-wazuh-rule-100100.png) |
| Failed logons 4625 + 4771 | ![](screenshots/06-failed-logons.png) |

## Repo layout
```
├── README.md
├── diagram.png
├── docs/          setup.md (build log) · detections.md · report.md · nmap-scan.txt
├── detections/    100100-whoami-T1033.xml
└── screenshots/
```
