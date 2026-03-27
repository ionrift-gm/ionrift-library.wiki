# Setup: Resonance

Sound configuration and preset setup for Ionrift Resonance.

## Prerequisites

**Ionrift Library** must be installed, enabled, and attuned before setting up Resonance. If you haven't run the Library setup yet, see the [Core Library guide](Setup-Core-Library) first.

## Installation

Install **Ionrift Resonance** from the Foundry VTT package manager.

## Module Settings

Open **Game Settings > Module Settings** and scroll to **Ionrift Resonance**.

![Resonance module settings](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-settings.png)

| Setting | Purpose |
|---------|---------|
| **Attunement Protocol** | First-time sound preset and provider setup |
| **Resonance Calibration** | Fine-tune sound bindings after initial setup |
| **Get Support** | Link to Ionrift Discord |
| **Enable Debug Logging** | Console logging for sound event troubleshooting |

## Sound Configuration

Click **Open Attunement Protocol** from the Resonance settings panel to start the sound setup wizard.

1. **Sound Provider**: Choose your audio source. Connect Syrinscape if you have it, or select "Foundry Audio Only" to use local sounds only.

![Resonance wizard - sound provider](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-wizard-provider.png)

2. **Apply Sound Preset**: Select **"Ionrift SFX Pack"** to activate 370+ built-in sounds. This is the step most users are looking for.

![Resonance wizard - preset selection](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-wizard-preset.png)

3. **Final Verification**: Confirm and finish.

Once all steps show "Done", click **Finish Attunement**.

![Resonance wizard - complete](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-wizard-complete.png)

After initial setup, use **[Resonance Calibration](Resonance-Calibration)** to fine-tune individual sound bindings.

## Preset Options

| Preset | Description |
|--------|-------------|
| **Ionrift SFX Pack** | 370+ sounds across combat, weapons, spells, and system events |
| **Keep Current Configuration** | Preserve your existing sound bindings and overrides |
| **Standard Setup (Manual)** | Clean slate for bringing your own sounds via the Calibration UI |

Applying a preset will warn you if you have existing customizations. You can choose to overwrite or cancel.

## Troubleshooting

### "Ionrift Resonance doesn't appear in Module Settings"

The module is crashing during startup before it can register its settings. This usually means a JavaScript error in the init sequence.

1. Press **F12** to open the browser Developer Console
2. Click the **Console** tab
3. Press **F5** to reload the page
4. Look for red error lines mentioning ionrift or resonance

Common causes:
- Missing dependency (Library not installed or disabled)
- Module conflict with another installed module
- Corrupted download (try reinstalling from the package manager)

### "Sounds aren't playing during combat"

Check these in order:

1. **Preset active?** Open Module Settings > Ionrift Resonance. Is the Sound Preset set to "Ionrift SFX Pack"? If it says "None", run the Attunement Protocol again.
2. **DnD5e users: Midi-QOL installed?** Resonance needs Midi-QOL for DnD5e automation. Without it, only basic attack roll sounds work.
3. **Midi-QOL workflow settings**: Open Midi-QOL settings > Workflow. Enable "Auto Apply Damage to Target" so HP changes trigger pain/death sounds.
4. **Volume**: Check Foundry's audio settings (Interface volume slider).

### "I see errors in the console"

When reporting errors, include:
1. The full error text (red lines in the Console tab)
2. What you were doing when it happened
3. Your module versions

Post to [Discord](https://discord.gg/vFGXf7Fncj) or open a [GitHub Issue](https://github.com/ionrift-gm/ionrift-resonance/issues).
