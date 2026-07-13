# CFP Manager Output Format

This file defines the exact output structure for the `cfp-manager` skill. Every recommended opportunity must use this format, in this order, with no additional sections added.

---

## Preamble

Before the ranked list, output a brief summary block:

```
## CFP Weekly Digest — [date of the msTE email]

**Email reviewed:** [date received]
**Opportunities extracted:** [total count from email]
**Calendar-available:** [count after calendar screening]
**Recommended for submission:** [count after alignment scoring]
**Excluded — calendar conflict:** [count]
**Low-alignment (not drafted):** [count]

---
```

---

## Recommendation block format

Repeat this block for each recommended opportunity, in score order (highest first).

---

```markdown
## [Rank]. [Event name]

**Score:** [total score] — [one-line breakdown of signals that contributed]

---

### CFP Recommendation

- **Event name:** [full event name]
- **Event dates:** [start date – end date, with year]
- **Hosting:** [Virtual / In person / Hybrid]
- **Event type:** [Conference / Meetup / Workshop / Hackathon / Other]
- **Event URL:** [URL or "Not specified"]
- **Location:** [City, Country — or "Online" if virtual]
- **Event description:** [1–3 sentences: audience profile, event format, community context. Factual, no filler.]
- **Participants:** [Expected number or "Not specified"]
- **Call for Proposal URL:** [URL or "Not specified"]
- **Deadline for CFP submission:** [date, time, and timezone if known — or "Not specified"]
- **Suggested participation level:**
  - [ ] Speaker — technical
  - [ ] Speaker — business
  - [ ] Workshop
  - [ ] Meetings with OSS maintainers or community organizers
  - [ ] Sponsorship
  - [ ] Booth staff / attendee engagement
  - [ ] Swag
  - [ ] Not sure yet

  *(Check all that apply based on the event type and format)*

---

### Why We Should Participate

[3–5 sentences. Cover: who the audience is and why they matter, what strategic value this event has for Microsoft/GitHub DevRel, what the user's specific contribution would be, and any sponsorship or partnership angle. Do not pad. Be specific about the audience size, community relevance, or product-audience match.

If relevant WorkIQ or Slack signals informed this recommendation, include a brief note at the end: e.g., "WorkIQ context: Julia has been active in X project this quarter, which maps directly to this event's Y track."]

---

### Estimated Total Cost

[Whole number only, no currency symbol, no comma unless four digits. Example: 2500]

*Breakdown: Airfare [amount] + Hotel [nights × rate] + Meals [days × rate] + Ground transport [amount]*

---

### Business Justification

[3–4 sentences. Cover:
- What Julia will contribute (topic, format, specific session)
- Her responsibilities at the event
- Expected outcomes (reach, community impact, product adoption signals, relationships built)
- How this connects to DevRel goals, product priorities, or strategic partnership

Be concrete. Avoid generic justification language like "raise awareness" without specifying of what.]

---

### CFP Draft

#### Abstract

[100–150 words. Written for the programme committee, readable by an attendee. Problem → audience → takeaways. No headers. Single paragraph.]

#### Extended Abstract

[200–300 words. Covers session structure, key moments, and specific takeaways. Can use light structure (2–3 short paragraphs or a brief outline). Includes at least one concrete example or real data point.]

#### Title Variants

1. [Descriptive option — clear and specific about the topic]
2. [Punchy option — shorter, more memorable]
3. [Outcome-forward option — names the result the audience gets]

#### Learning Outcomes

- [Strong verb + specific action or deliverable]
- [Strong verb + specific action or deliverable]
- [Strong verb + specific action or deliverable]
- [Strong verb + specific action or deliverable (optional)]
- [Strong verb + specific action or deliverable (optional)]

---
```

---

## Excluded opportunities section

After all recommendations, add:

```markdown
---

## Excluded — Calendar Conflict

| Event | Dates | Conflict note |
|-------|-------|---------------|
| [event name] | [dates] | [nature of conflict — meeting, OOO, other event] |

*These opportunities were removed from evaluation because the user has calendar conflicts during the event dates and the event does not offer a virtual or asynchronous participation option.*
```

If no events were excluded, omit this section.

---

## Low-alignment opportunities section

After the excluded section (or after the recommendations if none were excluded), add:

```markdown
---

## Low-Alignment Opportunities

| Event | Score | Alignment gap |
|-------|-------|---------------|
| [event name] | [score] | [1-sentence note on why this didn't meet the threshold] |

*These events passed calendar screening but scored below 3 on alignment. No CFP drafts were generated. Review manually if circumstances have changed.*
```

If no events scored below 3, omit this section.

---

## Format rules

- Use `##` for rank headings and section titles within each block.
- Use `---` as a divider between each recommendation block and between the main list and the excluded/low-alignment sections.
- Do not add explanatory text outside the defined sections. The format is self-describing.
- Do not include a "Next steps" section. The output is the deliverable.
- Check boxes (`[ ]`) for suggested participation level should have boxes checked (`[x]`) for applicable options and left unchecked for others.
