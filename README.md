# Damascus CSS

Tiling Damascus-steel CSS styles. I started this project to create masks that could be used for open-source programs like Jellyfin custom CSS styles for backgrounds. `index.html` showcases all of the patterns.

## Using a pattern

Each CSS file is standalone. The class name is exactly the filename without
`.css`:

```html
<link rel="stylesheet" href="css/damascus-diamondback-1.css">
<div class="damascus-diamondback-1">…</div>
```

So `damascus-fireball-3.css` uses `.damascus-fireball-3`, `damascus-flow.css` uses
`.damascus-flow`, and `damascus-waves.css` uses `.damascus-waves`.

Duplicate patterns use numbers instead of category prefixes. The numbers
follow the preview order: final, reference, forged, outline, first, then
starter. For example:

- `damascus-diamondback-1.css` → `.damascus-diamondback-1` (final)
- `damascus-diamondback-2.css` → `.damascus-diamondback-2` (reference)
- `damascus-diamondback-3.css` → `.damascus-diamondback-3` (forged)
- `damascus-diamondback-4.css` → `.damascus-diamondback-4` (outline)

## Shared defaults

Most patterns use the same basic settings stored in `css/damascus-defaults.css`:

```css
--line-color: #fff;
--line-opacity: .16;
--tile: 240px;
--grad: linear-gradient(135deg, #1d2633, #46586b 55%, #232a36);
```

```html
<link rel="stylesheet" href="css/damascus-defaults.css">
<link rel="stylesheet" href="css/damascus-diamondback-1.css">
```

The shared defaults file is optional. Each pattern already has fallback
values, so you can use one pattern file by itself without loading anything
else.


## Changing a pattern

You can override the variables on any element that uses a Damascus class:

```css
.my-header {
  --line-opacity: .1;
  --tile: 320px;
  --line-color: #ffe2b8;
  --grad: linear-gradient(#222, #654);
}
```

If you want the same changes across many patterns, edit
`css/damascus-defaults.css` and load it before the patterns. A pattern can
still have its own overrides. For example, the final diamondback has a
different line color and gradient from the shared defaults.

## A quick note on the files

The CSS files contain embedded mask images, so they do not need any extra
image files. Each pattern is meant to be easy to copy, load, and customize.
