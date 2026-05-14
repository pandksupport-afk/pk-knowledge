# P&K — Locked Decisions Log

> The append-only record of decisions that are locked. Don't change a locked decision without an explicit override entry below it. Each row is a contract with the team.

_Last updated: 2026-05-13 · Maintainer: Anthony / Ivy_

**Format:** `DATE | DECISION | RATIONALE | OWNER`

---

## Locked Decisions

| Date | Decision | Rationale | Owner |
|---|---|---|---|
| 2026-05-12 | Master Product List v2 adopted as source of truth | Supersedes all prior pricing and service documentation | Anthony |
| 2026-Q1 | Partner commissions limited to business funding and non-RESPA services only | RESPA compliance — protects licensed RE agent partners | Ivy + Legal |
| 2026-Q1 | Credit repair broker hard floor set at $350/client | Margin protection — sales team may negotiate above, never below | Anthony |
| 2026-Q1 | Naming policy — no broker/vendor names externally | Relationship protection and competitive positioning | Anthony |
| 2026-Q1 | Sensitive data (SSNs, contracts) in GHL/DocuSign only | Compliance and data security | Ivy + Benito |
| 2026-Q1 | V4 website stat bar — burning gold radial gradient, Cormorant Garamond italic for numbers, Josefin Sans 300 for labels, service-specific SVG icons | Design locked after selection process | Jun |
| 2026-Q1 | 63-agent AI infrastructure adopted across 3 tiers | Full stack built on GHL, Claude API, Retell AI, Swarms.AI, Zapier | Anthony + Jun |

---

## How to Use This Log

- **Adding a decision:** append a new row at the bottom. Do not edit existing rows.
- **Overriding a decision:** add a new row that explicitly references and supersedes the prior decision in the Decision column. Example: _"Override 2026-Q1 hard floor decision — new floor $400 effective 2026-07-01."_
- **Anything not in this log is not locked.** If the team is debating something and you want to end the debate, add a row.

---

## Related

- [pk-services.md](pk-services.md) — What the pricing decisions apply to
- [pk-legal.md](pk-legal.md) — The compliance reasoning behind RESPA and CROA decisions
- [pk-copy-voice.md](pk-copy-voice.md) — How the naming policy decision is enforced in writing
- [pk-design-system.md](pk-design-system.md) — The design lock these decisions reference
- [pk-agent-roster.md](pk-agent-roster.md) — The 63-agent architecture this log references
- [task-log.md](task-log.md) — Day-to-day execution against these decisions
