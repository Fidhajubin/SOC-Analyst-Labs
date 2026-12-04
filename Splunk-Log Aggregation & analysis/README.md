# Splunk Forwarder Configuration – Windows & Linux

## Objective
Configure Splunk Universal Forwarders on Windows and Linux machines to send logs to a central Splunk Enterprise server for monitoring and analysis.

## Step 1: Configure Splunk Receiving

1. Open Splunk Enterprise on **SERVER01**.
2. Navigate to **Settings → Forwarding and Receiving**.
3. Under Configure Receiving, click **Add New**.
4. Enter port `9997` and click Save.

### Configure Windows Firewall

1. Open Windows Firewall settings.
2. Go to **Inbound Rules → New Rule**.
3. Select **Port**.
4. Choose TCP and enter port `9997`.
5. Select **Allow the connection**.
6. Enable all profiles.
7. Name the rule `Splunk Forwarder`.

## Step 2: Install Splunk Forwarder on DC01

1. Connect to DC01 using Remote Desktop (RDP).
2. Open the Tools folder and run the Splunk Forwarder installer.
3. Accept the license agreement.
4. Select **An on-premises Splunk Enterprise instance**.
5. Choose Customize Options and keep the default installation location.
6. Select **Local System** as the installation account.
7. Enable:
   - Security Logs
   - AD Monitoring
8. Create the Splunk administrator username and password.
9. Leave Deployment Server information empty.
10. Under Receiving Indexer, enter the SERVER01 IP address and port `9997`.

### Verify Windows Logs

Open Splunk Enterprise on SERVER01 and navigate to **Search & Reporting**.

Run the following search:index=* host=DC01

Set the time range to **All time**.

If events appear, the Windows forwarder is successfully sending logs to Splunk.

## Step 3: Install Splunk Forwarder on LINUX01

Connect to the Linux server using PuTTY and SSH.

### Create a Splunk User

sudo useradd -m splunk

### Set the Installation Directory

export SPLUNK_HOME="/opt/splunkforwarder"

Create the directory:sudo mkdir $SPL
