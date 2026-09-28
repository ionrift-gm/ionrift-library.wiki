# Setup: Core Library

Installation, module settings, creature indexing, and party configuration for Ionrift Library.

---

## Installation

Install **Ionrift Library** from the Foundry VTT package manager. Library is the foundational kernel for the Ionrift module suite. It must be enabled for dependent modules (Resonance, Respite, Quartermaster, Monstrous Feast, Waterline) to operate.

---

## Module Settings

Open **Game Settings > Module Settings** and scroll to **Ionrift Library**.

<img src="images/library/library-settings-v2.png" alt="Ionrift Library module settings" width="700" />

| Control | Type | Purpose |
|---|---|---|
| **Party Roster** | Menu Button | Designate active player characters for resting, inventory checks, and camping. |
| **Token Manifest** | Menu Button | Inspect token art coverage, curate population assets, and configure watch folders. |
| **Entity Manifest** | Menu Button | Inspect creature classifications, taxonomy confidence ratings, and monster tags. |
| **Custom Terrains** | Menu Button | Import, edit, or remove custom terrain biomes for loot generation and resting. |
| **Token Art Directory** | Text Field | Set root folder path for Ionrift-managed resident and actor token art (default: `tokens/ionrift`). |
| **Bug Report** | Footer Button | Capture console logs, active versions, and module state into a support ticket. |

---

## Party Roster Setup

The Party Roster synchronizes the active party across all installed Ionrift modules.

1. Click **Party Roster** in Library module settings.
2. Select the actors currently traveling together in the party.
3. Save changes.

Respite uses this roster to assign watch vigils, rations, and camp bedding. Monstrous Feast uses it to track feast portions and party hunger.

---

## Creature Index & Taxonomy

The Library automatically indexes actors in your world into standardized taxonomy categories (`undead`, `construct`, `beast`, `dragon`, `humanoid`).

1. Open **Entity Manifest** from Library module settings.
2. Review the classification table:
   - **Entity Name:** Actor name as imported from the compendium or created in world.
   - **Concept Identifier:** Standardized category used for sound triggers and mechanics.
   - **Confidence Rating:** Classification certainty percentage.
   - **Taxonomy Tags:** Specific traits (`skeleton`, `bone`, `undead`).
3. Search and filter to verify any specific creature. Manual overrides can be configured directly in Resonance Calibration or per-actor flags.

<img src="images/library/library-manifest-inspector.png" alt="Entity Manifest Inspector showing creature classification and taxonomy confidence" width="700" />

---

## In-Game Bug Reporter

When reporting an issue, use the integrated Bug Reporter to capture clean diagnostics:

1. Click **Bug Report** in the Library settings footer or call `game.ionrift.library.openBugReport()`.
2. The tool captures:
   - Active Foundry build and core version.
   - Active game system identifier and version.
   - Active Ionrift module versions.
   - Recent browser console warning and error lines.
3. Copy the reference string (e.g. `IR-A1B2C3D4`) and paste it in the **#bugs** channel on Discord.

---

## Related

- [Setup: Resonance](2-Setup-Resonance): Sound configuration and Audio Mode.
- [Advanced Diagnostics](4-Advanced-Diagnostics): System Diagnostics suite and logic inspection.
- [Setup: Respite](6-Setup-Respite): Long rests, 7-day downtime, and campfire placement.
- [Custom Terrains](18-Custom-Terrains): Importing custom terrain biomes.
