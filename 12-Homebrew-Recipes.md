# Homebrew Recipes

Author custom cooking and brewing recipes in Respite. Included with Respite. Custom recipes merge with any installed content packs and appear in the crafting UI during rest.

For the core cooking loop, feast distribution, and meal tracking, see [Cooking and Meals](9-Cooking-and-Meals).

## Opening the editor

GM only.

1. Open **Game Settings > Module Settings > Ionrift Respite**.
2. Click **Edit Custom Recipes**.

The editor lists saved recipes on the left and shows the selected recipe on the right. Switch profession between **Cooking** and **Brewing** from the dropdown at the top.

<img src="images/respite/homebrew-recipe-editor-list.png" alt="Custom Recipes editor with a populated cooking recipe list" width="700" />

## What you can author

| Field | Notes |
|-------|-------|
| Name | Display name in the crafting UI |
| DC | Difficulty class for the craft roll |
| Skill | Skill or ability check (Survival, Nature, Medicine, etc.) |
| Tool proficiency | Locked per profession (Cook's utensils or Brewer's supplies) |
| Ingredients | Item names that must match party inventory or a compendium item. Open **Alternates** on a row to accept substitute names for that slot. |
| Standard output | Item name, quantity, icon, description, meal effects |
| Ambitious output | Optional upgraded result on a high roll or natural 20 |

Each profession supports up to **20 custom recipes**.

Drinks and water crafts belong under **Brewing** when Craft Professions Pack (or another pack that registers brewing) is enabled. Cooking stays for meals.

## Standard and ambitious outputs

Saving a recipe creates or updates a real item in the world compendium **Respite Custom Items**, under **Cooking Outputs** or **Brewing Outputs**. Use **Open compendium item** after saving to review the generated entry.

<img src="images/respite/homebrew-recipe-editor-edit.png" alt="Recipe editor showing ingredients, output art, and meal effect options" width="700" />

### Meal effects

For cooking and brewing outputs you can configure:

- **Satiates food / water** for the meal phase
- **Food tag** (cooked meal, preserved, drink)
- **Spoilage** (rests until the item spoils)
- **Party meal** when the dish feeds the whole camp
- **Well Fed buff** from presets: temp HP (self or party), healing, exhaustion save, advantage on Constitution saves, restore a hit die, or none

Ambitious outputs can carry their own icon, description, and buff preset when enabled.

## How recipes resolve at the table

During the Activities phase, characters with the correct tool proficiency craft from the merged recipe list:

1. Pack and stub recipes load first.
2. Custom recipes append, or **replace a recipe with the same id**.

Ingredient checks match **item name** (case-insensitive). If a recipe calls for Wild Herbs, the party needs an item with that name, or one of the ingredient's **alternates**, in inventory or accessible from a compendium.

Custom outputs crafted during rest behave like any other consumable. Well Fed buffs apply through the normal meal phase.

## Export and import

Use **Export** to download `ionrift-custom-recipes.json`. Use **Import** to load a JSON file back into the world.

Import replaces the entire custom recipe store for all professions. Export beforehand if you want to keep the old set.

Feel free to share recipe JSON in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

### JSON shape

Top-level keys are profession ids (`cooking`, `brewing`). Each holds an array of recipe objects:

```json
{
  "cooking": [
    {
      "id": "custom_hearty_stew",
      "name": "Hearty Stew",
      "profession": "cooking",
      "dc": 12,
      "skill": "sur",
      "toolRequired": "cook",
      "ingredients": [
        { "name": "Fresh Meat", "quantity": 1 },
        {
          "name": "Wild Herbs",
          "quantity": 1,
          "alternates": ["Alpine Herbs", "Healing Herbs"]
        }
      ],
      "output": {
        "name": "Hearty Stew",
        "quantity": 1,
        "img": "icons/consumables/food/bowl-stew-brown.webp",
        "description": "<p>A thick trail stew.</p>"
      },
      "outputFlags": {
        "ionrift-respite": {
          "foodTag": "cooked_meal",
          "satiates": ["food"],
          "resourceType": "food",
          "wellFed": true,
          "buff": {
            "type": "temp_hp",
            "formula": "@prof",
            "duration": "untilLongRest",
            "target": "self"
          }
        }
      }
    }
  ]
}
```

Optional fields:

- `alternates` on an ingredient: other item names that also fill that slot (also editable under **Alternates** in the UI)
- `ambitiousOutput` and `ambitiousOutputFlags` for a second tier result
- Custom `buff` objects beyond the editor presets (import only)
- `resourceType` on output flags (`food` / `water`) so the meal phase classifies the item without relying on name matching

### Advanced JSON only (no editor controls)

These fields work on import and in content pack recipes. The Custom Recipes UI does not author them.

**OR outputs.** Use `outputs` (or `ambitiousOutputs`) as an array of possible results. On a successful craft, Respite picks **one entry at random**. Use separate recipes when the result depends on which ingredients were used.

```json
{
  "id": "custom_camp_drink",
  "name": "Camp Drink",
  "profession": "brewing",
  "dc": 10,
  "skill": "wis",
  "toolRequired": "brewer",
  "ingredients": [
    {
      "name": "Unclean Water",
      "quantity": 1,
      "alternates": ["Snow", "Waterskin"]
    }
  ],
  "outputs": [
    {
      "name": "Boiled Water",
      "quantity": 1,
      "type": "consumable",
      "outputFlags": {
        "ionrift-respite": {
          "foodTag": "drink",
          "satiates": ["water"],
          "resourceType": "water"
        }
      }
    },
    {
      "name": "Weak Tea",
      "quantity": 1,
      "type": "consumable",
      "outputFlags": {
        "ionrift-respite": {
          "foodTag": "drink",
          "satiates": ["water"],
          "resourceType": "water"
        }
      }
    }
  ]
}
```

Singular `output` / `ambitiousOutput` still work. If both `output` and `outputs` are present, the `outputs` list wins for standard success.

Invalid entries are dropped on import. Each profession is capped at 20 recipes.

## Content packs and homebrew

Homebrew authoring is separate from Patreon content packs:

- **Homebrew editor**: included with Respite, stored in world settings
- **Core Cooking Pack and Profession packs**: optional overlays that add official recipes and items

When a content pack is installed, its recipes and your custom recipes share the same crafting UI. Reuse a pack recipe id to override it. Use a new id to add alongside.

## Adding custom ingredients

There is no separate resource editor. Place items in the **Respite Custom Items** compendium (or any world compendium the party can draw from) using Foundry's normal compendium UI. Forage items dropped into terrain folders can feed travel tables when homebrew provisions are enabled.

Recipe ingredients reference those items by name.

## Related guides

- [Cooking and Meals](9-Cooking-and-Meals) - crafting during rest, feasts, rations, Well Fed
- [Cooking Recipes & Meal Buffs](Cooking-Recipes-and-Meal-Buffs) - Complete reference of campfire recipes, ingredients, and Well Fed buffs
- [Camp and Stations](8-Camp-and-Stations) - campfire and workbench placement
- [Content Packs](Content-Packs) - official recipe and item overlays
