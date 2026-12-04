# declaude

A [Claude Code](https://claude.com/claude-code) skill that strips the stock "Claude look" out of a UI file and restyles it to a deliberate direction.

AI-generated UI drifts toward one house style: warm cream backgrounds with terracotta accents, a soft serif over a rounded sans, every region a rounded card, pill badges, stock line icons, gradient glows, upbeat copy. `/declaude` audits a file for those tells, rewrites it to a chosen direction, and verifies the result, keeping content, behaviour and WCAG 2.2 AA intact.

## Install

declaude is a Claude Code plugin. In a Claude Code session, add its marketplace, then install it:

```
/plugin marketplace add random11235/declaude
```

```
/plugin install declaude@declaude
```

The skill then runs as `/declaude` (or `/declaude:declaude` if another command already uses that name).

To use it as a plain skill instead, clone the repo and link the skill folder into your personal skills:

```bash
git clone https://github.com/random11235/declaude.git
```

```bash
ln -s "$PWD/declaude/skills/declaude" ~/.claude/skills/declaude
```

Use one route or the other. With both, the skill loads twice.

## Use

```
/declaude <file> [theme | dtk | variations]
```

- `/declaude src/dashboard.html swiss` restyles to a named theme.
- `/declaude src/dashboard.html dtk` is the fun option: every tell is twisted. A pure blue accent on white, condensed caps, heavy rules instead of cards, inverted status blocks, `[sparkles]` where the emoji was, no motion, and deadpan copy. Content, behaviour and accessibility stay intact. See [DTK.md](skills/declaude/DTK.md).
- `/declaude src/dashboard.html variations` shows the top page of the file in all eight styles, with a contact sheet to compare them. The file itself is left alone; pick a style, then run `/declaude <file> <style>` on the whole file. Output goes to `<name>.variations/`.
- `/declaude src/dashboard.html` uses the project's brand doc if it has one (`DESIGN_PRINCIPLES.md`, a design-system or tokens file); otherwise it suggests three themes that suit the content and asks you to pick.

Tracked files are edited in place; untracked files are written beside the original as `<name>.declauded.<ext>`.

## Examples

### Taskflow

`/declaude examples/taskflow.html dtk`: a task dashboard in the stock Claude look, before and after. The audit went from 53 tells to 6, and the 6 left are dtk's own `[rocket]`-style emoji names, kept on purpose.

| Before | After (`dtk`) |
|---|---|
| ![Taskflow before: cream background, terracotta button, soft serif headline, rounded cards, pastel pills, emoji icons](examples/taskflow.png) | ![Taskflow after dtk: black band with huge condensed TODAY., heavy rules, inverted status blocks, bracketed emoji names](examples/taskflow.declauded.png) |

Source: [taskflow.html](examples/taskflow.html) → [taskflow.declauded.html](examples/taskflow.declauded.html).

The same file in each theme from [THEMES.md](skills/declaude/THEMES.md), cropped to the top of the page.

![Taskflow in seven themes, left to right: swiss, editorial, blueprint, risograph, instrument, sketchbook, botanical-engraving](examples/taskflow.themes.png)

Open a page: [swiss](examples/taskflow.swiss.html) · [editorial](examples/taskflow.editorial.html) · [blueprint](examples/taskflow.blueprint.html) · [risograph](examples/taskflow.risograph.html) · [instrument](examples/taskflow.instrument.html) · [sketchbook](examples/taskflow.sketchbook.html) · [botanical-engraving](examples/taskflow.botanical-engraving.html).

### Notewell pricing

`/declaude examples/pricing.html dtk`: a three-plan pricing page with a monthly/yearly toggle and an FAQ. The audit went from 49 tells to 2, and the 2 left are the `[sparkles]` and `[red heart]` names, kept on purpose. The toggle and the FAQ still work.

| Before | After (`dtk`) |
|---|---|
| ![Notewell pricing before: cream background, violet-to-terracotta glow, centred soft serif headline, pill toggle, three equal rounded cards with emoji tiles, rounded FAQ boxes](examples/pricing.png) | ![Notewell pricing after dtk: black band with huge condensed PRICES., square toggle with filled and empty boxes, plans split by heavy rules with the Pro price twice the size, flat FAQ with plus marks](examples/pricing.declauded.png) |

Source: [pricing.html](examples/pricing.html) → [pricing.declauded.html](examples/pricing.declauded.html).

The same file in each theme. The toggle and the FAQ work in all seven.

![Notewell pricing in seven themes, left to right: swiss, editorial, blueprint, risograph, instrument, sketchbook, botanical-engraving](examples/pricing.themes.png)

Open a page: [swiss](examples/pricing.swiss.html) · [editorial](examples/pricing.editorial.html) · [blueprint](examples/pricing.blueprint.html) · [risograph](examples/pricing.risograph.html) · [instrument](examples/pricing.instrument.html) · [sketchbook](examples/pricing.sketchbook.html) · [botanical-engraving](examples/pricing.botanical-engraving.html).

## What it does

1. **Fix the direction**: settle tokens, type, how areas are bounded, status marking, icons, motion and voice.
2. **Audit every tell**: check the file against ten tells (T1–T10) and record each hit by line.
3. **Rewrite**: from the token layer outward, keeping any ID, class or attribute that scripts or tests read.
4. **Verify**: a fresh subagent re-audits the result, then the page is rendered and screenshotted for a whole-impression check, and new colour pairs are contrast-checked.
5. **Report**: the direction used, a before/after count per tell, screenshots, and any tell kept with its reason.

## Themes

Defined in [THEMES.md](skills/declaude/THEMES.md), each with concrete tokens and Google Fonts:

| Theme | Character | Suits |
|---|---|---|
| `swiss` | Grid, flush-left, one signal colour | Dashboards, tools, data |
| `editorial` | Broadsheet columns, rules, strong headline face | Reading-heavy pages, reports |
| `blueprint` | Technical drawing, line on a field, annotations | Planning, process, engineering tools |
| `risograph` | Two-ink print, flat spot colour, grain | Events, creative tools, young audiences |
| `instrument` | Dark control panel, dense readouts | Monitoring, power-user tools |
| `sketchbook` | Pen and pencil, hand-drawn lines | Learning, brainstorming, personal tools |
| `botanical-engraving` | 19th-century plate, fine hatched line | Reference, collections, heritage |

## License

[MIT](LICENSE)
