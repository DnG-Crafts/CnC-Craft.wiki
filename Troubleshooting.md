# Troubleshooting

### I can't select a shape that's behind another one
Click the same spot again: each click picks the next shape underneath. Alt-click skips the front shape. Or pick it from **Arrange → Objects (front to back)**. Locked shapes can't be clicked on the design at all, so unlock them there.

### A toolpath says "produced no cuts" or "the tool is too big"
The bit doesn't fit inside the shape (for an inside profile or pocket), or the shapes are open lines where closed ones are needed. Use a smaller bit, or close the shapes (**Shape → Paths → Close**, or **Join** for touching lines).

### Parts come out the wrong size
Use **Profile** (outside) for parts and **Inside profile** for holes. Check **Leave for finishing** is 0, and that the bit's **Diameter** in the library is right.

### The cut is in the wrong place on the machine
The machine's work zero must match the **Job origin** in Setup (which corner, and whether Z zero is the stock top or the bed). Zero the machine there before you start, and use **⛶ Frame** to check.

### The machine shows Alarm
Home it (**🏠 Home** on the Move tab) or press **🔓 Unlock**. Alarms after a job usually mean a limit switch was hit or the job was stopped. Check that the job fits the work area.

### The checks say a rapid move runs into material
Usually the safe height is too low, or toolpaths are in an order that leaves material where a later rapid move passes. Raise **Safe height** in Machine settings, or change the toolpath order.

### Text or shapes look jagged
Use **Shape → Paths → Simplify** or **Modify → Smooth** on imported art. Keep **Write arcs** on in Machine settings for smooth circles.

### The program file shows no icon
Windows sometimes keeps showing an old blank icon after a rebuild. Refresh the folder, or sign out and back in, and the icon appears.

### Linux: the machine's port isn't listed, or won't open
Your user needs permission to use serial ports. On most systems, add yourself to the `dialout` group (on some it's called `uucp`), then sign out and back in. Plug the machine in before you open the port list.

### macOS: "spincraft can't be opened"
The program isn't signed. Right-click it and choose **Open**, then **Open** again. You only need to do this once.

### Where are my settings?
In `settings.json`: `%APPDATA%\SpinCraft` on Windows, `~/.config/SpinCraft` on Linux, `~/Library/Application Support/SpinCraft` on macOS. Delete it (with SpinCraft closed) to go back to the starting settings.
