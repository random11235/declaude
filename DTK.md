# dtk: the anti-tell direction

`dtk` builds the direction by inverting the tells. Each tell sits at one end of an axis; `dtk` pushes the design to the **far pole** of every axis, as far as content, behaviour and WCAG 2.2 AA allow. The tells are the brief.

## Poles

| Tell | Axis | Far pole | Default realisation |
|---|---|---|---|
| T1 Warm paper + terracotta | warm, muted → cool, saturated | neutral ground, one pure cool accent | `--bg #ffffff` · `--ink #000000` · `--accent #0000ff` (links, current) |
| T2 Soft serif over rounded sans | soft, bookish → hard, industrial | condensed grotesk display, squared-terminal body | display *Anton*; body *IBM Plex Sans* 400/600; labels and figures *IBM Plex Mono* |
| T3 Card soup | contained, rounded → open, square | no boxes; regions cut by heavy rules and full-bleed fields | radius `0`; rules `2px` or `6px` solid ink; no shadows |
| T4 Calm SaaS rhythm | even, centred → asymmetric, scaled | flush-left, one dominant element per view, jumpy spacing | spacing scale `4 · 8 · 32 · 96`; type scale ×2.5 between levels; sections open on the heading itself |
| T5 Pill chips and tinted badges | pale tint → solid inversion | status as an inverted block or a plain label with a mark | black fill + white text for attention; `■ □ ◧` + label for state; categories by pattern or position |
| T6 Stock iconography | decorative glyph → text | words and typographic marks | labels; `→ × + ✓` set in the body face |
| T7 Ambient decoration | atmosphere → flat | flat solid colour only | two colours plus the accent; every pixel is ink, ground or accent |
| T8 Low-contrast greys | faint → full strength | all text at 7:1 or more | hierarchy by size and weight; borders and focus in ink |
| T9 Filler copy | chatty, upbeat → terse, factual | nouns and imperatives | "Save." "3 overdue." "Export CSV"; headings carry the meaning alone |
| T10 Polite motion | eased, springy → instant | state changes at once | no transitions; focus is a `3px` ink outline offset `2px` |

## Direction fields

- **Character**: stark. Every choice is the far pole of a tell.
- **Tokens**: T1, T3, T8.
- **Type**: T2, with T4's scale.
- **Areas**: T3 and T4.
- **Status**: T5.
- **Icons**: T6.
- **Motion**: T10.
- **Voice**: T9.

Start from the default realisations. Swap a value when the target's content calls for a different point on the same pole (a dark ground of `#000000` with `#ffffff` ink and a `#7a9aff` accent for a monitoring view, say), and keep the pole.

## Stops

A **stop** is a tell held short of its pole. Stop only where the pole would break content, behaviour or AA, at the nearest point that holds them, and record each stop with its reason for the report.
