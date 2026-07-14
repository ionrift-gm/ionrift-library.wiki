# Setup: Respite

Installation and first-run configuration for Ionrift Respite.

## Requirements

- Foundry VTT v12+
- DnD 5e system **or** PF2e, SFRPG, OSE, DnD 3.5e
- [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) (required)
- [Simple Calendar](https://foundryvtt.com/packages/foundryvtt-simple-calendar) (optional, enables date tracking and "already rested today" checks)

## Installation

1. In Foundry, go to **Add-on Modules > Install Module**.
2. Paste the manifest URL: `https://github.com/ionrift-gm/ionrift-respite/releases/latest/download/module.json`
3. Click **Install**. Enable the module in your world under **Game Settings > Manage Modules**.

## Starting a rest

Two ways to open the rest flow:

- **Chat command** - Type `/respite` in the chat bar.
- **Scene control** - Click the campground icon in the token controls toolbar (left side of the canvas).

![Scene control button — the campground icon in the token controls toolbar](images/scene-control-button.png)

By default, the module intercepts player long rests. When a player clicks "Long Rest" on their character sheet, Respite opens instead of the standard dialog. Toggle this off in settings if you prefer manual triggers only.

## Module settings

All settings are under **Game Settings > Module Settings > Ionrift Respite**.

<img src="images/respite-settings-profiles.png" alt="Respite Rest Setup Profiles" width="700" />

### Quick Setup Profiles
Respite includes three core profiles that instantly configure the module's detail level:
- **Simple**: Streamlined rest. Skips the event phase entirely and ignores comfort tracking.
- **Standard**: The intended Respite experience. Full activities, events, and meals, but without granular comfort tracking.
- **Survival**: For gritty campaigns. Activates comfort tiers, terrain penalties, and exhaustion saves.

### Rest Interface Mode
- **Camp stations (place on scene)**: Places a camp directly onto your scene with interactive station tokens. See [Camp and Stations](8-Camp-and-Stations) for details.
- **One window**: A panel-only mode that doesn't rely on a map. All activities, the campfire ceremony, and cooking resolve fully inline. Ideal for theater of the mind campaigns.

### Gameplay

| Setting | What it does | Default |
|---------|-------------|---------|
| Intercept Player Rests | Redirects "Long Rest" and "Short Rest" button clicks through Respite | On |
| Armor Sleep Penalties | Characters sleeping in medium/heavy armor recover fewer Hit Dice and cannot reduce exhaustion (Xanathar's). Characters on watch are exempt. | On |
| Spell Recovery Max Level | Maximum spell slot level recoverable via Arcane Recovery and Natural Recovery. Default matches 2014 rules cap of 5. | 5 |
| Song of Rest Timing | When the Bard's bonus die is applied: end of short rest (strict) or with first Hit Die spend (immediate, per character). | End of rest |
| Short Rest: Max Hit Dice | Homebrew rule. Each Hit Die heals for its maximum roll plus CON modifier instead of rolling. Not RAW. | Off |
| Study Activity | Enables the Study activity during long rests. Requires Arcana or Investigation proficiency. | Off |
| Training Activity | Enables the Training activity during long rests. Characters level 5 and below can train for XP. | On |
| Track Food & Water | Shows the Meal phase during long rests. Characters consume rations and water, with advisories for starvation and dehydration. | On |
| Partial Sustenance | In terrains requiring double rations or water, partial fulfilment grants a benefit instead of a hard fail. | On |
| Lock Player Quantity Controls | Prevents players from adjusting item quantities on their character sheet. The GM can still modify quantities. | Off |
| Lock Attunement to Rest | Players can only attune or de-attune items during an active rest. RAW: attunement requires a short rest. | On |

### Menus

| Menu | What it does |
|------|-------------|
| Diet Profiles | Per-character dietary rules: what each character can eat and drink. Presets for Warforged, Herbivore, etc. |
| Content Packs | Enable or disable event and art expansion packs per terrain. Shows event counts. |
| Reset Rest State | Clears rest locks (including same-day cooldown), stuck rest flow, camp tokens on the active scene, and reloads all clients. |

### Terrain art packs

Free Core Art and themed art packs (Frost & Stone, Dust & Bone) install via **Ionrift Library → Patreon Library → Import zip** after you download the zip from Patreon. They do not use one-click cloud Install. See **[Art Packs](Art-Packs)** for steps and the public Core Art download URL.

Data-only packs (events, cooking plugins without art) can still use one-click Install when Patreon Library offers it.

### Display

| Setting | What it does | Default |
|---------|-------------|---------|
| Ambient AFK HUD | Keeps the party AFK strip visible outside of rest. Toggle off to show it only during rest. | Off |
| Debug Mode | Console diagnostics for troubleshooting. | Off |

| System | Status | What works |
|--------|--------|------------|
| DnD 5e | Full | All activities, recovery, events, campfire, cooking, short rest |
| Pathfinder 2e | Full | Activities, recovery, events, campfire. |
| SFRPG | Full | Activities, recovery, events, campfire. |
| DnD 3.5e | Full | Activities, recovery, events, campfire. |
| OSE | Full | Activities, recovery, events, campfire. |

## What happens next

Once a rest starts, it moves through several phases in order. See the **[Respite Rest Flow](7-Respite-Rest-Flow)** guide for a walkthrough of each phase.
