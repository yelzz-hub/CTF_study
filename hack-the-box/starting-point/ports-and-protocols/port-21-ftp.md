# 📁 Port 21 — FTP (File Transfer Protocol)


## 📖 Overview

**FTP (File Transfer Protocol)** is a standard TCP/IP protocol used to transfer files between a client and a server over two channels:
* **Port 21 (Control):** Handles commands (`USER`, `PASS`, `LIST`, `RETR`) and status responses (`230 Login successful`).
* **Port 20 / Ephemeral Port (Data):** Transfers actual file contents using Active or Passive mode.

---

## ⚠️ Security Risks

* **Anonymous Login:** Servers often allow unauthenticated access via the `anonymous` or `ftp` username with a blank password, exposing sensitive files.
* **Cleartext Traffic:** Credentials and files are transmitted unencrypted, making them vulnerable to packet sniffing.
* **Misconfigured Write Permissions:** Allowing anonymous `put` uploads enables attackers to plant malicious web shells if the FTP folder is web-accessible.

---

## 🛠️ Enumeration & Exploitation

### 1. Nmap Enumeration
Identify the FTP service version and run default NSE scripts (including `ftp-anon`):
```bash
nmap -sV -sC -p 21 <TARGET_IP>
```

### 2. Connect & Test Anonymous Access
```bash
ftp <TARGET_IP>
```
* **Name:** `anonymous`
* **Password:** *(leave blank and press `Enter`)*

### 3. Essential FTP Commands (`ftp>`)
* `ls` / `dir` — List remote files and directories.
* `cd <dir>` — Change directory.
* `binary` — Set transfer mode to binary (prevents corruption when downloading `.zip` or `.exe` files).
* `get <file>` — Download a file to your local machine.
* `put <file>` — Upload a local file to the server.
* `bye` / `exit` — Close the FTP session.

---

## 🌍 Real-World Incidents

1. **Medical & Financial Data Leaks (FBI Flash Alert):** The FBI issued warnings after discovering hundreds of healthcare and financial FTP servers exposing millions of patient records and tax documents via misconfigured **Anonymous FTP**.
2. **`vsFTPd 2.3.4` Backdoor (2011):** A compromised version of `vsFTPd 2.3.4` contained a backdoor triggered by logging in with a username ending in `:)` (smiley face), opening a passwordless root shell on **Port 6200**.

---

## 🛡️ Remediation

* **Disable Anonymous Access:** Set `anonymous_enable=NO` in the configuration file (e.g., `/etc/vsftpd.conf`).
* **Enforce Encryption:** Replace standard FTP with **SFTP** (Port 22) or **FTPS** to encrypt credentials and file transfers.
* **Isolate Directories:** Enforce a **chroot jail** to restrict users to their designated home directories.
