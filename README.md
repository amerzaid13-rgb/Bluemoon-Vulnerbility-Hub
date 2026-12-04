# 🌙 BlueMoon: 2021 — A Deep Walkthrough (From Zero to Root)

**Author:** MUHAMMAD AMER ZAID BIN OMAR 52215125040 
**Category:** CTF Walkthrough / Ethical Hacking / Penetration Testing

---

## 🎯 Lab Overview & Objectives
**BlueMoon: 2021** is a beginner-to-intermediate boot2root vulnerable virtual machine. The goal is to perform enumeration, exploit misconfigurations, escalate privileges locally, and capture all user and root flags.

## References
https://blog.razrsec.uk/vulnhub-bluemoon-walkthrough/
---

## 🔍 Step 1: Network Discovery (Finding the Target IP)
Before starting, check your attacker machine's network configuration using `ifconfig`:

![Kali IP Configuration](./691410905-15046377-c986-4ba2-b9e9-74bff5b6ff2d.jpg)

Next, perform an ARP ping scan across the local subnet to discover live hosts and find the target IP:

![Nmap Ping Sweep Command](./691410970-8356abf6-46a0-40ef-bb40-13a2782b0c92.png)
![Nmap Ping Sweep Results](./691410980-f06d365a-691a-44b0-b699-4d07dc45cfdf.png)

* **Target IP Discovered:** `192.168.100.77`

---

## 🚪 Step 2: Port Scanning (Reconnaissance)
Run an Nmap port scan against the target IP to discover running services and open ports:

![Nmap Port Scan Command](./691411004-effd4ea3-1240-4c1e-85ee-e3529963dcc5.png)
![Nmap Open Ports Output](./691411194-df417eff-9e59-4f52-87b6-f8c2a54ffbc1.png)

* **Open Ports:**
  * **Port 21:** FTP (`vsftpd 3.0.3`)
  * **Port 22:** SSH (`OpenSSH`)
  * **Port 80:** HTTP (`Apache`)

---

## 🌐 Step 3: Web Enumeration
Navigate to `http://192.168.100.77` in your browser to inspect the web application:

![Web Application Landing Page](./691411255-a1325ae6-7f6b-49cf-a687-140fd8f2bcfa.png)

Inspecting the HTML source code reveals hidden clues and asset references:

![HTML Source Code Inspection](./691411352-37a3589d-4ffa-477e-92a0-8c11a61e9c82.jpg)

Run Gobuster to discover hidden directories and files on the web server:

![Gobuster Common Wordlist Scan](./691411573-92ae5286-3b73-4ef6-9b5b-2a76430d2ad3.png)
![Gobuster Medium Wordlist Scan](./691411650-e41b27ee-1616-430c-ab2d-0b9255a8dc95.png)

Navigating to the discovered `/hidden_text` directory reveals a maintenance page with a hidden link:

![Hidden Text Web Directory](./691412465-0b98b222-32f0-4b38-b7c7-b15aaa430eac.png)

---

## 📱 Step 4: QR Code Decoding
Inside the web app, a hidden QR code is exposed:

![QR Code Discovery](./691412540-8cd9eec3-d51e-4698-a24a-fdcb9faedd5f.png)

Scanning and decoding the QR code reveals useful credentials and automation script hints:

![QR Code Decoded Output](./691412574-4c8694a0-3848-4045-bf42-8c1a82207760.png)

---

## 📁 Step 5: FTP Enumeration & File Retrieval
Connect to the FTP server on port 21 using the discovered username (`userftp`):

![FTP Connection and Login](./691412835-c2b9f797-23b6-4166-9266-b2be59e9879a.png)

List the directory contents on the FTP server:

![FTP Directory Listing](./691412878-1ced3cda-229e-4d4d-8974-59bc5ff68395.png)

Download `information.txt` and `p_lists.txt` to your local machine:

![Downloading FTP Files](./691412932-e552ce86-b3a2-4ced-8fa9-67b4619be7ab.png)

Inspect the contents of `information.txt` to gather the target system username (`robin`):

![Reading information.txt](./691412966-aadb94ad-064f-4b27-a3a7-db64e5bf8891.png)

---

## 🔑 Step 6: Attacking SSH via Metasploit
Launch `msfconsole`:

![Launching Metasploit Console](./691413037-8ecc5034-0064-48b6-a542-c5416f5a9048.png)

Search for the SSH login scanner module:

![Searching for SSH Login Module](./691413058-94e5fe89-645b-4ba7-94e1-7ad94286b661.png)

Configure the module options (`RHOSTS`, `USERNAME`, and `PASS_FILE`) and run the brute-force attack:

![Configuring and Running SSH Brute-Force](./691414524-5bb1db0a-33cb-4512-9a25-f73013aa6013.png)

* **Recovered Credentials:** `robin : k4rv3ndh4nh4ck3r`

---

## 💻 Step 7: SSH Login & First Flag Capture
Establish an SSH connection as user `robin`:

![SSH Login as Robin](./691414880-689db421-4b60-4e31-916d-ee9380eb5000.png)

List files in the home directory and read `user1.txt` to capture the first flag:

![Capturing User 1 Flag](./691414903-418d207a-dd3c-4a46-9f66-4904c736df7c.png)

* **User-1 Flag:** `Fl4g{u5er1r34ch3d5ucc355fully}`

---

## ⬆️ Step 8: Horizontal Privilege Escalation (`robin` $\rightarrow$ `jerry`)
Navigate to the `project` directory and inspect `feedback.sh`:

![Inspecting feedback.sh Script](./691414941-4ba09ffe-6d97-4118-bcb1-90d6e71fb7e3.png)

Check `robin`'s sudo privileges using `sudo -l`:

![Checking Sudo Privileges](./691414969-e76b8a6b-ec9d-400e-a121-38973d632e4d.png)

Run the vulnerable script as user `jerry` and inject `bash` into the prompt to spawn an interactive shell:

![Executing Script and Spawning Shell](./691415022-12390c93-715c-4bc1-a371-745e58db7856.png)

Navigate to `/home/jerry` and read `user2.txt` to capture the second flag:

![Capturing User 2 Flag](./691415091-13ad2c24-08f4-4d51-8dcc-2a0821c2fc30.png)

* **User-2 Flag:** `Fl4g{Y0ur34ch3du53r25uc355ful1y}`

---

## 👑 Step 9: Vertical Privilege Escalation (`jerry` $\rightarrow$ `root`)
Check current user group memberships using `id`:

![Checking User Groups](./691415120-579d9a8f-ac72-4c1d-9863-03d4f5641242.png)

Notice that `jerry` belongs to the `docker` group, which allows unprivileged container execution on the host:

![Docker Group Misconfiguration Analysis](./691415398-027d2a0a-c0dd-4e24-95d7-f0b4015ba926.png)

Execute the Docker privilege escalation command to mount the host root directory and spawn a root shell:

![Executing Docker Container Root Escalate](./691415414-e1d85be8-49f6-4514-9e95-08b8c31560c7.png)

Navigate to `/root`, list directory contents, and read `root.txt` to capture the final flag:

![Capturing Root Flag](./691410810-4a4cfd4e-67e9-4bd2-9773-a7d1e56af1a3.png)

* **Root Flag:** `Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`

---

## 🎉 Conclusion
Successfully completed the **BlueMoon: 2021** lab from zero access to root!
