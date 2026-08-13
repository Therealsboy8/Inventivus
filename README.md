# Inventivus 0.1.0 — Windows

**Engineering mission control.** Projects, structural calculators, machine
architectures, version control, and an AI assistant named Athena — in one desktop
app that runs entirely on your own machine.

---

## Download

| File | Edition | Size |
| ---- | ------- | ---- |
| `Inventivus-Setup-0.1.0.exe` | **Standard** — free tier, Pro unlocked by licence | 144 MB |
| `Inventivus-Unlocked-Setup-0.1.0.exe` | **Unlocked** — every feature on, no licence needed | 144 MB |

Most people want **Standard**. The two editions install side by side and do not
overwrite each other, so you can evaluate with Unlocked and keep Standard.

### Requirements

- Windows 10 or 11, 64-bit
- ~600 MB free disk space after install
- 8 GB RAM (16 GB recommended if you run a local AI model)
- No internet connection required for normal use
- Nothing else to install — no Node.js, no Python, no database

---

## Install

1. Run the `.exe`.
2. Windows SmartScreen may say **"Windows protected your PC."** This build is not
   code-signed yet. Click **More info → Run anyway**.
3. Choose an install directory (or accept the default).
4. Shortcuts are created on the Desktop and in the Start menu.

---

## First launch

**1 · Licence agreement.** The EULA is shown before anything else. Declining closes
the app.

**2 · Onboarding wizard**, four steps:

| Step | What it asks |
| ---- | ------------ |
| Welcome | Nothing — an overview |
| AI model | Which provider Athena should use (see below) |
| Licence | A licence token, if you have one. **Skippable** — you land on the free tier |
| Launch | Confirms and opens the app |

You can re-run onboarding at any time from **Settings**.

> Inventivus never asks for a card number, and there is no account to create. A
> licence token is a signed statement of entitlement, nothing more.

---

## Setting up Athena

Athena is the built-in assistant. Pick a provider during onboarding or later in
**Settings → AI**.

| Provider | What you need | Runs offline |
| -------- | ------------- | ------------ |
| **Ollama** *(recommended)* | Install from [ollama.com](https://ollama.com), then run `ollama pull llama3` | ✅ |
| **LM Studio** | Run LM Studio with its OpenAI-compatible server enabled | ✅ |
| **OpenAI** | Your API key | ✕ |
| **Anthropic** | Your API key | ✕ |

If you use a hosted provider, the key is stored encrypted on your machine and is
only ever sent to that provider. Requests go out from the app's local backend, not
from the interface, so the key never reaches the window you're looking at.

Skipping this step is fine — everything except Athena works without it.

---

## Free and Pro

| | Free | Pro |
| --- | --- | --- |
| Projects | up to 5 | unlimited |
| Integrations | up to 3 | unlimited |
| Version control (git + entity history) | ✅ | ✅ |
| Collaboration | ✅ | ✅ |
| HUD: status, activity, history, Athena | ✅ | ✅ |
| Calculators — truss FEM, beam, buckling, co-simulation | — | ✅ |
| Machines — architecture layout and simulation | — | ✅ |
| HUD live help, project structure, focus tools | — | ✅ |

**Version control and collaboration are free on purpose.** If a subscription lapses
you can still open every project and reach its full history.

**Limits apply to creating things, not keeping them.** If you drop from Pro to free
holding nine projects, all nine stay open and editable — you just can't add a tenth
until you're back under the cap or back on Pro.

### Getting Pro

1. Open **Upgrade** in the sidebar and click **Upgrade to Pro**. Checkout opens in
   your browser. The current price and any trial are shown before you pay.
2. You'll receive a **licence token**.
3. Paste it into **Settings → Billing** (or the Licence step of onboarding).

The token is checked cryptographically, refreshes itself while you're online, and
keeps working offline. Manage or cancel your subscription through the billing
portal, reachable from the same Upgrade screen.

---

## Using the app

- **Mission** — telemetry and status across your projects.
- **Projects** — create, invite teammates, join a shared project, track status.
- **Calculators** — truss FEM, beam, buckling, and co-simulation, with live charts.
- **Machines** — lay out an architecture and drive simulations from it.
- **Version control** — real git repos plus entity-level history, per project.
- **Integrations** — register any program (CAD tool, simulator, terminal) by its
  executable path, launch it, and get a HUD in front of it.
- **Athena** — full page, or a floating dock anywhere in the app.
- **Search** — press <kbd>Ctrl</kbd>+<kbd>K</kbd> for the command palette.

### The HUD

Launch an integration and a small heads-up display appears in front of it, showing
teammates, recent history, and Athena with that application as context.

Click anywhere on the strip to expand or collapse it. Drag the grip on the left to
move it; the `—` button minimises it to a handle. Size, opacity, corner, and which
panels appear are all in **Settings → HUD**.

**Four behaviours that are intentional, not faults:**

- The HUD **hides when its application is minimised** and returns with it.
- **Clicking the HUD brings that application forward** — the two travel together.
- An application that pins itself on top (a licensing prompt, a media player)
  **wins**. The HUD is one Alt+Tab away.
- **Exclusive-fullscreen** DirectX composites nothing over it, HUD included. Switch
  the application to borderless-windowed.

The HUD is Windows-only. Launched applications keep running if you close
Inventivus, so quitting can never take down a CAD session with unsaved work.

### Keyboard

| Shortcut | Action |
| -------- | ------ |
| <kbd>Ctrl</kbd>+<kbd>K</kbd> | Command palette / global search |
| <kbd>Esc</kbd> | Close palette or dialog |
| <kbd>Enter</kbd> | Send to Athena |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | New line in the Athena composer |

The HUD deliberately has **no global shortcut** — every chord worth having is
already in use by the CAD tools it sits over.

---

## Your data

Everything lives in one folder outside the install directory:

```
%APPDATA%\Inventivus\
├── inventivus.db        Projects, history, simulation runs, search index
├── config.enc           Your settings and AI key — AES-256-GCM encrypted
└── .inventivus.key      The key that decrypts it, generated on first launch
```

*(The Unlocked edition uses `%APPDATA%\Inventivus Unlocked\`.)*

**To back up**, copy that whole folder while the app is closed. Both files are
needed — `config.enc` cannot be read without `.inventivus.key`.

**Uninstalling does not delete it.** Reinstalling picks your work back up. To
remove everything, delete the folder by hand after uninstalling.

### What leaves your machine

| | |
| --- | --- |
| Projects, files, simulations, history | **Never leave.** No cloud storage, no telemetry, no analytics |
| Athena messages | Only to the provider you chose. Nowhere at all with Ollama or LM Studio |
| Payment | Handled by Stripe in your browser. The app never sees a card number |
| Collaboration | Only when you explicitly join a shared project |

---

## Updating

Download the newer installer and run it over your existing install. Your data
folder is untouched. There is no auto-updater in 0.1.0.

---

## Troubleshooting

**SmartScreen blocks the installer.**
Expected — the build isn't code-signed. **More info → Run anyway.**

**The app opens to a blank window, or reports a backend error.**
Inventivus runs a small local server as a child process; it restarts itself up to
five times before giving up. Quit fully and reopen. If it persists, check
`%APPDATA%\Inventivus\app.err.log` and include it in a bug report.

**Athena says no model is configured.**
Set a provider in **Settings → AI**. If you picked Ollama, confirm it's running —
open `http://localhost:11434` in a browser — and that you've pulled a model
(`ollama pull llama3`).

**A launched app has no HUD.**
Some launchers hand off to a different process (Store apps, Autodesk updater shims,
Java apps). Inventivus also matches on executable name, but a few will still slip
past. The app itself launches normally regardless.

**The HUD won't come to the front over an elevated app.**
Windows refuses to let a normal-privilege window sit in front of an elevated one.
Run Inventivus as administrator, or the CAD tool without elevation.

**"You've reached the free limit."**
5 projects and 3 integrations on the free tier. Archive something or upgrade — the
message shows your current usage.

**A feature returns a payment-required error.**
Calculators and Machines are Pro. Check **Settings → Billing** that your token is
present and valid.

---

## Uninstalling

**Settings → Apps → Inventivus → Uninstall**, or the Start menu entry.

The Standard and Unlocked editions uninstall independently. Neither touches
`%APPDATA%`; delete that folder yourself if you want a clean slate.

---

## Support

Include your version (`0.1.0`), your edition (Standard or Unlocked), your Windows
version, and `%APPDATA%\Inventivus\app.err.log` when reporting a problem.

---

© Inventivus. All rights reserved. Licensed under the EULA shown on first launch.
