# Criterio skills

The skills of criterio.md as agent skills, for Claude Code, Cursor, Codex and any agent that reads `SKILL.md`. `criterio.md` is the design system file that [criterio.design](https://criterio.design) writes from a team's references: eight areas (typography, colour, layout, motion, iconography, logo, imagery, voice and tone), each with what the team decided, the references that back it and a list of what it never does.

Each skill builds one part of that system with a given tool: it reads the project's `criterio.md` first and then applies the craft with the project's numbers. Switched on in criterio.design, the same skill travels inside the file as a section, with nothing to install.

## Install

```sh
npx skills add https://github.com/criterio-design/skills --skill <name>
```

## Skills

| Skill | What it builds | Install |
| --- | --- | --- |
| [Web fonts](fonts/SKILL.md) | Typography: loading the families decided, and a fluid scale | `npx skills add https://github.com/criterio-design/skills --skill fonts` |
| [Colour tokens](color-tokens/SKILL.md) | Colour: the palette as variables, light and dark, and contrast | `npx skills add https://github.com/criterio-design/skills --skill color-tokens` |
| [CSS grid](grid/SKILL.md) | Layout: grid, container queries, and spacing and radii as tokens | `npx skills add https://github.com/criterio-design/skills --skill grid` |
| [GSAP](gsap/SKILL.md) | Smooth micro-animations, with the curves and durations of the Motion area | `npx skills add https://github.com/criterio-design/skills --skill gsap` |
| [Native transitions](transitions/SKILL.md) | Motion without a library: CSS, view transitions and scroll | `npx skills add https://github.com/criterio-design/skills --skill transitions` |
| [Responsive images](images/SKILL.md) | Imagery: formats, sizes, crops and one treatment | `npx skills add https://github.com/criterio-design/skills --skill images` |
| [Copy](copy/SKILL.md) | Voice: the landing section by section, with no generated tics | `npx skills add https://github.com/criterio-design/skills --skill copy` |
| [Avoid UI slop](no-ui-slop/SKILL.md) | The whole system: the habits that make an interface read as generated, as rules with an id | `npx skills add https://github.com/criterio-design/skills --skill no-ui-slop` |
| [Accessibility](a11y/SKILL.md) | The whole system: keyboard, focus, contrast and reduced motion | `npx skills add https://github.com/criterio-design/skills --skill a11y` |
| [Tailwind](tailwind/SKILL.md) | The whole system as a Tailwind 4 theme | `npx skills add https://github.com/criterio-design/skills --skill tailwind` |
| [Bring in a brand](bring-brand/SKILL.md) | Reads a site or a repo and fills the project's brand through the criterio MCP | `npx skills add https://github.com/criterio-design/skills --skill bring-brand` |
| [Remix](remix/SKILL.md) | Takes one detail from a reference or a Vault piece and turns it into five variants to compare, then builds the chosen one with the project's criterio | `npx skills add https://github.com/criterio-design/skills --skill remix` |

## From the Vault

Written by hand from the pieces built for criterio's Vault: what they taught, with the values tested on them. They do not read criterio.md themselves; the project's decisions still win.

| Skill | What it does | Install |
| --- | --- | --- |
| [From reference](from-reference/SKILL.md) | Turns a reference you liked into a piece of your own: keeps only the mechanism, drops the look | `npx skills add https://github.com/criterio-design/skills --skill from-reference` |
| [Form fields](form-fields/SKILL.md) | Form fields with every state resolved and errors that say exactly what is missing | `npx skills add https://github.com/criterio-design/skills --skill form-fields` |
| [UI sounds](ui-sounds/SKILL.md) | Small interface sounds synthesised with Web Audio, no files | `npx skills add https://github.com/criterio-design/skills --skill ui-sounds` |
| [Spring motion](spring-motion/SKILL.md) | Motion that settles like a spring, for shapes, text reveals and buttons | `npx skills add https://github.com/criterio-design/skills --skill spring-motion` |
| [Ink portrait](ink-portrait/SKILL.md) | Any photo of a person as a soft ink drawing with a 45° halftone that dissolves into the page | `npx skills add https://github.com/criterio-design/skills --skill ink-portrait` |

The ten are written by `scripts/build-skills.ts` from the same text criterio.md carries (`lib/md-skills.ts`): edit it there and run `npm run skills:build`. The connector's are written by hand in their folder.
