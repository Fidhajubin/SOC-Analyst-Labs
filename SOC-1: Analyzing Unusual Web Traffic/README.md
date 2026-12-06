# Splunk Log Analysis – Web Shell Detection

## Objective
To investigate suspicious web activity using Splunk and identify possible web shell upload and command execution through Apache logs.

## Tools Used
- Splunk
- TheHive
- Apache Access Logs

## Steps Performed

### 1. Access Splunk
- Opened Splunk in Firefox using `http://localhost:8000`.
- Navigated to **Search & Reporting**.
- Selected the time range as **All time**.
- Used the following query to view events:

index=syntrix

### 2. Analyze Apache Access Logs
Reviewed the following log sources:
- `/var/log/apache2/access.log`
- `/var/log/apache2/error.log`

Focused on POST requests using:

index=syntrix source="/var/log/apache2/access.log" "POST"

Found a suspicious POST request from `13.203.202.168` to:

/codebase/handler.php

The server returned **200 OK**.

### 3. Identify Web Shell Activity
Reviewed nearby events and found a GET request to:

/img/bingo.php?cmd=whoami

This was suspicious because:
- `bingo.php` was located inside the `/img/` directory.
- The `cmd=whoami` parameter suggested remote command execution.
- The server returned `200 OK`, indicating a successful response.

Searched for additional commands using:

index=syntrix source="/var/log/apache2/access.log" "cmd"

Found other commands that appeared to be used to gather information about the server.

### 4. Create an Incident in TheHive
- Opened TheHive at `http://localhost:9000`.
- Created a new empty case.

**Case Details:**
- Title: Suspicious Web Activity Suggesting Web Shell Upload and Execution
- Severity: High
- TLP: Amber
- PAP: Amber
- Tags: `webshell`, `file-upload-abuse`, `apache`, `command-execution`, `php`, `intrusion`

Added a description explaining the suspicious file upload and possible web shell execution.and also add observables and tasks.

