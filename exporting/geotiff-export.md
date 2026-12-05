# GeoTIFF Export

Export surfaces as georeferenced raster images for use in GIS software such as QGIS, ArcGIS, and Global Mapper.

![GeoTIFF Export Settings dialog](../screenshots/GeoTIFFExportSettings.png)

---

## How to Export

1. Load a surface with a gradient applied
2. Click the **Import Export Print** button (file icon) in the menu bar and choose **Export** — or open the left sidenav (☰) and click **Export** under **File Management**
3. In the **Export** dialog, open the **Surfaces / Mesh** tab. On the **GeoTIFF / Image** row, choose **GeoTIFF** (coloured image) or **Elev.GeoTIFF** (elevation raster) and click **Save**
4. In **GeoTIFF Export Settings**, choose the resolution and the coordinate system (see below), then click **Export**. Both GeoTIFF types use this dialog
5. **GeoTIFF export: check the size** lists each file with its size. Untick any you don't want and click **Export**, or click **Change resolution** to go back (see [Check the Size](#check-the-size))
6. Select a directory for the exports. If your browser can't choose a folder, Kirra skips this step and saves each file on its own
7. **Export GeoTIFF** asks for a filename for each file. Click **Save**, or **Skip** to leave that file out
8. The **Exporting GeoTIFF** progress box runs while the files are made (see [Progress and Cancel](#progress-and-cancel)). A `.tif` and a `.prj` file are saved for each one

When it finishes, **Export Complete** lists what was saved and how to open the files in QGIS.

---

## Export Settings

| Setting | Description |
|---------|-------------|
| **Export Resolution** | The pixel size of the file (see table below) |
| **Coordinate Reference System (Required)** | The coordinate system your data is already in (e.g., EPSG:32755 for UTM Zone 55S) |

### Resolution Modes

| Mode | Description | Typical Use |
|------|-------------|-------------|
| **Screen zoom resolution (current view)** (default) | Uses the current 2D view resolution | Quick preview |
| **DPI** | Dots per inch of ground, 72–600 (default 300) | Print-quality reports |
| **Pixels per metre** | Pixels per metre of ground, 0.01–1000 (default 10). 10 gives 0.1 m pixels, 1 gives 1 m pixels | Engineering precision |
| **Full resolution (1 pixel = 0.1 m)** | 10 pixels per metre | Maximum detail |

The **DPI** and **Pixels per metre** boxes are greyed out unless their mode is chosen. Hover
over a box to see what it does.

**DPI is measured on the ground.** 72 dpi is 2,835 pixels per metre, so most DPI values reach
the size limit below. The size check shows what you will actually get.

**Size limit.** A file is at most 8192 pixels on its longest side (an elevation GeoTIFF, 10,000
cells). If your resolution would go past that, Kirra makes the pixels bigger to fit, and the size
check says so.

For **Elev.GeoTIFF**, **Screen zoom resolution (current view)** gives 5 pixels per metre
(0.2 m cells).

> **Tip:** Higher resolution produces larger files and takes longer to export. The size check shows each file's size before anything is written.

### Coordinate Reference System

Pick the system your coordinates are **already in**. The dialog explains: *The system your
coordinates are already in. Kirra writes it into the file as a label; nothing is moved or
converted. It tells GIS software what your numbers mean: the datum, the projection, where zero
is, and the units. The Show buttons only filter the list.*

It gives an example: *477,000 E / 6,771,000 N in EPSG:32750 (UTM zone 50 South) is in Western
Australia. The same numbers in zone 51 land about 600 km east; as latitude/longitude
(EPSG:4326) they are nowhere on Earth.*

A coordinate system is required. Click **Export** without one and Kirra says *EPSG code is
required*.

---

## Check the Size

After **GeoTIFF Export Settings**, **GeoTIFF export: check the size** lists every file the
export can write, each with a tick box. Each line shows the name, the size in pixels, the metres
per pixel, and the file size. **Total: about …** adds up the ticked files. The files are not
compressed: about 4 bytes for every pixel.

| Button | What it does |
|---|---|
| **Export** | Exports the ticked files. With nothing ticked, nothing is exported |
| **Change resolution** | Goes back to **GeoTIFF Export Settings** |
| **Cancel** | Stops the export. Nothing is written |

The size check may show a warning:

| Warning | What it means |
|---|---|
| *Capped at … px on the longest side. You asked for … m/pixel; the file will be … m/pixel.* | The resolution you chose was finer than the size limit allows. The file uses bigger pixels |
| *Unticked: a picture made from a surface you are also exporting, so it would be the same file twice.* | An image made from a surface with **Send to Image** starts unticked when that surface is also exported. Tick it if you want both |
| *EPSG:… is latitude/longitude, but these coordinates are metres. GIS software will put the file in the wrong place. Choose the projected system your data is in.* | You picked a latitude / longitude system for data in metres. Click **Change resolution** and pick the system your data is in |

---

## Progress and Cancel

All the files are made under one **Exporting GeoTIFF** progress box. It shows each step, for
example *Drawing … (1 of 2)…* then *Building and saving … (about …)…*, with the processing time
and an estimated completion time.

Click **Cancel** to stop. The file being made is not written, and Kirra says, for example,
*Export cancelled. 1 file(s) were already saved.*

---

## What Gets Exported

**GeoTIFF** writes one file for each visible surface and each visible image (an imported
GeoTIFF, for example). **Elev.GeoTIFF** writes one file for each visible surface.

The GeoTIFF contains:

- **Raster data**: RGB pixels rendered from the surface gradient (elevation colours, hillshade, scientific colour maps, or texture)
- **Elevation data** (Elev.GeoTIFF): one band of heights, one per cell. The pixel size is the cell size. Cells outside the surface are marked as no data (-9999)
- **Geotransform**: Maps pixel coordinates to real-world coordinates
- **CRS metadata**: The EPSG code you selected

**Coordinate systems in feet.** When the EPSG code you pick is measured in feet (a US State Plane
zone, for example), the GeoTIFF is written in that system's feet and marked as feet, and Kirra
says so when the export finishes: *Coordinates are written in US survey feet, the unit of
EPSG:2232.* If Kirra can't read the system's unit, it writes metres and says that instead.

A code that isn't in the list can be typed in **Other code:**, for example `2232`, then press
**Enter**. See [CRS Library](../analysis/crs-library.md).

The gradient visible in Kirra at the time of export is preserved in the GeoTIFF.

---

## Use Cases

- **GIS integration** -- Import into QGIS or ArcGIS as a base layer
- **Reporting** -- Generate high-resolution surface images for blast reports
- **Archive** -- Document pre/post-blast surface conditions with embedded coordinates

---

## Troubleshooting

| Message or symptom | Cause | Fix |
|---|---|---|
| *No visible surfaces or images to export* | Nothing to export is visible | Show a surface or image in the Data Explorer, then export again |
| *No visible surfaces to export* | **Elev.GeoTIFF** needs a visible surface | Show a surface, then export again |
| *EPSG code is required* | No coordinate system is picked | Pick the system your data is in |
| The size check says *Capped at … px on the longest side…* | The resolution is finer than the size limit for this area | Accept the bigger pixels, or export a smaller surface |
| The size check warns that the EPSG code *is latitude/longitude, but these coordinates are metres* | A latitude / longitude system was picked for data in metres | Click **Change resolution** and pick the projected system your data is in |
| A picture is unticked in the size check | It was made from a surface you are also exporting | Tick it if you want both files |
| *Kirra could not read the unit of EPSG:…, so coordinates are written in metres.* | Kirra could not find the system's definition in your CRS Library or on epsg.io | Add the system to your [CRS Library](../analysis/crs-library.md) and export again |
| The file lands in the wrong place in GIS software | The file is labelled with a different system from the one your data is in | Export again and pick the system your coordinates are already in |
| The file is very large | The resolution is high for the area | Check the size before exporting; click **Change resolution** for bigger pixels |

---

## Related Topics

- [Surface Gradients](../surfaces/gradients.md)
- [Importing Surfaces](../surfaces/importing-surfaces.md)
- [CSV Export](csv-export.md)
