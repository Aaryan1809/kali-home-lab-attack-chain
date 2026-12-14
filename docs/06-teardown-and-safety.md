# 06 — Tear the lab down safely 🧯

**Do this every time you finish.** The most common way people get hurt by a home lab is
**leaving it running** — a disabled firewall, an exposed honeypot, or a half-killed MITM.
Work through this checklist top to bottom.

---

## ✅ Teardown checklist

### 1. Stop the active attacks on Kali

```bash
# Stop Responder (stops poisoning LLMNR/NBT-NS)
sudo pkill -f "responder -I"

# Stop bettercap — IMPORTANT: let it exit cleanly so it RESTORES ARP.
# If you launched it with `timeout --signal=INT`, it already restored ARP on exit.
# If it's still running, send it an interrupt (never kill -9):
sudo pkill --signal INT -f bettercap
```

**Verify ARP was restored** (the victim should map to its own MAC, not Kali's):

```bash
ip neigh show <PHONE_IP>      # lladdr should be the phone's real MAC
ip neigh show <GATEWAY_IP>    # lladdr should be the router's real MAC
```

If a device is still pointing at Kali, the quickest fix is to **toggle that device's Wi-Fi
off/on** (flushes its ARP cache), or reboot it.

### 2. Shut down the honeypot

```bash
# If you used the author's stack:
cd ~/honeypot && ./honeypot.sh down

# If you used the stock Cowrie container:
docker rm -f cowrie

# Confirm nothing is still listening on honeypot ports:
ss -tlnp
```

> 🔒 **Never leave a honeypot exposed to the internet unattended** unless it has hard egress
> blocking and strong container isolation. An exposed, weakly-isolated honeypot can be turned
> against others — and that traffic looks like it came from **you**.

### 3. Undo the deliberate weakening on the Windows target

Earlier (in [00-lab-setup.md](00-lab-setup.md)) you may have disabled the firewall and added a
weak user. **Reverse it.** In an **Administrator PowerShell** on the target:

```powershell
# Turn the firewall back ON (all profiles)
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True

# Remove the deliberately weak lab account
net user labuser /delete

# (Optional) turn off Remote Management if you enabled it and don't need it
Disable-PSRemoting -Force
```

- Change the password of **any** account whose hash you captured/cracked — treat it as burned.
- If you enabled Remote Desktop just for the lab, turn it off: **Settings → Remote Desktop → Off.**

### 4. Clean up loot on Kali

Captured hashes, pcaps, and cracked passwords are sensitive even in a lab. Remove them:

```bash
sudo rm -f /usr/share/responder/logs/*     # captured hashes
rm -f hash.txt *.log *.pcap                 # your working files
hashcat --potfile-path ~/.local/share/hashcat/hashcat.potfile  # location of cached cracks; delete if desired
```

### 5. Restore normal network posture

- If you used a **bridged** Kali VM, either shut the VM down or switch its adapter back to
  **NAT/Host-Only** so it's no longer live on your real LAN.
- Re-enable any router protections you turned off for the lab (client isolation, etc.).

---

## 🚦 "Did I leave anything open?" — quick audit

Run these after teardown:

```bash
# On Kali: anything still listening that shouldn't be?
ss -tlnp

# Any attack tools still running?
pgrep -a -f 'responder|bettercap|ettercap|mitmproxy' || echo "clean"

# Any honeypot/other containers still up?
docker ps
```

On the **Windows target**, confirm the firewall is back on:

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

All `Enabled: True` = good.

---

## 🧠 Golden rules

1. **Isolate by default.** An Internal-Network lab can't hurt your real devices.
2. **One attack at a time, then clean up.** Don't accumulate running tools.
3. **Restore firewalls and remove weak accounts** the moment you're done.
4. **Treat captured creds as compromised** — rotate them.
5. **Never point any of this at something you don't own.**

➡️ Learn the defenses in depth: **[07-defenses.md](07-defenses.md)**
