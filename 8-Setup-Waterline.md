# Setup: Waterline

Ionrift Waterline renders animated procedural water shaders directly onto Foundry VTT scenes with live-tunable currents, waves, and caustics. Built on native scene Regions, it analyzes polygon geometry to assign fluid archetypes and applies calibrated shaders with zero manual vertex placement.

## Installation

1. Install and enable **[Ionrift Library](https://github.com/ionrift-gm/ionrift-library)**.
2. Install **Ionrift Waterline** via the Foundry module browser or manifest URL.
3. Enable the module in your World Settings.

*Compatibility: Foundry V13 and V14.*

## Water Tools & Detection

Open the **Regions** palette on the canvas controls and select the **Waterline** tool (`fas fa-water`) to open the Waterline Panel.

<img src="images/waterline/waterline-panel-overview.png" alt="Waterline panel showing fluid archetypes, hero sliders, and auto estimation" width="700" />

### Tracing Waterbodies

Click on any water area on your scene battlemap. Waterline uses flood-fill sampling to trace the water boundary automatically and create a scene Region.

- **Shift+Click**: Adds clicked water area to the active region.
- **Ctrl+Click**: Subtracts clicked area from the region.
- **Ctrl+Z**: Undoes the last shape adjustment.
- **Tolerance Slider**: Adjusts pixel matching sensitivity when sampling variations in map art.
- **Region Adoption**: Select an existing scene region drawn by hand and click **Adopt Region** to bind Waterline shaders to it.

### Shape & Flow Estimation

When a new waterbody is created or adopted, Waterline evaluates its geometry:

- **Archetype Estimation**: Analyzes bounding aspect ratio, surface area, and perimeter to assign an archetype (Ocean, Coastline, River, Lake, Pond, or Puddle).
- **Flow Heading Estimation**: Identifies the primary channel direction for rivers and streams, setting the initial current angle automatically.

## Fluid Archetypes & FX Tuning

Select any water region from the Waterline Panel to tune its live shader parameters. Changes reflect immediately on canvas.

### Fluid Archetypes

- **Ocean**: Deep sea chop, directional swell harmonics, and expansive scale.
- **Coastline**: Breaking surf crests, forward shore bow curvature, and retreating swash foam.
- **River**: Directional channel current with turbulent wavelet packets and flow alignment.
- **Lake**: Open water swells with gentle breeze ruffles and wind vectors.
- **Pond**: Concentric shoreline damping, tranquil surface glint, and shallow caustics.
- **Puddle**: Compact rain disturbance rings, micro-ripples, and high transparency.

### Shader Sliders

- **Wave Speed**: Controls the velocity of surface ripples, chop, and swells.
- **Wave Height**: Adjusts vertical crest displacement and light reflection depth.
- **Wave Chop**: Adds secondary high-frequency surface turbulence and crispness.
- **Wave Foam**: Tunes foam concentration along river riffles, shore breaks, and wave crests.
- **Distortion**: Warps the underlying battlemap texture beneath moving water.
- **Scale**: Sets the spatial frequency and size of caustic patterns.
- **Tint Opacity**: Blends the deep water tint over the canvas map.
- **Edge Fade**: Feather width along region perimeters to blend into dry shores.
- **Flow Heading**: Rotatable directional dial (0 to 360 degrees) setting current vector.
- **Eyedropper Tool**: Samples pixel colors directly from the canvas background to match water tints to any cartography, or dial in fantasy fluids (acid pools, blood tarns, murky bayous).
- **Batch Sync**: Applies current slider tuning across all waterbodies sharing the same archetype on the active scene.

## Token Wakes & Ripples

Tokens moving across water emit dynamic expanding wake ripples with fluid displacement.

<img src="images/waterline/waterline-wake-tuning.png" alt="Wake and ripples tuning panel with token motion dampening and wave decay" width="700" />

### Wake Controls

- **Wake Strength**: Peak amplitude of expanding bow and stern waves.
- **Ripple Frequency**: Spacing between concentric wave rings shed during movement.
- **Wave Decay**: How rapidly ripples dissipate after a token comes to a stop.
- **Vertical Elevation Bounds**: Flying tokens with elevation above water level automatically suppress wakes.
- **Per-Token Suppression**: The Token Config sheet provides a **No water ripples** toggle under the Identity tab for levitating, ethereal, or ghostly creatures.

## Module Settings

Access global defaults and rendering behavior in **Game Settings** > **Configure Settings** > **Ionrift Waterline**.

<img src="images/waterline/waterline-settings.png" alt="Waterline module settings in Foundry VTT" width="700" />

- **Performance Tier**: Select High, Balanced, or Low quality to scale shader sample passes for lower-spec GPUs.
- **Token Wakes Enabled**: Global toggle for wake simulation.
- **Sample Rate / Resolution**: Controls offscreen buffer detail for edge-distance and SDF maps.

## Troubleshooting

- **Water detection spills past riverbanks:** Lower the detection tolerance slider before clicking. If map water contains heavy texture or transparency, trace smaller sections with Shift+Click.
- **Water color does not match map art:** Click the eyedropper icon next to Tint Color and click directly on your map's water texture.
- **Shader does not update after moving region:** Foundry regions update dynamically. If an external module moves a region polygon, re-open the Waterline panel or press Refresh on the entity deck.
- **Border walls:** Procedural border walls have moved to **[Ionrift Cartographer](https://github.com/ionrift-gm/ionrift-cartographer)** on the Canvas Walls palette.

---
[wiki home](Home) - [support](https://discord.gg/vFGXf7Fncj)