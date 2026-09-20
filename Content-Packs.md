# Content & Sound Packs

Ionrift content packs are zip files. Download them in a browser, unzip them into the Foundry Data folder, then reload the world. There is no in-Foundry pack installer and no Patreon connection panel in Library.

## How it works

1. Download the pack zip from its Patreon post.
2. Unzip it so `overlay-manifest.json` sits directly in the target folder below.
3. Reload the world.

Target folders live under your Foundry **Data** directory:

```text
ionrift-data/overlays/{moduleId}/{sublayer}/
```

Examples:

| Pack | Folder |
|------|--------|
| Respite Core Art | `ionrift-data/overlays/ionrift-respite/core/` |
| Wanderer's | `ionrift-data/overlays/ionrift-respite/wanderers/` |
| Frost & Stone (Respite) | `ionrift-data/overlays/ionrift-respite/frost-stone/` |
| Cooking | `ionrift-data/overlays/ionrift-respite/cooking/` |
| Cooking Art | `ionrift-data/overlays/ionrift-respite/cooking-art/` |
| Dust & Bone (Respite) | `ionrift-data/overlays/ionrift-respite/bone-dust/` |
| Resonance Core SFX | `ionrift-data/overlays/ionrift-resonance/core/` |
| Quartermaster Core | `ionrift-data/overlays/ionrift-quartermaster/core/` |
| QM Frost & Stone | `ionrift-data/overlays/ionrift-quartermaster/frost-stone/` |
| QM Bone & Dust | `ionrift-data/overlays/ionrift-quartermaster/bone-dust/` |

Self-hosted: unzip into the same `Data` folder Foundry uses for worlds and modules. On The Forge, place the same folder tree through the Assets Library / file browser, then restart or reload the world. See [Installing on The Forge](Installing-on-The-Forge).

## Getting packs

Free packs are available from their matching [Ionrift Patreon](https://patreon.com/ionrift) posts. Download the zip from the post, use the folder table above, then reload the world.

## Patreon-gated packs

Paid overlays (for example Craft Professions, Cursewright archetype overlays) stay on their gated Patreon posts as zip attachments. Download from the post, then unzip into the folder named on that post.

Premium **modules** (Cursewright) are module zips. Install those with Foundry's **Add-on Modules** installer, not into `ionrift-data/overlays/`. Monstrous Feast installs from its public GitHub release.

## Updating a pack

Download the newer zip, replace the files in the same overlay folder, then reload the world.

## Removing a pack

Delete that overlay folder under `ionrift-data/overlays/`, then reload. Art and data from that pack stop loading.

## Custom Event Imports (Respite)

GMs can import custom `.json` event packs directly into Respite:

1. Open **Game Settings > Module Settings > Ionrift Respite**.
2. Open **Curate Event Pool** (or **Import Custom Events** where shown).
3. Select your JSON file. Review the validation report, then save the event pool.

Each event uses `terrainTags` to say where it can fire. If a tag is not in the shipped or installed overlay set (for example `underdark`), Respite registers it as a **custom terrain** in the environment dropdown. Rest events for that tag work normally.

Custom terrains created from event imports are **rest events only**. Travel, forage, and hunt stay off for that tag. Those mechanics come from terrain overlay packs on disk, not from the event JSON import. For travel today, pick the closest built-in or installed terrain (for example **Dungeon** or **Catacombs** for underground travel-off rests).

### Authoring Kit (free)

The **Respite Authoring Kit** on Patreon includes the event schema reference, a step-by-step authoring guide, and two importable example JSON packs (skill check and ambient). It covers standard rest events; disaster events and full terrain overlay authoring are documented separately.

Get the [Respite Authoring Kit on Patreon](https://www.patreon.com/posts/respite-kit-your-154855569).

Feel free to share event packs in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

## Pack Dependencies & Terrain Plugins

Many features expand from installed packs:

- **Respite Terrains**: A terrain overlay (for example Ruins, Catacombs, Arctic) registers environments in the rest setup dropdown.
- **Quartermaster Loot**: Gemstones, treasure, and terrain-specific containers feed the Loot Cache generator.
- **Resonance Sounds**: Sound packs on disk merge bindings with the active sound set after you apply the SFX preset in Resonance.
