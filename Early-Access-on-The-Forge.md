# Installing Early Access Modules on The Forge

This guide walks you through installing Ionrift Early Access modules when using **The Forge** as your Foundry VTT hosting platform.

> **Note:** The Forge doesn't allow modules to install themselves from within a running game world. Instead, you'll download the module ZIP and import it through The Forge's **Import Wizard**. The whole process takes about two minutes.

---

## Prerequisites

- An active **Patreon** subscription at the **Acolyte** tier or higher
- **Ionrift Library** installed and up to date (v1.7.5+)
- Your Patreon account connected via the Ionrift Library settings

---

## Step 1 — Open the Patreon Connection Panel

From inside your game world, open **Game Settings** → find **Ionrift Library** → click **Patreon Connection**.

You'll see your connection status and any available Early Access modules listed under the **⚡ EARLY ACCESS** section.

![Step 1 — Patreon Connection panel](images/forge-ea-01-patreon-panel.png)

---

## Step 2 — Click "Install Now"

Click the **Install Now** button next to the module you want. On The Forge, a **Manual Install Required** dialog will appear with a download link.

Click **Download ZIP** to save the module to your computer.

![Step 2 — Download dialog](images/forge-ea-02-download-dialog.png)

> **Important:** The download link expires in **60 minutes**. If it expires before you finish, just click Install Now again to get a fresh link.

---

## Step 3 — Open The Forge Dashboard

Navigate to [The Forge](https://forge-vtt.com) and sign in. Go to **My Foundry** to reach your dashboard.

In the **Table Tools** section, click **Summon Import Wizard**.

![Step 3 — Forge dashboard](images/forge-ea-03-forge-dashboard.png)

---

## Step 4 — Import the ZIP

In the Import Wizard:

1. Select the **ZIP File** tab
2. Click **Browse** and select the ZIP you downloaded
3. Leave **"Install found packages from the Bazaar"** enabled
4. Click **Analyze**

![Step 4 — Import Wizard](images/forge-ea-04-import-wizard.png)

The wizard will process the module. You'll see a progress bar as it uploads:

![Importing in progress](images/forge-ea-05-importing.png)

Once complete, you'll see a success confirmation. Click **Done**.

![Import complete](images/forge-ea-06-import-complete.png)

---

## Step 5 — Restart and Enable

Return to your Foundry server and **restart it** (stop and start from The Forge dashboard). This ensures the new module is discovered.

You can verify the module appears on the **Setup** screen under **Add-on Modules**:

![Setup screen](images/forge-ea-07-setup-screen.png)

Launch your world, then go to **Game Settings** → **Manage Modules**. You should see the new module listed. Enable it and save:

![Module Management](images/forge-ea-08-module-management.png)

---

## Updating EA Modules

When a new Early Access version is released, repeat this process with the new ZIP. The Import Wizard will overwrite the previous version.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| "Install Now" button does nothing | Update **Ionrift Library** to v1.7.5+ from Foundry's Setup screen |
| Download link expired | Click **Install Now** again to generate a fresh 60-minute link |
| Module not appearing after import | **Restart your Forge server** — Foundry only discovers new modules on startup |
| Import Wizard shows errors | Ensure the ZIP hasn't been renamed or modified after download |

---

Need more help? Join our [Discord](https://discord.gg/vFGXf7Fncj).
