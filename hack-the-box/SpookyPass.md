# Hack The Box - SpookyPass

- **Platform:** Hack The Box
- **Challenge:** [SpookyPass](https://hackthebox.com)
- **Difficulty:** Very Easy
- **Category:** Reverse Engineering

## Description

**SpookyPass** is an introductory Reverse Engineering challenge on Hack The Box. The main objective is to extract a password-protected archive containing a Linux ELF binary (`pass`), perform static analysis to uncover the required password, and retrieve the flag.

---

## Walkthrough

### 1. Enumeration (Extracting & Static Analysis)

Extract the downloaded challenge archive using `unzip` with the standard Hack The Box archive password (`hackthebox`), navigate into the extracted folder, and grant execution permissions to the binary:

```bash
unzip a12c739e-dddf-43d7-bbf0-c4389ea79b09.zip
cd rev_spookypass
chmod +x pass
```

Before running or decompiling the executable, perform basic static analysis using `strings` to inspect human-readable text embedded inside the binary:

```bash
strings pass
```

```text
Welcome to the 
[1;3mSPOOKIEST
[0m party of the year.
Before we let you in, you'll need to give us the password: 
s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
Welcome inside!
You're not a real ghost; clear off!
```

From this output, two key pieces of information are gathered:
1. The binary uses standard C string comparison functions (`fgets` and `strcmp`) to validate user input.
2. An unobfuscated hardcoded password (`s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5`) sits directly between the prompt and success messages.

### 2. Exploitation (Password Bypass)

Execute the `./pass` binary in the terminal and submit the discovered hardcoded password when prompted:

```bash
./pass
```

```text
Welcome to the SPOOKIEST party of the year.
Before we let you in, you'll need to give us the password: s3cr3t_p455_f0r_gh05t5_4nd_gh0ul5
Welcome inside!
HTB{**********************}
```

Submitting the plaintext password passes the `strcmp` check and prints the flag directly to the console.

---

## Flag

```text
HTB{**********************}
```

## Learning Notes

- **Hardcoded Secrets in Binaries:** Embedding plaintext passwords or API keys directly inside compiled executables allows attackers to extract them trivially using basic tools like `strings`, `objdump`, or a hex editor.
- **Client-Side Validation Flaws:** Relying on local string comparisons (`strcmp`) for authentication exposes the verification logic to reverse engineering.
- **Remediation:** Never store plaintext secrets or flags inside client-side binaries; perform sensitive authentication checks server-side or verify credentials using salted cryptographic hashes.
