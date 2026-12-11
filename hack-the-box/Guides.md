# 🔌 Connecting to Hack The Box VPN via Windows WSL (Ubuntu)

![Environment](https://shields.io)
![Distro](https://shields.io)
![VPN](https://shields.io)

A quick-reference guide to connecting an **Ubuntu WSL** terminal to the **Hack The Box (HTB)** lab network before enumerating target machines.

---

## 1️⃣ Download the Configuration File (`.ovpn`)

1. Log in to the **Hack The Box** web portal and click **Connect to HTB** in the top-right corner.
2. Select the appropriate lab track (**Starting Point**, **Labs**, or **Release Arena**).
3. Choose **OpenVPN**, select the nearest server location, and click **Download VPN** *(the file saves automatically to your Windows `Downloads` folder)*.

---

## 2️⃣ Start OpenVPN in the WSL Terminal (Tab 1)

Open **Windows Terminal (Ubuntu WSL)** and navigate to your Windows `Downloads` directory:

```bash
cd /mnt/c/Users/yzz/Downloads
```

List the `.ovpn` files and run OpenVPN with `sudo` *(press `Tab` to auto-complete the filename)*:

```bash
ls -la *.ovpn
sudo openvpn starting_point_*.ovpn
```

> [!IMPORTANT]
> **Success Indicator:** The connection is active once **`Initialization Sequence Completed`** appears at the bottom of the output. **Keep this terminal tab open** (do not close it or press `Ctrl + C` while working on the lab).

---

## 3️⃣ Set Up a Workspace in a New Terminal (Tab 2)

1. Press **`Ctrl + Shift + T`** to open a new WSL terminal tab.
2. Create a dedicated working directory for each machine to prevent overwriting `flag.txt` or scan outputs:

```bash
mkdir -p ~/htb/<machine_name> && cd ~/htb/<machine_name>
```

3. Ensure the target machine is active (**Spawn Machine**) on the HTB web page, then verify network reachability:

```bash
ping -c 3 <TARGET_IP>
```

> [!TIP]
> Once the HTB web status turns **ONLINE** (green) and `ping` returns replies (`bytes from <TARGET_IP>`), you are ready to begin scanning with `nmap`.
