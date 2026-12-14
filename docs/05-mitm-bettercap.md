# 05 — Man-in-the-Middle with `bettercap`

**Goal:** sit "in the middle" between a device **you own** and the router, watch its traffic,
and learn the crucial 2020s lesson: **what still leaks (DNS) vs. what's protected (HTTPS).**

> 🚨 **Ownership check — non-negotiable.** ARP spoofing redirects a device's traffic through
> your machine. On a shared network it inevitably affects **other people's** devices. Only
> ever target a device **you personally own** (your own phone/PC), on a network you own.
> Confirm the target's IP *on the device itself* before you start (phone: Settings → Wi-Fi →
> your network → IP address). DHCP leases move; don't guess.

---

## How ARP spoofing works

Devices on a LAN find each other by **ARP** ("who has IP `x`? tell me your MAC"). ARP has **no
authentication** — whoever answers is believed. bettercap tells:

- your **phone**: *"I (Kali) am the router."*
- the **router**: *"I (Kali) am the phone."*

Now the phone's traffic flows **through Kali** to the router and back. Kali forwards it (so
the phone still works) while sniffing it. This is "full-duplex" spoofing.

```
   Before:   phone ───────────────▶ router ──▶ internet

   After:    phone ──▶ 🧑‍💻 Kali ──▶ router ──▶ internet
                         (sees everything that passes)
```

---

## Running a targeted MITM

bettercap needs **root**. This command targets **one** device and restores cleanly after 60s:

```bash
sudo timeout --signal=INT 60 bettercap -iface eth0 -eval "
  set arp.spoof.fullduplex true;
  set arp.spoof.targets <PHONE_IP>;
  set net.sniff.filter not arp;
  arp.spoof on;
  net.sniff on
"
```

| Part | Meaning |
|------|---------|
| `-iface eth0` | Interface on the LAN. |
| `arp.spoof.targets <PHONE_IP>` | **Only** poison this one device — not the whole network. |
| `arp.spoof.fullduplex true` | Poison both the target **and** the gateway for a complete MITM. |
| `net.sniff on` | Capture and log the traffic flowing through. |
| `timeout --signal=INT 60` | After 60s, send Ctrl-C so bettercap **restores the ARP tables** and exits cleanly. |

While it runs, **use the target device** (browse, search) so there's traffic to see.

> 🧷 **Always let bettercap exit cleanly** (the `INT` signal) so it **restores ARP**. If you
> `kill -9` it, the victim may be left pointing at a dead gateway until its ARP cache times
> out. See teardown.

---

## What you'll actually see (the real lesson)

Sniffing a modern phone, you get two very different results:

| | Exposed? | Why |
|---|---|---|
| **WHERE it goes** — every domain it looks up | ✅ **Yes**, if the device uses plaintext DNS | DNS (port 53) was historically unencrypted. You see every site **and every background tracker/ad SDK** the apps talk to. |
| **WHAT it sends/receives** — passwords, messages, page content | ❌ **No** | **HTTPS/TLS** encrypts the content. You see the destination IP, not the data. |

So even in the HTTPS era, a MITM still reconstructs your **entire browsing + app map** from
DNS alone — unless DNS is encrypted too.

**If the device is idle, you capture almost nothing** — the attack isn't "failing", there's
just no traffic. Generate some to see results.

### Parsing the capture

```bash
# strip colour codes, then pull DNS lookups for the target
sed -r 's/\x1b\[[0-9;]*m//g' capture.log \
  | grep 'net.sniff.dns' \
  | sed -E 's/.*<PHONE_IP> : //; s/ is .*//' | sort -u
```

---

## 🛡️ Defense (try it, then re-run the attack and watch it fail)

1. **Encrypt your DNS** — on the phone: **Settings → Private DNS → `dns.google`** (or
   `one.one.one.one`). Now DNS goes over DoT/DoH and the domain list above goes **blank**.
2. **On managed switches:** enable **Dynamic ARP Inspection (DAI)** + DHCP snooping — the
   switch drops forged ARP.
3. **Use a VPN** on untrusted networks — wraps *all* traffic, DNS included.
4. Prefer networks with **client isolation** so devices can't ARP-poison each other.

Full steps: **[07-defenses.md](07-defenses.md)**.

➡️ Finish safely: **[06-teardown-and-safety.md](06-teardown-and-safety.md)**
