# Splunk - Linux Log Analysis and Investigation

## Objective
Analyze Linux server logs in Splunk to identify suspicious activities, unauthorized account creation, and possible signs of compromise.

## Step 1: Search Linux Server Logs

1. Open Splunk and enter the following search query:

   index=* host=linux01

2. Set the time range to **All time**.
3. Select `sourcetype` from the left panel and choose `syslog`.
4. Select `source` and choose `/var/log/auth.log`.

This helps us focus on Linux authentication and authorization logs.

## Step 2: Investigate Suspicious Accounts

While checking the logs, I identified an unusual account named `maliciousaccount`.

To filter events related to this account, use:

index=* host=linux01 sourcetype=syslog source="/var/log/auth.log" maliciousaccount

The logs revealed that:

- The account `newadmin` created `maliciousaccount` using the `adduser` command.
- `maliciousaccount` successfully logged in to LINUX01 through SSH.
- The login originated from IP address `172.31.115.100` (DC01).

## Step 3: Investigate the newadmin Account

Next, I searched for activities related to `newadmin`:

index=* host=linux01 sourcetype=syslog source="/var/log/auth.log" newadmin

The investigation revealed:

- `labadmin` created the `newadmin` account.
- `labadmin` added `newadmin` to the sudo group.
- `labadmin` switched to the `newadmin` account.
- `newadmin` created `maliciousaccount`.

These activities suggest that the `labadmin` account may have been compromised.

## Step 4: Investigate Nearby Events

To identify other suspicious activities, I selected the timestamp of the SSH login event and changed the time range to **+/- 5 minutes**.

Then I removed the username and source filters to investigate other events around that time.

First, I used:

index=* host=linux01 sourcetype=syslog

Then:

index=* host=linux01 maliciousaccount

Finally:

index=* host=linux01

By expanding the search, I identified additional suspicious activity, including possible malware creation or upload on LINUX01.

## Step 5: Investigation Findings

The investigation revealed the following possible attack sequence:

1. `labadmin` created the `newadmin` account.
2. `labadmin` granted sudo privileges to `newadmin`.
3. `labadmin` switched to the `newadmin` account.
4. `newadmin` created `maliciousaccount`.
5. `maliciousaccount` logged in to LINUX01 through SSH from DC01.
6. Suspicious malware-related activity was identified on LINUX01.

## Step 6: Recommended Actions

Based on the investigation:

- Disable suspicious accounts after verifying the findings.
- Reset passwords for potentially compromised accounts.
- Review sudo permissions and account creation activities.
- Investigate DC01 for possible compromise.
- Investigate LINUX01 for malware and unauthorized files.
- Isolate affected systems if necessary and follow the incident response procedure.

## Conclusion

In this lab, I used Splunk to investigate Linux authentication logs and identify suspicious user activities.

I learned how to filter logs using host, sourcetype, source, and usernames. I also learned how to investigate suspicious login activity and build an incident timeline using SIEM logs.

**Skills Learned:** Splunk Search (SPL), Linux Log Analysis, Authentication Monitoring, Suspicious Account Detection, Incident Investigation.
