# Cybersecurity Home Lab — Documentation

Personal cybersecurity research conducted on owned devices in an isolated home lab environment. Part of a self-study portfolio alongside a Computer Engineering degree (ABET-accredited, Ilia State University).

All labs were performed on personally owned hardware. No unauthorized systems were targeted.

---

## Labs

### 1. WPA2 Handshake Capture & Evil Twin (Fluxion)
**File:** `eviltwin_wpa2_lab.md`

Covers:
- WPA2 4-way handshake capture (passive and active/deauth methods)
- Offline password cracking with RockYou, custom wordlists, and Crunch pattern generation
- Evil Twin attack using Fluxion with captive portal social engineering
- Why standard packet capture fails against WPA2 (the crypto is not broken — social engineering is used instead)
- Hardware requirements: RTL8812AU vs Intel 8265 capabilities
- Detection and mitigation analysis

---

### 2. Living-Off-the-Land (LotL) Post-Exploitation Research
**File:** `lotl_rat_lab.md`

Covers:
- What LotL attacks are and why they evade detection
- Using `mshta.exe` (Microsoft-signed binary) as a payload delivery vector
- Meterpreter session handling and post-exploitation capabilities
- Why HTTPS on port 443 bypasses Windows Defender while raw TCP on non-standard ports does not
- VNC vs RDP analysis — why RDP is the correct approach and why Meterpreter's built-in VNC fails
- Cleanup procedures
- Honest documentation of lab limitations (physical access requirement, partial Defender disabling)

---

## Hardware

| Hardware | Role |
|---|---|
| HP EliteBook i7 7th Gen | Attacker machine (Kali Linux, USB persistence) |
| RTL8812AU USB adapter | Monitor mode, packet injection, AP mode |
| 64GB SanDisk USB | Kali Linux persistent installation |
| Personal Windows 11 device | Target machine (owned by researcher) |

---

## Methodology Note

Every lab document includes an **honest limitations section**. This is intentional — understanding what an attack does *not* achieve in a real environment is as important as understanding what it does. Inflating lab results is the fastest way to build false confidence in a real engagement.

---

## Live Projects (Web Development)

- **espforsports.com** — Sports-English learning PWA (React, TypeScript, Firebase, BOG payments)
- **registration.taekwondo.ge** — Federation athlete registration platform (React, TypeScript, Firebase, BOG payments)

---

*CE undergraduate | Ilia State University, Tbilisi, Georgia*
