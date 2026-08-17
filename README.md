# GenLayer Prism

Production SVG spinner for GenLayer Portal loading states. The Strong Mark stays one complete, recognizable object while it gently tilts on the Y axis, reveals shallow prism depth, breathes slightly, and receives one restrained clipped highlight sweep.

## Files

```text
.
|-- README.md
|-- index.html
`-- assets/
    `-- genlayer-prism.svg
```

- `assets/genlayer-prism.svg` is the production asset.
- `index.html` is the local light/dark and size comparison showcase.
- `README.md` documents the production contract and integration options.

## Local preview

The showcase fetches the production SVG, so serve the project directory over HTTP rather than opening `index.html` directly:

```sh
python -m http.server 4173
```

Then open `http://localhost:4173/`.

## Usage

Use the asset at its native aspect ratio and set the rendered box to one of the supported sizes:

```html
<img src="assets/genlayer-prism.svg" width="24" height="23" alt="">
```

For explicit light/dark and 16 px control, inline the SVG and set attributes on the root SVG:

```html
<svg data-theme="dark" data-size="16" ...>
  <!-- contents of assets/genlayer-prism.svg -->
</svg>
```

The default theme is light (`#070707` front mark). `data-theme="dark"` uses a Photon white face with restrained Kinetic Cobalt depth. The asset supports 16, 24, 32, and 48 px rendering. For an external 16 px SVG, the internal media query automatically reduces the effect. For inline usage, set `data-size="16"`; depth, shading, and sweep are removed and the tilt range is reduced so the silhouette remains clean.

Set `data-paused="true"` on an inline SVG to pause both the prism motion and highlight sweep. Remove it or set it to `false` to resume.

## Behavior

The loop is 3.2 seconds. It eases from front-facing to a subtle positive Y tilt, returns crisp to front, then tilts slightly in the opposite direction before looping. It never separates, folds, or rotates the official facets independently. `prefers-reduced-motion: reduce` disables motion and secondary depth effects, leaving the complete front-facing mark.

The SVG is dependency-free and uses only inline geometry, CSS keyframes, gradients, a clip path, and a small drop shadow. No external fonts, scripts, network calls, particles, rings, or WebGL are required.