# Skills for Product Designers

[![npm](https://img.shields.io/npm/v/@arsyadcc/skills?color=cb3837&logo=npm)](https://www.npmjs.com/package/@arsyadcc/skills)
[![license](https://img.shields.io/npm/l/@arsyadcc/skills?color=0a7)](LICENSE)

A collection of agent skills for product designers who build with an agent.

Agents write plausible interfaces. Plausible is the problem: an `ease-in` dropdown, a hit area two pixels too small, a gray ramp that collapses in dark mode, a modal that animates from `scale(0)`. Each one passes review and none of them feel right. These skills carry the taste — exact curves, exact ratios, exact thresholds — so the agent builds to a craft bar instead of to an average.

Fifteen skills across interface foundations, motion, and implementation.

## Install

### As a Claude Code plugin

```
/plugin marketplace add arsyadcc/skills
/plugin install skills@arsyadcc
```

That's it — all fifteen skills, updated with `/plugin marketplace update`.

Plugin skills are namespaced, so the three manual ones are `/skills:prototype`, `/skills:review-animations`, and `/skills:pick-ui-library`. The other twelve load on their own and need no prefix.

### Or with npx

Works in Claude Code and about twenty other agents — Cursor, Codex, Cline, Amp, OpenCode:

```bash
npx skills@latest add arsyadcc/skills --all
```

Add `-g` to install into `~` instead of the current project, or pick individual skills with `--skill animate --skill colors`.

This installs into `.agents/skills/` and symlinks `.claude/skills/`, so the skills are **unnamespaced** — `/prototype`, not `/skills:prototype`.

<details>
<summary>Or by hand</summary>

```bash
git clone https://github.com/arsyadcc/skills.git
ln -s "$PWD/skills/skills/"* ~/.claude/skills/
```

Also unnamespaced. `git pull` updates them in place; copy the folders instead if you'd rather pin them.

</details>

<details>
<summary>From npm, pinned to a version</summary>

The same content ships as [`@arsyadcc/skills`](https://www.npmjs.com/package/@arsyadcc/skills) on npm. Point a marketplace entry at it when you want semver pinning rather than tracking `main`:

```json
{
  "name": "skills",
  "source": { "source": "npm", "package": "@arsyadcc/skills", "version": "^1.0.0" }
}
```

</details>

## The skills

Most run on their own — the agent loads one when your request matches its description. Three are marked **manual**: they only run when you invoke them by name.

### Interface foundations

| Skill | For |
| --- | --- |
| `accessibility` | Keyboard paths, focus rings, screen readers, hit areas, form errors, reduced motion |
| `colors` | Palette generation, ramps, light/dark theming, contrast (APCA and WCAG), token naming |
| `typography` | Typeface pairing, type scales, line-height, measure, wrapping, truncation, OpenType |
| `layout` | Structure, grouping, alignment, spacing, breakpoints, progressive disclosure, RTL |
| `interface` | Routes a screen through all four domains above and returns one ranked verdict |

Each domain skill owns its rules and hands off what it doesn't own — `colors` measures a contrast pair, `accessibility` decides whether it must pass. Every one ends in a findings table with severity, location, before/after, and a `Block` or `Approve` verdict.

### Motion

| Skill | For |
| --- | --- |
| `animate` | Build a web animation from scratch — gate, purpose, tool, properties, curve, interruption |
| `animate-expo` | The same for React Native and Expo — Reanimated, gestures, haptics, the UI thread |
| `apple-design` | Apple's physical motion translated to the web — springs, velocity handoff, rubber-banding, materials |
| `review-animations` | **manual** · Review motion against a strict craft bar. Approval is earned |
| `improve-animations` | Audit a codebase's motion and write self-contained plans another agent can execute |
| `find-animation-opportunities` | Find what should animate but doesn't — and reject everything that shouldn't |
| `animation-vocabulary` | "The bouncy thing when a popover opens" → *Pop in*. Names an effect so you can ask for it |

The motion skills share one bar, drawn from [Emil Kowalski's](https://emilkowal.ski/) design engineering work. They agree on the curves, the durations, and when the right answer is no animation at all.

### Building

| Skill | For |
| --- | --- |
| `prototype` | **manual** · Build several genuinely different versions behind a picker, flip through them live, promote the winner |
| `pick-ui-library` | **manual** · Curated picks for toasts, command menus, charts, drag and drop, virtualization, state |
| `write-swift` | Modern Swift — value types, Swift 6 concurrency, generics, ARC, Swift Testing |

## How to use them

Just describe what you want. The agent picks the skill.

> "Build the empty state for the projects list"
> → `layout` and `typography` load on their own

> "Make this drawer feel good"
> → `animate` runs the gate first, and will tell you not to animate it if that's the honest answer

Invoke a manual skill by name:

> `/skills:prototype` a pricing card
> `/skills:review-animations`
> `/skills:pick-ui-library` I need a command menu

Some skills take arguments. `improve-animations` accepts `quick`, `deep`, a category (`performance`, `easing`), `plan <description>`, `execute <plan>`, or `reconcile`.

## What these skills won't do

They stop rather than guess. `animate` produces zero lines of code when the thing shouldn't animate — a keyboard shortcut, anything seen a hundred times a day. `find-animation-opportunities` expects to reject most candidates. Review skills mark a check they couldn't run as `Not verified` instead of asserting a pass, and never claim coverage they didn't inspect.

That refusal is the point. An agent that says yes to everything is how interfaces end up over-animated and under-considered.

## Contributing

`CLAUDE.md` holds the conventions — structure, frontmatter, house voice, and the checks to run before you commit.

## License

MIT
