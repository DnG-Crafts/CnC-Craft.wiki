# Machine settings

Open them with **Edit → Machine settings…**, the machine settings button on the toolbar, or **Machine settings…** on the Machine tab.

## Your machines

<img src="images/machine-settings.png" width="420" alt="Machine settings"> <img src="images/add-machine.png" width="420" alt="Adding a machine">

Keep a set of settings for each machine you use.
- **Machine** list: your own machines come first under **My machines**. Picking one loads all its settings. Below them is a list of common hobby routers, which only fills in the work area.
- **Add machine…** asks for a name and saves all the settings shown as a new machine.
- **Save changes** stores the current settings (including a changed name) in the machine you picked. A yellow note reminds you when something has changed since you saved.
- **Delete machine** removes it from your list.

## Settings
| Setting | Meaning |
|---|---|
| Clamp height above the stock | How tall your clamps are. The checks make sure rapid moves clear them |
| Machine name | Shown on the Machine tab |
| Work area width (X) / depth (Y) | The machine's cutting area. Bigger jobs are stopped by the checks |
| Z travel | How far Z can move. Deeper jobs are stopped by the checks |
| Safe height above stock | The height for rapid moves between cuts |
| Rapid speed | Used for the time estimate |
| Spindle start delay | A pause after starting the spindle, so it reaches speed before cutting |
| Baud rate | The serial speed (115200 for most controllers) |
| G-code for | The controller style the G-code is written for: GRBL (the default) or one of several other common controller types. It changes the comments, homing, pauses, tool changes and the end of the program |
| Fastest spindle speed / cutting feed | The machine's limits, used by the feeds and speeds calculator |

## Options
- **Home the machine at the start of each job.**
- **Return to the job origin when finished.**
- **Write G-code in inches.**
- **Pause for tool changes (M0)**: stops between tools so you can change the bit and re-zero Z.
- **Write arcs (G2/G3) where cuts follow circles**: gives smoother curves and shorter files. Turn it off for controllers that don't handle arcs.
- **Save a separate G-code file for each tool**: for machines without a tool changer. Save G-code then writes `job_1_T2.nc`, `job_2_T1.nc` and so on, in cutting order.

## Start and end G-code
Lines added at the start and the end of every job, for example to turn on a vacuum, a dust collector or a laser pointer, or to park the machine.
