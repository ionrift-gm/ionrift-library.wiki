# Setup: Quiz Night

Installation and first-run configuration for Ionrift Quiz Night.

Quiz Night runs campaign quizzes live in Foundry. The GM writes rounds, sets prizes, and marks. Players answer on their own screens. Standings stay fogged until the ceremony.

For the live table flow, see **[Running a quiz](17-Quiz-Night-Running)**.

## Requirements

- Foundry VTT v12+ (verified on v14)
- [Ionrift Library](https://github.com/ionrift-gm/ionrift-library) v2.5.14+ (required)
- Any game system. Gold prizes use the system's currency when the sheet supports it.

## Installation

Quiz Night is Acolyte+ early access.

1. Open the [Module Shelf](https://ionrift.cloud/module-shelf/).
2. Connect Patreon.
3. Copy the personal Foundry install link for Quiz Night.
4. In Foundry, go to **Add-on Modules > Install Module** and paste the link.
5. Enable **Ionrift Quiz Night** and **Ionrift Library** under **Game Settings > Manage Modules**.
6. Reload the world.

The install link is a personal key. Copying it again replaces the previous one.

Forge hosts: download or mint a zip, then import it through the Import Wizard. See **[Early Access on The Forge](Early-Access-on-The-Forge)**.

## Opening Quiz Night

| Entry point | Who | What it opens |
|-------------|-----|---------------|
| `/quiz` or `/quiznight` in chat | GM | Launcher (create, edit, start, delete) |
| `/quiz` or `/quiznight` in chat | Player | Player app (once a quiz is running) |
| Token toolbar button | GM | Launcher |
| Token toolbar button | Player | Player app |
| **Game Settings > Module Settings > Ionrift Quiz Night > Open** | GM | Launcher |
| Same Open control | Player | Player app |

Only one launcher window stays open. A second open request focuses the existing one.

<img src="images/qn-scene-control.png" alt="Token toolbar Quiz Night button, the question mark among the token tools" width="220" />

<img src="images/qn-launcher.png" alt="Quiz Night launcher listing saved quizzes" width="400" />

## First quiz

1. Open the launcher and click **New Quiz**.
2. Name it. Add a round from the round tabs.
3. Add a question. Text, multiple choice, true/false, or picture.
4. Open **Prizes**. Drop items from the sidebar or a compendium onto 1st, 2nd, or Everyone. Set gold if needed. Tick mystery on gold or on a single item to hide that piece until the reveal.
5. Save.
6. From the launcher, press Start. The quizmaster panel opens.
7. Press **Start Quiz**. Chat announces the night. Players get the answer app.

## Editor

Rounds sit as tabs. Each tab has a question list. Click a question to edit it.

Text questions accept a correct answer plus optional variants. Matching forgives up to 5 character differences.

Picture questions take an image path or drop. Players see the image and type an answer.

JSON **Import** / **Export** live on the editor. Export first if you need the previous version.

<img src="images/qn-editor.png" alt="Quiz editor with Campaign Recall round and a text question selected" width="700" />

Feel free to share quiz JSON in **#community-packs** on the [Ionrift Discord](https://discord.gg/vFGXf7Fncj).

## Prizes

Three placings: 1st, 2nd, and Everyone.

- A placing can hold gold, items, or both.
- Mystery hides that piece (gold amount or one item), not the whole placing.
- Everyone items mint a copy for each player below 2nd. Unique items still copy.

<img src="images/qn-prizes.png" alt="Prizes window with gold, dropped items, and mystery toggles on 1st, 2nd, and Everyone" width="520" />

## Module settings

All settings are under **Game Settings > Module Settings > Ionrift Quiz Night**.

<img src="images/qn-settings.png" alt="Quiz Night module settings with Open, token toolbar button, and Debug Mode" width="700" />

| Setting | What it does | Default |
|---------|-------------|---------|
| Open | Opens the launcher (GM) or the player app | |
| Token toolbar button | Show the Quiz Night control on the token toolbar | On |
| Debug Mode | Verbose client logging | Off |

## Troubleshooting

- **No toolbar button:** Check **Token toolbar button** in settings, or use `/quiz`.
- **Launcher opened twice:** The second click focuses the existing window.
- **Old quiz with audio or wager rounds:** Those types load as text-answer rounds. The stored answer is kept.
- **Install link fails:** Connect Patreon on the Module Shelf and mint again. The previous link is revoked.

Questions: [Discord](https://discord.gg/vFGXf7Fncj).
