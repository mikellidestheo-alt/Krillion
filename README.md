# Moonshot

A pixel-art browser trivia game where rarer answers launch a rocket higher. Each question ("Name a fruit", "Name a capital city"…) has a big list of accepted answers ranked from common to rare. You get **3 picks** per question:

| Tier | Points |
|---|---|
| Treetops (common) | 10 |
| Clouds (uncommon) | 25 |
| Stratosphere (rare) | 50 |
| Orbit (very rare) | 100 |
| Moonshot (one hidden answer per question) | 250 |

Each round the rocket starts on the launch pad and climbs with every answer. Points are altitude in km, and 450 km reaches the moon.

- **Endless:** play as many rounds as you like. Your total altitude, moonshots and best flight add up across rounds.
- **No repeats:** questions come from a shuffled queue saved in `localStorage`, so you won't see a question again until you've played every one. Then a new shuffle starts.
- Matching forgives small typos and accepts aliases (e.g. "courgette" = "zucchini").

## Play

Open `index.html` in a browser. There's no build step. To add questions, edit `data.js`.
