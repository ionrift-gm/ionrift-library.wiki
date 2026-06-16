# Respite: Rest Flow

A walkthrough of each rest phase. Screenshots are from the GM view unless noted.

As of v2.0, a long rest moves through up to six phases: **Setup → Travel (optional) → Camp → Activities → Events → Resolution**. The Meal phase is woven into the Activities hub rather than sitting as a standalone step.

---

## Phase 1: Setup

The GM picks the terrain, shelter, and weather. The encounter DC updates live as each factor changes.

<img src="images/flow-setup-phase.png" alt="Respite Setup Phase" width="700" />

**Terrain** sets the event pool and baseline encounter difficulty. Available terrains:

| Terrain | Base comfort | Notes |
|---------|-------------|-------|
| Forest | Sheltered | Scouting available. Foraging and hunting supported. |
| Desert | Rough | Double water requirement. Foraging limited. |
| Swamp | Rough | Disease risk events. Foraging available. |
| Mountain | Rough | Altitude and exposure events. |
| Arctic | Hostile | Double ration requirement. Severe weather. |
| Urban | Sheltered | No foraging or hunting. Markets available. |
| Dungeon | Rough | No foraging or hunting. Enclosed spaces. |
| Tavern (Safe Rest) | Safe | Bypasses events, comfort penalties, and campfire setup. Full recovery. |

Content packs can add additional terrains.

**Comfort** determines how much the party recovers:

| Level | HP | Hit Dice | Exhaustion |
|-------|----|----------|------------|
| Safe | Full | Half (round up) | -1 |
| Sheltered | Full | Half (round up) | -1 |
| Rough | Full | Half - 1 (min 1) | CON DC 10 or +1 |
| Hostile | 3/4 | Half - 2 (min 1) | CON DC 15 or +1 |

**Weather** modifies the encounter DC and can affect campfire difficulty. Available weather options change per terrain.

**Shelter** detection: Tiny Hut, Rope Trick, and Magnificent Mansion are auto-detected from party spell lists. PF2e equivalents (Cozy Cabin, Resplendent Mansion) are also recognised. Tents are detected from inventory.

The encounter DC bar shows a breakdown of every modifier so the GM knows where the number comes from.

---

## Phase 1.5: Travel (optional)

If the party is travelling before camping, the GM sets a travel duration (1+ days). Each player picks a travel activity for each day.

![Travel phase — Travel Resolution: Forest with Forage/Hunt DCs and character activity declarations](images/flow-travel-phase.png)

![Travel phase resolved — results shown with exceptional forage and hunt rolls, Resolve Day 1 button active](images/flow-travel-phase-resolved.png)

| Travel Activity | What it does |
|-----------------|-------------|
| Forage | Search for edible plants and fungi. Survival check against terrain DC. |
| Hunt | Track and bring down game. Harder than foraging, better yield. |
| Scout | Survey terrain on arrival. Improves camp comfort and reduces encounter chance. Only available on the final day. |
| Nothing | Travel without a specific task. Tend wounds, keep watch, or handle personal business. |

Travel activities produce items (foraged herbs, hunted meat) that enter the character's inventory and can be used during camp. Scouting results carry forward into the camp setup.

---

## Phase 2: Camp

Starting a long rest deploys a camp directly onto the scene. A campfire pit, workbench, weapon rack, medical bedding, and cooking station appear around the party.

![Camp on canvas — campfire station panel overlaid on scene with station tokens visible around campfire](images/camp-campfire-on-canvas.png)

### Campfire

The campfire is a physical token on the map. Click it to open the Campfire Station to adjust the fire level, spend firewood, and view fire tier effects.

![Campfire station panel — fire tier cards (Embers / Campfire / Bonfire) with Camp Comfort label](images/camp-campfire-station-panel.png)

Someone in the party needs a tinderbox, flint and steel, or a fire cantrip (Produce Flame, Fire Bolt, Prestidigitation) to light the fire. Firewood is pledged from party inventories.

| Fire Level | Comfort | Encounter DC | Cooking |
|------------|---------|-------------|---------|
| Unlit | -1 step | No modifier | No |
| Embers | No change | No modifier | No |
| Campfire | No change | -1 (quieter night) | Yes |
| Bonfire | +1 step | -2 (quieter night) | Yes |

Taverns and magical shelters (Tiny Hut, Mansion) skip campfire management automatically.

### Station tokens

Station tokens use art pack assets when available, Foundry core icons otherwise. Players can drag gear tokens (bedrolls, tents, mess kits) onto the scene from the campfire menu. Placement is aesthetic only and has no mechanical effect.

![Station tokens — Randal’s bedroll token placed on the scene canvas with camp station icon overhead](images/camp-station-bedroll-token.png)

Gear effects:

| Item | Effect |
|------|--------|
| Bedroll | +1 Hit Die recovery |
| Tent | Shelter: encounter threshold -2, weather protection |
| Mess Kit | Advantage on exhaustion save (requires lit campfire) |

### Token Linking

The module can sync the campfire state to a token on the canvas. When the campfire is lit, the token's light turns on. When the rest moves past the campfire phase, the light turns off.

Light configuration comes from a **template actor** in your world:

1. Create a folder named **Ionrift** in your Actors tab (optional, but keeps things tidy).
2. Create an Actor named **Campfire** inside that folder (or anywhere in the world).
3. Open the actor, go to the **Prototype Token** tab, and configure the **Light** section however you want (radius, color, animation).
4. Place a token from that actor onto your scene.
5. Start a rest. The module detects the token and reads the light config from the actor.

The module checks for the actor inside an "Ionrift" folder first. If it does not find one there, it falls back to any world actor with a matching name.

If no template actor exists, the module uses built-in defaults (warm orange torch glow, bright 20, dim 40). The name match is case-insensitive.

---

## Phase 3: Activities

Each character picks one camp activity for the night. The Activities phase uses a **Workbench hub** with three tabs: **Activity**, **Identify**, and **Meals**.

<img src="images/workbench-hub.png" alt="Workbench hub showing Activities and Identify tabs with Focus and Potion slots" width="700" />

Players pick from their own client. Most activities are self-serve; the GM doesn't need to manage each one.

There's a tension between guarding the camp and getting rest. Someone on watch is safe if a fight breaks out but recovers less. Someone resting fully recovers better but wakes up groggy.

### Camp duties

Shared activities that protect the party.

| Activity | What it does | If combat occurs |
|----------|-------------|-----------------|
| Keep Watch | No check. Stand guard. Party gains +1 initiative per watcher. | +3 initiative, surprise immune |
| Scout Perimeter | Stealth (or Perception) DC 14. Identify approaches, spot threats. | Advantage on initiative and surprise saves |
| Set Up Defenses | Stealth (or Survival) DC 12, group. Lowers encounter chance by 2. | On success: +1 party initiative |
| Tend Wounds | Medicine DC 12. Heals target now + boosts their recovery tier. Kit: advantage. | Normal readiness |

### Personal activities

For your own character.

| Activity | What it does | If combat occurs |
|----------|-------------|-----------------|
| Rest Fully | Comfort +1 tier, +1 bonus HD. At hostile/rough, net +2 HD over other activities. | Disadvantage on initiative and surprise |
| Training | Best ability DC 15 for XP (45 success, 15 fail). Diminishing returns per streak. Level 5 cap. | +2 initiative (warmed up) |
| Fletch Arrows | Sleight of Hand (or Nature) DC 12. Yields 1d4 + proficiency bonus arrows or bolts. | Normal readiness |
| Pray / Meditate | Religion (or Insight) DC 10. On success, temp HP = proficiency bonus. | Disadvantage on initiative |
| Study | Best of Arcana/History/Investigation/Nature/Religion DC 12. GM may share a clue on success. | Disadvantage on initiative |
| Tell Tales | Performance DC 10. Inspiration for one ally; all on exceptional (18+). | Normal readiness |
| Other | No check, no mechanical effect. Roleplay, journal, socialise. | Normal readiness |

### Arcane activities (spell-gated)

These only show up in the grid if the character has the right spells.

| Activity | What it does | If combat occurs |
|----------|-------------|-----------------|
| Identify Items (Scan) | Ritual Detect Magic/Identify. Scan party gear for magical auras. Free action, no activity slot used. | Normal readiness |
| Copy Spell | Arcana DC 10 + spell level. Costs 50gp per level. Scroll consumed regardless. | Disadvantage on initiative and surprise |

### Cooking (profession-gated)

Characters with Cook's Utensils can select **Cook a Meal** as their rest activity. The Workbench cooking tab shows available recipes, required ingredients, and a crafting interface.

![Cooking tab — recipe list on left, Hearty Stew selected with DC 12, ingredients, and Standard/Ambitious approach](images/cooking-recipe-selection.png)

Completed meals go into the cook's inventory and can be served to the party. Certain meals grant a **Well Fed** buff when consumed: an ActiveEffect with mechanical benefits (advantage on Constitution saves, bonus temp HP) that persists until the next long rest.

**Feasts** are meals flagged for party-wide distribution. When served, each party member either eats immediately or receives the meal in their inventory. Feast ingredient costs scale with party size.

![Feast distribution — Hearty Stew served, party member avatars all checked as fed](images/cooking-feast-served.png)

### Identify sharing

Characters with the Identify spell prepared can offer identification services through the Workbench **Identify** tab. Unidentified items from the entire party are pooled into a shared view, and the caster can identify them on behalf of their owners.

![Identify tab — pooled unidentified items from party: Traveller’s Cloak, Shortsword, Leather Gauntlets, Etched Dagger](images/workbench-identify-tab.png)

### Detect Magic

Casting Detect Magic at the Workbench triggers a visual cast animation with expanding rings. All magic items in the caster's inventory glow. The scan highlights both identified and unidentified magical items. A dismiss toggle lets the caster end the effect.

![Detect Magic — Examine tab with item slots and Detect Magic / Submit Identify buttons](images/workbench-detect-magic.png)

### Potion tasting

Unidentified potions can be tasted at the Workbench to attempt identification. Limited to one potion at a time.

### AFK tracking

Characters can be marked as AFK at any time during the session. The rest flow recognises AFK characters and prompts the GM before including them. State persists through page refreshes.

![AFK HUD strip — party member status row with lock icon and “I’m back” button](images/flow-afk-hud-strip.png)

---

## Phase 4: Events

The GM rolls against the encounter DC. Events pull from terrain-tagged pools with weighted selection. The system tracks event history so the same event won't repeat until the pool cycles.

![Event encounter — Flash Storm event card with DC 13 Survival group check, narrative outcomes, and GM override buttons](images/flow-event-encounter.png)

Events resolve on a **4-tier scale** based on how far above or below the DC the roll lands:

| Outcome | Condition |
|---------|-----------|
| Triumph | Beat DC by 5+ |
| Success | Meet or beat DC |
| Mixed | Miss DC by less than 5 |
| Failure | Miss DC by 5+ |

The GM always has override controls with **Force Pass** and **Force Fail** buttons.

Events can be:

- **Encounters** - Combat threats, hostile creatures
- **Complications** - Weather hazards, equipment damage, resource loss
- **Discoveries** - Beneficial finds, loot, useful locations

Some events present the GM with **decision trees**: choices that branch into different outcomes. When a disaster choice involves player rolls, each player rolls their own skill check instead of the GM rolling for them.

<!-- 📸 SCREENSHOT: Disaster decision tree with per-character roll modifiers -->

The GM can configure per-character roll modifiers (Normal, Advantage, Disadvantage, Force Pass, Force Fail) before dispatching the roll request. A GM Guidance flyout panel provides scene-setting notes and tactical guidance.

### Natural 1 and 20

- **Nat 1** triggers a disaster: the GM picks one major event or two minor events
- **Nat 20** guarantees a discovery regardless of the roll result

### Event Browser

GMs can open a read-only event viewer from the Pack Registry to browse every loaded event with terrain filter, sentiment badge, and full outcome narratives. The base event pack can be disabled to run purely custom content.

---

## Phase 4.5: Meals

When food tracking is enabled in settings, the meal interface appears inside the Workbench **Meals** tab during the Activities phase.

![Meals tab — food and water drag slots per character with Randal’s available inventory listed below](images/cooking-rations-tab.png)

Players drag ration items from inventory onto the food and water slots. Characters who go without may need Constitution saves or gain exhaustion, following the 5e variant rules.

If a character has been travelling for multiple days before resting, the system tracks each day's meals separately.

### Diet profiles

The GM can set per-character dietary rules through the **Diet Profiles** menu in module settings. Presets include Warforged (no food/water needed), Herbivore, and custom overrides.

### Starvation and dehydration

Missing meals triggers CON saves. Exhaustion stacks following the standard 5e variant rules. Dehydration is tracked separately from hunger. Terrain-specific requirements (double water in desert, double rations in arctic) are enforced automatically.

---

## Phase 5: Resolution

HP, hit dice, spell slots, and exhaustion are processed automatically based on the comfort level. Each player is presented with the full results of their rest privately. The GM sees the full party breakdown.

![Resolution panel — full v2 resolution with activity summary, per-character HP/HD recovery chips, and CON save results](images/flow-resolution-panel.png)

Characters who slept in heavy armor take reduced recovery (optional Xanathar's rules) if the setting is enabled.

Event effects (damage, conditions, resource loss) are factored into the final numbers. Well Fed buffs from cooked meals are stamped with duration data so they persist until the next long rest.

---

## Short Rest

The Short Rest is a separate single-screen wizard. It features:
- **Live HD Spending**: Click Hit Dice to roll and recover HP instantly, per-die.
- **Arcane Recovery**: For classes that recover spell slots on a short rest (Wizards, Warlocks), a spell slot recovery interface is built right in.
- **Song of Rest**: The Bard's bonus healing die is applied according to your timing setting (either injected into the final resolution, or applied immediately on the first Hit Die spent).
- **Shelter Detection**: The short rest wizard automatically detects if the party is resting in a Tiny Hut or a purchased Tavern room.

<img src="images/short-rest-wizard.png" alt="Short Rest wizard with per-character HD spending, Arcane Recovery, and class features" width="700" />

When the **Max Hit Dice** homebrew setting is enabled, each Hit Die heals for its maximum value plus CON modifier instead of rolling.
