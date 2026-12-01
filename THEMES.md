# Themes

Directions far from the Claude look, each concrete enough to rewrite against. Every one keeps body text plain and legible and clears WCAG 2.2 AA with the values given. Fonts are on Google Fonts. Pick by fit to the content and audience; when offering three, make them contrast with each other.

Each theme fills the direction fields defined in step 1 of [SKILL.md](SKILL.md), plus **Suits** (what it fits).

---

## swiss

**Character:** International Typographic Style. Grid, flush-left, ruthless hierarchy, one signal colour.
**Tokens:** `--bg #ffffff` · `--ink #000000` · `--quiet #4a4a4a` · `--rule #000000` · `--signal #e30613` (current / attention only) · radius `0`.
**Type:** display *Archivo* 800, tight tracking, very large size jumps (×2 or more between levels); body *Archivo* 400; figures *IBM Plex Mono*.
**Areas:** a visible 12-column grid; regions separated by 1px or 4px black rules and by alignment, never boxes. Headings hang in the left columns, content in the right.
**Status:** weight, position and a red bar or square; text label always present.
**Icons:** almost none: arrows and plain glyphs (→ ×) set in the type.
**Motion:** none beyond instant state changes; a 120ms linear slide at most.
**Voice:** terse nouns. "Due Friday." "3 left."
**Suits:** dashboards, tools, data, anything that should feel authoritative.

## editorial

**Character:** a broadsheet. Columns, rules, a strong headline face, captions.
**Tokens:** `--bg #fdfdfc` · `--ink #111111` · `--quiet #555555` · `--rule #111111` · `--accent #1f3fbf` (links, current) · `--alert #b3001b` · radius `0`.
**Type:** display *Bodoni Moda* 700 at large sizes, italic for kickers; body *Source Sans 3* 400; small caps for labels.
**Areas:** multi-column flow with column rules; double rule under the masthead; sections opened by a heading and a hairline, content running on.
**Status:** kicker labels in small caps ("OVERDUE", "NEW") in the alert colour; drop caps or numerals for sequence.
**Icons:** none; typographic ornaments (§ ¶ ■) where a marker is needed.
**Motion:** none.
**Voice:** headline-and-standfirst. Factual, no exclamation.
**Suits:** reading-heavy pages, reports, content hubs.

## blueprint

**Character:** a technical drawing. Line on a field, dimension marks, annotations.
**Tokens:** `--bg #0b2a4a` · `--ink #eaf2ff` · `--quiet #9db8d9` · `--line #eaf2ff` · `--accent #ffd23f` (current / attention) · `--done #7ee0a1` · radius `0`.
**Type:** display *Space Mono* 700 uppercase; body *IBM Plex Sans* 400; labels *Space Mono* 400.
**Areas:** 1px line boxes with corner ticks, a faint 24px grid on the field, dimension lines and callout leaders linking labels to things.
**Status:** filled vs outlined shapes, hatching for in-progress, the yellow accent for the one thing that matters now.
**Icons:** drawn in the same 1px square-cap line; geometric.
**Motion:** lines draw on (stroke-dashoffset), linear.
**Voice:** annotations. "Step 2 of 5." "Review by 14 Mar."
**Suits:** planning, process, builders, engineering-flavoured tools.

## risograph

**Character:** two-ink print. Flat spot colours, overprint, grain, chunky grotesk.
**Tokens:** `--bg #ffffff` · `--ink #1a1a6e` (riso blue) · `--spot #ff48b0` (fluorescent pink, meaning only; fills and large shapes, never small text on white: 3.1:1) · `--overprint #6b2a8f` · `--quiet #3d3d7a` · radius `0` or a full circle, nothing between.
**Type:** display *Bricolage Grotesque* 800 condensed; body *Work Sans* 400.
**Areas:** big flat blocks of ink with knocked-out text; offset duplicate shapes (2–3px misregistration) for emphasis; SVG grain overlay at low opacity.
**Status:** the pink spot and a shape change (circle = done, half-fill = in progress); label always present.
**Icons:** bold filled pictograms in one ink, slightly offset second ink.
**Motion:** stepped (`steps()`) or none; print doesn't glide.
**Voice:** short, a bit of attitude, still plain.
**Suits:** young audiences, events, creative tools, anything that should feel made.

## instrument

**Character:** a dark control panel. Dense, precise, everything aligned to readouts.
**Tokens:** `--bg #0d0f0e` · `--panel #161a18` · `--ink #e6ede9` · `--quiet #8fa39a` · `--line #2b332f` (panel dividers only) · `--control #5f6f67` (input and button borders) · `--amber #ffb000` (attention) · `--live #39ff88` (current / ok) · radius `2px`.
**Type:** display and labels *JetBrains Mono* 600 uppercase; body *IBM Plex Sans* 400; tabular figures everywhere.
**Areas:** tight panels on a 4px grid with 1px lines, label strips across the top of each; no shadows, no gaps wider than 16px.
**Status:** indicator lamps (filled dot + text), segmented bars, amber for attention.
**Icons:** small square glyphs, monoline, 1.5px square caps.
**Motion:** instant, or a fast linear tick; numbers count, nothing floats.
**Voice:** readouts. "QUEUE 3 · NEXT 14:00."
**Suits:** monitoring, power-user tools, data-dense views.

## sketchbook

**Character:** pen and pencil on plain paper. Wobbly line, annotation, real hand.
**Tokens:** `--bg #ffffff` · `--ink #1b1b1b` · `--pencil #5c5c5c` · `--marker #ffe14d` (highlighter, current only) · `--red-pen #c8102e` (attention) · radius: drawn, not set.
**Type:** display *Caveat Brush* or *Patrick Hand* for short labels only; body *Atkinson Hyperlegible* 400.
**Areas:** hand-drawn SVG borders (rough.js style), underlines and brackets in place of boxes, arrows linking related things.
**Status:** highlighter swipe, circled items, red-pen ticks; text label always present.
**Icons:** drawn in the same pen; deliberately imperfect.
**Motion:** lines draw on, slightly irregular timing; nothing bounces.
**Voice:** marginal notes. Short, human, no hype.
**Suits:** learning, planning, brainstorming, anything personal.

## botanical-engraving

**Character:** a 19th-century plate. Fine hatched line, captions, numbered specimens.
**Tokens:** `--bg #ffffff` · `--ink #14211a` · `--quiet #3f4f46` · `--line #14211a` · `--accent #8a1538` (oxblood: current / attention) · `--done #2d5a3d` · radius `0`.
**Type:** display *Cormorant Garamond* 600 small caps (crisp, not soft); body *Public Sans* 400; numerals oldstyle in captions.
**Areas:** fine double-rule frames, plates with numbered captions, Latin-style labels set small beneath figures.
**Status:** numbered figures and hatched fills; oxblood for the one current item.
**Icons:** engraved-line illustrations; controls stay conventional glyphs in the same fine line.
**Motion:** slow crossfades only.
**Voice:** caption-like. "Fig. 3 — Cell division, revised 2 days ago."
**Suits:** reference, collections, natural-science or heritage subjects.
