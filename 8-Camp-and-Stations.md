# Camp and Stations

How the camp scene works, station interactions, and gear placement.

## Camp deployment

When the GM starts a long rest (after setup), the module deploys a camp layout onto the active scene. Station tokens — campfire pit, workbench, weapon rack, medical bedding, and cooking station — are placed automatically around the party's position.

![Full camp deployed — campfire, workbench, weapon rack, bedroll, and cooking station arranged on the River scene](images/camp-hero-canvas.png)

![Make Camp placement — campfire pit preview following the pointer before being dropped](images/camp-make-camp-placement.png)

Station tokens use art pack assets when an art pack is installed, and fall back to Foundry core icons otherwise.

### Interacting with stations

Click any station token on the canvas to open its interaction panel. Each station serves a different function during the rest:

| Station | Function |
|---------|----------|
| Campfire | Manage fire level, pledge firewood, view comfort effects |
| Workbench | Activity selection, identify items, meal management |
| Weapon Rack | Gear stashing (visual) |
| Medical Bedding | Tend Wounds activity target |
| Cooking Station | Recipe crafting interface |

### Player gear placement

Player gear (bedrolls, tents, mess kits) is detected from inventory and placed around the camp automatically. Each piece of gear provides a mechanical benefit:

| Gear | Detection | Effect |
|------|-----------|--------|
| Bedroll | Any item with "bedroll" in the name | +1 Hit Die recovery during rest |
| Tent | Any item with "tent" in the name | Encounter threshold -2, weather protection |
| Mess Kit | "Mess Kit" or "Cook's Utensils" | Advantage on exhaustion save when campfire is lit |

Gear placement can be adjusted by dragging tokens on the canvas during the Camp phase. Placement must be within 3 squares of the campfire. Tokens cannot overlap.

## Campfire details

### Lighting the fire

The fire requires one of:
- A character with a **Tinderbox** or **Flint and Steel** in inventory
- A character with a fire cantrip: **Produce Flame**, **Fire Bolt**, **Prestidigitation** (DnD5e) or **Produce Flame**, **Ignition**, **Prestidigitation** (PF2e)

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

Tavern terrain lights the campfire automatically — no kindling or cantrip needed. The linked scene token syncs with the hearth state.

### Token linking

The campfire syncs its light state to a matching token on the canvas. See the **[Setup: Respite](6-Setup-Respite)** guide for how to configure the template actor.

When the fire is lit, the module copies the prototype token's light configuration onto the scene token. When the fire goes out, the light is removed. If no template actor exists, built-in defaults are used (warm orange glow, bright 20, dim 40).

Perimeter torch tokens can also be linked to toggle with the campfire. Configure the torch token name in hidden settings.

## Camp cleanup

When the rest resolves or is cancelled, the module removes all deployed camp and station tokens from the scene. The Reset Rest State menu in settings also cleans up orphaned tokens.

## Tavern rests

Tavern terrain skips the camp deployment and campfire management phases entirely. The rest flow moves directly from Setup to Activities. Supplies are assumed to be available — no foraging, hunting, or firewood management.
