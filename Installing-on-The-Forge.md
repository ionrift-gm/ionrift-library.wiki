# Installing Ionrift Modules on The Forge

The Forge doesn't allow modules to self-install from within a running world. Everything goes through The Forge's **Import Wizard** instead. This applies to Early Access modules and manually distributed content packs alike.

---

## Installing Early Access Modules

Follow the step-by-step guide: [Early Access on The Forge](Early-Access-on-The-Forge)

The short version:
1. Open **Ionrift Library → Patreon Connection** in your world
2. Click **Install Now** next to the module — a download dialog appears
3. Download the ZIP to your computer
4. On [forge-vtt.com](https://forge-vtt.com), open **My Foundry → Summon Import Wizard**
5. Select the **ZIP File** tab, browse to your download, click **Analyze**
6. Restart your Forge server, then enable the module in **Manage Modules**

> **Note:** Download links expire in 60 minutes. If yours has expired, click Install Now again for a fresh one.

---

## Installing Sound and Art Packs

Core SFX, Core Art, and other media packs are ZIP files. On The Forge:

1. Download the zip from the Patreon pack post (or the public download link on that post).
2. From inside your world, open **Game Settings → Ionrift Library → Patreon Library**.
3. Click **Import zip** and select the downloaded file.
4. The pack appears under the matching module once import finishes.

If Forge file pickers only see the Assets Library, upload the zip there first, then choose it from Import zip.

Art pack details: [Art Packs](Art-Packs). Resonance SFX steps: [Setup: Resonance](2-Setup-Resonance).

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Module not appearing after import | **Restart your Forge server.** Foundry only discovers new modules on startup |
| Download link expired | Click **Install Now** again for a fresh 60-minute link |
| Import Wizard shows errors | Ensure the ZIP hasn't been renamed or modified after download |
| Sound pack shows 0 bindings | Make sure you are running **Ionrift Resonance v2.5.0 or later** |

---

Need more help? Join our [Discord](https://discord.gg/vFGXf7Fncj).
