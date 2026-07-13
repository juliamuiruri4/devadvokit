# CFP Scoring Rubric

This rubric is used by the `cfp-manager` skill to score and rank speaking opportunities. Apply it in Step 3 after calendar screening. Scores determine which opportunities receive CFP drafts and their order in the final recommendation list.

---

## Scoring model

Each opportunity starts at **0**. Add or subtract points based on the signals below. No field is required — score what's present and leave the rest at 0.

### High-signal alignment (+3 each)

Apply when the event's primary topic, audience, or CFP focus directly maps to one of these areas:

- **GitHub Copilot or GitHub developer tools** — the event covers AI-assisted development, GitHub's product suite, or the developer experience on GitHub. Score if at least one track or submission category aligns.
- **Agentic workflows and AI automation** — the event is interested in autonomous AI systems, agent orchestration, tool use, or multi-step AI task execution. Score if the CFP explicitly invites these topics or the audience is building these systems.
- **Azure AI Foundry or Microsoft AI stack** — the event covers Azure OpenAI, AI Foundry, Semantic Kernel, Phi models, or the broader Microsoft AI platform. Score if the technology footprint overlaps.
- **JavaScript or TypeScript development** — the event is a JS/TS conference, or has a dedicated web/frontend track. Score if the user's JS/TS work is a natural fit.
- **Developer relations, community engagement, DevRel practice** — the event is a DevRel-specific event (e.g. DevRelCon, community-led conference) or has a track for developer advocacy, community building, or technical content creation.
- **Hands-on formats: workshops, hackathons, livestreams** — the event is structured around participation rather than passive attendance. Score if the format creates direct engagement with builders.

### Medium-signal alignment (+2 each)

Apply when the overlap is real but not the event's primary focus:

- **AI builders and practical AI application development** — the event audience is building AI-powered products or services, but not necessarily with Microsoft tools. Score if the user's practical AI content would land here.
- **Full-stack or cloud-native development** — the event covers web, API, serverless, or cloud deployment. Relevant when the user's content touches deployment, integration, or end-to-end architecture.
- **Developer education and training** — the event is focused on teaching, learning paths, or upskilling. Score if the user's educational content style (demos, workshops, hands-on guides) is a primary format.
- **Open source communities and OSS maintainers** — the event draws OSS contributors or maintainer communities. Score if the user's content or tools have OSS relevance.
- **Technical content creation and storytelling** — the event has a track for technical writing, documentation, developer experience, or content strategy.

### Low-signal alignment (+1 each)

Apply when there's marginal relevance that shouldn't be ignored:

- **General software development conferences** — broad-scope tech events where the user could find a relevant audience in a specific track, but the event as a whole is not targeted.
- **Adjacent developer audiences** — data engineers, platform engineers, DevOps, infrastructure teams. The user's content could apply but would need reframing.
- **Emerging tech or research-oriented events** — academic, research, or early-stage technology events where the user's work is relevant but the audience is less likely to be practitioners building today.

### Negative signals (-2 each)

Apply when these are present — they reduce the score regardless of positive signals:

- **Primary audience is non-technical** — the majority of attendees are executives, marketers, HR, business analysts, or other non-developer roles. Speaker slots at these events rarely give the user the technical depth they need to be effective.
- **Domain mismatch** — the event is focused on a technology or industry vertical with no meaningful overlap with the user's specialisms (e.g. hardware, embedded systems, pure data science, enterprise ERP).
- **Highly restrictive CFP scope** — the CFP has narrow topic requirements that exclude the user's current work entirely. Score this only if the CFP URL or event website makes the restriction explicit.

### Bonus signals (+1 each)

Apply these independently of the category signals above:

- **CFP deadline ≥ 2 weeks away** — the user has sufficient time to submit a quality proposal without rushing.
- **Event reaches 500+ attendees** — larger events offer proportionally higher DevRel reach. Use the expected attendees field from Step 1.
- **Track or category match** — the CFP has a named track (e.g. "AI and ML", "Developer Tooling", "Community") that directly maps to the user's content pillars as defined in `.devadvokit.md`.
- **Sponsorship or prospectus available** — a sponsorship opportunity exists alongside speaking, increasing the total DevRel value of the event.

---

## Score thresholds

| Score | Decision |
|-------|----------|
| ≥ 8 | **Strong recommendation** — high-priority for submission. Draft a proposal immediately. |
| 5–7 | **Recommended** — good fit. Include in the recommendation list. Draft a proposal. |
| 3–4 | **Marginal** — worth flagging but not prioritising. Include in the recommendation list with a note. Draft a proposal only if deadline pressure warrants it. |
| ≤ 2 | **Low alignment** — exclude from the draft queue. List under "Low-alignment opportunities" with a brief note on the gap. |

---

## Tie-breaking

When two opportunities share the same score, rank the one with the earlier CFP deadline first. If deadlines are also equal, rank the higher-attendance event first.

---

## Score transparency

In the final output, include the total score and a one-line breakdown of which signals contributed, for each recommended opportunity. This gives the user a quick read on why an event ranked where it did.

Example:
> **Score: 7** — GitHub Copilot (+3), hands-on format/workshop (+3), sponsorship available (+1)
