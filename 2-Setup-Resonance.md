# Setup: Resonance

Sound configuration and preset setup for Ionrift Resonance.

## Prerequisites

**Ionrift Library** must be installed, enabled, and indexed before setting up Resonance. If you haven't run the Library setup yet, see the [Core Library guide](1-Setup-Core-Library) first.

## Installation

Install **Ionrift Resonance** from the Foundry VTT package manager.

## Core SFX Pack

Combat sounds ship as a separate free **Core SFX Pack**, not inside the module download. Install it from a zip:

1. Download the Core SFX Pack from the [Ionrift Patreon](https://patreon.com/ionrift) public post (or the public download link on that post).
2. Open **Game Settings > Module Settings > Ionrift Library > Patreon Library**.
3. Click **Import zip** and select the downloaded file.

Direct public download:  
`https://api.ionrift.cloud/packs/public/resonance-core-overlay/latest`

After import, run Attunement and apply the **Ionrift SFX Pack** preset so bindings point at the local files.

## Module Settings

Open **Game Settings > Module Settings** and scroll to **Ionrift Resonance**.

<img src="images/resonance-settings.png" alt="Resonance module settings" width="700" />

| Setting | Purpose |
|---------|---------|
| **Audio Mode** | Choose your core sound configuration (Ionrift SFX, Syrinscape, or Custom) |
| **Resonance Calibration** | Fine-tune sound bindings after initial setup |
| **Get Support** | Link to Ionrift Discord |
| **Enable Debug Logging** | Console logging for sound event troubleshooting |

## Audio Mode Configuration

Click **Configure Audio Mode** from the Resonance settings panel to configure your core sound setup.

<img src="images/resonance-audio-mode.png" alt="Resonance Audio Mode Dialog" width="500" />

1. **Select Mode**: Choose your desired base configuration:
   - **Ionrift Local SFX**: Activates 370+ built-in high-quality sounds. This is the recommended option for most users.
   - **Syrinscape Web API**: Routes commands to your Syrinscape account.
   - **Custom / Manual**: A clean slate for configuring everything yourself.

2. **Save**: Click Save Mode. The settings apply instantly.

After initial setup, use **[Resonance Calibration](3-Resonance-Calibration)** to fine-tune individual sound bindings.

## Sound Packs

Resonance now supports external Sound Pack expansions!
- You can install sound packs via the **Patreon Library** panel or manual `.zip` import.
- Installed sound packs appear under the **Sound Packs** submenu in settings.
- You can toggle individual sound packs on or off without losing your base configuration. Their bindings merge dynamically.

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

1. **Audio Mode Active?** Open Module Settings > Ionrift Resonance. Is Audio Mode set to "Ionrift Local SFX"? If it says "None", select the correct mode.
2. **DnD5e users: Midi-QOL installed?** Resonance needs Midi-QOL for DnD5e automation. Without it, only basic attack roll sounds work.
3. **Midi-QOL workflow settings**: Open Midi-QOL settings > Workflow. Enable "Auto Apply Damage to Target" so HP changes trigger pain/death sounds.
4. **Volume**: Check Foundry's audio settings (Interface volume slider).

### "I see errors in the console"

When reporting errors, include:
1. The full error text (red lines in the Console tab)
2. What you were doing when it happened
3. Your module versions

Post to [Discord](https://discord.gg/vFGXf7Fncj) or open a [GitHub Issue](https://github.com/ionrift-gm/ionrift-resonance/issues).
