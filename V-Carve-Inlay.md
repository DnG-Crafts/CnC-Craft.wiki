# V-Carve inlay

A V-carve inlay sets one wood into another with tight, crisp edges. The design is V-carved into the main piece as a **pocket**, and a mirrored **plug** is V-carved from a contrasting wood. The plug is flipped over, glued into the pocket, and planed flush.

## Making one

![The V-Carve inlay window, with the mirrored plug made beside the design](images/inlay.png)

1. Draw or import the design (closed shapes or text) and select it.
2. In **Layers**, click **V-Carve inlay…**.
3. Set:
   - **Pocket depth**: how deep the pocket is V-carved (for example 5 mm).
   - **Glue gap**: room left under the plug for glue (for example 1 mm).
   - **Plug clearance**: how far the plug's background stands off the work when it is pressed in (for example 2 mm).
   - **Plug border**: the extra wood around the plug.
4. Press **Make pocket and plug**.

You get:
- **Inlay pocket**: a V-Carve toolpath on your design, cut to the pocket depth.
- **Inlay plug**: a mirrored copy of the design with a border around it, placed beside the original, and a V-Carve toolpath that starts at *pocket depth − glue gap* and goes *clearance* deeper.

The window shows these numbers before you make it.

## Cutting it
1. Cut the **pocket** in the main piece.
2. Cut the **plug** in a separate piece of contrasting wood (the plug sits beside the design and off the stock, so the checks will warn that it is outside the stock; that's expected). Turn the pocket toolpath off while you cut the plug, and the plug toolpath off while you cut the pocket.
3. Spread glue in the pocket, flip the plug over, press or clamp it in, and let it dry.
4. Plane, sand or surface off the plug's back until the inlay is flush.

## Tips
- Use the same V-bit for both, with a fine angle (60° or narrower) for detailed designs.
- Avoid features narrower than the bit can reach at the depth you chose.
- Start with a test piece to fine-tune the glue gap for your wood.
