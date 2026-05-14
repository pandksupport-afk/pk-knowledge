# P&K — GoHighLevel Configuration Reference

> The map of how leads flow through GHL: pipelines, routing rules, automations, and the standard intake fields. Update this file whenever GHL configuration changes — Slack Ivy in #ops to flag updates.

_Last updated: 2026-05-13 · Maintainer: Bert (CRM) + Jun (API/webhooks) · Operations: Ivy_

---

## Pipelines (known stages)

The standard P&K sales pipeline, left to right:

1. **Lead Capture** — new inbound, untriaged
2. **Qualification Call Booked** — appointment on calendar
3. **Qualification Call Complete** — call notes filed, fit determined
4. **Proposal Sent** — pricing + scope delivered
5. **Contract Signed** — DocuSign returned
6. **Active Client** — onboarding complete, work in progress
7. **Stage Completed** — current product stage delivered (see 13-stage roadmap in [pk-services.md](pk-services.md))
8. **Upsell Opportunity** — flagged for next-stage pitch
9. **Churned** — closed-lost or completed-no-renewal

---

## Routing Rules

Who handles what, by trigger:

- **All new web leads** → Lead Capture stage → **Bert** tags and scores
- **Qualified leads** → **Angel** (setter) books call
- **High-value or RE leads** → route directly to **Adrion** or **Abygail**
- **Commercial RE triggers** (commercial, development, multifamily 100+ units, industrial, syndication, ground-up) → **Paul via Jun**
- **RE investor triggers** (fix and flip, DSCR, bridge, hard money, BRRR) → **Chardley** or **Zico** via Jun
- **MCA / revenue-based triggers** → route to **Kennedy** for closer assignment

For the full external funding contact map, see the [Funding Contact Routing](pk-services.md#funding-contact-routing) section of pk-services.md.

---

## Automation Triggers (known)

These are the workflows Bert + Jun have built or are building in GHL:

| Trigger | Action |
|---|---|
| New lead form submission | Tag, score, assign, send intro SMS |
| Booking confirmed | Pre-call prep message sent |
| Call completed | Notes processing, follow-up sequence starts |
| Contract signed | Welcome sequence, onboarding checklist |
| Score milestone reached | Alert client + set upsell appointment |
| 60-day post-completion | Reactivation sequence |
| 90-day post-completion | Second reactivation sequence |

Each of these is wired to a corresponding agent in the AI roster. See [pk-agent-roster.md](pk-agent-roster.md) for the agents that act on these triggers.

---

## Booking Links

_TODO: Add actual GHL booking URLs when confirmed. Owner: Bert._

| Use case | URL |
|---|---|
| General qualification call | _TODO_ |
| Partner welcome call | _TODO_ |
| RE investor consult | _TODO_ |
| Commercial RE consult | _TODO_ |

---

## Webhook Patterns

_TODO: Add Zapier webhook endpoints when confirmed. Owner: Jun._

Standard pattern: GHL workflow → Zapier webhook → Claude API or downstream system → response posted back to GHL contact note.

| Webhook | Source | Destination | Purpose |
|---|---|---|---|
| _TODO_ | _TODO_ | _TODO_ | _TODO_ |

---

## Field Names (Standard Intake)

The fields collected on every lead capture form. Closers and setters should never need to ask for these on a call — they should already be in the contact record.

- First name
- Last name
- Phone
- Email
- Service of interest
- Credit score range
- Bankruptcy Y/N
- Eviction Y/N
- Repossession Y/N
- Monthly revenue
- Time in business
- Funding amount needed
- Use of funds
- LLC age
- Referral source
- Partner name (if referred)

The bankruptcy / eviction / repossession fields are the disqualification gate (see [pk-copy-voice.md](pk-copy-voice.md#disqualifiers--say-this-early) and [pk-legal.md](pk-legal.md#disqualification-policy)).

---

## Update Discipline

> Update this file whenever GHL configuration changes. Slack Ivy in #ops to flag updates.

Drift between this doc and the live GHL setup is the #1 way agents and team members get out of sync. If you change a pipeline stage, automation trigger, or routing rule in GHL, change it here in the same session.

---

## Related

- [pk-agent-roster.md](pk-agent-roster.md) — The 63 agents that fire off these triggers
- [pk-services.md](pk-services.md) — What gets sold at each pipeline stage
- [pk-copy-voice.md](pk-copy-voice.md) — The intake question wording
- [decisions.md](decisions.md) — Locked routing and pipeline decisions
