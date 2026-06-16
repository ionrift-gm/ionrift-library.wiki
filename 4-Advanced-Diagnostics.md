# Advanced Diagnostics

The Ionrift Library includes built-in tools for Game Masters to inspect the health of their modules and verify how the Creature Indexer is classifying their actors.

## Opening the Tools
1. Navigate to **Game Settings** > **Module Settings**.
2. Locate the **Ionrift Library** section. 

Here you will find two advanced options: **Run System Diagnostics** and **Inspect Logic**.

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-settings-advanced.png" alt="Advanced Settings" width="700" />

---

### System Diagnostics

Clicking **Run System Diagnostics** executes a suite of integration checks across all installed Ionrift modules.

This is highly useful for troubleshooting. It verifies:
- If modules can successfully write to the console.
- If dependencies are communicating with each other.
- If database entities (like roll tables or journal entries) can be read.

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-system-diagnostics.png" alt="System Diagnostics" width="700" />

If you are experiencing unexpected behavior, running this diagnostic is the first step. If any tests show up as **Failed (Red)**, taking a screenshot of this window and posting it in the [Ionrift Discord](https://discord.gg/vFGXf7Fncj) will rapidly accelerate support.

---

### Logic Inspector (Entity Manifest)

Clicking **Inspect Logic** opens the **Entity Manifest**. 

This powerful tool shows you exactly how the Library's AI has classified every creature in your world. It is the best way to verify why a specific sound is (or isn't) playing for a monster.

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/library-manifest-inspector.png" alt="Manifest Inspector" width="700" />

#### Using the Inspector
- **Search**: Quickly find a specific actor by name to see its classification.
- **Confidence Rating**: The percentage on the right shows how confident the Library is in its classification.
- **Tags**: Shows the underlying tags assigned to the creature (e.g., `DRAGON`, `MONSTER DRAGON`).

If a creature is marked as `UNKNOWN`, it means the Library couldn't determine what it is based on its name and traits. You can manually assign the sound mapping for such units in the [Resonance Calibration UI](3-Resonance-Calibration).
