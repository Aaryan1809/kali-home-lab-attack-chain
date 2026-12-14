# 01 — Recon with `nmap`

**Goal:** find what's on the network and what each host is running, before touching anything.
Recon is 80% of real attacks — you can't exploit what you can't see.

> Replace `<TARGET_IP>` with your lab target (e.g. `192.168.1.50`) and the `/24` range with
> your own subnet.

---

## 1.1 Discover live hosts (ping sweep)

```bash
nmap -sn 192.168.1.0/24
```

| Flag | Meaning |
|------|---------|
| `-sn` | "Ping scan" — **no port scan**. Just find which hosts are up. On a LAN, nmap uses ARP, which is fast and reliable. |
| `192.168.1.0/24` | The whole subnet (256 addresses, `.0`–`.255`). |

The output lists each live host and its **MAC address + vendor**. The vendor is a great clue:
`vivo`/`Xiaomi` = a phone, `Liteon` = a laptop NIC, a **locally-administered MAC** (first
octet has the `x2`/`x6`/`xA`/`xE` nibble, e.g. `02:...`, `ee:...`) usually means a **virtual
NIC** or a **phone using MAC randomization**.

## 1.2 Scan a host's Windows-relevant ports

```bash
nmap -Pn -sT -p135,139,445,3389,5985 --open <TARGET_IP>
```

| Flag | Meaning |
|------|---------|
| `-Pn` | "No ping" — assume the host is up and scan anyway. Essential against Windows, which often **drops pings** behind its firewall. |
| `-sT` | **TCP connect scan** — completes a normal 3-way handshake. Needs no root. (`-sS`, the stealthy "half-open" scan, needs root.) |
| `-p...` | Specific ports: `135/139/445` = SMB/RPC, `3389` = RDP, `5985` = WinRM. |
| `--open` | Only show ports that are **open** (hide closed/filtered noise). |

## 1.3 Full service + version fingerprint

```bash
nmap -Pn -sT -sV --top-ports 1000 <TARGET_IP>
```

| Flag | Meaning |
|------|---------|
| `-sV` | **Version detection** — probe each open port and read its banner (e.g. "OpenSSH 7.6p1", "vsftpd 2.3.4"). This is how you find *exploitable* versions. |
| `--top-ports 1000` | Scan the 1000 most common ports instead of all 65535 (much faster). |

---

## Reading the result: `open` vs `closed` vs `filtered`

This distinction is the single most useful thing nmap tells you:

| State | What the host did | What it means |
|-------|-------------------|---------------|
| **open** | Accepted the connection | A service is listening here — a potential target. |
| **closed** | Sent a TCP **RST** (reset) | Host is up, but nothing is listening on that port. No firewall blocking. |
| **filtered** | **Said nothing** (dropped the packet) | A **firewall is silently dropping** your probe. Classic default-Windows behaviour. |

> 🧠 **Key lesson:** a fresh Windows box shows **all ports `filtered`** — the firewall drops
> everything and no sharing services run. From the outside it looks invisible. That's why the
> next phase ([Responder](02-responder-llmnr.md)) doesn't bother connecting *in* at all — it
> makes Windows come to *us*.

---

## Why this is hard/impossible on Windows

Stealthy scans (`-sS`, `-sU`), OS fingerprinting (`-O`), and custom packet crafting all need
**raw socket access** to forge and read packets below the OS's normal networking. Linux gives
tools that access directly; Windows sandboxes its network stack so hard that these scan modes
either don't work or need heavy workarounds. Being able to *speak raw packets* is the core of
why an attack box runs Linux.

➡️ Next: **[02-responder-llmnr.md](02-responder-llmnr.md)**
