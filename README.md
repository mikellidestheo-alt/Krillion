# Moonshot

A pixel-art browser trivia game where rarer answers launch a rocket higher. Each question ("Name a fruit", "Name a capital city"…) has a big list of accepted answers ranked from common to rare. A flight is **three questions**, with one answer each, and the rocket keeps climbing from one to the next. After the third it goes back to the pad:

| Tier | Points |
|---|---|
| Treetops (common) | 10 |
| Clouds (uncommon) | 25 |
| Stratosphere (rare) | 50 |
| Orbit (very rare) | 100 |
| Moonshot (one hidden answer per question) | 250 |

An answer that isn't on the list doesn't count, so you can try again. Your first valid answer ends the question. The rocket stays centred while the sky scrolls past: the moon is at 250 km, Mars at 500 and Saturn at 750. Reaching Saturn takes three moonshots in one flight.

- **Endless:** play as many flights as you like. Your total altitude, moonshots and best flight are kept across flights.
- **No repeats:** questions come from a shuffled queue saved in `localStorage`, so you won't see a question again until you've played every one. Then a new shuffle starts.
- Matching forgives small typos and accepts aliases (e.g. "courgette" = "zucchini").

## Play

Open `index.html` in a browser. There's no build step. There are 105 questions. To add more, put them at the **end** of the list in `data.js`: saved games refer to questions by position, and new ones at the end join a returning player's queue.
