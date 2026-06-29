# Travel Cost Guide

Use these regional benchmarks to estimate total travel cost for in-person and hybrid events. All figures are in USD and represent typical Microsoft-level travel expenses (economy class, standard hotel, per diem meals).

Return the estimate as a single whole number. Do not include a currency symbol or cost breakdown in the final output unless the user asks for one.

---

## How to estimate

1. **Identify the destination** from the event location field.
2. **Identify the origin** from the `Location` field in `.devadvokit.md`.
3. **Count the nights** — typically event duration plus one night before the first day and one night after the last day if flights require it.
4. **Add costs** using the benchmarks below.

---

## Airfare benchmarks (round trip, economy)

| Route | Estimate (USD) |
|---|---|
| Within same city / no flight needed | 0 |
| Domestic short-haul (under 2 hours) | 300–500 |
| Domestic long-haul (2–5 hours) | 500–800 |
| Regional international (neighbouring country, under 4 hours) | 600–1,000 |
| Europe ↔ Europe | 400–700 |
| Africa ↔ Africa | 500–900 |
| US ↔ Europe | 1,200–2,000 |
| US ↔ Africa | 1,500–2,500 |
| Europe ↔ Africa | 800–1,400 |
| US ↔ Asia-Pacific | 1,400–2,200 |
| Europe ↔ Asia-Pacific | 900–1,600 |
| Africa ↔ Asia-Pacific | 1,000–1,800 |
| Africa ↔ Middle East | 600–1,000 |

Use the midpoint of each range as the default estimate unless you have reason to adjust (e.g. booking very close to the event date, which typically increases cost by 20–40%).

---

## Hotel benchmarks (per night, USD)

| Region | Estimate per night |
|---|---|
| Tier 1 cities (New York, London, San Francisco, Zurich, Tokyo, Sydney) | 250–350 |
| Tier 2 cities (Seattle, Amsterdam, Berlin, Toronto, Singapore, Dubai) | 180–250 |
| Tier 3 cities (most other major cities: Nairobi, Lagos, Johannesburg, Cape Town, Warsaw, Vienna) | 100–180 |
| Smaller cities and towns | 80–130 |

When in doubt, use the midpoint. If the event provides hotel recommendations or a conference hotel rate, use that figure instead.

---

## Meals (per diem, USD per day)

| Region | Estimate per day |
|---|---|
| Tier 1 cities | 100–120 |
| Tier 2 cities | 70–90 |
| Tier 3 cities | 40–60 |
| Smaller cities | 30–50 |

---

## Ground transport (total, USD)

| Scenario | Estimate |
|---|---|
| Airport transfer (single city, each way) | 30–80 |
| Local transport for multi-day event | 20–50 per day |
| Car hire (if required, per day) | 60–100 |

For most single-city events, budget 100–200 USD total for ground transport.

---

## Sample calculation

**Event:** 2-day conference in Berlin, Germany  
**Origin:** Nairobi, Kenya  
**Nights:** 3 (arrive day before, depart day after)

| Item | Estimate |
|---|---|
| Airfare (Africa ↔ Europe, midpoint) | 1,100 |
| Hotel (3 nights × 200 USD) | 600 |
| Meals (3 days × 55 USD) | 165 |
| Ground transport | 150 |
| **Total** | **2,015** |

Rounded: **2000**

---

## Notes

- For virtual events, always return `0`.
- If the user is a local speaker (event is in their city), return 0 for airfare and 0 for hotel. Include only ground transport and meals.
- If a sponsorship or event grant covers travel, note this in the business justification but still include the full cost estimate so the DevRel XLT can see the baseline.
- Do not inflate estimates. Use midpoints unless there is a specific reason to go higher (peak travel season, late booking, remote destination).
