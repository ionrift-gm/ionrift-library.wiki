# Targeting Sounds Per Creature

Scoping custom sound bindings to specific weapons, unique attacks, or individual actors in Ionrift Resonance.

---

## The Sound Resolution Chain

Resonance resolves audio triggers through a hierarchical priority chain:

1. **Per-Item Override:** Binding on the specific weapon or feature (highest priority).
2. **Per-Actor Preset:** Custom sound profile defined on the character sheet.
3. **Creature Taxonomy Family (Tier 3):** Default monster family sounds (e.g. `Undead`, `Dragon`).
4. **Combat Action Category (Tier 2):** Weapon damage types (Slashing, Piercing) or Spell schools.
5. **Core Fallback (Tier 1):** Generic swing (`CORE_WHOOSH`) or spell cue.

When an attack or creature has no bespoke assignment, it falls through to the next level in the chain.

---

## Option 1: Item Overrides (Targeted)

Item overrides scope a sound binding to a single attack on a single actor sheet:

1. Open the actor sheet for the character or creature.
2. Locate the attack item in inventory (e.g. "Tail", "Bite", "Sunblade").
3. Click the item's three-dot overflow menu or the Sounds header icon:

<img src="images/resonance/item-overflow-menu.png" alt="Actor sheet with item overflow menu open" width="500" />

4. Select **Configure Sounds**:

<img src="images/resonance/item-configure-sounds-menu.png" alt="Configure Sounds option in item menu" width="500" />

5. In the **Attack / Cast** slot, click the edit icon to open the Sound Picker:

<img src="images/resonance/item-sound-config-empty.png" alt="Item Sound Configuration window" width="550" />

6. Search and select a sound from your installed sound pack or Syrinscape elements.
7. Click **Save**.

Leaving a slot on `NO BINDING` preserves the normal fallback chain.

### Muting an Item Slot
To silence an attack completely, click the speaker icon on its row in the item sound configuration dialog. The icon switches to a crossed-out red speaker and displays "MUTED":

<img src="images/resonance/item-sound-config-muted.png" alt="Item Sound Configuration with Attack slot muted" width="550" />

---

## Option 2: Fallback Mutes in Calibration (Global)

To silence generic swing whooshes globally without affecting specific weapon bindings:

1. Open **Resonance Calibration** from Module Settings.
2. Locate `CORE_WHOOSH` under **Tier 1: Essentials > Strike Misses**.
3. Click the speaker icon to mute the key.

This silences generic whooshes across all unassigned attacks while allowing items with specific bindings to continue playing normally.

---

## The Two-Beat Sequence

Resonance structures combat audio into two distinct beats:

1. **Beat 1 (Attack Action):** Weapon swing, bow draw, or spell casting vocalization.
2. **Beat 2 (Resolution):** Impact, projectile strike, spell burst, and pain or death vocals upon damage.

The interval between these beats is controlled by the **Vocal Delay** slider in the Orchestration tab of Resonance Calibration.

---

## Related

- [Resonance Calibration](3-Resonance-Calibration): Fine-tuning tiers, Sound Auditor, and volume sliders.
- [Setup: Resonance](2-Setup-Resonance): Audio mode configuration and sound packs.
- [Advanced Diagnostics](4-Advanced-Diagnostics): Creature taxonomy and manifest inspection.
- [Setup: Core Library](1-Setup-Core-Library): Core library configuration.