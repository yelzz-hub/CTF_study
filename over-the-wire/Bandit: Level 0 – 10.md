# 🏴‍☠️ OverTheWire: Bandit Writeup (Level 0 – 10)

A step-by-step walkthrough for solving the **Bandit** wargame from OverTheWire, covering the foundational levels (**Level 0 to Level 10**).

* **Host:** `bandit.labs.overthewire.org`
* **Port:** `2220`

---

## Level 0
* **Goal:** Log in to the remote server via SSH using the `bandit0` account.
* **Commands:**
  ```bash
  ssh bandit0@bandit.labs.overthewire.org -p 2220
  ```
* **Key Takeaway:** Learn how to connect a local terminal to a remote server using the SSH protocol on a specific port (`-p`).

---

## Level 0 → Level 1
* **Goal:** Read the password for the next level stored inside the `readme` file in the home directory.
* **Commands:**
  ```bash
  ls
  cat readme
  ```
* **Key Takeaway:** Use `ls` to list directory contents and `cat` to display the contents of a text file in the terminal.

---

## Level 1 → Level 2
* **Goal:** Read a file named `-` (dashed filename) located in the home directory.
* **Commands:**
  ```bash
  cat ./-
  ```
* **Key Takeaway:** A standalone `-` is interpreted as standard input (`stdin`) by `cat`. Prefixing it with the relative path `./` forces the shell to treat it as a regular file.

---

## Level 2 → Level 3
* **Goal:** Read a file that contains spaces in its name (`spaces in this filename`).
* **Commands:**
  ```bash
  cat "spaces in this filename"
  # Or using backslashes:
  cat spaces\ in\ this\ filename
  ```
* **Key Takeaway:** Filenames with spaces must be enclosed in double quotes (`"..."`) or escaped with a backslash (`\`) before each space so the shell does not treat them as separate arguments.

---

## Level 3 → Level 4
* **Goal:** Find and read the hidden file inside the `inhere` directory.
* **Commands:**
  ```bash
  cd inhere
  ls -la
  cat "...Hiding-From-You"
  ```
* **Key Takeaway:** Files starting with a dot (`.`) in Linux are hidden by default and only appear when using the `-a` flag with `ls`.

---

## Level 4 → Level 5
* **Goal:** Find and read the only human-readable (ASCII text) file inside the `inhere` directory.
* **Commands:**
  ```bash
  cd inhere
  file ./*
  cat ./-file07
  ```
* **Key Takeaway:** The `file` command identifies a file's data format (such as ASCII text or binary data) without opening it, preventing binary garbage from garbling your terminal screen.

---

## Level 5 → Level 6
* **Goal:** Find a hidden file anywhere under the `inhere` directory that is human-readable, `1033 bytes` in size, and not executable.
* **Commands:**
  ```bash
  find . -type f -size 1033c ! -executable
  cat ./maybehere07/.file2
  ```
* **Key Takeaway:** The `find` command searches directories recursively using file metadata such as file type (`-type f`), exact byte size (`-size 1033c`), and execution permissions (`! -executable`).

---

## Level 6 → Level 7
* **Goal:** Locate a file anywhere on the server (`/`) owned by user `bandit7`, group `bandit6`, and `33 bytes` in size.
* **Commands:**
  ```bash
  find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
  cat /var/lib/dpkg/info/bandit7.password
  ```
* **Key Takeaway:** Searching from the root directory (`/`) generates many *Permission denied* errors. Appending `2>/dev/null` redirects standard error (`stderr`) to null, keeping the output clean.

---

## Level 7 → Level 8
* **Goal:** Find the password located right next to the word `millionth` inside `data.txt`.
* **Commands:**
  ```bash
  grep "millionth" data.txt
  ```
* **Key Takeaway:** The `grep` command quickly searches for specific text patterns or keywords inside large files.

---

## Level 8 → Level 9
* **Goal:** Find the only line of text that appears just once (unique) inside `data.txt`.
* **Commands:**
  ```bash
  sort data.txt | uniq -u
  ```
* **Key Takeaway:** The pipe operator (`|`) passes the output of one command as input to the next. Because `uniq` only detects adjacent duplicates, the file must be sorted with `sort` first before filtering with `uniq -u`.

---

## Level 9 → Level 10
* **Goal:** Find the password stored inside the binary file `data.txt` on a human-readable line preceded by several `=` characters.
* **Commands:**
  ```bash
  strings data.txt | grep "==="
  ```
* **Key Takeaway:** The `strings` command extracts printable, human-readable text sequences from binary files, which can then be filtered using `grep` via a pipe (`|`).

---

## 📝 Command Notes & Glossary (Level 0 – 10)

* **`ssh` (Secure Shell):** A network protocol used to securely log in to and execute commands on a remote server over an encrypted connection.
* **`ls` (List):** Lists files and directories in the current location. Adding `-la` shows hidden files (starting with `.`) along with detailed permissions, ownership, and file sizes.
* **`cd` (Change Directory):** Moves your current working session into another folder or directory path.
* **`cat` (Concatenate):** Reads the contents of one or more files and prints them directly to the terminal screen.
* **`file`:** Inspects the header or magic bytes of a file to determine its true format (e.g., ASCII text, executable, or raw binary data).
* **`find`:** Searches through directory trees for files or folders matching specific criteria like name, byte size (`-size`), owner (`-user`), or permissions.
* **`grep` (Global Regular Expression Print):** Searches text input line by line and prints only the lines that match a specified keyword or pattern.
* **`sort`:** Arranges lines of text alphabetically or numerically, which is often required before filtering duplicates.
* **`uniq`:** Filters out adjacent duplicate lines from sorted input. Using `-u` outputs only the lines that have no duplicates.
* **`strings`:** Scans binary or non-text files and extracts sequences of printable characters that humans can read.
* **`|` (Pipe):** Redirects the standard output (`stdout`) of the command on the left directly into the standard input (`stdin`) of the command on the right.
* **`2>/dev/null`:** Redirects error messages (`stderr`, file descriptor `2`) to `/dev/null` (a virtual black hole in Linux) so they do not clutter your terminal output.
