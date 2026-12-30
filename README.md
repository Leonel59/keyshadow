<p align="center">
  <img src="docs/screenshots/hero.jpg" alt="KEYSHADOW // 0x41 — Zero-Content Detection of Human-Mimicking AI Agents in SSH Sessions Within 10 Seconds" width="100%" />
</p>

<h1 align="center">KEYSHADOW</h1>

<p align="center">
  <strong>Zero-Content Detection of Human-Mimicking AI Agents in SSH Sessions Within 10 Seconds</strong><br />
  <em>Detección conductual de agentes de IA evasivos en sesiones SSH reales (Fedora Linux) sin almacenar contraseñas ni contenido sensible.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Research%20Prototype-facc15?style=flat-square" alt="Status: Research Prototype" />
  <img src="https://img.shields.io/badge/Window-%E2%89%A410s%20Detection-ff1e42?style=flat-square" alt="10s Detection Window" />
  <img src="https://img.shields.io/badge/Privacy-Zero--Content-22ff7a?style=flat-square" alt="Zero-Content Privacy" />
  <img src="https://img.shields.io/badge/Target%20OS-Fedora%20Linux-51a2da?style=flat-square" alt="Fedora Linux" />
  <img src="https://img.shields.io/badge/License-MIT-ece8df?style=flat-square" alt="MIT License" />
</p>

---

## Overview

**KEYSHADOW** investigates whether a lightweight behavioral detector running on a controlled **Fedora Linux SSH server** can distinguish **who is really typing behind the same valid SSH key** within the **first 10 seconds** of an interactive session — **without ever storing passwords, payloads, or raw command text**.

Unlike classical keystroke dynamics benchmarks focused only on naive bots (`sleep 0.05`), KEYSHADOW explicitly evaluates **four adversarial actors**:

| Actor | Description | Primary Signal |
|---|---|---|
| **Human (Legitimate)** | Authorized operator typing naturally on SSH | Variable inter-keystroke rhythm, cognitive pauses, organic typos/backspaces |
| **Classic Bot / Script** | Automated non-interactive or scripted SSH bursts | Ultra-low variance (`CV`), mechanical cadence, rigid command chains |
| **Standard AI Agent** | Autonomous terminal agent executing tasks | Clean syntax, fast burst transitions, minimal exploratory backtracking |
| **Human-Mimicking AI** | Evasive agent injecting random jitter & fake typos | Synthetic timing distribution vs. real motor/cognitive command patterns |

---

## Architecture (Planned Lab Setup)

```text
PC Windows (Client / Actors)         Fedora Linux (Target Server)
────────────────────────────         ────────────────────────────
  Human / Bot / AI / Mimic   ──SSH──▶  sshd + ForceCommand
     (same valid SSH key)                │
                                         ▼
                                 Zero-Content PTY Wrapper
                                 (deltas ms, backspaces, abstract cmd tags)
                                         │
                                         ▼
                                 Feature Window (0s → 10s)
                                 (μ, σ, CV, bursts, command n-grams)
                                         │
                                         ▼
                                 Classifier & Active Response
                                 (OK / Step-Up Auth / Silent Sandbox)
```

---

## Interactive Web Showcase (`index.html`)

Open [`index.html`](./index.html) directly in any browser (zero build step, zero backend required) to explore:

- **`0x41 // Cyber Zine`** visual identity with the **`ALERT_CRIMSON` (`EXHIBIT [4.3.03]`)** emblem.
- Methodology, Fedora + Windows architecture diagram, and target IEEE metrics.
- **Live browser keystroke analyzer**: type real commands, compare against **Classic Bot** and **Human-Mimicking AI** simulations, and inspect `μ`, `σ`, `CV`, backspaces, and real-time cadence bars.

---

## Roadmap

- [x] Project identity, visual showcase (`index.html`), and interactive keystroke demo
- [ ] `lab/collector_pty.py` — Zero-content SSH PTY telemetry collector for Fedora Linux
- [ ] `lab/bot_simulator.py` — Classic bot + standard AI + human-mimicking evasive agent
- [ ] `lab/analyze_10s.py` — Cross-validated classifier (`Precision`, `Recall`, `F1`, `ROC-AUC`, `FPR`) & IEEE figures
- [ ] Controlled real-world dataset & `paper.md` (IEEE 6–8 page draft)

---

## Ethics & Responsible Use

All experiments are conducted strictly on **authorized, isolated local lab machines** (personal Windows client + personal Fedora Linux SSH server). KEYSHADOW is designed with a **zero-content privacy model**: only timing deltas, backspace counts, and abstract command categories are logged.

## License

MIT — see [`LICENSE`](./LICENSE).
