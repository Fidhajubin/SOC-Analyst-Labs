# Windows Firewall Log Analysis – SMB Brute-Force Detection

## Objective
To investigate suspicious Windows Firewall changes and identify possible SMB brute-force activity using Splunk. The findings were documented in TheHive.

## Tools Used
- Splunk
- TheHive
- Windows Event Logs
- Sysmon
- PowerShell

## Steps Performed

### 1. Access Splunk
- Opened Splunk at `http://localhost:8000`.
- Navigated to **Search & Reporting**.
- Set the time range to **All time**.
- Used the following query to view all events:

index=syntrix

### 2. Detect Firewall Rule Changes
Searched for Windows Security Event ID 4947 to identify firewall rule modifications.

index=syntrix source="WinEventLog:Security" EventCode=4947

Found multiple firewall rule changes on **PC02**, involving SMB inbound rules.

### 3. Investigate Firewall Modifications
Used Event ID 2005 to identify the firewall changes and how they were made.

index=syntrix source="WinEventLog:Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" EventCode=2005

Findings:
- SMB inbound firewall rules were modified.
- Inbound TCP traffic was allowed from any remote address.
- The changes were made through WMI (`WmiPrvSE.exe`).

### 4. Analyze PowerShell Logs
Searched PowerShell Event ID 4104 to identify the commands used to modify firewall rules.

index=syntrix source="WinEventLog:Microsoft-Windows-PowerShell/Operational" EventCode=4104

Found that PowerShell commands using `Set-NetFirewallRule` modified the SMB inbound rules to allow connections from any remote address.

### 5. Investigate SMB Authentication Failures
Searched for failed SMB authentication attempts using Event ID 551.

index=syntrix source="WinEventLog:Microsoft-Windows-SMBServer/Security" EventCode=551

Observed a large number of failed SMB authentication attempts from external IP addresses, suggesting possible brute-force activity.

### 6. Identify the User and Affected Host

Identified the user associated with the firewall changes:

index=syntrix "S-1-5-21-3250466395-192540623-711299986-1010" EventCode=4103

Used Sysmon Event ID 3 to investigate network connections:

index=syntrix source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3

## 7. Create an Incident in TheHive

Opened TheHive at `http://localhost:9000` and created a new empty case.

**Case Details:**
- Title: Suspicious Modification of Windows Firewall Rules Leading to SMB Brute-Force Activity
- Severity: High
- TLP: Amber
- PAP: Amber
- Tags: `windows-firewall`, `smb`, `brute-force`, `powershell`

## 8. Add Observables

Added the following observables to the case:

| Observable | Value |
|---|---|
| Affected Host IP | `10.0.0.101` |
| PowerShell Command | `Set-NetFirewallRule` |
| User Account | `brandon` |
| Modified Firewall Rules | SMB-Inbound Rules |
| Failed Authentication | Event ID 551 |

## 9. Add MITRE ATT&CK Techniques

- **T1562.004** – Impair Defenses: Disable or Modify System Firewall
- **T1059.001** – Command and Scripting Interpreter: PowerShell

## 10. Create Tasks and Escalate the Case

Created two investigation tasks and assigned them to an SOC Level 2 analyst:

1. Review the affected host (PC02) and associated user account (`brandon`).
2. Assess the potential impact of the SMB brute-force attempts.

Finally, escalated the case to **SOC Level 2** for further investigation.

## Findings
- Windows Firewall SMB inbound rules were modified to allow connections from any remote address.
- PowerShell was used to modify the firewall configuration.
- The activity was associated with the user account `brandon`.
- A large number of failed SMB authentication attempts were detected.
- PC02 (`10.0.0.101`) was identified as the affected host.

## Conclusion
This lab helped me practice analyzing Windows Firewall, PowerShell, and SMB logs using Splunk. I identified suspicious firewall rule modifications and possible SMB brute-force activity, documented the findings in TheHive, and escalated the incident to SOC Level 2.
