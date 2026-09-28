# Advanced Diagnostics

System diagnostics, dependency health checks, and creature taxonomy inspection for Ionrift Library.

---

## Overview

The Library includes automated self-checks and inspectable entity manifests to troubleshoot module interoperability and taxonomy matching.

Access these tools under **Game Settings > Module Settings > Ionrift Library**.

<img src="images/library/library-settings-v2.png" alt="Library Settings Panel" width="700" />

---

## System Diagnostics

The Library runs runtime validation across installed Ionrift modules. It verifies:
- Cross-module socket communication (`ModuleSocket`).
- Compendium entity health and migration states.
- System adapter bindings for the active game system (DnD 5e, PF2e, Daggerheart, Starfinder 2e).
- Shared database entities (roll tables, journal entries, active effects).

Run diagnostics whenever a dependent module fails to initialize or expected buttons are missing from character sheets. If critical errors appear in red in the console, copy the report reference via the in-game Bug Reporter.

---

## Entity Manifest (Logic Inspector)

The **Entity Manifest** displays real-time classification data for all creatures in your world and active compendiums.

<img src="images/library/library-manifest-inspector.png" alt="Entity Manifest Inspector showing creature classification and taxonomy confidence" width="700" />

### Using the Manifest
- **Search & Filter:** Locate actors by name to view resolved classification IDs (`undead`, `construct`, `beast`, `dragon`).
- **Confidence Rating:** Displays certainty score. Scores above 80% indicate exact keyword and trait matches.
- **Taxonomy Tags:** Inspect the assigned trait tags (e.g. `DRAGON`, `MONSTER_DRAGON`, `BREATH_FIRE`).
- **Packs Drawer:** Toggle compendium packs to scan or isolate world-only actors.

If an actor resolves to `UNKNOWN`, you can configure specific sound mappings or custom traits in the [Resonance Calibration UI](3-Resonance-Calibration) or through item overrides.

---

## Related

- [Setup: Core Library](1-Setup-Core-Library): Installation and settings table.
- [Setup: Resonance](2-Setup-Resonance): Audio mode configuration and sound packs.
- [Resonance Calibration](3-Resonance-Calibration): Fine-tuning sound bindings and event tiers.
- [Targeting Sounds Per Creature](5-Targeting-Sounds-Per-Creature): Scoping sounds to specific attacks.
