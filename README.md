# Bluemoon-Vulnerbility-Hub
🌙 BlueMoon: 2021 — A Deep Walkthrough (From Zero to Root)
Author: Amandogra  
Category: Cybersecurity / Ethical Hacking / CTF Walkthrough
---
🎯 Lab Goal
Imagine standing outside a house at night with no keys, no map, and no hints—except the house is intentionally vulnerable because it's a training lab. BlueMoon: 2021 is a beginner-friendly vulnerable VM designed to teach how attackers think and how defenders should patch weak points.
Classic Pentesting Objectives:
Find the target machine IP
Enumerate services (open ports)
Discover hidden web content
Extract credentials
Log in to the system
Escalate privileges (`user` $\rightarrow$ `root`)
Capture flags
---
🔍 Step 1 — Finding the Machine on the Network
When a vulnerable VM runs in VirtualBox or VMware, it joins your local network like any other device. To discover its IP address, use `netdiscover` (or `arp-scan`) to send ARP requests across the LAN:
```bash
netdiscover
```
Behind the scenes: Every active machine replies with its IP and MAC address.
Target IP Discovered: `192.168.100.81`
---
🚪 Step 2 — Recon with Nmap
Once the IP is identified, scan the target to discover which ports and services are open and listening:
```bash
nmap 192.168.100.81
```
Open Ports Discovered:
HTTP: Web server running
FTP: File Transfer Protocol
SSH (Port 22): Remote shell access
---
🌐 Step 3 — Visiting the Website
Opening `http://192.168.100.81` in a web browser displays a simple, seemingly empty page with no login forms or obvious links.
> **Pentesting Rule:** Just because content isn't immediately visible on the front page doesn't mean hidden directories don't exist.
---
📂 Step 4 — Finding Hidden Web Paths
Use Gobuster to perform directory brute-forcing against common wordlists to uncover hidden folders:
```bash
gobuster dir -u http://192.168.100.81 -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```
Discovered Directory: `/hidden_text`
Clicking on "Thank You" inside this directory reveals a hidden QR code.
---
📱 Step 5 — Decoding the QR Code
A QR code on a CTF machine is a classic form of information disclosure—smuggling clues in plain sight. Decoding the QR code with an online reader provides a clue pointing toward the open FTP service.
---
📁 Step 6 — FTP Enumeration & Login
FTP is frequently misconfigured with anonymous login enabled or sensitive files left exposed. Connect to the target via FTP:
```bash
ftp 192.168.100.81
```
List the directory contents and download the exposed files:
```ftp
ls
get information.txt
get p_lists.txt
```
Inspect the downloaded files locally:
```bash
cat information.txt
cat p_lists.txt
```
Findings:
Username: `robin`
Password List: `p_lists.txt` contains potential passwords.
---
🔐 Step 7 — Attacking SSH
With a valid username (`robin`) and a leaked password list (`p_lists.txt`), use Metasploit's SSH login scanner to perform targeted credential spraying against Port 22:
```bash
msfconsole
search ssh_login
```
Configure `RHOSTS` (`192.168.100.81`), `USERNAME` (`robin`), and `PASS_FILE` (`p_lists.txt`) to brute-force and recover the valid password for `robin`.
---
💻 Step 8 — Logging in as `robin`
Use the recovered credentials to establish an interactive SSH shell session:
```bash
ssh robin@192.168.100.81
```
---
🚩 Step 9 — Capturing the First Flag
Once logged in as `robin`:
List the files in the home directory to locate and capture the first user flag.
Explore the `project` directory to discover an executable script named `feedback.sh`.
---
⬆️ Step 10 — Horizontal Privilege Escalation (`robin` $\rightarrow$ `jerry`)
Check what commands `robin` is permitted to run with elevated or alternate user privileges:
```bash
sudo -l
```
Finding: `robin` can execute `feedback.sh` as the user `jerry` without a password.
Run the script as `jerry` to pivot horizontally:
```bash
sudo -u jerry ./feedback.sh
```
Once operating as `jerry`, explore their directories to capture the second flag.
---
👑 Step 11 — Vertical Privilege Escalation (`jerry` $\rightarrow$ `root`)
Check `jerry`'s user identity and group memberships:
```bash
id
```
Finding: `jerry` is a member of the `docker` group.
Behind the scenes: Any user with permission to run Docker containers can mount the host machine's root filesystem (`/`) into a container and use `chroot` to gain full root access over the host OS.
Execute the Docker privilege escalation one-liner:
```bash
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```
You now have a root shell on the host machine and can capture the final root flag.
---
🔗 Final Attack Chain Summary
Network Discovery: Find target IP (`192.168.100.81`) via ARP scanning (`netdiscover`).
Port Scanning: Discover HTTP, FTP, and SSH services (`nmap`).
Directory Brute-Forcing: Uncover `/hidden_text` (`gobuster`).
Clue Decoding: Decode the QR code to get an FTP lead.
FTP Enumeration: Download `information.txt` and `p_lists.txt` to get username `robin` and passwords.
SSH Brute-Force: Crack `robin`'s SSH password via Metasploit (`ssh_login`).
Horizontal Escalation: Run `sudo -u jerry ./feedback.sh` via `sudo -l` permissions.
Root Escalation: Abuse `docker` group membership to mount `/` and `chroot` into a root shell.
---
🛡️ Key Security Takeaways
Restrict Anonymous FTP: Never leave sensitive files, usernames, or password lists on public or anonymous FTP servers.
Enforce Strong SSH Controls: Use SSH key-based authentication and rate-limiting (e.g., Fail2Ban) to prevent brute-force attacks.
Audit `sudo` Permissions: Follow the principle of least privilege when configuring `/etc/sudoers`.
Secure Docker Access: Treat membership in the `docker` group as equivalent to granting unrestricted `root` access.
