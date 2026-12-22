# Moonshot

A pixel-art browser trivia game where rarer answers launch a rocket higher. Each question ("Name a fruit", "Name a capital city"…) has a big list of accepted answers ranked from common to rare. You give **one answer** per question:

| Tier | Points |
|---|---|
| Treetops (common) | 10 |
| Clouds (uncommon) | 25 |
| Stratosphere (rare) | 50 |
| Orbit (very rare) | 100 |
| Moonshot (one hidden answer per question) | 250 |

An answer that isn't on the list doesn't count, so you can try again. Your first valid answer ends the round. The rocket stays centred while the sky scrolls past: rarer answers fly higher, and the moonshot lands beside the moon.

- **Endless:** play as many rounds as you like. Your total altitude, moonshots and best flight add up across rounds.
- **No repeats:** questions come from a shuffled queue saved in `localStorage`, so you won't see a question again until you've played every one. Then a new shuffle starts.
- Matching forgives small typos and accepts aliases (e.g. "courgette" = "zucchini").

## Play

Open `index.html` in a browser. There's no build step. There are 105 questions. To add more, put them at the **end** of the list in `data.js`: saved games refer to questions by position, and new ones at the end join a returning player's queue.
