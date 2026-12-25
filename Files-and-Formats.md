# Files and formats

| File | Open | Save | Notes |
|---|---|---|---|
| `.scraft` project | ✔ | ✔ | Everything: shapes, toolpaths, stock, reliefs and the tools used. Projects saved as `.ccraft` by earlier versions open too |
| `.svg` | ✔ (import) | ✔ (export) | Curves are turned into smooth outlines. Sizes in mm, inches or px are understood |
| `.dxf` | ✔ (import) | ✔ (export) | Lines, polylines, arcs and circles (convert splines to polylines before saving) |
| `.png`, `.jpg` | ✔ (3D relief) | | Greyscale height: white is high |
| `.stl` | ✔ (3D relief) | | Text or binary, seen from above |
| `.nc`, `.gcode`, `.tap`, `.ngc` | | ✔ | G-code. Optionally one file per tool |
| `tools.json` | ✔ | ✔ | A tool library (Library → Load / Save library…) |

## Saving
- **Save** (Ctrl+S) saves the project. **Save as…** saves a copy under a new name.
- **Increment and save** saves a numbered copy (`job_2`, `job_3`…), so you can keep every version.
- **Export design as SVG / DXF** writes just the shapes, for other design work or laser cutting.

## Opening
- **Open…** (Ctrl+O) opens projects, SVG and DXF files.
- Drag files onto the window to open or import them.
- **Load sample design** opens a small example with toolpaths, to explore.

## Where settings live
Your settings, tool library, saved machines and toolpath templates are saved automatically in `settings.json`, in `%APPDATA%\SpinCraft` on Windows, `~/.config/SpinCraft` on Linux and `~/Library/Application Support/SpinCraft` on macOS. Copy that file to move your setup to another computer.
