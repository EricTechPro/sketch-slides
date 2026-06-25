---
name: sketch-slides
description: Build an Excalidraw-style (hand-drawn) HTML slide deck that runs in the browser — dark/light toggle, top progress bar, sketch icons, image slides, and inline editing with no AI. Use when the user wants sketch / hand-drawn slides, an "excalidraw-style deck", a browser slide deck built from talking points or from images they hand you per slide, or says "/sketch-slides", "make sketch slides", "turn these points into a hand-drawn deck", or gives you images and tells you which slide each goes on. Can also find images online (via image search) and drop them into slides.
---

# sketch-slides

Generate a self-contained, Excalidraw-style HTML slide deck. One file, zero
build, no dependencies except a hand-drawn font (with a fallback). The deck has
a top progress bar, prev/next + slider nav, dark/light toggle, sketch icons,
image slides, and an inline editor so the user can tweak any slide without AI.

## What the user gets

A folder they can open by double-clicking `index.html`:

- `← / →` (or on-screen arrows / slider) to move; progress bar fills as they go
- `☾ / ☀` to flip dark / light (exact Excalidraw palette)
- `✎ edit` (or `E`) → click any text and type; click a column icon to cycle
  icons; click an image to swap it; add/remove slides & columns; export/import JSON

## How to generate a deck

1. **Copy the template.** Copy this skill's `index.html` and `demo.svg` into a
   new folder (e.g. `<topic>-deck/`). Everything lives in that one HTML file.
2. **Replace the deck data.** In the copy, replace everything between
   `/* DECK:START */` and `/* DECK:END */` (the `DEFAULT_DECK` array) with the
   user's slides. Do not touch anything else.
3. **Open it** to verify (`open index.html`), then hand the user the path.

Each slide is a plain object. Fields render in this fixed order — include only
the ones you need:

```js
{
  layout:   "title" | "callout" | "columns" | "image",  // metadata / label
  kicker:   "SMALL CAPS LABEL",                          // tracked-out, blue
  title:    "Big <span class='b'>headline</span>",       // required
  subtitle: "supporting line",
  image:    "thumb.png",          // relative path or URL → rendered as <img>
  callout:  "boxed sentence",     // sketchy bordered box
  cols: [                          // icon columns row
    { icon: "check", ic: "ic-green", heading: "Heading", text: "Body." },
  ],
  footnote: "small dim line at the bottom",
}
```

**Inline emphasis spans** (use inside any text field): `<span class='b'>blue</span>`,
`'g'` green, `'r'` red.

**Icons** (`icon:`): `lock · download · laptopX · server · arrow · check · bulb ·
gear · pencil · none`. **Icon colors** (`ic:`): `ic-blue · ic-green · ic-red · ic-ink`.

**Layouts** are just labels for the editor dropdown — the renderer draws
whatever fields are present, so a slide with an `image` field shows an image
regardless of `layout`.

## Working from images the user hands you

This is the common path. The user drops image files in a folder (or names them)
and says "slide 2 = hook.png, slide 4 = chart.png". For each:

1. Put the image file in the deck folder (next to `index.html`).
2. Add `image: "hook.png"` to that slide object (relative path).

Keep titles/kickers/footnotes as text around the image.

## Finding images online

If the user wants you to *source* images for a slide, use image search and
download into the deck folder:

1. **Search** with Firecrawl image search (`firecrawl_search` with the images
   source) or a web image search for the slide's topic.
2. **Download** a chosen image into the deck folder:
   `curl -L -o slideN.jpg "<url>"`.
3. **Wire it** in: `image: "slideN.jpg"`.

Notes:
- Prefer clearly reusable sources (Unsplash, Wikimedia, the brand's own site).
  Flag licensing to the user for anything that looks copyrighted — don't ship
  someone's watermarked stock into a public deck without saying so.
- Verify the file downloaded and is a real image before wiring it in.
- For diagram-style visuals, the built-in sketch icons + columns often beat a
  random photo — suggest that when it fits.

## Conventions

- Keep it one self-contained `index.html` — don't add a build step or deps.
- Titles short; one idea per slide. Use the callout box for the one line that
  matters, columns for 2–3 parallel points.
- Don't bake user-specific absolute paths into the deck — use relative image
  paths so the folder is portable.
