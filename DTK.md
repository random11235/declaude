# dtk: the anti-tell direction

`dtk` is satire. It builds the direction by inverting the tells: each tell sits at one end of an axis, and `dtk` drives the design off the far end of every one. **Brutalist** and **unimpressed**: the page should look like it has seen the Claude look and wants nothing to do with it. Taste is optional; overshoot rather than land tasteful.

## Poles

| Tell | Axis | Far pole | Realisation |
|---|---|---|---|
| T1 Warm paper + terracotta | warm, muted → cold, pure | pure RGB on pure white or pure black | `--bg #ffffff` · `--ink #000000` · `--accent #0000ff` (links, current). Dark ground: `#000000` · `#ffffff` · `#7a9aff` |
| T2 Soft serif over rounded sans | soft, bookish → loud, industrial | condensed grotesk shouting in caps | display *Anton*, uppercase, set huge; body *IBM Plex Sans* 400/700; labels and figures *IBM Plex Mono* |
| T3 Card soup | contained, rounded → slabbed, square | no boxes, ever; regions are slabs of ink and brutal rules | radius `0`; rules `6px` or `12px` solid ink; full-bleed black bands with white text; no shadows |
| T4 Calm SaaS rhythm | even, centred → lopsided, domineering | flush-left, one element hogs each view, spacing lurches | spacing scale `4 · 8 · 48 · 160`; type scale ×3 between levels; the main heading takes the width it wants |
| T5 Pill chips and tinted badges | pale tint → full inversion | status as a black slab in caps | `LATE.` `DONE.` `NO.` in white on black; state marks `■ □ ◧` + label; categories by position or pattern |
| T6 Stock iconography | decorative glyph → the word itself | each icon or emoji replaced by its name in caps and brackets | `[ROCKET]` `[SPARKLES]` `[GEAR]`; an icon-only control keeps an `aria-label` naming its action; arrows survive as `→`, set in the body face |
| T7 Ambient decoration | atmosphere → flat | flat ink; where decoration was, an empty slab or nothing | two colours plus the accent; every pixel is ink, ground or accent |
| T8 Low-contrast greys | faint → maximum | 21:1 everywhere: black on white or white on black | no grey anywhere; hierarchy by size, weight and caps |
| T9 Filler copy | chirpy → deadpan | terse, dry and mildly rude, like a tired print-shop sign | "Let's get started!" → "Start." · "Saved! 🎉" → "Saved. You're welcome." · "Oops, something went wrong" → "Broken. Not our fault. Probably." · empty state → "Nothing here. Obviously." |
| T10 Polite motion | eased, springy → none | state changes slam in | no transitions; hover inverts instantly; focus is a `4px` ink outline offset `3px` |

## Voice

The rudeness is aimed at the task, the software and the Claude look: deadpan, sardonic, put-upon. Every label still says exactly what the control does, and every message still says what happened and what to do next. Keep it clean: dry contempt, not swearing, and never about who the user is.

## Direction fields

- **Character**: brutalist, unimpressed.
- **Tokens**: T1, T3, T8.
- **Type**: T2, with T4's scale.
- **Areas**: T3 and T4.
- **Status**: T5.
- **Icons**: T6.
- **Motion**: T10.
- **Voice**: T9 and the Voice section above.

## Stops

A **stop** is a tell held short of its pole. Stop only where the pole would break content meaning, behaviour or WCAG 2.2 AA, at the nearest point that holds them, and record each stop with its reason for the report. Bad taste is never a reason to stop.
