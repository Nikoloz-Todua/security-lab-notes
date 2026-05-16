# Living-Off-the-Land (LotL) Post-Exploitation Lab
> **Scope:** Personal home lab only. Both devices owned by the researcher. Conducted for educational purposes as part of a cybersecurity self-study portfolio.

---

## Lab Environment

| Item | Detail |
|---|---|
| Attacker | Kali Linux (USB persistence) |
| Target | Windows 11 (personal device) |
| Network | Isolated home network, same subnet |
| Windows Defender | Partially disabled for TCP payload test; HTTPS payload bypassed it without disabling |

> **Lab limitation:** Initial payload execution required physical access to the target. A real-world attack vector would use phishing or a macro. Documented as a known gap and improvement area.

---

## Concept: What is Living-Off-the-Land (LotL)?

LotL attacks use **legitimate tools already present on the victim OS** to execute malicious code — no executable dropped to disk, no USB transfer, no browser download prompt.

In this lab: `mshta.exe` (a Microsoft-signed binary) was used to fetch and execute a payload entirely in memory.

```
┌─────────────┐     mshta fetches HTA      ┌──────────┐
│   Attacker  │ ◄─────────────────────────  │  Target  │
│   (Kali)    │ ──── reverse connection ──► │ (Win 11) │
└─────────────┘       port 443 / 4444       └──────────┘
```

**Why it is effective:**
- No EXE written to disk
- Uses a Microsoft-signed binary — bypasses basic allowlisting
- HTTPS on port 443 blends with normal web traffic
- Hard to detect without behavioral analysis tools

---

## Phase 1 — Reconnaissance

Identify attacker IP on the local network interface before setting up the listener.

---

## Phase 2 — HTA Server Setup (Attacker)

Used Metasploit's `hta_server` module to host a malicious HTA file.

- Module: `exploit/windows/misc/hta_server`
- Payload: `windows/meterpreter/reverse_https`
- Port: 443 (HTTPS — blends with normal traffic)
- Server port: 8080 (serves the HTA file)

The module generates a URL pointing to the `.hta` file hosted on the attacker machine.

---

## Phase 3 — Payload Execution (Target)

On the Windows target, `mshta.exe` was invoked via the Run dialog (`Win + R`) with the generated HTA URL.

- A blank window flashes briefly — normal behavior for mshta
- Payload executes entirely in memory
- No file written to disk

> **Note:** In a real attack scenario this step would be delivered via phishing email, malicious document macro, or drive-by download — not manual execution.

---

## Phase 4 — Session Handling (Attacker)

Meterpreter session established on the attacker machine after the target executed the payload.

---

## Phase 5 — Post-Exploitation Capabilities Tested

| Capability | Method | Result |
|---|---|---|
| Live screen view | `screenshare` module | Real-time desktop via browser |
| Webcam snapshot | `espia` module → `webcam_snap` | Photo captured |
| Desktop screenshot | `screenshot` | Image saved to attacker |
| Shell access | `shell` | Full Windows CMD access |

---

## Phase 6 — Remote Desktop (RDP) vs VNC Analysis

### Why VNC Failed
Meterpreter's built-in VNC module pushes raw uncompressed pixel data — extremely laggy, unreliable mouse input. Also flagged by Windows Smart App Control (unsigned binary dropped to temp folder).

### RDP Approach (Correct Method)

When session ran with Administrator privileges:

1. Created a local user account on target
2. Added user to Administrators and Remote Desktop Users groups
3. Enabled RDP via registry modification
4. Added firewall rule to allow port 3389
5. Started TermService
6. Connected via `xfreerdp` from attacker

**Result:** Full mouse, keyboard, clipboard access. No lag. No AV flagging (RDP is a built-in Windows service).

### Cleanup Performed After Lab
- Deleted created user account
- Removed added firewall rule
- Re-enabled Windows Defender
- Closed all Meterpreter sessions

---

## Payload Comparison

| Payload | Port | Windows Defender | Result |
|---|---|---|---|
| `reverse_tcp` | 4444 (non-standard) | Detected and blocked | Session dropped |
| `reverse_https` | 443 (standard HTTPS) | Not detected | Stable session |

**Key insight:** Non-standard ports are an immediate behavioral flag. Port 443 HTTPS traffic is indistinguishable from normal web traffic at the network level without deep packet inspection.

---

## VNC vs RDP Comparison

| Method | Speed | Input | Defender | Verdict |
|---|---|---|---|---|
| Meterpreter VNC | Very slow | Broken | Flagged by Smart App Control | Not usable |
| RDP (via shell) | Fast | Full | No issue (built-in service) | Correct approach |

---

## What This Lab Demonstrates

- How LotL techniques abuse trusted OS binaries to avoid detection
- Why HTTPS payloads on standard ports evade basic AV compared to raw TCP
- Why RDP is preferable to third-party remote control tools from an evasion perspective
- The difference between what works in theory vs what Windows Defender/Smart App Control catches in practice
- Importance of cleanup procedures after authorized testing

---

## Honest Limitations

- Physical access was required for initial execution — not a fully remote attack chain
- Windows Defender had to be partially disabled for the TCP payload test (HTTPS test ran without disabling it)
- Lab was conducted on personally owned devices on a personal network
- Next logical step: study phishing-based delivery or macro-based execution to complete the attack chain without physical access

---

## Tools Used

| Tool | Purpose |
|---|---|
| Metasploit (`hta_server` module) | Host malicious HTA file |
| `mshta.exe` | Microsoft-signed LotL delivery binary |
| Meterpreter | Post-exploitation framework |
| `xfreerdp` | RDP client (Kali Linux) |
| `espia` (Meterpreter extension) | Webcam access module |

---

*Conducted on personally owned devices for educational and portfolio purposes. CE undergraduate cybersecurity self-study lab.*
