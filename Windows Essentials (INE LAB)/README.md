# SOC-1: Windows Essentials

## 1. Overview

This lab focuses on Windows system administration and security monitoring. It covers user management, password policies, processes, services, scheduled tasks, Windows Event Logs, PowerShell, and Registry investigation.

## 2. Objectives

- Understand Windows user and group management.
- Identify running processes and services.
- Understand password and account lockout policies.
- Investigate Windows startup mechanisms.
- Enable and monitor Windows security auditing.
- Analyze Windows Event Logs.
- Practice PowerShell commands for system investigation.
- Understand Windows Registry and persistence techniques.

## 3. Tools Used

- Windows Command Prompt (CMD)
- Windows PowerShell
- Task Manager
- Local Security Policy
- Services Manager
- Task Scheduler
- Event Viewer
- Registry Editor
- Sysmon

## 4. User and Account Management

### Open Local Users and Groups

Press `Win + R` and enter:

lusrmgr.msc

Navigate to:`Local Users and Groups → Users`

To view groups:`Local Users and Groups → Groups`

### Important PowerShell Commands

**1. List local users**

Get-LocalUser

Displays all local user accounts.

**2. List local groups**

Get-LocalGroup

Displays all local security groups.

**3. Check group membership**

Get-LocalGroupMember -Group "Administrators"

Displays members of the Administrators group.

**4. Check a specific user**

Get-LocalUser -Name "student"

Displays information about the specified user.

**5. Check user account status**

Get-LocalUser | Select-Object Name, Enabled, LastLogon

Displays usernames, account status, and last logon information.

### Important Windows Groups

- Administrators – Full system control.
- Users – Standard user permissions.
- Remote Desktop Users – Remote desktop access.
- Remote Management Users – Remote management access.
- Backup Operators – Backup and restore privileges.

## 5. Password and Account Lockout Policies

Open Local Security Policy:

secpol.msc

Navigate to:`Account Policies → Password Policy`

Check:
- Minimum password length
- Password complexity
- Maximum password age
- Minimum password age

Navigate to:`Account Policies → Account Lockout Policy`

Check:
- Account lockout threshold
- Account lockout duration
- Reset account lockout counter

**Why is this important?**

Weak password policies and disabled account lockout settings can make Windows systems vulnerable to brute-force and password-guessing attacks.


## 6. Process Investigation

Open Task Manager:

taskmgr

Or press:

`Ctrl + Shift + Esc`

### PowerShell Commands

**1. List running processes**

Get-Process

**2. Find a specific process**

Get-Process -Name "explorer"

**3. Display process IDs**

Get-Process | Select-Object ProcessName, Id

**4. Display detailed process information**

Get-Process | Format-Table ProcessName, Id, CPU, WorkingSet

### CMD Commands

**List running processes**

tasklist

**Display detailed process information**

tasklist /v

**Terminate a process by PID**

taskkill /PID 1234 /F

Replace `1234` with the actual process ID.

## 7. Windows Services Investigation

Open Services Manager:

services.msc

### PowerShell Commands

**1. List all services**

Get-Service

**2. Find a specific service**

Get-Service -Name "Spooler"

### Service Startup Types

- Automatic – Starts during system startup.
- Automatic (Delayed Start) – Starts after the system boots.
- Manual – Starts when required.
- Disabled – Cannot start until re-enabled.

## 8. Startup Folder Investigation

Open the current user's Startup folder:

shell:startup

Open the common Startup folder:

shell:common startup

Startup folders can automatically execute programs when users log in.

**Security Importance:** Attackers may abuse Startup folders to maintain persistence on compromised systems. Always investigate unknown scripts and executables.


## 9. Task Scheduler Investigation

Open Task Scheduler:

taskschd.msc

### PowerShell Commands

**1. List scheduled tasks**

Get-ScheduledTask

**2. Search tasks by name**

Get-ScheduledTask | Where-Object {$_.TaskName -like "*update*"}

**3. Display task details**

Get-ScheduledTask | Select-Object TaskName, State, TaskPath

**4. View task execution information**

Get-ScheduledTaskInfo -TaskName "ExampleTask"

**Security Importance:** Investigate unexpected scheduled tasks, suspicious executable paths, and unusual task triggers. Attackers may use scheduled tasks for persistence.


## 10. Windows Security Auditing

Open Local Security Policy:

secpol.msc

Navigate to:

`Local Policies → Audit Policy`

For detailed auditing, navigate to:

`Security Settings → Advanced Audit Policy Configuration → Audit Policies`

Enable Success and Failure auditing for relevant categories:

- Logon / Logoff
- Credential Validation
- User Account Management
- Security Group Management
- Process Creation

Auditing helps record security-related activities for investigation and monitoring.

## 11. Windows Event Viewer

Open Event Viewer:

eventvwr.msc

Navigate to:`Windows Logs → Security`

### Important Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4720 | User account created |
| 4732 | User added to local security group |

### Important System Event IDs

| Event ID | Description |
|---|---|
| 7045 | New service installed |
| 6006 | Event Log service stopped |

### Important Sysmon Event IDs

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 6 | Driver loaded |
| 22 | DNS query |

### Filter Events

In Event Viewer:

`Windows Logs → Security → Filter Current Log`

Enter the required Event ID to find specific activities.

For example, filter using `4720` to investigate newly created user accounts.

## 12. PowerShell Commands for Log Investigation

**1. List available Windows Event Logs**

Get-WinEvent -ListLog *

**2. Check recent Security Events**

Get-WinEvent -LogName Security -MaxEvents 20

**3. Find successful logons**

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 20

**4. Find failed logons**

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20

**5. Find newly created user accounts**

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720} -MaxEvents 20

**6. Find users added to groups**

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4732} -MaxEvents 20

**7. Display event details**

Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720} -MaxEvents 20 |
Select-Object TimeCreated, Id, ProviderName, Message


## 13. Windows Registry Investigation

Open Registry Editor:

regedit

### Important Registry Hives

| Registry Hive | Purpose |
|---|---|
| HKLM | System-wide settings |
| HKCU | Current user settings |
| HKU | User-specific settings |
| HKCR | File associations |
| HKCC | Current hardware profile |

### PowerShell Registry Commands

**1. Check system startup programs**

Get-ItemProperty "HKLM:\Software\Microsoft\Windows\CurrentVersion\Run"

**2. Check current user's startup programs**

Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"

**3. List Windows services**

Get-Service

**4. Inspect a specific service registry key**

Get-Item "HKLM:\SYSTEM\CurrentControlSet\Services\Spooler"

**Security Importance:** Registry Run keys can automatically execute programs during user logon. Unexpected entries may indicate suspicious persistence mechanisms.


## 14. Basic System Information Commands

| Command | Purpose |
|---|---|
| `whoami` | Displays current username |
| `hostname` | Displays computer name |
| `ipconfig` | Displays network configuration |
| `ipconfig /all` | Displays detailed network information |
| `systeminfo` | Displays system information |
| `net user` | Lists local user accounts |
| `net localgroup` | Lists local groups |
| `netstat -ano` | Displays network connections and PIDs |
| `tasklist` | Lists running processes |
| `sc query` | Displays service information |
| `driverquery` | Lists installed drivers |

## 15. Learning Outcomes

- Learned Windows user and group management.
- Practiced PowerShell and CMD commands.
- Investigated running processes and services.
- Understood scheduled tasks and startup mechanisms.
- Learned Windows security auditing.
- Analyzed Security, System, and Sysmon logs.
- Identified important Windows Event IDs.
- Explored Registry-based persistence mechanisms.
- Developed basic SOC investigation skills.

## 16. Conclusion

This lab provided practical knowledge of Windows administration and security monitoring. I learned how to investigate user accounts, processes, services, scheduled tasks, Registry entries, and Windows Event Logs using PowerShell and built-in Windows tools.

These skills are important for SOC analysts to identify suspicious activities, investigate security incidents, and monitor Windows systems.
