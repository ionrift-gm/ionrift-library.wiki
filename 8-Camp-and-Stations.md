# Camp and Stations

Camp scene layout, station interactions, campfire mechanics, and logistics.

## Interface Modes: Camp Stations vs One Window

Respite supports two interface modes for managing camp. Select between them in the **Rest Interface** dropdown during Setup, or set a world default in **Module Settings > Ionrift Respite**.

<img src="images/respite/respite-interface-mode.png" alt="Rest Interface Mode dropdown showing One Window and Camp Stations" width="700" />

### Camp Stations (place on scene)

When starting a rest with **Camp Stations** selected, the module deploys station tokens onto the active scene around the party: campfire pit, workbench, and medical bedding.

<img src="images/respite/camp-hero-canvas.png" alt="Deployed camp with station tokens on the canvas" width="700" />

Station tokens use art pack assets when an art pack is installed, falling back to Foundry core icons otherwise.

### One Window (Theater of the Mind)

In **One Window** mode, no tokens are placed on the canvas. The campfire, workbench, and activity cards stay in a single panel. 7-day Gritty Realism downtime always uses One Window mode.

### Station Interactions

Select any station token on the canvas to open its panel:

| Station | Function |
|---|---|
| Campfire | Light the fire, set fire level, pledge firewood, and view comfort bonuses |
| Workbench | Activity selection, identify items, cast Detect Magic, meal management |
| Medical Bedding | Tend Wounds activity target |

### Player Gear Placement

Players can place gear tokens (bedrolls, tents, mess kits) onto the scene from the campfire menu. Placement is cosmetic. Mechanical benefits resolve from inventory ownership when **Comfort Rules** are enabled in module settings:

| Gear | Detection | Effect |
|---|---|---|
| Bedroll | Any item with "bedroll" in the name | +1 Hit Die recovery during rest |
| Tent | Any item with "tent" in the name | Encounter threshold -2, weather protection |
| Mess Kit | "Mess Kit" or "Cook's Utensils" | Advantage on exhaustion save (requires lit campfire) |

---

## Campfire Details

### Lighting the Fire

Starting the fire requires one of the following (one tool per group suffices):
- A character carrying a **Tinderbox** or **Flint and Steel**
- A character with a fire cantrip: **Produce Flame**, **Fire Bolt**, **Prestidigitation** (DnD 5e) or **Produce Flame**, **Ignition**, **Prestidigitation** (PF2e)

When the campfire minigame setting is enabled, players resolve a brief interactive timing check to strike sparks or channel magic. Weather conditions modify the check difficulty.

### Fire Tiers

| Tier | Firewood cost | Comfort modifier | Encounter modifier | Cooking |
|---|---|---|---|---|
| Cold Camp | 0 | -1 step | -3 (stealth rest) | No |
| Unlit | 0 | -1 step | None | No |
| Embers | 0 | None | None | No |
| Campfire | 1 | None | -1 | Yes |
| Bonfire | 2 | +1 step | -2 | Yes |

Firewood is pledged directly from player inventories. The GM can adjust firewood totals without consuming inventory items.

**Detection & Comfort Trade-off**:
- **Cold Camp**: Dousing the fire lowers comfort by -1 tier, but conceals the camp, reducing the encounter DC by 3.
- **Bonfire**: Burning extra fuel warms the camp (+1 comfort tier) and enables cooking, but the light is visible from far off.

### Campfire Warmth & Stances

In overnight rests and short rests with Campfire Warmth enabled, the party chooses a Camp Stance:
- **Warm Camp**: Consumes 1 firewood. Permits cooking, normal encounter DC, and grants warmth healing (+1 or +1d4 HP per Hit Die spent).
- **Cold & Dark**: Stealth camp. Saves firewood, forbids cooking, and reduces the encounter DC by 3.

### Token & Light Linking

The module syncs campfire lighting state with a matching token on the canvas:
1. Create a template Actor named `Campfire` (optionally inside an `Ionrift` folder).
2. Configure the prototype token's light settings (radius, color, animation).
3. Place the token on the scene.

When the fire is lit, the scene token's light activates using the configured values. When extinguished, the light turns off.

**Perimeter Torches**: Tokens named `Perimeter Torch` can be set to toggle in lockstep with the campfire using the `Auto-Link Torches to Campfire` setting.

---

## Camp Logistics Drawer

During rests, a slide-out Logistics Drawer is accessible from the interface header:
- Tracks total party firewood bundles and clean water reserves.
- Allows the GM to grant temporary gear condition waivers (e.g. waiving tent or bedroll requirements in sheltered structures).

---

## Camp Cleanup

When a rest finishes or is cancelled, deployed station tokens are automatically removed from the scene. If orphaned tokens persist due to a browser disconnect, use **Reset Rest State** in module settings to purge them.

---

## Tavern Rests

Tavern terrain marks the rest as a safe haven, skipping station deployment, encounter checks, and campfire management. Rest flows advance directly to activities and recovery.
