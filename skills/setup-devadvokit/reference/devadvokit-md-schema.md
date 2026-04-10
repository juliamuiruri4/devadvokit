# DevAdvokit Context File Schema

Reference for the `/setup-devadvokit` skill. Use this to assess whether a user's answer is strong enough to be useful, and to prompt better follow-up questions when it isn't.

---

## Field-by-field guide

### Identity

**Name**
What the user goes by professionally. First name is enough unless they prefer both.
- Thin: "K"
- Good: "Kat"

**Current role**
Job title and company name.
- Thin: "Developer advocate"
- Good: "Senior Developer Advocate at Acme Corp"

**Current company**
Company name alone — extracted from the role field if given together.

**Company one-liner**
A plain-language description of what the company does. Not a tagline. Not a mission statement.
- Thin: "We help developers build better software"
- Good: "Acme makes a managed database platform for teams that don't want to run Postgres themselves"

If the answer sounds like marketing copy, ask: "Can you describe what it does in a sentence you'd say to a friend who isn't technical?"

**Years in DevRel**
A number or a range ("about 5", "7+"). If they say "a while" or "quite a few", ask for a number.

**Location**
City, country, or region — whatever level of detail the user is comfortable with. Used in bios.
- Thin: "Europe"
- Good: "Berlin, Germany" or "London, UK"

If they say they're remote, ask where they're based rather than accepting "remote" as the answer.

---

### Personal

**Hobbies and interests**
What the user does outside work. This feeds into the bio generator's personal/professional balance slider. Anything is valid — the goal is specificity, not impressiveness.
- Thin: "Reading and sport"
- Good: "Distance running (training for my second marathon), cooking without recipes, occasional amateur astronomy"

If the answer is thin, ask: "Is there anything specific you're into — a particular genre, sport, hobby, or thing you've been obsessing over recently?"

Don't push if the user prefers to keep this minimal. Some people want a professional-only bio and that's fine.

---

### Background

**Current role specialisms**
Technical domains, audiences, or types of work this person focuses on now.
- Thin: "I do a bit of everything"
- Good: "Mostly backend-focused content — APIs, databases, infrastructure. I work primarily with engineers, not developers in general. A lot of conference talks and code samples, less video."

If the answer is vague, ask: "What would you say are the two or three areas where you have the most depth right now?"

**Previous roles**
Most recent first. For each: title, company, main focus areas.
- Thin: "I've worked at a few companies before"
- Good:
  - "DevRel Lead at Stripe (2021–2023) — payments API, developer onboarding, internal tooling docs"
  - "Developer Advocate at Twilio (2019–2021) — messaging APIs, Python and Node ecosystems, community building"

If the user gives company names without specialisms, ask: "What were you mainly focused on in that role?"

**Career-wide specialisms**
Themes or skills that have run across multiple roles.
- Thin: "Communication and technical skills"
- Good: "API design ergonomics, onboarding and DX, open source community engagement, developer education at scale"

---

### Audience

**Primary audience**
Be specific. Job title + seniority + situation is the target level of detail.
- Thin: "Developers"
- Good: "Mid-to-senior backend engineers who are evaluating or already using managed cloud databases. Typically at companies with 20–500 engineers. They care about reliability and operational cost, not just features."

If the answer is thin, ask: "If you picture someone in the audience of your last talk or a reader of your last post — who are they, and what were they trying to figure out?"

---

### Content

**Platforms**
Where they actually publish. Be specific.
- Thin: "Online"
- Good: "Company engineering blog, personal Substack, conference talks, occasional LinkedIn posts"

**Content pillars**
Recurring themes across their output.
- Thin: "Technical topics"
- Good: "API design, developer experience metrics, making infrastructure accessible to product engineers, conference speaking craft"

**Writing voice**
How they write, not how they aspire to write.
- Thin: "Clear and concise"
- Good: "Direct, opinionated, no padding. I use short sentences and tend to lead with the point. I don't do warm-up paragraphs."

**Avoid**
Words, phrases, tones, or formats they actively dislike or want to stay away from.
- Thin: "Nothing specific"
- Good: "Buzzwords like 'shift left' or 'developer-first'. Anything that sounds like a press release. Numbered lists as a substitute for actual argument."

---

## Content Library

Each item in the content library should have:
- **Title**: the actual title, or a working description if no formal title
- **Type**: talk, blog post, video, podcast, newsletter, other
- **Where**: event name, publication name, URL if known
- **Year**: four-digit year
- **Summary**: one sentence on the main argument or takeaway — not a description of what the content covers, but what it argues or demonstrates

**Thin summary**: "A talk about API design best practices"
**Good summary**: "Argues that most API versioning strategies create more problems than they solve and makes the case for designing for extension instead"

If a summary is thin, ask: "What's the one thing you want someone to take away from that piece?"
