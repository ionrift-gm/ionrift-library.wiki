# Content & Sound Packs

Ionrift modules share one content distribution path in Ionrift Library. Overlays cover terrain art, sound packs, loot data, cooking plugins, and similar expansions.

## The Patreon Library Panel

Open **Game Settings > Module Settings > Ionrift Library > Patreon Library**.

<img src="images/patreon-library.png" alt="Patreon Library panel" width="700" />

From this panel you can:
- Connect Patreon and see packs available for the current tier.
- Install **media-free** data and plugin packs with one-click cloud Install when the pack allows it.
- See update notices when a newer pack version exists.
- Import a downloaded zip for art and sound packs (and for offline installs).

### Art and sound packs (Import zip)

Core Art, Core SFX, Frost & Stone, Dust & Bone, and other packs that ship prepared art or audio do **not** use one-click cloud Install. Download the zip from Patreon (or the public download link on the pack post), then:

1. Open **Patreon Library**.
2. Click **Import zip** and select the file.
3. The pack appears under the matching module once import finishes.

Details: [Art Packs](Art-Packs) and [Setup: Resonance](2-Setup-Resonance).

Public Core downloads (same zip as the Patreon posts):
- Core Art: `https://api.ionrift.cloud/packs/public/respite-core-overlay/latest`
- Core SFX: `https://api.ionrift.cloud/packs/public/resonance-core-overlay/latest`
- Frost & Stone: `https://api.ionrift.cloud/packs/public/respite-frost-stone-overlay/latest`
- Dust & Bone: `https://api.ionrift.cloud/packs/public/respite-bone-dust-overlay/latest`

### Data and plugin packs (cloud Install)

Packs without prepared art/audio (for example many cooking, loot, and event data overlays) can still use **Install** / **Update** in Patreon Library when connected.

1. Open **Patreon Library**.
2. Connect Patreon if the pack needs a tier.
3. Click **Install** or **Update** on the pack row.
4. Wait for download and extraction to finish.

## Manual Import (zip)

Use **Import zip** whenever you have an overlay zip on disk (Patreon download, public link, or sideload).

1. Open **Patreon Library** (works without a Patreon connection).
2. Click **Import zip**.
3. Select the `.zip` file.
4. Library validates the overlay manifest and extracts under `Data/ionrift-data/overlays/`.

Legacy content-pack zip layouts are rejected. Use current overlay zips from Patreon or the public download links above.

## Custom Event Imports (Respite)

GMs can import custom `.json` event packs directly into Respite:
1. Open **Game Settings > Module Settings > Ionrift Respite**.
2. Open **Curate Event Pool** (or use **Import Custom Events** from the Content Packs panel).
3. Select your JSON file. Review the validation report, then save the event pool.

Each event uses `terrainTags` to say where it can fire. If a tag is not in the shipped or installed overlay set (for example `underdark`), Respite registers it as a **custom terrain** in the environment dropdown. Rest events for that tag work normally.

Custom terrains created from event imports are **rest events only**. Travel, forage, and hunt stay off for that tag. Those mechanics come from shipped terrain overlay packs (Patreon Library Install or **Import zip**), not from the event JSON import. For travel today, pick the closest built-in or installed terrain (for example **Dungeon** or **Catacombs** for underground travel-off rests).

### Authoring Kit (free)

The **Respite Authoring Kit** on Patreon (free tier) includes the event schema reference, a step-by-step authoring guide, and two importable example JSON packs (skill check and ambient). It covers standard rest events; disaster events and full terrain overlay authoring are documented separately.

Download: [Respite Authoring Kit](https://www.patreon.com/posts/respite-kit-your-154855569) (Patreon post) or direct: [CDN download](https://api.ionrift.cloud/packs/public/respite-authoring-kit/latest)

## Pack Dependencies & Terrain Plugins

Many features expand from installed packs:
- **Respite Terrains**: A new terrain overlay (for example Ruins, Catacombs, Arctic) registers environments in the rest setup dropdown.
- **Quartermaster Loot**: Gemstones, treasure, and terrain-specific containers feed the Loot Cache generator.
- **Resonance Sounds**: Imported sound packs merge bindings with the active sound set. Manage packs from Resonance settings after Import zip.
