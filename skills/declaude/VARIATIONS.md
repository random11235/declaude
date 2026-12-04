# Variations

A **variation** is one page or less of the target, restyled to one direction. Variations mode makes eight of them, one per direction: the seven themes in [THEMES.md](THEMES.md) and `dtk` from [DTK.md](DTK.md), plus a **contact sheet** that shows all eight side by side so the user can pick one. The target itself is never edited.

## 1. Cut the page

Render the target at 1280px wide. A **page** is the top 1280×1810 CSS px of it (A4 proportions). Choose the last section boundary that falls inside the page; everything below it is dropped, never squeezed or scaled to fit. Keep at least the header and the first full section.

Variations are standalone HTML. For an HTML target, start from a copy of it. For a component or app, save the rendered first view as static HTML and start from that, and say so in the report.

Done when one source page is written to `<name>.variations/source.html`, with its interactive parts (toggles, tabs, disclosure) still working, and renders at or under 1810px tall.

## 2. Restyle in parallel

Dispatch one subagent per direction, all eight at once. Give each:

- the path to `source.html` and the output path `<name>.variations/<direction>.html`;
- its direction's section of [THEMES.md](THEMES.md), or the whole of [DTK.md](DTK.md) for `dtk`;
- step 3 of [SKILL.md](SKILL.md), with the tell table from step 2;
- the page limit: the result renders at 1280px wide and at most 1810px tall, with the same content as the source page.

Each returns its file path and any tell it kept with its reason.

Done when all eight files exist.

## 3. Check every variation

Render each at 1280px wide, measure where its content ends, and screenshot it at that height (never more than 1810) to `<name>.variations/<direction>.png`. For each, confirm:

- it fits the page: content ends at or under 1810px, nothing cut off mid-section;
- it has every heading, item and control of the source page, and the controls still work: click each one and confirm the state the script sets;
- it reads as its direction at a glance, and two variations never look alike;
- the text and background pairs it introduced pass WCAG 2.2 AA.

Fix a failing variation yourself or send it back to a subagent with the failure. Done when all eight pass.

## 4. Build the contact sheet

Write `<name>.variations/index.html`: the eight screenshots in a 4×2 grid, each with the direction name, its one-line character from THEMES.md or DTK.md, and a link to its HTML. Size every frame to the tallest variation (1280 wide by its height), top-aligned, so the frames match and none is mostly empty. Render it to `<name>.variations/contact-sheet.png` at 2x, tall enough that every caption shows.

## 5. Report

Show the user the contact sheet and list the eight files. Name the two directions that best suit the target's content, each with a one-line reason, and give the command that applies one to the whole file: `/declaude <file> <direction>`.
