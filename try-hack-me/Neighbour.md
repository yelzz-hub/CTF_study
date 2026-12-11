# TryHackMe - Neighbour

- **Platform:** TryHackMe
- **Room:** [Neighbour](https://tryhackme.com)
- **Difficulty:** Easy
- **Category:** Web Exploitation (IDOR)

## Description
<img width="923" height="188" alt="image" src="https://github.com/user-attachments/assets/42e91370-a577-4af6-a918-8ac64420ef10" />

This challenge simulates a cloud service called *Authentication Anywhere*. The main objective is to find a flaw in the authentication or authorization mechanism to access another user's secret information.

---

## Walkthrough

### 1. Enumeration
<img width="1000" height="468" alt="image" src="https://github.com/user-attachments/assets/7b2c1587-a47f-4f64-89ce-924b3b2ffb62" />

Navigating to `http://<MACHINE_IP>` in a browser displays a simple login page. Below the login form, there is a hint suggesting to use a *guest* account or inspect the page source (`Ctrl + U`).

Inspecting the page source reveals the following HTML comment:

```html
<!-- Use guest:guest credentials until registration is fixed. "admin" user account is off limits. -->
```

From this comment, two key pieces of information are gathered:
1. Temporary credentials to log in are `guest:guest`.
2. Another account exists with the username `admin`.

### 2. Exploitation (IDOR)
Log into the application using the `guest` and `guest` credentials. Upon successful login, the page redirects to the user's profile with the following URL:

```text
http://<MACHINE_IP>/profile.php?user=guest
```
<img width="1000" height="562" alt="image" src="https://github.com/user-attachments/assets/1cea2bf2-25d9-41b4-afc2-57c31628cf8a" />

Checking the page source on this profile page reveals an additional comment indicating that the `admin` account is vulnerable.

The application uses the `user` parameter directly in the URL to load profile data without validating the active user session (an **Insecure Direct Object Reference / IDOR** vulnerability). To exploit this, change the `user` parameter value from `guest` to `admin`:

<img width="427" height="61" alt="image" src="https://github.com/user-attachments/assets/53518e9d-6509-4eaa-88d7-023cd9af8d22" />

```text
http://<MACHINE_IP>/profile.php?user=admin
```

Once the page reloads, the `admin` profile opens and the flag is displayed on the screen.

---

## Flag
```text
flag{**************************************}
```

## Learning Notes
- **IDOR (Insecure Direct Object Reference):** An access control vulnerability where an application uses user-supplied input (such as a URL parameter) to access objects directly without verifying if the user is authorized to view them.
- **Information Disclosure via Source Code:** Leaving sensitive notes, credentials, or hints inside HTML comments exposes internal logic to anyone inspecting the page source.
- **Remediation:** Always enforce server-side session validation to check user permissions before returning data, and strip all development comments before deploying code to production.
