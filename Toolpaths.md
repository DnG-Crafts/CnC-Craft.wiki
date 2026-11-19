# Toolpaths

A toolpath says how a set of shapes is cut: the operation, the bit, the depth and the speeds. Open **Layers** on the ribbon.

## Making a toolpath
1. Select the shapes on the design.
2. Click an operation under **New:**. The toolpath is added with the shapes assigned, a suitable bit from your library, and that bit's speeds.
3. Adjust its settings underneath the list.

<img src="images/toolpath-settings.png" width="360" alt="The toolpath list and settings">

To change which shapes it cuts later, select them on the design and press **Assign selected**. **Select** highlights the toolpath's shapes.

### The list
- Toolpaths cut **from the top of the list down**. Use **⬆ / ⬇** to change the order, so that pockets, holes and details come before the final cut-out.
- The tick box turns a toolpath off without deleting it.
- **Copy** duplicates a toolpath (for example to cut the same shapes with a finishing bit), and **Remove** deletes it.
- Each toolpath has its own colour on the design.

### Templates
**Save as template** keeps a toolpath's settings. **From template** starts a new toolpath with them for the selected shapes, which saves retyping your favourite settings.

## Settings every toolpath has
| Setting | Meaning |
|---|---|
| Name, Colour | For your reference |
| Operation | Change the type at any time |
| Tool | The bit. Changing it copies the new bit's speeds |
| Start depth | How far below the top the cut starts (0 = the surface) |
| Cut depth | How deep it cuts, measured from the start depth |
| Depth per pass | How much deeper each pass goes |
| Feed rate, Plunge rate, Spindle speed | Speeds |

## Operations

### Profile, Inside profile, Engrave
- **Profile** cuts **outside** closed shapes: parts come out at their drawn size. It cuts the full stock thickness by default.
- **Inside profile** cuts **inside** the line: holes come out at their drawn size.
- **Engrave** cuts **on the line**, and works on open lines too.

Options for profiles:
- **Direction**: *Climb* (cleaner edges on most routers) or *Conventional*.
- **Leave for finishing**: stays this far from the line, so a second pass can clean up.
- **Tabs and entry**: **Hold the part with tabs** (number, width, height). **3D tabs** ramp over the tabs instead of stepping, which is gentler on the bit. **Lead in and out from the waste side** (curved or straight) keeps entry marks off the part. **Overcut** runs past the start so no step is left. **Ramp into the cut** instead of plunging straight down.

Holes are cut before outlines, and the next loop is always the nearest one.

### Pocket
Clears the inside of closed shapes to a depth. Islands (shapes inside shapes) are left standing.
- **Clearing style**: *Offset* (rings following the shape) or *Raster* (back-and-forth lines at a **Raster angle**).
- **Stepover**, **Direction**, **Leave for finishing**.

### Dogbone slot
A pocket (or just its outline) that cuts a little way into every **inside corner**, so square tenons, tabs and box parts fit. Draw the slot at the exact size of the part going into it.
- **Clear the inside**: off cuts only the outline, which is enough for slots cut right through.

### Drill
Plunges at the centre of each shape or drill point. **Peck depth** lifts the bit out every so often to clear chips. Holes are drilled in the shortest order.

### Bore
Spirals down round the wall of each hole with an ordinary end mill, so you can cut any size of hole without a matching drill.
- **Hole diameter**: 0 uses each shape's width.
- **Depth per pass**: how far it goes down on each turn.
- Blind holes get their middle cleared at every level. Through holes just spiral the wall.

### V-Carve
Carves inside closed shapes with a V-bit, going deeper where the shape is wider, so lettering gets crisp, sharp corners.
- **Max depth**: limits the depth on wide areas (0 = no limit).
- **Stepover**, **Direction**.

### Chamfer
Runs a V-bit along an edge to bevel it. Set the **Chamfer width**, and the depth is worked out from the V-bit's angle.

### Prism
Bevels a shape up to a sharp ridge with a V-bit run round its outline, for raised, faceted lettering and shapes. **Set depth for a full prism** works out how deep to go for the sides to meet at the widest part. A shallower cut leaves a flat top. Clear the area around it with a pocket to the same depth.

### Surfacing
Flattens the stock. With **no shapes assigned** it surfaces the whole stock, running off every edge. With shapes, it flattens only inside them. Set the **Stepover** and whether **Rows run** along X or Y. Use your widest flat bit.

### Fluting
Grooves along lines that ramp in (and out), like the flutes on a column. **Ramp**: over the whole length, at the start, or at both ends, with the **Ramp length** and a *Smooth* or *Linear* shape. A ball nose gives classic flutes.

### Keyhole
Hanging slots for screws: it plunges at each shape's centre, runs the slot (**Slot length**, direction up, down, left or right), comes back and lifts out where it went in. Use a keyhole bit.

### Texture

![A carved texture over the whole stock, in the 3D preview](images/texture.png)

Rows of random scallops, like hand-carved texture. Set the longest scallop, the shortest and shallowest as percentages, the overlap, row spacing and angle. **New pattern** shuffles it. With no shapes assigned it textures the whole stock.

### Moulding
Sweeps a cross-section along a path, like a picture-frame moulding or a decorative edge.
1. Draw the **profile**: its top edge is the stock surface, and lower points are cut deeper, at full size.
2. Draw the **rail** that the profile follows: a closed frame or an open line.
3. Select the rail(s) **first** and the profile **last**, then add **Moulding** (or Assign selected).
4. **Profile runs** *Inward* (inside closed rails, or left of open ones) or *Outward*. Set the **Stepover**. A ball nose gives the smoothest finish.

### Thread
Mills screw threads with a single-point thread mill.
- **Inside a hole (nut)** or **Outside a post (bolt)**.
- **Size (major diameter)** (0 = each shape's width) and **Pitch**, or pick from **Common sizes** (M6 to M24, 1/2"-13, 3/4"-10).
- The **Cut depth** is the thread length. Drill or bore the hole first (or cut the post), then thread it.

### Drag knife
Cuts vinyl, card, leather and thin sheet with a drag knife held in the spindle. The spindle stays off.
- **Blade offset**: how far the tip trails behind the holder's centre (printed on the blade, often 0.25 mm).
- **Swivel at corners over**: corners sharper than this get a swivel.
- **Swivel depth**: at those corners the knife lifts to this % of the cut and swings round the corner point, so the blade turns cleanly.

### 3D rough and 3D finish
Carve a 3D relief. See [3D reliefs](3D-Reliefs.md).

### V-Carve inlay…
Makes a matching pocket and plug. See [V-Carve inlay](V-Carve-Inlay.md).

## Tips
- **Order matters:** detail first, cut-outs last, and a roughing bit before a finishing bit.
- **Toolpaths → Recalculate toolpaths** rebuilds everything, although CncCraft normally does this by itself as you edit.
- **Toolpaths → View G-code…** shows and copies the program.
