# Drape Image

Lays a georeferenced image, such as an aerial photo or a satellite image, over a surface, so the
surface shows the photo in 3D. The result is a **new** textured surface. The surface and the image
you start from are not changed.

Use it to see a pickup or a design surface with the ground photo on it: benches, roads, stockpiles
and the blast area, in place.

---

## Before you start

- Load the image: a GeoTIFF, an ECW, or one made with **Send to Image**.
- Load or build the surface.
- The image and the surface must be in the **same coordinates**. A GeoTIFF in another system can be
  redrawn onto your grid as you import it (see [GeoTIFF / Image](../importing/surfaces-and-point-clouds.md#geotiff--image)).

Without an image or a surface, Kirra says *"Load an image first (GeoTIFF, ECW, or Send to Image)."*
or *"Load or create a surface first."*

---

## Drape an image

1. Open the **Drape Image** dialog in either of two ways:
   - click **Drape Image** on the **Surface** toolbar (the photo icon, after **Clip Surface**); or
   - right-click the image to open its properties, then click **Drape…** (the first footer button,
     left of **Hide**). The dialog opens with that image chosen.
2. **Image:** pick the image from the list, or click the pick button beside it and click on the
   map. The top visible image under the click is chosen.
3. **Surface:** pick the surface from the list, or click the pick button and click a surface. Choose
   **All visible surfaces it overlaps** to drape the image onto every visible surface under it.
4. Read the status line (below). Green means ready.
5. Click **Execute**. Kirra shows *"Draping image…"* while it works, then adds the new surface and
   zooms to it.
6. Click **Close** when you are done.

The new surface is named after both: *surface (draped image)*. If that name is taken, a number is
added. It goes in its own surface layer in the [Data Explorer](../working-in-kirra/data-explorer.md),
is saved with the project, and prints like any textured surface.

---

## The status line

| Status | What it means |
|---|---|
| *"… m per pixel, … × … texture"* | Ready. The image keeps its own detail: one texture pixel per image pixel over the surface |
| *"(capped at the graphics card's limit; the image has … m per pixel)"* | The image is more detailed than your graphics card can hold in one texture, so the drape is coarser than the image |
| *"… surfaces. First: …"* | **All visible surfaces it overlaps** found several; the sizes shown are for the first. Each gets its own draped surface |
| *"No visible surface under this image."* | **All visible surfaces it overlaps** found none. Show the surface, or pick it by name |
| *"This image does not overlap the surface. Are they in the same coordinates?"* | The image and the surface are in different places, usually different coordinate systems |
| *"Pick an image."* | No image is chosen |

---

## What you get

- The image is projected **straight down** onto the surface: each point takes the colour of the
  image directly above it. North stays north.
- Parts of the surface outside the image are **grey**.
- **Steep walls show stretched pixels.** A photo from above has nothing for a vertical face, so a
  near-vertical wall repeats the same few pixels down its height.
- An **ECW** image is draped from the overview Kirra shows on screen, not at the file's full
  resolution.

---

## Troubleshooting

| Message or symptom | Cause | Fix |
|---|---|---|
| *"This image does not overlap the surface. Are they in the same coordinates?"* | The image and the surface are in different coordinate systems, or far apart | Re-import the image onto the surface's grid, or pick the surface it covers |
| The draped surface is mostly grey | The image covers only part of the surface | Drape a larger image, or clip the surface to the image first with [Clip Surface](clip-surface.md) |
| The photo looks blurry | The image was coarse, or it was capped at the graphics card's limit (see the status line) | Use a more detailed image over a smaller area |
| Walls look smeared | A photo from above has no detail for vertical faces | Expected: draping projects straight down |

---

## Related

- [Surfaces Toolbar](surfaces-toolbar.md)
- [Clip Surface](clip-surface.md)
- [ECW Imagery](../importing/ecw-imagery.md)
- [GeoTIFF Export](../exporting/geotiff-export.md)
