# Machine control

CncCraft talks to GRBL-based controllers over USB, and has a **built-in simulator** so you can try everything without a machine.

## Connecting (Machine tab)

<img src="images/machine-tab.png" width="320" alt="The Machine tab">

1. Plug the machine in and switch it on.
2. Pick its port in the list (press **⟳** to look again), or pick **Simulator**.
3. Press **Connect**. The **Position** box shows the machine's state (Idle, Run, Hold, Alarm…), the work and machine coordinates, and the current feed and spindle speed.

The baud rate and other details are in [Machine settings](Machine-Settings.md). With the simulator, **Simulator speed** (1× to 50×) runs jobs faster than real time.

If the machine says **Alarm** after switching on, home it (**🏠 Home**) or press **🔓 Unlock**.

## Moving and zeroing (Move tab)

<img src="images/move-tab.png" width="320" alt="The Move tab">

- **Step** (0.1 to 50) and **Z step** (0.05 to 5) set how far each jog button moves. **Speed** sets the jogging speed.
- The arrows jog X and Y (including diagonals), and **Z+ / Z-** jog up and down. **XY0** goes back to the work zero.
- **Set X/Y zero**, **Set Z zero** and **Zero all** make the current spot the job origin. It must match the origin chosen in [Setup](Stock-and-Setup.md#job-origin).
- **🏠 Home** runs the homing cycle, **🔓 Unlock** clears an alarm, **Reset** soft-resets the controller, and **Raise Z** lifts to the safe height.
- **Probe Z**: put the touch plate under the bit, attach the clip, set the **Touch plate** thickness, and press **Probe Z**. The bit lowers slowly until it touches, then Z zero is set to the top of your stock.

## Running a job (Machine tab)
- **Spindle**: set a speed and turn it **On** or **Off** by hand.
- **▶ Start** runs the checks and then sends the job. A progress bar shows the lines sent.
- **⏸ Pause / ▶ Resume** pause the machine at once (a feed hold) and carry on.
- **⏹ Stop** stops the job. The red **STOP** on the toolbar works from anywhere.
- **⛶ Frame** traces the outline of everything the bit will cut, at safe height, so you can check that the job fits on the stock and clears the clamps.

### Resume from…

![Resuming at the start of a toolpath](images/resume.png)

After a broken bit, an emergency stop or a power cut:
1. Home the machine and set the work zero **exactly** as before. After changing a bit, zero Z for the new bit.
2. Press **Resume from…**.
3. Choose **Start of a toolpath**, pick a line number, or press **Where the last job stopped**. The window shows the lines around that point, and where the bit will go.
4. Press **▶ Start from here**. CncCraft restores the units and spindle speed, starts the spindle, moves above the spot at safe height, lowers slowly to the right depth, and carries on from that line.

**Save as G-code…** saves the resumed program instead, so you can run it another way.

## Console
The **Console** tab shows everything the machine says, colour-coded. Type a command and press **Send** to talk to the controller directly. **Clear** empties the log.

## Saving G-code instead
**File → Save G-code…** (Ctrl+E) writes the job to a `.nc` file to run from another sender or an SD card. Machine settings can split it into one file per tool and choose the style for your controller.
