# Stock and job setup

Open **Setup** on the ribbon.

<img src="images/setup.png" width="360" alt="The Setup tab">

## Material
- **Material**: a name for your notes, such as "oak" or "18 mm plywood".
- **Width (X)**, **Height (Y)**, **Thickness (Z)**: the size of the board you are cutting. Measure the thickness: profiles cut right through by default, using this number.

**Fit the stock around the design** resizes the stock to the design, with a small margin, and moves the design onto it.

## Job origin
Where the machine's zero will be, which must match where you zero the machine before cutting.
- **Z zero is at**: *Top of the stock* (the usual choice; touch the bit off on the top) or *Machine bed* (touch off on the spoilboard; good for boards of uneven thickness that you surface first).
- **X/Y zero is at**: click a corner (or the centre) on the little stock picture, or pick it from the list: front left, front right, back left, back right or centre. The red and green arrows on the design move to show it.

## Display
- **Units**: mm or inch. Every number box in the program follows this. G-code units are set separately in Machine settings.
- **Show grid**, **Show toolpaths on the design**, **Show rapid moves**.

## Warnings
Problems found while making the toolpaths (for example "the tool is too big for this pocket") are listed here.

## Preferences
**Design → Preferences…** (or the Preferences button on the toolbar) opens:
- **Look**: light or dark theme, grid, toolpaths and rapid moves on the design.
- **Units and snapping**: grid size, snap to grid, the arrow-key nudge step, and the touch plate thickness used by **Probe Z**.
- **Files**: the art folder used by the Art tab.
