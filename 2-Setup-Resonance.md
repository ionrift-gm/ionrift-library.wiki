# Setup: Resonance

Sound configuration, Audio Mode selection, and preset setup for Ionrift Resonance.

---

## Prerequisites

**Ionrift Library** must be installed and active before configuring Resonance. See [Setup: Core Library](1-Setup-Core-Library) for core setup.

---

## Installation

Install **Ionrift Resonance** from the Foundry VTT package manager.

---

## Core SFX Pack

Combat audio ships as a separate free **Core SFX Pack** download:

1. Download the Core SFX Pack from the public post on the [Ionrift Patreon](https://patreon.com/ionrift).
2. Unpack the archive so `overlay-manifest.json` resides in:
   ```text
   ionrift-data/overlays/ionrift-resonance/core/
   ```
3. Reload your Foundry world.
4. Open **Audio Mode**, select **Ionrift Local SFX**, and apply the preset to link bindings to local audio files.

---

## Module Settings

Access settings via **Game Settings > Module Settings > Ionrift Resonance**:

<img src="images/resonance/resonance-settings.png" alt="Resonance module settings" width="700" />

| Setting | Purpose |
|---|---|
| **Audio Mode** | Select audio provider: Ionrift Local SFX, Syrinscape, or Custom / Manual. |
| **Resonance Calibration** | Fine-tune sound bindings across combat events, weapon types, spells, and monsters. |
| **Sound Preset Completeness** | Toggle between Core essentials or Full library bindings. |
| **Enable Debug Logging** | Diagnostic console output for audio playback events. |
| **Bug Report** | In-game support reporter bundling audio settings and console logs. |

---

## Audio Mode Configuration

Click **Configure Audio Mode** from the Resonance settings header:

<img src="images/resonance/resonance-audio-mode.png" alt="Resonance Audio Mode Dialog" width="500" />

1. **Ionrift Local SFX:** Standard configuration using local audio packs.
2. **Syrinscape Web API:** Cloud audio integration using your personal Syrinscape auth token.
3. **Custom / Manual:** Blank configuration for setting up custom sound sources.

Click **Save Mode** to apply your selection.

---

## Cross-Module Audio Integrations

Resonance automatically hooks into companion Ionrift modules when active:

- **Ionrift Respite:** Ambient campfire crackle, stoking and kindling audio, whittling sounds, and sleep resolution chimes.
- **Ionrift Quiz Night:** Round start fanfares, countdown clock ticking, pens down cues, answer reveals, and ceremony stingers.

Integrations can be previewed or fine-tuned under the Integrations tab in **Resonance Calibration**.

---

## Related

- [Resonance Calibration](3-Resonance-Calibration): Tuning event tiers, Sound Auditor, and volume sliders.
- [Targeting Sounds Per Creature](5-Targeting-Sounds-Per-Creature): Scoping sounds to specific items or actors.
- [Advanced Diagnostics](4-Advanced-Diagnostics): Troubleshooting audio triggers and taxonomy tags.
- [Setup: Core Library](1-Setup-Core-Library): Core library configuration.
