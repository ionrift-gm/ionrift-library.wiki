# Installing Ionrift Modules on The Forge

The Forge does not allow modules to self-install from inside a running world. Module zips go through The Forge **Import Wizard**. Content packs are unzipped into the Foundry Data tree (`ionrift-data/overlays/...`), not installed as modules.

---

## Installing premium / early-access modules

1. Download the module zip from its Patreon post.
2. On [forge-vtt.com](https://forge-vtt.com), open **My Foundry → Summon Import Wizard**.
3. Select the **ZIP File** tab, browse to the download, click **Analyze**.
4. Restart your Forge server, then enable the module in **Manage Modules**.

Step-by-step screenshots: [Early Access on The Forge](Early-Access-on-The-Forge).

---

## Installing content packs (art, SFX, cooking, loot overlays)

Content packs are not Foundry modules. Place them under Data:

```text
ionrift-data/overlays/{moduleId}/{sublayer}/
```

On The Forge:

1. Download the pack zip (public URL or Patreon attachment).
2. Extract it locally so you can see `overlay-manifest.json` at the pack root.
3. Upload that folder tree into your Forge Data / Assets path under `ionrift-data/overlays/...`.
4. Reload the world (restart the server if the files do not appear yet).

Public Free URLs and folder names: [Content & Sound Packs](Content-Packs). Art details: [Art Packs](Art-Packs). Resonance SFX: [Setup: Resonance](2-Setup-Resonance).

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Module not appearing after import | **Restart your Forge server.** Foundry only discovers new modules on startup |
| Overlay pack not loading | Confirm `overlay-manifest.json` is directly inside the sublayer folder, then reload |
| Sound pack shows 0 bindings | Update Resonance, then re-apply the Ionrift SFX preset in Audio Mode |

---

Need more help? Join our [Discord](https://discord.gg/vFGXf7Fncj).
