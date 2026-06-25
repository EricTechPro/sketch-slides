# Sketch Slides

Hand-drawn **Excalidraw-style slide decks** that run in the browser. One HTML
file, zero build, no dependencies. Dark + light mode, a top progress bar, sketch
icons, image slides, and an inline editor so you can tweak any slide — no AI
needed.

![7-slide sample: title, callout, columns, and an image slide, in a hand-drawn dark theme]

## Quick start

```bash
git clone https://github.com/EricTechPro/sketch-slides.git
cd sketch-slides
open index.html        # or just double-click it
```

That's the whole thing — one file.

## Controls

| Action | How |
| --- | --- |
| Move between slides | `←` / `→`, the arrows, or the slider |
| Dark / light | `☾` / `☀` button |
| Edit mode | `✎ edit` button or press `E` |

## Editing — no AI

In edit mode:

- Click any **text** and type. Saves to your browser automatically.
- Click a column **icon** to cycle through the sketch icon set.
- Click an **image** to swap its URL / path.
- Toolbar: add / remove a slide, add / remove a column, change layout,
  **export** to `deck.json`, **import** a JSON deck, or **reset** to the sample.

Edits persist in `localStorage`. Export to JSON to keep a copy or move it
between machines.

## Slides are just data

Each slide is a plain object. Fields render in a fixed order — include only what
you need:

```js
{
  layout:   "columns",
  kicker:   "HOW IT WORKS",
  title:    "Slides are just <span class='b'>data</span>",
  image:    "diagram.png",        // relative path or URL
  callout:  "Each slide is a small object. The renderer draws it.",
  cols: [
    { icon: "check", ic: "ic-green", heading: "Pick a layout", text: "..." },
  ],
  footnote: "small dim line",
}
```

- **Emphasis spans:** `<span class='b'>blue</span>`, `'g'` green, `'r'` red.
- **Icons:** `lock · download · laptopX · server · arrow · check · bulb · gear · pencil`.
- **Icon colors:** `ic-blue · ic-green · ic-red · ic-ink`.
- **Layouts:** `title · callout · columns · image` — labels for the editor; the
  renderer draws whatever fields are present.

To author by hand, edit the `DEFAULT_DECK` array between `/* DECK:START */` and
`/* DECK:END */` in `index.html`.

## How it works

The hand-drawn look is an SVG `feTurbulence` + `feDisplacementMap` filter applied
to borders, underlines, and icons — so it scales and themes cleanly with **zero
canvas code**. Icons are inline SVG. The only external asset is the **Virgil**
font (hot-linked from excalidraw.com) with a Google **Caveat** fallback, so it
still looks hand-drawn offline.

## Use it as a skill

`SKILL.md` packages this as an agent skill: hand it talking points or images
("slide 2 = hook.png") and it generates the deck for you — copying the template,
swapping the deck data, and even sourcing images online when asked. Drop the
folder into your agent's skills directory to enable it.

## License

MIT.
