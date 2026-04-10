# CFP Anti-Patterns

Common reasons proposals are rejected — with weak and strong examples of the same talk.

Use this file alongside `cfp-evaluation-criteria.md` to identify problems in the raw Q&A material and improve the output before presenting it.

---

## 1. Vendor-focused framing

The talk is about the speaker's product, not the audience's problem. Even when the content is technically sound, reviewers at vendor-neutral events deprioritise talks that feel like sales.

**Weak:**
> "In this talk, we'll show you how Acme's new observability platform gives you full-stack visibility with zero configuration."

**Strong:**
> "Most teams add observability after an incident, when the data they needed was never collected. This talk covers what to instrument before you need it — and how to make that decision without drowning in cardinality."

The product can be mentioned. The talk should not be about it.

---

## 2. Too broad for the format

The scope implies a book, not a 30-minute talk. Reviewers know when a proposal is trying to cover ground that can't be covered.

**Weak:**
> "We'll explore the full history of API design, cover REST, GraphQL, and gRPC, and discuss how to choose the right approach for your use case."

**Strong:**
> "GraphQL gets pitched as a solution to over-fetching. This talk looks at five real production cases where it made over-fetching worse — and what the teams did instead."

If the raw material is too broad, narrow the scope to the sharpest angle before generating.

---

## 3. Weak title

A title that could describe dozens of different talks is doing no work.

**Weak:**
- "Building Better APIs"
- "The Future of Developer Experience"
- "Why Testing Matters"
- "Lessons Learned From Our Migration"

**Strong:**
- "API Versioning Is a Trap (Here's What We Do Instead)"
- "What 200 DX Surveys Actually Say About Developer Onboarding"
- "The Test That Passed While Production Was on Fire"
- "How We Moved 40TB to Postgres Without Downtime or Drama"

Strong titles are specific, create a small amount of tension or surprise, and make the talk's angle obvious.

---

## 4. Vague learning outcomes

"Understand how to" is the most common weak outcome. It signals the speaker hasn't committed to what attendees will actually be able to do.

**Weak:**
- Understand how observability fits into your architecture
- Learn about the tradeoffs in distributed systems design
- Gain insight into how programme committees evaluate proposals
- Appreciate the importance of documentation

**Strong:**
- Instrument a Go service to emit the three signals (logs, metrics, traces) that catch 80% of production issues
- Run a dependency audit that surfaces your highest-risk third-party packages in under an hour
- Write a CFP abstract that passes the 30-second reviewer scan
- Set up a dead link checker that runs on every PR without adding CI time

Strong outcomes name a specific action and ideally scope the result.

---

## 5. Abstract describes the speaker, not the audience

The abstract is written from the speaker's perspective — what they'll cover, what they'll show — rather than what the attendee will get.

**Weak:**
> "In this talk, I'll walk you through our migration journey. I'll share what we tried, what failed, and what we eventually got right. By the end, you'll have a sense of how we approached the problem."

**Strong:**
> "Database migrations fail in predictable ways: lock contention, out-of-order deploys, rollbacks that make things worse. This talk covers the three failure modes we hit in a 40TB migration — and the specific sequence that got us to zero-downtime deployments. You'll leave with a runbook you can adapt."

The weak version describes what the speaker will do. The strong version describes what the audience will get.

---

## 6. No angle on a well-worn topic

The talk covers a common topic with no distinctive perspective. Reviewers have seen 15 talks on this topic and need a reason to pick this one.

**Weak:**
> "Kubernetes is complex. In this talk, we'll cover the key concepts you need to know to get started, including pods, deployments, and services."

**Strong:**
> "Most Kubernetes onboarding focuses on the objects — pods, deployments, services. This talk focuses on the mental model gap: the specific misconceptions about how Kubernetes scheduling actually works that cause 80% of beginner outages. We'll look at five real incidents and the mental model fix for each."

If the raw material doesn't have a clear angle, ask the speaker what they believe that most people in the room probably don't.

---

## 7. Overpromising for the format

The abstract claims depth that the format can't support.

**Weak (for a 25-minute slot):**
> "We'll do a comprehensive deep dive into every aspect of the OAuth 2.0 spec, including all grant types, token management, refresh token rotation, PKCE, and how to handle revocation across distributed systems."

**Strong (for a 25-minute slot):**
> "PKCE is required for public clients and widely misunderstood. This talk covers exactly what it does, where it's commonly implemented wrong, and how to audit your own implementation in about 20 minutes."

If a proposed talk is oversized for its format, flag this and either narrow the scope or suggest a longer format.

---

## 8. Credibility claim with no substance

The speaker bio or proposal asserts expertise without giving the reviewer anything to evaluate.

**Weak:**
> "As someone who is passionate about developer experience, I've spent years thinking about what makes documentation great."

**Strong:**
> "I've audited the docs for 30 open source projects over the past two years, and the same three problems show up in almost every one of them."

Specificity is credibility. Numbers, timelines, and access are credibility. Passion is not.
