
# Splunk Forwarder Configuration – Windows & Linux

## Objective
Configure Splunk Forwarders on Windows and Linux machines to send logs to a central Splunk Enterprise server (SERVER01).

## Step 1 – Configure Splunk Receiver on SERVER01

1. Open Splunk Enterprise.
2. Navigate to **Settings → Forwarding and Receiving**.
3. Under Configure Receiving, click **Add New**.
4. Enter port `9997` and click Save.
5. Open Windows Firewall and create a new inbound rule:
   - Type: Port
   - Protocol: TCP
   - Port: 9997
   - Action: Allow the connection
   - Profiles: All
   - Name: Splunk Forwarder

## Step 2 – Install Splunk Forwarder on DC01

1. Connect to DC01 using RDP with the provided Domain Admin credentials.
2. Open the Tools folder and launch the Splunk Forwarder installer.
3. Accept the license agreement.
4. Select **An on-premises Splunk Enterprise instance** and click Customize Options.
5. Keep the default installation location and SSL settings.
6. Select **Local System** as the installation account.
7. Select **Security Logs** and enable **AD Monitoring**.
8. Create the Splunk administrator username and password.
9. Leave Deployment Server information empty.
10. Under Receiving Indexer, enter:
    - Server IP: SERVER01 IP address
    - Port: `9997`
11. Complete the installation.

### Verify Windows Logs

Return to SERVER01 and open **Search & Reporting** in Splunk.

Run the following search:
index=* host=DC01

Set the time range to **All time**.

If events appear, the Windows Forwarder is successfully sending logs to Splunk.

## Step 3 – Install Splunk Forwarder on LINUX01

Connect to LINUX01 using PuTTY and SSH.

**1. Create a Splunk user:**

sudo useradd -m splunk

**2. Set the installation directory:**

export SPLUNK_HOME="/opt/splunkforwarder"

**3. Create the installation folder:**

sudo mkdir $SPLUNK_HOME

**4. Install Splunk Forwarder:**

sudo dpkg -i splunkforwarder-9.0.4-de405f4a7979-linux-2.6-amd64.deb

**5. Set folder ownership:**

sudo chown splunk:splunk $SPLUNK_HOME -R

**6. Move to the Splunk bin directory:**

cd $SPLUNK_HOME/bin

**7. Start Splunk Forwarder:**

sudo ./splunk start --accept-license

Create an administrator username and password when prompted.

**8. Configure the forwarding server:**

sudo ./splunk add forward-server 172.31.115.110:9997

Enter the administrator credentials when prompted.

**9. Configure the log file to monitor:**

sudo ./splunk add monitor /var/log/auth.log

**10. Restart Splunk Forwarder:**

sudo ./splunk restart

## Step 4 – Verify Linux Logs in Splunk

Return to SERVER01 and open Splunk Search & Reporting.

Run the search:index=* host=ip-172-31-115-111

Set the time range to **All time**.

If events appear, Linux logs are successfully reaching the Splunk server.

## Result

Successfully configured Splunk Forwarders on DC01 and LINUX01 and connected them to SERVER01.

Both Windows Security Logs and Linux authentication logs are now being forwarded to the central Splunk server for monitoring and analysis.
