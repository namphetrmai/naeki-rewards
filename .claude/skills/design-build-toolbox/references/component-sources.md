# Component sources

## Discovery layer

**21st.dev — https://21st.dev** — a search/discovery layer across community
components (dashboards, cards, forms, sidebars, navigation, AI interfaces, tables,
command palettes, admin surfaces). Use it to *find* a candidate, never to blind-paste
one. Before pulling anything found there:

1. Read its actual implementation.
2. List its dependencies.
3. Confirm framework compatibility (React/Vue/etc. matches the project).
4. Confirm styling-system compatibility (Tailwind vs. CSS Modules vs. plain CSS).
5. Check whether the project already has an equivalent.
6. Pull only the one component needed, not a bundled set.
7. Normalize it into the project's existing tokens (spacing, radii, color, type, states).

## Foundation / product UI (approved)

- **shadcn/ui — https://ui.shadcn.com** — preferred primitive/foundation source
  *when the project already runs React + Tailwind*. Copy-in components, not a
  runtime dependency — that's exactly the "smallest compatible solution" shape this
  toolbox prefers. Never introduce React or Tailwind solely to gain access to it.
- **Origin UI — https://originui.com** — practical, production-ready variants on
  common patterns (inputs, pickers, tables). Use when a shadcn primitive needs a
  more finished variant than the bare default.
- **ReUI — https://reui.io** — larger admin/product component catalog. Reach for it
  when a whole admin surface (not one component) would benefit — don't install the
  catalog for a single button variant.

## Visual / special UI (use selectively)

- **Watermelon UI — https://ui.watermelon.sh** — polished, contemporary UI
  components/references. Evaluate dependencies before use, same as any other source.
- **Magic UI — https://magicui.design** — motion, hero sections, landing-page
  polish. Marketing surfaces, not operational dashboards — decorative motion there
  usually costs more than it adds.
- **Aceternity UI — https://ui.aceternity.com** — premium visual effects,
  interactive/marketing sections. Never let an effect from here degrade usability,
  accessibility, performance, or readability of an operational interface.
- **Kokonut UI — https://kokonutui.com** — modern/AI-interface components, clean
  animation, visually distinctive pieces. Same dependency check as everywhere else.

## Selection procedure (run this before adding anything)

1. Inspect the existing project (framework, package manager, styling system).
2. Identify existing design primitives already in use.
3. Reuse an existing project component first if one already does the job.
4. Research references (see `design-sources.md`) only if the direction is genuinely unclear.
5. Pick the smallest compatible option from the hierarchy in `SKILL.md`.
6. Pull only the code/deps actually required — not a whole package for one export.
7. Normalize typography, spacing, radii, color, and interactive states into the
   project's existing tokens — a pulled component should be indistinguishable from
   hand-built once it's in.
8. Remove anything unused the component brought in (extra deps, unused variants).
9. Remove decorative effects that don't serve the surface's job.
10. Test desktop layout.
11. Test mobile/responsive layout, and check for overflow.
12. Check keyboard interaction and basic accessibility semantics (labels, roles,
    focus order) and `prefers-reduced-motion` behavior.
13. Verify the real thing in a browser (see `verification.md`) before calling it done.
14. Re-test after any fix from step 13.

## Never

- Install an entire component library for one component.
- Create a second, parallel design system alongside the one that already exists.
- Paste generated component code without reading it first — it's third-party code
  the moment it enters this repo, and needs the same review as any dependency.
- Copy a proprietary shipped design (from Mobbin, Land-book, etc.) literally.
