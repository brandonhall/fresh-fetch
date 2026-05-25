# fresh-fetch — design

**Date:** 2026-05-24
**Status:** approved, ready for implementation
**Author:** Brandon Hall (with Claude)

## Problem

Claude routinely answers questions about library/API/docs/web content using stale training-data knowledge, even when the user has pasted the canonical URL. The user has to repeatedly say "go fetch the actual page" or notice the wrong answer after the fact.

Existing tools — `WebFetch`, specialized MCPs (github, linear, supabase), Chrome MCP, Playwright — already cover most fetching needs, but Claude doesn't consistently reach for them. The failure mode is silent: Claude confidently answers from training data instead of fetching.

## Goal

A single skill that fires aggressively whenever a URL appears in the user's message (or the user asks about web-hosted content), routes through the best available fetcher, and **refuses to guess from training data** when no fetcher works — offering to install one instead.

## Non-goals

- Not a screenshot tool — only text/markdown content extraction.
- Not a persistent cross-session cache (uses WebFetch's existing 15-min session cache only).
- Not a replacement for action tools — when the user wants to *act on* a URL (push to a git repo, open a PR), the skill steps aside.

## Packaging

This is distributed as a [Claude Code plugin](https://code.claude.com/docs/en/plugins). The repo is also its own [single-plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) so users can install it directly from GitHub without going through Anthropic's community marketplace.

- **Marketplace name:** `fresh-fetch`
- **Plugin name:** `fresh-fetch`
- **Skill name (within plugin):** `fetch`
- **Manual invocation (rare — usually model-invoked):** `/fresh-fetch:fetch`
- **Install commands users run:**
  ```
  /plugin marketplace add brandonhall/fresh-fetch
  /plugin install fresh-fetch@fresh-fetch
  ```

## Skill description (the trigger)

> Use **whenever** the user's message contains a URL, OR the user asks about content, docs, APIs, libraries, prices, dates, versions, or behavior that lives on the public web. Prevents stale-training-data answers by routing through specialized MCPs → WebFetch → Chrome MCP → Playwright, with a refusal-with-install-help fallback if no fetcher is available. Skip only when the URL is clearly incidental — the user is sharing a link for me to *act on* via another tool (gh CLI, linear MCP, etc.) rather than asking about its content.

## Decision tree

```
URL appears in user message
  │
  ├─ SKIP cases (handle elsewhere or no-op):
  │   • URL is in a code block / fenced sample
  │   • URL is localhost / 127.0.0.1 / private IP
  │   • User is asking me to act on the URL via another tool
  │   • URL was produced by me in a prior turn (avoid loops)
  │
  ├─ 1. In-session 15-min cache hit?
  │      → reuse; note "(cached, Nm ago)"
  │
  ├─ 2. Specialized MCP matches the URL?
  │      Match URL host → tool capability, then scan the available-tools
  │      list at runtime for any tool exposing that capability. Examples:
  │        github.com           → any `mcp__*github*` tools
  │        linear.app           → any linear-issue / linear-doc tool
  │        supabase.com/docs    → any `*search_docs*` tool on a supabase server
  │        vercel.com/docs      → any `*search_vercel_documentation*` tool
  │        render.com           → any `mcp__*render*` tools
  │      Do NOT hardcode the per-user server UUIDs that appear in tool names
  │      (e.g. `mcp__<uuid>__foo`) — match on the capability suffix instead.
  │      → use it, report "source: <mcp-name>"
  │
  ├─ 3. WebFetch
  │      success → report "source: WebFetch (fresh, Ts)"
  │      failure (robots.txt / 403 / 4xx / "javascript required") → escalate
  │
  ├─ 4. Chrome MCP available? (mcp__claude-in-chrome__* discoverable via ToolSearch)
  │      yes → load tools, navigate, extract, report "source: Chrome MCP"
  │      no  → escalate
  │
  ├─ 5. Playwright runnable? (`npx -y playwright --version` succeeds)
  │      yes → run small headless extract; report "source: Playwright"
  │      no  → escalate
  │
  └─ 6. REFUSE + offer install (see "Refusal flow" below)
```

## Freshness reporting

Every fetch surfaces exactly one terse status line so the user can intervene if wrong. No prompts, no questions in the happy path.

Examples:
```
[fresh-fetch] react.dev/learn — source: WebFetch (fresh, 1.2s)
[fresh-fetch] github.com/foo/bar — source: github MCP
[fresh-fetch] notion.so/… — WebFetch failed (auth wall) → Chrome MCP
[fresh-fetch] linear.app/… — cached 4m ago
```

The 14-day "staleness" threshold the user mentioned in brainstorming collapses to: since training cutoff is fixed and >14 days will always be true in practice, the only "skip fetch" path is the in-session 15-min cache. **No "want me to fetch?" question is ever asked in the success path.**

## Refusal flow

When all fetchers fail or are missing:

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

- **Chrome path:** can't be installed by Claude (browser extension). Skill waits for user to confirm install, then retries.
- **Playwright path:** Claude runs `npm install -g playwright && npx playwright install chromium` after user OK (standard risky-action confirmation), then retries.
- After either install, the original URL is re-fetched automatically.

## Edge cases

| Case | Behavior |
|------|----------|
| URL in code block | Skip — it's a code sample, not a question |
| localhost / 127.0.0.1 / private IP | Skip — print "looks local, no fetch attempted" |
| User asks me to act on the URL (git push, gh CLI, linear MCP) | Skip — use the action tool, not the fetcher |
| Multiple URLs in one message | Fetch all in parallel; one status line per URL |
| Auth-walled (Notion/Linear/Figma/internal) | WebFetch will fail; jump straight to Chrome MCP (only one with session) |
| PDFs / images / non-HTML | Try WebFetch once; on failure, hand back to user with a note — don't escalate to browser (won't help extract a PDF) |
| URL from my own prior output | Skip — avoid infinite re-fetch loops |

## Detection details

**Connected MCPs:** at skill-fire time, scan the deferred-tools list for known patterns (`mcp__github__`, `mcp__claude-in-chrome__`, `mcp__render__`, etc.). Do not hardcode — the list will drift as the user adds/removes MCPs.

**Playwright:** check via `npx -y playwright --version` (timeout 5s). If it auto-installs the package on first run that's fine, but the *browser binary* needs `npx playwright install chromium` separately, so the version check is not sufficient on its own — also verify the chromium binary exists.

## Out of scope (for v1)

- Persistent on-disk cache across sessions (rely on WebFetch's session cache)
- Custom domain → MCP mapping config file (hardcoded list in skill is fine for v1)
- Streaming / partial fetches for large pages
- Concurrent fetch quota / rate limiting (rely on tool-layer limits)
