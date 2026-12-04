# Connectors Remove

Deletes one tie at a time — a hole-to-hole tie, an extra cord feed, a branch to a trunk, or a
connector placed on a cord run (a **CC**: a DRC, MSC or bridging detonator). Use it to correct a
tie-up without resetting the whole blast.

---

## Remove a tie

1. Click **Connectors Remove** on the **Connect** toolbar. Connector display is switched on.
2. Hover over a tie. The tie a click would remove is highlighted, and the cursor changes to a
   pointer. A connector on a cord run gets a red ring round its symbol.
3. Click the tie line or the connector, or press **Delete** / **Backspace** to remove the
   highlighted tie. Each removal is one **Ctrl+Z** step.
4. The tool stays on. Click the button again to finish.

Click on the line itself — a click on empty ground reads *"No tie under the cursor — click on the
connector line itself."* The pick reaches about 10 pixels either side of a line. Works in 2D and 3D.

---

## What each kind of tie does when removed

| Tie | Result |
|---|---|
| An **extra feed** on a hole (cord ties can feed a hole from several directions) | Only that feed goes |
| A hole's **main tie**, with another feed still reaching the hole | The other feed becomes the main tie |
| A hole's **main tie**, with nothing else feeding it | The hole is left **not connected** — see below |
| A **branch** to a trunk | The hole is taken off the trunk, and its tie goes with it. With nothing else feeding it, it is left **not connected** |
| A **connector on a cord run** (since Kirra 1.1.39.28) | The connector goes; the cord stays |

> **Warning:** Removing a tie changes the times of every hole downstream of it.

### Holes left not connected

Since Kirra 1.1.39.32, a hole whose last tie or branch you remove is left **not connected**. It has
no firing time (**NA**), and the status line says *"Hole … is now not connected."* Re-tie it with
[Tie Connect](tie-connect.md), or put it back on a trunk.

A not-connected hole shows a warning triangle: amber, with a black **!**, up and to the right of the
collar. The triangle:

- shows only while the **Ties** display is on;
- shows only in a blast that has at least one tie, so a pattern not tied yet is not flagged;
- grows and shrinks with the hole size;
- shows in 2D and 3D, and prints.

To list every not-connected hole, open the [Time Window](../analysis/time-window.md) and set
**Chart Mode** to **Not Connected**.

Removing a tie never makes a hole an **initiation point**. Before 1.1.39.32 it did: the hole was
tied to itself and fired at 0 ms. A hole made an initiation point that way stays one until you
remove it with [Self Connect Add IP](initiation-points.md).

A hole on a cord also carries a tie along the cord's chain, under its branch. Connectors Remove
never picks that tie, whether the trunk is shown or hidden. To take a hole off a cord, remove its
branch.

Hidden holes, hidden ties and connectors on a hidden trunk are never picked. If you turn the
**Ties** display off while the tool is on, nothing is picked until you turn it on again.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| *"No tie under the cursor — click on the connector line itself."* | The click missed the line | Zoom in, hover until the tie highlights, then click |
| A hole shows a warning triangle and no time | Its only tie or branch was removed, so it is not connected | Re-tie it with [Tie Connect](tie-connect.md) |
| A hole fires at 0 ms after a tie was removed in an older version | Before 1.1.39.32, removing a hole's last tie made it an initiation point | Remove the initiation point with [Self Connect Add IP](initiation-points.md), then re-tie the hole |

---

## Other ways to use it

| Method | Result |
|---|---|
| **Delete** / **Backspace** while hovering | Removes the highlighted tie |
| Data Explorer → right-click holes → **Reset Connections** | Clears every surface tie on the selected holes at once |
| [Self Connect Add IP](initiation-points.md) on an initiation point | Removes the initiation point instead of a tie |
| Tie the hole again with [Tie Connect](tie-connect.md) | Replaces its tie without removing it first |

---

## Related

- [Tie Connect](tie-connect.md)
- [Initiation Points](initiation-points.md)
- [Timing Sequences](timing-sequences.md)
- [Connect Toolbar](connect-toolbar.md)
