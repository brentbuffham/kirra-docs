# Surfaces and Point Clouds

The **Surfaces / Mesh** tab of the Import dialog brings in terrain and survey data:
georeferenced images and elevation grids, point clouds, LiDAR, and triangulated
surfaces from Vulcan and Datamine.

![Import dialog — Surfaces / Mesh tab](../screenshots/filemanager4.png)

| Row | Extensions | Becomes |
|---|---|---|
| [**GeoTIFF / Image**](#geotiff--image) | `.tif` / `.tiff` | An image, or an elevation surface |
| [**ECW (ERDAS)**](ecw-imagery.md) | `.ecw` | An image (see [ECW Imagery](ecw-imagery.md)) |
| [**OBJ / GLTF**](3d-mesh.md) | `.obj` / `.gltf` / `.glb` | A surface (see [3D Mesh Import](3d-mesh.md)) |
| [**Point Cloud**](#point-cloud) | `.xyz` / `.csv` / `.pts` / `.ptx` | A [point cloud](../surfaces/point-clouds.md), KAD points, or a surface built from them |
| [**LAS Point Cloud**](#las-point-cloud) | `.las` / `.laz` | A [point cloud](../surfaces/point-clouds.md), KAD points by classification, or a surface |
| [**Vulcan .00t Triangulation**](#vulcan-00t-triangulation) | `.00t` | A surface |
| [**Datamine Surface**](#datamine-surface) | `.dm` (pt + tr) | A surface |
| [**MineSight .msr**](#minesight-msr) | `.msr` | A surface for each shell |

Surpac `.dtm` / `.str` and DXF `3DFACE` surfaces are on the **Drawings / CAD** tab — see
[Surpac DTM / STR](surpac-dtm-str.md) and [DXF Import](dxf.md).

---

## GeoTIFF / Image

Imports a georeferenced `.tif` or `.tiff`. What you get depends on the file:

- **Imagery** (three or more colour bands — an orthophoto or aerial image) becomes an
  image, drawn as a flat plane at one elevation in 3D and under your design in 2D.
- **Elevation** (one band — a DEM) becomes a triangulated surface. Very large rasters are
  sampled down to about a million points; empty cells are skipped.

Kirra decides from the file itself, whichever choice the row's drop-down shows.

### Coordinate system of the file

Kirra reads the coordinate system written in the file. It imports without asking when that
system is the one you last picked in this dialog (or last exported a GeoTIFF in), and the
picture is no more than 100 km from your loaded data. Otherwise it asks, in **Coordinate System
Conversion Required**, which shows the file's system and corners, for example *This GeoTIFF is
in EPSG:3857. Its corners:*

A file that names no coordinate system is asked about only when its corners look like latitude
and longitude: *The GeoTIFF appears to use WGS84 (latitude/longitude) coordinates:* Other files
import without asking.

To convert it:

1. Choose the **EPSG Code:** your Kirra data is in. Filter the list with **Southern UTM**,
   **Northern UTM** or **Non-UTM**, or paste a **Custom Definition (Proj4 / WKT)** for a mine
   grid
2. Click **Transform**

The picture is redrawn onto your coordinate system's grid, not just moved by its corners. The
file on disk is not changed. Outside the original picture, an image is transparent and an
elevation grid has no data. Click **Cancel** to leave the file out.

**Picking the file's own system.** If you pick the system the file is already in while it is
far from your data, Kirra keeps the dialog open and says, for example, *The file is already in
EPSG:3857, so nothing would change and it would land about 13,000 km from your data. Pick the
system your Kirra data is in.*

| Message or symptom | Cause | Fix |
|---|---|---|
| *Please select an EPSG code or provide a custom Proj4 definition* | **Transform** was clicked with no system picked | Pick the system your Kirra data is in |
| *The file is already in …, so nothing would change…* | You picked the file's own system | Pick the system your Kirra data is in, for example EPSG:32750 for UTM zone 50 South |
| **GeoTIFF Import Error**: *Failed to parse GeoTIFF: Coordinate transformation cancelled by user* | You clicked **Cancel** in **Coordinate System Conversion Required** | Import again and pick a system, if you want the file |
| The picture lands far from your data with no question asked | The file names no coordinate system and its numbers are not latitude / longitude | Use a file that records its coordinate system, or one already in your project's system |

For a whole-world image, choose **4087 - WGS 84 / World Equidistant Cylindrical** under
**Non-UTM** (see [ECW Imagery](ecw-imagery.md#import-an-ecw) for what it stretches). To see an
image's size, cell size and colour histogram, right-click it in the Data Explorer and choose
**Statistics** (see [Image Statistics](ecw-imagery.md#image-statistics)).

---

## Point Cloud

Imports a text point cloud: one point per line, X Y Z, optionally followed by colour.

| File | Layout |
|---|---|
| `.xyz` / `.txt` | X Y Z separated by spaces, optional R G B |
| `.csv` | X,Y,Z, optional R,G,B |
| `.pts` | A count line, then X Y Z intensity R G B |
| `.ptx` | A Leica scan, with its scanner position applied |
| `.ply` (text) | The vertices only |

After you pick the file, the **Import Point Cloud** dialog asks how to bring it in:

![Import Point Cloud — Surface chosen, with the triangulation options](../screenshots/PointCloudImportDialog.png)

| Setting | What it does |
|---|---|
| **Import As:** | **Point Cloud (KAD Cloud Entity - Increased Point Capability)**, **Point Cloud (KAD points)** or **Surface (triangulated mesh)**. A file with more than 1,000,000 points starts on **Point Cloud (KAD Cloud Entity - Increased Point Capability)**; a smaller one starts on **Surface (triangulated mesh)** |
| **File units:** | The units of the file's X, Y and Z: **Metres (m)**, **International foot (0.3048 m)** or **US survey foot (1200/3937 m)**. See [Point files in feet](#point-files-in-feet) |
| **Coordinate Transformation:** | Shown for a latitude / longitude file: **Keep as WGS84**, or **Transform to projected coordinates** with an **EPSG Code:** or **Custom Proj4:** |
| **Tolerance (3D):** | Point Cloud (KAD Cloud Entity - Increased Point Capability): remove points closer than this, in 3D, to one already kept. 0 — the default — keeps every point |
| **Max Points:** | KAD points: thin the cloud to this many points (50,000 to start). 0 keeps them all, up to the 1,000,000-point limit |
| **XY Tolerance:** | KAD points and surfaces: points closer than this in plan are treated as one |
| **Surface Name:** | The name of the new surface |
| **Max Edge Length:** | Surfaces: remove triangles with an edge longer than this — the long, thin triangles that bridge gaps and the outside of the cloud. 0 for no limit |
| **Min Internal Angle:** | Surfaces: drop sliver triangles thinner than this angle. 0 for no limit |
| **Max Surface Points:** | Surfaces: thin the cloud to this many points first. 0 keeps them all |
| **Surface Style:** | The surface's starting colours: Default (elevation), Hillshade, Viridis, Turbo, Parula, Cividis or Terrain |

With **Point Cloud (KAD Cloud Entity - Increased Point Capability)** the dialog says it keeps up to the draw budget (30,000,000
points unless you changed **Max Point-Cloud Points** on the **Performance** tab of
**Settings**), spread evenly over the file. The cloud keeps the file's colour when every point
has one, and is otherwise coloured by elevation; change it in
[Cloud Properties](../surfaces/point-clouds.md#cloud-properties).

Click **Import**. A surface is built in the background (**Creating Surface**). KAD points
are coloured by elevation, blue low to red high.

Choosing **Point Cloud (KAD points)** for a file of more than 1,000,000 points shows
[Too Many Points for KAD Points](#too-many-points-for-kad-points).

### Point files in feet

A text point file doesn't say its units, so **File units:** tells Kirra. It opens on
**Metres (m)**, or on your last choice since Kirra was loaded. It doesn't depend on the
[units Kirra shows](../working-in-kirra/units.md).

With a foot chosen, every X, Y and Z is converted to metres as the points are read, before
the shift and before the cloud or surface is built. Kirra uses the international foot for
**International foot (0.3048 m)** and the US survey foot for **US survey foot (1200/3937 m)**.
The tolerances, **Max Edge Length:** and the other distances in the dialog are in metres,
because they apply to the converted points.

**File units:** isn't shown for a latitude / longitude file, nor for a
[Transform (reproject CRS)](transform-import.md) import. There the coordinate system
decides the units.

A Geometry CSV read as a **Point Cloud** comes to this same dialog, so it has **File units:**
too.

Text files over 50 MB are read in pieces, under a **Reading large point cloud** progress
bar, so a large survey does not run the browser out of memory.

> A dropped `.csv` or `.txt` file asks whether it holds holes, geometry or a block model;
> use the **Point Cloud** row for a point cloud in CSV.

---

## LAS Point Cloud

Imports an ASPRS LiDAR `.las` file (versions 1.0 to 1.4), or a compressed `.laz` file
(LASzip, point formats 0–3 and 6–8). Use the **LAS Point Cloud** row, or drag the file onto
Kirra.

Only the file's header is read before the dialog opens, so even a file of several gigabytes
asks its questions straight away; the points are read afterwards, in pieces, with a progress
bar. A `.laz` file is decompressed on all of your computer's processor cores.

The **Import LAS Point Cloud** dialog offers the choices below. **Import As:** starts on
**Point Cloud (KAD Cloud Entity - Increased Point Capability)** for every LAS and LAZ file; see [Point Clouds](../surfaces/point-clouds.md).

![Import LAS Point Cloud — Point Cloud options](../screenshots/LASImportDialog.png)

| Setting | What it does |
|---|---|
| **Import As:** | **Point Cloud (KAD Cloud Entity - Increased Point Capability)** — the default — **Point Cloud (KAD points by classification)** or **Surface (triangulated mesh)** |
| **Classification Filter:** | **All Classifications**, or ground, vegetation, buildings or unclassified points only |
| **Max Points:** | Point clouds: keep this many points, spread evenly over the whole file, all in memory so edits are quick. **0** — the default — imports every point for **Point Cloud (KAD Cloud Entity - Increased Point Capability)**, stored in tiles with more detail as you zoom (see [Big clouds](../surfaces/point-clouds.md#big-clouds)); for KAD points it keeps up to 1,000,000. The line under the box explains it |
| **Tolerance (3D):** | Point clouds: remove points closer than this, in 3D, to one already kept. **0** — the default — keeps every point. Points above and below each other (a hole wall, a face) are kept unless they really are this close |
| **Preserve LAS point colors (if available)** | KAD points: use the scanner's colours. Greyed out for **Point Cloud (KAD Cloud Entity - Increased Point Capability)**, which keeps the colour and lets you choose the colouring in [Cloud Properties](../surfaces/point-clouds.md#cloud-properties) |
| **Keep GPS time** | **Point Cloud (KAD Cloud Entity - Increased Point Capability)** only: keeps each point's GPS time so the cloud can be coloured by time. Costs 8 bytes a point. Greyed out when the file's point format has no GPS time |
| **XY Tolerance:** | Surfaces: points closer than this in plan are treated as one (default 0.001 m) — a surface keeps one height per position |
| **Max Surface Points:** | Surfaces: thin to this many points first. 500,000 is recommended for 3D |
| **Surface Style:** | As for a point cloud, plus **LAS Point Colors** |

**Ground Only** with **Surface** is the quick way to a bare-earth terrain from a LiDAR
survey.

### LAS files in feet

Under **File Units:**, **Coordinates in** sets the unit of the file's X, Y and Z: **Metres (m)**,
**International foot (0.3048 m)** or **US survey foot (1200/3937 m)**. A LAS file states its unit
only through its coordinate system. When it does, Kirra picks it for you and the note under the
choice says so, for example *From the file's coordinate system: US survey foot (1200/3937 m).*
If you pick a different unit, the note warns that the file's coordinate system says otherwise,
and Kirra uses your pick. A file with no unit says *The file does not say its unit. Pick it if
it is not metres.*

Feet are converted to metres as the points are read, before the shift. For a latitude /
longitude file the unit applies to elevations only.

Kirra reports how many points it imported. A **Point Cloud (KAD Cloud Entity - Increased Point Capability)** keeps up to the draw
budget, spread evenly over the file if the file holds more. KAD points show a preview of up to
1,000,000 points, spread evenly over the cloud, and Kirra reports how many are in the preview.

The cloud appears in the **Point Clouds** group of the [Data Explorer](../working-in-kirra/data-explorer.md).
If it lands 100 km or more from your other data, Kirra asks before importing it, and it never
moves the cloud — see [Coordinates and scans that start at 0, 0](../surfaces/point-clouds.md#coordinates-and-scans-that-start-at-0-0).

### Too Many Points for KAD Points

Each KAD point carries more data than a point-cloud point, so KAD points are limited to
1,000,000. If you choose **Point Cloud (KAD points)** for a bigger file, **Too Many Points for
KAD Points** appears. It says *KAD points carry more data per point and are limited to
1,000,000 points. For point clouds, use a point cloud (KAD Cloud).* and *This file has N
points.* Choose:

| Button | Result |
|---|---|
| **Use KAD Cloud** | Import the file as a point cloud instead |
| **Thin to 1,000,000 KAD points** | Keep KAD points, thinned to the number shown on the button: 1,000,000, or your **Max Points:** if that is lower |
| **Cancel** | Stop. Nothing is imported |

---

## Vulcan .00t Triangulation

Imports a Maptek Vulcan triangulation (`.00t`, one file). The surface keeps the colour
stored in the file, if it has one.

If the surface has more triangles than the 3D limit (2,000,000 by default — set on the
**Performance** tab of **Settings**), the **Large Surface** dialog offers:

| Choice | Result |
|---|---|
| **Render in 3D** | Draw it in full anyway |
| **Decimate** | Reduce it to **Target triangles:** |
| **Adjust Settings** | Open the setting to raise the limit |
| **2D Only** | Draw it in 2D, but not in 3D |

---

## Datamine Surface

A Datamine wireframe is two `.dm` files: points and triangles. Select **both** together
(hold **Ctrl**, or **Cmd** on a Mac). With only one, Kirra says the wireframe needs both
files. Kirra tells the two apart by their content, not their names.

When you drop the pair on the canvas instead, they are matched by name: `…pt.dm` with
`…tr.dm`.

A `.dm` file doesn't record its units, so **Datamine wireframe — Project units** asks which
units the Datamine project uses: **Metres (m)**, **International foot (0.3048 m)**, **US
survey foot (1200/3937 m)** or **International yard (0.9144 m)**. Click **Load**. With feet
or yards, every point converts to metres, and the message after the import says so. The
choice is remembered until Kirra is reloaded.

---

## MineSight .msr

Imports the surfaces (shells) from a MineSight / MinePlan 3D resource file. Each shell becomes
its own surface, and Kirra says, for example, *Imported MineSight surface pit_shell (84,212
triangles)*. Import only: Kirra cannot write `.msr`.

Only shells are read so far. A file holding only points, lines or a blast design, or a very small
MineSight Hub link file with no geometry, imports nothing, and Kirra says *No surfaces were found
in this file.*

A shell with more triangles than the 3D limit gets the same **Large Surface** choices as a
[Vulcan .00t](#vulcan-00t-triangulation).

---

## Drag and drop

Every format on this page can also be dropped onto the canvas, except `.csv` and `.txt`
(which ask what the file holds). Dropping never reprojects — use the Transform rows for
that. A dropped GeoTIFF still checks its coordinate system, as in
[Coordinate system of the file](#coordinate-system-of-the-file).

---

## Related topics

- [The Import Dialog](import-dialog.md)
- [Point Clouds](../surfaces/point-clouds.md)
- [ECW Imagery](ecw-imagery.md)
- [3D Mesh Import](3d-mesh.md)
- [Transform (Reproject) Import](transform-import.md)
- [Importing Surfaces](../surfaces/importing-surfaces.md)
- [3D View — performance tips](../reference/3d-tools.md#performance-tips)
