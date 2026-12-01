# Solid Color 3D Print

Current version: **v002.0** — `solid-color-3dprint.html` (the version is shown in the app header and in the history below; the file name no longer changes)

**Use it online:** <https://droogia.github.io/solid-color-3dprint/> (`index.html` opens the
current version), or download the HTML file and open it locally.

A single, self-contained HTML page that turns a stylized 2, 3 or 4 colour image into a
layered relief ready to print on a Bambu Lab H2S with an AMS. Nothing to install: open the
file in Chrome, Edge or Firefox. It works offline.

## How the model is built

The colours are stacked. Each layer also covers every area of the layers above it, so every
printed layer uses only one filament:

| Layer | Example colour | Thickness | Covers |
|---|---|---|---|
| 1 (base) | red | 1.6 mm | the whole plate, including the frame |
| 2 | black | 0.6 mm | black + white areas |
| 3 (top) | white | 0.6 mm | white areas |

Number of filament changes = number of colours − 1. There's no colour swapping within a layer,
so very little filament is wasted on purging.

## Usage

1. Drop an image or an **SVG** on the **Image & crop** pane (or click *Open…*, or paste with
   Ctrl+V; pasting SVG text works too). SVGs are rendered at about 4000 px on the long side.
   **Flat-colour pictures** (SVGs, logos, flat PNGs: at most 5 colours covering ≥ 95 % of the
   image) are recognised: their exact colours are used and the number of colours is set
   automatically. **Transparent areas** are a colour of their own ("transparent", shown as white):
   the suggested order puts it at the bottom, so with *cut-out* it isn't printed.
2. Frame the image: mouse wheel = zoom, drag = move. *Fit* / *Fill* / ⟲ ⟳ / *Negative*
   (inverts the image colours) are also there.
   The green rectangle is the printable picture area (plate minus frame).
3. Pick the **number of colours** (2–5, background included). They are detected automatically; fix any of them with 🎯
   (click the image to pick a colour from it) or *Edit the image colour…* in the colour square's menu. Each layer's **threshold**
   slider refines the conversion: right gives that colour more pixels, left fewer
   (▼ ▲ = ∓1, Shift+click = ∓10, double-click the slider = 0).
4. The order is suggested automatically (*Suggest order* redoes it): the background colour at the
   bottom, the **outline colour right above it** (its underlayer then merges with the outlines
   around the other colours, so their walls show no stripes), the others by area. Change it with ▲ ▼, or drag a colour square onto another layer (top of the list = top layer;
   a click on the square opens the filament menu), set each **thickness**
   (snapped to the layer height) and the **filament number** it prints with.
5. Choose the **filament** of each layer: click its colour square and pick one of *My filaments*,
   or press **Match my filaments** to give every layer the closest one. The filament colour is
   used for the preview and the file names; the image colour (bottom strip of the square) still
   decides which pixels go to the layer, so picking a filament never changes the shapes.
   *My filaments* is your own list of spools (colour, name, optional Studio filament number,
   which then also sets “print with”); it's saved in the browser.
6. Check the **Preview**. It shows what will actually be printed, after clean-up.
   To fix the colour map by hand, use the **✎ Brush** (or press B): pick a colour (or *Erase*
   to go back to the automatic colours) and paint on the preview. Size in mm, `[` `]` change it,
   Ctrl+Z / Ctrl+Y undo / redo, **Shift+click** draws a straight line from the end of the previous
   stroke, *Clear edits* removes them all. Edits are stored on the image
   itself, so they survive re-framing, resizing, rotating and a new colour detection.
7. **Save project** keeps everything (image, crop, colours, filaments, brush edits, all settings) in one
   `.scp.json` file; open it again with **Load project** or by dropping it on the page.
8. **Export 3MF**, or *Export STLs (zip)* as a fallback.

### Bambu Studio

* **3MF**: one object with one part per layer, each part already set to its filament number.
  Studio says *"The 3mf is not from Bambu Lab, load geometry data and color data only"*: that's
  expected (see Technical notes). Studio adds any filaments the parts use that the project
  doesn't have yet.
  * Easiest: in Studio first do **Sync filaments from AMS**, then choose in the app the filament
    number of the slot holding each colour, then import the 3MF. Everything is already matched.
  * Otherwise: import, then set the colour/type of the filaments Studio added, or change each
    part's filament in the object list.
* **STL zip**: one STL per layer, named `…_L<layer>_F<filament>_<colour>.stl`. **Drag all of them
  onto the Studio window together** and answer **Yes** to *"Load these files as a single object
  with multiple parts?"* (Studio only asks when the files are dropped together). If they already
  came in as separate objects: select them all → right-click → **Assemble**. Then set each part's
  filament.

Tip: put dark colours on top. A thin light layer over a dark one lets the dark colour show
through, while black hides anything underneath even at 2–3 layers.

## Settings

| Setting | Meaning |
|---|---|
| Width / Height | plate size in mm (default 200 × 150, max 340 × 320 or 320 × 340: a plate taller than 320 is turned 90° on the H2S bed); *Swap* exchanges them, *Lock aspect ratio* keeps the ratio when one is changed |
| Corner radius | rounded corners of the plate |
| Frame width | border around the picture, in the base colour |
| Frame raised to | make the border as tall as a chosen layer (a raised frame) |
| Nozzle | 0.2 / 0.4 / 0.6 / 0.8 mm: sets the available layer heights and the min feature / gap widths |
| Layer height | use the same layer height in Bambu Studio |
| First layer | Studio's *Initial layer height*. The base is rounded to first layer + whole layers and every other layer to whole layers, so each colour change falls on a real layer boundary |
| Build | *stacked*: the relief described above; filament changes = colours − 1, but where a colour stands next to a lower area its wall shows stripes of the colours underneath. *columns*: same relief and heights, but every colour is a solid column of its own filament standing on the base, so all walls are single-coloured; several colours share the same layers, so there are many more filament changes (the summary estimates them). *face-down*: the picture is printed flat on the build plate, **mirrored**, with all colours in the first *Face depth* mm and a one-colour backing (the bottom colour of the list) on top. The face gets the plate's finish and has no walls; about (colours − 1) × face layers filament changes. In face-down the base row's thickness is the backing thickness; frame raising doesn't apply. Undercut is for *stacked* only |
| Face depth | face-down only: thickness of the coloured face (first layer + whole layers); 0.6 mm hides what's behind for most colours, very light ones may need 0.8 |
| Tiles | split a picture larger than the bed into *across × down* tiles (plate background only). Each tile is a separate object in the 3MF. The tiles are joined with **pins cut from 1.75 mm filament, 11 mm long**, glued into square 2.1 mm holes in the tile edges (every ~50 mm along each seam); the base is raised to at least 3.8 mm for them. With tiles the plate can be up to 340 mm per tile across and down; big plates get a lower resolution automatically |
| Hanging | pockets in the back: *keyhole* (1, 2 or 4; screw head up to Ø 9 mm and 2.4 mm tall, shank up to 4.5 mm; base raised to 4.2 mm) or *magnets* (1, 2 or 4, with their Ø and thickness; base raised to magnet thickness + 1 mm). *From the edge* places them. Pockets that don't fit completely inside one tile or inside a cut-out shape are left out (the status bar says so). Face-down prints get them in the top of the backing |
| Outline | draws a band of one of the picture's colours along every border between two other colours (comic-book look; also hides small gaps). *Outline width* in mm |
| Background | *plate*: the bottom colour is a full plate (with corner radius and frame). *cut-out*: the bottom colour of the list is the image background and is **not printed**; the print is the shape of the other colours, and the first printed colour becomes the base. 2 colours + cut-out = a one-colour shape |
| Undercut hidden layers | optional: pulls back the hidden part of each lower layer from the walls by *Undercut* mm, so the colour above overhangs slightly and hides the coloured stripes of the layers below it (mostly seen from above; the deeper the stack, the less it hides). Lines narrower than 2 × undercut + *Min support width* keep their full support |
| Resolution | internal raster in px/mm (8 is plenty for a 0.4 mm nozzle) |
| Despeckle passes | 3×3 majority filter against JPEG noise and lone pixels |
| Min feature width | thinner details are removed (unprintable with a 0.4 nozzle) |
| Min gap width | narrower gaps are closed |
| Min island / hole | smaller specks and holes are removed |
| Edge smoothing | blur before tracing the outlines (smooth instead of stair-stepped edges) |
| Contour tolerance | outline simplification; lower = more triangles |

## Technical notes

* Pipeline: crop → k-means colour quantization → rank map → per-layer masks → morphological
  clean-up (opening/closing, island removal) → nesting enforced → Gaussian smoothing →
  marching squares → Douglas-Peucker → earcut triangulation → extrusion.
* The meshes are watertight and consistently wound, one closed solid per colour.
* The 3MF uses the **PrusaSlicer** flavour: one object in `3D/3dmodel.model`, split into parts
  by triangle range in `Metadata/Slic3r_PE_model.config`, each part with its `extruder`.
  Bambu Studio's native project layout (used in v001.0) needs a full
  `Metadata/project_settings.config` (printer, process and filament presets). Without it Studio
  treats the file as "generated by old Bambu Studio": it keeps the parts' filament numbers but
  doesn't add the missing filaments, so everything ends up on filament 1. Studio's PrusaSlicer
  importer does add them. The same file also opens in PrusaSlicer and OrcaSlicer.
* The earcut triangulation is a port of [mapbox/earcut](https://github.com/mapbox/earcut) (ISC licence).

## Performance

The heavy part (cleaning and smoothing every colour layer) runs in background Web Workers, one
colour per CPU core, so the page stays responsive; a newer change cancels the work still running
for an older one. Changing only thicknesses, first layer, face depth, build mode or filaments
doesn't recompute the shapes at all. If the browser can't start workers the same code runs in
the page. The biggest lever left is **Resolution**: 6 px/mm instead of 8 is about 1.8× faster and
still finer than a 0.4 mm nozzle can print.

## Version history

* **v002.0** (2026-12-01): save / load project; tiling with 1.75 mm filament pins (multi-object 3MF, plates up to 4 × 4 tiles); keyhole or magnet pockets in the back (base raised automatically); outline stroke; Shift+click straight brush lines.

* **v001.9** (2026-12-01): SVG import (file, drop or pasted text, rendered at high resolution, mm/cm/in/pt sizes understood); exact colours for flat-colour images; transparency is a colour of its own instead of white.

* **v001.8** (2026-12-01): *columns* build mode (single-colour walls); processing split into cached stages with the heavy per-colour work in parallel Web Workers; faster blur; thickness / mode changes no longer recompute the shapes.

* **v001.7** (2026-12-01): brush editing of the colour map (paint / erase, size, undo / redo, clear); face-down print mode (flat mirrored face on the plate + backing); outline detection ignores anti-aliasing fringes.

* **v001.6** (2026-12-01): first layer height (colour changes on real layer boundaries); suggested order (outline colour right above the base), also applied on detection; background *cut-out* (not printed) for shapes without a plate, including one-colour prints; up to 5 colours; optional undercut of hidden layers.

* **v001.5** (2026-11-30): plate up to 340 × 320 / 320 × 340 (turned 90° on the bed when taller than 320); colour squares can be dragged to reorder the layers; *My filaments* palette with a filament menu per layer and *Match my filaments*.

* **v001.4** (2026-11-30): wider settings column; no horizontal scroll bar, nothing hidden under the vertical one.

* **v001.3** (2026-11-30): ▼ ▲ step buttons on the threshold slider.
* **v001.2** (2026-11-30): Swap button and aspect-ratio lock for the plate size; nozzle
  diameter (0.2–0.8) with matching layer heights; threshold slider per layer; Negative button
  for the source image; the layer list no longer shrinks for a moment when reordering.
* **v001.1** (2026-11-29): 3MF export rewritten in the PrusaSlicer flavour, so Bambu Studio
  keeps one filament per part and adds the missing filaments (v001.0 loaded as a single colour).
  Filament number selectable per layer. STL names carry layer and filament number.
  `index.html` for GitHub Pages.
* **v001.0** (2026-11-28): first release. Drag & drop / paste, zoom / crop / rotate,
  2–4 colours with auto-detection and eyedropper, layer order and thickness, frame and
  rounded corners, clean-up, shaded preview, 3MF export with filament assignment, STL zip export.
