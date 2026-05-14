# P&K V4 Website — Design System & Layout Lock

> The locked design decisions for the V4 site. Antigravity should treat this file as the **single source of truth** before any website task. Decisions in this file do not change without explicit approval from Jun.

_Last updated: 2026-05-13 · Maintainer: Jun_

---

## Locked Decisions (do not change without explicit approval)

These are final. Any task that would change them must be approved by Jun in writing first.

---

## Typography

- **Headings:** Cormorant Garamond (serif, elegant)
- **Body:** Josefin Sans, weight 300
- **Stat numbers:** Cormorant Garamond italic, weight 700
- **Stat labels:** Josefin Sans, weight 300

---

## Color — Stat Tracker Bar

- **Effect:** Burning gold radial gradient
- **Center:** Near-white hot center (`#FFF8E7` or similar warm white)
- **Outer:** Dark edges fading to near-black
- **Treatment:** The same burning gold radial gradient is applied to service-specific SVG icons

---

## Stat Bar Divider Icons (24×24px, burning gold gradient)

- **Credit division:** 5-point star SVG
- **Funding division:** Gold coin dollar sign SVG
- **Marketing division:** Gear SVG

---

## Site Structure

- **Main domain:** pandkconsulting.com (`pk-main`)
- **Subdomains:** credit, funding, automation, marketing, partner
- **Build stack:** all built in vanilla HTML/CSS/JS
- **Deployment:** Netlify
- **Local path:** `C:\Users\junbe\Goods\v4-production\`

---

## File Editing Rules (Antigravity)

These rules apply to any automated or assistant-driven edit:

- **Edit only:**
  - `v4-production/shared/css/v4-core.css`
  - `v4-production/pk-main/index.html`
  - …per task. Do not touch other files unless the task explicitly authorizes it.
- **Always show diff** before applying.
- **Always await approval** before committing changes.

---

## Pending (not yet built)

- **Video backgrounds for all 6 sites** — sourced from Leonardo.ai / Runway ML / Kling AI
- **OG images for all 6 sites**

---

## Related

- [decisions.md](decisions.md) — The decision log entry that locked these design choices
- [task-log.md](task-log.md) — Tracks design system changes as they ship
- [pk-services.md](pk-services.md) — The three divisions referenced by the divider icons
