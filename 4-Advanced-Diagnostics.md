# Advanced Diagnostics

Built-in tools to check module status and how the Creature Indexer classifies actors.

## Opening the Tools
1. Navigate to **Game Settings** > **Module Settings**.
2. Locate the **Ionrift Library** section. 

Two options: **Run System Diagnostics** and **Inspect Logic**.

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-settings-advanced.png" alt="Advanced Settings" width="700" />

---

### System Diagnostics

**Run System Diagnostics** runs integration checks across installed Ionrift modules. It verifies:
- Modules can write to the console.
- Dependencies can talk to each other.
- Database entities (roll tables, journal entries) can be read.

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-system-diagnostics.png" alt="System Diagnostics" width="700" />

If something is acting up, run this first. **Failed (Red)** rows: screenshot the window and post it in the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

---

### Logic Inspector (Entity Manifest)

**Inspect Logic** opens the **Entity Manifest**.

Shows how the Library classified each creature in the world. Useful when a sound is wrong or missing.

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-manifest-inspector.png" alt="Manifest Inspector" width="700" />

#### Using the Inspector
- **Search**: Quickly find a specific actor by name to see its classification.
- **Confidence Rating**: The percentage on the right shows how confident the Library is in its classification.
- **Tags**: Shows the underlying tags assigned to the creature (e.g., `DRAGON`, `MONSTER DRAGON`).

If a creature is marked as `UNKNOWN`, it means the Library couldn't determine what it is based on its name and traits. You can manually assign the sound mapping for such units in the [Resonance Calibration UI](3-Resonance-Calibration).
