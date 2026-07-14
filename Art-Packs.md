# Art Packs

Replace Respite's placeholder terrain banners and station tokens with custom artwork. This page covers the ZIP structure, supported formats, and how to install or create your own art pack.

## Overview

Art packs are ZIP files containing terrain images and station token art organized by environment. When imported, these images replace the default placeholder banners shown during each phase of the rest flow and the default station tokens deployed during camp setup.

A free **Core Art Pack** is available from the [Ionrift Patreon](https://patreon.com/ionrift) (public post, no subscription required). Download the zip, then import it in Foundry. The module will nudge you during camp setup if placeholder art is detected.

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

Art packs with terrain and station art install from a downloaded zip. They do not use one-click cloud Install.

1. Visit the [Ionrift Patreon](https://patreon.com/ionrift) and open the public Core Art / Respite terrain art post.
2. Download the ZIP (or use the public download link on that post).
3. In Foundry, open **Game Settings > Module Settings > Ionrift Library**.
4. Open **Patreon Library**.
5. Click **Import zip** and select the downloaded file.
6. The pack shows under Respite once imported. Packs already on disk keep working.

Direct public download (same zip the Patreon post links):  
`https://api.ionrift.cloud/packs/public/respite-core-overlay/latest`

Paid or themed art packs (Frost & Stone, Dust & Bone, and similar) use the same Import zip path. Use **Get from Patreon** on the pack row when a post link is available, then Import zip.

### In-app nudge

If no art pack is installed, the module shows a subtle nudge during camp setup pointing to the free download. The nudge can be snoozed (7 days) or permanently dismissed. It reappears if you remove the art pack.

## Replacing an existing pack

Import a newer zip via **Patreon Library → Import zip**. The new overlay replaces the previous files for that pack. Only one Core art overlay is active at a time for the core slot.

## Uninstalling

Use the remove control on the pack row in Patreon Library (or Content Packs where still shown). Confirm when prompted. Art reverts to placeholder banners and default station icons.

## Pack update notifications

Patreon Library shows when a newer version is available. For art packs, use **Get update zip** (or the Patreon post), download, then **Import zip** again.

## The Forge

Art packs work on [The Forge](https://forge-vtt.com) hosting platform. The module uses the correct file source for Forge instances. If you encounter issues on Foundry v13, ensure both Respite and Library are updated to the latest version.

## Questions?

Drop by the [Ionrift Discord](https://discord.gg/vFGXf7Fncj) if you get stuck.
