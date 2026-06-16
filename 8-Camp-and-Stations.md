# Camp and Stations

How the camp scene works, station interactions, and gear placement.

## Interface Modes: Camp Stations vs One Window

Respite supports two interface modes for managing your camp. You choose between them in the **Rest Interface** dropdown during the Setup phase, or set a default in **Module Settings > Ionrift Respite**.

<img src="images/respite-interface-mode.png" alt="Rest Interface Mode dropdown showing One Window and Camp Stations" width="700" />

### Camp Stations (place on scene)
When the GM starts a long rest with **Camp Stations** selected, the module deploys a physical camp layout onto the active scene. Station tokens (campfire pit, workbench, weapon rack, medical bedding, and cooking station) are placed automatically around the party's position.

<img src="images/camp-hero-canvas.png" alt="Deployed camp with station tokens on the canvas" width="700" />

Station tokens use art pack assets when an art pack is installed, and fall back to Foundry core icons otherwise.

### One Window (Theater of the Mind)
In **One Window** mode, no tokens are placed on the canvas. Instead, all camp interactions — including the campfire ceremony, workbench activities, and cooking — happen directly inside a single centered UI panel. This is ideal for campaigns that rely on theater of the mind, region maps, or landing pages rather than tactical grids.

### Interacting with stations

Click any station token on the canvas to open its interaction panel. Each station serves a different function during the rest:

| Station | Function |
|---------|----------|
| Campfire | Play the lighting ceremony minigame, manage fire level, pledge firewood |
| Workbench | Activity selection, identify items, cast Detect Magic, meal management |
| Weapon Rack | Gear stashing (visual) |
| Medical Bedding | Tend Wounds activity target |
| Cooking Station | Recipe crafting interface |

### Player gear placement

Players can drag gear tokens (bedrolls, tents, mess kits) onto the scene from the campfire menu. Placement is aesthetic only and does not affect mechanics. The module detects gear by checking each character's inventory, not by token position on the canvas.

Gear effects are driven by inventory ownership:

| Gear | Detection | Effect |
|------|-----------|--------|
| Bedroll | Any item with "bedroll" in the name | +1 Hit Die recovery during rest |
| Tent | Any item with "tent" in the name | Encounter threshold -2, weather protection |
| Mess Kit | "Mess Kit" or "Cook's Utensils" | Advantage on exhaustion save when campfire is lit |

## Campfire details

### The Campfire Ceremony

Lighting the fire is an interactive minigame during the camp phase. The fire requires one of:
- A character with a **Tinderbox** or **Flint and Steel** in inventory
- A character with a fire cantrip: **Produce Flame**, **Fire Bolt**, **Prestidigitation** (DnD5e) or **Produce Flame**, **Ignition**, **Prestidigitation** (PF2e)

When a player clicks the "Light Fire" button, an interactive mini-game prompts them to strike the flint or channel the cantrip. If they fail the check (or the wind blows it out, based on weather conditions), they must try again or have another party member attempt it.

### Fire tiers

| Tier | Firewood cost | Comfort modifier | Encounter modifier | Cooking |
|------|--------------|-------------------|-------------------|---------|
| Unlit | 0 | -1 step | None | No |
| Embers | 0 | None | None | No |
| Campfire | 1 | None | -1 | Yes |
| Bonfire | 2 | +1 step | -2 | Yes |

### Firewood pledging

Players pledge firewood from their inventory. The GM can add firewood without consuming items. Fire level can only increase when enough firewood is pledged.

### Auto-fire

Tavern terrain lights the campfire automatically with no kindling or cantrip needed. The linked scene token syncs with the hearth state.

### Token linking

The campfire syncs its light state to a matching token on the canvas. See the **[Setup: Respite](6-Setup-Respite)** guide for how to configure the template actor.

When the fire is lit, the module copies the prototype token's light configuration onto the scene token. When the fire goes out, the light is removed. If no template actor exists, built-in defaults are used (warm orange glow, bright 20, dim 40).

Perimeter torch tokens can also be linked to toggle with the campfire. Configure the torch token name in hidden settings.

## Camp cleanup

When the rest resolves or is cancelled, the module removes all deployed camp and station tokens from the scene. The Reset Rest State menu in settings also cleans up orphaned tokens.

## Tavern rests

Tavern terrain skips the camp deployment and campfire management phases entirely. The rest flow moves directly from Setup to Activities. Supplies are assumed to be available, so there is no foraging, hunting, or firewood management.
