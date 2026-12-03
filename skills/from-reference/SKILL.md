---
name: from-reference
description: Turn a reference you liked (a site, a video, a component) into a piece of your own, keeping only the mechanism that made it good. Use when someone shares a reference and asks to "replicate", "recreate", "do something like this" or "make it ours", or when building a showcase component meant to be reused by others.
---

# From reference to a piece of your own

A reference is liked for one thing: a loading sequence, the way a label rises, how a menu reshapes. Keep that thing, make everything else your own, and finish it so it holds up when someone else drops it into their site.

Read the project's criterio.md first when there is one: its type, colour, spacing and voice win over everything below.

## 1. Name the mechanism, copy nothing else

- Before building, write one line: "What we keep is ___." Everything else is yours to change.
- Change the palette, the copy, the type and the imagery. A signature colour of the reference (its pink, its acid green) is the first thing to drop: keeping it is copying.
- If the result "looks too much like the reference", strip the rest back and focus on the mechanism alone.
- Work out how it is built before guessing (springs, masks, a library). Say which library it uses, if any, and whether it is free.
- If the person says the idea is not working, drop it. Do not defend it.

## 2. Only the component

- The piece is the component and nothing more. No title and subtitle above it, no "Name / 01" label, no replay button, no "case study" video tucked in. Anything left around it is read by the next agent as part of the design and copied.
- When the component only makes sense in context (a navbar, a scroll effect, a loader), give it the least context that shows it working: a quiet hero and a second section to scroll into. Nothing more.
- Placeholder brand: write "Logo", never an invented brand name.
- Keep the demo's own layout and type in a separate block from the piece's rules, marked as such, so a project can drop it.

## 3. Content that will age well

- Plausible, evergreen content: real-sounding projects, case studies, people. No lorem ipsum, no jokes, no dates that will age.
- Stock photos that look like work (projects, products, places), contrasting in colour with each other, varied in subject (never two of the same theme), and calm. Nothing loud or glamour-shot.
- Logos must read as logos: a mark plus a wordmark at logo weight, not styled text.
- Default to the language the person writes in for labels and copy.

## 4. Generated tells to leave out

Each of these was turned down on a real piece. Do not reach for them by default:

- Numbered markers 01 / 02 / 03 when the content is not a sequence.
- Steps joined by lines, "1/3" counters, a progress bar under a three-step form. Use tabs with a good icon each instead.
- A thin animated "scroll" line. If scrolling needs a hint, a small "Scroll" word is enough.
- Monospace for small labels, corner labels on images, ALL CAPS eyebrows.
- An arrow squeezed after a link label so it does not fit.
- Anything that only exists to show off (a roulette in a card drawer): every element has to make sense in the object it belongs to.

## 5. Stable, robust, finished

- Nothing jumps. If the content changes height (a caption of one line, then three), the component keeps its place: fixed stage height, or reserve the tallest. A vertically centred component never moves when its content changes.
- The first frame is clean: no title or item flashing in place for a moment before the script runs. Hide until ready, then show.
- No seams: masks, clips and stacked layers leave no 1px edge of the layer below, during the animation and at rest. Check Safari specifically. Do not repeat a mask image; overlap layers by a pixel; promote the moving layer to its own composite.
- Hover states exist but stay minimal: one change, 300 to 600 ms, smooth.
- Autoplay when the piece is a carousel or accordion: move on its own (around every 2 s) until the person touches it, then stop for good. Start from the middle item. Random order if it reads better than sequential.
- Mobile: check the text is readable at phone width and nothing is cut off on the right.
- `prefers-reduced-motion`: the end state, at once.
- A sound where the real object would make one (a drawer, paper, a switch), soft and opt-in. See the ui-sounds skill.
- A 3D object that looks like a toy is not finished: use real lighting, materials and texture (wood that reads as wood), or go flat.

## 6. Show it before it goes out

- Give the person the local URL and stop. Publishing to a shared library (a Vault, Discover) waits for their OK: once published, everyone sees it.
- The picture that represents the piece must be exactly what its live preview shows, at the same size, so nothing jumps when one replaces the other.
- A live preview may run sandboxed (no form submit, no top navigation). Anything that moves on submit listens to the button click and the Enter key itself.
