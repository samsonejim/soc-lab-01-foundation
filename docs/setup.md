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
