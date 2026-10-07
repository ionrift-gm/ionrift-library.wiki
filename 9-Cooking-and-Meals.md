# Cooking and Meals

Cooking, recipe crafting, feast distribution, provisions auditing, and meal tracking.

For GM recipe authoring and custom outputs, see [Homebrew Recipes](12-Homebrew-Recipes). For monster butchering and party cookbook integration, see [Monstrous Feast](13-Setup-Monstrous-Feast).

---

## Overview

Cooking takes place during the Activity phase. Characters proficient with **Cook's Utensils** can prepare individual meals or party-wide feasts. Completed recipes apply **Well Fed** ActiveEffect buffs upon consumption.

## Requirements

To cook at camp, a character needs:
1. **Cook's Utensils** in inventory (proficiency required)
2. A **lit campfire** (Campfire or Bonfire tier)
3. **Ingredients** gathered through foraging, hunting, or held in inventory

---

## Workbench Cooking Tab

During the Activities phase, the Workbench hub provides a dedicated cooking interface. Cooks select a recipe, allocate ingredients, and resolve the check. Ingredients are consumed on both success and failure. For party feasts, ingredient requirements automatically scale to the current party size and are displayed prior to rolling.

![Cooking tab: Hearty Stew selected with recipe detail, DC, and ingredients](images/respite/cooking-recipe-selection.png)

### Recipes & Output Types

Recipes specify required ingredient types, output items, and whether the dish produces an individual portion or a party-wide feast. For a full list of recipes, craft DCs, and buffs, see [Cooking Recipes & Meal Buffs](Cooking-Recipes-and-Meal-Buffs).

### Ingredients & Spoilage

Raw ingredients carry spoilage timers:

| Ingredient | Shelf life | Source |
|---|---|---|
| Fresh Meat | 1 rest | Hunting |
| Fresh Fish | 1 rest | Hunting (coastal / marsh) |
| Choice Cut | 1 rest | High-tier hunting check |
| Wild Berries | 3 rests | Foraging |
| Edible Mushrooms | 3 rests | Foraging |
| Wild Herbs | 3 rests | Foraging |
| Healing Herbs | 3 rests | Foraging |
| Bird Eggs | 1 rest | Foraging |

Cooked provisions like Spiced Jerky and Smoked Fish are **shelf-stable** and do not spoil.

---

## Provisions, Spoilage & Cold Storage

### World Provisions Auditor

<img src="images/respite/setup-item-provisions-auditor.png" alt="Item Provisions Auditor showing world overrides and spoilage countdowns" width="700" />

Accessible under **Game Settings > Module Settings > Ionrift Respite > Configure Item Provisions**:
- **Audit Tab**: Search and filter all items in the world compendiums and actor inventories to verify food, water, and perishable classifications.
- **Editor Tab**: Inspect and override sustenance units, spoilage countdowns, and dietary tags on any Foundry item.

### Item Sheet Actions

The GM can configure provisions directly from character and item sheets:
- **Sheet Header Button**: Click the carrot icon in any 5e item header to open provisions settings.
- **Inventory Context Menu**: Right-click an item in inventory and select **Respite Provisions...** to adjust settings.

### Cold Storage Containers

Containers (e.g. Bag of Holding, Ice Chest) can be designated as Cold Storage:
- Right-click the container in inventory and toggle **Enable Cold Storage**.
- Configure the **Preservation Multiplier** (e.g. 2x shelf life) or set to **Stasis** (0x spoilage) to stop spoilage completely.

### Spoilage Name Suffixes

When the **Spoilage Name Suffixes** setting is active, newly granted perishables append their remaining rests to their item name (e.g. `Bird Eggs (3d)`). This prevents automated Foundry inventory stacking from wiping individual expiration dates.

---

## Feasts & Well Fed Buffs

### Feasts

Dishes flagged as feasts can be served to the entire party. Each character consumes their portion immediately or receives the meal in their inventory. Ingredient requirements scale with party size.

![Feast serve: Hearty Stew crafted with serve and inventory options](images/respite/cooking-feast-serve-choice.png)

### Well Fed Buffs

Certain cooked meals apply a **Well Fed** ActiveEffect to the character sheet:
- Advantage on Constitution saving throws
- Temporary hit points
- Elemental damage resistance (Fire, Cold, Poison)
- Bonus recovery dice

Buffs persist until the next long rest. In Gritty Realism downtime, departure meals apply their buffs upon rest resolution so they carry forward into subsequent travel.

---

## Meal Phase (Daily Sustenance)

When **Track Food & Water** is enabled, characters consume provisions during rest. In standard rests, this occurs in the Workbench Meals tab; in Gritty Realism downtime, it is tracked via daily sustenance pips in the Downtime Ledger.

![Rations tab: food and water slots with character inventory](images/respite/cooking-rations-tab.png)

### Recognized Sustenance

The module recognises food and water through:
1. **DnD 5e consumable subtype**: Items flagged as `food`
2. **Respite item flags**: Items with `ionrift-respite.foodType`
3. **Name matching**: Items matching "Rations", "Waterskin", or entries in Custom Food / Water settings

### Starvation and Dehydration

| Condition | Trigger | Effect |
|---|---|---|
| Hunger | No food consumed | Grace period (CON modifier days), then CON save or +1 exhaustion |
| Dehydration | No water consumed | Immediate CON save, +1 exhaustion on failure |
| Partial sustenance | Half rations in harsh terrain | Bonus to CON save or extended grace period |

### Diet Profiles

Configure per-character dietary rules via **Module Settings > Food & Diet**:
- **Warforged**: No food or water required.
- **Herbivore**: Only plant-based provisions accepted.
- **Carnivore**: Only meat-based provisions accepted.
- **Custom**: Per-character exemptions and requirements.

### Condition Multipliers

Active effects and curses can increase dietary needs by writing actor flags:
- `flags.ionrift-respite.foodMultiplier`: Multiplies daily food needs (e.g. 2 for double food).
- `flags.ionrift-respite.waterMultiplier`: Multiplies daily water needs (e.g. 2 for double water).
- Flat increases use `foodModifier` or `waterModifier`.
- World caps (`maxFoodPerDayCap`, `maxWaterPerDayCap`) enforce safe limits.

### Chef Feat Integration

The module supports Chef feat mechanics:
- **Chef Treats Only**: Restricts cooking strictly to Bolstering Treats.
- **Chef Treats Provide Sustenance**: Allows replenishing meals and treats to fulfill daily food requirements.

---

## Brewing Profession

Characters proficient with **Brewer's Supplies** can craft beverages in the Workbench cooking tab:
- Crafts include teas, ales, and medicinal draughts.
- **Alcoholic Ferments**: Toggle in settings to display or hide alcohol-based recipes.

---

## Related

- [Cooking Recipes & Meal Buffs](Cooking-Recipes-and-Meal-Buffs): Recipe ingredients, DCs, and buff durations.
- [Homebrew Recipes](12-Homebrew-Recipes): Authoring custom recipes with alternates and ambitious outputs.
- [Setup: Respite](6-Setup-Respite): Module configuration and diet settings.
