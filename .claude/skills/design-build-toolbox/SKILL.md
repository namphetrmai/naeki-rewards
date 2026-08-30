---
name: design-build-toolbox
description: Reusable reference for frontend/UI/UX work — design research, component discovery, animation choice, and real-browser verification. Use for any meaningful frontend/UI task (new pages, components, redesigns, animation, responsive/accessibility fixes). Covers when to pull design references (Refero, Mobbin, Land-book), which component source to reach for (shadcn/ui, Origin UI, ReUI, 21st.dev, Watermelon UI, Magic UI, Aceternity UI, Kokonut UI), which animation engine fits (Motion vs GSAP+ScrollTrigger vs Rive), and how to verify with Playwright MCP + Context7 before calling a frontend task done. This is a reference/decision layer, not a dependency installer — it does not mean any library listed here should be installed.
---

# Design + Build Toolbox

A decision layer for frontend/UI/UX work in this repo. It tells you *which* source or
tool fits a given need and in what order to reach for things — it does not pre-approve
installing anything. Actual dependencies are still added per-project, only when a
concrete requirement justifies them, using whatever package manager the project already
uses.

## Current project state (check before relying on stale notes)

As of the last time this skill was set up, `naeki-rewards` was a single static
`index.html` with **no framework, no `package.json`, no build step**. If that has
changed, re-inspect (`package.json`, lockfile, `node_modules`) before assuming any
stack below applies — none of shadcn/ui, Tailwind, Motion, etc. should be introduced
just because they're listed here.

## The workflow

For any meaningful UI/frontend task:

```
RESEARCH → INSPECT PROJECT → CHOOSE → INTEGRATE → NORMALIZE
→ BUILD → ANIMATE ONLY IF USEFUL
→ OPEN IN REAL BROWSER → VISUALLY REVIEW → FIX → RETEST
```

A successful compile/build is **not** a finished frontend task. If the change is
visible or interactive, open the real app and look at it (see `references/verification.md`)
before reporting done.

## Decision hierarchy — smallest solution wins

```
1. Existing project component
2. Native HTML/CSS/JS
3. Existing design system primitives
4. A small, targeted component (copy one component, not a library)
5. shadcn/ui / Origin UI / ReUI
6. A specialized visual source (Watermelon UI / Magic UI / Aceternity UI / Kokonut UI)
7. A new library — only when justified in writing (what it replaces, why smaller options don't fit)
```

Never skip down this list because a higher tool "looks interesting." Never skip *up*
it (reach for a heavy library) when the project has no framework to host it.

## Reference files

| File | Read it when... |
|---|---|
| `references/design-sources.md` | You need UX/product/layout inspiration (Refero, Mobbin, Land-book) before designing a flow or page. |
| `references/component-sources.md` | You're picking a concrete component/library (21st.dev, shadcn/ui, Origin UI, ReUI, Watermelon UI, Magic UI, Aceternity UI, Kokonut UI) and the 12-step selection procedure. |
| `references/animation.md` | You're adding any motion and need to pick Motion vs. GSAP+ScrollTrigger vs. Rive vs. plain CSS. |
| `references/verification.md` | You're about to call frontend work "done" — the Playwright MCP browser-verification loop and the Context7 docs-before-implementation workflow. |

## Hard rules (never)

- Never migrate a project to React (or any framework) just to use one component.
- Never introduce Tailwind (or any CSS framework) solely to host a UI library.
- Never install a whole component library when one component solves it.
- Never create a second, parallel design system next to an existing one.
- Never add a second animation engine without a distinct, stated reason (Motion *and*
  GSAP can coexist — ordinary UI motion vs. cinematic scroll story — but don't add
  both for the same job).
- Never trade accessibility, performance, or `prefers-reduced-motion` for a visual effect.
- Never switch package managers (npm ↔ pnpm ↔ yarn ↔ bun) without an explicit reason
  and sign-off — respect whatever lockfile already exists.
- Never install packages globally to satisfy a single project's needs.
- Never commit API keys/tokens for any of these services.
- Never buy anything, start a paid trial, or enter payment info without asking first.
- Never copy a referenced design or component output verbatim as final, uncredited
  work — treat pulled code as third-party code that needs review and normalization
  into the project's own tokens (spacing, radii, color, type).

## MCP integrations set up alongside this skill

Two project-scoped MCP servers are declared in this repo's `.mcp.json`:

- **`playwright`** — official `@playwright/mcp`, browser verification (open the real
  app, click/type, screenshots, console/network inspection, accessibility snapshots).
- **`context7`** — `@upstash/context7-mcp`, current version-matched library docs
  (React, Next, Tailwind, Supabase, Fastify, Drizzle, Playwright, Motion, GSAP, ...).

Both were added because they're official, free/unauthenticated-capable, and don't
require any purchase. See `references/verification.md` for how to use them and what
their current status is. Project-scoped MCP servers activate on session (re)start —
if a running session doesn't see them yet in its tool list, that's expected until the
next `claude` start or `/mcp` reconnect, not a failure.

**Not configured:** no MCP integration was found for Refero or Mobbin at setup time
(see `references/design-sources.md`) — those stay web/manual-research sources for now.
