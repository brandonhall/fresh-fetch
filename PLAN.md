# fresh-fetch Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `fresh-fetch` v1 — a public Claude Code plugin that intercepts URL-bearing requests and routes through the best available fetcher, refusing to guess from stale training data.

**Architecture:** Packaged as a [Claude Code plugin](https://code.claude.com/docs/en/plugins). The repo is also its own [single-plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces), so users install it directly from GitHub with two slash commands — no manual file copying. No executable code; the skill is a single SKILL.md with a decision tree Claude follows at runtime.

**Tech Stack:** Markdown + JSON manifests. Skill consumes Claude's existing `WebFetch`, MCP tool discovery, and `Bash` capabilities at runtime.

**Adaptation note:** A skill is content, not code. Test-first patterns don't apply. The "verification" for each task is reading the result back, and the end-to-end "test" (Task 4) is installing the plugin locally with `--plugin-dir` and pasting sample URLs into a fresh Claude session to see if the procedure works.

---

## File Structure

```
/Users/brandonhall/Code/fresh-fetch/        # repo root = marketplace root
├── .claude-plugin/
│   └── marketplace.json                    # marketplace catalog (lists the one plugin)
├── plugins/
│   └── fresh-fetch/                        # the plugin itself
│       ├── .claude-plugin/
│       │   └── plugin.json                 # plugin manifest
│       └── skills/
│           └── fetch/
│               └── SKILL.md                # the skill — decision tree + refusal + edge cases
├── .gitignore
├── LICENSE                                 # MIT
├── README.md                               # public-facing: what it does, how to install
├── DESIGN.md                               # already exists — design rationale
└── PLAN.md                                 # this file
```

`DESIGN.md` and `PLAN.md` stay in-repo for transparency. Contributors see why and how. Move to `docs/` later if it gets noisy.

---

## Task 1: Restructure scaffolding for plugin layout

Build out the plugin/marketplace directory tree and add the bare files Git needs.

**Files:**
- Create: `/Users/brandonhall/Code/fresh-fetch/.gitignore`
- Create: `/Users/brandonhall/Code/fresh-fetch/LICENSE`
- Create: `/Users/brandonhall/Code/fresh-fetch/.claude-plugin/marketplace.json`
- Create: `/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/.claude-plugin/plugin.json`

- [ ] **Step 1: Make directories**

```bash
mkdir -p /Users/brandonhall/Code/fresh-fetch/.claude-plugin
mkdir -p /Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/.claude-plugin
mkdir -p /Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/skills/fetch
```

- [ ] **Step 2: Write `.gitignore`**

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

- [ ] **Step 3: Write `LICENSE` (MIT)**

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

- [ ] **Step 4: Write the marketplace catalog**

Path: `/Users/brandonhall/Code/fresh-fetch/.claude-plugin/marketplace.json`

```json
{
  "name": "fresh-fetch",
  "owner": {
    "name": "Brandon Hall",
    "email": "brandoncurtishall@gmail.com"
  },
  "description": "Single-plugin marketplace for fresh-fetch.",
  "plugins": [
    {
      "name": "fresh-fetch",
      "source": "./plugins/fresh-fetch",
      "description": "Stops Claude from answering web-content questions with stale training data. Routes through specialized MCPs → WebFetch → Chrome MCP → Playwright, with refuse-and-install fallback.",
      "homepage": "https://github.com/brandonhall/fresh-fetch",
      "repository": "https://github.com/brandonhall/fresh-fetch",
      "license": "MIT",
      "keywords": ["web", "fetch", "freshness", "url", "skill", "anti-hallucination"],
      "category": "developer-tools"
    }
  ]
}
```

- [ ] **Step 5: Write the plugin manifest**

Path: `/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/.claude-plugin/plugin.json`

```json
{
  "name": "fresh-fetch",
  "description": "Stops Claude from answering web-content questions with stale training data. Routes through specialized MCPs → WebFetch → Chrome MCP → Playwright, with refuse-and-install fallback.",
  "version": "0.1.0",
  "author": {
    "name": "Brandon Hall",
    "email": "brandoncurtishall@gmail.com"
  },
  "homepage": "https://github.com/brandonhall/fresh-fetch",
  "repository": "https://github.com/brandonhall/fresh-fetch",
  "license": "MIT",
  "keywords": ["web", "fetch", "freshness", "url", "skill", "anti-hallucination"]
}
```

- [ ] **Step 6: Verify the tree**

Run:
```bash
find /Users/brandonhall/Code/fresh-fetch -not -path '*/\.git*' -not -name PLAN.md -not -name DESIGN.md | sort
```

Expected output (order may vary slightly):
```
/Users/brandonhall/Code/fresh-fetch
/Users/brandonhall/Code/fresh-fetch/.claude-plugin
/Users/brandonhall/Code/fresh-fetch/.claude-plugin/marketplace.json
/Users/brandonhall/Code/fresh-fetch/.gitignore
/Users/brandonhall/Code/fresh-fetch/LICENSE
/Users/brandonhall/Code/fresh-fetch/plugins
/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch
/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/.claude-plugin
/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/.claude-plugin/plugin.json
/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/skills
/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/skills/fetch
```

- [ ] **Step 7: Commit**

```bash
cd /Users/brandonhall/Code/fresh-fetch
git add .gitignore LICENSE .claude-plugin plugins
git commit -m "Add plugin and marketplace scaffolding"
```

---

## Task 2: Write SKILL.md

The full skill in one focused file at the plugin's expected location.

**Files:**
- Create: `/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/skills/fetch/SKILL.md`

- [ ] **Step 1: Write SKILL.md with this exact content**

Path: `/Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/skills/fetch/SKILL.md`

````markdown
---
description: Use whenever the user's message contains a URL, OR the user asks about content, docs, APIs, libraries, prices, dates, versions, or behavior that lives on the public web. Prevents stale-training-data answers by routing through specialized MCPs → WebFetch → Chrome MCP → Playwright, with a refusal-with-install-help fallback if no fetcher is available. Skip only when the URL is clearly incidental — the user is sharing a link to act on via another tool (gh CLI, linear MCP, etc.) rather than asking about its content.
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

Run: `wc -l /Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/skills/fetch/SKILL.md`
Expected: ~150 lines.

Run: `head -3 /Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch/skills/fetch/SKILL.md`
Expected: `---` then a `description:` line then `---`.

- [ ] **Step 3: Commit**

```bash
cd /Users/brandonhall/Code/fresh-fetch
git add plugins/fresh-fetch/skills/fetch/SKILL.md
git commit -m "Add SKILL.md with full fetch procedure"
```

---

## Task 3: Local plugin validation

Validate the plugin and marketplace structure with Claude Code's built-in tooling.

- [ ] **Step 1: Validate the plugin manifest with the CLI**

```bash
cd /Users/brandonhall/Code/fresh-fetch
claude plugin validate ./plugins/fresh-fetch 2>&1 | tail -20
```

Expected: validation passes. If it complains about missing required fields, fix the plugin.json and re-run.

If `claude plugin validate` isn't available on this Claude Code version, skip — proceed to step 2.

- [ ] **Step 2: Validate the marketplace catalog**

```bash
cd /Users/brandonhall/Code/fresh-fetch
claude plugin marketplace validate . 2>&1 | tail -20
```

(Or whatever the equivalent subcommand turns out to be — `claude plugin --help` will list valid subcommands.)

If unavailable, skip — local-dir loading in step 3 will surface most structural issues.

---

## Task 4: Install locally with --plugin-dir and smoke-test

End-to-end test. Load the plugin via `--plugin-dir` (no marketplace needed), then paste sample URLs into a fresh Claude session.

- [ ] **Step 1: Start Claude Code with the local plugin loaded**

```bash
cd ~  # somewhere unrelated, not the plugin repo itself
claude --plugin-dir /Users/brandonhall/Code/fresh-fetch/plugins/fresh-fetch
```

Expected: Claude starts. `/help` should show `/fresh-fetch:fetch` listed under the `fresh-fetch` plugin namespace.

- [ ] **Step 2: Confirm the skill is discoverable**

In the running session, type `/` and look for `fresh-fetch:fetch` in the list. Also check that the description appears in the available-skills system reminder when the session starts.

- [ ] **Step 3: Smoke test — happy path (WebFetch)**

In the running session, paste:
> What does this page say about React server components? https://react.dev/reference/rsc/server-components

Expected behavior:
- Claude announces the `fresh-fetch:fetch` skill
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

Pick a URL that WebFetch will fail on and where Chrome MCP and Playwright aren't installed. (If both are installed on the machine, temporarily un-symlink/rename Playwright to simulate absence.)

Expected:
- Status line shows each fetcher's failure reason
- Skill prints the refusal-and-install template verbatim and waits

- [ ] **Step 7: Iterate**

If any smoke test fails, edit `plugins/fresh-fetch/skills/fetch/SKILL.md` in place. Run `/reload-plugins` in the running Claude session (or restart) to pick up changes. Re-run the failed smoke test. Commit each iteration.

```bash
cd /Users/brandonhall/Code/fresh-fetch
git add plugins/fresh-fetch/skills/fetch/SKILL.md
git commit -m "Fix: <what was wrong>"
```

---

## Task 5: Write README.md

End-user facing. What it does, how to install, examples. Lead with the one-command install path; mention the manual-clone fallback for users who don't want the plugin system.

**Files:**
- Create: `/Users/brandonhall/Code/fresh-fetch/README.md`

- [ ] **Step 1: Write README.md with this exact content**

Path: `/Users/brandonhall/Code/fresh-fetch/README.md`

````markdown
# fresh-fetch

A Claude Code plugin that stops Claude from answering web-content questions with stale training data.

Whenever a URL appears in your message — or you ask about content/docs/APIs/prices/versions that live on the web — `fresh-fetch` routes through the best available fetcher (specialized MCP → WebFetch → Chrome MCP → Playwright) and refuses to guess when no fetcher works.

## Why

Out of the box, Claude often answers URL-bearing questions from training data. That's confidently wrong when:

- The library/API/docs changed since the training cutoff
- The page is behind auth (Notion, Linear, Figma, internal tools)
- The site is JS-heavy and didn't pre-render

`fresh-fetch` makes the right tool obvious and the failure mode loud: a clear refusal, not a hallucination.

## Install

In Claude Code:

```text
/plugin marketplace add brandonhall/fresh-fetch
/plugin install fresh-fetch@fresh-fetch
```

Then open a new session — `fresh-fetch` will trigger automatically on URL-bearing requests.

If `/plugin` isn't available, [update Claude Code](https://code.claude.com/docs/en/troubleshooting) to the latest version.

### Updating

```text
/plugin marketplace update fresh-fetch
```

### Uninstalling

```text
/plugin uninstall fresh-fetch@fresh-fetch
/plugin marketplace remove fresh-fetch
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

## Task 6: Publish to GitHub

Push to the user's personal github. Creating a public repo is a hard-to-reverse action — confirm before running.

- [ ] **Step 1: Confirm repo settings with the user**

Ask:
- Repo name: `fresh-fetch` (default)
- Visibility: public (default — this is the whole point)
- Description: "Claude Code plugin that stops Claude from answering web-content questions with stale training data." (default)

If user confirms, proceed.

- [ ] **Step 2: Create the GitHub repo via MCP**

Use `mcp__github__create_repository` (per user's CLAUDE.md preference for GitHub MCP over `gh` CLI):

```
mcp__github__create_repository(
  name="fresh-fetch",
  description="Claude Code plugin that stops Claude from answering web-content questions with stale training data.",
  private=false,
  auto_init=false
)
```

- [ ] **Step 3: Add remote and push**

```bash
cd /Users/brandonhall/Code/fresh-fetch
git remote add origin git@github.com:brandonhall/fresh-fetch.git
git push -u origin main
```

(GitHub username already confirmed as `brandonhall` via `mcp__github__get_me` during planning.)

- [ ] **Step 4: Verify the install path works end-to-end**

In a new shell:

```bash
# Quit the local --plugin-dir session if it's still running.

# Start fresh
claude
```

Then in Claude:
```
/plugin marketplace add brandonhall/fresh-fetch
/plugin install fresh-fetch@fresh-fetch
```

Expected: marketplace adds, plugin installs, no errors. `/help` shows `/fresh-fetch:fetch`.

Then paste a sample URL and confirm the procedure runs (same as Task 4 Step 3 — happy path WebFetch).

- [ ] **Step 5: Open the repo in a browser to verify rendering**

Open `https://github.com/brandonhall/fresh-fetch` and check:
- README renders cleanly
- LICENSE is detected by GitHub
- Code tree shows expected structure

If README has rendering issues (broken links, mangled tables), fix and push again.

---

## Optional follow-up (not v1)

- Submit to the `claude-community` marketplace via [claude.ai/settings/plugins/submit](https://claude.ai/settings/plugins/submit) for one-step install via `/plugin install fresh-fetch@claude-community`. Requires the plugin to pass `claude plugin validate` and Anthropic's review.
- Pin version explicitly in `plugin.json` (currently `0.1.0`) and bump on each release. Without explicit version bumps, every commit becomes a new version.

---

## Self-review (run after writing this plan)

Already done inline:
- ✅ Every spec section maps to a task: trigger → Task 2 frontmatter; decision tree → Task 2 procedure; freshness reporting → Task 2 status line section; refusal flow → Task 2 step 6; edge cases → Task 2 edge cases table; non-goals → Task 2 "What this skill is not" section
- ✅ Plugin packaging requirements covered in Task 1 (marketplace.json + plugin.json)
- ✅ No placeholders / TBDs
- ✅ Exact file paths everywhere
- ✅ Concrete commands with expected output
- ✅ Adapted TDD pattern honestly — manual smoke tests in Task 4 instead of fake unit tests for markdown content
- ✅ GitHub username verified as `brandonhall` (not guessed)
