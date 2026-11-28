<h1 align="center">Alibre Atom 3D 2026 - Parametric CAD and Drawing Suite for Windows 10/11</h1>

<p align="center"><i>Alibre Atom 3D 2026 is a parametric solid modeling environment for Windows 10 and 11 aimed at hobbyists, fabricators and small product teams. This page documents system requirements, configuration paths, keyboard and command-line reference, format behavior and fixes for common Windows issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Alibre Atom 3D 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://shellsolutions83.github.io/alibre-atom-3d-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#format-comparison">Format Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

### What It Does

Alibre Atom 3D 2026 builds constrained 3D part models from 2D sketches, assembles multiple parts with mate constraints, and generates associative 2D technical drawings with dimensions and annotations. The drawing views are linked to the model, so edits propagate to the sheet on regenerate.

### Who It Is For

The build targets single users and small shops doing fabrication, 3D print preparation, jig and fixture design, and iterative product prototypes. Workflow is file-based and local by default; no cloud account is required to model or export.

### What Ships in the Build

The installer deploys the modeling shell, the drawing workspace, a STEP/IGES/SAT/STL translation layer, a bundled template library, and a separate batch/scripting helper. Drawings export to PDF and DXF. Sheet metal, simulation and advanced surfacing are not part of this edition.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 or later |
| CPU | Dual-core x64, 2.0 GHz | Quad-core x64, 3.0 GHz+ |
| RAM | 8 GB | 16 GB for assemblies over 50 parts |
| Display | 1280x800, OpenGL 3.3 | 1920x1080, discrete GPU with 2 GB VRAM |
| Storage | 6 GB free on system drive | SSD with 20 GB free for project and cache |
| Floating point | SSE2 | AVX2 for faster constraint solving |

## Key Features

* **Parametric Sketching** , constrain lines, arcs and splines against dimensions and geometric relations, then edit any driving value to rebuild downstream features.
* **Feature Modeling** , apply extrude, revolve, sweep, loft, fillet, chamfer, shell and hole operations in an ordered history tree.
* **Assembly Mates** , position parts with coincident, concentric, parallel, distance and angle constraints and check for interference.
* **Associative Drawings** , project model views into a sheet with auto-scaled dimensions, section views and bill of materials.
* **Format Translation** , import and export STEP AP203/AP214, IGES, SAT, STL and native AD_PRT/AD_ASM files.
* **Drawing Export** , publish sheets to PDF and DXF at 1:1 scale for laser and waterjet cutting.
* **Design Library** , save reusable features and parts into a local library folder for drag-in reinsertion.
* **Batch Helper** , convert native files to STEP or STL from a script without opening the modeling UI.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%APPDATA%\Alibre\Atom3D 2026\` | User profile, theme, recent files and keyboard map |
| `%APPDATA%\Alibre\Atom3D 2026\Config\appsettings.json` | Global app preferences and update channel |
| `%LOCALAPPDATA%\Alibre\Atom3D 2026\Cache\` | Display cache and GPU shader cache, safe to delete |
| `%LOCALAPPDATA%\Alibre\Atom3D 2026\Logs\` | Session and exporter logs used for support tickets |
| `%PROGRAMDATA%\Alibre\Atom3D 2026\Templates\` | Shared drawing and part templates for all Windows users |
| `%PROGRAMDATA%\Alibre\Atom3D 2026\Libraries\` | Site-wide design library, read-only for standard users |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| Update channel | Stable | Switch to Beta for pre-release builds; applies on next launch |
| Auto-start on login | Disabled | Enable under Preferences, General, Launch |
| Log level | Info | Set to Debug to capture exporter traces, raises disk use |
| Telemetry | Off | Opt-in only; no modeling data is transmitted |
| Undo history depth | 50 steps | Raise to 200 on 16 GB machines for long histories |
| Default export format | STEP AP214 | Change to STL for print-only workflows |
| Sketch snap tolerance | 2 px | Lower to 1 px for precise screen picking on 4K |

## Format Comparison

| Format | Type | Typical file size (50-part assembly) | Round-trip fidelity | When to pick |
|---|---|---|---|---|
| AD_PRT / AD_ASM | Native | 4 to 12 MB | Full history and constraints | Iterating inside Atom 3D |
| STEP AP214 | B-rep neutral | 18 to 40 MB | Solid geometry, no history | Sharing with other CAD |
| IGES | Surface neutral | 25 to 55 MB | Surfaces only, can fragment | Legacy CAM and older tools |
| SAT | ACIS solid | 12 to 30 MB | Solid geometry, moderate | Interop with ACIS-based CAD |
| STL | Mesh | 40 to 120 MB at 0.1 mm | Tessellated, no units | 3D printing and slicers |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| New part | Ctrl+N |
| Open file | Ctrl+O |
| Save | Ctrl+S |
| Start 2D sketch | S |
| Extrude selected profile | E |
| Revolve selected profile | R |
| Toggle isometric view | Ctrl+7 |
| Fit all in window | F |
| Regenerate model and drawing | Ctrl+B |
| Export active document | Ctrl+Shift+E |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--open` | file path | Launch the UI with the specified part or assembly loaded |
| `--batch` | script path | Run a conversion script without the modeling window |
| `--convert` | `step`, `stl`, `iges` | Target format for batch conversion |
| `--outdir` | folder path | Destination folder for converted files |
| `--tessellation` | `0.01` to `1.0` mm | Chord tolerance used for STL output |
| `--log-level` | `info`, `debug`, `warn` | Overrides the configured log level |
| `--norestore` | none | Skip session restore on launch |
| `--safe` | none | Start with hardware acceleration disabled |

```bash
atom3d.exe --batch "C:\scripts\export_job.txt" --convert step --outdir "D:\exports" --log-level debug
```

| Exit Code | Meaning |
|---|---|
| 0 | Completed successfully |
| 1 | Invalid arguments or missing input file |
| 2 | Conversion failed on one or more documents |
| 3 | License check failed |
| 4 | Output folder not writable |

## Troubleshooting

### Viewport renders black or flickers after GPU driver update

The 3D viewport blanks out or shows tearing while the model tree remains responsive.

1. Close Alibre Atom 3D 2026 completely.
2. Relaunch with `atom3d.exe --safe` to force software rendering and confirm the model is intact.
3. Open Preferences, Display, and switch the renderer from Hardware to Compatibility.
4. Roll the GPU driver back one release, or update to the vendor's latest studio driver.
5. Delete `%LOCALAPPDATA%\Alibre\Atom3D 2026\Cache\` and relaunch normally.

### Drawing views show stale geometry after a model edit

Dimensions and projected views do not reflect the latest feature change on the sheet.

1. Save the part or assembly file first.
2. Return to the drawing and press Ctrl+B to regenerate the full tree.
3. If views remain stale, right-click the view and choose Update View.
4. Check that the drawing references the current file path under File, Properties, References.
5. Reopen the drawing if the reference was moved or renamed.

### STEP import stalls or drops faces

Large STEP files take minutes to load, or the imported solid reports missing faces.

1. Confirm the source exported AP214 rather than AP203 with construction geometry.
2. Increase the import healing tolerance under Preferences, Import, Sew Tolerance.
3. Run the import on a machine with 16 GB RAM; monitor Task Manager for memory pressure.
4. Use the Batch helper with `--log-level debug` to capture the failing entity ID.
5. Re-export from the source CAD as SAT if STEP healing continues to fail.

### Batch conversion returns exit code 2

The command-line helper finishes with code 2 and one or more files are skipped.

1. Open the log under `%LOCALAPPDATA%\Alibre\Atom3D 2026\Logs\` and locate the skipped filename.
2. Verify the source file is not open in another session or marked read-only.
3. Confirm `--outdir` points to a folder the current user can write to.
4. Re-run with `--tessellation 0.1` if STL output is the failing step.
5. Process the failed files individually with `--open` to isolate a corrupt document.

## FAQ

### Does Atom 3D 2026 keep drawing dimensions linked to model changes?

Yes. Drawing views are associative by default, so editing a driving dimension in the part regenerates the projected views and their dimensions on Ctrl+B. Detached dimensions can be inserted manually if you need a fixed value.

### Can I run the batch converter on a machine without a full interactive session?

The helper still performs a license check at startup but does not open the modeling window. It runs under a normal user account; a scheduled task with the "run whether user is logged on or not" option is supported as long as the license file is readable by that account.

### What happens to assemblies when a referenced part is renamed outside the app?

The assembly opens with a broken reference and prompts for the new location. Use File, Properties, References to repoint the missing part, or keep parts inside a single project folder so rename operations stay inside the app.

## Notes

Alibre and Alibre Atom 3D are trademarks of Alibre, LLC. Windows is a trademark of Microsoft Corporation. This page documents the 2026 Windows build for reference by end users and administrators; feature availability follows the installed edition and license tier.