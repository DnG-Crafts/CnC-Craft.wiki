# 3D reliefs

SpinCraft carves 3D reliefs from a **greyscale picture** or a **3D model**.

## Importing
In **Layers**, click **Import 3D relief…** and choose:
- **A picture (PNG or JPG):** white is the highest point, black the deepest, and the greys are in between. Large pictures are scaled down to keep things quick. The relief fills most of the stock.
- **A 3D model (STL):** the model is seen from above, so its top surface becomes the relief. It keeps its real size (shrunk to fit if it's bigger than the stock), and its height becomes the depth, up to the stock thickness.

The relief appears as a shaded picture inside a frame rectangle. Move and resize the **frame** like any shape, and the relief follows it.

## Carving

![A relief with its 3D rough and 3D finish toolpaths](images/relief.png)

![The carved relief in the 3D preview](images/relief-3d.png)

Use two toolpaths, both with the relief's frame assigned:

### 3D rough
Clears the waste quickly with a **flat end mill**, in level steps (**Depth per pass**). It follows the surface wherever the surface is above the current level, and leaves a little stock for the finish (**Leave for finishing**, 0.5 mm by default).

### 3D finish
Follows the surface in close rows with a **ball nose** for a smooth result. A **Stepover** of 8–15 % of the bit gives a fine finish. Smaller steps are smoother but slower. **Rows run** along X or Y.

### Shared settings
- **Depth**: the relief's depth, shown in both toolpaths. Changing it in one changes it for both.
- **Start depth**: lowers the whole relief below the stock top.
- The bit's shape is taken into account, so the ball or flat bottom never digs into the surface around it.
- The edge of the frame acts like a wall: the bit can't reach past it, so leave some flat background around the subject.

## Tips

The feeds and speeds calculator (Library → Feeds & speeds…) helps pick speeds for the roughing and finishing bits:

![A relief with the feeds and speeds window open](images/relief-feeds.png)

- Soft, blurred pictures carve better than sharp photos. A bit of blur removes noise.
- Preview the job in **3D** (Toolpaths → Preview cut…) before cutting.
- Rough with the biggest flat bit that fits, and finish with the smallest ball nose you have patience for.
