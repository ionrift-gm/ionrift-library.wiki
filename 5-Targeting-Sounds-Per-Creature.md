# Targeting Sounds Per Creature

Resonance works through a resolution chain when a creature attacks. If nothing specific is configured for a creature or its weapon, it falls back to a generic swing sound (`CORE_WHOOSH`). That's expected behaviour - a bone devil's Tail attack plays a sword swing because no Tail-specific mapping exists yet. This page shows how to scope sounds to a specific creature or attack.

There are two approaches. The targeted way is almost always better.

---

## Option 1: Item override (targeted)

This scopes the binding to a single attack on a single creature. Nothing else changes.

1. Open the bone devil's (or any creature's) actor sheet
2. Find the attack item in the inventory (e.g. "Tail", "Sting", "Claws")
3. Click the **three-dot overflow menu** on the item row

![Actor sheet with item overflow menu open](https://raw.githubusercontent.com/ionrift-gm/ionrift-resonance/main/docs/img/item-overflow-menu.png)

4. Select **Configure Sounds**

![Configure Sounds option highlighted in the item header menu](https://raw.githubusercontent.com/ionrift-gm/ionrift-resonance/main/docs/img/item-configure-sounds-menu.png)

5. In the **Attack / Cast** slot, click the edit icon to open the Sound Picker

![Item Sound Configuration window - all slots empty](https://raw.githubusercontent.com/ionrift-gm/ionrift-resonance/main/docs/img/item-sound-config-empty.png)

From here you have two options:

- **Assign a specific sound** - search the Pack or Syrinscape tabs and select something that fits the creature. Click the + to add it to the slot.
- **Mute this slot** - close the picker without selecting, then click the mute icon on the slot row. This silences the initial swing sound for this attack only.

Click **Save**. The change applies only to that item on that actor.

### When to use this

Use item overrides when:
- A specific creature is playing the wrong sound and you want to fix it without touching anything else
- You want to assign a unique sound to one creature's attack
- You want to silence the initial swing for one creature while keeping the generic swing for everything else

---

## Option 2: Mute the fallback in Calibration (global)

Open **Resonance Calibration** from Module Settings. Find `CORE_WHOOSH` in the Core Events tier. Click the speaker icon to mute it.

This silences the generic swing for every creature and attack that falls through to the fallback - not just the bone devil. If most of your creatures have no specific mapping, this will silence a lot of initial sounds at once.

Use this if you want no initial swing sounds at all and plan to assign specific sounds per-creature, or if you prefer the two-beat sequence to start with the hit/miss sound rather than a swing.

**Note**: Muting the fallback does not affect attacks that have a specific sound already mapped (via item override or creature classification). Those will continue to play their assigned sounds.

---

## Understanding the two-beat sequence

By default Resonance plays two sounds per attack:

1. **Phase 1** (the attack moment) - swing, cast, or throw sound
2. **Phase 2** (the result) - hit, miss, or spell impact - plus pain/death vocals if damage lands

Phase 1 is the initial sound - the swing or cast at the moment of the attack action. It is deliberate - the swing fires at the attack moment, the impact fires when the roll resolves. Two separate beats rather than one. The timing between Phase 1 and Phase 2 is controlled by the **Vocal Delay (after impact)** offset in the Orchestration tab.

If you prefer to skip Phase 1 entirely for a creature, use the item override approach above and mute the Attack / Cast slot on each of its attack items.