# Resonance Calibration UI

Once you've completed the initial Audio Mode setup (see [Setup: Resonance](2-Setup-Resonance)), you can dive into the **Resonance Calibration** tool to fine-tune exactly what sounds play and when. 

## Opening Calibration
1. Navigate to **Game Settings** > **Module Settings** 
2. Scroll to the **Ionrift Resonance** section.
3. Click the **Open Calibration** button.

The Resonance Calibration interface is divided into functional Tiers on the left-hand side.

---

### Tier 1: Essentials
This tier handles the core sounds of your game, including generic misses (when an attack fails to hit AC) and vocals (pain and death sounds for your Player Characters).

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-calibration-essentials.png" alt="Calibration Essentials" width="700" />

#### Managing Strike Misses
You can expand the **Strike Missed** categories to define default whooshes for melee, arrow whizzes for ranged attacks, and fizzles for magic. 

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-calibration-misses.png" alt="Calibration Misses" width="700" />

To change a sound:
1. Click the Pencil icon next to a category (e.g., "Strike Missed (Ranged)").
2. Search the Ionrift SFX library or Syrinscape for your desired sound. 
3. Select it to bind it. You can bind multiple sounds to a single event, and Resonance will play one at random!

---

### Tier 3: Monsters
This tier allows you to quickly assign pain and attack sounds to entire families of creatures at once, using the [Ionrift Library's Creature Indexing](1-Setup-Core-Library). 

<img src="https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-calibration-monsters.png" alt="Calibration Monsters" width="700" />

If your players are exploring a dungeon full of Undead, you can expand the **Undead** category and define:
- **Vocal / Pain Sound**: The default sound played when any Undead takes damage.
- **Default Attack**: A default attack sound (like a generic bite or claw) that plays if the specific weapon or attack they use doesn't have a sound mapped in Tier 2.

### Local vs Syrinscape Sounds
When selecting sounds, the UI will clearly differentiate between `Local Audio` paths included in the SFX Pack and `Syrinscape` cloud elements. If you selected the *Ionrift Local SFX* audio mode, you'll see green Local Audio pills populating these menus.

---

### Volume Sliders & Sound Tuning
Each category in the Calibration UI features a dedicated volume slider. You can lower the volume of all heavy armor hits while keeping spell sounds punchy, or reduce the UI notification volume without affecting combat elements.

<img src="images/resonance-calibration-volume.png" alt="Calibration Volume Sliders — per-category volume with Attacks (Melee), Attacks (Ranged), Magic (Spells), and Spell Schools" width="700" />

### Per-Item and Event Mutes
Sometimes a specific sound doesn't fit the moment. You can mute individual sounds or specific events (e.g., muting just the critical hit sound for a specific weapon) directly from the Calibration UI. Click the speaker icon next to any bound sound to toggle it off.

## System Compatibility
Resonance integrates deeply with Foundry's data structure, allowing it to support multiple game systems automatically. Currently supported systems include:
- D&D 5e (Full automation via Midi-QOL)
- Pathfinder 2e
- Starfinder RPG
- D&D 3.5e
- Old-School Essentials (OSE)
- Call of Cthulhu 7e
- Savage Worlds Adventure Edition (SWADE)
- Warhammer Fantasy Roleplay 4e
- Cyberpunk RED
- Blades in the Dark
- Daggerheart
