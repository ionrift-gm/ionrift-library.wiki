# Installing Early Access Modules on The Forge

This guide walks through installing Ionrift premium / early-access **modules** on **The Forge**.

Content packs (art, SFX, cooking overlays) are different: unzip them into `ionrift-data/overlays/...`. See [Installing on The Forge](Installing-on-The-Forge) and [Content & Sound Packs](Content-Packs).

> The Forge does not allow modules to install themselves from inside a running game world. Download the module ZIP from Patreon, then import it through The Forge **Import Wizard**.

---

## Prerequisites

- Access to the module's Patreon post or collection
- **Ionrift Library** installed and up to date
- A Forge account with a Foundry instance

---

## Step 1 - Download the module zip from Patreon

Open the module's Patreon post (for example Cursewright or Monstrous Feast) and download the release zip to your computer.

---

## Step 2 - Open The Forge Dashboard

Navigate to [The Forge](https://forge-vtt.com) and sign in. Go to **My Foundry**.

In **Table Tools**, click **Summon Import Wizard**.

![Step 3 - Forge dashboard](images/forge-ea-03-forge-dashboard.png)

---

## Step 3 - Import the ZIP

1. Open the **ZIP File** tab.
2. Browse to the downloaded module zip.
3. Click **Analyze**, review the detected package, and confirm the import.
4. Leave **"Install found packages from the Bazaar"** enabled if The Forge offers it for dependencies you already use from the Bazaar.

---

## Step 4 - Restart and enable

1. Restart your Forge server so Foundry discovers the new module folder.
2. Open the world → **Game Settings → Manage Modules**.
3. Enable the new module and **Ionrift Library**.
4. Save and reload.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Module not listed after import | Restart the Forge server, then check Manage Modules again |
| Import Wizard errors | Re-download the zip; do not rename or edit it before import |
| Missing Library | Install **Ionrift Library** from the Foundry package listing / Bazaar first |

---

Need more help? Join our [Discord](https://discord.gg/vFGXf7Fncj).
