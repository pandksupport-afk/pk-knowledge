# P&K — AI Agent Roster (63 Agents)

> The full agent map across three tiers. Tier 1 (16 agents) is the build-first foundation that runs the core sales and operations loop. Tiers 2 and 3 are mapped as placeholders and detailed once the prior tier is stable in production.

_Last updated: 2026-05-13 · Maintainer: Anthony / Jun_

---

## Tier 1 — Core Operations (16 agents, build first)

These agents run the lead-to-cash loop. None of the higher tiers ship until all 16 are stable in production.

| # | Name | Platform | Trigger | What it does |
|---|---|---|---|---|
| 1 | Lead Capture Agent | GHL + Claude API | New form submission | Tags, scores, assigns, sends intro SMS |
| 2 | Qualification Screener | Claude API | Pre-call | Checks bankruptcy / eviction / repo disqualifiers |
| 3 | Pre-Call Briefing Agent | GHL + Claude API | Booking confirmed | Sends personalized prep message to prospect |
| 4 | Live Objection Lookup | Claude API | During call | Retrieves objection responses in real time |
| 5 | Live Deal Intelligence | Claude API | During call | Surfaces relevant product, pricing, routing info |
| 6 | Call Notes Processor | Claude API + Whisper | Post-call | Transcribes, summarizes, tags in GHL |
| 7 | Post-Call Follow-Up | GHL + Claude API | Call complete | Sends personalized follow-up sequence |
| 8 | Proposal Generator | Claude API | Post-call | Builds personalized funding or credit proposal |
| 9 | Contract Agent | GHL + DocuSign | Proposal accepted | Generates and sends service agreement |
| 10 | Onboarding Sequence | GHL | Contract signed | Welcome flow, collects docs, sets expectations |
| 11 | Dispute Progress Agent | GHL + Claude API | Credit active client | Sends score milestone alerts and dispute updates |
| 12 | Reactivation Agent | GHL + Claude API | 60 and 90 days post-complete | Re-engages past clients with next-stage offer |
| 13 | Internal Knowledge Agent | Claude API + VPS | Team / VA question | Reads /knowledge/ folder to answer internal questions |
| 14 | Content Calendar Agent | Claude API | Weekly | Delivers VA content briefs and posting schedule |
| 15 | Partner Activity Monitor | GHL + Zapier | Ongoing | Tracks referral partner engagement and commissions |
| 16 | Website QA Agent | Antigravity + Gemini | Pre-deploy | Audits all pages before any build is approved |

---

## Tier 2 — Growth and Retention (24 agents, build when Tier 1 stable)

_Placeholder — to be detailed when Tier 1 is complete and stable in production._

Anticipated scope: deeper nurture sequences, win-back automations, partner-side activation flows, multi-channel retargeting, retention scoring, and the second wave of post-sale upsell intelligence.

---

## Tier 3 — Intelligence and Scale (23 agents)

_Placeholder — to be detailed when Tier 2 is complete and stable in production._

Anticipated scope: cross-vertical intelligence, market scraping at scale, pricing optimization, partner P&L analytics, predictive churn, and the executive-layer reporting agents.

---

## Platforms in Use

The 63-agent stack is built on top of these platforms. Every agent above maps to one or more of them.

- **GoHighLevel** — CRM, pipelines, automation triggers, SMS/email
- **Claude API** — language reasoning, content generation, lookup
- **Retell AI** — voice agents and live call handling
- **Swarms.AI** — agent orchestration
- **Zapier** — webhook glue between systems
- **Whisper AI** — call transcription
- **DocuSign** — contracts and signatures
- **Discord** — internal team communication and alerts
- **Antigravity** — website build and QA tooling
- **Gemini** — secondary model for website QA cross-checking

---

## Build Order Discipline

> Tier 2 does not start until Tier 1 is stable. Tier 3 does not start until Tier 2 is stable.

The reason: every Tier 2 and Tier 3 agent depends on data, signals, or orchestration that Tier 1 produces. Building out of order creates phantom dependencies and rework.

---

## Related

- [pk-ghl-config.md](pk-ghl-config.md) — The GHL automation triggers these agents fire on
- [pk-services.md](pk-services.md) — What the agents are selling and supporting
- [pk-copy-voice.md](pk-copy-voice.md) — The voice the language agents must use
- [decisions.md](decisions.md) — The 63-agent / 3-tier architecture decision
