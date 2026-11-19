# Shape tools, live effects and Modify

Select shapes first. Most tools work on the selection.

## Shape tab

### Live effects

![An envelope live effect: drag the handles to bend the shape](images/live-effects.png)

Live effects change a shape but stay adjustable: you can change the numbers, reorder the effects, switch them off or remove them later, and the original shape is kept underneath.

| Effect | What it does |
|---|---|
| Offset | Grows or shrinks the outline |
| Round corners | Rounds every corner by a radius |
| Warp | Arch, bulge, taper, wave, flag and other bends |
| Envelope | Drag the handles on the design to bend the shape freely |
| Simplify | Removes points that hardly change the shape |
| Smooth | Rounds off jagged outlines |
| Radial repeat | Copies turned round a centre |

Select one shape, choose an effect from **Add effect…** and set its numbers. Effects apply in order from the top. To build them into the shape for good, press **Apply for good**. Using another tool that changes the outline also applies them.

### Align
Line up the selection: left, centre, right, top, middle or bottom. With one shape selected, it lines up with the stock.

### Spacing and size
- **Space across / Space down** give equal gaps between the shapes.
- **Same width / Same height / Same size** match the first selected shape.
- **Scale** resizes by a percentage.

### Combine
| Button | Result |
|---|---|
| Weld | Merges overlapping shapes into one outline (Ctrl+W) |
| Subtract | Cuts the other shapes out of the first one |
| Intersect | Keeps only where the shapes overlap |
| Exclude | Keeps the parts that don't overlap |
| Group / Ungroup | Select and move shapes together (Ctrl+G / Ctrl+Shift+G) |
| Offset / Make outline | A new outline grown (positive) or shrunk (negative) by a distance |

### Corners
Set a **Radius**, then **Round** or **Chamfer** every corner of the selection. To do single corners, use the Round and Chamfer buttons at the bottom of the left palette and click the corners.

### Paths
- **Join** connects open lines whose ends touch.
- **Close** closes open shapes.
- **Reverse** reverses the cutting direction.
- **Break apart** splits shapes into their separate outlines.
- **Remove copies** deletes shapes that sit exactly on top of another.
- **To drill points** replaces shapes with a drill point at their centres.
- **Simplify** removes points that hardly change the shape (useful after importing).

### Arrays
- **Grid array…** makes rows and columns of copies with set spacing.
- **Copies around a circle** makes copies over a total angle, around the selection's centre or the stock's centre. They can be turned to face outwards.

### Order
**To front / To back** change the order of shapes, which is also their cutting order within a toolpath. **Select all** and **Invert** are here too.

## Modify panel

<img src="images/modify.png" width="720" alt="The Modify panel">

| Tool | What it does |
|---|---|
| **Warp** | Bends the selection inside its bounds (arch, bulge, taper, wave, flag and more) by an amount |
| **Smooth** | Rounds off jagged outlines, such as traced or imported art |
| **Hatch fill** | Parallel lines across the shapes, at a spacing and angle (optionally crossed), for engraving a fill with a V-bit |
| **Lattice** | Square holes on a grid inside a shape (cell and bar size), for vents, grilles and panels |
| **Dot / hole template** | Evenly spaced holes along the outline or filling the shape, as circles or drill points |
| **Knockout** | The largest selected shape gets a recess, with a gap, where the others sit |
| **Inlay** | A pocket and a matching insert placed to the right, with clearance and an optional mirrored insert |
| **Outlines** | *Contour* draws one cut line around everything at a distance (badges, coasters). *Convex hull* and *Tightest rectangle* draw the smallest wrapping outline |
| **Stencil bridges** | Strips across holes (the middle of O, A, B) so the islands stay attached |
| **Shadow and 3D** | Drop shadows, cast shadows and extruded 3D-looking outlines |
| **Radial repeat** | Copies turned round a point below the shape, like flower petals, optionally welded |
| **Blend** | Select two shapes: in-between shapes morph from one to the other |
| **Clip** | Keeps only what lies inside the largest selected shape |
| **Cut with the line** | Draw a straight line across shapes, select the line and the shapes, then cut |
| **Copy along path** | Copies of the other shapes spaced along the largest one, optionally turned to follow it |
| **Fit into** | Scales the other shapes to fit inside the largest one, with a margin |
| **Dock** | Slides shapes against each other towards one side, with a gap |

The rubber stamp maker is also on the Modify tab (see [Arranging](Arranging.md#rubber-stamp)).
