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
