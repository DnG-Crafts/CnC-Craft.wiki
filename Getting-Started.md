# Getting started

## Installing
SpinCraft runs on Windows, Linux and macOS. Download the program for your system from the Releases page and run it. SpinCraft is a single program file: there is nothing to install and nothing else to download.

- **Windows:** run `spincraft.exe`.
- **Linux:** run `spincraft`. To connect a machine over USB, your user needs permission to use serial ports. On most systems you add yourself to the `dialout` group, then sign out and back in.
- **macOS:** the first time, right-click `spincraft` and choose **Open**, because the program isn't signed.

Your settings, tool library and saved machines are kept in a `settings.json` file (see [Files and Formats](Files-and-Formats)).

To build it yourself, install Rust (the stable toolchain) and run `cargo build --release` in the project folder. The program is built as `target/release/spincraft` (`spincraft.exe` on Windows).

## Your first part: a pocketed nameplate
This walk-through makes a 150 × 60 mm plate with a pocket and cuts it out.

### 1. Set up the stock
1. Click **Setup** on the right-hand ribbon.
2. Enter the material's **Width (X)**, **Height (Y)** and **Thickness (Z)**.
3. Under **Job origin**, choose where Z zero is (the top of the stock is usual) and click the corner of the little diagram where you will zero X and Y on the machine.

<img src="images/setup.png" width="360" alt="The Setup tab">

### 2. Draw
1. Press **R** (Rectangle) and drag a rectangle on the stock.
2. In the number bar at the top, type **Width 150** and **Height 60**, then set **XPos** and **YPos** to place it.
3. Draw a smaller rectangle inside it, and round its corners with the **Round** button at the bottom of the left palette (click corners, or Shift-click to round them all).
4. Press **T** for text if you want lettering. Pick the font and height in the number bar.

### 3. Add toolpaths
1. Select the inner rectangle and open **Layers** on the ribbon.
2. Click **Pocket**. A pocket toolpath appears in the list, with settings underneath.
3. Set **Cut depth** (for example 3 mm) and check the tool. The 1/8" flat end mill is a good start.
4. Select the outer rectangle and click **Profile**. It cuts outside the line, through the whole stock. Under **Tabs and entry**, tick **Hold the part with tabs** so the part stays put until the end.

<img src="images/toolpath-settings.png" width="360" alt="Toolpaths in the Layers tab, with the settings of the selected one">

Toolpaths cut from the top of the list down. Use the arrow buttons under the list to change the order, so pockets and inside details are cut before the cut-out.

### 4. Preview and check
1. Choose **Toolpaths → Preview cut…** and press play to watch the material being removed. Switch to **3D** to turn it around.

   ![The cut preview in 3D](images/preview-3d.png)
2. Choose **Toolpaths → Check job before cutting…**. Fix anything marked **Error**, and read the **Warnings**.

   ![Checks before cutting found a clamp in the way](images/checks.png)

### 5. Cut
- **To save the G-code:** choose **File → Save G-code…** (Ctrl+E).
- **To run it from SpinCraft:** open **Machine**, pick the port (or **Simulator** to rehearse) and click **Connect**. On the **Move** tab, home the machine, jog to your origin, and press **Set X/Y zero** and **Set Z zero** (or **Probe Z** with a touch plate). Back on **Machine**, use **⛶ Frame** to trace the job's outline at a safe height, then press **▶ Start**.

<img src="images/move-tab.png" width="300" alt="Jogging and zeroing on the Move tab"> <img src="images/machine-tab.png" width="300" alt="Connecting and running on the Machine tab">

Save the project with **Ctrl+S** (a `.scraft` file), so you can come back and change anything later.
