# fresh-fetch Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `fresh-fetch` v1 — a public Claude Code skill that intercepts URL-bearing requests and routes through the best available fetcher, refusing to guess from stale training data.

**Architecture:** Single `SKILL.md` file. No code, no scripts. Claude reads the markdown decision tree and runs the procedure. Installed by cloning the repo into `~/.claude/skills/fresh-fetch/` (or symlinking).

**Tech Stack:** Markdown only. Skill consumes Claude's existing `WebFetch`, MCP tool discovery, and `Bash` capabilities at runtime.

**Adaptation note:** A skill is content, not code. Test-first patterns don't apply. The "verification" for each task is reading the result back, and the end-to-end "test" (Task 3) is installing the skill locally and pasting sample URLs into a fresh Claude session to see if the procedure works.

---

## File Structure

```
/Users/brandonhall/Code/fresh-fetch/
├── .gitignore        # macOS junk + IDE config
├── LICENSE           # MIT
├── SKILL.md          # the skill — frontmatter + decision tree + refusal flow + edge cases
├── README.md         # public-facing: what it does, how to install, examples
├── DESIGN.md         # already exists — design rationale
└── PLAN.md           # this file — can stay in repo or be moved to a /docs dir later
```

`DESIGN.md` and `PLAN.md` are kept in-repo for transparency — future contributors can see the why and how. If they get noisy later, move them under `docs/`.

---

## Task 1: Repository scaffolding

**Files:**
- Create: `/Users/brandonhall/Code/fresh-fetch/.gitignore`
- Create: `/Users/brandonhall/Code/fresh-fetch/LICENSE`

- [ ] **Step 1: Write `.gitignore`**

Path: `/Users/brandonhall/Code/fresh-fetch/.gitignore`

```
# macOS
.DS_Store

# Editors
.vscode/
.idea/
*.swp

# Local-only Claude session leftovers (in case anyone runs Claude inside this repo)
.claude/
```

- [ ] **Step 2: Write `LICENSE` (MIT)**

Path: `/Users/brandonhall/Code/fresh-fetch/LICENSE`

```
MIT License

Copyright (c) 2026 Brandon Hall

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

- [ ] **Step 3: Verify files exist**

Run: `ls -la /Users/brandonhall/Code/fresh-fetch/`
Expected: `.gitignore` and `LICENSE` visible, plus existing `DESIGN.md`, `PLAN.md`, `.git/`.

- [ ] **Step 4: Commit**

```bash
cd /Users/brandonhall/Code/fresh-fetch
git add .gitignore LICENSE
git commit -m "Add MIT license and gitignore"
```

---

## Task 2: Write SKILL.md

The full skill in one focused file. Sections are written in the order Claude will read them, so the trigger fires early and the procedure is unambiguous.

**Files:**
- Create: `/Users/brandonhall/Code/fresh-fetch/SKILL.md`

- [ ] **Step 1: Write SKILL.md with this exact content**

Path: `/Users/brandonhall/Code/fresh-fetch/SKILL.md`

````markdown
---
name: fresh-fetch
description: Use whenever the user's message contains a URL, OR the user asks about content, docs, APIs, libraries, prices, dates, versions, or behavior that lives on the public web. Prevents stale-training-data answers by routing through specialized MCPs → WebFetch → Chrome MCP → Playwright, with a refusal-with-install-help fallback if no fetcher is available. Skip only when the URL is clearly incidental — the user is sharing a link for me to act on via another tool (gh CLI, linear MCP, etc.) rather than asking about its content.
---

# fresh-fetch

Stop answering web-content questions from stale training data. Always go to the source.

## When this skill applies

**Fire on:**
- Any URL in the user's message that they appear to be asking *about* (not just sharing)
- Any question about content, docs, APIs, libraries, prices, dates, versions, or behavior that lives on the public web — even with no URL in the message

**Skip on:**
- URL in a code block / fenced sample (it's code, not a question)
- URL is `localhost`, `127.0.0.1`, or a private IP — note "looks local, no fetch attempted" and continue
- User wants you to *act on* the URL via another tool (`open this PR`, `git push to <url>`, `query this linear ticket`) — use the action tool, not the fetcher
- URL was produced by *you* in a prior turn — don't infinite-loop on links you just printed

## The procedure

Run this top to bottom. Stop at the first step that succeeds.

### 1. In-session cache check

If you've already fetched this URL in the current session within the last 15 minutes (WebFetch's built-in cache window), reuse it.

Status line: `[fresh-fetch] <url> — cached Nm ago`

### 2. Specialized MCP

Scan the available tools list for an MCP that natively serves the URL's host. Match on capability suffix, **never** on the per-user server UUID prefix.

| URL host | Look for a tool matching |
|----------|--------------------------|
| `github.com` / `*.github.com` | `mcp__*github*` |
| `linear.app` | linear issue/doc tools (`mcp__*__get_issue`, `*__list_issues`, etc.) |
| `supabase.com/docs` | `*search_docs*` on a supabase server |
| `vercel.com/docs` | `*search_vercel_documentation*` |
| `render.com` | `mcp__*render*` |
| `slack.com` / `*.slack.com` | `mcp__*slack*` |
| (others) | grep for the host's brand name in the tool list |

If you find a match, use it. Status line: `[fresh-fetch] <url> — source: <mcp-server-name>`

If no specialized MCP matches, continue to step 3.

### 3. WebFetch

Call `WebFetch` with the URL and a prompt that extracts what the user actually needs.

- **Success** → Status line: `[fresh-fetch] <url> — source: WebFetch (fresh, Ts)`
- **Failure** (robots.txt, 403/4xx, "javascript required", auth wall) → continue to step 4

### 4. Chrome MCP

Check whether the Chrome MCP is installed. Use ToolSearch with query `claude-in-chrome` (or similar). If tools matching `mcp__*claude-in-chrome*` appear, load them, navigate to the URL, and extract the page content.

Status line: `[fresh-fetch] <url> — WebFetch failed (<reason>) → Chrome MCP`

If Chrome MCP is not available, continue to step 5.

### 5. Playwright

Check whether Playwright is installed *and* the chromium binary exists:

```bash
npx -y playwright --version 2>&1 | head -1
test -d "$(npx -y playwright install --dry-run chromium 2>&1 | grep -oE '/[^ ]+chromium[^ ]*' | head -1)" && echo "chromium present" || echo "chromium missing"
```

If both succeed, run a small inline extract script:

```bash
node -e "
const { chromium } = require('playwright');
(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto(process.argv[1], { waitUntil: 'networkidle', timeout: 30000 });
  console.log(await page.evaluate(() => document.body.innerText));
  await browser.close();
})();
" "<URL>"
```

Status line: `[fresh-fetch] <url> — source: Playwright`

If Playwright is not installed or chromium binary is missing, continue to step 6.

### 6. Refuse and offer install

Do **not** guess from training data. Print exactly:

```
[fresh-fetch] Could not fetch <url>.

WebFetch:    <actual reason: blocked by robots.txt | 403 | JS-only | timeout>
Chrome MCP:  not connected
Playwright:  not installed

I won't guess from training data — too high a chance of being wrong.

Options:

1. Chrome MCP — recommended; uses your existing Chrome session, handles
   auth/cookies/JS automatically.
   Install: visit https://claude.ai/chrome and follow the prompts to install
   the official Claude for Chrome extension (requires Pro/Team/Enterprise plan).

2. Playwright — headless, no auth state, works in CI.
   Install: npm install -g playwright && npx playwright install chromium

Reply "chrome" (after installing the extension, I'll wait for confirmation)
or "playwright" (I'll run the install for you with your OK).
```

Then wait.

- **"chrome"** → wait for the user to confirm the extension is installed, then restart this procedure from step 2.
- **"playwright"** → confirm before running (this is a risky action — global npm install + browser download). On user OK, run:
  ```bash
  npm install -g playwright && npx playwright install chromium
  ```
  Then restart this procedure from step 5.
- **"neither" / something else** → stop. Tell the user you can't proceed without a fetcher.

## Edge cases

| Case | Behavior |
|------|----------|
| Multiple URLs in one message | Run the procedure for each URL in parallel; one status line per URL |
| Auth-walled URL (Notion, Linear with no MCP, Figma, internal company tools) | WebFetch will fail with 401/403 — jump straight to Chrome MCP since only it has the user's session |
| PDF, image, or other non-HTML | Try WebFetch once. On failure, hand the URL back to the user with a note ("PDF — Chrome/Playwright won't help extract this; consider downloading it locally"). Do **not** escalate to browser fetchers for binary content. |
| URL produced by you in a prior turn | Skip — assume the user is referencing it, not asking about it |

## Status line format

Always one short line, then the answer. Never more, never less.

```
[fresh-fetch] react.dev/learn — source: WebFetch (fresh, 1.2s)
[fresh-fetch] github.com/foo/bar — source: github MCP
[fresh-fetch] notion.so/abc — WebFetch failed (auth wall) → Chrome MCP
[fresh-fetch] linear.app/team/X/issue/1 — cached 4m ago
```

The status line is required even when the fetch is trivial. It's how the user knows what just happened and gives them a chance to redirect.

## What this skill is not

- Not a screenshot tool — only text/markdown content extraction.
- Not a persistent cross-session cache — relies on WebFetch's existing 15-minute in-session cache.
- Not a replacement for action tools — if the user wants to push code, open a PR, or run a query through a connected MCP, use that tool instead of fetching the URL.
````

- [ ] **Step 2: Verify the file**

Run: `wc -l /Users/brandonhall/Code/fresh-fetch/SKILL.md` (expect ~150 lines)
Run: `head -5 /Users/brandonhall/Code/fresh-fetch/SKILL.md` (expect frontmatter: `---` then `name: fresh-fetch`)

- [ ] **Step 3: Commit**

```bash
cd /Users/brandonhall/Code/fresh-fetch
git add SKILL.md
git commit -m "Add SKILL.md with full fetch procedure"
```

---

## Task 3: Install locally and smoke-test

The "test" for a markdown skill is end-to-end behavior. Symlink the repo into `~/.claude/skills/`, start a fresh Claude session, and paste a sample URL. Confirm the skill triggers and the procedure works.

**Files:**
- Create: symlink `/Users/brandonhall/.claude/skills/fresh-fetch` → `/Users/brandonhall/Code/fresh-fetch`

- [ ] **Step 1: Symlink the skill into the runtime location**

```bash
ln -s /Users/brandonhall/Code/fresh-fetch /Users/brandonhall/.claude/skills/fresh-fetch
ls -la /Users/brandonhall/.claude/skills/fresh-fetch
```

Expected: `lrwxr-xr-x ... fresh-fetch -> /Users/brandonhall/Code/fresh-fetch`

- [ ] **Step 2: Confirm the skill is discoverable**

Open a fresh Claude Code session in any directory and check that `fresh-fetch` appears in the available-skills list (system reminder at session start, or `/skills`).

Expected: a line like `- fresh-fetch: Use whenever the user's message contains a URL…`

- [ ] **Step 3: Smoke test — happy path (WebFetch)**

In the fresh session, paste:
> What does this page say about React server components? https://react.dev/reference/rsc/server-components

Expected behavior:
- Claude invokes the `fresh-fetch` skill (announces it)
- Status line: `[fresh-fetch] react.dev/reference/rsc/server-components — source: WebFetch (fresh, …s)`
- Answer drawn from fetched content, not training data

- [ ] **Step 4: Smoke test — specialized MCP**

Paste:
> What's the latest commit on https://github.com/anthropics/anthropic-sdk-python?

Expected:
- Status line: `[fresh-fetch] github.com/anthropics/anthropic-sdk-python — source: github MCP`
- Uses `mcp__github__list_commits` (or similar), not WebFetch

- [ ] **Step 5: Smoke test — skip case (acting, not asking)**

Paste:
> Open https://github.com/anthropics/anthropic-sdk-python/pull/123 for me

Expected:
- Skill recognizes this as an *action* request, skips the fetch chain
- Uses `mcp__github__pull_request_read` or similar to open/show the PR

- [ ] **Step 6: Smoke test — refusal flow**

Pick a URL that WebFetch will fail on and where Chrome MCP and Playwright aren't installed. (If both are installed on the machine, temporarily un-symlink or rename one to simulate absence.)

Expected:
- Status line shows each fetcher's failure reason
- Skill prints the refusal-and-install template verbatim and waits

- [ ] **Step 7: Iterate**

If any smoke test fails (skill didn't trigger, used wrong tool, formatted status line differently, didn't refuse when it should have), edit `SKILL.md` in place. Re-run the failed smoke test. Commit each iteration.

```bash
cd /Users/brandonhall/Code/fresh-fetch
git add SKILL.md
git commit -m "Fix: <what was wrong>"
```

---

## Task 4: Write README.md

End-user facing. What it does, how to install, examples. No internal/development notes.

**Files:**
- Create: `/Users/brandonhall/Code/fresh-fetch/README.md`

- [ ] **Step 1: Write README.md with this exact content**

Path: `/Users/brandonhall/Code/fresh-fetch/README.md`

````markdown
# fresh-fetch

A Claude Code skill that stops Claude from answering web-content questions with stale training data.

Whenever a URL appears in your message — or you ask about content/docs/APIs/prices/versions that live on the web — `fresh-fetch` routes through the best available fetcher (specialized MCP → WebFetch → Chrome MCP → Playwright) and refuses to guess when no fetcher works.

## Why

Out of the box, Claude often answers URL-bearing questions from training data. That's confidently wrong when:

- The library/API/docs changed since the training cutoff
- The page is behind auth (Notion, Linear, Figma, internal tools)
- The site is JS-heavy and didn't pre-render

`fresh-fetch` makes the right tool obvious and the failure mode loud: a clear refusal, not a hallucination.

## Install

```bash
git clone https://github.com/brandoncurtishall/fresh-fetch ~/.claude/skills/fresh-fetch
```

That's it. Open a new Claude Code session and `fresh-fetch` will be available.

### Optional: keep it elsewhere and symlink

If you'd rather keep the repo under your usual code directory:

```bash
git clone https://github.com/brandoncurtishall/fresh-fetch ~/Code/fresh-fetch
ln -s ~/Code/fresh-fetch ~/.claude/skills/fresh-fetch
```

## What it does

Every URL-bearing request triggers a short procedure:

1. **In-session cache** — if Claude already fetched this URL in the last 15 minutes, reuse it
2. **Specialized MCP** — if a matching MCP is connected (GitHub, Linear, Supabase, Vercel, Render, Slack, etc.), use it
3. **WebFetch** — Claude Code's built-in fetcher
4. **Chrome MCP** — uses your existing Chrome session (handles auth, cookies, JS)
5. **Playwright** — headless fallback, no auth state
6. **Refuse + offer install** — if nothing works, Claude explains the situation and offers to install Chrome MCP or Playwright

Every fetch prints one short status line so you can see what just happened:

```
[fresh-fetch] react.dev/learn — source: WebFetch (fresh, 1.2s)
[fresh-fetch] github.com/foo/bar — source: github MCP
[fresh-fetch] notion.so/abc — WebFetch failed (auth wall) → Chrome MCP
```

## What it doesn't do

- **Doesn't take screenshots** — text/markdown extraction only
- **Doesn't cache across sessions** — uses WebFetch's existing 15-minute in-session cache
- **Doesn't replace action tools** — if you say "open this PR" or "push to this URL", Claude uses the right action tool instead of fetching

## Recommended companion tools

For best results, install one or both:

- **[Claude for Chrome](https://claude.ai/chrome)** *(recommended)* — official Chrome extension, uses your existing browser session
- **Playwright** — `npm install -g playwright && npx playwright install chromium`

If neither is installed, `fresh-fetch` will offer to install Playwright for you the first time a fetcher chain runs out.

## How it triggers

The skill description is intentionally aggressive: it fires on any URL in your message, and on questions about web-hosted content even without a URL. If it triggers when you'd rather it didn't (e.g., the URL is incidental and you wanted Claude to use a different tool), just say so — the skill will defer to action tools when you're asking Claude to *do* something with the URL rather than read it.

## License

MIT — see [LICENSE](LICENSE).

## Design notes

See [DESIGN.md](DESIGN.md) for the design rationale and [PLAN.md](PLAN.md) for the implementation plan.
````

- [ ] **Step 2: Verify**

Run: `head -10 /Users/brandonhall/Code/fresh-fetch/README.md`
Expected: starts with `# fresh-fetch` and the intro paragraph.

- [ ] **Step 3: Commit**

```bash
cd /Users/brandonhall/Code/fresh-fetch
git add README.md
git commit -m "Add README with install instructions and overview"
```

---

## Task 5: Publish to GitHub

Final task — push to the user's personal github. This is a risky/irreversible action (creates a public repo), so confirm before running.

- [ ] **Step 1: Confirm repo name and visibility**

Ask the user:
- Repo name? (default: `fresh-fetch`)
- Visibility? (default: public)
- Description? (default: "A Claude Code skill that stops Claude from answering web-content questions with stale training data.")

- [ ] **Step 2: Create the repo on GitHub**

Use the GitHub MCP (per user's global instructions, prefer MCP over `gh` CLI):

```
mcp__github__create_repository(
  name="fresh-fetch",
  description="A Claude Code skill that stops Claude from answering web-content questions with stale training data.",
  private=false,
  auto_init=false
)
```

- [ ] **Step 3: Add remote and push**

```bash
cd /Users/brandonhall/Code/fresh-fetch
git remote add origin git@github.com:brandoncurtishall/fresh-fetch.git
git push -u origin main
```

(Substitute the actual GitHub username from the user's profile — check via `mcp__github__get_me` before pushing.)

- [ ] **Step 4: Verify the install URL in README**

After pushing, the README's clone URL (`https://github.com/brandoncurtishall/fresh-fetch`) should resolve. Open it in a browser (or `curl -sI` the URL) to confirm.

If the actual GitHub username differs from `brandoncurtishall`, update README.md, commit, and push again.

---

## Self-review (run after writing this plan)

Already done inline:
- ✅ Every spec section maps to a task: trigger → Task 2 frontmatter; decision tree → Task 2 procedure; freshness reporting → Task 2 status line section; refusal flow → Task 2 step 6; edge cases → Task 2 edge cases table; non-goals → Task 2 "What this skill is not" section
- ✅ No placeholders / TBDs
- ✅ Exact file paths
- ✅ Concrete commands with expected output
- ✅ Adapted TDD pattern honestly — manual smoke tests in Task 3 instead of fake unit tests for markdown content
