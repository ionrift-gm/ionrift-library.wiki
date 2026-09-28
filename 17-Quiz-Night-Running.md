# Quiz Night: Running a quiz

Live table flow for Ionrift Quiz Night. Install and editor steps are on **[Setup: Quiz Night](16-Setup-Quiz-Night)**.

## Start

From the launcher, pick a saved quiz and press Start. The quizmaster panel opens. Press **Start Quiz**. Chat announces the night. Players get an answer app.

<img src="images/quiz-night/qn-master-idle.png" alt="Quizmaster panel on Ready, showing stakes and Start Quiz" width="480" />

<img src="images/quiz-night/qn-chat-announce.png" alt="Chat card announcing the quiz and listing stakes" width="420" />

<img src="images/quiz-night/qn-player-lobby.png" alt="Player app waiting for the quiz to begin, with prize stakes visible" width="360" />

A player who joins mid-quiz receives the current phase. After a Foundry reload, the GM session recovers if a night was in progress.

## Questions

The GM advances one question at a time. Players answer on their own client:

- **Text:** type and submit. Matching is case-insensitive and forgives up to 5 character differences.
- **Multiple choice:** pick an option, then confirm.
- **True/false:** pick one, then confirm.
- **Picture:** see the image, type an answer.
- **Nearest-number:** enter a numeric guess. The closest answer scores.

Players can change a submitted answer until the GM locks the question. An optional countdown is a GM tool for closing a question, not a per-round setting.

<img src="images/quiz-night/qn-master-question.png" alt="Quizmaster panel on a live question with Next Question and Pens Down" width="520" />

<img src="images/quiz-night/qn-player-answer.png" alt="Player app with a text answer field and countdown" width="360" />

## Marking

After a lock, the GM marks. Exact text matches score automatically. Fuzzy matches land in review. The GM can accept, reject, or take an appeal.

Players see their own result. They do not see the full ranking.

<img src="images/quiz-night/qn-master-marking.png" alt="Quizmaster marking panel showing the correct answer and Reveal Next Answer" width="480" />

## Between rounds

A teaser standing shows partial ranks only. The full table waits for the ceremony.

## Ceremony

The reveal lists players from the bottom up. Prizes land when the night ends:

- Gold goes to the character sheet when the system has currency.
- Items are granted to the assigned actor.
- Everyone items mint a copy for each player below 2nd.

Mystery pieces stay hidden until this point.

## If someone drops

Closing the player app and opening it again restores the current phase. Submitted answers stay recorded.

## Troubleshooting

- **Player sees a blank app:** Confirm **Start Quiz** was pressed on the quizmaster panel, not only Start on the launcher.
- **Answer will not submit:** The question may already be locked.
- **Gold did not appear:** Check that the player has an assigned character and that the system stores currency on that actor.
- **Item did not appear:** The drop must have resolved to a world or compendium item the GM can create from.

Questions: [Discord](https://discord.gg/vFGXf7Fncj).
