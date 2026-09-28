# Monstrous Feast: Butchering and Cooking

The hunt-to-table loop: butchering creatures, discovering ingredients, inscribing recipes, and serving party meals.

Setup and settings: **[Setup: Monstrous Feast](13-Setup-Monstrous-Feast)**.

## Overview

Monstrous Feast runs on three ideas:

1. **Butcher what you kill** to log the creature in the party cookbook and collect ingredients.
2. **Find recipe pages** as loot and inscribe them to learn how to cook a dish.
3. **Cook at camp** with a Survival check, then serve the meal fresh to the whole party.

Meals are eaten on the spot. A successful cook consumes ingredients, applies a shared meal buff, and rolls temporary hit points per party member. Finished dishes are not stored as inventory items.

## The party cookbook

One **Monster Cooking** book travels with a designated keeper. Progress is party-wide:

| Flag | Learned by | Unlocks |
|------|-----------|---------|
| `discoveredCreatures` | Butchering a registry creature | Creature entry, ingredient yields, method recipes for matching quarry |
| `inscribedRecipes` | Using a recipe page item | Full recipe card with Cook button |

Players can know that owlbear flank drops from an owlbear before anyone finds the stew recipe. That split keeps loot discovery separate from cooking knowledge.

A mirrored **Party Cookbook** journal lets everyone review progress without carrying the book.

<img src="images/monstrous-feast/mf-living-cookbook-header.png" alt="Living Cookbook header showing creatures logged and recipes inscribed" width="700" />

Open the help flyout from the question icon for the in-app three-step summary.

<img src="images/monstrous-feast/mf-living-cookbook-howto-flyout.png" alt="How to use flyout in the Living Cookbook" width="500" />

### Creatures tab

Logged creatures show ingredient yields. Unknown quarry stays locked until butchered.

<img src="images/monstrous-feast/mf-living-cookbook-creatures-tab.png" alt="Living Cookbook Creatures tab with Owlbear logged and unknown silhouettes" width="700" />

### Recipes tab

Method meals and signature dishes appear once inscribed. The **Cookable now** filter highlights recipes the keeper can make from current inventory.

<img src="images/monstrous-feast/mf-living-cookbook-recipes-tab.png" alt="Living Cookbook Recipes tab with method and signature dish cards" width="700" />

## Butchering

### When offers appear

When **Offer Butchering After Combat** is enabled:

- Canvas markers appear when a registry creature's HP hits 0 (including mid-combat).
- Chat butcher cards post when combat ends (up to three corpses) or when a creature dies outside combat.
- Harvested corpses show a dim check marker; passed corpses show none.

<img src="images/monstrous-feast/mf-butcher-chat-prompt.png" alt="Corpse marker on canvas with Owlbear butcher chat card showing DC, CR, and Butcher button" width="700" />

### Who can butcher

By default, any party member with a token on the scene can attempt butchering. Turn on **Require Monster Cooking Book** to limit butchering to characters carrying the book.

The butcher must be within reach of the corpse on the active scene.

### The Survival roll

Butchering uses a Survival check against a DC derived from the creature's challenge rating:

`DC = 10 + floor(CR / 2)`

| Roll outcome | Yield tier |
|--------------|------------|
| Natural 1 | Basic (mishap possible) |
| Below DC | Basic |
| Meets DC | Standard |
| DC + 5 or natural 20 | Exceptional |

Each creature type defines **basic**, **standard**, and **exceptional** yield tables. Higher tiers grant named cuts (Bear Haunch, Owlbear Flank) instead of generic Monster Meat, plus optional loot trophies.

<img src="images/monstrous-feast/mf-butcher-result-card.png" alt="Butcher result chat card showing exceptional yield from an Owlbear" width="500" />

### Mishaps

A natural 1 on the butcher roll can trigger the creature's mishap entry (usually damage to the butcher). The basic yield still applies.

### Passing a corpse

Players can decline butchering from the chat card. Passed corpses are marked and will not prompt again.

## Creature registry (starter set)

The bundled registry covers common quarry types. The GM console Registry tab shows every entry, including locked ones.

| Registry ID | Label | Min CR | Notes |
|-------------|-------|--------|-------|
| `beast` | Beast | 3 | Generic beast cuts; unlocks method recipes |
| `beast_ursine` | Bear | 3 | Bear Haunch, Bear Fat, hide on high rolls |
| `beast_suidae` | Boar | 2 | Boar Loin, tusks |
| `beast_reptile` | Crocodile | 0 | Croc Tail, hide |
| `beast_arachnid` | Spider | 2 | Spider Haunch; venom sac as loot |
| `monstrosity` | Monstrosity | 3 | Monster Flank; generic monstrosity methods |
| `monstrosity_owlbear` | Owlbear | 3 | Owlbear Flank, feathers, beak |

Creatures outside the registry are ignored silently. Classification uses Ionrift Library's creature typing.

## Recipe pages and inscription

Recipe pages are loot items found in the starter compendium or granted by the GM. Each page names one dish and lists its ingredients.

<img src="images/monstrous-feast/mf-recipe-page-item.png" alt="Recipe Page Bear Roast item sheet with Inscribe to Cookbook button" width="500" />

To inscribe:

1. Carry a recipe page in inventory.
2. Open the Living Cookbook **Recipes** tab. Pending pages appear at the top, or use **Inscribe** on the item sheet.

<img src="images/monstrous-feast/mf-lc-pending-pages.png" alt="Recipes tab showing a Bear Roast page ready to inscribe" width="500" />

3. Confirm the inscription ceremony. The page is consumed and the recipe is added to the party book.

<img src="images/monstrous-feast/mf-inscribe-ceremony.png" alt="Inscribe Recipe ceremony modal for Bear Roast" width="500" />

Duplicate pages for already-inscribed recipes are removed automatically.

## Cooking

### Where to cook

- **Living Cookbook:** Recipes tab, select an inscribed recipe, click **Cook**.
- **Respite rest:** When integration is active, the Cooking activity can hand off to the Monstrous Feast cookbook.
- **Console:** `game.ionrift.monstrousFeast.cook(actor, recipeId)` for testing.

### Ingredient matching

Recipes list ingredients by **item name**. The matcher checks the cook's inventory (and supports special cases like waterskins for water). Turn off **Any Oil Counts as Cooking Oil** to require the module's Cooking Oil item for fried dishes.

### Cooking DC

Base DC comes from the recipe. Modifiers apply automatically:

| Factor | Modifier |
|--------|----------|
| Chef feat | -2 |
| Cook's Utensils proficiency | -2 |
| No cook's utensils or mess kit | +2 Improvised |

<img src="images/monstrous-feast/mf-cook-session.png" alt="Cook session for Crispy Beast Tempura showing ingredients, Survival DC, standard and ambitious outcomes, and party served" width="700" />

### Survival check and outcomes

Cooking rolls Survival (same skill key as butchering, system-aware). On failure, ingredients are lost and a failure narrative posts to chat.

On success:

| Condition | Result tier |
|-----------|-------------|
| Meets DC | Standard output |
| DC + 5, natural 20, **or** seasoning spent | Ambitious output |

**Seasoning:** Many recipes accept Salt, Pepper, or Cinnamon. Holding an accepted spice promotes the dish to the ambitious tier when spent on a successful cook.

### Serve the feast

After a successful cook in the Living Cookbook, the cook clicks **Serve to the party** from the success screen.

<img src="images/monstrous-feast/mf-cook-success-serve.png" alt="Cook success screen with Golden Camp Loaf and Serve to the party button" width="500" />

The GM may see a **Serve the Feast** panel to roll temporary HP for each party member. Players can roll for themselves, or the GM can roll on their behalf.

<img src="images/monstrous-feast/mf-feast-serving-panel.png" alt="Serve the Feast panel listing party members and temp HP rolls" width="500" />

The meal buff applies through the shared cooking slot (one active meal buff per character, typically until the next long rest).

<img src="images/monstrous-feast/mf-meal-buff-sheet.png" alt="Owlbear Stew meal buff on a character sheet showing darkvision and Perception advantage" width="500" />

Monstrous Feast meals are not inventory items. To stockpile food for later rests, use Respite's native cooking instead.

## Recipe list (starter set)

### Cooking methods and pantry staples

Unlocked when you butcher matching quarry (e.g. any `beast_*` type unlocks generic beast methods).

| Recipe | DC | Key ingredients | Party effect (standard) |
|--------|-----|-----------------|-------------------------|
| Campfire Monster Roast | 10 | Monster Meat | Temp HP (@prof) |
| Camp Bread | 8 | Flour, Water | Advantage on next CON save |
| Crispy Beast Tempura | 13 | Monster Meat, Flour, Cooking Oil | Temp HP (@prof + 1d4) |
| Forest Omelet | 11 | Egg x2, Monster Meat | +1 Wisdom checks until long rest |

### Signature dishes

Require the specific creature logged **and** the recipe inscribed.

| Recipe | DC | Key ingredients | Party effect (standard) |
|--------|-----|-----------------|-------------------------|
| Bear Roast | 12 | Bear Haunch, Rations | Temp HP, strength surge |
| Boar Loin Roast | 11 | Boar Loin, Rations | Temp HP, CON save bonus |
| Owlbear Stew | 13 | Owlbear Flank, Rations | Temp HP, darkvision 60 ft |
| Croc Tail Stew | 11 | Croc Tail, Rations | Temp HP |
| Spider Skewers | 10 | Spider Haunch | Temp HP, poison resistance (limited uses) |

Ambitious tiers upgrade temp HP formulas and can add stronger buffs (extra darkvision perks, wisdom save advantage, greater poison resistance, and similar).

## Meal buffs

Party effects display in the codex, cook confirm screen, and serve report. Supported buff types include:

- Temporary hit points (rolled per member on serve)
- Advantage on Constitution or Wisdom saves (often until long rest)
- Bonus to Constitution saves or passive Perception
- Darkvision
- Wisdom check bonus
- Limited-use poison resistance
- Strength surge (limited uses)

Only one shared cooking buff occupies the meal slot at a time. When Respite is installed, Monstrous Feast and Respite meals coordinate through the Ionrift Library cooking pipeline.

## GM console

The GM console (drumstick toolbar icon or `/feast`) exposes:

- **Registry:** Full creature and recipe codex with search and filters
- **Party book audit:** Discovered and inscribed counts vs registry size
- **Test Butcher:** Butcher the selected token using the first eligible party actor
- **Grant book / recipe pages:** Setup shortcuts
- **Reset tools:** Clear discoveries, inscribed recipes, or full book progress

<img src="images/monstrous-feast/mf-gm-console-registry.png" alt="GM console Registry tab with cooking methods and creature cuts codex" width="700" />

## Quick test loop

For a minimal end-to-end test without waiting for combat:

1. Grant the book and drag **Recipe Page: Campfire Monster Roast** to the keeper.
2. Inscribe the page.
3. Place a bear or generic beast token, reduce HP to 0, select it, run **Test Butcher**.
4. Open the cookbook Recipes tab and cook **Campfire Monster Roast** with the yielded meat.
5. Serve to the party and confirm temp HP on character sheets.

## Custom content

To add your own creatures and recipes, see **[Homebrew JSON](15-Monstrous-Feast-Homebrew-JSON)**.
