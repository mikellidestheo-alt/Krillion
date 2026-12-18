# Deep Cut

A browser trivia game about obscure answers. Each question ("Name a fruit", "Name a capital city"…) has a big list of accepted answers ranked from common to rare. You get **3 picks** per question:

| Tier | Points |
|---|---|
| Common | 10 |
| Uncommon | 25 |
| Rare | 50 |
| Deep cut | 100 |
| Gem (one per question) | 250 |

- **Endless:** play as many rounds as you like. Your score, gems and best round add up across rounds.
- **No repeats:** questions come from a shuffled queue saved in `localStorage`, so you won't see a question again until you've played every one. Then a new shuffle starts.
- Matching forgives small typos and accepts aliases (e.g. "courgette" = "zucchini").

## Play

Open `index.html` in a browser. There's no build step. To add questions, edit `data.js`.
