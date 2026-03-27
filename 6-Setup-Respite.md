# Setup: Respite

Installation and first-run configuration for Ionrift Respite.

## Requirements

- Foundry VTT v12+
- DnD 5e system
- [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) (required)
- [Simple Calendar](https://foundryvtt.com/packages/foundryvtt-simple-calendar) (optional, enables date tracking)

## Installation

1. In Foundry, go to **Add-on Modules > Install Module**.
2. Paste the manifest URL: `https://github.com/ionrift-gm/ionrift-respite/releases/latest/download/module.json`
3. Click **Install**. Enable the module in your world under **Game Settings > Manage Modules**.

## Starting a rest

Two ways to open the rest flow:

- **Chat command** - Type `/respite` in the chat bar.
- **Scene control** - Click the campground icon in the token controls toolbar (left side of the canvas).

![Scene control button](https://media.githubusercontent.com/media/ionrift-gm/ionrift-respite/master/assets/screenshots/button.png)

By default, the module intercepts player long rests. When a player clicks "Long Rest" on their character sheet, Respite opens instead of the standard dialog. Toggle this off in settings if you prefer manual triggers only.

## Module settings

All settings are under **Game Settings > Module Settings > Ionrift Respite**.

| Setting | What it does |
|---------|-------------|
| Default Comfort Level | Comfort tier used when the GM skips the override during setup |
| Intercept Player Rests | Redirects "Long Rest" button clicks through Respite |
| Armor Doff/Don Advisory | Reminds the GM when characters sleep in heavy armor (Xanathar's) |
| Study Activity | Enables the Study tile for identifying items, copying spells, Detect Magic |
| Track Food & Water | Enables the rations phase between Activities and Events |
| Partial Sustenance | Allows half rations without full starvation penalties |
| Content Packs | Enable or disable expansion event packs per terrain |
| Campfire Token Name | Name of the scene token to sync with the campfire light (default: Campfire) |
| Debug Logging | Console diagnostics for troubleshooting (off by default) |

## What happens next

Once a rest starts, it moves through four phases in order. See the **[Respite Rest Flow](6-Respite-Rest-Flow)** guide for a walkthrough of each phase.
