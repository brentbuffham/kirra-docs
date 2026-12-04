# Other Export Formats

Kirra supports a wide range of export formats beyond CSV, DXF, GLTF, and GeoTIFF.

---

## IREDES XML (Epiroc)

Export drill plans to IREDES XML format for transfer to Epiroc drill rigs. Includes hole geometry, pattern definitions, and machine settings.

> **Coordinate Note:** IREDES uses X for Northing and Y for Easting. Kirra handles the swap automatically on export.

---

## MineStar AQM (Caterpillar)

Export blast hole data to Cat MineStar Activity Queue Manager CSV format. Supports dynamic column ordering -- you specify which columns to include and their order in the export dialog.

---

## Orica CBLAST CSV

Export blast hole data in CBLAST format with 4 records per hole (HOLE, PRODUCT, DETONATOR, STRATA) for Orica systems.

---

## Maptek Vulcan ARCH_D

Export blast holes and CAD linework to a Vulcan design archive (`.arch_d`).
Vulcan creates **real blast holes** from the file -- load it with
**Load Archive**, tick *Only list BLAST layers*, and pick the layer.

Each hole carries its ID, collar, grade and toe, sub-drill, dip, bearing, burden
and spacing. Holes with sub-drill export with three points (collar, grade, toe);
holes without export with two.

**Project units.** The **Export Vulcan ARCH_D (Basic Round Trip)** dialog has a
**Project units** row: **Metres (m)**, **International yard (0.9144 m)** or **International
foot (0.3048 m)**. Set it to the units of the Vulcan project that will load the file, or
click **Load project .dg1** to read them from the project. Vulcan's files don't record their
units, so a metres file loaded into a feet project would come in 3.28 times too small.

With yards or feet, Kirra writes every position and length in that unit. Angles and
bearings don't change. The message after the export says which unit was written, for example
"design.arch_d is written in feet, for a feet project." **Metres (m)** writes the file
exactly as before. The choice is shared with the [Vulcan imports](../importing/cad-formats.md#vulcan-project-units).

**Three things the file does not carry.** Each is quick to set right, and knowing
when saves re-exporting:

| | What to do |
|---|---|
| **Burden & spacing** | Check and correct these **in Kirra, before exporting**. They come from Kirra's row detection and can be wrong on a curved or irregular pattern. |
| **Drill rig** | None is assigned. Assign one **in Vulcan, after Load Archive**. |
| **Colours** | Palette indices, and every Vulcan project can define its own palette. |

> **Why no drill rig?** Vulcan stores no hole diameter -- it stores a rig *name*,
> and resolves that against the receiving project's `specifications.dab`. A name
> invented by Kirra would resolve to nothing, so none is written. Maptek's own
> BlastLogic leaves a placeholder for the same reason.

**Default appearance.** Holes arrive as a filled red circle (palette index 33)
with the hole ID above in light grey (243) and the hole length below in dark
grey (229), at 0.8 cm on a 1:100 map scale. CAD linework maps its Kirra colour
to the nearest index in Vulcan's standard palette. If your project uses a
different palette, recolour in Vulcan after loading.

> **Multiple hole intervals.** A Vulcan hole can carry several intervals -- one
> per row of its *Hole Intervals* grid. Kirra's model is collar, grade and end,
> so a hole imported with more than one interval keeps the last (the bench floor)
> and the others are discarded. Re-exporting such a hole will not restore them.

---

## Micromine STR

Export the visible KAD drawings to a Micromine Extended Data string file (`.str`): lines,
polygons and points.

1. **Export Micromine STR** asks for the **Filename:**. Text is not exported, because a
   Micromine STR has no text. If text is visible, the prompt says how much will be left out.
2. **Micromine STR — Project units** asks which units the file is for: **Metres (m)**,
   **International foot (0.3048 m)**, **US survey foot (1200/3937 m)** or **International
   yard (0.9144 m)**. Click **Export**.

A Micromine STR doesn't record its units, so pick the units of the Micromine project that
will load it. With feet or yards, Kirra converts every coordinate from metres as the file is
written, and **Export Complete** says which unit was written. **Metres (m)** writes the file
exactly as before. The choice is shared with the
[Micromine STR import](../importing/cad-formats.md#micromine-str).

---

## Surpac DTM / STR

Export surfaces to Surpac format (paired `.dtm` and `.str` files). Kirra automatically deduplicates shared vertices and writes both files with matching base filenames.

Kirra asks which units the files are for. Feet and yards are converted from Kirra's metres as the
files are written. For blast holes in Surpac STR, see
[Exporting back to Surpac](../importing/surpac-dtm-str.md#exporting-back-to-surpac).

---

## KML / KMZ (Google Earth)

Export blast patterns and geometry to Google Earth format. Holes are exported as placemarks with their details in the description, along with
polylines and polygons.

---

## Shapefile (ESRI)

Export blast data to ESRI Shapefile format. Produces a ZIP archive containing `.shp`, `.shx`, `.dbf`, and `.prj` files.

---

## GeoJSON

Exports your **visible** drawings — points, lines, polygons, circles and text — as one
`.geojson` file, for a GIS or a web map. Blast holes and surfaces are not included.

On the **Miscellaneous** tab of the Export dialog, click **Save** on the **GeoJSON** row.
**Export GeoJSON** asks:

| Setting | What it does |
|---|---|
| **Coordinates** | **Project coordinates (as stored)** writes your numbers as they are. **WGS84 longitude / latitude (web maps, GIS)** converts them for web maps; **GeoJSON Export — Coordinate System** then asks which projection your drawings are in |
| **Filename** | Starts as `KAD_EXPORT_` and the date and time |

![Export GeoJSON: Coordinates with Project coordinates (as stored) chosen and WGS84 longitude / latitude (web maps, GIS) below it, and a Filename starting KAD_EXPORT_](../screenshots/GeoJSONExportDialog.png)

Elevations are written as they are, in both choices. Each drawing keeps its name, colour,
line width and closed polygons, and circles and text keep their radius and words, so the
file imports back into Kirra unchanged. A line with fewer than two points, or a polygon with
fewer than three, is skipped, and the message at the end counts them.

---

## Point Cloud (XYZ, TXT, CSV, PLY, PTS, PTX)

Export the vertices of visible surfaces and the points of visible
[point clouds](../surfaces/point-clouds.md) (hidden ones are left out).

1. Open the Export dialog. On the **Point Cloud** row of the **Surfaces / Mesh** tab, pick the
   format in the drop-down, then click the export icon.
2. In **Export Point Cloud**, check the **Filename:** and click **Export**. The name ends in the
   chosen format's extension.
3. Choose where to save the file. When the export holds a point cloud, Kirra asks where to save
   it first, then writes it.

| Format | Extension | Each row |
|--------|-----------|----------|
| XYZ | `.xyz` | X Y Z, space-separated, with R G B when there is colour |
| TXT | `.txt` | The same as XYZ |
| CSV | `.csv` | X,Y,Z, comma-separated, with R,G,B when there is colour |
| PLY | `.ply` | Binary: X Y Z, with red, green, blue when there is colour, and intensity when a cloud has it |
| PTS | `.pts` | A first line with the point count, then X Y Z I, with R G B when there is colour |
| PTX | `.ptx` | Leica single-scan header, then X Y Z I, with R G B when there is colour |

**What a point cloud writes.** Every point of every visible cloud, less the classes hidden in
Cloud Properties, in world coordinates to the millimetre. Colour columns are written when a cloud
in the export has colour; a cloud without colour is written grey (128, 128, 128). Exporting
surfaces alone writes colour columns as before.

**Large clouds.** A long export shows its progress, with a **Cancel** button. **Cancel** stops
the export and saves nothing. Binary PLY is much faster and smaller than the text formats.

Only point-cloud formats write point clouds: this row, and [LAS / LAZ](#las-lidar). Other
exports, such as DXF, leave clouds out. To put cloud points in one of those, select them and use
**Convert Selection to KAD Points** first.

---

## LAS (LiDAR)

Export point data to ASPRS LAS format, or to compressed LAZ: the points of visible surfaces,
visible drawings and visible [point clouds](../surfaces/point-clouds.md) (hidden ones are left
out). A LAZ file holds exactly the same points as the LAS, compressed with LASzip, so it is much
smaller and opens in software that reads LAZ.

1. Open the Export dialog. On the **LAS Point Cloud** row of the **Surfaces / Mesh** tab, pick
   **LAS (v1.2)**, **LAZ (v1.2)**, **LAS (v1.4)** or **LAZ (v1.4)** in the drop-down, then click
   the export icon. **LAS (v1.2)** is the default.
2. **LAS point cloud — Project units** asks which units the file is for: **Metres (m)**,
   **International foot (0.3048 m)**, **US survey foot (1200/3937 m)** or **International yard
   (0.9144 m)**. A LAS file doesn't record its unit, so tell whoever opens it. Feet and yards are
   converted as the file is written.
3. **Export LAS Point Cloud** shows a banner saying what the file will hold (see below). Check the
   **Filename:** and click **Export**. The name ends in `.las` or `.laz` to match the drop-down. If
   you type `.las` or `.laz` yourself, Kirra writes that one; the version still comes from the
   drop-down.
4. Kirra notes that LAS export with projection settings is not available yet and that it is
   using default settings. Then choose where to save the file.

**Which version.** LAS 1.2 opens in almost any software; LAS 1.4 holds classes up to 255. Kirra
picks the point format from what you export, so nothing it can store is dropped:

| Version | Point format | Holds |
|---------|--------------|-------|
| v1.2 | 0 | XYZ, classes 0–31, intensity and returns |
| v1.2 | 1 | the same, and GPS time (a cloud that kept GPS time) |
| v1.2 | 2 | the same as 0, and colour (a coloured cloud, or drawings) |
| v1.2 | 3 | colour and GPS time |
| v1.4 | 6 | XYZ, classes 0–255, intensity, returns and GPS time |
| v1.4 | 7 | the same, and colour |

**The banner.** It names the format and what it keeps for this export, for example *LAZ (v1.2)
writes point format 2: XYZ, classes 0–31, intensity, returns and colour. No GPS time.* With
**v1.4** it adds that older software may not open LAS 1.4, so choose **LAS (v1.2)** for it. When a
cloud has roughness, it adds that roughness is not written to LAS, and a
[KAP project](#kap-kirra-app-project) keeps it.

**What a point cloud writes.** Every point of every visible cloud, at exactly the coordinates
the cloud holds, except the points of any class you unticked in **Cloud Properties** under
**Classes**: the file matches what the screen and print show. Classification, intensity, return number and number of returns are written
from the cloud; a cloud that does not have one of them writes classification 1
(Unclassified), return 1 of 1 and intensity 0.

**Classes above 31.** LAS 1.2 holds classes 0 to 31 only. When a **v1.2** export holds a class
above 31 (one you added with [Categorise](../surfaces/point-clouds.md#categorise), or one from a
LAS 1.4 file), Kirra writes the file as LAS 1.4 (point format 6, or 7 with colour) so every class
is kept. The banner says so in amber before you export, and suggests **LAS (v1.4)** or **LAZ
(v1.4)**; **Export Complete** repeats it: *Classes above 31 need LAS 1.4, so the file was written
as LAS 1.4 point format 7.* A class you have hidden is not written, so it does not count.

**Class names.** The names of a cloud's own classes (from the file it came from, or added with
Categorise) are written into the file, and read back when it is imported. A LAS file holds names
of up to 15 characters, in basic Latin letters, digits and symbols; a name it cannot hold is left
out, and **Export Complete** lists those classes: *Class names a LAS file cannot hold (over 15
characters, or letters outside basic Latin) were left out of the file (classes 65, 66).*

A cloud of tens of millions of points takes a while to write; Kirra shows **Exporting LAS…**
(**Exporting LAZ…** for a LAZ file) while it works. Compressing takes longer than a plain LAS
write, but uses your computer's processor cores in parallel.

---

## KAP (Kirra App Project)

Save a complete Kirra project as a `.kap` file. A KAP carries **everything**: the blast
(holes, groups, trunks, timing, charging), drawings, surfaces and imagery, every library
(explosive products, charge rules, pattern and print templates, measured seeds, PPV
monitors, block-model colour schemas) and your work settings. Use it for full project
backup and for sharing — the person who opens it can work exactly as you did.

Settings that belong to your computer — theme, language, toolbar and panel layout — are
not included.

**Point clouds.** A KAP carries your [point clouds](../surfaces/point-clouds.md) with their
colouring settings. They can be large, so when your workspace has any, saving a KAP first asks
**Point Clouds** — *Point clouds add (size) to this project. Include them?* — and shows the
size they will add:

| Button | Result |
|---|---|
| **Include** | The KAP carries the clouds, then asks where to save |
| **Leave out** | The KAP is saved without them. The clouds stay in your workspace |
| **Cancel** | No file is saved. Closing the dialog cancels as well |

The clouds are stored in the file as they are, not compressed, so the file grows by about the
size shown.

**Block models.** A KAP can carry your block models too, with their display settings. When your
workspace has any, saving a KAP first asks **Block Models** — *Block models add up to (size) to
this project. Include them?* — before the point-cloud question:

| Button | Result |
|---|---|
| **Include** | The KAP carries the block models |
| **Leave out** | The KAP is saved without them. The block models stay in your workspace |
| **Cancel** | No file is saved. Closing the dialog cancels as well |

Block models are packed compactly and compressed, so the file usually grows by much less than
the size shown. A large project can run out of browser memory when it is saved, opened or
merged: if that is a concern, leave the block model out and save it on its own with **Export**
in its Block Model dialog. A block model too large for a project file (over 1 GB) is left out,
and Kirra names it.

---

## KAT (Kirra App Template)

Save your **site setup** as a `.kat` file: everything a KAP carries **except the blast**.
It holds your explosive products, charge rules, pattern and print templates, measured
seeds, PPV monitors and parameters, the [CRS Library](../analysis/crs-library.md), colour
settings and work settings — no holes,
drawings, surfaces, images, point clouds, groups, trunks or timing.

Use a KAT to set up a new machine or a new site with the same catalogue and layouts, to
hand a contractor your products and charge rules without a blast, or to keep your site
standard separate from any one shot.

---

## KAD (Kirra App Drawing)

Export KAD drawing entities (points, lines, polygons, circles, text) to Kirra's native `.kad` format.

---

## Wenco NAV

Export to Wenco NAV ASCII format for fleet management integration.

---

## ShotPlan 3 (legacy)

> **Legacy format.** SHOTPlan v3.0 is no longer in use. The export exists so a plan can be handed back to someone still running it.

**Export ▸ Legacy ▸ ShotPlan 3** writes the **visible** blast holes and their ties to one `.xel` file.

- **Written:** collar, length, angle, bearing, diameter, dummy holes (0 m holes), and each hole-to-hole tie.
- **Not written:** charging, drawings, downhole delays, and the hole names (ShotPlan numbers holes by their order in the file).
- **File name:** SHOTPlan is a DOS program, so the suggested name is 8 characters (`BLAST123.XEL`). Keep it that way.
- **Tie delays:** ShotPlan picks a tie delay from a fixed list of surface connectors (9, 17, 25, 42, 65, 100, 125, 150, 175 and 200 ms). A delay that is not on the list is written as the nearest one, and the export summary counts them.
- **Coordinates:** ShotPlan keeps 8 significant figures. Coordinates over 1,000,000 (most UTM northings) lose precision, down to about 0.1 m, and the export summary counts the holes affected.

---

## Epiroc Surface Manager

Export coordinate files in Epiroc Surface Manager format (`.geofence`, `.hazard`, `.sockets`).

---

## Related Topics

- [CSV Export](csv-export.md)
- [DXF Export](dxf-export.md)
- [GLTF/GLB Export](gltf-export.md)
- [GeoTIFF Export](geotiff-export.md)
