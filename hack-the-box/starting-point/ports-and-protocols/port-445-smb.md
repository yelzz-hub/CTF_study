# 🗂️ Port 445 — SMB (Server Message Block)


## 📖 Overview

**SMB (Server Message Block)**—also known as **CIFS**—is a network file-sharing protocol primarily used by **Windows** (and **Samba** on Linux) to share files, printers, and Inter-Process Communication (`IPC`) over a network:
* **Port 139 (NetBIOS over TCP/IP):** Legacy SMBv1 running on top of a NetBIOS session layer.
* **Port 445 (Direct Host SMB):** Modern SMB (SMBv2/SMBv3) running directly over TCP without NetBIOS.

---

## ⚠️ Security Risks

* **Anonymous / Null Session Shares:** Misconfigured custom shares (e.g., `WorkShares` in the Dancing lab) often lack Access Control Lists (ACLs), allowing unauthenticated users to browse and download files.
* **User & System Enumeration:** Anonymous connections to `IPC$` can leak valid Windows usernames, groups, and password policies.
* **Critical RCE Vulnerabilities:** Legacy or unpatched SMB implementations (such as SMBv1) are susceptible to kernel-level Remote Code Execution without authentication.
* **SMB Relay Attacks:** Attackers on a local network can intercept NTLMv2 authentication requests and relay them to other hosts to compromise accounts.

---

## 🛠️ Enumeration & Exploitation

### 1. Nmap Enumeration
Check Port 445 status, OS version, and SMB signing configuration:
```bash
nmap -sV -sC -p 445 <TARGET_IP>
```

### 2. List Available Shares (`smbclient`)
Use `-L` (list) and `-N` (no password) to enumerate shared directories anonymously:
```bash
smbclient -L //<TARGET_IP>/ -N
```

### 3. Connect to a Specific Share
```bash
smbclient //<TARGET_IP>/<SHARE_NAME> -N
```
*(Example from Dancing: `smbclient //10.129.157.233/WorkShares -N`)*

### 4. Essential SMB Commands (`smb: \>`)
* `ls` / `dir` — List files and subdirectories.
* `cd <dir>` — Change directory.
* `get <file>` — Download a single file locally.
* `mget *` — Download all files in the current directory.
* `put <file>` — Upload a file to the share (if write permissions exist).
* `exit` / `quit` — Close the SMB session.

---

## 🌍 Real-World Incidents

1. **WannaCry Ransomware & EternalBlue (2017):** Using the leaked **EternalBlue (MS17-010)** exploit targeting **SMBv1 (Port 445)**, WannaCry automatically infected over **200,000 Windows systems across 150 countries**, crippling the UK's National Health Service (NHS), FedEx, and global telecoms.
2. **Publicly Exposed SMB Shares:** Misconfigured firewalls frequently expose Port 445 to the public internet, allowing attackers using search engines like **Shodan** to access corporate shares anonymously and exfiltrate sensitive contracts and backups.

---

## 🛡️ Remediation

* **Block External Access:** Block inbound traffic to Ports 139 and 445 at the perimeter firewall; restrict SMB exclusively to internal networks or encrypted VPNs.
* **Disable SMBv1:** Permanently disable legacy **SMBv1** and enforce **SMBv3** with SMB signing and encryption enabled.
* **Enforce Strict ACLs:** Disable anonymous/guest access on all shares and apply least-privilege permissions.
* **Patch Systems Promptly:** Keep operating systems updated against critical SMB vulnerabilities like EternalBlue and SMBGhost (`CVE-2020-0796`).
