# DeckTally

A mobile-first, strictly local Magic: The Gathering Commander deck tracker, win/loss stats log, deck picker, and tabletop life counter. All deck lists, match history, and settings are stored in `localStorage` on the device.

## Live App

`https://questfortheweekend.github.io/decktally/`

## Latest Updates

### v37 — Refined `LIFE` Wordmark
- Replaced the `LIFE` setup header logo with a matching chunky orange wordmark and tall cream scratched tally-mark `I` aligned with the `DECK PICKER` typography.

### v36 — Damage Log, Undo Toasts & Card Preview Polish
- Added a **Damage Log** accessible from the 6th **LOG** pill in the Life Counter radial menu (tracks up to 100 life, commander damage, poison, and K.O. events; cleared on Restart).
- Added **Undo** toasts for accidental commander damage and poison adjustments.
- Passed commander `set` and `cn` to commander thumbnail lookups so exact printings load on My Decks and Deck Detail.
- Cached each deck's last calculated value and date locally with a **Refresh** button for live pricing.
- Moved card-preview `‹ Prev` / `Next ›` controls below the card image so Game Changer and Fast Mana badges stay clear of the arrows.
- Improved rotated Seat Name and K.O. modal sizing for small screens and lowered the Stats backup reminder threshold to 10 logged games.

### v35 — Short Set Code Migration & Exact Printing Normalization
- Normalized set lookups in `resolveCardPrinting()` to use short Scryfall set codes.
- Added a one-time startup migration converting saved full set names in decks and wishlists to short uppercase Scryfall codes.
- Updated commander artwork lookup to accept explicit `set` and collector number (`cn`).

### Earlier updates (`v34` & earlier)
Includes full-set-name reverse lookup for Scryfall pricing batches, radial pinwheel Life Counter center menu, bidirectional swipe drawers, rotated seat modals, partner commander damage split cards, High Roll d20 animations, Sync Now cache bypass, EDHREC **Suggest 3**, DFC flip support, bracket/Game Changer detection, and full match-history editing.

## Hosting & Backup

Host `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, and `decktrack_lists.json` in the repository root (`main` branch) for GitHub Pages. Export a JSON backup from **Stats** before clearing browser storage or reinstalling the PWA.
