# Installing Ionrift Modules on The Forge

On The Forge, modules and content packs take different routes. Modules install through Foundry with a manifest link. Content packs are folders you place in the Data tree (`ionrift-data/overlays/...`); they are not installed as modules.

---

## Free modules

Install free Ionrift modules from the Forge Bazaar, or with the manifest URL from the module's setup page, the same as any other Foundry module.

---

## Premium and Early Access modules

Premium and Early Access modules (Cursewright, Voice) install with a personal link from the [Module Shelf](https://ionrift.cloud/module-shelf/), for Patreon members at Acolyte tier and above.

1. Go to the [Module Shelf](https://ionrift.cloud/module-shelf/) and click **Connect Patreon**.
2. Next to the module you want, click **Copy Foundry install link**.
3. On The Forge, open the **Bazaar** and click **Install From Manifest** in the Toolbox on the left.
4. Paste the link into **Enter the Manifest URL of the package to install**, turn off **Install from the Bazaar if the package is found**, then click **Install Module**.
<!-- VERIFY: turning the Bazaar toggle off is a precaution so The Forge uses the personal link rather than any public Bazaar copy; not tested either way. -->
5. Enable the module and **Ionrift Library** in your world under **Game Settings > Manage Modules**.

Updates need an active membership.
<!-- VERIFY: lapse behaviour of the personal manifest (cleanup-checklist F1) is not tested yet. -->

Module zips from Patreon posts and the Forge Import Wizard are no longer the install route for Ionrift modules.

---

## Installing content packs

Content packs are not Foundry modules. They are folders you place under Data:

```text
ionrift-data/overlays/{moduleId}/{sublayer}/
```

On The Forge:

1. Extract the pack on your computer so you can see `overlay-manifest.json` at the pack root.
2. Upload that folder tree into your Forge **Assets Library** under `ionrift-data/overlays/...`.
3. Reload the world (restart the server if the files do not appear yet).

<!-- VERIFY: whether the Forge Assets Library can take a whole folder tree in one upload, or folders have to be created by hand first. -->

Folder names and general pack rules: [Content Packs](Content-Packs).

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Module not appearing after install | **Restart your Forge server.** Foundry only discovers new modules on startup |
| Overlay pack not loading | Confirm `overlay-manifest.json` is directly inside the sublayer folder, then reload |
| Sound pack shows 0 bindings | Update Resonance, then re-apply the Ionrift SFX preset in Audio Mode |

---

Questions: [Discord](https://discord.gg/vFGXf7Fncj).
