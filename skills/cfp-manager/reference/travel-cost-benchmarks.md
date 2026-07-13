# Travel Cost Benchmarks

This file is used by the `cfp-manager` skill to generate Estimated Total Cost in Step 5. Use these benchmarks to produce a reasonable whole-number USD estimate for each in-person or hybrid opportunity.

All estimates are per-trip. Round the total to the nearest hundred. For virtual events, return `0` unless the user has flagged known participation costs (e.g. streaming equipment, session recording fees).

---

## How to estimate

1. Identify the event location from the extracted data.
2. Determine the travel zone based on the location (see zones below).
3. Identify the event duration in days.
4. Add airfare + hotel + meals + ground transport.
5. Round to the nearest hundred.

If the event location is `Not specified` or ambiguous, use the **Unknown** estimate.

---

## Airfare benchmarks (round trip, economy)

Base location: Seattle, WA, USA (or nearest major hub for international travel)

| Destination region | Airfare estimate |
|--------------------|-----------------|
| Pacific Northwest (within 3 hours drive) | 0 — drive or no flight needed |
| West Coast US (CA, OR, NV, AZ) | 300–500 |
| Domestic US (non-West Coast) | 400–700 |
| Canada (Toronto, Vancouver, Montreal) | 350–600 |
| Western Europe (UK, Germany, France, Netherlands, Spain, etc.) | 800–1400 |
| Eastern Europe | 900–1500 |
| Latin America (Mexico, Brazil, Argentina, Colombia) | 600–1100 |
| Middle East (UAE, Israel, Saudi Arabia) | 1000–1800 |
| South Asia (India, Pakistan, Bangladesh) | 1000–1700 |
| Southeast Asia (Singapore, Thailand, Philippines, Vietnam) | 1000–1700 |
| East Asia (Japan, South Korea, China) | 900–1600 |
| Africa | 1100–2000 |
| Australia / New Zealand | 1200–2000 |
| Unknown | 800 (default) |

Use the midpoint of the range for a single estimate.

---

## Hotel benchmarks (per night, USD)

| City tier | Rate per night |
|-----------|---------------|
| Tier 1 — Major global cities (NYC, London, San Francisco, Tokyo, Sydney, Dubai, Singapore) | 220–320 |
| Tier 2 — Large regional cities (Chicago, Austin, Berlin, Amsterdam, Toronto, Mumbai, Seoul) | 150–220 |
| Tier 3 — Mid-size cities (most conference cities outside Tier 1/2) | 100–160 |
| Virtual / unknown | 0 |

Default to Tier 2 if city tier is unclear.

Add 1 night for events with evening programming that starts before the user can arrive day-of. Add 1 night for events with early morning starts that require overnight travel.

---

## Meals and incidentals (per day, USD)

| Location type | Daily estimate |
|---------------|---------------|
| Major global city | 80–100 |
| Standard conference city | 50–70 |
| Virtual | 0 |

Use 60 as the default for unknown locations.

Conference events often include provided meals on conference days — reduce by 30% per day if the event website or CFP explicitly notes meals are included.

---

## Ground transport (per trip)

| Scenario | Estimate |
|----------|---------|
| Airport to hotel (taxi/rideshare, single trip each way) | 40–100 per leg depending on city size |
| Local transit during event | 20–40 per day |
| Virtual | 0 |

Default to 80 total (round trip airport transfers) unless the city is known to have high transport costs.

---

## Sample estimates

| Scenario | Airfare | Hotel (2 nights) | Meals (2 days) | Transport | Total |
|----------|---------|-------------------|----------------|-----------|-------|
| 1-day event, domestic US | 550 | 360 (2 nights × 180) | 120 | 80 | **1100** |
| 2-day conference, Western Europe | 1100 | 500 (2 nights × 250) | 180 | 120 | **1900** |
| 3-day conference, East Asia | 1250 | 480 (3 nights × 160) | 200 | 100 | **2000** |
| Virtual event | 0 | 0 | 0 | 0 | **0** |

---

## Notes

- These are budget estimates for planning purposes only. Actual costs vary by timing, booking lead time, and company travel policy.
- For events in cities where Microsoft has an office, hotel costs may be lower if the user can stay at a nearby corporate rate property.
- Do not inflate estimates to be conservative. Use the midpoint of the applicable ranges. The goal is a realistic baseline, not a worst-case ceiling.
- If the event is listed as hybrid and the user is attending virtually, use `0` unless the event has a registration fee.
