# Verification: Playwright MCP + Context7

## Why these two exist in `.mcp.json`

Both are configured **project-scoped** (in this repo's `.mcp.json`, committed to git)
rather than user-scoped, so any Claude Code session opened against this repo —
including cloud/web sessions — gets them automatically. Both are official packages,
runnable via `npx` with no install step baked into the repo, free to use without a
paid plan, and require no secret to function at a basic level.

```json
{
  "mcpServers": {
    "playwright": { "command": "npx", "args": ["-y", "@playwright/mcp@0.0.79"] },
    "context7":   { "command": "npx", "args": ["-y", "@upstash/context7-mcp@4.0.4"] }
  }
}
```

Versions are pinned rather than `@latest` so a stray upstream major bump doesn't
silently change behavior mid-project — bump them deliberately when there's a reason.

**Project-scoped MCP servers load at session start.** A session already running when
these were added won't see the new tools until the next `claude` start (or an
in-session `/mcp` reconnect, where supported) — that's expected, not a failure.

## Playwright MCP — browser verification loop

Never call a frontend change "done" off a successful build alone. For any change
that's visible or interactive:

```
BUILD → START THE REAL APP → OPEN IT → TEST IT
     → VISUALLY INSPECT → FIX → RETEST
```

Use Playwright MCP to:
- open the running app (dev server / built output) and navigate it,
- click buttons, fill and submit forms, exercise navigation,
- check desktop **and** mobile/responsive viewports,
- take an accessibility snapshot,
- take a screenshot when a visual check is useful,
- read the console for errors/warnings,
- inspect network requests when data-loading is part of the change,
- check for layout overflow,
- confirm an animation actually plays as intended (and that
  `prefers-reduced-motion` is honored).

This environment ships Chromium pre-installed at `PLAYWRIGHT_BROWSERS_PATH`
(`/opt/pw-browsers`), so Playwright MCP should launch against it without a separate
browser download. If a launch ever tries to download a browser, that's a signal
something's misconfigured (wrong `PLAYWRIGHT_BROWSERS_PATH`, or a Playwright version
mismatch) — don't work around it by letting a multi-hundred-MB download run
unannounced; flag it instead.

## Context7 — current-docs-before-implementation

Use whenever a change depends on current library/framework behavior rather than
general knowledge: React, Next.js, Tailwind, Supabase, Fastify, Drizzle, Playwright,
Motion, GSAP, or any package's specific API surface.

```
CHECK THE PROJECT'S ACTUAL DEPENDENCY VERSION → PULL CURRENT/MATCHING DOCS → IMPLEMENT
```

Concretely: read the project's `package.json`/lockfile for the installed major
version first, then fetch docs for *that* version — not just whatever's newest. If
Context7 only has docs for a different major version than what's installed, say so
explicitly rather than implementing against the mismatched version silently.

Prefer Context7 over model memory whenever current docs are reachable — library APIs
drift, and memory is a snapshot from training, not the installed version.

**Auth status:** configured without an API key (anonymous/free tier) — this works
but is rate-limited. If Context7 responses start failing due to rate limits, that's
a BLOCKED condition to report, not something to silently paper over by falling back
to memory without saying so. A key can raise the limit, but adding one is a user
decision (see `SKILL.md`'s paid/auth rules) — ask first, don't provision one
automatically.
