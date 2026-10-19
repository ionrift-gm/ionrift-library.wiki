# Content Packs

Content packs are folders of extra data that Ionrift modules read from your Foundry Data folder. Nothing installs them from inside Foundry, and Ionrift Library no longer fetches packs when you connect Patreon in its settings. That stopped in July 2026.

Packs add to the modules you already run, so the matching module needs to be installed and enabled.

## Where packs go

Every pack lives under your Foundry **Data** directory, next to `modules` and `worlds`:

```text
ionrift-data/overlays/{moduleId}/{sublayer}/
```

Each pack goes into its own sublayer folder, so that `overlay-manifest.json` sits directly inside it.

| Module | Pack folder |
|--------|-------------|
| Respite | `ionrift-data/overlays/ionrift-respite/` |
| Quartermaster | `ionrift-data/overlays/ionrift-quartermaster/` |
| Resonance | `ionrift-data/overlays/ionrift-resonance/` |
| Cursewright | `ionrift-data/overlays/ionrift-cursewright/` |

Self-hosted: unzip into the same `Data` folder Foundry uses for worlds and modules. Hosted servers: place the same folder tree through your host's file manager. On The Forge, see [Installing on The Forge](Installing-on-The-Forge).

## Updating a pack

Unzip the newer version over the same folder, then reload the world.

## Removing a pack

Delete that pack's folder under `ionrift-data/overlays/`, then reload. Data and art from that pack stop loading.

## Modules are separate

Premium and Early Access **modules** (Cursewright, Voice) are not packs. They install through Foundry's **Add-on Modules** with a personal link from the [Module Shelf](https://ionrift.cloud/module-shelf/). See [Setup: Cursewright](11-Setup-Cursewright) and [Setup: Voice](19-Setup-Voice). Free modules install from Foundry's package browser or their GitHub manifest.

## Custom Event Imports (Respite)

GMs can import custom `.json` event packs directly into Respite:

1. Open **Game Settings > Module Settings > Ionrift Respite**.
2. Open **Curate Event Pool** (or **Import Custom Events** where shown).
3. Select your JSON file. Review the validation report, then save the event pool.

Each event uses `terrainTags` to say where it can fire. If a tag is not in the shipped or installed overlay set (for example `underdark`), Respite registers it as a **custom terrain** in the environment dropdown. Rest events for that tag work normally.

Custom terrains created from event imports are **rest events only**. Travel, forage, and hunt stay off for that tag. Those mechanics come from terrain overlay packs on disk, not from the event JSON import. For travel today, pick the closest built-in or installed terrain (for example **Dungeon** or **Catacombs** for underground travel-off rests).

### Authoring Kit (free)

The **Respite Authoring Kit** includes the event schema reference, a step-by-step authoring guide, and two importable example JSON packs (skill check and ambient). It covers standard rest events; disaster events and full terrain overlay authoring are documented separately.

Get the [Respite Authoring Kit on Patreon](https://www.patreon.com/posts/respite-kit-your-154855569).
<!-- VERIFY: where the Authoring Kit lives now. It is not in the Overlay Shelf catalogue, and its old direct download link returns 404 (outdated-posts-audit #11). Replace this link once that is settled. -->

Feel free to share event packs in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

## Pack Dependencies & Terrain Plugins

Many features expand from installed packs:

- **Respite Terrains**: A terrain overlay (for example Ruins, Catacombs, Arctic) registers environments in the rest setup dropdown.
- **Quartermaster Loot**: Gemstones, treasure, and terrain-specific containers feed the Loot Cache generator.
- **Resonance Sounds**: Sound packs on disk merge bindings with the active sound set after you apply the SFX preset in Resonance.

Questions: [Discord](https://discord.gg/vFGXf7Fncj).
