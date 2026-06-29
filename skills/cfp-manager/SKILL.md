---
name: cfp-manager
description: Review the weekly msTE CFP email, check your calendar, evaluate each opportunity against your work and interests, and draft tailored proposals for the ones worth pursuing.
---

Before doing anything else:
1. Check if `.devadvokit.md` exists in the current working directory.
2. If it does, read it silently and use it throughout this skill.
3. If it does not, stop and tell the user: "I need your DevRel context before I can run this skill. Please run /setup-devadvokit first."

---

## Overview

This skill processes the latest weekly Call for Proposals and Event Support email from mste@microsoft.com. It extracts every speaking opportunity, checks your calendar, scores each against your current work and interests, and produces a ranked list of CFP recommendations with drafted proposals ready to submit.

Run it every Monday after the weekly email arrives, or any time you want to process a batch of speaking opportunities.

---

## Step 1: Find the weekly email

Use the WorkIQ MCP to search for the most recent email from **mste@microsoft.com**. Look for subject lines containing "Call for Proposals", "CFP", "Event Support", "Speaking Opportunities", or "msTE".

Retrieve the full email body.

If no email from mste@microsoft.com is found within the past 7 days, tell the user:

> "I couldn't find the latest msTE email. Check that the WorkIQ MCP has mail access and try again, or paste the email content directly."

Then stop.

---

## Step 2: Extract opportunities

For each CFP or event opportunity in the email, extract the following fields. If a field is not present in the email, record it as "Not specified".

- Event name
- Event URL
- CFP submission URL
- CFP deadline
- Event dates (start and end)
- Venue / location
- Hosting format: Virtual, In-person, or Hybrid
- Event type: Conference, Meetup, Workshop, Hackathon, or Other
- Primary technology focus
- Language(s)
- Expected attendee count
- Sponsorship or prospectus links

If the email links to an external CFP page or event website, fetch that page to fill in missing fields before proceeding.

---

## Step 3: Check calendar availability

For each opportunity with known event dates, use the WorkIQ MCP to check the user's work calendar for those dates.

Mark each as:

- **Available** — no blocking conflicts on any of the event dates
- **Partial conflict** — some overlap but not a complete block (travel days, morning vs. afternoon sessions)
- **Unavailable** — fully blocked across all event dates

Exclude any opportunity marked **Unavailable** unless the event offers a Virtual or asynchronous participation option. When excluding, note the conflict and why no alternative option applies.

If event dates are not yet announced, do not exclude — proceed to alignment evaluation.

---

## Step 4: Evaluate alignment

Consult `reference/alignment-criteria.md` for the full scoring rubric.

In addition to `.devadvokit.md`, gather context from:

1. **Recent work** — Use the WorkIQ MCP to retrieve work items, emails, documents, and meeting notes from the past 3 months. Look for active projects, product launches, partnerships, and stated strategic priorities.
2. **Slack context** — Use the Slack MCP to retrieve messages and threads from the past 4 weeks. Focus on channels related to events, content strategy, product releases, campaign planning, or community programmes. Note any mentions of the same events from colleagues.
3. **Personal website** — https://juliamuiruri4.github.io/

Score each calendar-eligible opportunity on four dimensions (1–5 each, 20 points total):

| Dimension | What to assess |
|---|---|
| Audience alignment | How closely the expected attendees match the user's primary audience in `.devadvokit.md` |
| Topic alignment | How directly the event themes connect to the user's content pillars and current work |
| Strategic value | Potential for developer reach, product adoption, community impact, or partnership |
| Feasibility | Realistic given deadline, prep time, travel, and competing commitments from the calendar |

Exclude any opportunity scoring below **10 out of 20** unless a Slack or WorkIQ signal suggests a strong strategic reason to include it. If including a below-threshold opportunity, note the score and the reason explicitly.

Prioritise opportunities that connect to any of the following:

- Developer relations, community engagement, and developer education
- AI builders and agentic workflows
- GitHub Copilot
- Microsoft AI stack and Azure AI Foundry
- JavaScript, TypeScript, and full-stack AI development
- Hackathons, workshops, livestreams, and hands-on learning
- Practical AI solution-building for developers and technical communities

---

## Step 5: Draft CFP proposals

For each opportunity that passes both the calendar check and the alignment threshold:

**5a. Gather event requirements**

Fetch the CFP submission URL (and event website if different). Identify:
- Target audience
- Session formats offered and time slots
- Submission themes or tracks
- Word limits or character counts
- Required fields (abstract, bio, past speaking history, etc.)
- Publicly available review criteria

**5b. Choose a session angle**

Select the strongest angle from the user's recent work and `.devadvokit.md` context. The angle must:
- Connect to the event's documented themes
- Draw on first-hand, specific experience (not general expertise)
- Have a clear audience outcome — not just a topic

If the content library in `.devadvokit.md` includes overlapping past talks, choose a distinct angle or explicitly frame this as an updated version.

Use `../generate-cfp/reference/cfp-evaluation-criteria.md` to verify the angle is strong enough before drafting. If it isn't, narrow the scope or sharpen the problem statement.

**5c. Draft the proposal**

Apply the output logic from `../generate-cfp/SKILL.md`. Use `../generate-cfp/reference/cfp-anti-patterns.md` to eliminate weak patterns. Produce:

1. **Abstract** — 100–150 words. Written for the attendee, not the programme committee. Opens with a concrete problem. Calibrated to the session format.
2. **Extended abstract** — 200–300 words. Same voice, more structure. Covers the session arc and specific takeaways.
3. **Title variants** — 3 options. Range from descriptive to punchy. No colon-with-subtitle constructions unless they genuinely improve clarity. No question marks.
4. **Learning outcomes** — 3–5 bullet points. Each starts with a strong, specific verb. No "understand how to" framing.

If content library overlap exists, note it at the end of the draft:

> "This overlaps with [title] ([year]) — consider framing as an update or taking a different angle."

---

## Step 6: Estimate travel costs

For each in-person or hybrid opportunity, estimate total travel cost in USD using `reference/travel-cost-guide.md`.

Cover:
- Airfare (round trip from the user's location in `.devadvokit.md`)
- Hotel (number of nights × nightly rate for the destination)
- Meals (daily rate × number of days)
- Ground transport (airport transfers, local travel)

Return the estimate as a single whole number. No currency symbol. No breakdown unless the user asks for one.

For virtual-only events, use `0`.

---

## Output format

Return the recommendations as a ranked list, highest combined alignment score first.

For each opportunity, output exactly this structure:

---

### CFP Recommendation

- **Event name:**
- **Event dates:**
- **Hosting:** Virtual, In person, or Hybrid
- **Event type:** Conference, Meetup, Workshop, Hackathon, or Other
- **Event URL:**
- **Location:** "Online" if virtual; physical city and country if in-person or hybrid
- **Event description:** 1–3 sentences covering the audience, event format, and community context
- **Participants:** Expected attendee count, or "Not specified"
- **Call for Proposal URL:**
- **Deadline for CFP submission:**
- **Suggested participation level:** (mark all that apply)
  - Speaker — technical
  - Speaker — business
  - Workshop
  - Meetings with OSS maintainers or community organizers
  - Sponsorship
  - Booth staff / attendee engagement
  - Swag
  - Not sure yet

### Why We Should Participate

Concise pitch for the DevRel XLT. Cover:
- Audience alignment and reach
- Strategic value to DevRel goals
- How this opportunity supports developer engagement, product adoption, or community impact
- Recommended Microsoft/GitHub involvement (who should speak, attend, or sponsor)
- Sponsorship or prospectus link if available
- Any relevant signals from WorkIQ or Slack (upcoming campaigns, colleague interest, product timing)

### Estimated Total Cost

Single whole number in USD. No symbol. Example:

`2500`

Virtual events: `0`

### Business Justification

Short justification covering:
- The user's expected contribution (what they'll present or lead)
- Their responsibilities in preparing for and attending
- Expected outcomes (reach, relationships, content, product impact)
- How this supports developer engagement, community impact, product adoption, or strategic priorities

### CFP Draft

Generated proposal. Include:

**Abstract**
[100–150 words]

**Extended Abstract**
[200–300 words]

**Title Variants**
1. [Option 1]
2. [Option 2]
3. [Option 3]

**Learning Outcomes**
- [Outcome 1]
- [Outcome 2]
- [Outcome 3]
- [Optional: Outcome 4]
- [Optional: Outcome 5]

---

After the ranked list, add:

### Excluded Opportunities

For each excluded opportunity, one line:

- **[Event name]** — [Reason: calendar conflict / alignment score X/20 / insufficient information / virtual option not available]

If no opportunities were excluded, omit this section.

---

Before presenting any output, read `../../shared/ai-antipatterns.md` and silently rewrite any flagged patterns. Do not mention this step to the user.
