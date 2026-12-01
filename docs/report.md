# Ticket SOC-LAB-001 — Rule 92205 / 92066 on WS01

| Field | Value |
|---|---|
| Date | 1 Dec 2026 (first seen 17 Nov 2026, recurring at agent start-up) |
| Host | WS01 (soclab.local) |
| Alerts | 92205 (level 9) "Powershell process created an executable file in Windows root folder"; 92066 (level 4) "SecEdit.exe binary in a suspicious location" |
| Source | Sysmon EID 11 (FileCreate), EID 1 (ProcessCreate) |
| Verdict | **False positive — benign, expected activity** |
| Severity after triage | Informational |

## Evidence
- EID 11: `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe` (SYSTEM) created
  `C:\Windows\SystemTemp\__PSScriptPolicyTest_<random>.ps1`.
  PowerShell writes and deletes this file itself at start-up to test the script-execution policy.
- EID 1 for the same 32-bit PowerShell processes (08:38–08:39): **ParentImage =
  `C:\Program Files (x86)\ossec-agent\wazuh-agent.exe`**, user NT AUTHORITY\SYSTEM.
- Command lines are Wazuh SCA checks: Guest account (SID -501) disabled check;
  `secedit /export` for LockoutBadCount and ResetLockoutCount.
- 92066 shares the root cause: a 32-bit process calling `secedit` is redirected to `SysWOW64\SecEdit.exe`.

## Analysis
The 32-bit Wazuh agent service runs PowerShell for configuration assessment at start-up.
No user interaction, no network activity, no persistence, and no unknown binaries.

## Recommendation
- Close as false positive.
- Tuning option: a narrow local rule lowering 92205 to level 0 only when
  `targetFilename` matches `\\SystemTemp\\__PSScriptPolicyTest_.*\.ps1` **and**
  `image` is SysWOW64 powershell.exe. Not applied yet: blanket suppression could
  hide a real attacker reusing the file name.

MITRE ATT&CK: n/a (benign).
