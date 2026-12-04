# Wazuh – Windows Security Event Investigation

## Overview
In this lab, I used the Wazuh Dashboard to investigate Windows security events and identify suspicious activities, including brute-force attempts, successful remote login, SMB access, and account creation.

## Tools Used
- Wazuh
- Windows Security Logs
- MITRE ATT&CK Framework

## Investigation Steps

### Step 1: Access the Lab
1. Open the lab link and access the Ubuntu machine.
2. Open Firefox and visit `https://localhost`.
3. Log in using the provided credentials.

### Step 2: Open Wazuh Dashboard
1. Check the Agent Summary.
2. Identify the connected Windows agent.
3. Click on the Windows agent.
4. Navigate to **More → MITRE ATT&CK**.
5. Open the **Framework** tab.
6. Set the start date to **11 February 2026**.
7. Enable the option to hide techniques with no alerts.

## Security Event Investigation

### 1. Brute-Force Attack

I checked the brute-force alerts and found multiple failed login attempts.

**Findings:**
- Attacker IP: `3.110.33.3`
- Target IP: `192.168.1.120`
- Target Account: `Administrator`

Multiple failed login attempts indicated a possible brute-force attack targeting the Administrator account.

### 2. Pass the Hash

Next, I investigated the **Pass the Hash** alerts.

I found a successful remote login from the same attacker IP identified in the brute-force events.

**Findings:**
- Attacker IP: `3.110.33.3`
- Target Account: `Administrator`
- Logon Type: `3`

Logon Type 3 indicates a network login. The successful login suggests that the attacker gained remote access to the Windows system.

### 3. SMB / Windows Admin Shares

I opened the **SMB/Windows Admin Shares** tab and examined the latest event.

**Findings:**
- Attacker IP: `3.110.33.3`
- Target Account: `Administrator`
- Service: `SMB (Server Message Block)`

The logs showed activity targeting Windows network shares using the Administrator account.

### 4. Account Manipulation

Next, I investigated the **Account Manipulation** alerts.

The logs showed that a new user account was created.

**Findings:**
- New Account: `evil-user`
- Account Used: `Administrator`

The attacker created a new user account, which could be an attempt to maintain access to the system.

## Conclusion

In this lab, I used the Wazuh Dashboard and MITRE ATT&CK Framework to investigate Windows security events.

I identified:
- Multiple failed login attempts (Brute Force).
- Successful remote login activity (Pass the Hash).
- Suspicious SMB network share access.
- Creation of a new user account (`evil-user`).

This lab helped me understand how to analyze Windows security logs, investigate suspicious login activity, and identify possible attacker persistence techniques using Wazuh.

## Skills Learned
- Wazuh Dashboard Investigation
- Windows Security Event Analysis
- Brute-Force Detection
- Pass the Hash Detection
- SMB Activity Investigation
- Account Manipulation Detection
- MITRE ATT&CK Framework
