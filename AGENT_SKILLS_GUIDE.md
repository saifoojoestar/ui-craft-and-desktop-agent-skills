# Agent Skills Bundle: Purpose & Reference Guide

This bundle packages **8 coding-agent skills** together with their upstream licenses, reference sheets, and helper scripts. Together, they cover multi-agent coordination, frontend design direction, visual and accessibility auditing, responsive layout quality, human-sounding copywriting, and native desktop GUI automation.

---

## Quick Overview

| Skill | Category | Primary Purpose | License |
|---|---|---|---|
| `swarm_pane` | Multi-Agent Orchestration | Structures a coordinator's goal, work groups, and screenshot timeline for multi-agent swarm sessions. | Google Antigravity Built-in Notice |
| `taste-skill` (`design-taste-frontend`) | Frontend Design Direction | Infers design direction from a brief, sets variance/motion/density dials, and builds non-templated interfaces. | MIT License |
| `antislop` | Core UI & Copy Quality Gate | Enforces 40 quality rules (functional controls, real states, theme parity, and live verification) to prevent generic AI output. | MIT License |
| `antislop-ui` | Visual Systems & Performance | Guides color palettes, typography hierarchy, surface depth, motion restraint, and Core Web Vitals patterns. | MIT License (includes Addy Osmani MIT notice) |
| `antislop-human` | Accessibility & Contrast | Audits WCAG AA contrast ratios, keyboard navigation, focus states, ARIA semantics, and reduced-motion behavior. | MIT License (includes Addy Osmani MIT notice) |
| `antislop-layoutmobile` | Responsive & Mobile Layout | Prevents horizontal overflow, broken mobile grids, text clipping, and undersized touch targets across breakpoints. | MIT License |
| `antislop-copywriting` | Copywriting & Tone | Eliminates recognizable AI writing patterns, buzzwords, filler phrases, and mechanical punctuation for natural human prose. | MIT License |
| `computer-use` | Native Desktop Automation | Operates and visually verifies real desktop applications via screenshots, accessibility trees, and mouse/keyboard controls. | MIT License |

---

## Detailed Skill Purposes

### 1. `swarm_pane`
- **What it does:** Teaches the lead coordinator agent in a multi-agent `/swarm` session how to maintain a structured `plan.json` (goal title, worker assignments, and outcome-grouped work threads) and how workers can tag progress screenshots for a visual timeline.
- **When to use it:** Only when acting as the coordinator of an active multi-agent swarm session so the overview dashboard reflects live work groups cleanly.
- **Included files:** `skills/swarm_pane/SKILL.md`, `skills/swarm_pane/NOTICE.txt`.

### 2. `taste-skill` (`design-taste-frontend`)
- **What it does:** Guides an agent to read the audience, tone, and brand context before writing frontend code, declare a one-line Design Read, and calibrate three core dials (`DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY`). Provides concrete guidance on expressive typography, intentional spatial layouts, tactile spring physics, and established design systems.
- **When to use it:** When designing or refactoring landing pages, portfolios, web applications, or custom user interfaces that need a distinct visual identity rather than generic component defaults.
- **Included files:** `skills/taste-skill/SKILL.md`, `skills/taste-skill/LICENSE`.

### 3. `antislop` (Core Filter)
- **What it does:** Acts as a quality filter across three rule tiers (Hard Gates, Purpose-Gates, and Quality Locks). Requires every interactive control to work (`C-2`), every data view to handle loading, empty, and error states (`R-27`), every shipped theme to function without broken contrast (`R-34`), and every deliverable to pass a live click-through verification gate (`R-35`). Supports both `during` (preventive while building) and `after` (numbered audit of existing code) modes.
- **When to use it:** Whenever generating, editing, or auditing user interfaces, web pages, user-facing copy, or code comments. Load this core skill alongside any `antislop-*` domain skill.
- **Included files:** `skills/antislop/SKILL.md`, `skills/antislop/VERSION`, `skills/antislop/LICENSE`.

### 4. `antislop-ui`
- **What it does:** Covers visual hierarchy, color palette discipline (2 to 3 core tones plus 1 deliberate accent), purposeful elevation and shadows, border-radius consistency, motion choreography, and frontend rendering performance mechanisms (`width`/`height` reservation, non-blocking scripts, and Core Web Vitals references).
- **When to use it:** Load alongside `antislop` whenever building or styling components, layouts, color tokens, or interface animations.
- **Included files:** `skills/antislop-ui/SKILL.md`, `skills/antislop-ui/references/`, `skills/antislop-ui/LICENSE`, `skills/antislop-ui/LICENSE-web-quality-skills`.

### 5. `antislop-human`
- **What it does:** Focuses on human usability and accessibility compliance: WCAG AA text and control contrast (`4.5:1` normal text, `3:1` large text), logical `Tab` / `Shift+Tab` focus order, visible `:focus-visible` indicators, `Escape` dismissal for dialogs and drawers, proper native HTML semantics (`<button>` vs `<a href>`), cursor affordances, and `prefers-reduced-motion` support. Ships standalone Python contrast-checking utilities.
- **When to use it:** Load alongside `antislop` when choosing color tokens, building forms, modals, custom controls, or auditing accessibility.
- **Included files:** `skills/antislop-human/SKILL.md`, `skills/antislop-human/contrast-check.py`, `skills/antislop-human/contrast-mcp.py`, `skills/antislop-human/references/`, `skills/antislop-human/LICENSE`, `skills/antislop-human/LICENSE-web-quality-skills`.

### 6. `antislop-layoutmobile`
- **What it does:** Enforces responsive layout resilience across desktop, tablet, and narrow mobile viewports (down to `320px` to `390px`), `200%` browser text zoom without horizontal scrollbars, fluid container sizing, safe flex/grid wrapping, and minimum `44x44px` touch targets.
- **When to use it:** Load alongside `antislop` for any responsive page, navigation shell, table, card grid, or modal that reflows across screen sizes.
- **Included files:** `skills/antislop-layoutmobile/SKILL.md`, `skills/antislop-layoutmobile/LICENSE`.

### 7. `antislop-copywriting`
- **What it does:** Catalogs and removes common machine-writing tells such as empty buzzwords (*seamless, revolutionary, unlock, elevate*), significance inflation, fake statistics, passive corporate phrasing, theatrical transitions, and overused em-dashes. Replaces technical or ceremonial filler with direct, specific, human-friendly language.
- **When to use it:** Load alongside `antislop` when writing or revising headlines, button labels, onboarding flows, dialogs, empty/error states, documentation, or marketing copy.
- **Included files:** `skills/antislop-copywriting/SKILL.md`, `skills/antislop-copywriting/LICENSE`.

### 8. `computer-use`
- **What it does:** Defines a deterministic `ready -> launch/apps -> snapshot -> action/verify -> end` loop for operating and visually testing native desktop applications on macOS and Windows using accessibility inspection, window management, screenshots, and real pointer/keyboard input.
- **When to use it:** When an agent needs to interact with, inspect, or verify a live native desktop application outside a standard browser environment.
- **Included files:** `skills/computer-use/SKILL.md`, `skills/computer-use/references/`, `skills/computer-use/LICENSE`, `skills/computer-use/THIRD_PARTY_NOTICES.md`.

---

## Archive Structure & Licensing Summary

All license texts are located in `LICENSES/` at the root of the archive and duplicated inside each respective skill folder:

- **`LICENSES/LICENSE-anti-slop-MIT.txt`:** MIT License covering `antislop`, `antislop-ui`, `antislop-human`, `antislop-layoutmobile`, and `antislop-copywriting` (Miqdad Badjuber, `miqdadbadjuber/anti-slop`).
- **`LICENSES/LICENSE-web-quality-skills-MIT.txt`:** MIT License covering adapted web-quality reference material inside `antislop-ui` and `antislop-human` (Copyright (c) 2026 Addy Osmani).
- **`LICENSES/LICENSE-taste-skill-MIT.txt`:** MIT License covering `taste-skill` / `design-taste-frontend` (Leon Lin / `Leonxlnx/taste-skill`).
- **`LICENSES/LICENSE-computer-use-MIT.txt` & `LICENSES/THIRD_PARTY_NOTICES-computer-use.md`:** MIT License and third-party notices for `computer-use` (Copyright (c) 2026 ridelink0 & Antigravity Computer Use contributors).
- **`LICENSES/NOTICE-swarm-pane.txt`:** Attribution and usage notice for `swarm_pane`, distributed as a built-in coordinator skill with Google Antigravity.
