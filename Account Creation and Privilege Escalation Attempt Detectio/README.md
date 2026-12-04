# Wazuh & TheHive – Suspicious Account Creation and Privilege Escalation

## Overview
In this lab, I used Wazuh to investigate suspicious account creation, remote SSH access, and a possible privilege escalation attempt. I documented the findings in TheHive and escalated the case to SOC Level 2 for further investigation.

## Tools Used
- Wazuh
- TheHive
- MITRE ATT&CK
- Ubuntu Linux
- SSH Logs

## Investigation Steps

### Step 1: Access Wazuh
- Started the Ubuntu lab machine.
- Opened the Wazuh Dashboard in Firefox.
- Checked the Agents Summary.
- Selected disconnected agent ID `002`.
- Opened **More → MITRE ATT&CK → Framework**.
- Selected the date `24 December 2025` and hid techniques with no alerts.

### Step 2: Investigate Security Alerts

I identified the following suspicious activities:

**1. Create Account**
- A new user named `eviluser` was created.
- Target host: `ip-10-0-0-100`.
- Alert description: New user added to the system.

**2. Remote Services**
- The newly created `eviluser` account was used for SSH login.
- Source IP: `10.0.0.11`.

**3. Sudo and Sudo Caching**
- The `/etc/sudoers` file was accessed by `eviluser`.
- This activity indicated a possible privilege escalation attempt.

### Step 3: Create a Case in TheHive

- Opened TheHive at `http://localhost:9000`.
- Logged in using the provided SOC analyst account.
- Selected **Create Case → Empty Case**.

**Case Details:**
- **Title:** Suspicious Account Creation Followed by Privileged Access Attempt
- **Severity:** HIGH
- **TLP:** AMBER
- **PAP:** AMBER
- **Tags:** `privilege-escalation`, `account-creation`, `persistence`, `sudo`, `ssh`

**Description:**

Wazuh detected a new local user named `eviluser` on host `ip-10-0-0-100`. The account was later used for successful SSH authentication from `10.0.0.11`. Further logs showed that the user accessed `/etc/sudoers`, indicating a possible privilege escalation attempt.

### Step 4: Add Observables

Added the following observables to the case:

| Type | Value | Description |
|---|---|---|
| Other | `eviluser` | Newly created local account |
| IP | `10.0.0.11` | Source IP used for SSH access |
| Hostname | `ip-10-0-0-100` | Target Linux host |
| Filename | `/etc/sudoers` | Privileged configuration file accessed |

### Step 5: Create a Task

Created a task and assigned it to SOC 2.

- **Title:** Validate legitimacy of privileged access attempt
- **Mandatory:** Yes
- **Assignee:** SOC 2

**Description:**

Validate whether the account creation and `/etc/sudoers` modification attempt were authorized. Confirm whether privilege escalation was successful and assess the potential impact.

### Step 6: Add MITRE ATT&CK Techniques

Added the following techniques under **TTPs → Enterprise Attack**:

| Technique ID | Technique Name | Activity |
|---|---|---|
| T1136 | Create Account | New user creation |
| T1078 | Valid Accounts | SSH login using the new account |
| T1021 | Remote Services | Remote SSH access |
| T1548.003 | Sudo and Sudo Caching | Access to `/etc/sudoers` using sudo |

### Step 7: Escalate the Case

Changed the case assignee to **SOC 2** for further investigation and validation.

## Conclusion

I investigated suspicious Wazuh alerts related to a new user account, SSH access, and possible privilege escalation. I documented the findings and observables in TheHive, created a follow-up task, added relevant MITRE ATT&CK techniques, and escalated the case to SOC Level 2.

## Skills Learned
- Wazuh alert investigation
- Linux security log analysis
- Suspicious account activity detection
- SSH activity investigation
- TheHive case management
- Observable and task management
- MITRE ATT&CK mapping
- SOC incident escalation
