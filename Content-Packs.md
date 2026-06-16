# Content & Sound Packs

Ionrift modules are built around a robust content distribution system. Whether you're adding new cursed items, equipping terrain-specific camp containers, or importing massive sound libraries, the process is centralized in the Ionrift Library.

## The Patreon Library Panel

The easiest way to manage your content is through the **Patreon Library** panel, found in **Game Settings > Module Settings > Ionrift Library**.

<img src="images/patreon-library.png" alt="Patreon Library panel" width="700" />

This unified dashboard allows you to:
- Connect and authenticate your Patreon account.
- View available early-access modules, content overlays, and sound packs based on your current tier.
- **One-Click Install**: Download and install packs directly from the cloud without leaving Foundry.
- **Update Notifications**: The panel tracks versioning. If a newer pack version is released, an update notification will prompt you to fetch the latest changes.

### Installing a Pack via the Cloud
1. Open the **Patreon Library** panel.
2. Ensure your account is connected and your tier is active.
3. Locate the desired pack in the list and click **Install** or **Update**.
4. A progress dialog will track the download and extraction (especially helpful for large sound packs).
5. Once complete, the pack will be enabled automatically!

## Manual Import (.zip)

If you are not connected to the cloud, or you're sideloading a community-provided pack, you can install packs manually.

1. Open the **Patreon Library** panel (it's accessible even when disconnected).
2. At the bottom of the panel, click the **Install .zip** button.
3. Select your `.zip` pack file.
4. The Library will extract the contents, validate the manifest, and place the files into the correct data directory (`Data/ionrift-data/`).

> **Note on Legacy Packs:** Legacy content-pack zips are no longer supported via the import surface. Please use current-format overlay packs provided on Patreon or via the cloud connection.

## Custom Event Imports (Respite)

GMs can import custom `.json` event packs directly into Respite:
1. Open the **Respite** module settings.
2. Navigate to the **Curate Event Pool** panel.
3. Use the import function to add your JSON event pack.

Custom terrains (e.g., specific tavern types or unique wilderness areas) are recognized automatically. Travel and forage options for custom terrains default to off until enabled by the GM.

## Pack Dependencies & Terrain Plugins

Many features in Ionrift modules expand dynamically based on installed packs:
- **Respite Terrains**: Installing a new terrain overlay (e.g., Ruins, Catacombs, Arctic) automatically registers the new environments in the rest setup dropdown.
- **Quartermaster Loot**: Gemstones, treasure, and terrain-specific containers are added to the Loot Cache generator automatically.
- **Resonance Sounds**: Imported sound packs merge their bindings with your active sound set. You can manage multiple active packs from the **Sound Packs** menu, toggling them on or off individually.
