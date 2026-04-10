# DevAdvokit

AI agent skills for Developer Relations practitioners. Set up your context once, then generate conference proposals and speaker bios on demand.

---

## Skills

### `/setup-devadvokit`

One-time setup. Runs an interactive Q&A and writes your professional context — current role, background, audience, content voice, and a library of past work — to `~/.devadvokit.md`. All other DevAdvokit skills read this file automatically.

### `/generate-cfp`

Generates a complete conference proposal through a structured brainstorming Q&A. Produces:
- Abstract (100–150 words)
- Extended abstract (200–300 words)
- 3 title variants
- 3–5 learning outcomes
- A content library check for overlap with past work

Output is calibrated to the session format and grounded in your speaker context from `~/.devadvokit.md`.

### `/build-talk-outline`

Turns a CFP abstract or talk description into a fully structured outline with section timings. Produces:
- Timed outline using the right structural pattern for the talk type
- Patrick Winston principles applied throughout: empowerment promise opening, contributions close, the Winston Star (slogan, surprise, salient idea, symbol), vision/proof structure for persuasive talks, slide density check
- Per-demo risk blocks with dependencies, failure modes, fallback plans, and prep checklists
- Consolidated risk summary with critical path, time risk, and a concrete contingency plan

### `/generate-bio`

Generates a speaker or author bio through a short Q&A. Controls for:
- **Format** — conference profile, LinkedIn, team page, podcast intro, personal site, and more
- **Length** — one-liner through long-form, or a specific word/character count
- **Person** — first or third
- **Employer focus** — a 1–5 scale from employer-led to employer-light

At scale 1, the bio opens with your company and frames everything through your current role. At scale 5, your current employer is mentioned but not foregrounded — the bio leads with career-wide expertise and holds up regardless of where you work.

---

## Installation

```bash
npx skills add phazonoverload/devadvokit
```

Install a specific skill only:

```bash
npx skills add phazonoverload/devadvokit --skill generate-cfp
```

Update after repo changes:

```bash
npx skills update
```

---

## Quick start

1. Run `/setup-devadvokit` once. This creates `~/.devadvokit.md` with your DevRel context.
2. Run `/generate-cfp` whenever you need a conference proposal.
3. Run `/build-talk-outline` to turn a CFP into a structured, timed outline.
4. Run `/generate-bio` whenever you need a speaker or author bio.

All skills read your context automatically — no re-entering your details each time.

---

## About `~/.devadvokit.md`

A plain Markdown file in your home directory. Contains your professional identity, location, specialist areas, primary audience, content voice, hobbies and interests, and a table of past talks and writing. Written and maintained by `/setup-devadvokit`.

The file is never overwritten without confirmation. On repeat runs, the setup skill offers to update individual sections or append new content to the library.

`.devadvokit.md` is in `.gitignore` — it won't be committed if you clone this repo into your home directory.
