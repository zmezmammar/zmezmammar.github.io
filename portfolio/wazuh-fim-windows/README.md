# Windows file integrity monitoring with Wazuh

**Ammar · 19 December 2026 · Windows PowerShell, Proxmox, Wazuh**

[Open the illustrated PDF report](Wazuh-FIM-Windows-Lab.pdf)

I configured real-time monitoring on one Windows VM and checked whether the deletion alert preserved the identity of the edited file. All three alerts appeared for `C:\FIM-Lab\test.txt`.

| Dashboard time | Event | Rule | Level | Evidence |
|---|---|---:|---:|---|
| 15:11:59 | Added | 554 | 5 | 7-byte baseline |
| 15:42:14 | Modified | 550 | 7 | 17 bytes, new MD5, SHA-1 and SHA-256 |
| 16:02:43 | Deleted | 553 | 7 | Last recorded size and SHA-256 matched the edited version |

## Reproduce in a disposable lab

I created an empty directory, backed up the agent's ossec.conf and added the following entry inside its existing syscheck section.

```xml
<directories realtime="yes">C:\FIM-Lab</directories>
```

I restarted the agent and checked its status. I ran the file operations separately, checking **File Integrity Monitoring → Events** after each one.

```powershell
Restart-Service WazuhSvc
Get-Service WazuhSvc
Set-Content C:\FIM-Lab\test.txt Hello
Add-Content C:\FIM-Lab\test.txt Modified
Remove-Item C:\FIM-Lab\test.txt
```

## Interpretation

The eight letters in Modified plus a Windows line ending explain the 10-byte increase. Recalculating the hashes for both versions reproduced all six values. The deletion event retained the edited version's SHA-256, beginning with `49303dce`.

Wazuh associated these actions with T1565.001, T1070.004 and T1485. The changes were authorised. For an unexplained change, I would correlate the file path and timestamps with process and file-access logs before attributing it to a user.
