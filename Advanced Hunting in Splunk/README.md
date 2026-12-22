# SOC Lab: Windows Log Analysis and Threat Hunting Using Splunk

## Objective

To investigate suspicious activities on a Windows machine using Splunk. The main objective was to identify failed login attempts, detect suspicious Windows service creation, investigate registry changes, and analyze DNS activity.

## Tools Used

- Kali Linux
- Splunk
- Windows Security Logs
- Windows System Logs
- Sysmon

## Steps Performed

### 1. Access Splunk

- Accessed the Kali machine provided by INE.
- Opened Splunk using the following URL:

```text
http://splunk.advanced.local:8000
```

- Opened **Search and Reporting**.
- Set the time range to **All time**.

### 2. Investigating Failed Login Attempts

Used Windows Security Event ID 4625 to identify failed login attempts on the SECLOGS machine.

**Splunk Query:**

```spl
index=ecthp source="WinEventLog:Security" EventCode=4625 host=SECLOGS
```

**Purpose:**
- `index=ecthp` – Searches the ecthp index.
- `source="WinEventLog:Security"` – Searches Windows Security logs.
- `EventCode=4625` – Identifies failed login attempts.
- `host=SECLOGS` – Filters events from the SECLOGS machine.

**Findings:**
- Identified failed login attempts against the `sysoperator` domain account.
- The failure reason was an unknown username or incorrect password.
- The source host was identified as `kali`.

### 3. Extracting Targeted Usernames and Domains

Used the `rex` command to extract all occurrences of Account Name and Account Domain from the Windows event messages.

**Splunk Query:**

```spl
index=ecthp EventCode=4625 host="SECLOGS"
| rex field=Message max_match=0 "Account Name:\s+(?<all_users>\S+)"
| rex field=Message max_match=0 "Account Domain:\s+(?<all_domains>\S+)"
| table all_users, all_domains
```

**Purpose:**
- `rex` – Extracts information from log messages using regular expressions.
- `max_match=0` – Extracts all matching occurrences.
- `all_users` – Stores extracted usernames.
- `all_domains` – Stores extracted domain names.
- `table` – Displays the extracted information.

This helped identify the two occurrences of Account Name and Account Domain in Event ID 4625.

### 4. Identifying the Targeted Account

Extracted the second occurrence of Account Name and Account Domain because it represents the actual account targeted by the login attempt.

**Splunk Query:**

```spl
index=ecthp EventCode=4625 host="SECLOGS"
| rex field=Message max_match=0 "Account Name:\s+(?<all_users>\S+)"
| rex field=Message max_match=0 "Account Domain:\s+(?<all_domains>\S+)"
| eval target_user=mvindex(all_users, 1)
| eval target_domain_raw=mvindex(all_domains, 1)
| table target_user, target_domain_raw
```

**Purpose:**
- `eval` – Creates new fields.
- `mvindex(all_users, 1)` – Extracts the second username.
- `mvindex(all_domains, 1)` – Extracts the second domain value.
- `table` – Displays the targeted username and domain.

### 5. Filtering Local Account Login Attempts

**Splunk Query:**

```spl
index=ecthp EventCode=4625 host="SECLOGS"
| rex field=Message max_match=0 "Account Name:\s+(?<all_users>\S+)"
| rex field=Message max_match=0 "Account Domain:\s+(?<all_domains>\S+)"
| eval target_user=mvindex(all_users, 1)
| eval target_domain_raw=mvindex(all_domains, 1)
| eval target_domain=if(like(target_domain_raw, "Failure"), "", target_domain_raw)
| eval is_local=if(target_domain="" OR target_domain == "SECLOGS", "local", "domain")
| where is_local="local"
| table host, target_user, target_domain, Workstation_Name
```

**Purpose:**
- Identifies local accounts targeted by failed login attempts.
- Handles empty or incorrectly extracted domain values.
- Uses `where` to display only local account events.

**Counting Failed Local Logins:**

```spl
index=ecthp EventCode=4625 host="SECLOGS"
| rex field=Message max_match=0 "Account Name:\s+(?<all_users>\S+)"
| rex field=Message max_match=0 "Account Domain:\s+(?<all_domains>\S+)"
| eval target_user=mvindex(all_users, 1)
| eval target_domain_raw=mvindex(all_domains, 1)
| eval target_domain=if(like(target_domain_raw, "Failure"), "", target_domain_raw)
| eval is_local=if(target_domain="" OR target_domain == "SECLOGS", "local", "domain")
| where is_local="local"
| stats count by host, target_user, target_domain, Workstation_Name
```

**Finding:**

Identified 18 failed login attempts targeting the local account `secadmin`.

### 6. Filtering Domain Account Login Attempts

Modified the local account filter to identify domain account login attempts.

**Splunk Query:**

```spl
index=ecthp EventCode=4625 host="SECLOGS"
| rex field=Message max_match=0 "Account Name:\s+(?<all_users>\S+)"
| rex field=Message max_match=0 "Account Domain:\s+(?<all_domains>\S+)"
| eval target_user=mvindex(all_users, 1)
| eval target_domain_raw=mvindex(all_domains, 1)
| eval target_domain=if(like(target_domain_raw, "Failure"), "", target_domain_raw)
| eval is_local=if(target_domain="" OR target_domain == "SECLOGS", "local", "domain")
| where is_local!="local"
| table host, target_user, target_domain, Workstation_Name
```

**Counting Failed Domain Logins:**

```spl
index=ecthp EventCode=4625 host="SECLOGS"
| rex field=Message max_match=0 "Account Name:\s+(?<all_users>\S+)"
| rex field=Message max_match=0 "Account Domain:\s+(?<all_domains>\S+)"
| eval target_user=mvindex(all_users, 1)
| eval target_domain_raw=mvindex(all_domains, 1)
| eval target_domain=if(like(target_domain_raw, "Failure"), "", target_domain_raw)
| eval is_local=if(target_domain="" OR target_domain == "SECLOGS", "local", "domain")
| where is_local!="local"
| stats count by host, target_user, target_domain, Workstation_Name
```

**Finding:**

Identified 17 failed login attempts targeting the domain account `sysoperator`.

### 7. Detecting Suspicious Windows Service Creation

Investigated Sysmon Event ID 12 to identify newly created registry keys under the Windows Services registry path.

**Splunk Query:**

```spl
index=ecthp LogName="Microsoft-Windows-Sysmon/Operational" EventCode=12 host=SECLOGS EventType=CreateKey TargetObject="HKLM\\System\\CurrentControlSet\\Services\\*"
| table _time, host, User, Image, TargetObject, EventType
| sort -_time
```

**Purpose:**
- `EventCode=12` – Detects registry key creation.
- `EventType=CreateKey` – Filters registry key creation events.
- `TargetObject` – Identifies changes under the Windows Services registry path.
- `table` – Displays important event details.
- `sort -_time` – Displays the newest events first.

**Finding:**

Identified a suspicious Windows service named `FunnyService`, created on June 23, 2025, at 10:41:59 AM.

### 8. Investigating Suspicious Service Registry Changes

Used Sysmon Event ID 13 to investigate registry values associated with `FunnyService`.

**Splunk Query:**

```spl
index=ecthp LogName="Microsoft-Windows-Sysmon/Operational" EventCode=13 host="SECLOGS" TargetObject="HKLM\\System\\CurrentControlSet\\Services\\FunnyService\\*"
| table TargetObject, Details
```

**Purpose:**
- `EventCode=13` – Detects registry value modifications or creation.
- `TargetObject` – Filters values under the FunnyService registry key.
- `Details` – Displays the configured registry values.

**Findings:**

Identified the following suspicious service configuration:

| Registry Value | Finding |
|---|---|
| Service Name | FunnyService |
| Display Name | Windows Updates |
| ImagePath | C:\Users\Public\reverse.exe |
| ObjectName | LocalSystem |
| Start | 0x00000002 |
| Type | 0x00000010 |

The service was configured to execute a suspicious file named `reverse.exe`, run under the LocalSystem account, and start automatically.

This indicates a possible Windows persistence technique.

### 9. Confirming Service Installation

Checked Windows System Event ID 7045 to investigate service installation activity.

**Splunk Query:**

```spl
index=ecthp EventCode=7045 source="WinEventLog:System" host="SECLOGS"
| table _time, host, ComputerName, Message
```

**Purpose:**
- `EventCode=7045` – Identifies new Windows service installation events.
- `source="WinEventLog:System"` – Searches Windows System logs.
- `table` – Displays service installation details.

This provided additional evidence of the suspicious service installation.

### 10. Investigating DNS Activity

Used Sysmon Event ID 22 to investigate DNS queries made by Internet Explorer.

**Splunk Query:**

```spl
index=ecthp LogName="Microsoft-Windows-Sysmon/Operational" EventCode=22 Image="C:\\Program Files\\Internet Explorer\\iexplore.exe"
| table _time, host, User, Image, QueryName, QueryStatus
| sort -_time User
```

**Purpose:**
- `EventCode=22` – Identifies DNS query events.
- `Image` – Filters DNS queries generated by Internet Explorer.
- `QueryName` – Displays the requested domain names.
- `QueryStatus` – Shows the DNS query status.
- `sort` – Organizes events by time and user.

**Findings:**

Identified DNS queries associated with the `secadmin` user, including:

- amazon.com
- netflix.com
- dropbox.com
- drive.google.com
- wetransfer.com
- pastebin.com

These findings provided information about the user's browsing activity and identified cloud storage and file-sharing services for further investigation.

## Key Findings

| Investigation | Results |
|---|---|
| Failed Local Logins | 18 attempts against `secadmin` |
| Failed Domain Logins | 17 attempts against `sysoperator` |
| Suspicious Service | FunnyService |
| Display Name | Windows Updates |
| Executable | C:\Users\Public\reverse.exe |
| Service Account | LocalSystem |
| Startup Type | Automatic |
| Registry Events | Sysmon Event IDs 12 and 13 |
| Service Installation | Windows Event ID 7045 |
| DNS Investigation | Sysmon Event ID 22 |

## Conclusion

In this lab, I used Splunk to investigate Windows Security, System, and Sysmon logs. I identified failed login attempts, investigated suspicious registry modifications, detected a potentially malicious Windows service, and analyzed DNS activity.

This lab helped me understand Windows Event IDs, SPL queries, log analysis, threat hunting, and persistence detection from a SOC Analyst perspective.
