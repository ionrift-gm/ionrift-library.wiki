# Monstrous Feast: Homebrew JSON

Add custom creatures and recipes to Monstrous Feast by editing JSON. This is the free, technical path. Everything the bundled content does, homebrew can do.

For the play loop, see **[Butchering and Cooking](14-Monstrous-Feast-Butchering-and-Cooking)**. For settings, see **[Setup](13-Setup-Monstrous-Feast)**.

## Where homebrew lives

Two ways to add custom content:

1. **World homebrew (recommended).** Open the GM console (`/feast`), then **Setup and tools**. Use **Import JSON** and **Export JSON** to load or share content for this world. Imported entries survive module updates.
2. **File drop-in (advanced).** Edit JSON under the module's `data/homebrew/` folder and click **Reload Registry**.

After any edit, reload the registry from the GM console or run `game.ionrift.monstrousFeast.reloadRegistries()`.

Homebrew entries load at the highest precedence: `bundled < overlay < homebrew`. An entry whose id matches a bundled or pack entry replaces it. Use a fresh id to add alongside the defaults; reuse an id to override.

The bundled files are the best reference while you author:

- `scripts/data/creature-registry.json`
- `scripts/data/recipes-core.json`

## Creatures

A creature entry maps a classifier id to butchering yields. The key is the creature id; the value is the entry.

```json
{
  "creatures": {
    "beast_ursine": {
      "label": "Bear",
      "tier": "common",
      "minCR": 3,
      "flavour": "Dense muscle and thick fat beneath the fur.",
      "basic": [
        { "name": "Monster Meat", "qty": 1, "foodTag": "meat", "spoilsAfter": 1 }
      ],
      "standard": [
        { "name": "Bear Haunch", "qty": 1, "foodTag": "meat", "spoilsAfter": 1 },
        { "name": "Bear Fat", "qty": 1, "type": "loot" }
      ],
      "exceptional": [
        { "name": "Bear Haunch", "qty": 2, "foodTag": "meat", "spoilsAfter": 1 },
        { "name": "Bear Hide", "qty": 1, "type": "loot" }
      ],
      "mishap": { "type": "damage", "damage": "1d6", "damageType": "slashing", "desc": "A claw catches the wrist mid-cut." }
    }
  }
}
```

The top-level `creatures` wrapper is optional; a flat object of `id: entry` also works. A `_meta` block is ignored.

### Creature fields

| Field | Type | Notes |
|-------|------|-------|
| `label` | string | Display name in the codex |
| `tier` | string | `common`, `uncommon`, `rare`, or `legendary`. Sorts and colours the card |
| `minCR` | number | Minimum challenge rating before this entry applies. Below it, the creature is skipped |
| `flavour` | string | Codex flavour text |
| `basic` | array | Yields on a below-DC or low roll |
| `standard` | array | Yields on meeting the DC |
| `exceptional` | array | Yields on DC + 5 or a natural 20 |
| `mishap` | object | Optional. Applied on a natural 1 |

### Yield items

Each entry in `basic` / `standard` / `exceptional`:

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | Item name. Recipes match ingredients by this exact name |
| `qty` | number | How many are granted |
| `foodTag` | string | Marks an edible cut, e.g. `meat`. Omit for non-food |
| `spoilsAfter` | number | Rests until it spoils. Only used when Respite is installed |
| `type` | string | Set to `loot` for trophies and crafting parts (not food) |

### Mishap

| Field | Type | Notes |
|-------|------|-------|
| `type` | string | `damage` |
| `damage` | string | Roll formula, e.g. `1d6` |
| `damageType` | string | e.g. `slashing`, `piercing` |
| `desc` | string | Chat line describing the mishap |

### Finding the creature id

Yields key off the Ionrift Library classifier id, not the actor name. To find the id for a creature, select its token and run:

```javascript
game.ionrift.monstrousFeast.inspectButcher(token)
```

The result includes the classifier id (for example `beast_ursine`). Lookup falls back from the exact id to its parent type, so `beast_ursine` resolves to `beast` when no ursine entry exists. Author against the most specific id you want to support.

## Recipes

A recipe is one entry in the `recipes` array.

```json
{
  "recipes": [
    {
      "id": "cook_venison_pie",
      "name": "Venison Pie",
      "description": "Deer haunch baked into a crust with camp staples.",
      "linkedCreatures": ["beast"],
      "skill": "sur",
      "dc": 12,
      "ingredients": [
        { "name": "Choice Game Meat", "quantity": 1 },
        { "name": "Flour", "quantity": 2 }
      ],
      "seasoning": { "accepts": ["Salt", "Pepper"], "quantity": 1 },
      "output": {
        "name": "Venison Pie",
        "img": "icons/consumables/food/pie-slice-brown.webp",
        "description": "<p>A hearty baked pie. Party meal: temporary hit points.</p>",
        "rarity": "common"
      },
      "ambitiousOutput": {
        "name": "Golden Venison Pie",
        "img": "icons/consumables/food/pie-slice-brown.webp",
        "description": "<p>A flawless bake. Party meal: more temporary hit points and steadier nerves.</p>",
        "rarity": "uncommon"
      },
      "partyEffect": {
        "tempHP": "@prof",
        "ambitiousTempHP": "@prof + 1d4",
        "conSaveBonus": "1d4"
      },
      "successNarrative": "The crust browns and the filling sets. The camp gathers.",
      "failNarrative": "The crust burns and the filling stays raw. A waste."
    }
  ]
}
```

### Recipe fields

| Field | Type | Notes |
|-------|------|-------|
| `id` | string | Unique id. Reuse a bundled id to override; new id adds a recipe |
| `name` | string | Display name |
| `description` | string | Recipe card description |
| `linkedCreatures` | array | Classifier ids this dish is tied to. Use parent types (`beast`, `monstrosity`) for a generic method, or a specific id (`monstrosity_owlbear`) for a signature dish. An empty array makes a pantry recipe |
| `skill` | string | Check key. `sur` for Survival (5e) |
| `dc` | number | Base cooking DC before modifiers |
| `ingredients` | array | `{ "name", "quantity" }` matched by item name in inventory |
| `seasoning` | object | Optional. `{ "accepts": [...], "quantity" }`. Holding an accepted spice promotes the cook to the ambitious tier |
| `output` | object | Standard result item |
| `ambitiousOutput` | object | Optional upgraded result on DC + 5, a natural 20, or seasoning spent |
| `partyEffect` | object | The buffs the meal grants (see below) |
| `successNarrative` | string | Chat line on a successful cook |
| `failNarrative` | string | Chat line on a failed cook |

### Output object

| Field | Type | Notes |
|-------|------|-------|
| `name` | string | Plated dish name |
| `img` | string | Icon path. Foundry core `icons/...` paths work everywhere |
| `description` | string | HTML description shown on the meal card |
| `rarity` | string | `common`, `uncommon`, `rare` |

### Method vs signature

`linkedCreatures` decides where a recipe sits:

- **Parent type only** (`beast`, `monstrosity`) → a **cooking method**, unlocked when the party butchers any matching quarry.
- **A specific id** (`monstrosity_owlbear`) → a **signature dish**, shown once that creature is logged.
- **Empty array** → a **pantry recipe** (e.g. Camp Bread), always available once inscribed.

## Party effect buffs

`partyEffect` keys map to built-in buff handlers. Mix and match. Formula values accept dice and `@prof` (proficiency bonus).

| Key | Value | Effect | Window |
|-----|-------|--------|--------|
| `tempHP` | formula | Temp HP rolled per member on serve | applied once |
| `ambitiousTempHP` | formula | Temp HP used when the ambitious tier is reached | applied once |
| `darkvisionFeet` | number | Grants darkvision | until long rest |
| `wisdomBonus` | number | Bonus to Wisdom ability checks | until long rest |
| `strengthAdvantage` | formula | Advantage on the next N Strength checks | until long rest |
| `poisonResistance` | formula | Poison resistance for the next N poison hits | until short rest |
| `conSaveAdvantage` | `true` | Advantage on the next CON save (standard tier) | next save |
| `passivePerceptionBonus` | number | Bonus to passive Perception (ambitious tier only) | until long rest |
| `wisSaveAdvantage` | `true` | Advantage on the next WIS save (ambitious tier only) | next save |
| `conSaveBonus` | formula | +1 to the next N CON saves (ambitious tier only) | until short rest |

Notes:

- Temp HP never becomes an Active Effect; it is rolled at serve time.
- A few buffs only fire on the ambitious tier (passive Perception, WIS save advantage, CON save bonus). Pair them with an `ambitiousOutput` so the upgrade reads clearly.
- Only one shared meal buff occupies a character's cooking slot at a time. A new meal replaces the active one.

Keep written descriptions honest: the codex pulls buff summaries from the handlers, so the mechanical lines you see come from these keys, not from the prose in `description`.

## Validation and gotchas

- **Reload after every edit.** Use **Reload Registry** or `reloadRegistries()`.
- **Invalid JSON fails quietly.** If a file will not parse, the registry keeps the last good load. Check the console (F12) for a parse warning.
- **Ingredient names are literal.** A recipe asking for `Bear Haunch` needs an item with that exact name. Spelling and case matter.
- **Icons:** Foundry core `icons/...` paths always resolve. Custom art belongs in a shareable pack (see below).
- **Module updates replace bundled files but leave `data/homebrew/` in place.** Keep a copy of your homebrew elsewhere as a backup.

## Sharing your content

Export world homebrew from the GM console (**Export JSON**) to download `ionrift-monstrous-feast-homebrew.json`. Another GM can import that file into their world with **Import JSON**.

Import replaces the world's stored homebrew. Export first if you want a backup. Invalid entries are skipped and listed in the GM console under **Last validation notes**.

You can also share plain `creatures.json` or `recipes.json` files for the file drop-in folder.

When you have homebrew worth sharing with other tables, post the export or drop-in files in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj). Include a short note on what you added and which Monstrous Feast version you tested against.

## Related guides

- [Setup: Monstrous Feast](13-Setup-Monstrous-Feast)
- [Butchering and Cooking](14-Monstrous-Feast-Butchering-and-Cooking)
- [Homebrew Recipes](12-Homebrew-Recipes) — the Respite cooking editor, for rest-phase meals
