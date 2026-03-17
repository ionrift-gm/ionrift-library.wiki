# Resonance Calibration UI

Once you've completed the initial [Attunement Protocol](Setup:-Resonance), you can dive into the **Resonance Calibration** tool to fine-tune exactly what sounds play and when. 

## Opening Calibration
1. Navigate to **Game Settings** > **Module Settings** 
2. Scroll to the **Ionrift Resonance** section.
3. Click the **Open Calibration** button.

The Resonance Calibration interface is divided into functional Tiers on the left-hand side.

---

### Tier 1: Essentials
This tier handles the core sounds of your game, including generic misses (when an attack fails to hit AC) and vocals (pain and death sounds for your Player Characters).

![Calibration Essentials](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-calibration-essentials.png)

#### Managing Strike Misses
You can expand the **Strike Missed** categories to define default whooshes for melee, arrow whizzes for ranged attacks, and fizzles for magic. 

![Calibration Misses](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-calibration-misses.png)

To change a sound:
1. Click the Pencil icon next to a category (e.g., "Strike Missed (Ranged)").
2. Search the Ionrift SFX library or Syrinscape for your desired sound. 
3. Select it to bind it. You can bind multiple sounds to a single event, and Resonance will play one at random!

---

### Tier 3: Monsters
This tier allows you to quickly assign pain and attack sounds to entire families of creatures at once, utilizing the [Ionrift Library's Creature Indexing](Setup:-Core-Library). 

![Calibration Monsters](https://raw.githubusercontent.com/ionrift-gm/ionrift-library/main/wiki-images/resonance-calibration-monsters.png)

If your players are exploring a dungeon full of Undead, you can expand the **Undead** category and define:
- **Vocal / Pain Sound**: The default sound played when any Undead takes damage.
- **Default Attack**: A default attack sound (like a generic bite or claw) that plays if the specific weapon or attack they use doesn't have a sound mapped in Tier 2.

### Local vs Syrinscape Sounds
When selecting sounds, the UI will clearly differentiate between `Local Audio` paths included in the SFX Pack and `Syrinscape` cloud elements. If you selected the *Ionrift SFX Pack* during Attunement, you'll see green Local Audio pills populating these menus.
