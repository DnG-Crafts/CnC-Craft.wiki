# Preview and checks

## Cut preview
**Toolpaths → Preview cut…** opens a window that removes material just as the job will.
- It opens showing the **finished part**. Press **▶ Play** to watch it cut from the start, **⏸ Pause** to stop, **⏮ Restart** to start over, or **⏭ Finished** to jump to the end.
- **Speed** sets how fast it plays (0.25× to 50×).
- **Show toolpaths** draws the tool's path over the material.
- The bar shows progress, the number of moves, the total cutting length and the estimated time.

### Views

![The 3D view](images/preview-3d.png)

![A front section through the part](images/preview-front.png)

| View | |
|---|---|
| **Top** | Looking straight down. Deeper is darker |
| **3D** | Drag to turn, scroll to zoom, right-drag to pan, and double-click to reset |
| **Front / Side** | A slice through the material, to check depths and the shape of V-carves and reliefs. Choose where the slice is taken and how much the depths are exaggerated |

The cube button on the toolbar opens the 3D view directly.

## Checks before cutting

![Checks before cutting](images/checks.png)

**Toolpaths → Check job before cutting…** (or **Check job before cutting…** in Layers). The checks also run by themselves when you press **Start** or **Save G-code**.

**Errors** must be fixed first:
- there's nothing to cut
- a feed or plunge rate is zero
- the job is bigger than the machine's work area, or needs more Z travel than it has
- a rapid move runs into material that is still there (the bit would crash)
- a cut hits a clamp, or the bit passes over a clamp lower than the clamp height
- a drag knife is set to spin

**Warnings** ask you to confirm (**Start anyway** / **Save anyway**):
- no spindle speed set
- a drill bit used for a sideways cut, or a V-bit for a pocket or profile
- a toolpath that makes no moves, or cuts outside the stock
- cutting more than 1 mm into the spoilboard, or deeper than the bit's flute length
- a part cut right through with no tabs (fine if it's held by screws, tape or vacuum)
- the stock is bigger than the work area
- a reminder to clear clamps before surfacing the whole stock

**Check again** reruns the checks after you change something.

## G-code view
**Toolpaths → View G-code…** shows the whole program with the line count and estimated time, and **Copy** puts it on the clipboard.
