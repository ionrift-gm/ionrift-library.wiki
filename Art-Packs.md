# Art Packs

Replace Respite's placeholder terrain banners and station tokens with your own artwork. This page covers the folder structure, supported formats, and how to install an art pack you have made or been given.

## Overview

Art packs are folders (often shared as ZIP files) containing terrain images and station token art organized by environment. When placed in the Respite overlay folder, these images replace the default placeholder banners shown during each phase of the rest flow and the default station tokens deployed during camp setup.

Respite itself ships no art. Without an art pack it uses placeholder banners and Foundry core icons.

## File structure

<!-- VERIFY: check this layout against Respite's ArtOverlayCatalog.js before publishing. The code probes `data/terrains` or `art/terrains` for banners, `art/tokens` or `assets/tokens` for station tokens, and reads an optional `art-manifest.json`. It does not look in `stations/`. -->

```
my-art-pack.zip
  data/
    terrains/
      forest/
        banner.png
        setup.png
        events.png
        resolve.png
      desert/
        banner.png
        setup.png
        events.png
        resolve.png
    stations/
      campfire.webp
      workbench.webp
      weapon_rack.webp
      medical_bedding.webp
      cooking_station.webp
```

### Terrain images

Each terrain folder contains up to four images, one per rest phase:

| File | Where it appears |
|------|--------------------|
| `banner.png` | Terrain selection card and header during Activities |
| `setup.png` | Header banner during Setup configuration |
| `events.png` | Header banner during the Events phase |
| `resolve.png` | Header banner during Resolution |

### Station token images

Station images in the `stations/` folder replace the default Foundry icons used when deploying camp tokens onto the scene.

## Supported terrains

Use these folder names. They must match exactly (lowercase):

`forest` `desert` `swamp` `urban` `dungeon` `tavern` `arctic` `mountain`

You do not need to include every terrain. The module falls back to the default placeholder for any terrain not covered by your pack.

## Image specs

| Property | Recommendation |
|----------|---------------|
| Format | `.png`, `.webp`, or `.jpg` |
| Width | 800px minimum. Wider images get cropped to fit. |
| Aspect ratio | Banner layout is about 3:1. |
| File size | Keep individual files under 500KB for fast loading. |
| Station tokens | Square, 200×200px minimum. `.webp` works well. |

## Installing an art pack

1. Give the pack its own folder under the Respite overlay folder, for example:

```text
ionrift-data/overlays/ionrift-respite/my-art/
```

2. Unzip or copy the pack into that folder.
3. Reload the world.

General folder rules for all packs: [Content Packs](Content-Packs).

## Replacing an existing pack

Replace the files in the same overlay folder, then reload.

## Uninstalling

Delete that overlay folder under `ionrift-data/overlays/`, then reload. Art reverts to placeholder banners and default station icons.

## The Forge

Place the same `ionrift-data/overlays/...` tree through The Forge file browser / Assets Library, then reload or restart. Details: [Installing on The Forge](Installing-on-The-Forge).

Feel free to share art packs in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

Questions: [Discord](https://discord.gg/vFGXf7Fncj).
