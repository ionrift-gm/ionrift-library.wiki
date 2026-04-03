# Setup: Waterline

Ionrift Waterline provides automated water detection and shader-based visual effects for Foundry VTT.

## Installation

1. Ensure **[Ionrift Library](https://github.com/ionrift-gm/ionrift-library)** is installed and enabled.
2. Install **Ionrift Waterline** via the Foundry module browser.
3. Enable the module in your World Settings.

## Usage Guide

### 1. Detection
Open the **Regions** palette in the left sidebar. Click the **Water FX** button to open the detection dialog. Waterline will scan your current scene for "water-like" tiles or drawings and offer to create Region overlays.

### 2. Configuration
Once a Water Region is created, you can customize its appearance:
- **Flow Direction:** Standard angle (0-360) for current direction.
- **Wave Presets:** Selection of predefined shaders (Calm, Choppy, Deep).
- **Experimental Features:** Shore waves (SDF-based) are currently experimental and hidden by default in v0.1.0.

## Troubleshooting

- **No Water Detected:** Ensure your map tiles are layered correctly. Manual region creation is always supported if auto-detection fails.
- **Performance:** For large maps with many water regions, use the "Static" preset to reduce GPU load.

---
[wiki home](Home) - [support](https://discord.gg/vFGXf7Fncj)