# Art Packs

Replace Respite's placeholder terrain banners and station tokens with custom artwork. This page covers the ZIP structure, supported formats, and how to install or create your own art pack.

## Overview

Art packs are ZIP files containing terrain images and station token art organized by environment. When imported, these images replace the default placeholder banners shown during each phase of the rest flow and the default station tokens deployed during camp setup.

A free **Core Art Pack** is available from the [Ionrift Patreon](https://patreon.com/ionrift) (public post, no subscription required). The module will nudge you to install it during camp setup if placeholder art is detected.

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

1. Visit the [Ionrift Patreon](https://patreon.com/ionrift) and find the public "Respite Terrain Art Pack" post.
2. Download the ZIP file.
3. In Foundry, open **Game Settings > Module Settings > Ionrift Respite**.
4. Click **Content Packs**.
5. Switch to the **Art Packs** tab.
6. Click **Import Art Pack** and select the downloaded ZIP.
7. The Content Packs panel shows which terrains are covered and the total file count.

### In-app nudge

If no art pack is installed, the module shows a subtle nudge banner during camp setup pointing to the free download. The nudge can be snoozed (7 days) or permanently dismissed. It reappears if you uninstall the art pack.

## Replacing an existing pack

Click **Re-import Art Pack** to overwrite the current art. Only one art pack can be active at a time. The previous pack's files are replaced.

## Uninstalling

Click the trash icon next to the installed pack to remove all art files and revert to placeholder banners and default station icons. A confirmation dialog prevents accidental removal.

## Pack update notifications

The Content Packs screen shows when a newer version of an installed pack is available. If you downloaded via Patreon, a link to the updated download is shown.

## The Forge

Art packs work on [The Forge](https://forge-vtt.com) hosting platform. The module uses the correct file source for Forge instances. If you encounter issues on Foundry v13, ensure both Respite and Library are updated to the latest version.

## Questions?

Drop by the [Ionrift Discord](https://discord.gg/vFGXf7Fncj) if you get stuck.
