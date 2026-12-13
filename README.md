<h1 align="center">Vectorworks Spotlight - Lighting Design and Documentation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3fb950?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Vectorworks Spotlight - lighting plot software, photometric analysis, fixture management, venue modeling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vectorworks Spotlight on Windows, reference page banner" width="100%"></p>

<h2 align="center">Grab the Installer</h2>

<p align="center">
  <a href="https://alanj89.github.io/vectorworks-spotlight/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Vectorworks Spotlight

Vectorworks Spotlight is a BIM-style design and documentation application from Vectorworks, Inc., aimed at entertainment and lighting professionals. It combines lighting plot drafting, fixture and resource management, photometric analysis, and 3D venue modeling in a single Windows application.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (latest build) | Windows 11 64-bit |
| CPU | 64-bit multi-core Intel or AMD | High-clock quad-core or better |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 compatible, 1 GB VRAM | Dedicated GPU, 4 GB VRAM or more |
| Storage | 10 GB free on SSD | 30 GB free on NVMe SSD |
| Display | 1920 x 1080 | 2560 x 1440 or higher |

## Recipes

### Recipe 1: Create a lighting plot with the Lighting Pipe tool

Lay out a pipe grid and position fixtures in plan view.

1. Open a new document and set the layer scale to 1/4 inch per foot via Document Setup.
2. Select the Lighting Pipe tool in the Spotlight tool set and drag to draw each pipe run.
3. Switch to the Object Info palette and set trim height and pipe label for each run.
4. Insert fixtures from the Resource Manager by dragging symbols onto the pipes.

**Gotcha:** Fixtures dropped outside a pipe's snapped axis will not inherit the pipe's trim height and need manual Z adjustment.

### Recipe 2: Attach and edit fixture data records

Give every fixture a working data record so schedules and counts stay accurate.

1. Select the placed fixture symbols in plan view.
2. Open the Object Info palette and confirm the Instrument record is attached.
3. Fill in channel, universe, position, and purpose fields for each fixture.
4. Run Tools > Reports > Create Report and choose the Instrument Schedule report to verify entries.

**Gotcha:** Symbols converted from generic 3D geometry carry no Instrument record and will be skipped by schedule reports until the record is attached manually.

### Recipe 3: Run a photometric analysis on a stage

Check illumination levels before the rig is built.

1. Place fixtures from a photometric library such as the ETC Source Four or Robe fixtures in the Resource Manager.
2. Aim each fixture using the Focus command in the Object Info palette.
3. Choose Spotlight > Photometric Analysis and set the calculation plane height and grid spacing.
4. Generate the analysis and review the resulting color-coded illuminance plot.
​
**Gotcha:** Fixtures with the beam and field angles left at default values will produce misleading footcandle results, so verify angles against the manufacturer data first.

### Recipe 4: Build a 3D venue and attach truss

Model the stage house and hang truss for clash and sightline checks.

1. Draw walls, floor, and stage deck as 3D solids or extrude profile shapes.
2. Insert truss from the Truss tool and size the segment length to match inventory.
3. Align truss runs to the rigging points and set to the correct trim height.
4. Switch to a perspective view and orbit the model to confirm clearances.
​
**Gotcha:** Truss objects inserted on a 2D-only layer will appear flat in perspective views, so place them on a design layer with 3D geometry.

### Recipe 5: Produce a paperwork package from the drawing

Export a plot, instrument schedule, and channel hookup in one pass.

1. Create a sheet layer with a viewport showing the lighting plot at plotting scale.
2. Add instrument schedule and channel hookup worksheets from the Reports menu.
3. Apply a title block and adjust sheet numbering in the Sheet Layer settings.
4. Publish via File > Publish, selecting PDF as the output format.
​
**Gotcha:** Worksheets placed on a sheet layer without a linked viewport will export as empty grids, so confirm each worksheet references the drawing data.

### Recipe 6: Draft a beam angle and focus chart

Document focus targets and beam spreads for the crew.

1. Select a focused fixture and open the Object Info palette.
2. Confirm the focus point and beam angle under the Light Info section.
3. Use the Label Legend manager to apply a legend showing channel, unit number, and color.
4. Place a rear elevation sheet layer showing focus heights and targets.

**Gotcha:** Changing a fixture's symbol after labeling keeps the old label text unless you refresh labels through the Label Legend settings.

## FAQ

### How do I move a Spotlight file between Windows machines without breaking linked resources?

Use File > Save as Package to bundle textures, symbols, and referenced files, then open the packaged file on the target machine.

### Why are my fixtures missing from the instrument schedule report?

The Instrument record is likely not attached, or the report criteria filter universe or position values that no fixture matches.

### Can I use console file imports to populate channel data?

Spotlight imports fixture and channel data from common console formats through File > Import, mapping channels to the attached Instrument records.

### How do I update photometric data for fixtures from a library?

Open the Lighting Instrument properties, load the manufacturer photometric file (IES format), and re-run the photometric analysis for the affected area.

## Notes

Vectorworks and Spotlight are trademarks of Vectorworks, Inc. Features, interface labels, and system requirements may change across releases; check the vendor documentation for the version you install.

<!-- m:58a15b3a7b -->

