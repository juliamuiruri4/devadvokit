# CFP Evaluation Criteria

What programme committees actually look for, distilled from publicly available CFP rubrics, reviewer guides, and post-selection writeups from events including PyCon, KubeCon, Strange Loop, FOSDEM, DevRelCon, and NDC.

Use this to assess whether a talk's raw material is strong enough before generating output, and to identify which elements need more development.

---

## Abstract clarity

The abstract is the first filter. Reviewers read dozens in a session — unclear abstracts are skipped, not re-read.

**What reviewers want:**
- A concrete problem statement in the first two sentences
- A clear indication of who the talk is for
- Specific, believable takeaways (not "you'll learn how to think about X")
- A sense of the speaker's angle or perspective — not just a topic description

**Red flags:**
- Opens with a question that doesn't get answered ("Have you ever wondered why...?")
- Describes the speaker's journey rather than the audience's outcome
- Uses jargon without payoff
- Promises things the format can't deliver (e.g. "deep dive" in a 20-minute slot)

---

## Audience fit

Reviewers assess whether the talk matches the expected audience for the event. A talk that's right for a general developer conference may be wrong for a specialist tools summit.

**What reviewers want:**
- Specificity: "senior platform engineers evaluating service mesh options" beats "engineers who work with distributed systems"
- Alignment with the event's documented focus areas or attendee profile
- Realistic scope for the audience's prior knowledge

**Red flags:**
- "This talk is for everyone" — it will be deprioritised in favour of talks with a clear fit
- Assumes knowledge the audience is unlikely to have (or over-explains what they already know)
- Mismatch between claimed audience and actual content

---

## Originality vs. proven topic

There is no single answer here — reviewers balance both.

**What reviewers want:**
- A clear angle that distinguishes the talk from the obvious version of the topic
- For well-worn topics: a fresh lens, new data, a specific context, or a contrarian take
- For new topics: enough credibility signal that the speaker can deliver — not just novelty

**Red flags:**
- "Introduction to X" talks at intermediate/advanced events
- Topics already well-covered at the same event in prior years with no new angle
- Pitching the angle in the abstract without delivering it (all setup, no substance)

---

## Title mechanics

Titles do one job: get a reviewer or attendee to read the abstract.

**What works:**
- Specific beats vague ("How we cut our API latency by 60% without touching the database" beats "Improving API Performance")
- Tension or surprise gets attention ("The test suite that passed while production was on fire")
- Numbers work when they're real, not decorative
- Short is better when the topic is clear without elaboration

**What doesn't work:**
- Generic titles that could apply to 50 different talks ("Building Better APIs", "The Future of DevRel")
- Colon constructions that front-load a vague category ("Developer Experience: A Deep Dive into...")
- Question marks — they're almost always weaker than the declarative version of the same title
- Puns that require explanation

---

## Learning outcomes

Learning outcomes are used by reviewers to assess whether the talk has a real structure and by attendees to decide whether to attend.

**What works:**
- Specific, actionable verbs: "identify", "write", "measure", "diagnose", "refactor"
- Outcomes the audience can actually use: tools, frameworks, decision criteria, checklists, mental models
- Scoped to what the format can deliver

**What doesn't work:**
- "Understand X" — understanding is not measurable and signals the speaker hasn't committed to concrete takeaways
- "Appreciate the importance of X" — not an outcome
- Outcomes that restate the abstract rather than decomposing it
- More outcomes than the format can support (a 20-minute talk with 8 learning outcomes will deliver none of them well)

---

## Speaker credibility

Reviewers want to know the speaker has earned the right to give this talk. This isn't about fame — it's about whether the speaker has specific, first-hand experience with the problem.

**Strong credibility signals:**
- Specific data, incidents, or results ("we ran this with 12 teams over 6 months")
- A unique position or access ("I reviewed 200 OSS contributor surveys for this")
- Track record with the specific topic, not just in the general domain
- Prior delivery history at events of comparable or greater scale

**Weak credibility signals:**
- "I've always been passionate about X"
- "I read a lot about this topic"
- Generic seniority claims without connection to the specific talk

---

## Format fit

The session format should determine scope. Reviewers flag talks where the scope and format are misaligned.

| Format | Typical scope |
|---|---|
| Lightning talk (5–10 min) | One idea, one takeaway |
| Talk (20–30 min) | One problem, 2–3 takeaways, limited time for interactive elements |
| Talk (45–60 min) | Can handle more nuance, one extended example or case study |
| Workshop (90+ min) | Hands-on practice, participants produce something |
| Panel | Discussion-based, no strong takeaway structure expected |

If the scope of the proposed talk doesn't fit the format, flag it before generating output.
