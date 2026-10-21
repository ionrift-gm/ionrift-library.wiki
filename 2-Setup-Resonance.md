# Setup: Resonance

Sound configuration, Audio Mode selection, and preset setup for Ionrift Resonance.

---

## Prerequisites

**Ionrift Library** must be installed and active before configuring Resonance. See [Setup: Core Library](1-Setup-Core-Library) for core setup.

---

## Installation

Install **Ionrift Resonance** from the Foundry VTT package manager.

---

## Sound sources

Resonance does not include sound files. After enabling the module, open **Game Settings > Module Settings > Ionrift Resonance > Configure Audio Mode** to choose where sounds come from:

- **Ionrift Local SFX**: reads a local sound pack placed under `ionrift-data/overlays/ionrift-resonance/{pack-folder}/`. After placing the pack, reload the world, select **Ionrift Local SFX**, and apply the preset. Folder rules: [Content Packs](Content-Packs).
- **Syrinscape Web API**: streams from your own Syrinscape account using your personal auth token.
- **Custom / Manual**: start from a blank configuration and set up your own sound sources. Bindings are tuned in [Resonance Calibration](3-Resonance-Calibration).

---

## Module settings

Access settings via **Game Settings > Module Settings > Ionrift Resonance**:

<img src="images/resonance/resonance-settings.png" alt="Resonance module settings" width="700" />

| Setting | Purpose |
|---|---|
| **Audio Mode** | Select audio provider: Ionrift Local SFX, Syrinscape Web API, or Custom / Manual. |
| **Resonance Calibration** | Fine-tune sound bindings across combat events, weapon types, spells, and monsters. |
| **Sound Preset Completeness** | Toggle between Core essentials or Full library bindings. |
| **Enable Debug Logging** | Diagnostic console output for audio playback events. |
| **Bug Report** | In-game support reporter bundling audio settings and console logs. |

---

## Audio Mode configuration

Click **Configure Audio Mode** from the Resonance settings header:

<img src="images/resonance/resonance-audio-mode.png" alt="Resonance Audio Mode Dialog" width="500" />

1. **Ionrift Local SFX:** Standard configuration using local audio packs.
2. **Syrinscape Web API:** Cloud audio integration using your personal Syrinscape auth token.
3. **Custom / Manual:** Blank configuration for setting up custom sound sources.

Click **Save Mode** to apply your selection.

---

## Cross-module audio integrations

Resonance automatically hooks into companion Ionrift modules when active:

- **Ionrift Respite:** Ambient campfire crackle, stoking and kindling audio, whittling sounds, and sleep resolution chimes.
- **Ionrift Quiz Night:** Round start fanfares, countdown clock ticking, pens down cues, answer reveals, and ceremony stingers.

Integrations can be previewed or fine-tuned under the Integrations tab in **Resonance Calibration**.

---

## Related

- [Resonance Calibration](3-Resonance-Calibration): Tuning event tiers, Sound Auditor, and volume sliders.
- [Targeting Sounds Per Creature](5-Targeting-Sounds-Per-Creature): Scoping sounds to specific items or actors.
- [Setup: Core Library](1-Setup-Core-Library): Core library configuration and creature taxonomy manifest.
