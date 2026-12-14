# 00 — Lab Setup (start here)

This is the foundation. Do **not** skip it. A badly-set-up lab is either (a) not reachable
so nothing works, or (b) wide open to the real internet so **you** become the victim.

- [1. Choose your lab topology](#1-choose-your-lab-topology)
- [2. Install VirtualBox + Kali](#2-install-virtualbox--kali)
- [3. Networking: how to make the lab reachable *and* safe](#3-networking)
- [4. Set up the target (Windows)](#4-set-up-the-target-windows)
- [5. Wi-Fi notes](#5-wi-fi-notes)
- [6. Verify the lab](#6-verify-the-lab)
- [7. A note on sudo](#7-a-note-on-sudo)

---

## 1. Choose your lab topology

Pick **one**. They trade off realism vs. safety.

| Topology | How | Safety | Use when |
|----------|-----|--------|----------|
| **A. Isolated (recommended)** | Kali + target VMs on a VirtualBox **Internal Network** or **Host-Only** network | 🟢 Safest — the lab can't touch your real LAN or the internet | Learning, almost always |
| **B. Bridged home LAN** | Kali VM bridged onto your real Wi-Fi/Ethernet | 🟠 Realistic but risky — attacks touch your real network | You own *every* device on the LAN and no one else uses it |

> ⚠️ **If anyone else shares your Wi-Fi (family, flatmates), use Topology A.** Network
> attacks like ARP spoofing and LLMNR poisoning cannot be aimed at a single device cleanly
> — they can affect other people's traffic. That's both unethical and illegal.

This repo's walkthrough was built on **Topology B** with the author owning every device,
but **you should default to Topology A** unless you're certain.

---

## 2. Install VirtualBox + Kali

1. Install **VirtualBox**: https://www.virtualbox.org/wiki/Downloads
2. Download the prebuilt **Kali Linux VirtualBox image**: https://www.kali.org/get-kali/#kali-virtual-machines
3. Import the `.ova` / extract the `.vbox` and boot it. Default creds for the prebuilt image
   are `kali` / `kali` — **change the password immediately** (`passwd`).
4. Update everything:
   ```bash
   sudo apt update && sudo apt -y full-upgrade
   ```
5. Most tools in this lab ship with Kali. Install any missing ones:
   ```bash
   sudo apt -y install nmap responder hashcat hydra bettercap wireshark docker.io docker-compose-v2 netexec
   ```

---

## 3. Networking

### Topology A — Isolated (recommended)

In VirtualBox, for **both** the Kali VM and the target VM:

1. VM → **Settings → Network → Adapter 1**.
2. Set **"Attached to"** to **Internal Network** (name it e.g. `labnet`), or **Host-Only Adapter**.
3. Boot both VMs. They'll share a private subnet and reach each other, but **not** your real
   LAN or the internet. (Host-Only lets the host reach them too; Internal Network is the most sealed.)

If the VMs don't get IPs on an Internal Network, enable VirtualBox's built-in DHCP, or set
static IPs on both (e.g. Kali `10.10.10.100`, target `10.10.10.50`, mask `/24`).

### Topology B — Bridged (only if you own the whole LAN)

1. VM → **Settings → Network → Adapter 1 → Attached to: Bridged Adapter**, choose your
   physical NIC (Wi-Fi or Ethernet).
2. Boot Kali. It will pull a DHCP lease on your real subnet (e.g. `192.168.1.x`), appearing as
   just another device on your Wi-Fi.
3. Confirm:
   ```bash
   ip -brief addr          # note your eth0 address, e.g. 192.168.1.100
   ip route | grep default # your router, e.g. 192.168.1.1
   ```

> 🔌 **VM networking gotcha:** if your Kali VM runs *on* the Windows machine you're
> targeting, a bridged setup means Kali may see the host's traffic natively through the
> virtual switch — not because an attack worked. Keep this in mind when reading sniffer output.

---

## 4. Set up the target (Windows)

A **default** Windows install is a brick wall: the firewall drops everything and no services
listen. That's good security, but you need to open doors to practise. Do this **only on your
own lab Windows machine/VM**.

Open an **Administrator PowerShell** on the target:

```powershell
# (LAB ONLY) Drop the firewall so the box is reachable
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False

# Enable SMB file sharing + Windows Remote Management
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
Enable-PSRemoting -Force

# Create a weak local user so cracking/login phases succeed
net user labuser Summer2024! /add
net localgroup administrators labuser /add
```

> These changes make the machine deliberately insecure. **You must undo them during
> teardown** — see [06-teardown-and-safety.md](06-teardown-and-safety.md).

To make the **LLMNR capture** (Phase 2) interesting, you don't need any of the above — that
attack works against a default, firewalled Windows box because Windows reaches out to *you*.

---

## 5. Wi-Fi notes

- **Wi-Fi cracking / deauth / handshake capture is NOT possible from a normal VM.** A bridged
  VM only sees a *virtual wired* NIC (`eth0`). You need a **USB Wi-Fi adapter with monitor-mode
  support**, passed through to the VM (VirtualBox → USB → add the adapter), then:
  ```bash
  sudo apt install aircrack-ng
  iw dev                       # confirm a wlan interface now exists
  sudo airmon-ng start wlan0   # enter monitor mode
  ```
- The attacks in **this** repo (LLMNR, MITM, honeypot) all work over your **wired/bridged
  `eth0`** and do **not** need a monitor-mode adapter.
- To isolate your lab on Wi-Fi, the cleanest option is a **separate guest Wi-Fi SSID** with
  "client isolation" **off** between lab devices — or just use Topology A and avoid Wi-Fi entirely.

---

## 6. Verify the lab

From Kali:

```bash
# Who is alive on the lab subnet? (adjust the range to yours)
nmap -sn 192.168.1.0/24

# Can you reach the target at all?
ping -c3 <TARGET_IP>
```

If the target shows **all ports `filtered`**, its firewall is on (expected for a default
Windows box). If you ran the Phase-4 PowerShell above, ports like `445`/`5985` will be `open`.

➡️ Lab is up. Continue to **[01-recon.md](01-recon.md)**.

---

## 7. A note on sudo

Many tools here (`responder`, `bettercap`, raw `nmap` scans) need **root** because they
touch raw network packets — something a normal Linux user (and all of Windows' userland)
can't do. Run them with `sudo`. If you dislike typing your password each time **in a
throwaway lab VM only**, you can configure passwordless sudo — but never do that on a
machine that holds anything you care about.

➡️ Next: **[01-recon.md](01-recon.md)**
