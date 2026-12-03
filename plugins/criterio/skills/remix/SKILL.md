---
name: remix
description: "Takes one detail from a reference or a Vault piece (an animation, a hover, a layout, a section) and turns it into variants of your own: five working prototypes to compare, two references combined, then the chosen one refined and built into the project with its criterio.md. Use when someone says \"five variants of this\", \"I like how the images appear here\", \"combine the layout of one with the transition of the other\", \"remix\", or pastes a reference and asks for ideas."
metadata:
  source: criterio.design
  area: all
---

# Remix

People rarely start from nothing: the type of one site, the layout of another, a scroll effect seen weeks ago. This skill turns those details into pieces of the project's own, by exploring several directions before building one.

## Read the project first

`criterio.md` is the design system file that [criterio.design](https://criterio.design) writes from a team's references: eight areas, each with what the team decided, the references that back it and a list of what it never does.

1. Read the project's `criterio.md` (with the criterio connector, `read_criterio`; otherwise look for the file in the root or `docs/`). Its type, colour, spacing and voice win over the reference: a remix takes the mechanism, never the look.
2. If there is no file, say so in one line and go on with the reference alone.

## 1. Find what to start from

- A reference the person pastes, or one from the project's board: with the connector, `list_references` maps R1, R2… to ids and `read_reference` brings the picture.
- A piece of the Vault (Baúl in Spanish): `search_vault`, then `read_vault` for its structure, motion and code. On the free plan only the free pieces bring code; a locked one is a line to the person, never a dead end.
- Nothing yet: search first with the project in mind ("five ways to present services", "images that reveal on scroll") and offer three to five real references, each with one line on why it fits. Never invent one.

## 2. Name the detail

Before building, write one line: "What we keep is ___." One detail is enough: the way images rise on scroll, the hover of some cards, a two-column gallery. Everything around it is the project's.

## 3. Five variants, not five colours

- By default, five working prototypes of the same detail, each a different interpretation: another rhythm, another direction, another trigger, another density. Five colourways of one idea count as one.
- Each one is a separate page or route the person can open and compare (`/remix/1` … `/remix/5`, or five files), with the least context that shows it working and the project's own type and colour.
- Give each one a short name and one line on what changes, then the local URLs, and stop. The person chooses.

## 4. Combine

When there are two references ("the layout of the first, the transition of the second"), say in one line what comes from each, build that, and offer two or three ways to join them where the seam is not obvious.

## 5. Refine, then build it in

- Iterate on the chosen one with the person's words ("number 2, but subtler"). Change one thing at a time.
- Building it into the project: the project's tokens and components, not the prototype's; `prefers-reduced-motion` gives the end state at once; it holds at phone width.
- Delete the variants that were not chosen once the piece is in.

## 6. Leave it written down

With the connector: what the person chose and why goes to `record_learning`; a reference that won goes to the board with `add_reference`. When the person loves a detail the Vault does not have, offer to send it to the team with `suggest_for_vault`.
