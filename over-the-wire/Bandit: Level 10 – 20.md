# 🏴‍☠️ OverTheWire: Bandit Writeup (Level 10 – 13) [Part 2 — Work in Progress]

A step-by-step walkthrough for solving the **Bandit** wargame from OverTheWire, continuing into the intermediate levels (**Level 10 to Level 13**).

* **Host:** `bandit.labs.overthewire.org`
* **Port:** `2220`

---

## Level 10 → Level 11
* **Goal:** Decode the password for the next level stored inside `data.txt`, which is encoded in Base64 format.
* **Commands:**
  ```bash
  base64 -d data.txt
  # Or using a pipe:
  cat data.txt | base64 -d
  ```
* **Key Takeaway:** Base64 encoding (often identifiable by trailing `=` or `==` padding) is not secure encryption, but a method for representing binary data as ASCII text that can be easily decoded back using `base64 -d`.

---

## Level 11 → Level 12
* **Goal:** Decode the password stored inside `data.txt`, where all lowercase (`a-z`) and uppercase (`A-Z`) letters have been rotated by 13 positions (ROT13 cipher).
* **Commands:**
  ```bash
  cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
  ```
* **Key Takeaway:** ROT13 is a simple Caesar substitution cipher that shifts each letter by 13 places in the alphabet. The `tr` (translate) command maps and replaces character sets directly from standard input.

---

## Level 12 → Level 13
* **Goal:** Revert a hexdump inside `data.txt` back into a binary file, then repeatedly decompress layered archives (`gzip`, `bzip2`, and `tar`) until reaching a plain ASCII text file containing the password.
* **Commands:**
  ```bash
  mktemp -d
  cp data.txt /tmp/<your_temp_folder>
  cd /tmp/<your_temp_folder>

  xxd -r data.txt > file_bin
  file file_bin

  # Repeatedly extract layers based on the output of the 'file' command:
  mv file_bin file_bin.gz && gunzip file_bin.gz
  mv file_bin file_bin.bz2 && bunzip2 file_bin.bz2
  tar -xf file_bin
  tar -xf data5.bin
  mv data6.bin data6.bin.bz2 && bunzip2 data6.bin.bz2
  tar -xf data6.bin
  mv data8.bin data8.bin.gz && gunzip data8.bin.gz

  cat data8.bin
  ```
* **Key Takeaway:** The `/tmp` directory is used as a temporary workspace because the home directory is read-only. The `xxd -r` command converts a hex dump back into raw binary data. In Linux, a file's true format is determined by its *magic bytes* (read by the `file` command) rather than its filename extension, though tools like `gunzip` and `bunzip2` require `.gz` or `.bz2` suffixes before decompressing.

---

## Level 13 → Level 14
* **Goal:** Log into the `bandit14` user account using the private SSH key (`sshkey.private`) provided in the `bandit13` home directory instead of a standard password.
* **Commands:**
  ```bash
  # On the remote server (bandit13), display the private key content:
  cat sshkey.private

  # Copy the entire output (including BEGIN and END lines), exit back to your local machine, and save it:
  nano bandit14.key
  chmod 600 bandit14.key

  # Connect directly to bandit14 from your local terminal:
  ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
  ```
* **Key Takeaway:** OverTheWire blocks local SSH connections from `localhost` to conserve server resources, requiring you to copy `sshkey.private` to your local client machine first. SSH clients strictly require private key files to have restricted permissions (`chmod 600`—read/write for the owner only) before allowing authentication via the `-i` (identity file) flag.

---

## Level 14 → Level 15
* **Goal:** Retrieve the password for `bandit14` from `/etc/bandit_pass/bandit14` and submit it over a local TCP connection to port `30000` on `localhost` to receive the password for `bandit15`.
* **Commands:**
  ```bash
  cat /etc/bandit_pass/bandit14 | nc localhost 30000
  # Or interactively:
  nc localhost 30000
  ```
* **Key Takeaway:** Because Level 13 granted access via an SSH key rather than a text password, the plaintext password for `bandit14` is stored in `/etc/bandit_pass/bandit14` (readable only by the `bandit14` user). The `nc` (Netcat) utility establishes raw TCP/UDP network connections, allowing data to be piped directly into a listening local service port.

---

## 📝 Command Notes & Glossary (Level 10 – 13)

* **`base64`:** Encodes binary data into readable ASCII characters or decodes Base64 text back into its original form using the `-d` (decode) flag.
* **`tr` (Translate):** Translates, squeezes, or deletes characters from standard input, commonly used to perform simple character substitutions like ROT13.
* **`mktemp -d`:** Safely creates a temporary directory with a unique, random name inside `/tmp` so your workspace does not collide with other users on the server.
* **`cp` (Copy):** Copies files or directories from a source path to a destination path.
* **`xxd`:** Creates a hex dump of a given file or reverses a hex dump back into a binary file using the `-r` (reverse) flag.
* **`mv` (Move):** Moves files to a new directory or renames them in place (e.g., adding `.gz` or `.bz2` extensions).
* **`gunzip`:** Decompresses files that were compressed using `gzip` (`.gz`).
* **`bunzip2`:** Decompresses files that were compressed using `bzip2` (`.bz2`).
* **`tar` (Tape Archive):** Bundles multiple files into a single archive or extracts files from an archive using `-x` (extract) and `-f` (file).
* **`&&` (AND Operator):** Chains two commands together so the second command runs only if the first command succeeds without errors.
* * **`ssh -i` (Identity File):** Specifies the path to a private key file used for public-key authentication instead of entering a password.
* **`chmod 600` (Change Mode):** Sets file permissions so that only the file owner can read (`4`) and write (`2`) the file, protecting private keys from unauthorized access.
* **`/etc/bandit_pass/`:** A protected system directory on the Bandit server where each level's plaintext password is stored and restricted exclusively to its corresponding user.
* **`nc` (Netcat):** A versatile networking utility used to read from and write to network connections over TCP or UDP protocols.
* **`localhost` (`127.0.0.1`):** The standard loopback hostname that refers back to the current machine itself, used to communicate with locally hosted services.
* **`|` (Pipe Operator):** Redirects the standard output (`stdout`) of the command on the left directly into the standard input (`stdin`) of the command on the right.
