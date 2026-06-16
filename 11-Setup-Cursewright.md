# Setup: Cursewright

Installation and configuration for Ionrift Cursewright, the premium cursed item engine.

> **Cursewright is a premium module** available to [Ionrift Patreon](https://patreon.com/collection/2221410) subscribers. It installs directly through the Ionrift Library's Patreon overlay — no manifest URL needed.

## What Cursewright adds

Ionrift Quartermaster includes a **Cursed Item Pool**: masked SRD cursed items that blend into generated loot. On its own, Quartermaster handles the basics: masking, identification, and pool management.

Cursewright extends this with the full cursed item lifecycle:

| Feature | Quartermaster alone | With Cursewright |
|---------|-------------------|-----------------|
| Masked cursed items in caches | ✅ | ✅ |
| GM identification (wand click) | ✅ | ✅ |
| Cursed item pool management | ✅ | ✅ |
| **Three-stage curse lifecycle** | - | ✅ Unidentified → Lure → Revealed |
| **Combat-aware escalation** | - | ✅ Usage tracking, player hints |
| **GM activation gates** | - | ✅ Narration dialog with Apply / Silent / Not Yet |
| **Sticky guards** | - | ✅ Players can't delete, unattune, or unequip cursed items |
| **Deceptive poison potions** | - | ✅ Potions that blend into healing stacks |
| **Curse reveal narration** | - | ✅ Atmospheric whispers, item image changes |
| **Curse Registry Panel** | - | ✅ Campaign-wide curse tracking |
| **Curse Author (Archetypes)**| - | ✅ Homebrew your own cursed items using 4 template archetypes |
| **20+ handcrafted recipes** | - | ✅ Including Oathcleaver, Maw Satchel, Hellforged Plate, Lodestone Aegis, and Vigil Robe |

## Requirements

- Foundry VTT v12+
- DnD 5e system
- [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) v2.0.0+ (required)
- [Ionrift Quartermaster](https://github.com/ionrift-gm/ionrift-quartermaster) v1.3.0+ (recommended, provides cache generation and the masking infrastructure)

## Installation

Cursewright installs through the **Ionrift Library Patreon overlay** — no manifest URL or ZIP file required.

1. Ensure **Ionrift Library** is installed and your Patreon account is connected (see [Content & Sound Packs](Content-Packs) for how to connect).
2. In Foundry, open **Game Settings > Module Settings > Ionrift Library**.
3. Click **Open Library** under Patreon Library.
4. Find Cursewright in the Early Access section and click **Install Now**.
5. Foundry will install the module automatically. Enable it in **Game Settings > Manage Modules**.

For Forge hosting, the overlay generates a download link instead of installing directly — follow the **[Early Access on The Forge](Early-Access-on-The-Forge)** guide.

## How it works

### The three stages

Every cursed item moves through three stages. Players only see what the current stage allows.

**Stage 1: Unidentified.** The item appears completely mundane. A cursed longsword shows as "Longsword" with no magical indicators, no attunement badge, no special description. The player has no reason to suspect anything.

**Stage 2: Lure.** After GM identification (wand click), the item reveals its *lure identity*, what it wants the player to believe it is. "Longsword" becomes "Fine Longsword +1" with a +1 magical bonus, attunement required, and an appealing description. The curse is still hidden.

**Stage 3: Revealed.** After the curse activates, the item's true nature is exposed. The name changes, the item image shifts to a darker variant, and the curse description appears. The item becomes sticky: the player cannot delete, unattune, or unequip it without Remove Curse.

### Escalation

Cursewright tracks how the player uses the cursed item. Each use (attack roll, spell cast, potion consumed) advances the escalation counter. As it climbs, the player receives atmospheric whispers in chat:

> *"For a moment, the sword felt heavier than it should."*
> *"A faint ringing in your ears. It fades, but slowly."*

<img src="images/cw-escalation-hint.png" alt="Escalation notification — Oathcleaver at Stage 15 of 60 with GM narrative text" width="480" />

The GM receives private notifications tracking the escalation progress. When the threshold is reached, the activation dialog appears.

### GM activation

When an item is ready to activate, the GM sees a dialog with three choices:

<img src="images/cw-activation-dialog.png" alt="Activation dialog — Gauntlets of Ogre Power showing curse effects with Apply & Narrate, Silent Activate, and Cancel" width="500" />

- **Apply & Narrate** - Activates the curse and sends a dramatic narration to the chat.
- **Silent Activate** - Activates the curse quietly (no chat message). Good for curses that should creep in unnoticed.
- **Cancel** - Dismisses the dialog. The curse will prompt again after further use.

### Sticky guards

Once a curse is active, the item is *stuck*. Players attempting to:
- **Delete** the item → blocked with a notification
- **Unattune** → blocked
- **Unequip** → blocked

Only a GM using Remove Curse (or the `curseBypass` flag) can release a stuck item.

### Deceptive potions

Cursewright includes **poison potions** that masquerade as healing potions. On a pile, a poisoned "Potion of Greater Healing" is indistinguishable from the real thing: same name, same icon, same stack. When consumed, the poison triggers instead.

The GM sees the infection count in the item flags. Players see nothing.

## Curse Author & Archetypes

Cursewright includes an authoring tool to let you homebrew your own cursed items quickly. From the Curse Registry Panel, you can use the **Curse Author** to attach one of four Archetypes to any standard Foundry item:

1. **Slow-Burn Equipment**: Standard escalation. Tracks uses or rests until a threshold is reached, then prompts for activation.
2. **Deceptive Consumable**: The poison potion logic. Stacks cleanly with mundane items until consumed.
3. **Combat Trigger**: Activates when a specific combat condition is met (e.g., rolling a natural 1, taking a critical hit).
4. **Devouring Container**: Specialized logic for items like the Maw Satchel that consume other inventory items or gold over time.

Selecting an Archetype injects the correct tracking macros and escalation logic without you needing to write any code.

## Curse Registry Panel

The Curse Registry Panel gives the GM a campaign-wide view of all active curses. There are two ways to open it:

1. From Quartermaster's **Cursed Pool** tab, click the **Curse Tracker** button (top-right).
2. From **Module Settings → Ionrift Cursewright**, click **Manage Curses**.

<img src="images/cw-curse-registry-access.png" alt="Curse Tracker button in the Cursed Pool tab of Quartermaster" width="420" />

The panel shows tracked curses with full detail: item name, curse type, current exposure, phase progression, and escalation narrative.

<img src="images/cw-curse-registry-panel.png" alt="Tracked Curses panel — Gauntlets of Ogre Power and Oathcleaver with exposure meters and action buttons" width="700" />

For each tracked curse, you can:
- **Activate** - trigger the curse immediately
- **Whisper** - send an escalation hint to the player
- **Reference** - open the GM reference journal entry
- Browse the **Infected Stacks** tab to see poisoned item counts across inventories

## Module settings

Cursewright settings are under **Game Settings > Module Settings > Ionrift Cursewright** (GM only).

<img src="images/cw-settings.png" alt="Cursewright module settings — Manage Curses, Deep Repair, curse badge toggle, and debug options" width="700" />

| Setting | What it does |
|---------|-------------|
| Cursed Items → Manage Curses | Opens the Curse Registry Panel |
| Rebuild Cursed Item Compendium → Deep Repair | Recompiles all recipes, resyncs pool UUIDs, and migrates live cursed items. Use after updates. |
| Show Curse Badge on Inventory Items | Displays a small GM-only skull badge on cursed item icons. Players never see this. |
| Log Oathcleaver Auto-Strike Trace | Debug console trace for the Oathcleaver reaction pipeline. Turn off after debugging. |
| Get Support → Join Discord | Direct link to the Ionrift Discord |
| Wiki / Guides → Open Wiki | Direct link to this wiki |

## Troubleshooting

### "Cursewright doesn't appear in Module Settings"

1. Check that the module installed successfully. Look for it in **Game Settings > Manage Modules**.
2. Ensure **Ionrift Library v2.0.0+** is installed and enabled.
3. Press F12, check the Console tab for red errors mentioning `cursewright`.

### "Cursed items aren't appearing in caches"

Cursewright adds its own recipe compendium, but cache generation is handled by **Quartermaster**. Make sure:
1. Quartermaster v1.3.0+ is installed and enabled.
2. The **Cursed Item Pool** is turned on in Quartermaster's settings.
3. CurseForge has been compiled (recipes must be compiled before they appear in the pool).

### "Players can see curse information"

Curse metadata is stored in the Curse Registry (a GM-restricted world setting), not on the item's flags. Players cannot access it via F12. If you're seeing flags on items during development, run a CurseForge recompilation.

## Support

- [Discord](https://discord.gg/vFGXf7Fncj) - Bug reports, questions, feature requests
- [Patreon](https://patreon.com/ionrift) - Dev updates, EA builds, manifest URLs
- [Ionrift Wiki home](Home) - Guides for all Ionrift modules
