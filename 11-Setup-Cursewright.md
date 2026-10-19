# Setup: Cursewright

Installation and configuration for Ionrift Cursewright.

> **Cursewright is a premium module** for [Ionrift Patreon](https://patreon.com/ionrift) members at Acolyte tier and above. It installs through Foundry's Add-on Modules with a personal link from the [Module Shelf](https://ionrift.cloud/module-shelf/). It is not in the public Foundry package browser.

## What Cursewright adds

Ionrift Quartermaster includes a **Cursed Item Pool**: masked SRD cursed items in generated loot. On its own, Quartermaster handles masking, identification, and pool management.

Cursewright adds escalation, activation, and narration:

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
| **Curse reveal narration** | - | ✅ Reveal narration, item image changes |
| **Curse Registry Panel** | - | ✅ Campaign-wide curse tracking |
| **Curse Author (Archetypes)**| - | ✅ Homebrew your own cursed items using 4 template archetypes |

## Requirements

- Foundry VTT v12+
- DnD 5e system
- [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) v2.0.0+ (required)
- [Ionrift Quartermaster](https://github.com/ionrift-gm/ionrift-quartermaster) v1.3.0+ (recommended, provides cache generation and the masking infrastructure)

## Installation

1. Install the free **Ionrift Library** module from Foundry's package browser if you don't have it.
2. Go to the [Module Shelf](https://ionrift.cloud/module-shelf/) and click **Connect Patreon**.
3. Next to Cursewright, click **Copy Foundry install link**.
4. In Foundry Setup, open **Add-on Modules > Install Module**, paste the link into the **Manifest URL** field at the bottom and click **Install**.
5. Enable **Ionrift Cursewright** and **Ionrift Library** under **Game Settings > Manage Modules**.

After that, updates show up through Foundry's normal update check. Updates need an active membership.
<!-- VERIFY: lapse behaviour of the personal manifest (cleanup-checklist F1) is not tested yet. -->

The install link is personal to you, so please keep it to yourself. Copying a fresh link replaces the previous one for that module.
<!-- VERIFY: does the previous link stop working as soon as a new one is copied? If so, add "update the link in Foundry if you copy a new one". (install-guide-draft verify item 1) -->

Optional curse archetype overlays unzip into `ionrift-data/overlays/ionrift-cursewright/...`. See [Content Packs](Content-Packs).

Forge walkthrough: [Installing on The Forge](Installing-on-The-Forge).

## How it works

### The three stages

Every cursed item moves through three stages. Players only see what the current stage allows.

**Stage 1: Unidentified.** The item appears completely mundane. A cursed longsword shows as "Longsword" with no magical indicators, no attunement badge, no special description. The player has no reason to suspect anything.

**Stage 2: Lure.** After GM identification (wand click), the item reveals its *lure identity*, what it wants the player to believe it is. "Longsword" becomes "Fine Longsword +1" with a +1 magical bonus, attunement required, and a lure description. The curse is still hidden.

**Stage 3: Revealed.** After the curse activates, the item's true nature is exposed. The name changes, the item image shifts to a darker variant, and the curse description appears. The item becomes sticky: the player cannot delete, unattune, or unequip it without Remove Curse.

### Escalation

Cursewright tracks how the player uses the cursed item. Each use (attack roll, spell cast, potion consumed) advances the escalation counter. As it climbs, the player gets short chat hints:

> *"For a moment, the sword felt heavier than it should."*
> *"A faint ringing in your ears. It fades, but slowly."*

<img src="images/cursewright/cw-escalation-hint.png" alt="Escalation notification — Oathcleaver at Stage 15 of 60 with GM narrative text" width="480" />

The GM receives private notifications tracking the escalation progress. When the threshold is reached, the activation dialog appears.

### GM activation

When an item is ready to activate, the GM sees a dialog with three choices:

<img src="images/cursewright/cw-activation-dialog.png" alt="Activation dialog — Gauntlets of Ogre Power showing curse effects with Apply & Narrate, Silent Activate, and Cancel" width="500" />

- **Apply & Narrate** - Activates the curse and sends a chat narration.
- **Silent Activate** - Activates the curse with no chat message.
- **Cancel** - Dismisses the dialog. The curse will prompt again after further use.

### Sticky guards

Once a curse is active, the item is *stuck*. Players attempting to:
- **Delete** the item → blocked with a notification
- **Unattune** → blocked
- **Unequip** → blocked

Only a GM using Remove Curse (or the `curseBypass` flag) can release a stuck item.

### Deceptive potions

Cursewright includes **poison potions** that use healing-potion names and icons. On a pile, a poisoned "Potion of Greater Healing" has the same name, icon, and stack as a real potion. When consumed, the poison triggers instead.

The GM sees the infection count in the item flags. Players see nothing.

## Curse Author & Archetypes

**Curse Author** attaches an archetype to any Foundry item. From the Curse Registry Panel, pick one of four:

1. **Slow-Burn Equipment**: Standard escalation. Tracks uses or rests until a threshold is reached, then prompts for activation.
2. **Deceptive Consumable**: The poison potion logic. Stacks cleanly with mundane items until consumed.
3. **Combat Trigger**: Activates when a specific combat condition is met (e.g., rolling a natural 1, taking a critical hit).
4. **Devouring Container**: Specialized logic for items like the Maw Satchel that consume other inventory items or gold over time.

Selecting an Archetype injects tracking and escalation for that archetype.

Feel free to share cursed-item homebrew in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

## Curse Registry Panel

The Curse Registry Panel gives the GM a campaign-wide view of all active curses. There are two ways to open it:

1. From Quartermaster's **Cursed Pool** tab, click the **Curse Tracker** button (top-right).
2. From **Module Settings → Ionrift Cursewright**, click **Manage Curses**.

<img src="images/cursewright/cw-curse-registry-access.png" alt="Curse Tracker button in the Cursed Pool tab of Quartermaster" width="420" />

The panel shows tracked curses with full detail: item name, curse type, current exposure, phase progression, and escalation narrative.

<img src="images/cursewright/cw-curse-registry-panel.png" alt="Tracked Curses panel — Gauntlets of Ogre Power and Oathcleaver with exposure meters and action buttons" width="700" />

For each tracked curse, you can:
- **Activate** - trigger the curse immediately
- **Whisper** - send an escalation hint to the player
- **Reference** - open the GM reference journal entry
- Browse the **Infected Stacks** tab to see poisoned item counts across inventories

## Module settings

Cursewright settings are under **Game Settings > Module Settings > Ionrift Cursewright** (GM only).

<img src="images/cursewright/cw-settings-v2.png" alt="Cursewright module settings — Manage Curses, Author Curse, curse badge toggle, Compulsion Automation, and Get Support" width="700" />

| Setting | What it does |
|---------|-------------|
| Cursed Items → Manage Curses | Opens the Curse Registry Panel |
| Author Curse | Opens the Curse Author tool to homebrew cursed items from archetype templates |
| Show Curse Badge on Inventory Items | Displays a small GM-only skull badge on cursed item icons. Players never see this. |
| Compulsion Automation Default | Controls how far Oathcleaver and similar compulsion curses automate rolls. **Ask**: GM confirms each strike with sticky auto-confirm. **GM Confirm**: prompts before each forced action. **Auto**: full automation (legacy). |
| Get Support → Join Discord | Direct link to the Ionrift Discord |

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


## Support

- [Discord](https://discord.gg/vFGXf7Fncj) - Bug reports, questions, feature requests
- [Patreon](https://patreon.com/ionrift) - Dev updates
- [Module Shelf](https://ionrift.cloud/module-shelf/) - Install link for Cursewright
- [Ionrift Wiki home](Home) - Guides for all Ionrift modules
