# UI Craft & Desktop Agent Skills

A curated collection of **8 coding-agent skills** — packaged with their upstream licenses, reference sheets, and helper scripts — for building high-craft, accessible, non-generic user interfaces, writing natural human copy, orchestrating multi-agent swarms, and visually verifying native desktop applications.

---

## Included Skills & Licenses

| Skill | Category | Primary Use | License |
| :--- | :--- | :--- | :--- |
| [`taste-skill`](skills/taste-skill/SKILL.md) (`design-taste-frontend`) | Frontend Design Direction | Infers aesthetic direction from a brief, sets variance/motion/density dials, and builds non-templated interfaces. | [MIT](LICENSES/LICENSE-taste-skill-MIT.txt) |
| [`antislop`](skills/antislop/SKILL.md) | Core UI & Copy Quality Gate | Enforces 40 quality rules (working controls, loading/empty/error states, theme parity, and live verification) to eliminate generic AI output. | [MIT](LICENSES/LICENSE-anti-slop-MIT.txt) |
| [`antislop-ui`](skills/antislop-ui/SKILL.md) | Visual Systems & Performance | Guides color palette restraint, typography hierarchy, surface depth, motion choreography, and Core Web Vitals patterns. | [MIT](LICENSES/LICENSE-anti-slop-MIT.txt) + [Web Quality MIT](LICENSES/LICENSE-web-quality-skills-MIT.txt) |
| [`antislop-human`](skills/antislop-human/SKILL.md) | Accessibility & Contrast | Audits WCAG AA contrast ratios, keyboard focus flow, Escape dismissal, ARIA semantics, and `prefers-reduced-motion` support. Includes Python contrast checkers. | [MIT](LICENSES/LICENSE-anti-slop-MIT.txt) + [Web Quality MIT](LICENSES/LICENSE-web-quality-skills-MIT.txt) |
| [`antislop-layoutmobile`](skills/antislop-layoutmobile/SKILL.md) | Responsive & Fluid Layout | Prevents horizontal overflow, clipped flex/table children, broken mobile grids, and undersized touch targets across viewports and 200% zoom. | [MIT](LICENSES/LICENSE-anti-slop-MIT.txt) |
| [`antislop-copywriting`](skills/antislop-copywriting/SKILL.md) | Human Copywriting & Tone | Eliminates recognizable AI writing clichés, buzzwords, ceremonial filler, and overused punctuation in UI copy and prose. | [MIT](LICENSES/LICENSE-anti-slop-MIT.txt) |
| [`computer-use`](skills/computer-use/SKILL.md) | Native Desktop Automation | Operates and visually verifies real macOS/Windows desktop applications through screenshots, accessibility trees, and pointer/keyboard actions. | [MIT](LICENSES/LICENSE-computer-use-MIT.txt) ([Third-Party Notices](LICENSES/THIRD_PARTY_NOTICES-computer-use.md)) |
| [`swarm_pane`](skills/swarm_pane/SKILL.md) | Multi-Agent Orchestration | Structures a lead coordinator's goal, outcome-grouped work threads, and screenshot timeline during multi-agent `/swarm` sessions. | [Google Antigravity Built-in Notice](LICENSES/NOTICE-swarm-pane.txt) |

---

## Installation

Clone this repository and copy (or symlink) the folders inside `skills/` into your coding agent's skills directory:

```bash
git clone https://github.com/saifoojoestar/ui-craft-and-desktop-agent-skills.git
cd ui-craft-and-desktop-agent-skills

# Universal Agent Skills directory (Codex, Cursor, Antigravity, etc.)
mkdir -p ~/.agents/skills
cp -R skills/* ~/.agents/skills/

# Or Google Antigravity global config skills directory
mkdir -p ~/.gemini/config/skills
cp -R skills/* ~/.gemini/config/skills/

# Or Claude Code skills directory
mkdir -p ~/.claude/skills
cp -R skills/* ~/.claude/skills/
```

---

## Recommended Workflow Combination

1. **Art Direction & Design System (`taste-skill`)**
   Load `taste-skill` before writing UI components to establish an explicit aesthetic direction, typography pairing, tonal palette, and calibrated `DESIGN_VARIANCE`, `MOTION_INTENSITY`, and `VISUAL_DENSITY` dials.
2. **Preventive Build & Domain Quality Gates (`antislop` + `antislop-*`)**
   Load `antislop` (core filter) together with:
   - `antislop-ui` for color tokens, elevation, border radii, and motion restraint
   - `antislop-human` for WCAG AA contrast checks (`python3 skills/antislop-human/contrast-check.py`), keyboard navigation, and focus rings
   - `antislop-layoutmobile` for overflow-safe flex/grid/table layouts across desktop and mobile viewports
   - `antislop-copywriting` for clear, direct, human-friendly labels, dialogs, empty states, and error messages
3. **Parallel Implementation (`swarm_pane`)**
   When coordinating a multi-agent `/swarm` build, load `swarm_pane` on the coordinator to organize parallel worker briefs and visual progress timelines.
4. **Live Desktop & Visual Verification (`computer-use` + `antislop` `after` mode)**
   Use `computer-use` to launch and click through native desktop builds, capture real window states, and run a final `antislop` audit pass before shipping.

---

## Detailed Skill Breakdown

### 1. `taste-skill` (`design-taste-frontend`)
- **Purpose:** Guides an agent to read the audience, tone, and product context before writing frontend code, declare a one-line Design Read, and calibrate variance, motion, and density dials. Covers expressive typography, asymmetric spatial layouts, spring physics, and established design systems.
- **When to use:** Designing or overhauling web apps, desktop renderer UIs, dashboards, or landing pages that require a distinctive visual identity instead of default SaaS templates.
- **Files:** [`skills/taste-skill/SKILL.md`](skills/taste-skill/SKILL.md), [`skills/taste-skill/LICENSE`](skills/taste-skill/LICENSE).

### 2. `antislop` (Core Filter)
- **Purpose:** Enforces 40 concrete rules across Hard Gates, Purpose-Gates, and Quality Locks — requiring every displayed button/control to have a real implementation, every data view to handle loading/empty/error states, every shipped theme to maintain contrast parity, and every deliverable to pass live click-through verification.
- **When to use:** Load as the core companion alongside any `antislop-*` skill in either `during` (preventive) or `after` (numbered code/UI audit) mode.
- **Files:** [`skills/antislop/SKILL.md`](skills/antislop/SKILL.md), [`skills/antislop/VERSION`](skills/antislop/VERSION), [`skills/antislop/LICENSE`](skills/antislop/LICENSE).

### 3. `antislop-ui`
- **Purpose:** Governs color discipline (2–3 core surface tones + 1 deliberate accent), purposeful elevation, consistent border radii, GPU-safe `transform`/`opacity` motion, and Core Web Vitals rendering practices.
- **When to use:** Styling components, design tokens, dark/light themes, ledger tables, or animations.
- **Files:** [`skills/antislop-ui/SKILL.md`](skills/antislop-ui/SKILL.md), [`skills/antislop-ui/references/`](skills/antislop-ui/references/), [`skills/antislop-ui/LICENSE`](skills/antislop-ui/LICENSE), [`skills/antislop-ui/LICENSE-web-quality-skills`](skills/antislop-ui/LICENSE-web-quality-skills).

### 4. `antislop-human`
- **Purpose:** Audits human usability and WCAG AA accessibility: `4.5:1` normal text and `3:1` large text/UI contrast, logical `Tab` order, visible `:focus-visible` outlines, `Escape` dismissal on modals/popovers, semantic interactive elements, and `prefers-reduced-motion` compliance.
- **When to use:** Choosing theme colors, building modals, custom dropdowns, forms, or running accessibility checks.
- **Files:** [`skills/antislop-human/SKILL.md`](skills/antislop-human/SKILL.md), [`skills/antislop-human/contrast-check.py`](skills/antislop-human/contrast-check.py), [`skills/antislop-human/contrast-mcp.py`](skills/antislop-human/contrast-mcp.py), [`skills/antislop-human/references/`](skills/antislop-human/references/).

### 5. `antislop-layoutmobile`
- **Purpose:** Prevents horizontal clipping, missing `min-w-0` flex/grid shrinkage, broken narrow-viewport reflows (`320px–390px`), `200%` text-zoom breakage, and undersized tap targets (`< 44×44px`).
- **When to use:** Building app shells, sidebars, toolbars, data tables, card grids, and responsive dialogs.
- **Files:** [`skills/antislop-layoutmobile/SKILL.md`](skills/antislop-layoutmobile/SKILL.md), [`skills/antislop-layoutmobile/LICENSE`](skills/antislop-layoutmobile/LICENSE).

### 6. `antislop-copywriting`
- **Purpose:** Strips machine-writing tells — vague buzzwords (*seamless, elevate, unlock*), inflated phrasing, theatrical transitions, and mechanical punctuation — replacing them with plain, specific, human-friendly copy.
- **When to use:** Writing UI microcopy, navigation headers, status badges, confirmation dialogs, onboarding, or documentation.
- **Files:** [`skills/antislop-copywriting/SKILL.md`](skills/antislop-copywriting/SKILL.md), [`skills/antislop-copywriting/LICENSE`](skills/antislop-copywriting/LICENSE).

### 7. `computer-use`
- **Purpose:** Provides a structured `ready -> launch/apps -> snapshot -> action/verify -> end` loop for operating and visually verifying live desktop applications via native accessibility trees, window controls, screenshots, and real input events.
- **When to use:** Interactively testing Electron, Tauri, macOS, or Windows desktop apps and verifying real window layout and native dialogs.
- **Files:** [`skills/computer-use/SKILL.md`](skills/computer-use/SKILL.md), [`skills/computer-use/references/`](skills/computer-use/references/), [`skills/computer-use/LICENSE`](skills/computer-use/LICENSE), [`skills/computer-use/THIRD_PARTY_NOTICES.md`](skills/computer-use/THIRD_PARTY_NOTICES.md).

### 8. `swarm_pane`
- **Purpose:** Documents how the coordinator of an active Antigravity `/swarm` session structures `plan.json` (goal summary, worker roster, and outcome-oriented work groups) and records milestone screenshots.
- **When to use:** Only when acting as the coordinator of a multi-agent `/swarm` session.
- **Files:** [`skills/swarm_pane/SKILL.md`](skills/swarm_pane/SKILL.md), [`skills/swarm_pane/NOTICE.txt`](skills/swarm_pane/NOTICE.txt).

---

## Repository Layout

```text
ui-craft-and-desktop-agent-skills/
├── README.md
├── AGENT_SKILLS_GUIDE.md
├── LICENSE
├── LICENSES/
│   ├── LICENSE-anti-slop-MIT.txt
│   ├── LICENSE-computer-use-MIT.txt
│   ├── LICENSE-taste-skill-MIT.txt
│   ├── LICENSE-web-quality-skills-MIT.txt
│   ├── NOTICE-swarm-pane.txt
│   └── THIRD_PARTY_NOTICES-computer-use.md
└── skills/
    ├── antislop/
    ├── antislop-copywriting/
    ├── antislop-human/
    ├── antislop-layoutmobile/
    ├── antislop-ui/
    ├── computer-use/
    ├── swarm_pane/
    └── taste-skill/
```

---

## Licensing & Attribution

Each skill in this repository retains its original upstream license and copyright notices in both [`LICENSES/`](LICENSES/) and its individual `skills/<name>/` subfolder:

- **`antislop`, `antislop-ui`, `antislop-human`, `antislop-layoutmobile`, `antislop-copywriting`**: MIT License — Copyright (c) Miqdad Badjuber (`miqdadbadjuber/anti-slop`). See [`LICENSES/LICENSE-anti-slop-MIT.txt`](LICENSES/LICENSE-anti-slop-MIT.txt).
- **Adapted Web Quality Reference Sheets (`antislop-ui` & `antislop-human`)**: MIT License — Copyright (c) 2026 Addy Osmani. See [`LICENSES/LICENSE-web-quality-skills-MIT.txt`](LICENSES/LICENSE-web-quality-skills-MIT.txt).
- **`taste-skill` (`design-taste-frontend`)**: MIT License — Copyright (c) Leon Lin (`Leonxlnx/taste-skill`). See [`LICENSES/LICENSE-taste-skill-MIT.txt`](LICENSES/LICENSE-taste-skill-MIT.txt).
- **`computer-use`**: MIT License — Copyright (c) 2026 ridelink0 & Antigravity Computer Use contributors. See [`LICENSES/LICENSE-computer-use-MIT.txt`](LICENSES/LICENSE-computer-use-MIT.txt) and [`LICENSES/THIRD_PARTY_NOTICES-computer-use.md`](LICENSES/THIRD_PARTY_NOTICES-computer-use.md).
- **`swarm_pane`**: Built-in coordinator skill distributed with Google Antigravity; included for reference under [`LICENSES/NOTICE-swarm-pane.txt`](LICENSES/NOTICE-swarm-pane.txt).
