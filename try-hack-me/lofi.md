# TryHackMe - Lo-Fi

- **Platform:** TryHackMe
- **Room:** [Lo-Fi](https://tryhackme.com)
- **Difficulty:** Easy
- **Category:** Web Exploitation (Local File Inclusion / Path Traversal)

## Description

<img width="932" height="322" alt="image" src="https://github.com/user-attachments/assets/a83c810e-0fb8-4459-9de1-a18f63a78f18" />

This challenge presents a web application that plays relaxing lo-fi beats to study or sleep to. The main objective is to explore the server's filesystem and retrieve the flag located at the root directory (`/`).

---

## Walkthrough

### 1. Enumeration

Navigating to `http://<MACHINE_IP>` in a browser displays a simple lo-fi music streaming website with several category links on the menu (such as *Relax*, *Sleep*, *Chill*, etc.).

Clicking on any of the music categories changes the URL structure in the address bar as follows:


```text
http://<MACHINE_IP>/?page=relax.php
```

From this behavior, two key observations are made:
1. The application uses the `page` GET parameter to dynamically load `.php` files.
2. Passing file names directly through a URL parameter often indicates a potential **Local File Inclusion (LFI)** or **Path Traversal** vulnerability if proper input validation is missing.

### 2. Exploitation (LFI / Path Traversal)
To test whether the `page` parameter is vulnerable to Path Traversal, attempt to read the `/etc/passwd` file using relative path sequences (`../`) to traverse up to the root directory:

```text
http://<MACHINE_IP>/?page=../../../../etc/passwd
```

The server returns the contents of `/etc/passwd`, confirming that the `page` parameter is vulnerable to Local File Inclusion and lacks directory traversal filtering.

Since the room description states that the flag is located in the root of the filesystem (`/`), modify the payload to point directly to `flag.txt`:


```text
http://<MACHINE_IP>/?page=../../../../flag.txt
```

<img width="186" height="32" alt="image" src="https://github.com/user-attachments/assets/a043647d-ce56-4cea-a0d5-9f4a5b7cce19" />

Once the page reloads, the contents of `flag.txt` are rendered on the screen.

---

## Flag
```text
flag{********************************}
```

## Learning Notes
- **LFI (Local File Inclusion):** A web vulnerability that allows an attacker to include and read files residing on the local server by manipulating file path parameters.
- **Path Traversal:** Using dot-dot-slash (`../`) sequences to break out of the intended web root directory and access sensitive system files across the filesystem.
- **Remediation:** Avoid passing user-supplied input directly into file inclusion functions (such as PHP's `include()` or `require()`). Implement a strict allowlist (whitelist) of permitted page names, or sanitize inputs using functions like `basename()`.
