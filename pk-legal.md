# P&K — Legal & Compliance Requirements

> The compliance baseline for everything we sell, every commission we pay, and every piece of data we touch. Written for internal reference — not legal advice. For specific situations, consult counsel.

_Last updated: 2026-05-13 · Maintainer: Ivy + outside counsel_

---

## CROA (Credit Repair Organizations Act)

CROA governs every part of how we sell and deliver credit repair. Violations are federal.

- **Full disclosure required** before signing any agreement.
- **Cannot charge upfront fees** before services are performed.
- Client has **right to cancel within 3 business days.**
- Must provide written contract that includes:
  - Services to be performed
  - Payment terms
  - Estimated completion timeframe
  - Guarantees made (if any)
- **Cannot make false or misleading representations** about credit repair.

**Approved disclosure language:** _[TODO — insert your actual CROA disclosure here. Owner: Ivy + counsel.]_

For the language we use in marketing copy that complies with CROA, see [pk-copy-voice.md](pk-copy-voice.md#compliance-language--credit-repair-croa).

---

## RESPA (Real Estate Settlement Procedures Act)

RESPA governs how we pay anyone licensed in real estate. The short version: licensed RE professionals cannot get paid for sending real estate transactions our way.

- Licensed RE agents and mortgage brokers **cannot receive fees** for referring real estate transaction business.
- **Partner commissions are limited to business funding and non-RESPA services.**
- Any referral fee to a licensed RE partner for a real estate transaction is a **RESPA violation** regardless of how it is structured.
- **Safe harbor:** refer to RE clients only for credit repair and business funding services.

This is the rule that shapes our entire RE partner program — see the partner verticals section in [pk-services.md](pk-services.md#partner-acquisition-verticals-5-lanes).

---

## Partner Commission Rules

All commissions are calculated on **NET PROFIT only.** No exceptions.

| Action | Commission |
|---|---|
| Referral only (no close) | 20% net profit |
| Close only | 30% net profit |
| Refer + close | 50% combined |

**Lifetime sign-up ladder:**

| Lifetime sign-ups | Commission |
|---|---|
| 1–10 | 20% |
| 11–25 | 25% |
| 26–50 | 30% |
| 51+ | 35% |

**Hard rules:**

- **Credit repair broker hard floor: $350/client.** Never sell below this.
- **Settlement split: 50/50** between client and P&K on every litigation win.

For the worked example and the Triple-Dip Pipeline math, see [pk-services.md](pk-services.md#commission-structure-unified).

---

## Disqualification Policy

Clients with **bankruptcy, eviction, or repossession** on their record are disqualified from credit repair and the standard funding pipeline.

- **Disqualify at first contact** — do not waste setter or closer time.
- **Document the disqualification reason** in GHL on the contact record.
- The disqualifier question lives in the standard intake — see [pk-ghl-config.md](pk-ghl-config.md#field-names-standard-intake).
- The phrasing for asking it on the call lives in [pk-copy-voice.md](pk-copy-voice.md#disqualifiers--say-this-early).

---

## Sensitive Data Policy

| Data type | Where it can live | Where it CANNOT live |
|---|---|---|
| SSNs | GHL or DocuSign only | Discord, SMS, email |
| Bank account numbers | GHL or DocuSign only | Discord, SMS, email |
| Signed contracts | GHL or DocuSign only | Discord, SMS, email |

**Never screenshot sensitive client documents.** A screenshot is just a copy in a place you don't control.

---

## Naming Policy (Compliance Angle)

The naming rule isn't just a brand-positioning rule — it's a relationship and exposure rule.

- **No broker, lender, or vendor company names in any external deliverable.**
- **First name only** for funding contacts externally (Isaac, Paul, Chardley, Zico).
- **Violations create reputational and potential legal exposure** — partners can pull the relationship if they discover their company name in our public materials.

The full tone-and-style version of this policy lives in [pk-copy-voice.md](pk-copy-voice.md#naming-policy-critical).

---

## New Hampshire Short Sale Notes

State-specific guidance for NH short sales. We do not advise clients directly — refer them to an NH-licensed RE attorney for specifics.

- **NH is a non-recourse state on purchase-money mortgages.**
- **Deficiency judgment is possible on refinanced or HELOC debt.**
- **Always require a written deficiency waiver** as a condition of short sale approval.
- **Do not advise clients** — refer to NH-licensed RE attorney for specifics.

---

## Related

- [pk-copy-voice.md](pk-copy-voice.md) — How the compliance rules show up in our actual writing
- [pk-services.md](pk-services.md) — Services and commissions these rules govern
- [pk-ghl-config.md](pk-ghl-config.md) — Where the disqualifiers and sensitive-data flags live in the CRM
- [decisions.md](decisions.md) — When and why these compliance rules were locked
