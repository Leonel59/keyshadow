<p align="center">
  <img src="docs/screenshots/hero-red-alert.jpg" alt="KEYSHADOW // 0x41 — Zero-Content Detection of Human-Mimicking AI Agents in SSH Sessions Within 10 Seconds" width="100%" />
</p>

```text
┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│ ●  root@fedora-lab:~/keyshadow — tty/pts0 — sshd [ACTIVE]                       [0x41]  [≤10.0s]  │
├───────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                   │
│   ██╗  ██╗███████╗██╗   ██╗███████╗██╗  ██╗ █████╗ ██████╗  ██████╗ ██╗    ██╗                    │
│   ██║ ██╔╝██╔════╝╚██╗ ██╔╝██╔════╝██║  ██║██╔══██╗██╔══██╗██╔═══██╗██║    ██║                    │
│   █████╔╝ █████╗   ╚████╔╝ ███████╗███████║███████║██║  ██║██║   ██║██║ █╗ ██║                    │
│   ██╔═██╗ ██╔══╝    ╚██╔╝  ╚════██║██╔══██║██╔══██║██║  ██║██║   ██║██║███╗██║                    │
│   ██║  ██╗███████╗   ██║   ███████║██║  ██║██║  ██║██████╔╝╚██████╔╝╚███╔███╔╝                    │
│   ╚═╝  ╚═╝╚══════╝   ╚═╝   ╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═════╝  ╚═════╝  ╚══╝╚══╝                     │
│                                                                                                   │
│   > Zero-Content Detection of Human-Mimicking AI Agents in SSH Sessions Within 10 Seconds         │
│   > SAME_SSH_KEY  ::  DIFF_BEHAVIOR  ::  ZERO_PASSWORDS_STORED  ::  ACTIVE_SANDBOX_RESPONSE       │
│                                                                                                   │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘
```

<p align="center">
  <img src="https://img.shields.io/badge/CLASSIFICATION-0x41%20%2F%2F%20RESEARCH-050505?style=for-the-badge&labelColor=facc15" alt="0x41 Research" />
  <img src="https://img.shields.io/badge/WINDOW-%E2%89%A4%2010%20SECONDS-ff1e42?style=for-the-badge&labelColor=050505" alt="10 Seconds" />
  <img src="https://img.shields.io/badge/PRIVACY-ZERO--CONTENT-22ff7a?style=for-the-badge&labelColor=050505" alt="Zero-Content" />
  <img src="https://img.shields.io/badge/HOST-FEDORA%20LINUX-51a2da?style=for-the-badge&labelColor=050505" alt="Fedora Linux" />
  <img src="https://img.shields.io/badge/LICENSE-MIT-ece8df?style=for-the-badge&labelColor=050505" alt="MIT" />
</p>

<p align="center">
  <a href="#-hello-friend"><code>[01 // BRIEFING]</code></a> ·
  <a href="#-threat-model--4-actors"><code>[02 // ACTORS]</code></a> ·
  <a href="#-system-architecture"><code>[03 // ARCH]</code></a> ·
  <a href="#-interactive-panel"><code>[04 // DEMO]</code></a> ·
  <a href="#-roadmap"><code>[05 // ROADMAP]</code></a> ·
  <a href="#-zero-content-manifest"><code>[06 // ETHICS]</code></a>
</p>

---

## `> hello, friend.`

```text
[23:59:01] sshd[1337]: Accepted publickey for operator from 192.168.1.42 port 54102 ssh2
[23:59:01] keyshadow:  valid key != valid human.
[23:59:03] keyshadow:  measuring inter-keystroke delta (ms), typos, command cognition...
[23:59:08] keyshadow:  σ=9.2ms | CV=0.11 | typos=0 | seq=[ls,cd,cat,grep]
[23:59:09] ALERT:      [!] HUMAN-MIMICKING AGENT DETECTED  -->  routing to silent sandbox.
```

> **The firewall passed. The SSH key passed. The logs look clean.**  
> That is the exact moment traditional security goes blind.

<p align="center">
  <img src="docs/keyshadow-live-sim.svg" alt="KEYSHADOW Live Intercept Simulation — 10s SSH Detection" width="100%" />
</p>

**KEYSHADOW** is an experimental cybersecurity research project built around a single brutal question:

> ***If an attacker —or an AI terminal agent— steals your exact SSH key, can we catch them in ≤ 10 seconds just by how they type?***

Without storing **a single password**. Without logging **a single line of sensitive text**. Only **time**, **hesitation**, **error**, and **command rhythm**.

---

## `02 // THREAT MODEL — 4 ACTORS`

Classical keystroke papers only fought naive bots (`sleep 0.05`). **KEYSHADOW** puts **four actors** behind the **exact same valid SSH key** on a real Fedora Linux server:

```text
┌───────────────────┬──────────────────────────┬───────────────────────────────────┬───────────┐
│ ACTOR             │ IDENTITY                 │ BEHAVIORAL SIGNATURE              │ THREAT    │
├───────────────────┼──────────────────────────┼───────────────────────────────────┼───────────┤
│ [01] HUMAN        │ Legitimate operator      │ Organic bursts, cognitive pauses, │ [ALLOWED] │
│                   │ (authorized SSH key)     │ natural typos + Backspace rhythm  │           │
├───────────────────┼──────────────────────────┼───────────────────────────────────┤           │
│ [02] CLASSIC BOT  │ Bash / Expect / Paramiko │ Mechanical intervals, ultra-low   │ [HIGH]    │
│                   │ automated scripts        │ variance (CV), instant chains     │           │
├───────────────────┼──────────────────────────┼───────────────────────────────────┤           │
│ [03] AI AGENT     │ Standard LLM terminal    │ Near-zero hesitation, spotless    │ [HIGH]    │
│                   │ agent / tool runner      │ flags, efficient recon sequences  │           │
├───────────────────┼──────────────────────────┼───────────────────────────────────┤           │
│ [04] MIMIC AI     │ Evasive agent injecting  │ Synthetic jitter + scripted fake  │ [EXTREME] │
│      (BOSS LEVEL) │ random delays & typos    │ typos attempting to clone human   │           │
└───────────────────┴──────────────────────────┴───────────────────────────────────┴───────────┘
```

---

## `03 // SYSTEM ARCHITECTURE`

```text
   ╔════════════════════════════╗
   ║   PC WINDOWS  (CLIENT)     ║
   ║   ─────────────────────    ║
   ║   [01] Human  [02] Bot     ║
   ║   [03] AI     [04] Mimic   ║
   ║   * same valid SSH key *   ║
   ╚═════════════╦══════════════╝
                 ║  encrypted SSH (tcp/22)
                 ▼
   ╔════════════════════════════╗       ╔════════════════════════════╗
   ║   FEDORA LINUX  (TARGET)   ║       ║   ZERO-CONTENT FILTER      ║
   ║   ─────────────────────    ║──────▶║   ─────────────────────    ║
   ║   sshd + ForceCommand      ║       ║   [x] NO passwords         ║
   ║   collector_pty.py         ║       ║   [x] NO raw payload text  ║
   ╚════════════════════════════╝       ║   [✓] ms deltas + Backspc  ║
                                        ║   [✓] abstract cmd tags    ║
                                        ╚═════════════╦══════════════╝
                                                      ║  sliding window (0s → 10s)
                                                      ▼
                                        ╔════════════════════════════╗
                                        ║   CLASSIFIER & VERDICT     ║
                                        ║   ─────────────────────    ║
                                        ║   μ  ·  σ  ·  CV  ·  burst ║
                                        ║   command n-grams (ls→cd)  ║
                                        ╚═════════════╦══════════════╝
                                                      ║
                           ┌──────────────────────────┴──────────────────────────┐
                           ▼                                                     ▼
                 [ SCORE >= THRESHOLD ]                                [ SCORE < THRESHOLD ]
                  ALLOW REAL SHELL  [✓]                                 STEP-UP AUTH  [!]
                                                                        OR SILENT SANDBOX  [☠]
```

---

## `04 // INTERACTIVE PANEL`

Open [`index.html`](./index.html) directly in any browser — **zero build step, zero backend, zero telemetry**:

- **`0x41 // Cyber Zine`** brutalist poster UI featuring the **`ALERT_CRIMSON` (`EXHIBIT [4.3.03]`)** emblem.
- Live **SSH Keystroke Analyzer**: type real commands (`ls -la`, `cd /etc`, `grep root`) to inspect your live **`μ`**, **`σ`**, **`CV`**, **Backspaces**, and real-time rhythm bars.
- Built-in adversary buttons:
  - **`Simular Bot clásico`** — mechanical low-variance script.
  - **`Simular IA Evasiva (Mimicry)`** — synthetic jitter + fake typo injection.
- Target **IEEE metrics**, confusion matrix, architecture schematic, and active-mitigation flow.

---

## `05 // ROADMAP`

```text
[✔] 01 // Brand identity (KEYSHADOW // 0x41) + ALERT_CRIMSON emblem
[✔] 02 // Full interactive showcase & browser keystroke detector (index.html)
[ ] 03 // lab/collector_pty.py  — Zero-content PTY telemetry daemon for Fedora Linux
[ ] 04 // lab/bot_simulator.py  — Classic bot + AI agent + evasive mimicry generator
[ ] 05 // lab/analyze_10s.py    — Cross-validated ML pipeline (Precision/Recall/F1/ROC-AUC)
[ ] 06 // Controlled real dataset + IEEE 6–8 page paper draft (paper.md)
```

---

## `06 // ZERO-CONTENT MANIFEST`

```text
[RULE_01]  All tests run strictly on AUTHORIZED, OWNED, ISOLATED lab machines.
[RULE_02]  Zero passwords, zero tokens, zero raw command payloads are ever stored.
[RULE_03]  Only inter-keystroke deltas (ms), backspace counts, and abstract categories exist on disk.
[RULE_04]  Built for defensive research, transparent benchmarking, and reproducible science.
```

---

```text
┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                                                   │
│    "control is an illusion — but cadence leaves a shadow."                                        │
│                                                                                                   │
│    KEYSHADOW // 0x41                                          github.com/Leonel59/keyshadow       │
│    Licensed under MIT (2026) · Luis Leonel Mejia Romero                                           │
│                                                                                                   │
└───────────────────────────────────────────────────────────────────────────────────────────────────┘
```
