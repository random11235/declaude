# dtk: the anti-tell direction

`dtk` is satire. It builds the direction by inverting the tells: each tell sits at one end of an axis, and `dtk` moves the design to the opposite end of every one. **Deadpan**: the page should read as a dry joke at the Claude look's expense, still a page someone could use.

## Poles

| Tell | Axis | Opposite pole | Realisation |
|---|---|---|---|
| T1 Warm paper + terracotta | warm, muted → cool, pure | neutral ground, one pure cool accent | `--bg #ffffff` · `--ink #000000` · `--accent #0000ff` (links, current). Dark ground: `#000000` · `#ffffff` · `#7a9aff` |
| T2 Soft serif over rounded sans | soft, bookish → hard, industrial | condensed grotesk display, squared-terminal body | display *Anton*, uppercase; body *IBM Plex Sans* 400/600; labels and figures *IBM Plex Mono* |
| T3 Card soup | contained, rounded → open, square | no boxes; regions cut by heavy rules and full-bleed bands | radius `0`; rules `2px` or `6px` solid ink; no shadows |
| T4 Calm SaaS rhythm | even, centred → asymmetric, scaled | flush-left, one dominant element per view, uneven spacing | spacing scale `4 · 8 · 32 · 96`; type scale ×2.5 between levels; sections open on the heading itself |
| T5 Pill chips and tinted badges | pale tint → solid inversion | status as an inverted block | `Late.` `Done.` in white on black; state marks `■ □ ◧` + label; categories by position or pattern |
| T6 Stock iconography | decorative glyph → text | words and typographic marks; a decorative emoji becomes its name in brackets | `[sparkles]` `[rocket]`; an icon-only control keeps an `aria-label` naming its action; `→ × + ✓` set in the body face |
| T7 Ambient decoration | atmosphere → flat | flat solid colour only | two colours plus the accent; every pixel is ink, ground or accent |
| T8 Low-contrast greys | faint → full strength | all text at 7:1 or more | hierarchy by size and weight; borders and focus in ink |
| T9 Filler copy | chirpy → deadpan | terse and dry, with the occasional wry aside | "Let's get started!" → "Start." · "Saved! 🎉" → "Saved." · "Oops, something went wrong" → "That didn't work. Try again." · empty state → "Nothing here yet. Shocking." |
| T10 Polite motion | eased, springy → instant | state changes at once | no transitions; focus is a `3px` ink outline offset `2px` |

## Voice

Deadpan, aimed at the Claude look and the software: a raised eyebrow, not a sneer. At most one wry aside per view; everything else is plain. Every label still says what the control does, and every message still says what happened and what to do next.

## Direction fields

- **Character**: stark, deadpan.
- **Tokens**: T1, T3, T8.
- **Type**: T2, with T4's scale.
- **Areas**: T3 and T4.
- **Status**: T5.
- **Icons**: T6.
- **Motion**: T10.
- **Voice**: T9 and the Voice section above.

Start from the realisations. Swap a value when the target's content calls for a different point on the same pole, and keep the pole.

## Stops

A **stop** is a tell held short of its pole. Stop only where the pole would break content meaning, behaviour or WCAG 2.2 AA, at the nearest point that holds them, and record each stop with its reason for the report.
