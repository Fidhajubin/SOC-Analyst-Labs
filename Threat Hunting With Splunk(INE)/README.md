# Splunk Alert Investigation

## Overview
In this lab, I used Splunk to investigate eight security alerts and identify suspicious activities on a Windows system.

## Tools Used
- Splunk (SIEM)
- Sysmon
- Windows Event Logs

## Investigation Steps

### Step 1: Access Splunk
1. Open Firefox in Kali Linux.
2. Visit `http://alerts.local` to access the Alerts Dashboard.
3. Open `http://splunk.local:8000` to access Splunk.
4. Log in and open **Search & Reporting**.
5. Set the time range to **All time**.

### Step 2: Search All Events

index=blue

This query displays all available events in the blue index.

## Alert 1: Suspicious WinRM Remote Login

Search for WinRM process creation events:

index=blue LogName="Microsoft-Windows-Sysmon/Operational" EventCode=1 Image="*\\wsmprovhost.exe"

Check network connections:

index=blue LogName="Microsoft-Windows-Sysmon/Operational" EventCode=3

**Finding:**
- Source IP: `10.0.0.56`
- Account: `Administrator`
- Destination port: `5985`
- Remote access was performed using WinRM.

## Alert 2: Suspicious File Download Activity

Search PowerShell logs:

index=blue source="WinEventLog:Microsoft-Windows-PowerShell/Operational" EventCode=4104 "C:\\Windows\\Temp\\*.exe"

**Finding:**
- Downloaded file: `gotyou.exe`
- Download URL: `http://10.0.0.56:8000/gotyou.exe`
- Download location: `C:\Windows\Temp\`

## Alert 3: Suspicious Process Accessing LSASS Memory

Search Sysmon logs:

index=blue source="WinEventLog:Microsoft-Windows-Sysmon/Operational" *lsass.exe* *Administrator*

Check EventCode 10 and examine the `SourceImage` and `GrantedAccess` fields.

**Finding:**
- Process: `gotyou.exe`
- GrantedAccess: `0x1010`

## Alert 4: Credential Dumping Keywords Detected

Search PowerShell logs:

index=blue LogName=Microsoft-Windows-PowerShell/Operational EventCode=4104 "*privilege::debug*"

**Finding:**

The following command was identified:

.\gotyou.exe "privilege::debug" "sekurlsa::logonpasswords" "exit" > creds.txt

The output was redirected to `creds.txt`.

## Alert 5: Unsigned DLL Written to System32

Search PowerShell logs:

index=blue LogName="Windows PowerShell" EventCode=800 "C:\\Windows\\System32\\*.dll"

**Finding:**
- DLL filename: `evil_netsh.dll`
- Location: `C:\Windows\System32\`

## Alert 6: Suspicious Registry Modification

Search registry modification events:

index=blue LogName=Microsoft-Windows-Sysmon/Operational EventCode=13 "*NetSh*"

Check the `TargetObject` and `Details` fields.

**Finding:**
- Registry value: `evil_helper`
- Registered DLL: `C:\Windows\System32\evil_netsh.dll`

## Alert 7: Administrator Account Password Changed

Search Windows Security logs:

index=blue LogName=Security EventCode=4724

Identify the command used:

index=blue source="WinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1 CommandLine="*Administrator*"

**Finding:**

The attacker used the `net user` command to change the Administrator account password.

## Alert 8: Multiple User Accounts Deleted

Search account deletion events:

index=blue LogName=Security EventCode=4726

Identify the deleted accounts:

index=blue EventCode=4726 *Account Name*

**Finding:**

The following four accounts were deleted:
- `sysadmin`
- `netadmin`
- `itadmin`
- `servadmin`

## Conclusion

In this lab, I investigated eight security alerts using Splunk.

I learned how to:
- Analyze Windows security logs.
- Investigate suspicious WinRM logins.
- Detect suspicious file downloads.
- Identify LSASS memory access.
- Investigate credential dumping activities.
- Detect suspicious DLL and registry modifications.
- Investigate password changes and deleted accounts.

**Skills:** SIEM Monitoring, Splunk SPL, Windows Event Log Analysis, Sysmon Investigation and Security Alert Triage.
