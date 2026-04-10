# DevAdvokit Landing Page Design

**Date**: 2026-04-10  
**Status**: Approved

## Overview

A single-page landing site for DevAdvokit in a `docs/` directory. Technical, developer-focused aesthetic with terminal styling. Lead with value proposition and install command, then showcase skills and quick start workflow.

## Target Audience

Developer Relations practitioners using AI agents with skills support (Claude Code, Gemini CLI, Cursor, etc.). They want to quickly understand what DevAdvokit does and how to use it.

## Design Direction

**Style**: Technical & Developer-focused  
- Monospace fonts, code-like elements, terminal aesthetic
- Similar feel to GitHub docs or HashiCorp documentation
- Clean, minimal, functional

**Overall Approach**: Terminal Hero — lead with CLI-feeling headline, immediate install command, then structured content below.

---

## Page Structure

```
┌─────────────────────────────────────┐
│ Terminal Hero Block                  │
│ - ~/devadvokit headline              │
│ - Tagline                            │
│ - CLI install command (styled)        │
│ - Terminal aesthetic borders         │
├─────────────────────────────────────┤
│ Quick Start                          │
│ - 3 numbered steps                   │
│ - Inline code snippets               │
├─────────────────────────────────────┤
│ Skills                               │
│ - generate-cfp                       │
│ - build-talk-outline                 │
│ - generate-bio                       │
│ (setup-devadvokit not shown)         │
├─────────────────────────────────────┤
│ Footer                               │
│ - Project by Kevin Lewis (lws.io)    │
│ - GitHub repo link                   │
└─────────────────────────────────────┘
```

---

## Section Details

### 1. Terminal Hero

**Headline**: `~/devadvokit` — monospace, home directory feel

**Tagline**: "Agent skills for DevRel practitioners. Set up once, generate forever."

**Install Command**:
```
npx skills add phazonoverload/devadvokit
```
- Dark terminal background with lighter text
- Subtle border radius
- Copy icon on hover
- Monospace font

**Visual Treatment**:
- Monospace font stack (system monospace or JetBrains Mono)
- Slightly lighter background than pure black
- Subtle grid or dot pattern beneath
- Thin borders like a terminal window

### 2. Quick Start

**3 numbered steps**:

1. Install the skills
   ```
   npx skills add phazonoverload/devadvokit
   ```

2. Set up your context (takes ~10 mins)
   ```
   /setup-devadvokit
   ```

3. Use the skills below — generate proposals, build outlines, create bios

**Visual Treatment**:
- Numbers in monospace or accent color
- Commands in inline code blocks with distinct background
- Brief explanation text after each step
- Clean vertical stack, no cards or boxes

### 3. Skills

**3 skills detailed** (setup-devadvokit skipped since it's in quick start):

**generate-cfp**
- Generates complete conference proposals through structured Q&A
- Produces: abstract, extended abstract, 3 title variants, learning outcomes
- Checks content library for overlap with past work

**build-talk-outline**
- Turns CFP abstracts into timed, structured outlines
- Applies Patrick Winston principles throughout
- Includes demo risk blocks with fallback plans

**generate-bio**
- Generates speaker/author bios through short Q&A
- Controls for: format, length, person, employer focus scale (1-5)
- Multiple output styles: conference profile, LinkedIn, team page, etc.

**Visual Treatment**:
- Clean list, each skill gets heading + 3 bullets
- Skill names in monospace or code-style
- Consistent spacing between skills
- Subtle section borders if needed

### 4. Footer

**Content**:
- "Project by Kevin Lewis" — links to https://lws.io
- GitHub repo link
- Minimal spacing above, subtle border

**Visual Treatment**:
- Smaller text than body
- Low contrast / muted color
- Clean, doesn't compete with content
- Horizontal layout: "Project by Kevin Lewis · GitHub"

---

## Technical Implementation

**File**: `docs/index.html`

**No build step** — single HTML file with embedded CSS. No JavaScript dependencies except optional copy-to-clipboard for install command.

**Font**: System monospace stack or web font (JetBrains Mono) if needed for consistency.

**Responsive**: Mobile-first, readable on all screen sizes. Terminal hero and code blocks should wrap gracefully.

**Color Palette**: 
- Dark background for terminal elements
- Muted grays for text
- One accent color for highlights (optional)
- High contrast for code blocks

---

## Success Criteria

- Visitor immediately understands what DevAdvokit does from the headline
- Install command is prominently visible and easy to copy
- Quick start flow is clear and actionable
- Skills section gives enough detail to understandeach skill's value
- Page loads fast (single HTML file, no external dependencies)
- Terminal aesthetic feels authentic to developer audience