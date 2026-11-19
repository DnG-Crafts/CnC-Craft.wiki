# Arranging and nesting

These are on the **Arrange** tab, apart from the rubber stamp, which is on **Modify**.

## Objects (front to back)
A list of every shape, front to back.
- Click a name to select it, and Shift-click to add more. This is the easiest way to reach shapes hidden behind others.
- Each row shows the shape's kind (or its text), its size, whether it is grouped, and which toolpaths use it. Type in **Filter** to narrow the list.
- **Lock selected** stops shapes being picked on the design, which is handy for a background or a frame. Use the **Lock / Unlock** button on a row, or **Unlock all**.
- **Mark as clamp** turns the selected shapes into keep-out zones. They are drawn in red, never cut, and the checks stop any cut or low rapid move that would hit them. Draw a rectangle where each clamp sits on your bed, then mark it.

## Nesting

![Box panels nested onto the stock](images/nesting.png)

Packs the selected parts onto the stock in rows to save material. Groups stay together.
- **Spacing**: the gap between parts. Make it at least your bit's width if they are cut with a profile.
- **Edge margin**: the gap kept clear around the stock's edges.
- **Turn parts to lie flat**: lets parts rotate so they pack tighter.

Press **Nest selected**. Parts that don't fit stay where they were, and the status bar says how many.

## Split into tiles

![A design split into two tiles with puzzle-knob joints](images/tiles.png)

For designs bigger than your stock or machine: cuts the selection into a grid of tiles whose seams lock together.
1. Select the whole design.
2. Press **Suggest tiles to fit the stock**, or set **Tiles across × down** yourself. A warning shows if each tile is still bigger than the stock.
3. Choose the **Joints**: *Straight*, *Dovetail* or *Puzzle knob*. Then set the **Joint size** and how often joints appear (**Joints about every**).
4. **Spread tiles apart by** moves the finished tiles apart so each can be cut on its own.
5. Press **Split into tiles**.

## Rubber stamp

![A mirrored rubber stamp made beside the design, with its toolpaths](images/rubber-stamp.png)

On the **Modify** tab. This makes a stamp from the selection: the design mirrored and left raised, the background cut away, a sloped shoulder around it for strength, and a cut-out line, all placed beside the original.
- **Border**: the space around the design.
- **Shoulder**: the width of the sloped support around the raised parts.
- **Relief depth**: how deep the background is cut.
- **Add pocket and cut-out toolpaths**: also makes the toolpaths for the background, the shoulder (V-bit) and the cut-out.
