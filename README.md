# EximCustoms

**India's customs intelligence — trade lanes, HSN, rulings, ports, brokers.**

Static site for [eximcustoms.com](https://eximcustoms.com) — built for everyone shipping to and from India.

## What's inside

- **Home** — hero, feature tiles, trade lanes, sponsored rail, latest rulings, sample cost breakdown, top CHAs, ports, consultants, partner strip, CTA
- **Trade Lanes** (`pages/lanes.html`) — India ↔ UK CETA, UAE CEPA, US Feb-2026 deal, ASEAN AITIGA, EU FTA + 9 others
- **Legal Hub** (`pages/legal.html`) — recent CESTAT/HC/SC rulings, landmark SC judgments, CBIC notifications, DGFT trade notices
- **HSN Directory** (`pages/hsn.html`) — all 21 sections + 30 popular HSN codes with current rates (post-Budget 2026)
- **Duty Calculator** (`pages/duty.html`) — calculator UI + active anti-dumping/CVD list
- **Cost Estimator** (`pages/cost.html`) — full landed-cost breakdown
- **Ports & Warehouses** (`pages/ports.html`) — 13 major ports FY24-25 data + private/state ports + ICDs + air cargo
- **CHA Directory** (`pages/cha.html`) — featured sponsorships + main directory
- **Consultants** (`pages/consultants.html`) — verified law firm directory
- **Advertise** (`pages/advertise.html`) — rate card and category list

## Stack

Plain HTML + CSS. No build step. Deployable to any static host.

## Local preview

```bash
python3 -m http.server 5288 --directory .
```

Then open <http://localhost:5288>.

## Deploy

Auto-deploys to Vercel on every push to `main`.

## Sources

All ruling, tariff, port and FTA data is drawn from public Indian government portals (CBIC, DGFT, Ministry of Ports, PIB), trade publications (Taxscan, JurisHour, TaxGuru) and recognised legal-rankings (Chambers, Legal 500). See per-page "Sources" cards for details.

## Disclaimer

EximCustoms is informational. It is not a substitute for professional customs or legal advice. Verify all rates and rulings against the live CBIC tariff and original judgments before relying on them.
