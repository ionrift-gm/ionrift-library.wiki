# Setup: Core Library

Installation and first-time indexing for Ionrift Library.

## Installation

Install **Ionrift Library** from the Foundry VTT package manager. Library must be installed and active before any other Ionrift module will work. If Library is missing or disabled, dependent modules will fail silently during startup.

## Module Settings

Open **Game Settings > Module Settings** and scroll to **Ionrift Library**.

![Library module settings](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-settings.png)

| Setting | Purpose |
|---------|---------|
| **Attunement Protocol** | First-time creature database setup |
| **System Diagnostics** | Health check across all Ionrift modules |
| **Logic Inspector** | Debug tool for creature classification |
| **Debug Mode** | Verbose console logging for troubleshooting |

## Creature Index Setup

The Library indexes all creatures in your world to support features like Adaptive Sounds. It scans your installed content to build a local classification map.

1. Click **Begin Attunement**
2. **Ingest Core Data**: Click "Ingest SRD" to import standard creature definitions
3. **Scan Expansion Modules**: Automatically detects installed compendiums with compatible entity definitions
4. **Integrity Verification (Spot Check)**: Verifies classifier logic and database integrity

![Library wizard - step 1](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-wizard-step1.png)

Once all three steps show "Done" and you see "System Operational", click **Finish Attunement**.

![Library wizard - complete](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-wizard-complete.png)

## Troubleshooting

### "I clicked Begin Attunement but I don't see the SFX Pack option"

That's expected. The Library wizard handles creature indexing only. Sound configuration is in the **Resonance** module under a separate settings section. See the [Resonance setup guide](Setup-Resonance).

### "Ingest SRD button does nothing"

Make sure you have the DnD5e SRD module (or your game system equivalent) installed and enabled. The ingest process reads from installed compendium packs.

### "Integrity Verification shows failures"

Run **System Diagnostics** from the Library settings panel. If specific creatures show classification mismatches, the classifier may need an update. Report the diagnostic output on [Discord](https://discord.gg/vFGXf7Fncj).

## Checking Versions

Open **Game Settings > Manage Modules**. Each module shows its version number. When reporting bugs, include:

- Foundry version and build number
- Game system and version (e.g. DnD5e 5.2.5)
- Ionrift Library version
