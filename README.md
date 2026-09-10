Build a professional engineering portfolio website for NSET (North Shore Engineering Team), a research and build venture based in Highland Park, IL. The design language should feel like a serious aerospace/defense company website — think SpaceX, Relativity Space, or Anduril — dark, minimal, technical, authoritative. NOT a generic template. NO vibecoded aesthetics (no rainbow gradients, no glassmorphism blobs, no confetti animations).

Draw heavy inspiration from Lando Norris's personal website (landonauto.com) for the interaction style: elements that reveal themselves on hover, cursor-reactive subtle parallax, text that wipes/fades in on scroll, clean white-on-dark typography with confident negative space.

---

TECH STACK
- React + TypeScript + Vite
- Tailwind CSS
- Framer Motion for all animations
- Firebase Auth (Google OAuth only) + Firestore for project data
- Lucide icons
- React Router

---

DESIGN SYSTEM

Color palette:
- Background: #0A0A0A (near black)
- Surface: #111111
- Border: #1E1E1E
- Primary accent: #E8E8E0 (off-white)
- Secondary text: #6B6B6B
- Active status: #4ADE80 (green)
- Done status: #60A5FA (blue)
- Abandoned status: #F87171 (red)
- Ghost Works accent: #7C3AED (deep violet, used sparingly)

Typography:
- Headings: "Space Grotesk" (Google Fonts) — tracking tight, weight 600
- Body: "Inter" — weight 400/500
- Monospace labels/tags: "JetBrains Mono" — for status badges, project IDs, coordinates

Layout: Full-width sections. Max content width 1280px, centered. Generous whitespace. Everything flush and grid-aligned.

Cursor: custom cursor — small white dot (8px) + slightly larger ring (24px) that follows with a small lag. Ring expands and inverts on hover over interactive elements.

---

GLOBAL SCROLL ANIMATIONS (Framer Motion)
- All section headings: staggered character-by-character reveal (opacity 0→1, y: 20→0, staggerChildren: 0.03s)
- Cards and content blocks: fade + translateY(40px→0) on scroll enter (viewport: once: true, margin: "-100px")
- Horizontal scroll sections: use overflow-x: auto with snap scrolling for project card rows
- A thin progress bar at the very top of the viewport tracks scroll position (accent color)

---

PAGES & SECTIONS

ADMIN PANEL
At the top, right be the authenticate button, there should be a sign-in button. If a user signs in under the email Kaikaimaki18@gmail.com , that user should automatically be “website owner”. In the ADMIN panel (should show up once admin or owner signs in), authenticated people should be able to add projects (say which branch each project goes into, blurb about it, upload files, if it’s visible to the public or not, etc.) The admins and owners should also be able to choose who can access the website as an admin (by putting in their email and then listing their role, member, admin, branch head). Branch heads get the same privileges as admins.

## 1. HERO SECTION
Full-viewport dark hero. Centered. Large staggered text reveal:
  Line 1 (mono, small, #6B6B6B): "NSET / HIGHLAND PARK, IL"
  Line 2 (Space Grotesk, 6-8vw, white): "North Shore"
  Line 3 (Space Grotesk, 6-8vw, white): "Engineering Team"
  Line 4 (body, #6B6B6B, max-w-lg, centered): "Independent research and build venture spanning aerospace propulsion, UAV systems, embedded software, and classified advanced R&D."

Subtle animated background: a very slow-moving grid of fine dots (canvas or CSS) that reacts slightly to mouse position (parallax, max 8px shift). The grid should be barely visible — opacity 0.07.

Scroll indicator: a small downward chevron that pulses gently, disappears after first scroll.

---

## 2. NAVIGATION (sticky, top)
Dark frosted bar. Left: "NSET" monogram in Space Grotesk 600. Right: nav links — Rocketry · UAV · Byte · [ghost icon/dot] · Sign In

The Ghost Works link should be:
- Just a small ◈ symbol (or similar subtle glyph) with no text label
- Hovering shows a tooltip "Classified" in mono font
- No further indication of what it is to unauthenticated users

Sign In button: minimal outlined button. On click: Google OAuth popup (Firebase). If the user is authenticated and authorized (see Auth section), it becomes their avatar + "Admin" or "Member" badge.

---

## 3. DIVISION SECTIONS
Four sections in this order: Rocketry, UAV, Byte, then Ghost Works last (special treatment — see below).

Each Division Section layout:
- Full-width section, min-height 100vh
- Left side (~40%): sticky division info panel while scrolling through projects
  - Small mono label: "DIVISION I" / "DIVISION II" / "DIVISION III"
  - Large heading: division name
  - One-line description
  - Project count badge: "04 Projects" etc.
- Right side (~60%): vertically scrolling project cards

USER CARDS:
Opening a project should show a list of the engineers who worked on the project. Clicking on that engineers name should open up a sub-page for that engineer (their portfolio) with a radial chart showing what skills they are good at (design, programming, CAD, innovation, mathematics, inventions, etc.) All of the data and the blurbs about them should be setup in settings (admin panel)

PROJECT CARDS:
Each card: dark surface (#111111), 1px border (#1E1E1E), rounded-lg, padding 24px
- Project ID in mono (top left, #6B6B6B): e.g. "NSET-RKT-001"
- Status badge (top right): pill with color-coded dot + label ("Active", "Done", "Abandoned", "On Hold")
- Project title (Space Grotesk, 20px, white)
- Short description (Inter, #6B6B6B, 3 lines max)
- Tags: small mono pills for tech/discipline
- Image gallery strip: if photos exist, show horizontal scrollable row of thumbnails. Clicking opens a lightbox.
- Hover effect: card border brightens to #3E3E3E, a subtle white gradient sweeps across the card top edge, title shifts up 2px. Smooth 200ms transition.

Pre-populate with these projects (admins can edit/add later):

ROCKETRY:
1. Jupiter V Flight Computer · Active · ATmega328P-based rocket FC with BMP280 altimeter, MPU-6050 IMU, GPS, 433MHz telemetry, 4-channel ejection MOSFET outputs, SD logging. Tags: PCB-Design, Embedded, AVR, RF-Telemetry
2. Linear Aerospike Engine · Active · Kerosene/LOX linear aerospike with TEG waste-heat recovery. Exit velocity ~1,964 m/s, Isp ~200s. Tags: Propulsion, CFD, Thermodynamics
3. H₂ Aerospike UAV · Concept · X-33/F-22 hybrid airframe, 4800mm length, H₂/O₂ propellant, linear aerospike nozzle. Tags: Airframe, Propulsion, Hydrogen

UAV:
1. SAD-3 · Active · 1.8m wingspan MQ-9 Reaper replica. SpeedyBee F405 Wing Mini, iNav 9.0.2, twin DJI 2212/920KV motors, Futaba T8J, 4S 12.2Ah LiPo, analog FPV. Tags: Autopilot, FPV, iNav, Fixed-Wing
2. SAD-3 EM Launcher · Active · Electromagnetic coilgun-style catapult launch assist. PVC/copper coil, capacitor bank from 12V supply, target 45mph launch velocity. Tags: Electromagnetics, Launch-Systems

BYTE:
1. Inventivus · Active · Electron + React + TypeScript engineering mission control platform. Ontology Graph, Simulations, Workflows, Athena AI persona, native OS process overlay system. Tags: Electron, React, TypeScript, SQLite, AI
2. STOCKMIND · Active · AI stock intelligence desktop app. Cytoscape.js knowledge graph, 14+ live data sources, Claude-powered signal engine. Tags: Finance, Electron, AI, Cytoscape
3. LocalForge · Done · Local LLM desktop tool with Electron + Fastify bridge. Solved packaged .exe server launch via esbuild bundling. Tags: Electron, LLM, Ollama, Node

---

## 4. GELATO (special treatment)

This section should feel like you've found something you weren't supposed to find.

Visual treatment:
- Background shifts to a very dark violet (#0D0A14)
- Section header text is partially obscured — the word "GELATO" renders with a subtle glitch/noise shader (CSS or canvas) that flickers every few seconds. Not overdone — just enough to feel unstable.
- A single line of body text: "Advanced research division. Access restricted." in mono, dim, centered.
- Below that: a locked card grid (3 cards, blurred backgrounds, padlock icons over them, project names barely legible through the blur)
- At the very bottom of the page, below the locked cards: a small "[ ◈ Authenticate ]" button. Clean, minimal.


