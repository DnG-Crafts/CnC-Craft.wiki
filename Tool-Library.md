# Tool library

Open **Library** on the ribbon. The list of bits fills the top of the panel and scrolls. The buttons and the chosen bit's details stay at the bottom.

<img src="images/tool-library.png" width="340" alt="The tool library">

## Tool types
| Type | Used for |
|---|---|
| Flat end mill | Profiles, pockets, surfacing, roughing |
| Ball nose | 3D finishing, fluting, mouldings, texture |
| V-bit | V-carving, chamfers, prisms, inlays, engraving |
| Drill | Drill toolpaths (plunge only) |
| Drag knife | Cutting vinyl, card and thin sheet (no spindle) |
| Thread mill (single point) | Thread milling |

## Adding your bits
### + Add from list…

![Picking bits from the list of common bits](images/tool-list.png)

A list of about 200 common bits, metric and imperial, so your library only holds the bits you own:
- flat end mills (up-cut, 2 and 4 flute), down-cut and compression bits, single-flute bits for plastics and aluminium
- ball noses and tapered ball noses for 3D detail
- V-bits and engraving bits from 20° to 150°
- drills in fractional-inch and metric sizes
- surfacing bits, keyhole, core box, chamfer and corn-cob roughing bits
- drag knives and thread mills

Choose **All**, **Metric** or **Imperial**, pick a kind, or type in **Search** (for example `1/4`, `6 mm`, `down-cut`). Tick the bits you have, then press **Add N tools**. Bits already in your library are shown greyed out as *in your library*, so nothing is added twice. New bits get the next tool numbers and suggested speeds (see below).

### + New tool
Makes a blank tool to fill in yourself.

### Copy, Delete, Load library…, Save library…
Copy makes a duplicate to change. Delete removes the selected bit. Load and Save swap whole libraries as `tools.json` files, which is handy for backups or for sharing between computers.

## Tool details
| Field | Meaning |
|---|---|
| Name, Tool number | The number is written in the G-code (T1, T2…) and shown at tool changes |
| Type, Diameter | The cutting diameter (for V-bits, the widest cut) |
| Tip angle | V-bits and drills |
| Flutes | Number of cutting edges |
| Flute length | How deep the bit can cut. The checks warn if a toolpath goes deeper (0 = not checked) |
| Depth per pass | How deep each pass goes |
| Stepover | How far apart side-by-side passes are, as a % of the diameter |
| Feed rate, Plunge rate, Spindle speed | Speeds |

The chip load (how thick a chip each edge takes) is shown underneath. **New toolpaths copy their speeds from the tool**. Changing the tool afterwards doesn't change toolpaths you already made, except through *Apply to the tool and its toolpaths* in the calculator.

## Feeds & speeds…

![The feeds and speeds calculator](images/feeds.png)

Select a bit and press **Feeds & speeds…**.
1. Pick the **Material**: softwood, hardwood, MDF, plywood, acrylic, HDPE and plastics, foam, aluminium or brass.
2. Pick the **Machine**: *Light* (small desktop), *Medium* (hobby router) or *Heavy* (steel frame or large rails).
3. Compare the suggested spindle speed, feed, plunge, depth per pass and stepover with the current values.
4. Press **Apply to this tool**, or **Apply to the tool and its toolpaths**.

The suggestions respect your machine's fastest spindle speed and feed (set in [Machine settings](Machine-Settings.md)). If the machine can't move fast enough, the spindle speed is lowered to keep the chips the right size. Treat them as a starting point and listen to the cut: squealing or fine dust means go faster or slow the spindle, and chatter means take a shallower pass.
