# Setup: Waterline

Ionrift Waterline adds animated water overlays and procedural border walls to Foundry VTT maps.

## Installation

1. Ensure **[Ionrift Library](https://github.com/ionrift-gm/ionrift-library)** is installed and enabled.
2. Install **Ionrift Waterline** via the Foundry module browser or manifest URL.
3. Enable the module in your World Settings.

*Note: Waterline is built for Foundry V12+ and is fully V14 ready.*

## Water FX

[![Water FX Demo](https://img.youtube.com/vi/USmx-8CmQGk/maxresdefault.jpg)](https://youtu.be/USmx-8CmQGk)

### Detection

Open the **Regions** palette in the left sidebar. Click the **Water FX** button to open the detection dialog.

Click on water in the map to detect it. Waterline uses flood-fill to trace the water body from the clicked pixel. The tolerance and smoothing controls in the dialog adjust how aggressively it matches neighbouring pixels.

- **Shift+Click** adds more area to the existing region.
- **Ctrl+Click** subtracts area.
- **Ctrl+Z** undoes the last change.

### Configuration

Once a Water Region is created, open its config to customise the shader:

- **Speed, Intensity, Opacity** - core animation controls.
- **Distortion** - how much the background image warps under the overlay.
- **Scale** - size of the caustic pattern.
- **Flow Direction** - angle (0-360) for the current direction.
- **Wake Wobble** - configure the strength and amplitude of dynamic wakes behind moving tokens.
- **Edge Fade** - how sharply the effect fades at region boundaries.
- **Presets** - built-in profiles: River, Lake, Puddle, Coast, Deep Sea. Select one to set all sliders, or save custom profiles per world.

## Border Walls

[![Border Walls Demo](https://img.youtube.com/vi/_zGnOfai5YA/maxresdefault.jpg)](https://youtu.be/_zGnOfai5YA)

Open the **Walls** palette. Click the **Border Walls** button.

The tool generates walls along the canvas edge with noise-based displacement. Configure:

- **Vertex Count** - how many points define the border shape.
- **Amplitude** - how far the noise pushes vertices inward.
- **Jitter** - randomness in vertex spacing.
- **Inset** - how far inside the canvas edge the wall sits.
- **Straight Mode** - toggle for clean straight boundaries (indoor maps).

Click **Generate** to create the walls. They replace any existing border walls.

## Troubleshooting

- **Water not detecting correctly:** Adjust the tolerance slider. Lower values match more strictly, higher values are more permissive. If the map background colour is similar to the water, try clicking closer to the centre of the water body.
- **Overlay looks wrong after resize:** Delete the region and re-detect. The shader maps to the region shape at creation time.

---
[wiki home](Home) - [support](https://discord.gg/vFGXf7Fncj)