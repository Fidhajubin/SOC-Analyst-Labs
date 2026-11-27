# SOC-1: Linux Essentials(INE LAB)

## 1. Overview

This lab focuses on Linux system administration, security monitoring, user management, process investigation, log analysis, and persistence detection.

The objective is to understand how Linux systems work and how SOC analysts can investigate suspicious activities using Linux commands and log files.

## 2. Objectives

- Understand Linux users and groups.
- Investigate password and authentication policies.
- Monitor running processes and services.
- Identify scheduled tasks and persistence mechanisms.
- Analyze authentication and system logs.
- Investigate Apache web server logs.
- Identify suspicious files and binaries.
- Inspect SSH configuration and authorized keys.

## 3. Tools Used

- Kali Linux / Linux Terminal
- Bash Shell
- systemctl
- journalctl
- grep
- find
- Apache
- SSH

## 4. User and Account Management

### Identify Linux Users

cat /etc/passwd

Displays all user accounts on the system.

cat /etc/shadow

Displays password hash and account information. Root privileges are required.

grep "username" /etc/passwd

Searches for a specific user:grep "username" /etc/shadow

Checks password and account status for a specific user.

### Identify Linux Groups

cat /etc/group-Displays all groups on the system.

id-Displays the current user's UID, GID, and group memberships.

groups-Displays groups associated with the current user.

groups username-Displays groups associated with a specific user.

### Important Linux User Types

- Root User – Has full system privileges.
- Local User – Regular user account.
- System User – Used by system services and applications.

### Important Groups

- sudo – Allows administrative commands.
- adm – Provides access to certain system logs.
- root – Administrative group.

## 5. Password and Authentication Policies

### Check Login Definitions

cat /etc/login.defs - Displays system-wide password and account policies.

### Check PAM Password Configuration

cat /etc/pam.d/common-password - Displays password authentication configuration.

### Why Is This Important?

Weak password policies can increase the risk of brute-force attacks, password guessing, and unauthorized access.

## 6. Process Investigation

### List Running Processes

ps aux - Displays all running processes.

### Investigate a Specific Process

ps -p PID -o pid,ppid,user,cmd

Displays process ID, parent process ID, username, and command.

Replace `PID` with the actual process ID.

### Check Executable Path

readlink -f /proc/PID/exe

Displays the executable path of a process.

### Search for a Specific Process

ps aux | grep -i process_name

Searches for a process by name.

### Why Is This Important?

Process investigation helps identify suspicious applications, unauthorized processes, and unusual system activity.

## 7. Service Investigation

### List Running Services

systemctl list-units --type=service --state=running

Displays currently running services.

### Check a Specific Service

systemctl status service_name

Displays the status and details of a service.

### Why Is This Important?

Attackers may abuse malicious or unauthorized services to maintain persistence on Linux systems.

## 8. Cron Job Investigation

Cron jobs allow commands to execute automatically at scheduled times.

### Check System Cron Jobs

cd /etc/cron.d/ - Navigates to the system cron directory.

### Check Current User Cron Jobs

crontab -l - Lists cron jobs for the current user.

### Why Is This Important?

Attackers may use cron jobs to execute malicious scripts automatically and maintain persistence after system reboots.

## 9. Linux Authentication Log Investigation

Authentication logs contain information about login attempts, SSH connections, and sudo activity.

### View Recent Authentication Logs

sudo tail -n 100 /var/log/auth.log

Displays the last 100 authentication log entries.

### Identify Failed Login Attempts

sudo grep -i "Failed" /var/log/auth.log | tail -n 50

Searches for failed authentication activities.

### Identify Failed Attempts for a Specific User

sudo grep -i "Failed .* John" /var/log/auth.log | tail -n 50

Searches failed authentication events associated with John.

### Check Sudo Activity

sudo grep -i "sudo" /var/log/auth.log | tail -n 50

Displays recent sudo-related activities.

### Monitor Authentication Logs in Real Time

sudo tail -f /var/log/auth.log

Continuously monitors new authentication log entries.

## 10. System Log Investigation

### Using journalctl

sudo journalctl - Displays systemd journal logs.

sudo journalctl -u ssh - Displays SSH service logs.

sudo journalctl -b - Displays logs from the current boot.

### Check Syslog

cat /var/log/syslog - Displays general system logs.

### Why Is This Important?

System logs help investigate service failures, system errors, authentication activity, and suspicious system behavior.

## 11. Apache Log Investigation

Apache logs record incoming HTTP requests and server-side errors.

### Locate Apache Log Files

ls -la /var/log/apache2/

Displays available Apache log files.

### Important Apache Log Files

- access.log – Records incoming HTTP requests.
- error.log – Records server-side errors.
- access.log.1 – Previous rotated access log.
- other_vhosts_access.log – Records virtual host requests.

### View Recent Access Logs

sudo tail -n 50 /var/log/apache2/access.log

Displays the last 50 access log entries.

### View Apache Error Logs

sudo tail -n 20 /var/log/apache2/error.log

Displays recent Apache errors.

## 12. Suspicious File Investigation

### Find Files Without Owners

sudo find / -xdev -nouser -o -nogroup 2>/dev/null | head -n 50

Identifies files without valid user or group ownership.

### Find Executables in Temporary Directories

sudo find /tmp /var/tmp /dev/shm -type f -perm /111 -ls 2>/dev/null

Searches for executable files in temporary directories.

### Find SUID Binaries

sudo find / -xdev -perm -4000 -type f -ls 2>/dev/null | head -n 100

Lists files with the SUID permission bit.

### Find Recently Modified Files

sudo find /etc /var /tmp /dev/shm -type f -mtime -3 -ls 2>/dev/null | head -n 100

Identifies files modified within the last three days.

### Why Is This Important?

These commands help identify suspicious executables, unauthorized file modifications, and possible privilege escalation opportunities.


## 14. SSH Investigation

SSH is commonly used for secure remote access to Linux systems.

### Check Authorized SSH Keys

sudo cat /home/username/.ssh/authorized_keys 2>/dev/null

Displays authorized public keys for a user.

### Check SSH Configuration

sudo cat /etc/ssh/sshd_config

Displays SSH server configuration.

Weak SSH configurations and unauthorized public keys may allow attackers to gain or maintain remote access.

## 15. Important Linux Log Files

| Log File | Purpose |
|---|---|
| `/var/log/auth.log` | Authentication and login activity |
| `/var/log/syslog` | General system events |
| `/var/log/kern.log` | Kernel-related events |
| `/var/log/apache2/access.log` | Apache HTTP requests |
| `/var/log/apache2/error.log` | Apache server errors |
| `/var/log/faillog` | Failed login tracking, if configured |

## 16. Additional Linux Commands

| Command | Description |
|---|---|
| `whoami` | Displays current username |
| `id` | Displays user and group IDs |
| `hostname` | Displays system hostname |
| `uname -a` | Displays kernel and system information |
| `pwd` | Displays current directory |
| `ls -la` | Lists files including hidden files |
| `cd` | Changes directory |
| `cat` | Displays file contents |
| `less` | Reads files page by page |
| `grep` | Searches for specific text |
| `find` | Searches for files and directories |
| `head` | Displays the beginning of a file |
| `tail` | Displays the end of a file |
| `chmod` | Changes file permissions |
| `chown` | Changes file ownership |
| `sudo` | Executes commands with elevated privileges |
| `history` | Displays previously executed commands |
| `df -h` | Displays disk space usage |
| `free -h` | Displays memory usage |
| `uptime` | Displays system uptime |
| `ss -tulnp` | Displays listening network ports |

## 17. Learning Outcomes

- Learned Linux user and group management.
- Understood password and authentication policies.
- Practiced process and service investigation.
- Learned how to investigate cron jobs and persistence.
- Analyzed authentication and system logs.
- Investigated Apache access and error logs.
- Identified suspicious files and SUID binaries.
- Explored SSH configurations and authorized keys.
- Practiced essential Linux commands for SOC investigations.

## 18. Conclusion

This lab provided practical knowledge of Linux system administration and security monitoring. I learned how to investigate users, processes, services, cron jobs, authentication logs, Apache logs, and persistence mechanisms.

These skills are important for SOC analysts to identify suspicious activities, investigate security incidents, and monitor Linux systems effectively.
