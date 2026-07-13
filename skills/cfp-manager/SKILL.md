---
name: cfp-manager
description: Weekly CFP pipeline that reads the mste@microsoft.com email, checks your calendar, evaluates alignment with your work, and drafts proposals — returning a ranked list of recommended speaking opportunities.
---

Before doing anything else:
1. Check if `.devadvokit.md` exists in the current working directory.
2. If it does, read it silently and use it throughout this skill.
3. If it does not, stop and tell the user: "I need your DevRel context before I can run this skill. Please run /setup-devadvokit first."

Read `reference/cfp-scoring-rubric.md` and `reference/output-format.md` silently before starting. These govern how you evaluate, rank, and format every opportunity.

---

## What this skill does

This skill runs the full weekly CFP pipeline in a single pass:

1. **Read** — finds and extracts the latest weekly msTE CFP email from mste@microsoft.com
2. **Screen** — checks your calendar for availability on event dates
3. **Score** — evaluates each opportunity against your work, interests, and strategic priorities
4. **Draft** — generates a CFP proposal for each recommended opportunity
5. **Report** — returns a ranked recommendation list with cost estimates and business justification

Run this every Monday after the msTE email arrives. If the email hasn't arrived yet, the skill will say so and stop.

---

## Step 1: Read the weekly CFP email

Use the **WorkIQ MCP Server** to retrieve the most recent email from `mste@microsoft.com` with the subject line containing "Call for Proposals", "CFP", "Event Support", or "Speaking Opportunities". Limit to emails received in the past 7 days.

If no matching email is found, stop and tell the user:

> "I couldn't find a recent CFP email from mste@microsoft.com. The email may not have arrived yet, or it may have a different subject line than expected. Try again after the email arrives, or paste the email content directly into the chat."

If the user pastes email content directly, use that instead.

---

### Extracting event data

For each event or CFP opportunity mentioned in the email, extract the following fields. If a field is not present in the email, mark it as `Not specified`:

| Field | Description |
|-------|-------------|
| **Event name** | Full event name as listed |
| **Event URL** | Link to the event website |
| **CFP URL** | Link to the CFP submission form or page |
| **CFP deadline** | Submission deadline date and time, with timezone if specified |
| **Event dates** | Start and end dates |
| **Venue / location** | City, country, or venue name |
| **Hosting format** | Virtual, In person, or Hybrid |
| **Event type** | Conference, Meetup, Workshop, Hackathon, or Other |
| **Primary technology focus** | Main technology area (e.g. AI, cloud, web, DevOps) |
| **Language** | Language(s) of the event |
| **Expected attendees** | Number of expected participants, if stated |
| **Sponsorship / prospectus link** | Link to sponsorship or event prospectus, if present |

Build a structured list of all extracted opportunities before moving to Step 2.

---

## Step 2: Check calendar availability

For each extracted opportunity, use the **WorkIQ MCP Server** to check the user's work calendar for the event dates.

- If the user has **no conflicts**: mark the opportunity as `Available` and proceed to Step 3.
- If the user has **conflicts but the event is virtual, asynchronous, or offers recorded sessions**: mark as `Available (virtual only)` and note the conflict. Include it in the pipeline but flag the format constraint in the final output.
- If the user has **conflicts and the event is in-person only**: mark as `Excluded — calendar conflict` and remove it from further evaluation. Log it at the end under "Excluded opportunities" with the conflict reason.

Do not ask the user about calendar conflicts — resolve this silently and reflect the outcome in the final output.

---

## Step 3: Evaluate alignment

For each `Available` or `Available (virtual only)` opportunity, score alignment against the user's work and strategic priorities.

### Context sources to use

Gather context from all three sources before scoring:

1. **`.devadvokit.md`** — the user's content pillars, audience, writing voice, and content library (already read in the preamble)
2. **WorkIQ MCP Server** — query the user's recent activity from the past 3 months: recent documents, projects, meetings, and email threads. Look for recurring topics, ongoing projects, and stated priorities.
3. **Slack MCP Server** — search the user's recent Slack messages for signals about current focus areas, product launches, community conversations, and active threads. Look for channels related to DevRel, GitHub Copilot, AI, and any events they're already involved in.

Combine these sources into a brief internal picture of the user's current focus. Do not surface this synthesis to the user — use it silently to inform scoring.

### Scoring

Consult `reference/cfp-scoring-rubric.md` for the full scoring methodology. Apply the following signal categories:

**High-signal alignment (score +3 each)**
- GitHub Copilot or GitHub developer tools
- Agentic workflows and AI automation
- Azure AI Foundry or Microsoft AI stack
- JavaScript or TypeScript development
- Developer relations, community engagement, DevRel practice
- Hands-on formats: workshops, hackathons, livestreams

**Medium-signal alignment (score +2 each)**
- AI builders and practical AI application development
- Full-stack or cloud-native development
- Developer education and training
- Open source communities and OSS maintainers
- Technical content creation and storytelling

**Low-signal alignment (score +1 each)**
- General software development conferences
- Adjacent developer audiences (data, platform, infra)
- Emerging tech or research-oriented events

**Negative signals (score -2 each)**
- Primary audience is non-technical (executives, marketers, HR)
- Event is in a domain with no overlap with user's specialisms
- CFP is highly restrictive to topics outside the user's work

**Bonus signals (score +1 each)**
- The CFP deadline is more than 2 weeks away (sufficient drafting time)
- The event reaches more than 500 attendees
- The event has a track or category that maps directly to the user's content pillars
- There is a sponsorship or prospectus opportunity in addition to speaking

Total each opportunity's score. Any opportunity scoring below **3** is excluded from draft proposals and listed at the end under "Low-alignment opportunities".

---

## Step 4: Draft CFP proposals

For each opportunity that passed Steps 2 and 3 (Available + score ≥ 3), generate a full CFP proposal.

Before drafting, gather the following for each event:
- Session formats and lengths accepted (from the CFP URL or event website, if accessible)
- Any stated theme, track, or focus for the CFP cycle
- Word limits or character limits for abstract submission
- Whether the event requests learning outcomes, speaker bio, or supporting materials

Then run the `/generate-cfp` skill logic inline (do not ask the user to run it separately). Use the user's `.devadvokit.md` context, the WorkIQ and Slack signals from Step 3, and the event-specific requirements gathered above.

### Proposal calibration rules

When drafting each proposal:

- **Abstract**: 100–150 words unless the event specifies otherwise. Written for the programme committee but legible to an attendee.
- **Extended abstract**: 200–300 words. Covers session structure, key moments, and specific takeaways. Include one concrete example or data point.
- **Title variants**: 3 options. One descriptive, one punchy, one that foregrounds the outcome. No rhetorical questions. No colons unless they genuinely help.
- **Learning outcomes**: 3–5 bullet points. Each starts with a strong verb and names a specific action or output. "Understand how AI works" is not a learning outcome.
- **Angle check**: Before finalising, scan the content library in `.devadvokit.md`. If a past talk covers similar ground, note it and adjust the angle so this proposal extends rather than repeats the existing work.

---

## Step 5: Assemble the recommendation list

Order the final list by score, highest first. For tied scores, prioritise the opportunity with the earlier CFP deadline.

For each recommended opportunity, produce the full output block defined in `reference/output-format.md`.

After the ranked recommendations, include two optional sections:

### Excluded — calendar conflict
List any opportunities removed in Step 2, with event name, dates, and the nature of the conflict.

### Low-alignment opportunities
List any opportunities that passed calendar screening but scored below 3 in Step 3. Include event name, score, and a one-line note on the gap.

---

## Tone and language

All output — event descriptions, business justifications, CFP drafts — must:

- Sound like a practitioner wrote it, not an AI assistant
- Be specific and grounded (cite actual topics, real audiences, concrete outcomes)
- Not inflate stakes or use grandiose framing
- Not use the patterns listed in `../../shared/ai-antipatterns.md`

---

Before presenting any output, read `../../shared/ai-antipatterns.md` and silently rewrite any flagged patterns. Do not mention this step to the user.
