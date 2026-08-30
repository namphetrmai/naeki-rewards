# Animation toolbox

Three engines, three distinct jobs. Don't reach for a heavier one when a lighter one
(or plain CSS) already covers the need.

## Decision rule

```
HTML/UI element (hover, tap, transition, card, menu, dialog,
layout change, page transition, scroll reveal, SVG, spring,
micro-interaction)                                   → Motion (or plain CSS)

CINEMATIC / SCROLL-DRIVEN STORY (pinned sections,
hero storytelling, product reveals, timeline
choreography, parallax, sophisticated marketing page) → GSAP + ScrollTrigger

INTERACTIVE ANIMATED GRAPHIC (branded illustration,
animated icon, mascot, loading/success state,
onboarding graphic, interactive diagram)              → Rive
```

Native CSS (`transition`, `@keyframes`, `:hover`/`:focus-visible`, `view-timeline`)
is still the right call when it alone solves the problem — don't install Motion for
something a two-line CSS transition already does.

## Motion — https://motion.dev (default for ordinary UI motion)

Use for hover/tap feedback, transitions, cards, menus, dialogs, layout animation,
page transitions, scroll reveals, SVG, springs, micro-interactions.

Motion should feel fast and purposeful, not decorative:
- Avoid excessive bounce.
- Avoid slow entrances that make the UI feel sluggish.
- Don't animate every element just because you can.
- Never let an animation delay the user's ability to interact (e.g. a button that's
  unclickable until a 400ms entrance finishes).
- Respect `prefers-reduced-motion` — provide a reduced/instant variant.

## GSAP + ScrollTrigger — https://gsap.com (cinematic/storytelling only)

Use for scroll-driven sequences, pinned sections, hero storytelling, product
reveals, timeline choreography, parallax, and sophisticated marketing pages.

**Do not** add GSAP for ordinary buttons, simple cards, basic opacity transitions, or
trivial hover effects — that's Motion's job. Adding both engines is fine only when
each has a distinct role (e.g. Motion for the app's UI chrome, GSAP for one cinematic
landing page) — never both doing the same job in the same surface.

## Rive — https://rive.app (interactive animated graphics)

Use for branded illustrations, animated icons, product illustrations, mascots,
loading/success states, onboarding graphics, interactive diagrams — anything that's
fundamentally a *graphic* with state, not a UI element moving.

Don't add the Rive runtime for a trivial effect a CSS animation or a Lottie-free
SVG animation already covers — it's a real runtime dependency (state machine +
renderer), justify it the same way any new library gets justified.

## Always

- Respect `prefers-reduced-motion` in every engine — plain CSS, Motion, and GSAP all
  support querying/reacting to it.
- Keep the animation subordinate to the task: it should clarify state or guide
  attention, not slow the user down or become the point of the interaction.
