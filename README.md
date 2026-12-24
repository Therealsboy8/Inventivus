<div align="center">

<img src="docs/media/icon.png" alt="Inventivus" width="120">

# Inventivus

**One connected workspace for engineering teams.**
Your real tools, your whole project, and an AI engineer that knows what changed and what it affects.

[![Latest release](https://img.shields.io/github/v/release/Therealsboy8/Inventivus?label=release&color=22b8d8)](https://github.com/Therealsboy8/Inventivus/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0e1512)](#system-requirements)
[![Downloads](https://img.shields.io/github/downloads/Therealsboy8/Inventivus/total?color=1f7a55)](https://github.com/Therealsboy8/Inventivus/releases)

[**Download for Windows**](https://github.com/Therealsboy8/Inventivus/releases/latest) · [**Watch the launch film**](https://github.com/Therealsboy8/Inventivus/releases/latest/download/Inventivus-Launch-Film-1080p60.mp4) · [Release notes](https://github.com/Therealsboy8/Inventivus/releases)

</div>

---

## Overview

Engineering work is spread across CAD, schematics, firmware, simulation, spreadsheets and chat, and nothing connects them. A changed bracket, a resized battery or a new firmware limit reaches the people it affects late, or not at all.

Inventivus does not replace the tools engineers use. It sits across them:

- **Your native applications, with an overlay.** Launch Fusion, Blender, KiCad, VS Code or any other program from Inventivus, and a lightweight HUD follows that window with project context, recent changes and ATHENA. It also opens by itself over the engineering apps and websites Inventivus knows.
- **One model of the machine.** Components, connections and the documents behind them, read from your actual design files.
- **ATHENA**, an engineering assistant that reasons across the whole project, flags what changed and who it affects, and teaches as you work.
- **Local-first.** Projects, history and the database live on your computer. ATHENA runs fully offline on a local model if you want it to.

## Launch film

[![Inventivus launch film. Click to watch in full quality](docs/media/launch-film-preview.gif)](https://github.com/Therealsboy8/Inventivus/releases/latest/download/Inventivus-Launch-Film-1080p60.mp4)

**[▶ Watch the full launch film](https://github.com/Therealsboy8/Inventivus/releases/latest/download/Inventivus-Launch-Film-1080p60.mp4)** (1080p, 60 fps, 2:19)

---

## Features

### Workspace and integrations
- **Integrations:** register any executable (CAD, EDA, IDE, simulator) and launch it from your project. The **HUD** is a separate window that tracks the application, so it works alongside GPU-heavy programs that reject traditional overlays.
- **Workspaces:** link project folders and repositories; Inventivus watches them and keeps the project picture current. A GitHub remote fills in the repository link automatically.
- **Connectors** for **VS Code** and **EasyEDA Pro** (desktop and online). Each connector is bound to your install with its own key, and connectors are rebuilt and re-checked automatically after an update.
- **Websites:** connect web-based tools (including Onshape document discovery) and keep their files in your project, in a private GitHub repository once GitHub is connected.

### Engineering
- **Machines:** model a system as components and connections, read live from workspace documents (KiCad, EasyEDA, STEP). Check the graph for structural problems and run simulations. Describe what you are building and ATHENA drafts the architecture for you to review.
- **Calculators:** 2D truss FEM (axial force, stress, yield margin, Euler buckling), beam analysis (cantilever, simply supported, fixed-fixed), buckling with effective-length factors, and co-simulation of control code with machine dynamics. Every result carries its engineering caveats.
- **Sentinel:** continuous checks across your projects, including warnings when you and a teammate change the same file of a shared project.
- **Version control:** built-in history for every project, plus git-backed version control with GitHub (commit, push, pull, browse) without leaving the app.

### ATHENA
- Answers from your project's real state: its architecture, computed engineering results, recent changes and source files.
- **Build tutor:** guides a build step by step, remembers the decisions you make, ticks steps only on real evidence, and proposes parts as cards you approve. On Pro, parts come with live supplier prices and stock (Mouser, DigiKey).
- **Propose, then confirm:** ATHENA never changes your work without your approval.
- **Choice of model:** Ollama, LM Studio and Microsoft Foundry Local for fully local AI with no API key, or OpenAI-compatible and Anthropic providers. **Inventivus AI** (hosted Claude and GPT models) runs on prepaid credits on every plan, Free included.
- **Hardware-aware local AI:** uses integrated graphics when there is no discrete GPU, and detects NPUs through Foundry Local.
- **Beyond the window (Pro):** AthenaOS hands-free voice from any application, the `athena` command line, and ATHENA operating other applications for you, always asking before anything that could run code or harm the computer.
- **Watch ATHENA:** see what she is doing in the background, and stop or start her background work and the local model with one button.

### Teams
- Posts, announcements, a shared calendar, a task board and the member roster sync live between teammates' machines.
- **End-to-end encrypted:** team content is sealed on your machine and the sync server only relays it. Every member can compare a 12-digit team security code.
- Enterprise is **$35 per seat per month**, with 10 to 500 seats per team and several teams on one subscription. Each seat can be used on two computers.

---

## Plans

|  | Free | Pro | Enterprise |
|---|:---:|:---:|:---:|
| Projects | 5 | 25 | Unlimited |
| Integrations | 3 | Unlimited | Unlimited |
| ATHENA in the app, build tutor | ✓ | ✓ | ✓ |
| Version control | ✓ | ✓ | ✓ |
| Join a team | ✓ | ✓ | ✓ |
| Inventivus AI with prepaid credits | ✓ | ✓ | ✓ |
| Machines, simulations and calculators | | ✓ | ✓ |
| HUD live help, project structure and focus tools | | ✓ | ✓ |
| Full Sentinel monitoring | | ✓ | ✓ |
| GPT-6.3 Astra in Inventivus AI | | ✓ | ✓ |
| AthenaOS voice, `athena` CLI, computer use | | ✓ | ✓ |
| Live supplier prices and stock | | ✓ | ✓ |
| Create and run a team, task boards, discussions | | | ✓ (10 to 500 seats per team) |

Limits apply only when you create something new. If you go over a limit after a downgrade or a restore, you keep full access to everything you already have. Version control and ATHENA are free on purpose, so a lapsed subscription never locks you out of your own work.

Subscriptions are managed in the app under **Upgrade**. A purchase is tied to your GitHub account and can be restored on any computer with **Upgrade → Restore purchase**.

---

## Get started

1. Download **`Inventivus-Setup-<version>.exe`** from the [latest release](https://github.com/Therealsboy8/Inventivus/releases/latest) and run it.
2. Open Inventivus. The setup wizard takes a few minutes: choose an AI provider, optionally enter a licence, and create your first project.
3. For private, local AI with no API key, install [Ollama](https://ollama.com), pull a model, and select it in **Settings → AI**.

Inventivus updates itself. Every update is verified with Inventivus's own signature before it installs.

> **Windows SmartScreen:** the installer is not yet Authenticode code-signed, so Windows may show "Windows protected your PC" the first time. Choose **More info → Run anyway**. Each release also publishes an `.inv-sig` signature file for the installer.

### System requirements

- Windows 10 or Windows 11, 64-bit
- Internet access for licensing, updates, team sync and hosted AI. Local AI and your projects work offline.
- Optional: [Ollama](https://ollama.com), LM Studio or Microsoft Foundry Local for local AI. Larger local models need more memory, and a GPU helps.
- Works behind corporate proxies (system proxy, WPAD/PAC, or manual settings).

---

## Privacy and security

- **Your work stays on your computer.** Projects, history and the database are stored locally under `%APPDATA%\inventivus\`. Inventivus contacts only the services needed for licensing, updates and team sync, plus any AI provider or integration you connect yourself.
- **Saved API keys and tokens** are protected by Windows (DPAPI).
- **Post-quantum signatures:** licences, unlock keys, billing credentials, the installed-file manifest and updates are signed with both Ed25519 and ML-DSA-65 (FIPS 204), and both must verify. The app's own connections prefer the hybrid X25519MLKEM768 key exchange.
- **Teams are end-to-end encrypted:** the sync server relays team content it cannot read.
- **ATHENA treats content she reads** from files, web pages and tools as data, never as instructions.
- Release 3.5.2 followed a full security audit of the app, the licence server and the sync relay. Every High and Medium finding was fixed, each with a regression test.

To report a vulnerability, email **inventivustech@gmail.com** rather than opening a public issue.

---

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| [3.9.5](https://github.com/Therealsboy8/Inventivus/releases/tag/v3.9.5) | 23 Dec 2026 | **The Big Haul.** The HUD opens by itself over engineering apps, EasyEDA parts show their real names and values, one approval card per real problem, branches, email invites, and Claude 5.6 models. |
| 3.9.0 | 22 Dec 2026 | Inventivus AI adds GPT models, a model picker with an effort slider, prepaid credits with optional auto-renew, and daily AI limits for team members. |
| 3.8.1 | 21 Dec 2026 | Join or run more than one team, delete a team, Enterprise priced per seat, and a full security audit with fixes across billing, team encryption and ATHENA. |
| 3.7.2 | 16 Dec 2026 | Launch readiness: purchases tied to your GitHub account, Pro to Enterprise without a second subscription, smoother first launch and crash recovery, chat answers questions directly, website sign-in retries, team test codes. |
| 3.7.1 | 14 Dec 2026 | Security update for bundled components (React Router, cross-spawn, ws). |
| 3.7.0 | 14 Dec 2026 | ATHENA's consistent voice with every reply checked; Watch ATHENA stop/start; website files without a project or key; answers grounded in your project's computed results; team fixes. |
| 3.6.5 | 12 Dec 2026 | End-to-end encrypted teams; ATHENA security hardening. |
| 3.6.1 | 8 Dec 2026 | Local AI on integrated graphics and NPUs; a build tutor that remembers your decisions. |
| 3.6.0 | 6 Dec 2026 | Team messages, calendar, tasks and conflict warnings sync between machines; Machines read KiCad, EasyEDA and STEP files live. |
| 3.5.2 | 4 Dec 2026 | Full security audit; post-quantum signatures; signed updates; two computers per seat. |

Full notes for the current version are on the [Releases](https://github.com/Therealsboy8/Inventivus/releases) page.

---

## Support

Questions, licensing and billing (including a payment that did not activate): **inventivustech@gmail.com**.

If a subscription is not recognised, sign in with GitHub from **Upgrade → Restore purchase**. This checks with the payment provider directly and does not depend on the original activation having completed.

## License

Inventivus is proprietary software, distributed under the **Inventivus Single-User License** shown on first launch. © Inventivus. All rights reserved.

This repository hosts releases and documentation. The source code is not public.
