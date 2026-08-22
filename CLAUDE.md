# Working in this repo

This repo contains agent skills — prose that instructs an agent, not application code. There is nothing to build, run, or test. The deliverable is judgment written down precisely enough that an agent applies it without taste of its own.

The audience is a product designer building with an agent. Every skill exists to stop the agent producing something plausible-but-wrong: the `ease-in` dropdown, the 2px-short hit area, the gray ramp that collapses in dark mode.

## Layout

```
skills/<name>/SKILL.md        the skill — always loaded when it triggers
skills/<name>/<topic>.md      supporting files — loaded only when linked to
```

`<name>` is kebab-case and **must match `name:` in the frontmatter exactly.** A mismatch means the skill never loads. This has broken before.

## Frontmatter

```yaml
---
name: colors                  # === directory name
description: Color systems for digital products. Use when creating or
  extending a palette… Triggers on color palette, contrast ratio, oklch…
---
```

`description` is the only thing an agent sees when deciding whether to load the skill, so it carries three parts: **what** the skill is, **Use when…** the situations, **Triggers on…** the concrete words a user would type. Keep it under 1024 characters. Current skills run 159–523.

Add `disable-model-invocation: true` for skills that should only run when invoked by name. Three use it today: `pick-ui-library`, `prototype`, `review-animations`.

No other keys.

## Progressive disclosure

SKILL.md holds principles and the decision path. Detail — value tables, recipes, per-topic depth — goes in supporting files linked with a relative markdown link.

SKILL.md loads in full every time the skill triggers, so its length is a recurring cost. `typography` is the pattern to copy: a 12K SKILL.md over six supporting files. `write-swift` (44K, no supporting files) is the counter-example; it is a known, accepted tradeoff, not a model to follow.

Every supporting file must be reachable from its SKILL.md. Nothing links across skill boundaries.

## Cross-references

Refer to another skill by its bare name in backticks: `` `accessibility` ``, `` `animate` ``. Never a prefix, never a path.

**Every referenced skill must exist.** A dangling reference is worse than silence — the agent hands the work off and it vanishes. The repo currently has none; keep it that way. If a skill needs to hand something off and no owner exists, drop the handoff rather than naming a skill you intend to write later.

Domain skills declare their boundaries near the top, so ownership is unambiguous and rules are never duplicated:

> Contrast requirements belong to `accessibility`.

If you hand something off, the owner must exist and must actually claim it.

## Shared values

Curves, durations, and spring configs are repeated verbatim across the motion skills so each stands alone. That is deliberate, and it means **a change to any of them is a change to all of them.** Grep before editing:

```bash
grep -rn 'cubic-bezier\|dampingRatio\|200–500ms' skills
```

Three curves are canon — `0.23, 1, 0.32, 1` (ease-out), `0.77, 0, 0.175, 1` (ease-in-out), `0.32, 0.72, 0, 1` (sheet). Don't introduce a fourth without a reason.

## Voice

Second person, imperative, opinionated. State the rule and the exact value; give the reason in one clause, not a paragraph.

- **Exact over approximate.** `cubic-bezier(0.23, 1, 0.32, 1)`, `24×24 CSS pixels`, `150–250ms` — never "a snappy curve" or "a comfortable size".
- **Tables for anything with more than three cases.** Decision tables and Never/Instead tables carry most of the load here.
- **Say when to stop.** The most valuable line in a skill is often the one that says don't build this. Keep those.
- **No hedging, no encouragement, no restating the request.**

Skills that review end with a severity ladder, a verification section, and a `Block` / `Approve` verdict — see any domain skill's `## Reporting`.

## Before you commit

```bash
# name matches directory
for f in skills/*/SKILL.md; do d=$(basename $(dirname $f)); n=$(awk -F': ' '/^name:/{print $2;exit}' $f); [ "$d" = "$n" ] || echo "MISMATCH $d"; done

# every markdown link resolves
for m in $(grep -rno '](\([A-Za-z0-9._/-]*\.md\)[^)]*)' skills); do s=${m%%:*}; t=$(echo "$m"|sed 's/.*](\([^)#]*\).*/\1/'); [ -f "$(dirname $s)/$t" ] || echo "BROKEN $s -> $t"; done

# skills handed work in a sentence must exist (a CSS keyword or two slips through — eyeball the list)
for r in $(grep -rho '`[a-z][a-z0-9-]*`' skills | tr -d '`' | sort -u); do
  grep -rqE "(belongs? to|use|run|invoke|point to|that is) \`$r\`" skills && [ ! -d "skills/$r" ] && echo "DANGLING $r"
done
```

Then read the diff as the agent will: does the rule state an exact value, name the situation it applies to, and say what to do instead?

## Open issues

Known and unfixed — don't be surprised by them, and fix them if you're nearby:

- The duration table says `Modals, drawers | 200–500ms` while the rule beside it says UI stays under 300ms — duplicated in 4 files. `animate-expo` resolves this correctly; the web skills haven't.
- Neither `RECIPES.md` mentions reduced motion, though both parent skills require it to ship with every animation. 26 recipes affected.
