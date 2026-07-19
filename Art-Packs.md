# Art Packs

Replace Respite's placeholder terrain banners and station tokens with custom artwork. This page covers the ZIP structure, supported formats, and how to install or create your own art pack.

## Overview

Art packs are ZIP files containing terrain images and station token art organized by environment. When unzipped into the Respite overlay folder, these images replace the default placeholder banners shown during each phase of the rest flow and the default station tokens deployed during camp setup.

A free **Core Art Pack** is available from the [Ionrift Patreon](https://patreon.com/ionrift) (public post, no subscription required) and from the public download URL below. Download the zip, unzip it into the Respite overlay folder, then reload the world.

## File structure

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
| Aspect ratio | Roughly 3:1 works best for the banner layout. |
| File size | Keep individual files under 500KB for fast loading. |
| Station tokens | Square, 200×200px minimum. `.webp` preferred. |

## Installing the free Core Art Pack

1. Download the zip from the [Ionrift Patreon](https://patreon.com/ionrift) Core Art post, or use the public URL below.
2. Unzip it so `overlay-manifest.json` sits in:

```text
ionrift-data/overlays/ionrift-respite/core/
```

3. Reload the world.

Public download:  
`https://api.ionrift.cloud/packs/public/respite-core-overlay/latest`

Pinned:  
`https://api.ionrift.cloud/packs/public/respite-core-overlay/0.2.3`

Themed art packs (Frost & Stone, Dust & Bone, Cooking Art) use the same steps with their own folder and URL. Full list: [Content & Sound Packs](Content-Packs).

## Replacing an existing pack

Download the newer zip, replace the files in the same overlay folder, then reload. Only one Core art overlay belongs in the `core/` slot.

## Uninstalling

Delete that overlay folder under `ionrift-data/overlays/`, then reload. Art reverts to placeholder banners and default station icons.

## The Forge

Place the same `ionrift-data/overlays/...` tree through The Forge file browser / Assets Library, then reload or restart. Details: [Installing on The Forge](Installing-on-The-Forge).

## Questions?

Drop by the [Ionrift Discord](https://discord.gg/vFGXf7Fncj) if you get stuck.
