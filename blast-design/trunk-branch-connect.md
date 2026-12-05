# Trunk Branch Connect

Lays a **trunk line** through open ground. Every hole in its swath is tied into the chain, and a
**branch** is drawn from each hole out to the trunk. The firing order is the same as a
[Tie Connect Continuous](tie-connect-continuous.md) run — the difference is that the trunk is kept
as its own line on the plan.

---

## Before you start

The trunk is made of the connector product you have selected:

| Selected chip | Trunk laid |
|---|---|
| **UNDEF** (nothing selected) or **HW** | Harness wire — named `HARN_TRUNK_…` |
| **DC** | Detonating cord — named `CORD_TRUNK_…` |
| **CC** | Refused — a cord connector is spliced into a line, not laid as one |

The **DC** chips are the cord products ticked **Use as surface line** in the
[Product Manager](../charging/product-manager.md#cord-downline-surface-line-or-both).

Click the canvas with a **CC** chip selected and a warning box, **Inline connector selected**,
says: *"You have an inline connector selected (a DRC, MSC or cord connector). It cannot tie in
holes with Trunk & Branch."* It tells you to place the connector with the Connect tool, on the
point of the trunk where it goes, and to lay the trunk with a surface cord. Lay the cord first,
then place the connector with [Tie Connect](tie-connect.md).

Set **Connect Distance (m)** — the half-width of the swath. Default **2.0**. See
[Connector Settings](connector-settings.md).

---

## Lay a trunk

1. Select a connector product chip.
2. Click **Trunk Branch Connect** on the **Connect** toolbar. Connector display is switched on.
3. Click to place trunk vertices. Clicks do **not** snap to holes — the trunk follows the ground
   you click. A click right on a collar picks that hole — unless the hole is hidden or locked.
4. Holes within **Connect Distance** of each new segment are tied in as you go, in order along the
   trunk. A green swath follows the cursor so you can see what the next segment will take.
5. Finish with **Enter**, **Escape**, **double-click** or **right-click**. The status bar reads
   *"Trunk … complete. Click to start another."*

The tool stays on for the next trunk. A vertex placed on open ground takes its height from the
collars around it.

---

## Keys while drawing

| Key | Action |
|---|---|
| **Enter** / **Escape** | Finish the current trunk |
| **Backspace** / **Delete** | Remove the last segment. Holes it tied go back to self-connected |
| **Ctrl+Z** | Ignored while a trunk is part-drawn — use **Backspace** |

Once the trunk is finished, **Ctrl+Z** undoes the whole trunk in one step.

---

## Joining trunks

| First click lands on | Result |
|---|---|
| The free **end** of an existing trunk of the same kind | That trunk is continued: *"Continuing … — click to extend."* A cord trunk can be continued from either end |
| Part-way along a **cord** trunk, with a cord product | A node is added there and the new run is **knotted** to it — signal passes both ways through a knot |
| Part-way along a **harness** trunk | The new run branches from that trunk |

A later click on another cord trunk knots the run to that one too, so cord runs build into a network.

---

## What you get

- A trunk line, named in sequence per blast — for example `HARN_TRUNK_001_…`.
- Each captured hole tied to the hole before it, with the current **Delay Amount**, colour and
  product.
- A branch from each hole to its point on the trunk, coloured by the hole's downhole detonator
  product (or the hole colour if the hole is not charged).
- Moving the trunk later moves the branches with it.

A tie that would loop the chain back on itself is refused: *"… tie(s) would have looped the chain
back on itself — skipped."*

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| **Inline connector selected** opens when you click | A **CC** chip is selected | Pick a **DC** or **HW** chip, or **UNDEF** |
| Your cord has no **DC** chip | Its **Use as surface line** box is off | Tick it, or duplicate the cord and tick it on the copy, in the [Product Manager](../charging/product-manager.md) |
| The trunk grabbed a hole you did not aim at | The click landed on a collar | Click a little further from the hole |
| The trunk has no firing times | Nothing upstream is an initiation point | Use [Self Connect Add IP](initiation-points.md) on the first hole, or on a cord run |
| Holes in the next row were tied | **Connect Distance** is wider than the gap between rows | Lower it, or walk the trunk down the middle of the gap |

---

## Other ways to use it

| Method | Result |
|---|---|
| Right-click a trunk | **Add Initiation**, **Remove Initiation**, **Add Node**, **Remove Node**, **Close Loop** / **Open Loop** (cord only), **Properties** and more. A cord runs through its holes: right-click on a hole opens the hole, so right-click the run between holes for the trunk menu |
| [Tie Connect](tie-connect.md) on a trunk run | Re-attach a hole to the trunk, or place a cord connector inline |
| [Connectors Remove](connectors-remove.md) on a branch | Takes that hole off the trunk |
| [Connectors Remove](connectors-remove.md) on an inline connector | Removes the connector; the cord stays |
| Data Explorer → right-click a trunk → **Convert to Hole Ties** | Turns the trunk into ordinary hole-to-hole ties |

Trunks, branches and their connectors are ties: they are drawn only while the **Ties** display is
on. With it off, nothing picks them: no select, no right-click menu, no snapping, and
[Connectors Remove](connectors-remove.md) leaves them alone. Turn **Ties** on, or click the
trunk's eye in the [Data Explorer](../working-in-kirra/data-explorer.md#trunks), to work on them.

Under its branch, each hole on a cord also carries a zero-delay tie along the cord's chain. It is
not drawn while the trunk exists. Hiding a trunk hides these ties too, on screen and in every print
(since Kirra 1.1.39.30). If the trunk is deleted, they show as ordinary collar-to-collar ties, so no
hole loses its connection.

---

## Related

- [Tie Connect Continuous](tie-connect-continuous.md)
- [Initiation Points](initiation-points.md)
- [Connector Settings](connector-settings.md)
- [Harness Wire Assignment](../charging/harness-wire-assignment.md)
- [Connect Toolbar](connect-toolbar.md)
