# Art Packs

Replace Respite's placeholder terrain banners and station tokens with your own artwork. This page covers the folder structure, file names, and how to install an art pack you have made or been given.

## Overview

Art packs are folders (often shared as ZIP files) of terrain banners and station token art. When placed in the Respite overlay folder, these images replace the placeholder banner shown at the top of each rest phase and the default station tokens deployed during camp setup.

Respite itself ships no art. Without an art pack it uses one placeholder banner and Foundry core icons.

## File structure

Each art pack is its own folder under the Respite overlay folder:

```text
ionrift-data/overlays/ionrift-respite/my-art/
  overlay-manifest.json
  art/
    terrains/
      forest/
        banner.png
        setup.png
        events.png
        resolve.png
      desert/
        banner.png
    tokens/
      campfire_pit.webp
      workbench.webp
      weapon_rack.webp
      medical_bed.webp
      cooking_utensils.webp
      cooking_basic.webp
      bedroll.webp
      tent.webp
      messkit.webp
      build_site.webp
```

- `overlay-manifest.json` must sit directly inside the pack folder, or Respite skips the folder. For your own art it can be as short as `{}`.
- Banners go in `art/terrains/` (Respite also checks `data/terrains/`).
- Tokens go in `art/tokens/` (Respite also checks `assets/tokens/`).
- You can include only banners, only tokens, or both.

<!-- VERIFY: a hand-made pack with an empty `{}` overlay-manifest.json has not been tested in a live world. The code (ionrift-library 3.2.0 OverlayService.listInstalledSublayers) only needs the file to exist. -->

### Terrain banners

Each terrain folder holds up to four images, one per rest phase. Names are fixed, lowercase, and `.png`:

| File | Where it appears |
|------|--------------------|
| `banner.png` | Activities, camp, and any phase without its own image |
| `setup.png` | Rest setup |
| `events.png` | Events phase and the night watch |
| `resolve.png` | Resolution and dawn |

Always include `banner.png`. If a phase image is missing, Respite shows that terrain's `banner.png` instead.

Short rests use a terrain folder named `short-rest`, with `banner.png` and `rope_trick.png` (shown when the party shelters in Rope Trick).

### Station tokens

Names are fixed and `.webp`:

| File | Station |
|------|---------|
| `campfire_pit.webp` | Campfire |
| `workbench.webp` | Workbench |
| `weapon_rack.webp` | Weapon rack |
| `medical_bed.webp` | Medical bed |
| `cooking_utensils.webp` | Cooking area, with cooking utensils |
| `cooking_basic.webp` | Cooking area, without utensils |
| `bedroll.webp` | Bedroll (also used for shared bedrolls) |
| `tent.webp` | Tent |
| `messkit.webp` | Mess kit |
| `build_site.webp` | Build site |

Any token you leave out keeps its Foundry core icon.

## Supported terrains

Terrain folder names must match the terrain id exactly (lowercase). Built-in terrains:

`forest` `desert` `swamp` `urban` `dungeon` `tavern`

Terrains added by installed terrain packs use their own ids. You do not need to include every terrain. Any terrain your pack doesn't cover keeps the placeholder banner.

## Optional: art-manifest.json

To use your own folder names, add `art-manifest.json` next to `overlay-manifest.json`. Paths are relative to the pack folder:

```json
{
  "schema": 1,
  "priority": 0,
  "terrainBanners": "art/terrains",
  "stationTokens": "art/tokens",
  "itemIcons": {
    "name:Rations": "art/icons/rations.webp"
  }
}
```

- `terrainBanners` and `stationTokens` point at the banner and token folders. File names inside them are the same as above.
- `itemIcons` swaps the icons of Respite items. Removing the pack restores the originals. Keys are `recipe:<recipe id>`, `item:<item ref>` or `name:<item name>`.
- `priority` decides which pack wins when two packs cover the same terrain or token. Higher wins. Packs without `art-manifest.json` rank below packs with one.

## Image specs

| Property | Recommendation |
|----------|---------------|
| Banners | `.png`. Shown as a 120px-high strip across the window, cropped from the centre, so wide images work best. |
| Station tokens | `.webp`, square, 200×200px minimum. |
| File size | Keep individual files under 500KB for fast loading. |

## Installing an art pack

1. Make a folder for the pack under the Respite overlay folder, for example:

```text
ionrift-data/overlays/ionrift-respite/my-art/
```

2. Unzip or copy the pack into that folder, so `overlay-manifest.json` sits directly inside `my-art/`.
3. Reload the world as the GM. Respite scans for art when a GM loads the world, and players see the result from that scan.

General folder rules for all packs: [Content Packs](Content-Packs).

## Replacing an existing pack

Replace the files in the same overlay folder, then reload as the GM.

## Uninstalling

Delete that pack's folder under `ionrift-data/overlays/ionrift-respite/`, then reload as the GM. Art reverts to the placeholder banner and Foundry core icons.

## The Forge

Place the same `ionrift-data/overlays/...` tree through The Forge file browser / Assets Library, then reload or restart. Details: [Installing on The Forge](Installing-on-The-Forge).

Feel free to share art packs in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

Questions: [Discord](https://discord.gg/vFGXf7Fncj).
