# Supported File Formats

A complete reference of every file format Kirra can read (import) and write
(export), grouped by category. To reach them, click the **Import Export Print**
button (file icon) in the menu bar and choose **Import** or **Export** — or use
**File Management** in the left sidenav. The Import and Export dialogs group
formats into the tabs **Kirra**, **Blasts**, **Drawings / CAD**,
**Surfaces / Mesh**, **Geology**, **Miscellaneous** and **Legacy**.

This page is the canonical "what does Kirra support?" cheat-sheet. For
walkthroughs of individual formats, see the per-format pages under
[Importing Data](../importing/csv-formats.md) and
[Exporting Data](../exporting/csv-export.md).

---

## At a glance

- **31 importers** and **39 exporters** in Kirra's file registry (CSV and DXF variants count separately)
- **Plus formats with their own importers:** Kirra KAP / KAT projects, Vulcan `.00t` triangulations (read and write), Vulcan design databases, Datamine surfaces and strings, block models (Datamine, Vulcan CSV, Vulcan BMF, Micromine, Surpac), GeoJSON and borehole telemetry (including Boretrak surveys)
- **Read-only (import only) — vendor write withheld by policy:** Deswik DUF (`.duf`)
- **Not supported:** Orica SPF export, DetNet `.vs3` binary

> **Status legend used in the tables below**
>
> - **Yes** — registered and verified against real third-party files.
> - **Yes (untested)** — registered and runs without errors, but has not
>   yet been round-tripped against the vendor's own software. Treat
>   output as preliminary and please report back if you exchange files
>   successfully or unsuccessfully.
> - **Yes (experimental)** — registered but with known coverage gaps;
>   see the row's notes.
> - **—** — not supported in that direction.

---

## Blasting

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| Blast Hole CSV | `.csv`, `.txt` | Yes | Yes | Import accepts 4 / 7 / 9 / 12 / 14 / 29 / 30 / 31 / 32 / 35 column files. Export presets: 4 / 7 / 9 / 12 / 14 / 30 / 32 / 35 columns. |
| Measured Data | `.csv` | Yes | Yes | Measured mass, length and comment for existing holes. |
| Custom CSV | `.csv`, `.txt` | Yes | Yes | Field-mapping with smart row detection on import; user-defined column order on export. |
| Charging CSV | `.csv` | — | Yes | Charging Summary, Charging Detail, Charging Primers or Charging Timing. |
| Orica ShotPlus SPF | `.spf` | Yes | — | ZIP archive containing XML blast data. SPF export is not implemented. |
| Paradigm Terra | `.blst` | Yes | — | Holes, monitors and annotations. |
| Borehole Telemetry | `.csv`, `.txt`, `.dm4`, `.rhd`, `.dat`, `.json` | Yes | — | Downhole survey (depth / heading / inclination) turned into hole paths. Reads survey CSVs and Boretrak `.dm4`, raw (`.rhd` / `.dat`) and JSON surveys. On the **Miscellaneous** tab. |

See: [CSV Formats](../importing/csv-formats.md) ·
[CSV Export](../exporting/csv-export.md)

---

## CAD

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| Kirra KAD | `.kad`, `.txt` | Yes | Yes | Native Kirra format — point, line, poly, circle, text. |
| Kirra KAP | `.kap` | Yes | Yes | Complete project — the blast, drawings, surfaces, imagery, point clouds, block models, every library and your work settings. Saving asks whether to include block models and point clouds, and shows their size. |
| Kirra KAT | `.kat` | Yes | Yes | Site template — everything in a KAP except the blast (libraries and work settings). |
| DXF | `.dxf` | Yes | Yes | Import reads ASCII DXF: POINT, INSERT, LINE, POLYLINE, LWPOLYLINE, ARC, CIRCLE, ELLIPSE, TEXT, MTEXT and 3DFACE / polyface meshes — see [DXF Import](../importing/dxf.md). Export writes one ASCII DXF holding any mix of blast holes (standard 2-layer or Vulcan-tagged), KAD drawings and 3DFACE surfaces. |
| DXF Surface (3DFACE) | `.dxf` | — | Yes | One `.dxf` per visible surface. On the **Surfaces / Mesh** tab. |
| Geometry CSV | `.csv`, `.txt` | Yes | Yes | Custom x,y,z or id,x,y,z CSV — points, lines, polygons, circles, text (boretrack, MWD, survey strings). |
| DWG | `.dwg` | Yes (experimental) | — | R2010 / R2013 / R2018 only — drawings, 3DFACE meshes and MTEXT. R2007 and earlier are not supported. |
| Transform (reproject CRS) | `.dxf`, `.csv`, `.kad`, `.obj`, point clouds | Yes | — | DXF, Geometry CSV, KAD, OBJ and point cloud imports with a source → target coordinate reprojection. |

See: [DXF Import](../importing/dxf.md) ·
[DXF Export](../exporting/dxf-export.md)

---

## GIS

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| ESRI Shapefile | `.shp`, `.zip` (in/out) | Yes | Yes | Point, MultiPoint, PolyLine, Polygon, including Z and M variants. Import: select the `.shp` with its `.shx`, `.dbf` and `.prj`, or a `.zip` of them. Export bundles `.shp / .shx / .dbf / .prj` as a ZIP. |
| GeoTIFF (raster) | `.tif`, `.tiff` | Yes | — | Elevation rasters and RGB / RGBA imagery. Reads the file's coordinate system; a picture you convert is redrawn onto your system's grid. See [GeoTIFF / Image](../importing/surfaces-and-point-clouds.md#geotiff--image). |
| ERDAS ECW | `.ecw` | Yes | — | Orthophoto imagery, version 2. Overview plus full detail as you zoom in; transparent black, white or colour; clip to a polygon. See [ECW Imagery](../importing/ecw-imagery.md). |
| GeoTIFF export | `.tif` + `.prj` | — | Yes | Coloured image of each visible surface, as shown in Kirra, and of each visible image. Shows each file's size before exporting. |
| Elevation GeoTIFF export | `.tif` + `.prj` | — | Yes | Single-band elevation raster of each visible surface, in the coordinate system you pick. |
| KML / KMZ | `.kml`, `.kmz` | Yes | Yes | Google Earth — blast holes and geometry. |
| GeoJSON | `.geojson`, `.json` | Yes | Yes | Drawings — points, lines, polygons, circles, text. Import projects longitude / latitude into your project; export in project coordinates or WGS84. See [GeoJSON](../importing/other-formats.md#geojson). |

See: [GeoTIFF Export](../exporting/geotiff-export.md) ·
[Other Import Formats](../importing/other-formats.md)

---

## Point Cloud / LiDAR

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| ASPRS LAS / LAZ | `.las`, `.laz` | Yes | Yes (`.las`, `.laz`) | LAS versions 1.0 to 1.4. Compressed `.laz` (LASzip point formats 0–3 and 6–8) imports like `.las`. Imports as a [point cloud](../surfaces/point-clouds.md) by default, or as KAD points or a surface. Export writes LAS or compressed LAZ, version 1.2 or 1.4, chosen in the **LAS Point Cloud** row's drop-down, including visible point clouds; the point format follows the data, so colour, GPS time and classes are kept (see [LAS](../exporting/other-formats.md#las-lidar)). |
| Point Cloud (generic) | `.csv`, `.xyz`, `.txt`, `.pts`, `.ptx` | Yes | — | Auto-detects optional RGB / intensity columns. Import as a [point cloud](../surfaces/point-clouds.md), KAD points or a triangulated surface; files over 1,000,000 points start on a point cloud. |
| Point Cloud XYZ export | `.xyz`, `.txt` | — | Yes | `X Y Z` or `X Y Z R G B`. |
| Point Cloud CSV export | `.csv` | — | Yes | `X,Y,Z` or `X,Y,Z,R,G,B`. |
| Point Cloud PTS export | `.pts` | — | Yes | Count header, `X Y Z I R G B`. |
| Point Cloud PTX export | `.ptx` | — | Yes | Leica scanner single-scan layout. |

---

## 3D Mesh

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| Wavefront OBJ | `.obj` | Yes | Yes | Vertices, faces, UVs, normals, materials. Export writes one `.obj` per visible surface; **Baked OBJ** keeps textures and materials (OBJ + MTL + images). |
| PLY | `.ply` | Yes | — | Text (ASCII) PLY only, read as points and re-triangulated. Faces and colours are not kept. |
| glTF / GLB | `.gltf`, `.glb` (in) / `.glb` (out) | Yes | Yes | Meshes, textures, materials. Export is GLB only — one per visible surface, or **Baked GLB** with textures. |
| Vulcan Triangulation | `.00t` | Yes | Yes | Maptek Vulcan triangulated surface (single file). One `.00t` per visible surface on export. |
| Datamine Surface | `.dm` (pt + tr) | Yes | — | Datamine wireframe — select both the points and triangles `.dm` files. |

See: [3D Mesh Import](../importing/3d-mesh.md) ·
[GLTF / GLB Export](../exporting/gltf-export.md)

---

## Mining Software

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| MineStar AQM | `.csv` | — | Yes | Dynamic column ordering. |
| Maptek Vulcan ARCH_D | `.arch_d` | Yes | Yes (untested) | Design file — blast holes, lines, text. **Export has not yet been round-tripped against Vulcan** — please verify before relying on it for production. |
| Maptek Vulcan Design Database | `.dgd.isis` | Yes (read-only) | — | Pick the layers to load; blasts import with their Vulcan hole attributes. Export back to Vulcan through ARCH_D. |
| Surpac STR | `.str` | Yes | Yes | Strings — blast holes and KAD entities. |
| Surpac DTM | `.dtm` | Yes | Yes | Digital Terrain Model — point cloud. |
| Surpac Surface (DTM + STR) | `.dtm`, `.str` | Yes | Yes | Triangulated surface from a DTM + STR pair. Export writes one pair per visible surface. |
| Micromine STR | `.str` | Yes | Yes | Micromine strings, Extended Data or plain text — polylines, rings and points. Text is not exported. Not the same format as a Surpac `.str`. |
| Datamine strings | `.dm` | Yes | — | One Datamine string file — polylines, rings and points. Asks for the project units. See [Datamine Strings](../importing/cad-formats.md#datamine-strings). |
| 12d Archive | `.12da`, `.12daz` | Yes | — | 12d Solutions text interchange — TINs, trimeshes, strings and polylines. |
| Epiroc Surface Manager | `.geofence`, `.hazard`, `.sockets`, `.txt` | Yes | Yes | Y, X coordinate files. |
| Epiroc IREDES XML | `.xml` | Yes | Yes | Drill plan exchange. |
| CBLAST | `.csv` | Yes | Yes | 4 records per hole: HOLE, PRODUCT, DETONATOR, STRATA. |
| Datavis DBS *(legacy)* | `.sgf` | Yes | — | Datavis Drill & Blast Software blast, a format no longer in use — supplied to view historic files. Imports holes with their subdrill, decks, primers, boosters and downhole detonators; the products go to the Product Manager. The files hold no surface ties. On the **Legacy** tab. See [Other Import Formats](../importing/other-formats.md#datavis-dbs-legacy). |
| ShotPlan 3 *(legacy)* | `.xel` | Yes | Yes | SHOTPlan v3.0 blast plan, a DOS-era format no longer in use — supplied to view historic files. Imports holes, dummy holes, surface ties with their delays, benches, boundary and text. Export writes holes and ties only. See [Other Import Formats](../importing/other-formats.md#shotplan-3-legacy). |
| Deswik DUF | `.duf` | Yes (read-only) | — | Linework import, verified 2026-06-24 against a matching `.str` / `.dtm` pair (100% of STR points found byte-exact in the DUF). Export is intentionally withheld — DUF is a paid-software (Deswik) format. |

See: [Surpac DTM / STR](../importing/surpac-dtm-str.md) ·
[Other Import Formats](../importing/other-formats.md) ·
[Other Export Formats](../exporting/other-formats.md)

---

## Electronic Timing

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| Davey Bickford BPD | `.bpd` | Yes | Yes | Blast plan. Coordinates in latitude / longitude need a projection on import. |
| Orica i-kon IKN | `.ikn` | — | Yes (untested) | ZIP wrapper around `TimingPlan.xml`. **Export has not yet been verified against an Orica i-kon logger / SHOTPlus** — treat as preliminary. |
| DetNet DigiShot 4G / ParVS3 | `.parvs3` | Yes | Yes | CSV-formatted, same layout both directions. The `.parvs3` extension keeps it apart from other CSV formats. |
| DetNet ViewShot Text | `.vxt` | Yes | Yes | ASCII companion to `.vs3`. **`.vs3` binary is intentionally not supported** — re-save to `.vxt` from ViewShot before importing. |

Electronic timing exports use the **Electronic Timing** row on the **Blasts** tab of the Export dialog. It picks **Davey BPD**, **Orica IKN** or **DetNet CSV** from your blast's detonator system; you can override the choice in the row's dropdown.

See: [Electronic Timing Constructs](../blast-design/electronic-timing-constructs.md)

---

## Fleet Management

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| Wenco NAV ASCII | `.nav` | Yes | Yes | TEXT, POINT, LINE entities. |

---

## Geology (Block Models)

| Format | Extensions | Import | Export | Notes |
|---|---|:---:|:---:|---|
| Datamine block model | `.dm` | Yes | — | Large files are streamed. Export shows as **Coming soon**. |
| Vulcan CSV block model | `.csv`, `.txt` | Yes | Yes | Vulcan CSV with its Model Origin preamble. Large files are streamed. Exported from the Load Block Model dialog — see below. |
| Vulcan BMF block model | `.bmf` | Yes (read-only) | — | Vulcan native block model, regularised or sub-blocked. |
| Micromine block model | `.dat` | Yes | — | Micromine Extended Data block model, including rotated and sub-blocked models. Large files are streamed. |
| Surpac block model | `.mdl` | Yes (read-only) | — | Surpac octree block model, each block at its own size, including rotated and sub-blocked models. Large files are streamed. |

Any loaded block model — whatever its source format — can be saved as a Vulcan CSV,
either whole or limited to a section: use the **Export** button in the Load Block Model
dialog, or **Save** on the **Block Model — Vulcan CSV** row of the Export dialog's
**Geology** tab. The other Geology rows show **Coming soon**. See
[Export a Section and Build Solids](../block-models/export-and-solids.md).

---

## Files in feet or yards

Kirra works in metres. These formats can be read or written in feet, and some in yards
too. Each is set by the file or in its dialog, whatever [units Kirra shows](../working-in-kirra/units.md).

| Format | Import | Export | Where it's set |
|---|---|---|---|
| Custom CSV (blast holes) | Metres, international feet, US survey feet | Same | **File units** on the preset bar. See [CSV Formats](../importing/csv-formats.md#file-units) and [CSV Export](../exporting/csv-export.md#file-units) |
| DXF | Feet, US survey feet or yards, read from the file's `$INSUNITS`; an older DXF with no unit code asks | Metres, international feet, US survey feet | Import: automatic, see [DXF Import](../importing/dxf.md#drawings-in-feet-or-yards). Export: **File units**, see [DXF Export](../exporting/dxf-export.md#file-units) |
| Point clouds (`.xyz`, `.txt`, `.csv`, `.pts`, `.ptx`, text `.ply`) | Metres, international feet, US survey feet | — | **File units:** in **Import Point Cloud**. See [Point files in feet](../importing/surfaces-and-point-clouds.md#point-files-in-feet) |
| Vulcan ARCH_D | Metres, yards, feet | Same | **Project units**, or **Load project .dg1**. See [Vulcan project units](../importing/cad-formats.md#vulcan-project-units) |
| Vulcan Design Database | Metres, yards, feet | — | **Project units**, or **Load project .dg1** |
| Micromine STR | Metres, international feet, US survey feet, yards | Same | **Micromine STR — Project units**, asked on import and export. See [Other CAD Formats](../importing/cad-formats.md#micromine-str) |
| Datamine wireframe (`.dm` pair) | Metres, international feet, US survey feet, yards | — | **Datamine wireframe — Project units**. See [Surfaces and Point Clouds](../importing/surfaces-and-point-clouds.md#datamine-surface) |
| Datamine strings (`.dm`) | Metres, international feet, US survey feet, yards | — | **Datamine strings — Project units**, shared with the wireframe choice. See [Datamine Strings](../importing/cad-formats.md#datamine-strings) |
| ESRI `.prj` skewed mine grid | The `.prj`'s own unit | — | Read from the `.prj`. See [CRS Library](../analysis/crs-library.md#notes) |
| Surpac STR holes | Metres, international feet, US survey feet, yards; diameter in inches for feet or yards | Same | **Project units** in the descriptor mapping and in **STR Holes — export field order**. See [Surpac STR / DTM](../importing/surpac-dtm-str.md#str-holes) |
| Surpac STR drawings, Surpac surfaces | Metres, international feet, US survey feet, yards | Same | **Surpac STR — Project units** / **Surpac surface — Project units** |
| OBJ, GLTF / GLB surfaces | Metres, international feet, US survey feet, yards | Same | **OBJ surface — Project units** / **GLTF surface — Project units** |
| PLY surfaces | Metres, international feet, US survey feet, yards | — | **PLY surface — Project units** |
| LAS / LAZ point clouds | Metres, international feet, US survey feet, picked from the file's coordinate system | Metres, international feet, US survey feet, yards | Import: **Coordinates in**, see [LAS files in feet](../importing/surfaces-and-point-clouds.md#las-files-in-feet). Export: **LAS point cloud — Project units** |
| ESRI Shapefile | Metres, international feet, US survey feet, picked from the `.prj` | — | **Coordinates in** in **Import ESRI Shapefile** |
| MineSight `.msr` | Metres, international feet, US survey feet, yards | — | **MineSight — Project units** |
| DetNet ViewShot `.vxt` | A feet file: international or US survey foot for coordinates; diameters in inches | Metres, international feet, US survey feet | **ViewShot VXT — Project units** |
| GeoTIFF | — | The unit of the EPSG code you pick: a feet system writes feet | Automatic, see [GeoTIFF Export](../exporting/geotiff-export.md#what-gets-exported) |

**Holes CSV / TXT (preset columns)** always writes metres. Formats not in this table have no
units setting.

---

## Untested exports — please verify before production use

These formats are registered and produce files without errors, but they
**have not yet been round-tripped against the vendor's own software**
in real-world testing. The output may be subtly off (units, axis
swaps, missing metadata, header quirks) until someone exchanges a file
end-to-end.

| Format | Direction | What still needs verification |
|---|---|---|
| Maptek Vulcan ARCH_D (`.arch_d`) | Export | Re-import in Vulcan to confirm hole geometry, layer name, and any vendor-specific Attr templates are preserved, and that a feet or yard export loads at the right size in a feet or yard project. |
| Orica i-kon IKN (`.ikn`) | Export | Load into an Orica i-kon logger / SHOTPlus and verify the `TimingPlan.xml` schema, hole IDs, and delays are accepted. |
| **Other formats may also be untested** | — | If you successfully (or unsuccessfully) exchange a file with a third-party system, please tell us with the **Report** or **Request** button on the welcome dialog that opens when Kirra starts, so this list can be kept honest. |

If you are documenting a new format and you have not yet verified it
against the vendor's tooling, mark it **"Yes (untested)"** in the
matrix above rather than plain **"Yes"**.

---

## Disabled or partial formats

These formats are not available, or only in one direction:

| Format | Status |
|---|---|
| Deswik DUF export (`.duf`) | DUF **import** works (read-only). Export is intentionally not offered — DUF is a paid-software (Deswik) format. |
| Orica ShotPlus SPF writer | SPF read works; write is not implemented. |
| DetNet `.vs3` binary | Not supported. Save as `.vxt` in ViewShot and import that instead. |

---

## How extensions resolve when there is overlap

Some extensions (notably `.csv` and `.dxf`) are claimed by multiple
parsers. Kirra resolves these with a combination of:

1. **The Import dialog row you clicked** — e.g. the **CBLAST** row on the
   **Blasts** tab forces the CBLAST importer regardless of the file's contents.
2. **Column count** — for the Blast Hole CSV importer, the column count
   (and any header row) decides which variant is used (4 / 7 / 9 / 12 / 14
   / 29 / 30 / 31 / 32 / 35 columns).
3. **File signature** — DXF auto-detects ASCII vs Binary on the first read,
   and a dropped `.str` file is checked for the Micromine signature before
   it is treated as Surpac.

If you want a specific importer to run, choose the matching Import dialog
row rather than dragging the file onto the canvas.
