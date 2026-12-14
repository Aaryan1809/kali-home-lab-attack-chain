# 🧪 Kali Home-Lab Attack Chain

> A beginner-friendly, **fully reproducible** red-team + blue-team home lab.
> Build a safe lab on your own hardware, run a real attack chain end-to-end,
> watch a honeypot catch it, and learn the exact defenses that stop each attack.

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/lab-educational-blue">
  <img alt="scope" src="https://img.shields.io/badge/scope-your%20own%20devices%20only-red">
  <img alt="level" src="https://img.shields.io/badge/level-beginner%20friendly-green">
  <img alt="platform" src="https://img.shields.io/badge/platform-Kali%20Linux-purple">
</p>

---

## ⚠️ Read this first — legal & ethical use

**This lab is for YOUR OWN equipment only.** Every technique here is only legal and
ethical against devices and networks **you own or have explicit written permission to test**.

- ✅ Your own Windows PC, your own phone, your own VMs, your own Wi-Fi.
- ❌ A shared/office/dorm/public network, a neighbour's Wi-Fi, a friend's phone, *anything* you don't own.

Running ARP spoofing, LLMNR poisoning, or credential capture against devices you do not
own is a **crime** in most countries (e.g. the Computer Fraud and Abuse Act in the US, the
Computer Misuse Act in the UK, the IT Act in India). The authors accept no liability for
misuse. If you are on a network you share with other people, **do not run the network
attacks** — they sweep up other people's traffic. Build an isolated lab instead
(see [Lab Setup](docs/00-lab-setup.md)).

> 🧯 **Most important section for safety:** [How to tear the lab down safely](docs/06-teardown-and-safety.md).
> If you leave a honeypot or a disabled firewall running after you finish, **you can get
> hacked for real.** Always follow the teardown steps.

---

## 🎯 What you'll build and learn

You'll stand up a small lab and run a **5-phase attack chain**, then flip to the
**defender's seat** and shut every attack down.

```
            ┌──────────────────────────────────────────────────────────┐
            │                     YOUR HOME LAB                          │
            │                                                            │
   ┌────────┴────────┐        ┌──────────────┐        ┌────────────────┐│
   │  Kali Linux VM  │        │  Windows PC  │        │   Your phone    ││
   │   (attacker)    │◀──────▶│   (target)   │        │    (target)     ││
   │  192.168.x.100  │  LAN   │ 192.168.x.50 │        │  192.168.x.60   ││
   └────────┬────────┘        └──────────────┘        └────────────────┘│
            │                                                            │
            │   ┌─────────────────────────────────────────────────┐     │
            │   │  Honeypot (Docker) — fake SSH/FTP/web/DB lures    │     │
            │   │  catches and records every attack against it      │     │
            │   └─────────────────────────────────────────────────┘     │
            └──────────────────────────────────────────────────────────┘
```

### The attack chain

| # | Phase | Tool(s) | What it demonstrates | Deep-dive |
|---|-------|---------|----------------------|-----------|
| 1 | **Recon** | `nmap` | Map the network, fingerprint services, read a firewall | [→ 01-recon](docs/01-recon.md) |
| 2 | **Credential capture** | `Responder` | Steal a Windows password hash **through the firewall** via LLMNR/NBT-NS poisoning | [→ 02-responder-llmnr](docs/02-responder-llmnr.md) |
| 3 | **Cracking** | `hashcat` | Turn the captured NetNTLMv2 hash back into a plaintext password | [→ 03-cracking-hashcat](docs/03-cracking-hashcat.md) |
| 4 | **Honeypot (blue team)** | `Cowrie`, `nmap`, `hydra` | Attack a decoy and watch it record every login and command | [→ 04-honeypot](docs/04-honeypot.md) |
| 5 | **Man-in-the-middle** | `bettercap` | ARP-spoof a device you own and see what it leaks (DNS!) vs. what stays encrypted | [→ 05-mitm-bettercap](docs/05-mitm-bettercap.md) |

> 💡 **Every command we ran, with timestamps and a one-line explanation, is logged in
> [COMMANDS.md](COMMANDS.md).** Each entry links to the doc that explains it in depth —
> click any command to jump straight to "what it does and why".

---

## 🧰 Prerequisites

**Hardware**
- A host computer (Windows/Linux/macOS) with virtualization enabled, ≥ 8 GB RAM.
- *(Optional, for Wi-Fi attacks only)* a USB Wi-Fi adapter that supports **monitor mode**
  (e.g. one with an Atheros/Ralink chipset). A VM's default NIC **cannot** do Wi-Fi attacks.

**Software**
- [VirtualBox](https://www.virtualbox.org/) (or VMware).
- [Kali Linux](https://www.kali.org/get-kali/) VM image.
- A **target you own**: a spare Windows PC, or a Windows VM, or a deliberately-vulnerable VM.

Full, click-by-click setup — including **how to configure your Wi-Fi / VM networking so the
lab is reachable but isolated** — is in **[docs/00-lab-setup.md](docs/00-lab-setup.md)**.

---

## 🚀 Quick start

```bash
# 1. Set up the lab (networking, target, tools) — see docs/00-lab-setup.md first!
# 2. Clone this repo on your Kali box
git clone https://github.com/Aaryan1809/kali-home-lab-attack-chain.git
cd kali-home-lab-attack-chain

# 3. Work through the phases in order. Start here:
less docs/01-recon.md
```

Then follow phases 1 → 5, and finish with
**[docs/06-teardown-and-safety.md](docs/06-teardown-and-safety.md)** every single time.

---

## 📚 Documentation map

| File | What's inside |
|------|---------------|
| [docs/00-lab-setup.md](docs/00-lab-setup.md) | Build the lab: VMs, Wi-Fi, networking, target config, tool install |
| [docs/01-recon.md](docs/01-recon.md) | Host discovery & service scanning with `nmap`, every flag explained |
| [docs/02-responder-llmnr.md](docs/02-responder-llmnr.md) | LLMNR/NBT-NS poisoning & NetNTLMv2 capture with `Responder` |
| [docs/03-cracking-hashcat.md](docs/03-cracking-hashcat.md) | Cracking the hash with `hashcat` (mode 5600) + wordlists |
| [docs/04-honeypot.md](docs/04-honeypot.md) | Running a `Cowrie`-style honeypot and attacking it; reading the logs |
| [docs/05-mitm-bettercap.md](docs/05-mitm-bettercap.md) | `bettercap` ARP spoofing, sniffing, and the plaintext-DNS leak |
| [docs/06-teardown-and-safety.md](docs/06-teardown-and-safety.md) | **Shut the lab down safely** — stop attacks, restore ARP, close ports |
| [docs/07-defenses.md](docs/07-defenses.md) | Blue team: how to **stop** every attack in this repo |
| [COMMANDS.md](COMMANDS.md) | Timestamped command log — click any command to see what it does |

---

## 🛡️ The whole point: defense

Each attack maps to a concrete fix. The one-line versions (full detail in
[docs/07-defenses.md](docs/07-defenses.md)):

| Attack | Fix |
|--------|-----|
| LLMNR/NBT-NS poisoning | **Disable LLMNR and NBT-NS** (GPO / registry); require SMB signing |
| Hash cracking | Use **long, unique passphrases**; they become uncrackable |
| Honeypot break-ins | Never expose real services; use strong auth + key-only SSH |
| ARP-spoof MITM | **Encrypt DNS** (DoH/DoT) on your devices; enable Dynamic ARP Inspection on managed switches |

---

## 📄 License

[MIT](LICENSE) — educational use. See the legal notice at the top.

---

*Built as a learning project on a personal home lab. Documented with the help of
[Claude Code](https://claude.com/claude-code).*
