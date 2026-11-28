# Solid Color 3D Print

Current version: **v001.0** — `solid-color-3dprint-v001_0.html`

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

1. Drop an image on the **Image & crop** pane (or click *Open…*, or paste with Ctrl+V).
   Transparent pixels count as white.
2. Frame the image: mouse wheel = zoom, drag = move. *Fit* / *Fill* / ⟲ ⟳ are also there.
   The green rectangle is the printable picture area (plate minus frame).
3. Pick the **number of colours**. They are detected automatically; fix any of them with the
   colour box or with 🎯 (click the image to pick a colour from it).
4. Order the layers with ▲ ▼ (top of the list = top layer) and set each **thickness**
   (snapped to the layer height).
5. Check the **Preview**. It shows what will actually be printed, after clean-up.
6. **Export 3MF**, or *Export STLs (zip)* as a fallback.

### Bambu Studio

* **3MF**: one object with one part per colour. Part *N* is already assigned to filament *N*,
  and the object is placed at the centre of the H2S plate. In the filament list, set
  filament 1…N to the AMS slots that hold those colours.
* **STL zip**: one STL per layer. Import them all at once and answer **Yes** when Studio asks to
  load them as a single object with multiple parts. Then assign a filament to each part.

Tip: put dark colours on top. A thin light layer over a dark one lets the dark colour show
through, while black hides anything underneath even at 2–3 layers.

## Settings

| Setting | Meaning |
|---|---|
| Width / Height | plate size in mm (default 200 × 150) |
| Corner radius | rounded corners of the plate |
| Frame width | border around the picture, in the base colour |
| Frame raised to | make the border as tall as a chosen layer (a raised frame) |
| Layer height | thicknesses are rounded to multiples of this |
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
* The 3MF follows Bambu Studio's project layout (`3D/Objects/object_1.model` +
  `Metadata/model_settings.config`, which holds the filament assignment for each part).
* The earcut triangulation is a port of [mapbox/earcut](https://github.com/mapbox/earcut) (ISC licence).

## Version history

* **v001.0** (2026-11-28): first release. Drag & drop / paste, zoom / crop / rotate,
  2–4 colours with auto-detection and eyedropper, layer order and thickness, frame and
  rounded corners, clean-up, shaded preview, 3MF export with filament assignment, STL zip export.
