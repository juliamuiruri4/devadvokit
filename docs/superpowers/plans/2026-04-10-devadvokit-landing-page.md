# DevAdvokit Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a single-page landing site for DevAdvokit with terminal hero, quick start, skills showcase, and footer.

**Architecture:** Static HTML file with embedded CSS in `docs/` directory. No build step, no JavaScript dependencies (optional copy-to-clipboard). Technical developer aesthetic with monospace fonts and terminal styling.

**Tech Stack:** HTML5, CSS3, system monospace fonts (no external dependencies)

---

## File Structure

```
docs/
├── index.html          # Landing page (single file with embedded CSS)
└── .nojekyll          # Prevent Jekyll processing on GitHub Pages
```

---

### Task 1: Create Landing Page Structure

**Files:**
- Create: `docs/index.html`
- Create: `docs/.nojekyll`

- [ ] **Step 1: Create directory structure**

Run: `mkdir -p docs`
Expected: Directory created

- [ ] **Step 2: Create .nojekyll file**

Run: `touch docs/.nojekyll`
Expected: Empty file created to prevent Jekyll processing

- [ ] **Step 3: Create HTML file with semantic structure**

Create file `docs/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DevAdvokit — Agent Skills for DevRel Practitioners</title>
    <style>
        /* CSS will be embedded here */
    </style>
</head>
<body>
    <!-- Terminal Hero -->
    <header class="hero">
        <h1 class="headline">~/devadvokit</h1>
        <p class="tagline">Agent skills for DevRel practitioners. Set up once, generate forever.</p>
        <div class="install-command">
            <code>npx skills add phazonoverload/devadvokit</code>
            <button class="copy-button" aria-label="Copy install command">Copy</button>
        </div>
    </header>

    <!-- Quick Start -->
    <section class="quick-start">
        <h2>Quick Start</h2>
        <ol>
            <li>
                <strong>Install the skills</strong>
                <code>npx skills add phazonoverload/devadvokit</code>
            </li>
            <li>
                <strong>Set up your context</strong>
                <code>/setup-devadvokit</code>
                <span class="note">takes ~10 mins</span>
            </li>
            <li>
                <strong>Use the skills below</strong>
                <span class="note">generate proposals, build outlines, create bios</span>
            </li>
        </ol>
    </section>

    <!-- Skills -->
    <section class="skills">
        <h2>Skills</h2>
        
        <article class="skill">
            <h3><code>generate-cfp</code></h3>
            <p>Generates complete conference proposals through structured Q&A.</p>
            <ul>
                <li>Produces: abstract, extended abstract, 3 title variants, learning outcomes</li>
                <li>Checks content library for overlap with past work</li>
                <li>Calibrated to session format and your speaker context</li>
            </ul>
        </article>

        <article class="skill">
            <h3><code>build-talk-outline</code></h3>
            <p>Turns CFP abstracts into timed, structured outlines.</p>
            <ul>
                <li>Applies Patrick Winston principles throughout</li>
                <li>Includes demo risk blocks with fallback plans</li>
                <li>Consolidated risk summary with contigency plan</li>
            </ul>
        </article>

        <article class="skill">
            <h3><code>generate-bio</code></h3>
            <p>Generates speaker/author bios through short Q&A.</p>
            <ul>
                <li>Controls for: format, length, person (first/third)</li>
                <li>Employer focus scale (1-5): from company-led to company-light</li>
                <li>Multiple output styles: conference profile, LinkedIn, team page, podcast intro</li>
            </ul>
        </article>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <p>Project by <a href="https://lws.io">Kevin Lewis</a> · <a href="https://github.com/phazonoverload/devadvokit">GitHub</a></p>
    </footer>

    <!-- JavaScript for copy button -->
    <script>
        /* Copy-to-clipboard functionality */
    </script>
</body>
</html>
```

- [ ] **Step 4: Commit structure**

```bash
git add docs/index.html docs/.nojekyll
git commit -m "feat: create landing page structure"
```

---

### Task 2: Add CSS Styles

**Files:**
- Modify: `docs/index.html` (embed CSS in `<style>` tag)

- [ ] **Step 1: Add CSS reset and base styles**

Replace the `<style>` tag contents in `docs/index.html` with:

```css
/* Reset */
*, *::before, *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

/* Base */
:root {
    --bg: #0f1419;
    --bg-lighter: #1a1f26;
    --text: #e6edf3;
    --text-muted: #8b949e;
    --accent: #58a6ff;
    --border: #30363d;
    --code-bg: #161b22;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Noto Sans', Helvetica, Arial, sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: var(--text);
    background-color: var(--bg);
    max-width: 800px;
    margin: 0 auto;
    padding: 2rem 1.5rem;
}

code {
    font-family: 'SF Mono', 'Monaco', 'Inconsolata', 'Fira Code', 'Droid Sans Mono', 'Source Code Pro', monospace;
    font-size: 0.9em;
    background-color: var(--code-bg);
    padding: 0.2em 0.4em;
    border-radius: 4px;
}

pre {
    background-color: var(--code-bg);
    padding: 1em;
    border-radius: 6px;
    overflow-x: auto;
}

pre code {
    background: none;
    padding: 0;
}

a {
    color: var(--accent);
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}
```

- [ ] **Step 2: Add hero section styles**

Append to the `<style>` tag:

```css
/* Hero */
.hero {
    text-align: center;
    padding: 3rem 0 4rem;
    border-bottom: 1px solid var(--border);
    margin-bottom: 3rem;
}

.headline {
    font-family: 'SF Mono', 'Monaco', 'Inconsolata', 'Fira Code', 'Droid Sans Mono', 'Source Code Pro', monospace;
    font-size: 2.5rem;
    font-weight: 400;
    margin-bottom: 0.75rem;
    color: var(--text);
}

.tagline {
    font-size: 1.125rem;
    color: var(--text-muted);
    margin-bottom: 2rem;
}

.install-command {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background-color: var(--bg-lighter);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 0.75rem 1rem;
    font-size: 0.875rem;
}

.install-command code {
    background: none;
    padding: 0;
    font-size: 1em;
}

.copy-button {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--text-muted);
    padding: 0.25rem 0.5rem;
    border-radius: 4px;
    font-size: 0.75rem;
    cursor: pointer;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.copy-button:hover {
    background-color: var(--code-bg);
    color: var(--text);
}

.copy-button:active {
    transform: scale(0.95);
}
```

- [ ] **Step 3: Add quick start section styles**

Append to the `<style>` tag:

```css
/* Quick Start */
.quick-start {
    margin-bottom: 3rem;
}

.quick-start h2 {
    font-size: 1.5rem;
    margin-bottom: 1.5rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--border);
}

.quick-start ol {
    list-style: none;
    counter-reset: step;
}

.quick-start li {
    counter-increment: step;
    margin-bottom: 1.25rem;
    padding-left: 2.5rem;
    position: relative;
}

.quick-start li::before {
    content: counter(step);
    position: absolute;
    left: 0;
    top: 0;
    font-family: 'SF Mono', 'Monaco', 'Inconsolata', 'Fira Code', monospace;
    font-weight: 600;
    color: var(--accent);
    font-size: 1.25rem;
}

.quick-start code {
    display: block;
    margin-top: 0.25rem;
}

.quick-start .note {
    display: block;
    margin-top: 0.25rem;
    color: var(--text-muted);
    font-size: 0.875rem;
}
```

- [ ] **Step 4: Add skills section styles**

Append to the `<style>` tag:

```css
/* Skills */
.skills {
    margin-bottom: 3rem;
}

.skills h2 {
    font-size: 1.5rem;
    margin-bottom: 1.5rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--border);
}

.skill {
    margin-bottom: 2rem;
    padding-bottom: 2rem;
    border-bottom: 1px solid var(--border);
}

.skill:last-child {
    border-bottom: none;
    margin-bottom: 0;
    padding-bottom: 0;
}

.skill h3 {
    font-size: 1.125rem;
    margin-bottom: 0.5rem;
}

.skill h3 code {
    font-size: 1rem;
    background: none;
    padding: 0;
    color: var(--accent);
}

.skill p {
    color: var(--text);
    margin-bottom: 0.5rem;
}

.skill ul {
    color: var(--text-muted);
    margin-left: 1.25rem;
    margin-top: 0.5rem;
}

.skill li {
    margin-bottom: 0.25rem;
}
```

- [ ] **Step 5: Add footer styles**

Append to the `<style>` tag:

```css
/* Footer */
.footer {
    text-align: center;
    padding-top: 2rem;
    margin-top: 2rem;
    border-top: 1px solid var(--border);
    color: var(--text-muted);
    font-size: 0.875rem;
}

.footer a {
    color: var(--text-muted);
}

.footer a:hover {
    color: var(--accent);
}
```

- [ ] **Step 6: Add responsive styles**

Append to the `<style>` tag:

```css
/* Responsive */
@media (max-width: 600px) {
    body {
        padding: 1.5rem 1rem;
    }

    .headline {
        font-size: 1.75rem;
    }

    .tagline {
        font-size: 1rem;
    }

    .install-command {
        flex-direction: column;
        align-items: flex-start;
        font-size: 0.8rem;
    }

    .copy-button {
        align-self: flex-end;
    }
}
```

- [ ] **Step 7: Commit styles**

```bash
git add docs/index.html
git commit -m "feat: add terminal-themed CSS styles"
```

---

### Task 3: Add Copy-to-Clipboard JavaScript

**Files:**
- Modify: `docs/index.html` (add JavaScript in `<script>` tag)

- [ ] **Step 1: Add copy functionality**

Replace the `<script>` tag contents in `docs/index.html` with:

```javascript
document.addEventListener('DOMContentLoaded', function() {
    const copyButton = document.querySelector('.copy-button');
    const codeElement = document.querySelector('.install-command code');
    
    if (copyButton && codeElement) {
        copyButton.addEventListener('click', async function() {
            const text = codeElement.textContent;
            
            try {
                await navigator.clipboard.writeText(text);
                copyButton.textContent = 'Copied!';
                copyButton.style.color = '#3fb950';
                
                setTimeout(function() {
                    copyButton.textContent = 'Copy';
                    copyButton.style.color = '';
                }, 2000);
            } catch (err) {
                console.error('Failed to copy:', err);
                copyButton.textContent = 'Error';
                setTimeout(function() {
                    copyButton.textContent = 'Copy';
                }, 2000);
            }
        });
    }
});
```

- [ ] **Step 2: Test copy functionality**

Open `docs/index.html` in a browser and verify:
- Copy button appears next to install command
- Clicking copies the command to clipboard
- Button text changes to "Copied!" for 2 seconds
- Errors are handled gracefully

- [ ] **Step 3: Commit JavaScript**

```bash
git add docs/index.html
git commit -m "feat: add copy-to-clipboard functionality"
```

---

### Task 4: Final Verification

**Files:**
- Verify: `docs/index.html`
- Verify: `docs/.nojekyll`

- [ ] **Step 1: Verify file structure**

Run: `ls -la docs/`
Expected: Both `index.html` and `.nojekyll` present

- [ ] **Step 2: Verify HTML renders correctly**

Open `docs/index.html` in a browser and verify:
- Terminal hero displays with `~/devadvokit` headline
- Tagline and install command visible
- Quick start shows 3 numbered steps
- Skills section shows 3 skills with descriptions
- Footer shows "Project by Kevin Lewis · GitHub"
- Copy button works

- [ ] **Step 3: Verify on mobile viewport**

Resize browser to mobile width (< 600px) and verify:
- Layout adjusts gracefully
- Text remains readable
- Install command and button stack vertically

- [ ] **Step 4: Verify no build dependencies**

Check that the page works without:
- External CSS files
- External JavaScript files
- Build tools or transpilation

- [ ] **Step 5: Final commit if needed**

```bash
# Only if any fixes were needed
git add docs/
git commit -m "fix: landing page final adjustments"
```

---

## Spec Coverage Check

| Spec Requirement | Task |
|-----------------|------|
| Single HTML file in `docs/` | Task 1 |
| Terminal hero with `~/devadvokit` headline | Task 1, Task 2 |
| Tagline: "Set up once, generate forever" | Task 1 |
| Install command prominently displayed | Task 1, Task 2 |
| Copy icon on hover | Task 3 |
| Monospace font stack | Task 2 |
| Dark terminal aesthetic | Task 2 |
| Quick start: 3 steps | Task 1, Task 2 |
| Skills: generate-cfp, build-talk-outline, generate-bio | Task 1, Task 2 |
| Footer: Kevin Lewis link + GitHub | Task 1, Task 2 |
| Responsive design | Task 2 |
| No build step | Task 1 (verified Task 4) |

All spec requirements covered.

## Execution

Plan saved to `docs/superpowers/plans/2026-04-10-devadvokit-landing-page.md`.

**Two execution options:**

**1. Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** — Execute tasks in this session using executing-plans, batch execution with checkpoints

Which approach?