# ⚡ Port 6379 — Redis (Remote Dictionary Server)


## 📖 Overview

**Redis (Remote Dictionary Server)** is an open-source, **in-memory key-value datastore** known for ultra-fast read/write speeds compared to traditional disk-based databases (e.g., MySQL, PostgreSQL). It is commonly used for:
* **Caching:** Storing frequent query results to reduce backend load.
* **Session Management:** Retaining active user authentication tokens.
* **Message Brokering:** Managing job queues across microservices.

---

## ⚠️ Security Risks

* **Unauthenticated Access:** Designed for trusted internal networks, Redis often runs without authentication (`requirepass` disabled) or IP restrictions, allowing anyone on Port 6379 to read, modify, or wipe all data (`FLUSHALL`).
* **Missed by Default Scans:** Because Port 6379 falls outside Nmap's top 1,000 ports, it is invisible unless a full-port scan (`-p-`) or targeted scan is executed.
* **Remote Code Execution (RCE):** Attackers with write access can abuse `CONFIG SET dir` to write an SSH public key to `/root/.ssh/authorized_keys` or drop a web shell into a web root for full system compromise.

---

## 🛠️ Enumeration & Exploitation

### 1. Nmap Enumeration
Run a targeted service and script scan on Port 6379 (or use `-p-` during full reconnaissance):
```bash
nmap -sV -sC -p 6379 <TARGET_IP>
```

### 2. Connect to Redis (`redis-cli`)
```bash
redis-cli -h <TARGET_IP>
```
*(If authentication is enabled, pass `-a <PASSWORD>` or run `AUTH <PASSWORD>` inside the prompt).*

### 3. Essential Redis Commands (`<IP>:6379>`)
* `ping` — Check server responsiveness (returns `PONG`).
* `info` — View Redis version (`# Server`), memory stats, and active databases (`# Keyspace`).
* `select <index>` — Switch to a specific database index (e.g., `select 0` for `db0`).
* `keys *` — List all keys stored in the selected database.
* `type <key>` — Check a key's data type (`string`, `hash`, `list`, `set`).
* `get <key>` — Retrieve the value of a string key (e.g., `get flag`).
* `hgetall <key>` — Retrieve all fields and values of a hash key.

---

## 🌍 Real-World Incidents

1. **HeadCrab Malware Campaign (2023):** Automated scanners compromised over **1,200 exposed Redis servers** lacking authentication, abusing Redis replication (`SLAVEOF`) to load malicious modules and turn the hosts into a stealthy cryptojacking botnet.
2. **Web Session Hijacking:** Misconfigured cloud firewall rules frequently expose Redis instances storing active user sessions, allowing attackers to dump session tokens with `keys *` and hijack administrator accounts without passwords or 2FA.

---

## 🛡️ Remediation

* **Restrict Network Binding:** Configure `bind 127.0.0.1` in `/etc/redis/redis.conf` so Redis only listens on localhost or trusted internal interfaces.
* **Enforce Authentication:** Set a strong `requirepass` directive or configure granular **Redis ACLs** (Redis 6+).
* **Block External Firewall Traffic:** Deny inbound connections to Port 6379 from untrusted networks via host firewalls or cloud security groups.
* **Disable Dangerous Commands:** Rename or disable high-risk administrative commands in `redis.conf` (e.g., `rename-command CONFIG ""`, `FLUSHALL`, `EVAL`) to prevent arbitrary file writes.
