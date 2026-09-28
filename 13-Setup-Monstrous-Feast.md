# Setup: Monstrous Feast

Installation and first-run configuration for Ionrift Monstrous Feast.

Monstrous Feast turns slain creatures into ingredients, tracks what the party has learned in a shared cookbook, and lets the camp cook prepare party meals that apply ActiveEffect buffs. It runs standalone or alongside [Ionrift Respite](6-Setup-Respite).

For the full hunt, butcher, and cook loop, see **[Monstrous Feast: Butchering and Cooking](14-Monstrous-Feast-Butchering-and-Cooking)**.

## Requirements

- Foundry VTT v12+ (verified on v13)
- DnD 5e or Pathfinder 2e
- [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) v2.5.3+ (required; Foundry installs it automatically)
- [Ionrift Respite](6-Setup-Respite) (optional; enables rest-phase cooking handoff and ingredient spoilage)

## Installation

1. In Foundry, go to **Add-on Modules > Install Module**.
2. Paste the manifest URL: `https://github.com/ionrift-gm/ionrift-monstrous-feast/releases/latest/download/module.json`
3. Click **Install**. Enable **Monstrous Feast** and **Ionrift Library** in your world under **Game Settings > Manage Modules**.
4. Reload the world so the starter compendium loads.

If the GM console shows "Starter compendium not loaded", reload the world once more.

## First run

1. Open the GM console from the token toolbar drumstick icon, or type `/feast` in chat.

![Token toolbar drumstick icon in the scene controls](images/monstrous-feast/mf-scene-control-drumstick.png)

2. Click **Grant Monster Cooking Book** and give the book to a party member (one shared cookbook per party).
3. Open the **Monstrous Feast Starter** compendium from the console header and drag pantry staples or recipe pages into a character sheet as needed for testing.
4. On the character sheet, open the **Monster Cooking** item and click **Open Cookbook**.

<img src="images/monstrous-feast/mf-monster-cooking-item-sheet.png" alt="Monster Cooking item sheet with Open Cookbook button" width="500" />

5. Defeat a registry creature, select its token, and use **Test Butcher** from the GM console to verify yields.

The module also creates a **Party Cookbook** journal entry on each player's shelf. Anyone can open it read-only to review logged creatures and inscribed recipes.

<img src="images/monstrous-feast/mf-party-cookbook-journal.png" alt="Party Cookbook journal entry with Open the cookbook link" width="600" />

## Opening the module

| Entry point | Who | What it opens |
|-------------|-----|---------------|
| Token toolbar drumstick icon | GM | GM console (registry, setup tools, test butcher) |
| `/feast` or `/monstrousfeast` in chat | GM | GM console |
| **Open Cookbook** on the Monster Cooking item | Book keeper or GM | Living Cookbook (cook, inscribe, browse) |
| **Party Cookbook** journal link | Anyone | Read-only party progress viewer |

## Module settings

All settings are under **Game Settings > Module Settings > Ionrift Monstrous Feast**.

<img src="images/monstrous-feast/mf-module-settings.png" alt="Monstrous Feast module settings panel" width="700" />

| Setting | What it does | Default |
|---------|-------------|---------|
| Offer Butchering After Combat | Show canvas corpse markers and chat butcher offers when eligible creatures die | On |
| Require Monster Cooking Book | Only characters carrying the book can butcher | Off |
| Any Oil Counts as Cooking Oil | Plain oil flasks satisfy recipes that call for Cooking Oil | On |
| Respite Integration | Automatic uses Respite when installed; Always on/off override the handoff | Automatic |
| Debug Butcher Markers | Log marker decisions to the console (GM only) | On |
| Debug Mode | Verbose client logging | Off |

### World homebrew

Open the GM console (`/feast`), click the **?** setup flyout, and use **Import JSON** / **Export JSON** under **World homebrew**. Imported content is stored in the world and overrides bundled entries when ids match. See **[Homebrew JSON](15-Monstrous-Feast-Homebrew-JSON)** for the field reference.

### Respite integration

When Respite is installed and integration is active:

- The rest **Cooking** activity can open the Monstrous Feast cookbook as an alternative to Respite's native crafting UI.
- A completed Monstrous Feast cook counts as the character's cooking activity for that rest.
- Monster ingredients gain spoilage metadata Respite can track.

Set **Respite Integration** to **Always off** to keep Monstrous Feast standalone even with Respite enabled. Respite's own [Cooking and Meals](9-Cooking-and-Meals) guide covers rations, feasts, and Well Fed buffs for Respite-native recipes.

## Starter compendium

The **Monstrous Feast Starter** item compendium ships with:

<img src="images/monstrous-feast/mf-starter-compendium.png" alt="Monstrous Feast Starter compendium with recipe pages and Monster Cooking book" width="500" />

- **Monster Cooking** book item
- **Recipe pages** for each bundled recipe (inscribe into the party book to unlock cooking)
- **Pantry staples**: Salt, Pepper, Cinnamon, Egg, Flour, Cooking Oil

Recipe pages are loot items. A character uses **Inscribe** on the page to add the recipe to the party cookbook and destroy the page. The book starts empty; inscribe recipe pages to unlock cooking.

## Console helpers

For macros or console testing:

```javascript
game.ionrift.monstrousFeast.grantBook(game.actors.getName("Your PC"))
game.ionrift.monstrousFeast.openLivingCookbook(bookItem, actor)
game.ionrift.monstrousFeast.cook(actor, "cook_campfire_monster_roast")
game.ionrift.monstrousFeast.testButcher()
```

Replace `bookItem` with the Monster Cooking item on the actor's sheet.

## System support

| System | Status |
|--------|--------|
| DnD 5e | Supported |
| Pathfinder 2e | Supported (meal buffs apply as Effect items; advantage-style buffs are approximate) |

Other systems may load the module but butcher and cook flows are blocked until support is added.

## Troubleshooting

- **No butcher offer after combat:** Confirm the creature type is in the registry (GM console Registry tab). Check that an eligible butcher exists and **Require Monster Cooking Book** is not blocking them.
- **Recipe visible but Cook is disabled:** The recipe must be inscribed via a recipe page, and the cook must hold every ingredient listed.
- **Multiple books warning:** Only one party cookbook tracks shared progress. Extra copies on other characters will not sync discoveries.
- **Corpse marker but cannot butcher:** The butcher's token must be on the scene and within reach of the corpse.
