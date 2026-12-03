# Lab 1 setup notes (rough)

## Session 1 — Tue 10 Nov 2026: Domain controller
- VirtualBox NAT Network SOCLAB 10.10.10.0/24, DHCP off
- DC01: Server 2022 Standard Eval (Core), 2 vCPU, 2 GB, 40 GB fixed disk
- sconfig: name DC01, static 10.10.10.10/24, GW 10.10.10.1, DNS 127.0.0.1, updates manual, TZ UTC+1
- AD DS + DNS: forest soclab.local (NetBIOS SOCLAB), DNS forwarders 1.1.1.1 / 8.8.8.8
- OU LabUsers: jdoe, asmith, svc_sql (svc_sql reserved for Kerberoasting in Lab 4)
- Lab-only test password; admin + DSRM passwords kept private

## Issues hit
- Re-booted from the ISO after install → Windows Boot Manager showed setup again. Fix: eject ISO, reset VM.
- Typo `netlogin` in Get-Service → corrected to `netlogon`.

## Time
- ~2 h total (install ~25 min on HDD)


## Session 2 — Thu 12 Nov + Sat 14 Nov 2026
- WS01: Win 11 Ent eval, 64 GB disk (50 GB rejected: installer needs ≥52 GB), 4 GB for install → 3 GB after
- Static 10.10.10.20, DNS 10.10.10.10, joined soclab.local
- RSAT failed on WS01 (download stalled) → GPO built on DC01 with PowerShell (GPMC module)
- SOC-Audit-Policy: command line in 4688, script block logging, force subcategory; linked to domain
- Advanced audit subcategories set locally with auditpol on DC01 + WS01 (Logon/Logoff, Account Logon, Account Management, Process Creation)
- Sysmon 15.22 + SwiftOnSecurity config on WS01
- Verified: whoami /all → Sysmon EID 1 and Security 4688, both with full command line
- Host fix: closed Chrome (9.2 GB → 7.4 GB in use); disabled SysMain + WSearch on WS01


## Session 3 — Tue 17 Nov 2026: Wazuh in the cloud + Tailscale + agents

### Cloud SIEM
- soc-core: Oracle Cloud Always Free, VM.Standard.A1.Flex 2 OCPU / 12 GB, Ubuntu 24.04 (aarch64), Frankfurt AD-3, 100 GB boot
- apt update/upgrade + reboot (kernel 7.0.0-1016); stayed on 24.04 (Wazuh-supported)
- Oracle security list: only SSH 22 from home IP/32; dashboard (443) not exposed to the internet
- Wazuh 4.14 all-in-one (manager, indexer, dashboard); all three services active

### Private network (Tailscale)
- soc-core 100.84.240.81 · DC01 100.89.99.44 · WS01 100.89.83.121
- DC01 install on Server Core: MSI via PowerShell (msiexec /quiet)
- Key expiry disabled on all three lab machines
- Dashboard reached from WS01 at https://100.84.240.81 (self-signed cert)

### Agents
- Wazuh agent v4.14.10: 001 WS01, 002 DC01, group default, manager = Tailscale IP
- Sysmon Operational channel added to WS01 agent (localfile block in ossec.conf)
- Verified in Wazuh: Security 4688 (rule 67027) for whoami /all; Sysmon alerts 92031, 92205 (level 9), 92066; DC01 logon/logoff 60106/60137

### Lab quality-of-life
- Guest Additions on WS01 (GUI) and DC01 (silent + VBoxCertUtil); shared clipboard on WS01 only
- DC01 managed from WS01 via PowerShell Remoting: Enter-PSSession DC01.soclab.local

### Issues and fixes
- Manager IP typo (10.84… instead of 100.84…) → corrected in ossec.conf
- NET START ran before msiexec finished → used Start-Process … -Wait on DC01
- Tailscale MagicDNS hijacked the short name DC01 (→ 100.x), breaking WinRM → tailscale set --accept-dns=false (DC01 + WS01)
- Tailscale on DC01 stuck at "NoState" after reboot (no desktop session on Core) → tailscale up --unattended (DC01 + WS01)
- VBoxTray (clipboard) won't stay running on Server Core → use remoting instead
- First Sysmon config edit missed: a comment after </ossec_config> broke my regex → replaced the single closing tag instead
- Wazuh only indexes events matching a rule with level > 0; plain Sysmon EID 1 is level 0

### Snapshots
- session3-done (after agents), session3-final (after Guest Additions, unattended Tailscale, Sysmon collection)

### Time
- ~4.5 h (planned 2.5 h); Session 4 agent deployment done early


## Session 4a — Tue 1 Dec 2026: Triage + first detections
- DC01 Tailscale service didn't start at boot → sc.exe config start= delayed-auto + restart-on-failure
- SSH to soc-core blocked by a home IP change → updated Oracle /32 rule (permanent fix planned: SSH over Tailscale, remove public port 22)
- Ticket SOC-LAB-001: rule 92205 (level 9) + 92066 → false positive; parent wazuh-agent.exe running SCA checks (see docs/report.md)
- Custom rule 100100: whoami.exe (Sysmon EID 1) → level 6, MITRE T1033; tested OK (detections/100100-whoami-T1033.xml)
- Failed logons: 5 × wrong password for jdoe on WS01 → WS01 4625 (rule 60122) + DC01 4771 (rule 60104); no brute-force correlation (below threshold)

## Hardening — Wed 2 Dec 2026
- Laptop joined to Tailscale (key expiry left ON: personal device)
- SSH to soc-core now only over Tailscale: `ssh -i ~/.ssh/soc-core ubuntu@100.84.240.81`
- Oracle security list: public SSH (TCP 22 from home /32) rule **removed**; only ICMP rules remain
- Result: soc-core has **no inbound internet ports open**; Wazuh agents, dashboard and admin access all run over Tailscale
- Tested: SSH via 100.84.240.81 works; SSH via public IP times out
- Recovery: re-add the port 22 rule (current home IP /32) from the Oracle console if Tailscale on soc-core fails


## Session 4b — Thu 3 Dec 2026: Attacker + recon
- Kali (prebuilt VirtualBox image) on SOCLAB, static 10.10.10.99, DNS 10.10.10.10; default password changed; timezone set to Europe/Prague
- nmap -sV -Pn 10.10.10.10 10.10.10.20 (18 s):
  - DC01: 53, 88, 135, 139, 389, 445, 464, 593, 636, 3268, 3269, 5985 (domain controller fingerprint; LDAP revealed soclab.local)
  - WS01: only 135 open, all else filtered (Windows Firewall)
- Wazuh: **no events** for 10.10.10.99 during the scan → endpoint logs (Security + Sysmon/SwiftOnSecurity) don't detect port scans; network sensor needed (Lab 5)
- Home LAN reachability from Kali: **reachable** (ping 192.168.0.1 OK). VirtualBox NAT Network NATs onto the host LAN.
  Known limitation, acceptable for Lab 1 (no live malware). To fix before Lab 5: block 192.168.0.0/16 egress on lab VMs.
- Snapshots: baseline-clean (DC01, WS01, Kali)
