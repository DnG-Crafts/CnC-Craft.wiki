# The workspace

![The CncCraft window](images/workspace.png)

```
┌ Menu bar ─────────────────────────────────────────────────────────────┐
├ Toolbar ──────────────────────────────────────────────────────────────┤
├ Number bar (position, size, rotation, text, snapping) ───────────────┤
│ Tool   │                                    │ Right panel   │ Ribbon │
│ palette│          Design area               │ (the tab you  │ (tabs) │
│        │   (stock, shapes, toolpaths)       │  picked)      │        │
├ Status bar ───────────────────────────────────────────────────────────┤
```

## Menu bar
- **File:** new, open, save, *Increment and save* (saves job_2, job_3…), save as, import SVG/DXF, export SVG/DXF, save G-code, load the sample design, exit.
- **Edit:** undo and redo, cut, copy, paste, duplicate, delete, select all, machine settings.
- **Draw:** every drawing tool.
- **Arrange:** group and ungroup, align, centre on the stock, flip, rotate 90°, grid array, offset, weld, subtract, intersect.
- **Design:** the Makers, the Modify and Shape tools, round and chamfer corners, join open paths, break apart, exclude, and **Preferences…**.
- **Toolpaths:** check the job, recalculate, preview the cut, view the G-code.
- **Machine:** connect and disconnect, home, unlock, start, pause, resume, stop, frame, machine settings.
- **View:** zoom to the stock, guides, smart guides, snapping, symmetry, dimension tool.
- **Help:** keyboard shortcuts, about.

## Toolbar
Quick buttons for files, undo and redo, clipboard, zoom, the 3D view, the G-code view, machine settings, connect, group and ungroup, flip, and align. Hover over any button to see what it does. The red **STOP** button on the right stops the machine at once.

## Number bar
Shows and edits the selection:
- **XPos / YPos**: where the selection is. The 3×3 dot grid picks which point of the selection the numbers refer to (a corner, an edge middle or the centre).
- **Width / Height**: in your units or in %. The padlock keeps the proportions.
- **Rotate**: the angle used by the rotate buttons beside it.
- **Move / Size / Rotate / Shear**: which handles the design area shows for the selection.
- **Font, Text, Height, HSpace, Upper Case, Bend**: settings for text shapes. Bend curves text around a circle.
- **Snap grid / Snap objects**: snapping while drawing and moving, and the grid size.

## Tool palette (left)
The drawing and editing tools (see [Drawing and editing](Drawing-and-Editing.md)), the combine and array buttons, and the **Round** and **Chamfer** corner buttons with their radius.

## Design area
The brown rectangle is your stock, with a grid. The red and green arrows show the job origin. Rulers run along all four edges. Toolpaths are drawn over the design in their colours, and dashed red lines are rapid moves.
- **Scroll** to zoom. **Middle-drag**, **Space + drag** or the **H** pan tool moves around.
- **Click** to select, **Shift-click** to add to the selection, and **drag on empty space** to select with a box.
- **Click again** on the same spot to pick the next shape underneath, so you can reach shapes hidden behind others.
- **Right-click** for a menu of common actions.

## Ribbon tabs (right)
| Tab | What it's for |
|---|---|
| **Layers** | Toolpaths: add, order and set them up ([Toolpaths](Toolpaths.md)) |
| **Move** | Jogging and zeroing the machine ([Machine control](Machine-Control.md)) |
| **Console** | Messages from the machine, and typing your own commands |
| **Machine** | Connecting, position, spindle, start, pause, stop, frame, resume |
| **Library** | The tool library ([Tool library](Tool-Library.md)) |
| **Art** | The shape library and your art folder ([Shape library and Makers](Art-and-Makers.md)) |
| **Makers** | Generators for boxes, gears, hinges, puzzles, signs, holes and QR codes |
| **Shape** | Live effects and the shape tools ([Shape tools](Shape-Tools.md)) |
| **Modify** | Tools that reshape the selection ([Shape tools](Shape-Tools.md#modify-panel)) |
| **Arrange** | The object list, nesting, tiles ([Arranging](Arranging.md)) |
| **Setup** | Stock size, job origin, units and display ([Stock and setup](Stock-and-Setup.md)) |
| **History** | Every change, so you can jump back to any point |

## Status bar
The pointer position, what is selected and its size, the job's estimated time and number of toolpaths, the last message, and the machine's work position.
