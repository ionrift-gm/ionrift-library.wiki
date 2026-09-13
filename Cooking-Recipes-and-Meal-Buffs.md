# Cooking Recipes & Meal Buffs

A complete reference of campfire recipes, ingredients, craft DCs, and **Well Fed** buff mechanics for Ionrift Respite.

This page establishes the reference pattern for craft profession outputs and benefits. For the cooking activity workflow, station placement, and ration tracking, see **[Cooking and Meals](9-Cooking-and-Meals)**. For custom recipe creation, see **[Homebrew Recipes](12-Homebrew-Recipes)**.

---

## How Cooking Works

During the **Activities phase** of a rest, characters proficient with **Cook's Utensils** can prepare meals at a lit campfire (Campfire or Bonfire tier).

### Rolls and Tiers
- **Skill Check:** Survival check against the recipe's DC (or Nature where noted).
- **Standard Success:** Rolling at or above the recipe DC yields the **Standard Output**.
- **Ambitious Success:** Beating the DC by 5 or more (or a Natural 20) yields an **Ambitious Output** when one is defined, unlocking upgraded meal quantities, richer flavours, or superior mechanical buffs.

### Well Fed Buffs
Meals flagged with **Well Fed** apply real ActiveEffects to the character sheet upon consumption in the **Meal phase**:
- **Duration:** Most Well Fed buffs persist **until the next long rest**. Respite stamps durations after rest completion so buffs survive the rest cycle and carry into the adventuring day. Immediate effects (healing, hit die recovery, exhaustion saves) resolve instantly upon eating. Next-save buffs expire once the qualifying roll is made.
- **Party Meals (Feasts):** Feasts feed the whole camp from a single craft. Buffs marked *(Party)* apply to every party member who partakes.
- **One Meal Buff at a Time:** A character can only benefit from one active Well Fed meal buff at a time. Eating another meal replaces the previous buff.

### Satiation and Spoilage
- **Satiates:** A meal can satisfy **Food**, **Water**, or **Both**.
- **Spoilage:** Cooked hot meals generally spoil after **3 rests** if not consumed. Cured, dried, and candied outputs (jerky, smoked fish, preserves) are **Preserved** and never spoil.

---

## Master Recipe Table

| Recipe | DC / Skill | Terrain | Ingredients | Standard Output & Buff | Ambitious Output & Buff | Satiates & Shelf Life |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Bolstering Treats** | DC 8 (Auto) | Any | *None* (Cook's Utensils + Chef Feat) | **Bolstering Treat** (x`@prof`): Bonus action to eat for `+@prof` Temp HP. | — | Lasts 8 hours.<br>Individual. |
| **Camp Porridge** | DC 8 SUR | Any | 1x Rations, 2x Water | **Camp Porridge**: DC 15 CON save to remove 1 Exhaustion level immediately. | **Honeyed Porridge**: DC 12 CON save to remove 1 Exhaustion level immediately. | Food & Water.<br>Spoils in 3 rests. |
| **Fried Eggs** | DC 9 SUR | Forest | 2x Bird Eggs | **Fried Eggs**: `+@prof` Temp HP until Long Rest. | **Herb-Seasoned Eggs**: `+@prof + 1d4` Temp HP until Long Rest. | Food.<br>Spoils in 3 rests. |
| **Roasted Tubers** | DC 9 SUR | Desert | 2x Desert Tubers | **Roasted Tubers**: Resistance to **Fire** damage until Short Rest. | **Seasoned Tubers**: Resistance to **Fire** damage until Long Rest. | Food.<br>Spoils in 3 rests. |
| **Roasted Cattail** | DC 9 SUR | Swamp | 2x Cattail Stalks | **Roasted Cattail**: Standard meal (no buff). | **Seasoned Cattail**: Advantage on next CON save. | Food.<br>Spoils in 3 rests. |
| **Berry Preserves** | DC 9 SUR | Any | 3x Wild Berries *(or Snow Berries)* | **Berry Preserves**: Standard meal (no buff). | **Rich Berry Preserves**: `+@prof` Temp HP until Long Rest. | Food.<br>**Preserved** (shelf-stable). |
| **Roasted Mushrooms** | DC 9 SUR | Any | 2x Edible Mushrooms | **Roasted Mushrooms**: Advantage on next CON save + `+@prof` Temp HP until Long Rest. | **Seared Mushroom Medley**: Advantage on next CON save + `+@prof + 1d4` Temp HP until Long Rest. | Food.<br>Spoils in 3 rests. |
| **Fortified Rations** | DC 10 SUR | Any | 2x Rations | **Fortified Rations**: `+@prof` Temp HP until Long Rest. | **Superior Rations**: `+@prof + 1d4` Temp HP until Long Rest. | Food.<br>**Preserved** (shelf-stable). |
| **Herb-Seasoned Rations** | DC 10 SUR | Any | 1x Rations, 1x Wild Herbs *(or Alpine)* | **Seasoned Rations**: `+@prof + 1d4` Temp HP until Long Rest. | **Well-Seasoned Rations**: `+@prof + 2d4` Temp HP until Long Rest. | Food.<br>**Preserved** (shelf-stable). |
| **Smoked Fish** | DC 10 SUR | Swamp, Coast | 2x Fresh Fish | **Smoked Fish**: Standard meal (no buff). | **Expertly Smoked Fish**: Advantage on next CON save. | Food.<br>**Preserved** (shelf-stable). |
| **Salted Jerky** | DC 10 SUR | Mountain | 2x Fresh Meat, 1x Salt | **Salted Jerky** (x2): Standard meal (no buff). | **Fine Salted Jerky** (x2): Advantage on next CON save. | Food.<br>**Preserved** (shelf-stable). |
| **Spiced Jerky** | DC 11 SUR | Desert | 2x Fresh Meat | **Spiced Jerky**: Standard meal (no buff). | **Peppercorn Jerky**: `+@prof` Temp HP until Long Rest. | Food.<br>**Preserved** (shelf-stable). |
| **Alpine Broth** | DC 11 SUR | Mountain, Arctic | 1x Fresh Meat, 1x Alpine Herbs, 2x Water | **Alpine Broth**: Advantage on next CON save. | **Fortified Alpine Broth**: Advantage on next CON save + `+@prof` Temp HP until Long Rest. | Food & Water.<br>Spoils in 3 rests. |
| **Snowberry Jam** | DC 11 SUR | Arctic | 3x Snow Berries | **Snowberry Jam**: Resistance to **Cold** damage until Short Rest. | **Concentrated Snowberry Jam**: Resistance to **Cold** damage until Long Rest. | Food.<br>**Preserved** (shelf-stable). |
| **Honey Cakes** | DC 11 SUR | Forest | 1x Wild Honeycomb, 1x Rations | **Honey Cakes**: `+@prof` Temp HP until Long Rest. | **Glazed Honey Cakes**: `+@prof + 1d4` Temp HP until Long Rest. | Food.<br>Spoils in 3 rests. |
| **Glowcap Skillet** | DC 11 SUR | Swamp, Underdark | 1x Glowcap Mushroom, 2x Edible Mushrooms | **Glowcap Skillet**: Resistance to **Poison** damage until Short Rest. | **Luminous Mushroom Medley**: Resistance to **Poison** damage until Long Rest. | Food.<br>Spoils in 3 rests. |
| **Hearty Stew** *(Party Feast)* | DC 12 SUR | Any | 1x Rations, 1x Fresh Meat, 2x Water | **Hearty Stew**: `+@prof` Temp HP to the **whole party** until Long Rest. | **Rich Hunter's Stew**: `+@prof + 1d4` Temp HP to the **whole party** until Long Rest. | Feeds Whole Party.<br>Food & Water.<br>Spoils in 3 rests. |
| **Forager's Feast** *(Party Feast)* | DC 15 SUR | Any | 1x Fresh Meat, 2x Wild Herbs *(or Alpine)*, 1x Rations, 2x Water | **Forager's Feast**: `+@prof + 1d4` Temp HP *(Party)* + Advantage on next CON save *(Party)*. | **Grand Feast**: `+@prof + 2d4` Temp HP *(Party)* + Advantage on next CON save *(Party)* + DC 12 check to remove 1 Exhaustion *(Party)*. | Feeds Whole Party.<br>Food & Water.<br>Spoils in 3 rests. |

---

## Detailed Recipe Breakdown

### 1. Communal Feasts
Feasts are crafted once and shared with the entire camp during the Meal phase. Ingredient costs scale cleanly with party size.

#### Hearty Stew
*A thick stew made with fresh game meat and rations.*
- **DC:** 12 Survival
- **Ingredients:** 1x Rations, 1x Fresh Meat, 2x Water
- **Feeds:** Entire party (satisfies both Food and Water)
- **Standard:** `+@prof` Temporary HP to all party members until next long rest.
- **Ambitious:** `+@prof + 1d4` Temporary HP to all party members until next long rest.

#### Forager's Feast
*A lavish banquet prepared from fresh game, garden greens, and trail rations.*
- **DC:** 15 Survival
- **Ingredients:** 1x Fresh Meat, 2x Wild Herbs *(or Alpine Herbs)*, 1x Rations, 2x Water
- **Feeds:** Entire party (satisfies both Food and Water)
- **Standard:** `+@prof + 1d4` Temporary HP and Advantage on the next Constitution saving throw for the entire party.
- **Ambitious:** `+@prof + 2d4` Temporary HP, Advantage on the next Constitution saving throw, and an immediate DC 12 Constitution save to remove 1 level of Exhaustion for each party member.

---

### 2. Camp Staples & Preserves

#### Camp Porridge
*Boil trail rations down into a warming, restorative porridge.*
- **DC:** 8 Survival
- **Ingredients:** 1x Rations, 2x Water
- **Satiates:** Food and Water (spoils in 3 rests)
- **Standard:** Immediate DC 15 Constitution saving throw. On a success, removes 1 level of Exhaustion.
- **Ambitious:** Immediate DC 12 Constitution saving throw to remove 1 level of Exhaustion.

#### Roasted Mushrooms
*Freshly foraged fungi seared over campfire coals.*
- **DC:** 9 Survival
- **Ingredients:** 2x Edible Mushrooms
- **Standard:** Advantage on the next Constitution saving throw and `+@prof` Temporary HP until next long rest.
- **Ambitious:** Advantage on the next Constitution saving throw and `+@prof + 1d4` Temporary HP until next long rest.

#### Fortified Rations
*Reworking dry trail rations with salt and careful packing.*
- **DC:** 10 Survival
- **Ingredients:** 2x Rations
- **Shelf Life:** Preserved (does not spoil)
- **Standard:** `+@prof` Temporary HP until next long rest.
- **Ambitious:** `+@prof + 1d4` Temporary HP until next long rest.

#### Herb-Seasoned Rations
*Trail food elevated with fresh wild aromatics.*
- **DC:** 10 Survival
- **Ingredients:** 1x Rations, 1x Wild Herbs *(or Alpine Herbs)*
- **Shelf Life:** Preserved (does not spoil)
- **Standard:** `+@prof + 1d4` Temporary HP until next long rest.
- **Ambitious:** `+@prof + 2d4` Temporary HP until next long rest.

#### Berry Preserves
*Boiling wild berries into shelf-stable jars of jam.*
- **DC:** 9 Survival
- **Ingredients:** 3x Wild Berries *(or Snow Berries)*
- **Shelf Life:** Preserved (does not spoil)
- **Standard:** Provides food sustenance (no buff).
- **Ambitious:** `+@prof` Temporary HP until next long rest.

#### Smoked Fish
*Slow-smoked fish fillets cured over low wood embers.*
- **DC:** 10 Survival (Swamp, Coast)
- **Ingredients:** 2x Fresh Fish
- **Shelf Life:** Preserved (does not spoil)
- **Standard:** Provides food sustenance (no buff).
- **Ambitious:** Advantage on the next Constitution saving throw.

#### Salted Jerky
*Salt-cured strips of mountain game.*
- **DC:** 10 Survival (Mountain)
- **Ingredients:** 2x Fresh Meat, 1x Salt
- **Output:** Yields 2 portions.
- **Shelf Life:** Preserved (does not spoil)
- **Standard:** Provides food sustenance (no buff).
- **Ambitious:** Advantage on the next Constitution saving throw.

#### Spiced Jerky
*Sun-dried, peppered meat strips.*
- **DC:** 11 Survival (Desert)
- **Ingredients:** 2x Fresh Meat
- **Shelf Life:** Preserved (does not spoil)
- **Standard:** Provides food sustenance (no buff).
- **Ambitious:** `+@prof` Temporary HP until next long rest.

---

### 3. Terrain Specialties & Elemental Resistances
These recipes require foraged provisions native to specific biomes and provide tactical resistances or defensive benefits against harsh environmental threats.

#### Roasted Tubers *(Fire Resistance)*
*Charred desert roots with natural cooling properties.*
- **DC:** 9 Survival (Desert)
- **Ingredients:** 2x Desert Tubers
- **Standard:** Resistance to **Fire** damage until the end of the next **Short Rest**.
- **Ambitious:** Resistance to **Fire** damage until the next **Long Rest**.

#### Snowberry Jam *(Cold Resistance)*
*A tart, frost-hardened preserve made from arctic berries.*
- **DC:** 11 Survival (Arctic)
- **Ingredients:** 3x Snow Berries
- **Shelf Life:** Preserved (does not spoil)
- **Standard:** Resistance to **Cold** damage until the end of the next **Short Rest**.
- **Ambitious:** Resistance to **Cold** damage until the next **Long Rest**.

#### Glowcap Skillet *(Poison Resistance)*
*Bioluminescent swamp caps seared with forest mushrooms.*
- **DC:** 11 Survival (Swamp, Underdark)
- **Ingredients:** 1x Glowcap Mushroom, 2x Edible Mushrooms
- **Standard:** Resistance to **Poison** damage until the end of the next **Short Rest**.
- **Ambitious:** Resistance to **Poison** damage until the next **Long Rest**.

#### Alpine Broth
*A clear, bracing broth brewed with mountain game and alpine flora.*
- **DC:** 11 Survival (Mountain, Arctic)
- **Ingredients:** 1x Fresh Meat, 1x Alpine Herbs, 2x Water
- **Satiates:** Food and Water
- **Standard:** Advantage on the next Constitution saving throw.
- **Ambitious:** Advantage on the next Constitution saving throw and `+@prof` Temporary HP until next long rest.

#### Honey Cakes
*Dense golden cakes sweetened with wild comb.*
- **DC:** 11 Survival (Forest)
- **Ingredients:** 1x Wild Honeycomb, 1x Rations
- **Standard:** `+@prof` Temporary HP until next long rest.
- **Ambitious:** `+@prof + 1d4` Temporary HP until next long rest.

#### Fried Eggs
*Wild bird eggs crisped over morning embers.*
- **DC:** 9 Survival (Forest)
- **Ingredients:** 2x Bird Eggs
- **Standard:** `+@prof` Temporary HP until next long rest.
- **Ambitious:** `+@prof + 1d4` Temporary HP until next long rest.

---

### 4. Feat-Linked Recipes

#### Bolstering Treats (Chef Feat)
*Small nutrient-dense morsels baked during rest.*
- **Prerequisite:** Chef Feat & Cook's Utensils.
- **DC:** 8 (No check required; automatic success).
- **Ingredients:** None required (assumes pantry scraps and spices).
- **Yield:** Produces a number of treats equal to the cook's proficiency bonus (`@prof`).
- **Effect:** Can be eaten as a **bonus action** to gain Temporary HP equal to the cook's proficiency bonus (`@prof`).
- **Spoilage:** Spoils after 8 hours.

---

## Homebrew Buff Presets

When authoring custom recipes via the **Homebrew Recipe Editor** (**Game Settings > Ionrift Respite > Edit Custom Recipes**), GMs can attach any of the built-in Well Fed presets to their custom dishes:

| Preset Name | Type | Effect | Duration | Target |
| :--- | :--- | :--- | :--- | :--- |
| **Temp HP (proficiency)** | `temp_hp` | `+@prof` Temp HP | Until Long Rest | Self |
| **Temp HP (prof + 1d4)** | `temp_hp` | `+@prof + 1d4` Temp HP | Until Long Rest | Self |
| **Temp HP (proficiency, party)** | `temp_hp` | `+@prof` Temp HP | Until Long Rest | Party |
| **Exhaustion save (DC 15)** | `exhaustion_save` | DC 15 CON save to remove 1 exhaustion | Immediate | Self |
| **Advantage on CON saves** | `advantage` | Advantage on next Constitution save | Next Save | Self |
| **Healing (proficiency)** | `heal` | Heals hit points equal to `@prof` | Immediate | Self |
| **Restore 1 hit die** | `hit_die` | Restores 1 spent hit die | Immediate | Self |

Custom formulas and combined effects (such as Temp HP + Advantage or Damage Resistance) can also be authored directly using the JSON import system (see **[Homebrew Recipes](12-Homebrew-Recipes)**).

---

## Related Guides

- **[Cooking and Meals](9-Cooking-and-Meals)** - Rest activities, feast serving, rations, and diet profiles
- **[Homebrew Recipes](12-Homebrew-Recipes)** - GM recipe editor and JSON schema
- **[Camp and Stations](8-Camp-and-Stations)** - Campfire tiers, placement, and workbench stations
- **[Monstrous Feast](14-Monstrous-Feast-Butchering-and-Cooking)** - Butcher slain monsters and cook monster cookbook recipes
