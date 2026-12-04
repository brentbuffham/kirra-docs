# Transform KAD

Moves, rotates and scales selected drawings — and selected point-cloud points — by exact amounts,
with a live preview. Type the amounts, or drag the handles of the 3D widget.

![The Transform: 1-1 panel: Across, Along and Z Offset beside Bearing, Pitch and Roll; Scale X, Y, Z and Uniform; Preview Transform and Widget (3D) ticked, Axes set to Selection; buttons Apply & Close, Cancel & Close and Apply](../screenshots/TransformKADDialog.png)
*With **Axes:** set to **Selection**, the first two offsets read **Across:** and **Along:**.*

---

## Transform drawings

1. Select one or more drawings — points, lines, polygons, circles or text (Select toolbar, **K**).
2. Click **Transform KAD** on the **Modify** toolbar. **Transform: …** opens with the drawing's
   name, or the number selected.
3. Type the amounts, or tick **Widget (3D)** and drag its handles. With **Preview Transform**
   on, the drawings move as you go.
4. Finish with one of the three buttons:

   | Button | What it does |
   |---|---|
   | **Apply** | Applies the change and keeps the panel open, ready for the next transform |
   | **Apply & Close** | Applies the change and closes the panel |
   | **Cancel & Close** | Puts back any change not yet applied and closes the panel. **×**, **Escape** and switching the **Transform KAD** button off do the same |

With nothing selected Kirra says *"Select KAD objects (points, lines, polygons, circles, text) or
point-cloud points to transform."* Locked drawings are not moved.

**Point clouds.** Select points in a shown, unlocked [point cloud](../surfaces/point-clouds.md#selecting-points)
first. The dialog is then titled, for example, **Transform: 1,240 point-cloud points**, and the
points move with the drawings. Each cloud's change is its own **Ctrl+Z** step, *"Transform
point-cloud points"*.

---

## Transform one thing after another

The panel stays open after **Apply**, floating, docked or popped out. Select the next drawing
or cloud points, and the panel moves on to them: the centre, the axes and the widget follow the
new selection, its name goes in the title, and the fields start again: offsets and angles at
0, scales at 1. After **Apply** the fields start again the same way, from where the drawings
now are.

- A change you typed but did not apply is never carried to the new selection. Kirra puts it
  back first and says *"New selection: the unapplied transform was put back."*
- With nothing selected, the title reads **Transform: nothing selected** and the fields and
  widget do nothing until you select something.

---

## The fields

| Field | Default | What it does |
|---|---|---|
| **X Offset:**, **Y Offset:**, **Z Offset:** | 0 | Move, in metres. With **Selection** axes, **X Offset:** and **Y Offset:** read **Across:** and **Along:** |
| **Bearing:** | 0 | Rotate in plan, in degrees — positive is clockwise |
| **Pitch:**, **Roll:** | 0 | Tilt, in degrees. **Pitch** turns about the X (or Across) axis, **Roll** about the Y (or Along) axis |
| **Scale X:**, **Scale Y:**, **Scale Z:** | 1 | Stretch along each axis |
| **Uniform:** | 1 | *"Sets X, Y and Z together"* |
| **Preview Transform** | On | Shows the result live |
| **Widget (3D)** | Off | Shows handles in the 3D view — see [The 3D widget](#the-3d-widget) |
| **Axes:** | World | **World** or **Selection** — see [Axes](#axes) |

Kirra scales first, then rotates, then moves — all about the centre of the selection. Kirra
remembers **Widget (3D)** and **Axes:** on this computer.

---

## Axes

**Axes:** sets which way the offsets, pitch and roll work.

| Axes | X / Across | Y / Along | Z / Up |
|---|---|---|---|
| **World** | East | North | Up |
| **Selection** | Square to Along, to its right | The selection's longest direction in plan | Up, still vertical |

Use **Selection** when the thing you are moving does not run north–south or east–west — a
presplit line on a bearing of 040°, or a cloud scanned along it. With World axes, pitch and roll
each tip such a line partly along it and partly across. With **Selection** axes, **Pitch** tips
it end over end and **Roll** tilts it sideways, and **Along** moves it along its own length.

Kirra works out **Along** when the tool opens, after each **Apply**, and for each new selection.
A selection with no long direction — a single point, or a square — uses World axes, and Kirra
says *"The selection has no long direction: using World axes."*

---

## The 3D widget

Tick **Widget (3D)** to put handles on the selection in the 3D view. They sit at the centre of
the selection, on the axes **Axes:** has chosen, and stay the same size on screen as you zoom.

![The Transform panel beside the 3D view, where the widget sits on a surveyed hole path: three thin arrows and three rings around the middle of the line](../screenshots/TransformWidgetSelectionAxes.png)
*The widget on a surveyed hole path, with **Selection** axes: Along runs with the path.*

| Drag | Changes |
|---|---|
| An arrow | The offset along that axis: **X Offset:** / **Across:**, **Y Offset:** / **Along:**, or **Z Offset:** |
| The ring about the vertical | **Bearing:** |
| The ring about X / Across | **Pitch:** |
| The ring about Y / Along | **Roll:** |

The widget only fills in the fields. The preview, **Apply** and undo work exactly as they do
when you type. The widget needs the 3D view; in 2D Kirra says *"The widget needs the 3D view."*

---

## Undo

Each **Apply** is one **Ctrl+Z** step — *"Transform KAD entities"*.

---

## Related

- [Move](move.md) — drag by hand
- [Modify Toolbar](modify-tools.md)
- [Point Clouds](../surfaces/point-clouds.md)
