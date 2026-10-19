# Setup: Quartermaster

Installation and first-run configuration for Ionrift Quartermaster: loot generation and distribution.

## Requirements

- Foundry VTT v12+
- DnD 5e system
- [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) v2.0.0+ (required)
- [Item Piles](https://foundryvtt.com/packages/item-piles) and its companion [Item Piles: D&D 5e](https://foundryvtt.com/packages/itempilesdnd5e) (recommended, enables drag-to-canvas loot containers. *Note: You must install the D&D 5e specific module, not just the base Item Piles module.*)

## Installation

### Public Release

1. In Foundry, go to **Add-on Modules > Install Module**.
2. Search for **Ionrift Quartermaster**, or paste the manifest URL:
   `https://github.com/ionrift-gm/ionrift-quartermaster/releases/latest/download/module.json`
3. Click **Install**. Enable the module in your world under **Game Settings > Manage Modules**.

### Early Access

Quartermaster is a free module, so most tables only need the public release above. Early Access builds of Ionrift modules, when there are any, install with a personal link from the [Module Shelf](https://ionrift.cloud/module-shelf/). On The Forge, see **[Installing on The Forge](Installing-on-The-Forge)**.
<!-- VERIFY: whether Quartermaster has any current Early Access build on the Module Shelf. The Shelf only lists Cursewright and Voice as premium today. If not, this section can go. -->

## Getting started

Two buttons appear at the top of the **Items** sidebar tab when Quartermaster is active:

![Items sidebar buttons - Loot Cache and Quartermaster buttons in the Items tab header](images/quartermaster/qm-item-tab-buttons.png)

- **Loot Cache** - Opens the Cache Generator.
- **Quartermaster** - Opens the Signature Ledger, a campaign-length item distribution planner.

### Generating your first cache

1. Click **Loot Cache** in the Items sidebar header.
2. Choose a **terrain** (forest, desert, dungeon, etc.) and a **party tier** (1–4).
3. Select an **owner profile** (bandits, merchant, dragon hoard, etc.) to set the contents mix.
4. Click **Generate**. The preview panel populates with items.

![Cache Generator - terrain, tier, and owner selection with a populated preview](images/quartermaster/qm-cache-generator.png)

5. Review the preview. You can **re-roll** individual slots, adjust quantities, or swap items before committing.

6. **Place on canvas**: If Item Piles is installed, drag the container card onto the scene. A loot token appears that players can interact with. The narrative hook text appears alongside the container.

![Placed loot pile - the container card and its canvas token with narrative text](images/quartermaster/qm-placed-pile.png)

### Masked items and identification

Some items in the cache are **masked**: they appear as mundane objects to players ("Unidentified Scroll", "Weapon") even though the GM can see their true identity. Compare the generator preview (left) with the placed pile contents (right):

![Generator preview vs placed pile - real names on the left, masked names on the right](images/quartermaster/qm-masked-vs-identified.png)



To reveal a masked item's true identity:
1. Open the item sheet (GM view).
2. Click the **identification wand** button (🪄) in the item header.
3. The item's real name, rarity, price, and properties are revealed to the player.

Players cannot identify items themselves. The wand button is silently blocked for non-GM users.

### Scrolls & Scroll Policy

Generated caches include tagged spell scrolls with:
- Spell name, level, and school
- Class eligibility hints
- Party awareness: scrolls the party already has access to are deprioritised

**Scroll Policy UI**: Set a bell-curve or weighted scroll-level distribution for the campaign tier (for example, heavy on 1st and 2nd level, rare 3rd).

### Cursed items

If the **Cursed Item Pool** is enabled in settings, some cache items are secretly cursed. Players see the same names, icons, and rarity badges as ordinary loot. The GM sees a subtle indicator.

For curse escalation, activation, and narration, install **[Ionrift Cursewright](11-Setup-Cursewright)**.

## Module settings

All settings are under **Game Settings > Module Settings > Ionrift Quartermaster**.

<img src="images/quartermaster/quartermaster-settings.png" alt="Quartermaster module settings" width="700" />

## Compendium Forge

The **Compendium Forge** compiles loot from selected SRD and custom compendiums into generation tables.

<img src="images/quartermaster/qm-compendium-forge.png" alt="Compendium Forge" width="700" />

### Loot Generation

| Setting | What it does | Default |
|---------|-------------|-------|
| Content Packs | Import and manage item packs, loot tables, and artwork | - |
| Loot Pool Sources | Which compendiums contribute items to the cache generator | SRD |
| Distribute Coinage | Converts cache gold into a randomised mix of cp, sp, ep, gp, and pp | On |
| Loot Abundance | Scales the value of generated caches. Below 1.0 for gritty, above 1.0 for high-fantasy | 1 |
| Magic Frequency | Likelihood of drawing magical items (Uncommon+) from caches | 1 |
| Obscure Consumables | Potions and oils get generic masked names until identified | On |
| Obscure Spell Scrolls | Scrolls appear as "Unidentified Scroll" until identified | On |
| Campaign Milestone Profile | Adjusts the Signature Ledger milestone grid to match your level range | Tier 2 |
| Scroll Jitter | How much scroll spell level can overshoot the tier cap on a lucky roll | 1 |
| Auto-Seed Drift | Controls where auto-seeded shelf items land on the milestone grid | 1 |

### Signature Ledger

The Signature Ledger is a campaign-length item distribution planner. Open it via the **Quartermaster** button in the Items sidebar.

![Signature Ledger - per-character milestone grid with item icons, power scores, and fairness tracking](images/quartermaster/qm-signature-ledger.png)

Use it to:
- Plan when each character receives their signature items
- Track party-wide item fairness across the campaign
- Monitor **Live Power Scores**: heuristic scores for relative power on each awarded item, so skew is easier to spot.
- Maintain a **Party Shelf**: holding area for items waiting to be awarded. Attunement bias and rarity spread on the shelf bias generated caches toward that mix.

### Cursed Pool

The **Cursed Pool** tab in the Quartermaster shows all cursed items available to the generator, organised by tier. You can also pin specific curses to milestone levels via the **Planned Curses** timeline.

![Cursed Pool - tiered pool items, planned curse timeline, and SRD cursed item loader](images/quartermaster/qm-cursed-pool.png)

The **Curse Tracker** button (top-right) opens the Cursewright Tracked Curses panel if Cursewright is installed.

## Dependencies

| Module | Required? | What it enables |
|--------|-----------|----------------|
| [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) v2.0.0+ | **Yes** | Core shared utilities |
| [Item Piles](https://foundryvtt.com/packages/item-piles) + [Item Piles: D&D 5e](https://foundryvtt.com/packages/itempilesdnd5e) | Recommended | Drag-to-canvas loot containers, player looting UI. *Requires the 5e companion module to function in D&D 5e.* |
| [Ionrift Cursewright](11-Setup-Cursewright) | Optional | Curse escalation, activation, narration |
| [Ionrift Resonance](https://github.com/ionrift-gm/ionrift-resonance) | Optional | Sound effects bound to item actions |

## Troubleshooting

### "I don't see the Loot Cache button"

The buttons appear in the **Items** sidebar tab header (top of the tab, near the search bar). If you don't see them:
1. Check that Quartermaster is enabled in **Game Settings > Manage Modules**.
2. Check that Ionrift Library is also enabled.
3. Reload the page (F5).

### "Generated items have no price or weight"

Some SRD compendium items ship with incomplete data. Quartermaster fills missing price and weight during generation, but if you see zeros, try regenerating the cache. If the issue persists, report it on [Discord](https://discord.gg/vFGXf7Fncj).

### "Items don't appear on the canvas"

Canvas placement requires **Item Piles**. Without it, items are created as sidebar items only. Install Item Piles from the Foundry package manager.

## Related

- [Ionrift Cursewright](11-Setup-Cursewright)
- [Ionrift Wiki home](Home)
