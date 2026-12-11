# 🔌 Port 23 — Telnet (Teletype Network)


## 📖 Overview

**Telnet (Teletype Network)** is a legacy network protocol (developed in 1969) used to remotely access and manage computers or network devices via a text-based **Command Line Interface (CLI)**. Commands typed locally are executed directly on the remote host.

---

## ⚠️ Security Risks

* **Cleartext Traffic:** All session data—including usernames, passwords, and executed commands—is transmitted in plain text, making credentials easy to capture via packet sniffing (e.g., Wireshark).
* **Default or Passwordless Credentials:** Legacy or misconfigured devices frequently leave administrative accounts (`root` or `admin`) enabled without a password or with factory-default credentials.

---

## 🛠️ Enumeration & Exploitation

### 1. Nmap Enumeration
Check if Port 23 is open and grab the target's OS/service banner:
```bash
nmap -sV -p 23 <TARGET_IP>
```

### 2. Connect & Test Default Access
```bash
telnet <TARGET_IP> 23
```
* Test common administrative usernames (`root`, `admin`, `administrator`, `user`) with blank or default passwords.

---

## 🌍 Real-World Incidents

1. **Mirai Botnet (2016):** The Mirai malware scanned the internet for IoT devices (CCTV cameras, routers, DVRs) with **Port 23** exposed and factory-default credentials, hijacking hundreds of thousands of devices to launch massive DDoS attacks that took down major platforms like Twitter, Netflix, and GitHub.
2. **Legacy Enterprise & ICS/SCADA Systems:** Telnet remains common on older internal switches, network printers, and industrial control systems, allowing attackers to perform easy **lateral movement** once inside a local network.

---

## 🛡️ Remediation

* **Disable Telnet:** Shut down the Telnet daemon (`telnetd`) on all servers and network devices.
* **Migrate to SSH (Port 22):** Replace Telnet with **Secure Shell (SSH)** to ensure end-to-end encrypted remote administration.
* **Enforce Strong Authentication:** Eliminate passwordless root logins and change all factory-default credentials immediately.
