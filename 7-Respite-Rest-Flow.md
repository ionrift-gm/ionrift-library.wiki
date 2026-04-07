# Respite: Rest Flow

A walkthrough of each rest phase. Screenshots are from the GM view unless noted.

## Phase 1: Setup

The GM picks the terrain, shelter, and weather. The encounter DC updates live as each factor changes.

![Setup phase with terrain, comfort, and encounter DC](https://media.githubusercontent.com/media/ionrift-gm/ionrift-respite/master/assets/screenshots/pure/01_setup_environment.png)

**Terrain** sets the event pool and baseline encounter difficulty. Available terrains include forest, desert, swamp, coast, arctic, underdark, urban, ruins, dungeon, and tavern. Each terrain has its own events and base DC.

**Comfort** determines how much the party recovers:

| Level | HP | Hit Dice | Exhaustion |
|-------|----|----------|------------|
| Safe | Full | Full | -1 |
| Sheltered | Full | Half (round up) | -1 |
| Rough | Half (round up) | Half (round up) | -1 |
| Exposed | Half (round up) | Quarter (min 1) | No reduction |

**Weather** modifies the encounter DC and can affect campfire difficulty.

The encounter DC bar shows a breakdown of every modifier so the GM knows where the number comes from.

## Phase 2: Activities

Each character picks one camp activity for the night. Players pick from their own client. Most activities are self-serve; the GM doesn't need to manage each one.

![Activity grid with character tiles and campfire](https://media.githubusercontent.com/media/ionrift-gm/ionrift-respite/master/assets/screenshots/pure/13_activities_caster.png)

There's a tension between guarding the camp and getting rest. Someone on watch is safe if a fight breaks out but recovers less. Someone resting fully recovers better but wakes up groggy.

### Camp duties

Shared activities that protect the party.

| Activity | What it does | If combat occurs |
|----------|-------------|-----------------|
| Keep Watch | Stand guard, lower encounter DC | +3 initiative, cannot be surprised |
| Scout Perimeter | Stealth check, map escape routes | Advantage on initiative and surprise saves |
| Set Up Defenses | Group activity, tripwires and camouflage | -2 encounter threshold, +1 initiative |
| Tend Wounds | Medicine check, heal a companion | Normal readiness |

### Personal activities

For your own character.

| Activity | What it does | If combat occurs |
|----------|-------------|-----------------|
| Rest Fully | Comfort level +1 tier | Disadvantage on initiative and surprise (deep sleep) |
| Training | Ability check for XP, diminishing returns | +2 initiative (warmed up) |
| Forage | Survival check for materials | -5 initiative (away from camp) |
| Fletch Arrows | Craft arrows from firewood | Normal readiness |

### Arcane activities (spell-gated)

These only show up in the grid if the character has the right spells.

| Activity | What it does | If combat occurs |
|----------|-------------|-----------------|
| Identify Items (Scan) | Ritual Detect Magic/Identify. Scan party gear for magical auras. Free action, no activity slot used. | Normal readiness |
| Attune Item | Pick from un-attuned inventory, tracks attunement slots (X/3) | Disadvantage on initiative (meditation) |
| Copy Spell | Full PHB workflow. Pick spell level, system works out gold cost, rolls Arcana. GM gets a socket approval request. | Disadvantage on initiative and surprise |

### Campfire

The campfire is a side panel that opens during activities. Players drag Kindling from their inventory onto the fire to fuel it. The whittle button lets anyone contribute without burning inventory items.

Fire level affects comfort and encounter modifiers:

| Fire Level | Comfort | Encounter DC |
|------------|---------|-------------|
| Unlit | -1 step | No modifier |
| Embers | No change | No modifier |
| Campfire | No change | +1 (light aids watch) |
| Bonfire | +1 step | -1 (visible from distance) |

#### Token Linking

The module can sync the campfire state to a token on the canvas. When the campfire is lit, the token's light turns on. When the rest moves past the campfire phase, the light turns off.

Light configuration comes from a **template actor** in your world:

1. Create a folder named **Ionrift** in your Actors tab (optional, but keeps things tidy).
2. Create an Actor named **Campfire** inside that folder (or anywhere in the world).
3. Open the actor, go to the **Prototype Token** tab, and configure the **Light** section however you want (radius, color, animation).
4. Place a token from that actor onto your scene.
5. Start a rest. The module detects the token and reads the light config from the actor.

The module checks for the actor inside an "Ionrift" folder first. If it does not find one there, it falls back to any world actor with a matching name.

When the campfire is lit, the module copies the prototype token's light configuration onto the scene token. When the fire goes out, the light is removed. You configure the light once on the actor and every scene that uses a token from it gets the same campfire glow.

If no template actor exists, the module uses built-in defaults (warm orange torch glow, bright 20, dim 40).

The name match is case-insensitive. If the module finds a matching token, the GM sees a green "linked" indicator in the campfire drawer.

Magical shelter (Leomund's Tiny Hut, Mordenkainen's Mansion) and taverns skip campfire management automatically.

## Phase 3: Events

The GM rolls against the encounter DC. Events pull from terrain-tagged pools with weighted selection. The system tracks disaster history so the same disaster won't repeat until the pool cycles.

![Event encounter threshold with DC breakdown](https://media.githubusercontent.com/media/ionrift-gm/ionrift-respite/master/assets/screenshots/pure/08_events_threshold.png)

Events can be:

- **Encounters** - Combat threats, hostile creatures
- **Complications** - Weather hazards, equipment damage, resource loss
- **Discoveries** - Beneficial finds, loot, useful locations

Some events present the GM with decision trees: choices that branch into different outcomes. Skill checks resolve on a 4-tier scale based on how far above or below the DC the roll lands. Beat it by 5 or more and you get a triumph. Miss it by less than 5 and the outcome is softer than a full failure. The GM always has override controls with Force Pass and Force Fail buttons.

![Vermin Nest event with group Nature check](https://media.githubusercontent.com/media/ionrift-gm/ionrift-respite/master/assets/screenshots/pure/12_events_vermin.png)

### Natural 1 and 20

- **Nat 1** triggers a disaster: the GM picks one major event or two minor events
- **Nat 20** guarantees a discovery regardless of the roll result

## Phase 3.5: Meals (optional)

When food tracking is enabled in settings, the rations phase appears after activities.

![Rations phase with drag-and-drop food and water](https://media.githubusercontent.com/media/ionrift-gm/ionrift-respite/master/assets/screenshots/pure/06_rations.png)

Players drag ration items from inventory onto the food and water plates. Characters who go without may need Constitution saves or gain exhaustion, following the 5e variant rules.

If a character has been starving for multiple rests, the system tracks consecutive missed meals and escalates penalties.

## Phase 4: Resolution

HP, hit dice, spell slots, and exhaustion are processed automatically based on the comfort level. Each player is presented with the full results of their rest privately. The GM sees the full party breakdown.

![Resolution panel with recovery details](https://media.githubusercontent.com/media/ionrift-gm/ionrift-respite/master/assets/screenshots/pure/09_resolution.png)

Characters who slept in heavy armor take reduced recovery (optional Xanathar's rules) if the setting is enabled.

Event effects (damage, conditions, resource loss) are factored into the final numbers.
