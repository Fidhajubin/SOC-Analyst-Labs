# Network Traffic Analysis – Havoc C2

## Objective
To analyze network traffic and identify suspicious Command and Control (C2) activity using Wireshark.

## Tools Used
- Windows
- Wireshark
- VirusTotal
- CyberChef

## Steps Performed

**Step 1: Open the PCAP File**

Opened Wireshark and loaded the `mal01.pcapng` file from the Desktop.

**Step 2: Filter HTTP Traffic**

Used the following filter:http

Found a suspicious request to download `checkmate.exe` from `10.0.0.155`.

**Step 3: Analyze HTTP Traffic**

Followed the HTTP Stream and observed suspicious communication using PowerShell and a Python HTTP server.

**Step 4: Check the Executable File**

Exported `checkmate.exe` from Wireshark.

Calculated its MD5 hash using PowerShell:

cd Desktop
Get-FileHash -Algorithm MD5 checkmate.exe

Searched the hash on VirusTotal, but no results were found.

**Step 5: Identify C2 Communication**

Applied the following filter:http && ip.addr==10.0.0.155 && ip.addr==10.0.0.156

Used Wireshark I/O Graphs and noticed communication occurring approximately every 2 seconds.

**Step 6: Identify Havoc C2**

Inspected the first HTTP POST request and found the magic bytes:

deadbeef

Identified the C2 framework as Havoc C2.

**Step 7: Extract Encryption Details**

Extracted the AES key and IV from the packet data.

Used these values to analyze the encrypted communication.

**Step 8: Decrypt the Traffic**

Opened CyberChef and selected AES Decrypt.

Entered the AES key and IV, selected CTR mode, and removed the first 20 bytes from the input.

Successfully decrypted the traffic and found the output of the `whoami /all` command.

## Result

Successfully identified Havoc C2 communication, extracted encryption details, and decrypted network traffic to identify attacker activity.

## What I Learned

- How to analyze PCAP files using Wireshark.
- How to identify suspicious HTTP traffic.
- How to recognize C2 communication.
- How to identify Havoc C2 using magic bytes.
- How to extract AES key and IV.
- How to decrypt network traffic using CyberChef.
