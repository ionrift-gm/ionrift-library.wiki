# Cooking and Meals

The cooking profession, recipe system, feast distribution, and meal tracking.

For GM-authored recipes, custom compendium outputs, and JSON import/export, see **[Homebrew Recipes](12-Homebrew-Recipes)**.

For butchering slain creatures and cooking monster recipes with the shared party cookbook, see **[Monstrous Feast](13-Setup-Monstrous-Feast)**. When both modules are enabled, the rest Cooking activity can hand off to Monstrous Feast.

## Overview

v2.0 adds a full cooking system. Characters with **Cook's Utensils** proficiency can prepare meals during the Activity phase. Meals can feed individual characters or the entire party, and certain recipes grant **Well Fed** buffs with mechanical benefits.

## Requirements

To cook, a character needs:
1. **Cook's Utensils** in their inventory (proficiency required)
2. A **lit campfire** (Campfire or Bonfire tier)
3. **Ingredients** gathered through foraging, hunting, or carried in inventory

## The cooking tab

During the Activities phase, the Workbench hub has a dedicated cooking interface. The cook selects a recipe, assigns ingredients from inventory, and crafts the meal.

![Cooking tab — Hearty Stew selected with recipe detail, DC, ingredients, and Standard/Ambitious approach visible](images/cooking-recipe-selection.png)

### Recipes

Recipes are defined in the module's compendium. The starter set includes basic meals. Terrain-specific and content pack recipes expand the list.

Each recipe specifies:
- Required ingredient types and quantities
- Output item (the cooked meal)
- Whether the result is a **feast** (party-wide) or individual portion
- Any **Well Fed** buff granted on consumption

### Ingredient types

Ingredients come from foraging, hunting, and travel activities. They have spoilage timers:

| Ingredient | Spoils after | Source |
|------------|-------------|--------|
| Fresh Meat | 1 rest | Hunting |
| Fresh Fish | 1 rest | Hunting (coast/swamp) |
| Choice Cut | 1 rest | Exceptional hunt roll |
| Wild Berries | 3 rests | Foraging |
| Edible Mushrooms | 3 rests | Foraging |
| Wild Herbs | 3 rests | Foraging |
| Healing Herbs | 3 rests | Foraging |
| Bird Eggs | 1 rest | Foraging |

Cooked outputs (Spiced Jerky, Smoked Fish) are **shelf-stable** and do not spoil.

## Feasts

Meals flagged as feasts can be served to the entire party from a dedicated distribution screen. Each party member either eats immediately or receives the meal in their inventory.

Feast ingredient costs scale with party size using an offset formula, so larger parties need proportionally more ingredients.

![Feast serve — Hearty Stew crafted successfully with Keep in Inventory / Serve Now options and party member avatars](images/cooking-feast-serve-choice.png)

## Well Fed buffs

Certain cooked meals grant a **Well Fed** ActiveEffect when consumed. These are real ActiveEffects on the character sheet with mechanical benefits.

Examples:
- Advantage on Constitution saving throws
- Bonus temporary hit points
- Other recipe-specific effects

Well Fed buffs persist until the next long rest. The duration is stamped after rest completion so the buff survives the current rest cycle and expires at the start of the next one.

## Meal phase (rations)

When **Track Food & Water** is enabled in settings, characters must consume food and water during each rest. This is managed through the Meals tab in the Workbench.

![Rations tab — food and water drag slots with Randal's available inventory shown below](images/cooking-rations-tab.png)

Players drag consumables from their inventory onto the food and water slots. Items are consumed automatically. Locked slots prevent double-spending.

### What counts as food

The module recognises food items by three methods:
1. **DnD5e consumable subtype**: Items with the `food` subtype
2. **Respite item flags**: Items with `ionrift-respite.foodType` flag
3. **Name matching**: "Rations", plus any names in the Custom Food Items setting

Water detection works the same way: Waterskins, Water Flasks, Canteens, and items in the Custom Water Items setting.

### Starvation and dehydration

| Condition | Trigger | Effect |
|-----------|---------|--------|
| Hunger | No food consumed | Grace period (CON modifier days), then CON save or +1 exhaustion |
| Dehydration | No water consumed | CON save immediately, +1 exhaustion on failure |
| Partial sustenance | Half rations in double-requirement terrain | +2 to CON save (water) or extended grace (food) |

Consecutive missed meals are tracked across rests and escalate penalties.

### Diet profiles

The GM can configure per-character dietary rules through the **Diet Profiles** menu in module settings:

![Diet Profiles configuration: per-character dietary presets with Quillathe expanded showing Standard preset](images/setup-diet-configuration.png)

- **Warforged**: No food or water required
- **Herbivore**: Only plant-based food accepted
- **Custom**: Per-character overrides for specific dietary needs

Characters with diet profiles that exempt them from food or water requirements skip the corresponding meal slots automatically.

### Conditions that raise needs

To make a character eat or drink more (disease, curse, trait), add an Active Effect that writes Respite actor flags. Override `flags.ionrift-respite.foodMultiplier` or `flags.ionrift-respite.waterMultiplier` to `2` for double food or water. Flat bumps use `foodModifier` / `waterModifier` instead. Daily caps still apply (defaults: 3 food, 4 water). The meal phase just shows more slots; there is no separate UI for these flags.

## Item enrichment

When Respite is active, relevant inventory items show enriched tooltips explaining their rest effects. Rations, waterskins, bedrolls, tents, mess kits, cook's utensils, tinderboxes, herbalism kits, healer's kits, and crafting tools all show their Respite-specific functions.
