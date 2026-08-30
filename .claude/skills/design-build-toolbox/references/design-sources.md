# Design reference sources

These are places to *look*, not things to install. Use them to ground a design in
real, shipped product patterns before inventing a layout from scratch — then build
the actual UI as original, project-native code.

## Refero — https://refero.design

Real product UI references: dashboards, SaaS interfaces, settings screens,
onboarding, product flows. Use when researching UX patterns for an operational
(non-marketing) surface.

**MCP status:** no official or verified Claude Code MCP integration found as of the
last check (2026-08-30). Don't install an unofficial package just because it uses
the Refero name — verify publisher/maintenance first. Until a trustworthy one
appears, use normal web research (`WebFetch`/browsing) against the site instead.

## Mobbin — https://mobbin.com

Real shipped mobile/web interfaces, full user flows, interaction patterns. Use for
flow-level research (e.g. "how do shipped apps handle multi-step onboarding") more
than for isolated component look.

**MCP status:** no official or verified Claude Code MCP integration found as of the
last check. Mobbin's full library sits behind a paid plan — **never** start a trial,
subscribe, or enter payment details without asking first. Free/public pages can
still be browsed for reference.

## Land-book — https://land-book.com

Landing-page inspiration: layout, typography, visual composition. Use mainly for
marketing/landing surfaces, not operational dashboards.

**Rule:** extract patterns and principles (grid rhythm, type pairing, section
sequencing) — never reproduce a specific listed site's design literally. Treat it as
a mood-board, not a template to trace.

## When to use these at all

Reach for design references when:
- the visual direction is genuinely unclear and free-handing it risks a generic result, or
- the task calls for a pattern this project hasn't solved before (e.g. first dashboard,
  first onboarding flow).

Skip them for small, well-understood changes — a button state, a spacing fix, a copy
change — research there just adds latency for no benefit.
