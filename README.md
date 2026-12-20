# DeckTally

A local-first Magic: The Gathering Commander deck and game tracker. All decks, cards, wishlists, and match logs stay saved in each player's own browser (`localStorage`).

## Files in this package

- **`index.html`** — The DeckTally app (single self-contained file).
- **`decktrack_lists.json`** — The editable Fast Mana Game Changers and 2-card combo reference list.

## How updating the list works later

- **Game Changers (red dot)**, card info, sets, and USD→AUD rates update automatically from Scryfall & ExchangeRate-API when anyone taps **Sync Now**.
- **Fast Mana (yellow dot)** and **2-card combos (brown dot)** automatically read `decktrack_lists.json` from this same GitHub Pages folder when anyone taps **Sync Now** — no URL setup needed on their phone.
- Whenever you want to add a combo or adjust the Fast Mana list, click `decktrack_lists.json` on GitHub, click the **pencil (Edit)** icon, update the list (keep the quotes and commas matching the existing lines, and bump `updatedAt`), and click **Commit changes**.
