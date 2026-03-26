# Respite: Rest Flow

A walkthrough of each rest phase. Screenshots are from the GM view unless noted.

## Phase 1: Setup

The GM picks the terrain, shelter, and weather. The encounter DC updates live as each factor changes.

![Setup phase with terrain, comfort, and encounter DC](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/setup.png)

**Terrain** sets the event pool and baseline encounter difficulty. Available terrains include forest, desert, swamp, coast, arctic, mountain, underdark, urban, ruins, dungeon, and tavern. Each terrain has its own events and base DC.

**Comfort** determines how much the party recovers:

| Level | HP | Hit Dice | Exhaustion |
|-------|----|----------|------------|
| Safe | Full | Full | -1 |
| Sheltered | Full | Half (round up) | -1 |
| Rough | Half (round up) | Half (round up) | -1 |
| Exposed | Half (round up) | Quarter (min 1) | No reduction |

**Weather** modifies the encounter DC and can affect campfire difficulty.

The encounter DC bar shows a full breakdown of every modifier so the GM knows exactly where the number comes from.

## Phase 2: Activities

Each character picks one camp activity for the night. The GM assigns for NPCs. Players pick their own via their client.

![Activity grid with character tiles](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/Activities.png)

Available activities:

| Activity | Camp benefit | Combat bonus |
|----------|-------------|--------------|
| Keep Watch | Lowers encounter DC | Initiative bonus |
| Scout Perimeter | Perception check to lower threshold | Advantage vs. surprised |
| Rest Fully | None | None |
| Fortify Camp | Raises defenses (stacks) | AC bonus in camp |
| Train | None | Varies |
| Tend Campfire | Keeps fire burning | None |
| Study / Identify | Item identification, spell copying | None |

### Campfire

The campfire is a side panel that opens during activities. Players drag Kindling from their inventory onto the fire to fuel it. The GM cannot add firewood directly.

Fire level affects both comfort and encounter modifiers:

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

When the campfire is lit, the module copies the prototype token's light configuration onto the scene token. When the fire goes out, the light is removed. This means you configure the light once on the actor and every scene that uses a token from it gets the same campfire glow.

If no template actor exists, the module uses built-in defaults (warm orange torch glow, bright 20, dim 40).

The name match is case-insensitive. If the module finds a matching token, the GM sees a green "linked" indicator in the campfire drawer.

Magical shelter (Leomund's Tiny Hut, Mordenkainen's Mansion) and taverns skip campfire management automatically.

## Phase 3: Events

The GM rolls against the encounter DC. Events are pulled from terrain-tagged pools with weighted selection. The system tracks disaster history so the same disaster will not repeat until the pool cycles.

![Scout discovers a hidden spring](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/scout_event.png)

Events can be:

- **Encounters** - Combat threats, hostile creatures
- **Complications** - Weather hazards, equipment damage, resource loss
- **Discoveries** - Beneficial finds, loot, useful locations

Some events present the GM with decision trees: choices that branch into different outcomes. The GM narrates the result before proceeding.

### Natural 1 and 20

- **Nat 1** triggers a disaster: the GM picks one major event or two minor events
- **Nat 20** guarantees a discovery regardless of the roll result

## Phase 3.5: Meals (optional)

When food tracking is enabled in settings, the rations phase appears after activities.

![Meal tracking with empty plates](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/meal_empty.png)

Players drag ration items from inventory onto the food and water plates. Characters who go without may need Constitution saves or gain exhaustion, following the 5e variant rules.

![Meal tracking with rations applied](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/meal_full.png)

If a character has been starving for multiple rests, the system tracks consecutive missed meals and escalates penalties.

![Dehydration CON save triggered](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/dehydration.png)

## Phase 4: Resolution

HP, hit dice, spell slots, and exhaustion are processed automatically based on the comfort level. Each player receives a private whisper with their personal recovery summary. The GM sees the full party breakdown.

![Resolution panel with recovery details](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/resolution.png)

Characters who slept in heavy armor take reduced recovery (Xanathar's rules) if the setting is enabled.

Event effects (damage, conditions, resource loss) are factored into the final numbers.

## Reflection

After resolution, the GM can optionally narrate a campfire moment before closing. This is purely narrative.

![Campfire reflection moment](https://raw.githubusercontent.com/ionrift-gm/ionrift-respite/master/assets/screenshots/reflection.png)
