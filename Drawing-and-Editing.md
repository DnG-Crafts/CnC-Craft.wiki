# Drawing and editing

## Drawing tools
Pick a tool from the left palette, the **Draw** menu, or its key.

| Tool | Key | How to use it |
|---|---|---|
| Select and move | V | Click to select, drag to move, and use the handles to resize, rotate or shear |
| Edit points | N | Drag a shape's points. Double-click an outline to add a point, and press Delete to remove the chosen one |
| Draw lines | L | Click point by point. Click the first point again to close the shape. Double-click, right-click or press Enter to finish an open line. Esc cancels it |
| Rectangle | R | Drag from corner to corner. Hold Shift for a square |
| Ellipse / circle | E | Drag. Hold Shift for a circle |
| Polygon | P | Drag from the centre. Set the number of sides in the number bar while the tool is active |
| Star | S | Drag from the centre. Set the points and inner size in the number bar while the tool is active |
| Text | T | Click where the text should go. It uses the words in the number bar's **Text** box, which you can change while the text is selected |
| Drill point | D | Click to place a point for the Drill toolpath |
| Measure | M | Drag to measure a distance and angle (nothing is added) |
| Trim | | Click a piece of outline between two crossings to remove it |
| Knife | K | Drag a line across shapes to cut them in two |
| Shape Builder | B | Drag across the areas made by overlapping shapes to merge them. Alt-drag removes areas |
| Round corner | | Picked with the **Round** or **Chamfer** buttons at the bottom of the palette. Click corners to round or chamfer them. Shift-click a button to do every corner of the selection |
| Dimension | | Drag to add a dimension line with its length. It is never cut |
| Pan view | H | Drag to move around the design |

Press **Esc** to stop drawing and go back to Select. **Ctrl+Z** undoes anything.

## Selecting
- Click a shape to select it. Shift-click adds or removes shapes. Drag on empty space to select with a box.
- **Click again in the same spot** to cycle through every shape under the pointer, front to back. **Alt-click** skips the front shape straight away.
- **Arrange → Objects** lists every shape, so you can pick ones that sit behind others. Locked shapes can't be clicked on the design.
- **Ctrl+A** selects everything. **Invert** (Shape tab) selects everything else.
- Grouped shapes (Ctrl+G) select and move together. Ctrl+Shift+G ungroups them.

## Handles
A selected shape shows handles. Which ones appear is set by the number bar's **Move / Size / Rotate / Shear** boxes.
- **Corners** resize and keep the proportions. Hold **Ctrl** to stretch freely.
- **Side middles** stretch in one direction.
- **The round handle above** rotates. Hold **Shift** to rotate in 15° steps.
- **The diamond handles** shear (slant).

## Exact sizes and positions
Type numbers into the [number bar](Workspace.md#number-bar). Boxes accept mm or inches, depending on **Setup → Display → Units**.
- **Arrow keys** nudge the selection by the nudge step, **Shift+arrows** by ten steps, and **Ctrl+arrows** by 0.1 mm.
- **PageUp / PageDown** bring a shape forwards or send it backwards. Within one toolpath, shapes are cut back to front.

## Guides, snapping and symmetry

![Ruler guides, four-way symmetry while drawing, and a dimension line](images/guides-symmetry.png)

These are in the **View** menu:
- **Ruler guides:** drag from any ruler onto the design to place a guide line. Drag a guide back onto a ruler to remove it, or use **Clear guides**.
- **Smart guides:** while you move a shape, lines appear when it lines up with the edges or centres of other shapes, and it snaps to them.
- **Snap to objects / Snap to grid:** snap points to other shapes' points and centres, or to the grid.
- **Symmetry:** *Mirror left-right*, *Mirror top-bottom*, *Four-way mirror* or *Radial (mandala)* with a number of copies. Everything you draw is copied about the symmetry centre, which you can set to the stock's or the selection's centre.
- **Dimension tool / Clear dimensions:** measurement labels that stay on the design and are never cut.

## Text
Press **T**, click on the design, and type in the number bar's **Text** box. Choose any installed font, its **Height**, letter spacing (**HSpace**), **Upper Case**, and **Bend** to curve the text around a circle (negative bends it downwards).

## Importing
**File → Import SVG / DXF…** (Ctrl+I), or drag SVG, DXF or project files onto the window. Imported shapes are selected, so you can move or scale them straight away.
