# 07 — Defenses (blue team)

Every attack in this repo has a concrete, often one-setting fix. This is the most important
file here: the point of attacking your own lab is to learn how to **defend** real systems.

---

## Against LLMNR/NBT-NS poisoning ([Phase 2](02-responder-llmnr.md))

The attack relies on Windows broadcasting "who is X?" and trusting the reply. Kill the
broadcast and the attack has nothing to answer.

**Disable LLMNR** (Group Policy):
`Computer Configuration → Administrative Templates → Network → DNS Client →
"Turn off multicast name resolution" → Enabled`

Or via registry:
```
HKLM\Software\Policies\Microsoft\Windows NT\DNSClient
  EnableMulticast (DWORD) = 0
```

**Disable NBT-NS** (NetBIOS over TCP/IP): on each adapter →
`IPv4 → Advanced → WINS tab → "Disable NetBIOS over TCP/IP"`. At scale, push via DHCP option
or a startup script.

**Require SMB signing** so a captured hash can't be *relayed*:
```
Computer Configuration → Windows Settings → Security Settings → Local Policies →
Security Options → "Microsoft network client: Digitally sign communications (always)" → Enabled
```

---

## Against hash cracking ([Phase 3](03-cracking-hashcat.md))

Cracking is just guessing. Make guessing hopeless:

- **Length > complexity.** A 4-word passphrase (`correct-horse-battery-staple`) beats
  `P@ss1!`. Aim for **≥ 16 characters**.
- **Unique per account** — use a password manager so one cracked hash opens nothing else.
- **MFA** everywhere it's offered — a password alone is no longer enough.
- Avoid anything in a wordlist: names, dates, `123456`, keyboard walks, your pet, your team.

---

## Against honeypot-style break-ins ([Phase 4](04-honeypot.md))

The honeypot showed how fast weak SSH/service auth falls to brute force:

- **Key-based SSH only** — set `PasswordAuthentication no` in `sshd_config`.
- Don't expose management services to the internet; put them behind a **VPN**.
- Rate-limit / lock out brute force (`fail2ban`).
- Keep services **patched** — the `vsftpd 2.3.4` lure is bait precisely because that version
  had a real backdoor; outdated software is low-hanging fruit.
- Run a **real honeypot** as an early-warning tripwire: any hit = someone's poking around.

---

## Against ARP-spoof MITM ([Phase 5](05-mitm-bettercap.md))

- **Encrypt DNS** on every device — the biggest leak. Phones: **Private DNS (DoT)**;
  browsers/OS: **DNS-over-HTTPS (DoH)**. This closes the "where you go" leak entirely.
- **HTTPS everywhere** already protects content — heed certificate warnings, never click
  through them (a MITM that tries to read HTTPS triggers exactly that warning).
- **Use a VPN** on any network you don't fully trust — it encrypts *all* traffic + DNS.
- **Dynamic ARP Inspection (DAI) + DHCP snooping** on managed switches drops forged ARP.
- Choose Wi-Fi with **client isolation** so devices can't poison each other.

---

## General monitoring (catch attacks in progress)

- **Wireshark / `tshark`** — watch for a flood of **gratuitous ARP** (the fingerprint of ARP
  spoofing) or unexpected LLMNR/NBT-NS replies.
- Watch for a device's **MAC suddenly mapping to two IPs**, or the gateway's MAC changing.
- On Windows, monitor for **unusual outbound SMB auth** to unknown hosts (sign of LLMNR
  poisoning in progress).
- Honeypots make the best tripwires: zero false positives.

---

## The 10-minute home hardening checklist

1. ☑️ Disable LLMNR + NBT-NS on your Windows machines.
2. ☑️ Turn on **Private DNS** on your phone (`dns.google`).
3. ☑️ Switch important accounts to **long unique passphrases + MFA**.
4. ☑️ Keep the OS and apps **updated**.
5. ☑️ Key-only SSH; no password logins on anything exposed.
6. ☑️ Use a **VPN** on public Wi-Fi.
7. ☑️ Keep your real firewall **on** (only lab machines get it turned off, temporarily).

➡️ Back to the [README](../README.md) · See the full command log in [COMMANDS.md](../COMMANDS.md)
