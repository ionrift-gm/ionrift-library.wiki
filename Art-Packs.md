# Art Packs

Replace Respite's placeholder terrain banners with custom artwork. This page covers the ZIP structure, supported formats, and how to create your own art pack.

## Overview

Art packs are ZIP files containing terrain images organized by environment. When imported, these images replace the default placeholder banners shown during each phase of the rest flow (Setup, Activities, Events, Resolution).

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
```

Each terrain folder contains up to four images, one per rest phase:

| File | Where it appears |
|------|-----------------|
| `banner.png` | Terrain selection card in the Setup phase |
| `setup.png` | Header banner during Setup configuration |
| `events.png` | Header banner during the Events phase |
| `resolve.png` | Header banner during Resolution |

## Supported terrains

Use these folder names. They must match exactly (lowercase):

`forest` `desert` `swamp` `urban` `dungeon` `tavern`

You do not need to include every terrain. The module falls back to the default placeholder for any terrain not covered by your pack.

## Image specs

| Property | Recommendation |
|----------|---------------|
| Format | `.png`, `.webp`, or `.jpg` |
| Width | 800px minimum. Wider images get cropped to fit. |
| Aspect ratio | Roughly 3:1 works best for the banner layout. |
| File size | Keep individual files under 500KB for fast loading. |

## Importing

1. Open the module settings panel.
2. Click **Content Packs** in the Respite section.
3. Switch to the **Art Packs** tab.
4. Click **Import Art Pack** and select your ZIP.
5. The Content Packs panel shows which terrains are covered and the total file count.

## Replacing an existing pack

Click **Re-import Art Pack** to overwrite the current art. Only one art pack can be active at a time. The previous pack's files are replaced.

## Uninstalling

Click the trash icon next to the installed pack to remove all art files and revert to placeholder banners.

## Creating art

A few practical notes:

- Fantasy landscape art works well. Aim for mood over detail since these are banner crops.
- Consistent color temperature across all four phases for a terrain looks more polished.
- The base module ships a core art pack covering all six terrains. Use it as a reference for dimensions and framing.

## Questions?

Drop by the [Ionrift Discord](https://discord.gg/ionrift) if you get stuck.
