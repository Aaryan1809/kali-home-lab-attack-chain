# 03 — Cracking the hash with `hashcat`

**Goal:** turn the NetNTLMv2 hash captured in [Phase 2](02-responder-llmnr.md) back into a
plaintext password.

---

## How password cracking actually works

A hash is **one-way** — you can't reverse the maths. So you don't *reverse* it, you **guess**:

1. Take a candidate password from a wordlist (e.g. `summer2024`).
2. Hash it **the exact same way** Windows did (same algorithm + the server challenge).
3. Compare to the captured hash. Match → that's the password.

GPUs do this **billions of times per second**, so any password that's short, common, or in a
known wordlist falls quickly.

---

## The command

```bash
hashcat -m 5600 hash.txt /usr/share/wordlists/rockyou.txt
```

| Part | Meaning |
|------|---------|
| `-m 5600` | **Hash mode 5600 = NetNTLMv2** (the type Responder captures). Each hash type has a mode number. |
| `hash.txt` | The file with the captured hash line from Phase 2. |
| `rockyou.txt` | The classic wordlist (~14 million leaked passwords), ships with Kali. |

First-time wordlist prep (it's gzipped on a fresh Kali):

```bash
sudo gunzip -k /usr/share/wordlists/rockyou.txt.gz
wc -l /usr/share/wordlists/rockyou.txt      # ~14,344,392 passwords
```

Useful extra flags:

| Flag | Meaning |
|------|---------|
| `-w 3` | Workload profile "high" — go faster (uses more of the machine). |
| `--show` | Re-print an already-cracked password from the potfile (don't re-crack). |
| `-a 3 '?d?d?d?d'` | **Mask/brute-force** mode: here, all 4-digit numbers. Great for short PINs. |
| `-r rules/best64.rule` | Apply mutation **rules** to each word (e.g. `password` → `P@ssw0rd!`). |

## Reading the result

hashcat prints the cracked value **after the last colon** on the hash line:

```
LABUSER::LABPC:1122...:A1B2...:0101...000000:Summer2024!
                                              └────┬────┘
                                        the plaintext password
```

> 🧠 **Lesson — length beats complexity.** A 4-digit PIN or a `rockyou` word cracks in
> *milliseconds*. A random 4-word passphrase like `correct-horse-battery-staple` is not in
> any wordlist and would take **longer than the age of the universe** to brute-force. The
> single best personal defense is **long, unique passphrases + a password manager**.

---

## 🛡️ Defense

- Long passphrases (≥ 16 chars) make the captured hash **uncrackable in practice**.
- Don't reuse passwords — one cracked hash shouldn't open other accounts.
- Prefer **key-based / passwordless / MFA** auth where possible.

Full steps: **[07-defenses.md](07-defenses.md)**.

➡️ Next: **[04-honeypot.md](04-honeypot.md)**
