# Installing Ionrift Modules on The Forge

On The Forge, modules and content packs take different routes. Modules install through Foundry with a manifest link. Content packs are folders you place in the Data tree (`ionrift-data/overlays/...`); they are not installed as modules.

---

## Free modules

Install free Ionrift modules from the Forge Bazaar, or with the manifest URL from the module's setup page, the same as any other Foundry module.

---

## Premium and Early Access modules

Premium and Early Access modules (Cursewright, Voice) install with a personal link from the [Module Shelf](https://ionrift.cloud/module-shelf/), for Patreon members at Acolyte tier and above.

1. Install **Ionrift Library** from the Forge **Bazaar** if you do not have it yet.
2. Go to the [Module Shelf](https://ionrift.cloud/module-shelf/) and click **Connect Patreon**.
3. Next to the module you want, click **Copy Foundry install link**.
4. On The Forge, open the **Bazaar** and click **Install From Manifest** in the Toolbox on the left.
5. Paste the link into **Enter the Manifest URL of the package to install**, turn off **Install from the Bazaar if the package is found**, then click **Install Module**.
6. Launch your world on The Forge and enable the module and **Ionrift Library** under **Game Settings > Manage Modules**.

Updates need an active membership.

---

## Installing content packs

Content packs are not Foundry modules. They are folders you place under Data:

```text
ionrift-data/overlays/{moduleId}/{pack-folder}/
```

On The Forge:

1. Extract the pack on your computer so you can see `overlay-manifest.json` at the pack root.
2. In **My Foundry > Assets Library**, create `ionrift-data/overlays/{moduleId}/` (if it does not exist yet) and upload the extracted `{pack-folder}` subfolder into it.
3. Reload the world (restart the server if the files do not appear yet).

Folder names and general pack rules: [Content Packs](Content-Packs).

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Module not appearing after install | **Restart your Forge server.** Foundry only discovers new modules on startup |
| Overlay pack not loading | Confirm `overlay-manifest.json` is directly inside the pack subfolder, then reload |
| Sound pack shows 0 bindings | Update Resonance, then re-apply your Resonance sound preset in Audio Mode |

---

Questions: [Discord](https://discord.gg/vFGXf7Fncj).
