---
name: declaude
description: Strip the stock "Claude look" out of a UI file and restyle it to a chosen direction.
argument-hint: <file> [theme | dtk | variations]
disable-model-invocation: true
---

# /declaude

Target: `$ARGUMENTS` (a file path, optionally followed by a theme name from [THEMES.md](THEMES.md), `dtk`, or `variations`).

When `variations` was passed, follow [VARIATIONS.md](VARIATIONS.md) instead of the steps below: it shows one page of the target in every direction so the user can pick one.

The **Claude look** is the house style AI-generated UI falls into. Each element of it is a **tell**: a signal that gives away where the design came from. The job is to leave the target with **zero tells**, restyled to one deliberate **direction**, with its content and behaviour unchanged.

## 1. Fix the direction

Settle the direction before touching the file. First match wins:

1. **`dtk` was passed** → build the direction from [DTK.md](DTK.md): the far pole of every tell.
2. **A theme was passed** in the arguments → use it from [THEMES.md](THEMES.md).
3. **The project has its own brand doc** (`DESIGN_PRINCIPLES.md`, a design-system or brand file, a `tokens` file named in `CLAUDE.md`) → that doc is the direction. Add any default-look list it keeps to the tells below; anything the doc itself specifies (a brand typeface, a brand colour) is never a tell. If it leaves the concrete specifics open (typefaces, palette values, radius, line), propose two or three concrete realisations *inside* that direction and ask the user to pick.
4. **None of these** → read [THEMES.md](THEMES.md), pick the three themes that best suit the target's content and audience, and ask the user to choose with `AskUserQuestion`: one line on each theme's character and a short token preview.

Done when one direction is chosen and you can write down every field of it:

- **Character**: one line on what it should feel like.
- **Tokens**: background, ink, quiet text, line, one or two accents with what each means, radius, line weight.
- **Type**: display and body typefaces, weights, scale.
- **Areas**: how regions are bounded.
- **Status**: how meaning and state are marked.
- **Icons**: source and style.
- **Motion**: timing and character.
- **Voice**: how UI copy reads.

## 2. Audit every tell

Read the whole target, including inline styles, `<style>` blocks, linked local stylesheets, Tailwind classes, SVG, and the UI copy in markup and scripts. Record each hit as `line · tell · evidence`.

Check every tell in the list below. Done when each one has either hits listed or a "none" written against it.

| Tell | What to look for |
|---|---|
| T1 Warm paper + terracotta | cream/off-white/beige grounds (`#f6f5f1`, `#faf9f5`, `#f5f0e8`, `stone-50`, `amber-50`); muted orange, terracotta, clay or rust accents (`#c96442`, `#d97757`, `#c77700`, `orange-600`) |
| T2 Soft serif over rounded sans | Fraunces, Newsreader, Lora, Source Serif, Instrument Serif or `SOFT`/`opsz` axes for display; Nunito, Inter, DM Sans, Manrope, Plus Jakarta, system-ui for body. A crisp high-contrast display serif (Bodoni, Cormorant small caps) is not T2 |
| T3 Card soup | every region a rounded box: `border-radius` 8–24px or `rounded-lg…3xl` everywhere, 1px hairline borders in pale grey, `box-shadow` softer than 0.15 alpha, `shadow-sm/md` |
| T4 Calm SaaS rhythm | uniform padding and gaps repeated across unrelated elements; centred hero with headline + sub + two buttons; equal-weight grids of 2–4 tiles; a small uppercase letter-spaced eyebrow over each section |
| T5 Pill chips and tinted badges | `border-radius: 99px` pills; status shown as pale tint + same-hue text (`--good-soft` / `--good`); a rainbow categorical palette of stock hues (open-color, Tailwind 500s) |
| T6 Stock iconography | emoji used as icons; generic 1.5–2px rounded-cap line icons (Lucide, Heroicons, Feather style) in grey; icons in tinted rounded squares |
| T7 Ambient decoration | gradient blobs, mesh/radial glows, glassmorphism, sparkles; indigo/violet-to-blue gradients |
| T8 Low-contrast greys | secondary text, borders and placeholders in warm greys that drift toward or below WCAG AA |
| T9 Filler copy | upbeat or hype UI copy, exclamation marks, emoji in labels, "Let's…", "Ready to…?", "✨", "🚀", explanatory sub-lines restating the heading |
| T10 Polite motion | `ease-in-out` fades and 200ms lifts on hover, springy scale on buttons, wiggling icons |

A hit is a tell in context: one hairline rule is fine; hairline borders on every box is T3.

## 3. Rewrite

Work from the tokens outward:

1. Replace the token layer (`:root` variables, Tailwind theme, design tokens) with the direction's tokens.
2. Replace typefaces and type scale. Display and body each take the direction's faces; reading text stays a plain, highly legible face.
3. Re-bound the areas the way the direction bounds them (rules, grids, drawn borders, fields of colour, whitespace with a clear axis). Give the layout one primary axis and a deliberate, uneven rhythm.
4. Re-mark status and category the direction's way: shape, position, weight or label, with saturated colour reserved for meaning.
5. Swap icons for the direction's icon source; convert emoji-as-icon to real icons or plain labels.
6. Rewrite UI copy plain and short, in the direction's voice.
7. Restyle motion to the direction's character, keeping `prefers-reduced-motion` handling.

Throughout, keep any ID, class or attribute that a script or test reads; every other class is open to rewrite. Keep everything at WCAG 2.2 AA: text contrast, visible focus, no meaning by colour alone.

Edit in place when the file is tracked by git; otherwise write `<name>.declauded.<ext>` beside it.

Done when every audit hit from step 2 is resolved and each change traces to a direction token or rule.

## 4. Verify

1. Dispatch a subagent to re-run the full audit on the rewritten file. Give it only the file path and the tell table from step 2, not the direction or your change list, and have it return hits as `line · tell · evidence`. Fix each hit in step 3's way. Done when every tell reads "none", or a remaining hit carries a one-line reason the direction wants it.
2. Render it (built-in browser for HTML, the project's run skill for an app) and screenshot each view or state the file has. Name each thing that still reads as the Claude look as a whole, even when no single tell fires, and return to step 3 for it. Done when you can name none.
3. Check contrast of every text/background pair you introduced.

## 5. Report

Give the user: the direction used, a before/after table of tells (count per tell), the screenshots, and any hit you kept with its reason. For `dtk`, add each tell's pole as applied and every stop from [DTK.md](DTK.md) with its reason.
