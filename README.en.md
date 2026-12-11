<h1 align="center">AdroitHare8579</h1>

<p align="center">GitHub: ddtftx1</p>

<p align="center">I care about <i>how</i> a thing actually runs, not about how it looks.</p>

<p align="center"><a href="./README.md">简体中文</a> · <b>English</b></p>

---

## Repositories

### Termux toolbox

| Repo | What it is |
|---|---|
| [trux-toolbox-core](https://github.com/ddtftx1/trux-toolbox-core) | Main package. A Termux TUI toolbox written in Go + bubbletea: mirror switching across several package managers, a TUI file manager, downloads, DNS resolution and ping, file checksums. |
| [trux-toolbox-plugin-filemanager-ext](https://github.com/ddtftx1/trux-toolbox-plugin-filemanager-ext) | File manager add-on: archive handling, MD5·SHA verification, SAF local storage. |

Architecture rule: the main package does not grow. Each feature domain is split into its own add-on package, and stays language-agnostic.

### Security research

| Repo | What it is |
|---|---|
| [xiaodu-qinghe-v20-security-audit](https://github.com/ddtftx1/xiaodu-qinghe-v20-security-audit) | Unofficial security audit of preinstalled apps on the Xiaodu Qinghe learning phone V20 (Android 12 / Unisoc UMS9230): exposed-component inventory, 26 confirmed issues, PoCs, and a usability assessment of CVE-2024-31317. Authorized security research only. |

### Graphics and games

| Repo | What it is |
|---|---|
| [127M-Token-Maze](https://github.com/ddtftx1/127M-Token-Maze) | A 3D maze (Three.js), 100% written by AI. Phase one cost ¥19.6; the agent-compatible rewrite in phase two cost ¥2.1. The human traced SVGs and pressed Enter. [Live demo](https://3dgames.mydesktop2026.dpdns.org) |
| [-mc-zhengren-java](https://github.com/ddtftx1/-mc-zhengren-java) | "Zhengren Master" — a Minecraft prank mod: 571 prank events, 14 categories, 5 cruelty tiers. |
| [mindbreak-1.0.0](https://github.com/ddtftx1/mindbreak-1.0.0) | "Mindbreak" — a Minecraft 1.21.1 + Fabric server-side-only mod that messes with you every 8–25 seconds on average, without actually crashing the game. |

### Tools

| Repo | What it is |
|---|---|
| [mixbox](https://github.com/ddtftx1/mixbox) | A multi-algorithm image obfuscation / deobfuscation launcher with pluggable backends in several languages. It only dispatches; it does not implement the algorithms itself. |

---

## Stack

| Layer | Content |
|---|---|
| Languages | Go, Java, JavaScript, Python, Smali, Shell |
| Focus | Termux TUIs (bubbletea), Fabric / Minecraft mods, Three.js frontends, Android component auditing and PoCs |
| Engineering | Git workflow, deb packaging, consistency-check scripts |

---

## How I work

A few rules I keep across projects. They are listed here because they are the reason the repos above look the way they do:

1. **No unverified conclusions.** Severity, exploitability and compatibility come from actual measurement. If the primary path does not hold, it is written down as "does not hold" — never padded to look like it does.
2. **Documentation before code.** Naming, directory layout and interface boundaries get written down before anything is built.
3. **Misjudgements are corrected in the open.** A wrong severity gets changed back, with the edit history kept. Nothing is quietly deleted.
4. **Numbers must reconcile.** Every count, version and status in a document has to match a script output or a commit record.

---

## Contact

- Email: `ddtftx1@outlook.com`
- GitHub issues preferred — any repo, anytime

---

<sub>This repository holds the profile only. Code and documentation are committed together inside each project repo.</sub>
