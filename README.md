# Networking Ports, Attacks, and Terminology Reference

This document organizes **important ports, common attacks, and security terminology** extracted from CompTIA study guides. It is designed as a quick reference for practitioners, students, and security professionals.

---

## 🔌 Important Ports

| Service / Protocol | Port(s) | Brief Explanation |
|--------------------|---------|-------------------|
| **FTP (File Transfer Protocol)** | 20/21 | Transfers files between systems, insecure by default (plaintext). |
| **SFTP (Secure FTP)** | 22 | FTP over SSH, encrypts commands and data. |
| **SSH (Secure Shell)** | 22 | Secure remote login and command execution. |
| **Telnet** | 23 | Insecure remote login (plaintext); rarely used. |
| **SMTP (Simple Mail Transfer Protocol)** | 25 | Sends email between servers. |
| **DNS (Domain Name System)** | 53 | Resolves domain names to IP addresses. |
| **DHCP (Dynamic Host Configuration Protocol)** | 67/68 | Automatically assigns IPs and config info to clients. |
| **TFTP (Trivial File Transfer Protocol)** | 69 | Simple file transfer, often used in PXE booting, insecure. |
| **HTTP** | 80 | Standard web traffic (plaintext). |
| **NTP (Network Time Protocol)** | 123 | Synchronizes system clocks. |
| **SNMP (Simple Network Management Protocol)** | 161/162 | Monitors and manages network devices. |
| **LDAP (Lightweight Directory Access Protocol)** | 389 | Directory services (user, system, object lookup). |
| **HTTPS** | 443 | Secure web traffic (TLS encrypted). |
| **SMB (Server Message Block)** | 445 | File and printer sharing over a network. |
| **Syslog** | 514 | Standard for system log forwarding. |
| **SMTPS (Secure SMTP)** | 587 | Email sending with TLS/SSL. |
| **LDAPS (LDAP over SSL)** | 636 | Encrypted LDAP communications. |
| **SQL Server** | 1433 | Microsoft SQL database connections. |
| **RDP (Remote Desktop Protocol)** | 3389 | Remote desktop access to Windows systems. |
| **SIP (Session Initiation Protocol)** | 5060/5061 | VoIP and video call signaling. |

---

## 🛡️ Attacks & Terminology

Below is a categorized list of common attacks and terms with brief explanations.

### 1. **Network Attacks**
- **DoS/DDoS (Denial of Service)**: Overwhelming a system/service to make it unavailable. Includes amplification and reflection attacks.
- **VLAN Hopping**: Exploiting misconfigured VLANs to gain access to traffic of another VLAN.
- **MAC Flooding**: Overloading a switch’s MAC table, causing it to fail open and broadcast traffic.
- **ARP Poisoning**: Spoofing ARP messages to redirect traffic.
- **DNS Poisoning**: Inserting false DNS records to redirect traffic to malicious sites.
- **Rogue Devices/Services**: Unauthorized DHCP servers, APs, or hardware placed on a network.
- **Evil Twin Attack**: Rogue wireless AP mimicking a legitimate one to intercept traffic.
- **On-Path Attack (MITM)**: Intercepting and potentially altering communication between two parties.

### 2. **Malware & Exploits**
- **Malware Types**: Ransomware, trojan, worm, spyware, virus, rootkit, keylogger, logic bomb, bloatware.
- **Memory Injection**: Injecting malicious code into a process’s memory space.
- **Buffer Overflow**: Forcing a program to write beyond memory boundaries.
- **Race Conditions (TOC/TOU)**: Exploiting timing mismatches in system processes.
- **SQL Injection (SQLi)**: Inserting malicious SQL queries into inputs.
- **Cross-Site Scripting (XSS)**: Injecting malicious scripts into web apps.
- **Directory Traversal**: Manipulating paths to access restricted directories/files.
- **Remote Code Execution (RCE)**: Gaining remote execution capability via software flaws.
- **Privilege Escalation**: Gaining higher privileges than intended.
- **Session Hijacking**: Taking over an authenticated session.

### 3. **Web & Application Attacks**
- **Cross-Site Request Forgery (CSRF)**: Trick a user’s browser into performing unauthorized actions.
- **Command Injection**: Injecting OS/system commands via vulnerable input fields.
- **Server-Side Request Forgery (SSRF)**: Forcing server to make requests to unintended destinations.
- **Insecure Direct Object Reference (IDOR)**: Manipulating input to access unauthorized resources.
- **API Abuse**: Exploiting poor API controls for unauthorized actions.
- **JWT Manipulation**: Forging or modifying JSON Web Tokens.
- **Deserialization Attack**: Inserting malicious objects into serialized data streams.

### 4. **Social Engineering & Human Attacks**
- **Phishing**: Deceptive emails to steal data/credentials.
- **Spear Phishing / Whaling**: Targeted phishing aimed at individuals or executives.
- **Smishing/Vishing**: Phishing via SMS or phone calls.
- **Dumpster Diving**: Retrieving sensitive info from trash.
- **Shoulder Surfing**: Observing user credentials or activity.
- **Tailgating**: Unauthorized person follows authorized user.
- **Impersonation/Pretexting**: Pretending to be someone else to trick victims.
- **Business Email Compromise (BEC)**: Fraudulent emails targeting financial transfers.

### 5. **Cloud & Virtualization Attacks**
- **VM Escape**: Breaking out of a VM to the host.
- **Container Escape**: Breaking isolation to compromise host/container runtime.
- **Cloud Metadata Attack**: Exploiting access to cloud instance metadata services.
- **Exposed Storage Buckets**: Misconfigured cloud storage (e.g., public S3).
- **IAM Misconfiguration**: Excessive permissions leading to exploitation.

### 6. **Cryptographic Attacks**
- **Downgrade Attack**: Forcing weaker cryptographic protocols.
- **Collision Attack**: Two inputs producing the same hash output.
- **Birthday Attack**: Exploiting probability of hash collisions.
- **Pass-the-Hash/Ticket/Token**: Using captured authentication tokens to impersonate.
- **Kerberos Attacks**: Exploiting weaknesses in Kerberos authentication.

### 7. **Mobile & Wireless Attacks**
- **Jailbreaking/Rooting**: Removing OS restrictions on devices.
- **Permission Abuse**: Exploiting excessive mobile app permissions.
- **WPS PIN Attack**: Brute forcing Wi-Fi Protected Setup pins.
- **Wardriving**: Scanning for Wi-Fi networks from a moving vehicle.
- **Deauthentication Attack**: Forcing wireless clients offline to capture handshakes.
- **Bluejacking / Bluetooth Spamming**: Sending unsolicited messages over Bluetooth.
- **NFC Attacks**: Exploiting Near-Field Communication protocols.

### 8. **Other Attacks & Techniques**
- **Supply Chain Attack**: Compromise via third-party updates or vendors.
- **Zero-Day Exploits**: Exploiting previously unknown vulnerabilities.
- **Persistence Mechanisms**: Methods attackers use to maintain access (reverse shells, scheduled tasks, backdoors).
- **Lateral Movement**: Moving through a network post-compromise.
- **Data Exfiltration**: Stealing data covertly via DNS, HTTPS, ICMP, etc.
- **Log Tampering**: Modifying/deleting logs to hide tracks.
- **Protocol Fuzzing**: Sending malformed inputs to find vulnerabilities.
- **AI Attacks**: Prompt injection or model manipulation in ML/AI systems.
- **OT Attacks**: Exploiting operational technology protocols (Modbus, CAN bus).

---

## 📌 Quick Summary
- Memorize **common ports** and their security implications.
- Understand **attack categories** (network, malware, social engineering, cloud, crypto, wireless).
- Be able to **map terminology to real-world examples**.
- These are foundational for **incident response, pentesting, and defensive security work**.
