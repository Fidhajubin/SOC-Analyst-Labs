# Wazuh & TheHive – False Positive Validation

## Overview

In this lab, I used Wazuh to investigate a suspected SSH brute-force alert. After reviewing the logs, I identified that the activity came from a trusted internal administrator workstation and was considered a false positive.

I then documented the investigation in TheHive, added the source IP as an observable, created a verification task, and escalated the case to SOC Level 2.

## Tools Used

- Wazuh
- TheHive
- MITRE ATT&CK Framework
- SSH Security Logs

## Investigation Steps

### Step 1: Access Wazuh Dashboard

1. Open the INE lab and access the Ubuntu machine.
2. Open Firefox.
3. Visit `https://wazuh.ine.local`.
4. Log in using the provided credentials.
5. Open **Agents Summary** and select **Disconnected**.
6. Click on Agent ID `001`.
7. Navigate to **More → MITRE ATT&CK**.
8. Open the **Framework** tab.
9. Set the date to **7 December 2025**.
10. Hide techniques with no alerts.

### Step 2: Investigate the Brute-Force Alert

I found a **Brute Force** alert in the MITRE ATT&CK dashboard.

After expanding the alert, I reviewed the event details and identified multiple failed SSH login attempts targeting the root account.

**Findings:**

| Field | Value |
|---|---|
| Target IP | `10.0.0.100` |
| Source IP | `10.0.0.11` |
| Target Account | `root` |
| Activity | Multiple failed SSH login attempts |
| Source System | Internal administrator workstation |

The source IP `10.0.0.11` belonged to the trusted Syntrix administrator workstation.

After reviewing the logs and the lab information, I determined that the activity was related to legitimate system maintenance rather than a malicious attack.

**Result:** The alert was identified as a False Positive.

### Step 3: Create a Case in TheHive

1. Open the second machine.
2. Launch Firefox.
3. Visit `http://localhost:9000`.
4. Log in using the provided analyst credentials.
5. Click **Create Case**.
6. Select **Empty Case**.

**Case Details:**

- **Title:** Failed SSH Brute-Force Login Attempt from Internal Admin Host (False Positive)
- **Severity:** LOW
- **TLP:** TLP:CLEAR
- **PAP:** PAP:CLEAR
- **Tags:** `brute-force`, `false-positive`, `ssh`, `internal-activity`

**Description:**

Investigation confirmed that the source IP `10.0.0.11` belongs to a trusted internal administrative workstation. The failed SSH login attempts were associated with legitimate system maintenance activities.

Click **Confirm** to create the case.

### Step 4: Add an Observable

1. Open the **Observables** section.
2. Click the **+** button.
3. Enter the following details:

- **Type:** IP
- **Value:** `10.0.0.11`
- **TLP:** TLP:CLEAR
- **PAP:** PAP:CLEAR
- **Has been sighted:** Yes
- **Sighted at:** `07/12/2025 18:13`
- **Tags:** `internal`, `admin-workstation`, `false-positive`, `brute-force`

**Description:**

Source IP associated with failed authentication attempts. Validated as a trusted internal administrative workstation performing legitimate maintenance.

Click **Confirm** to save the observable.

### Step 5: Create a Verification Task

1. Navigate to **Tasks**.
2. Click the **+** button.
3. Enter the task details:

- **Group:** default
- **Title:** Cross-verify False Positive SSH Brute-Force Login Attempt from internal admin host
- **Mandatory:** YES
- **Assignee:** SOC2 (`soc2@syntrix.com`)

**Description:**

Cross-verify failed SSH authentication attempts originating from internal administrative workstation `10.0.0.11`. Validate that the activity matches approved maintenance and confirm that no indicators of compromise are present. If the activity is legitimate, close the case as a false positive.

Click **Confirm** to create the task.

### Step 6: Escalate the Case to SOC Level 2

Finally, I changed the case owner to the SOC Level 2 analyst:

- **Assigned Analyst:** SOC2
- **Email:** `soc2@syntrix.com`

This escalated the case for further verification and review.

## Conclusion

In this lab, I investigated a suspected SSH brute-force alert using Wazuh and identified it as a false positive because the source IP belonged to a trusted internal administrator workstation performing legitimate maintenance.

I documented the findings in TheHive, added the source IP as an observable, created a verification task, and escalated the case to SOC Level 2.

## Skills Learned

- Wazuh Dashboard Investigation
- SSH Brute-Force Alert Analysis
- False Positive Identification
- Security Log Investigation
- TheHive Case Management
- Observable Management
- SOC Task Assignment
- SOC Level 2 Escalation
- MITRE ATT&CK Framework
