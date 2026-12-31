# DeckTally

A mobile-first, strictly local Magic: The Gathering Commander deck tracker, win/loss stats log, deck picker, and tabletop life counter. All deck lists, match history, and settings are stored in `localStorage` on the device.

## Live App

`https://questfortheweekend.github.io/decktally/`

## Latest Updates

### v38 — Seat-Facing Custom Keyboard & Plain-English History
- Replaced the native OS keyboard on the Life Counter **Seat Name** modal across all seats with a built-in rotated QWERTY keyboard (`Shift`, `?123`, Backspace, Space, Done) plus saved opponent quick-tap chips so the dialog and keys always face the player.
- Updated player-count selection (`2–6` players) to reset seat names and clear **This is my seat**, while **Restart** keeps custom names, **This is my seat**, and the selected deck intact and resets life totals, poison counters, commander damage, knockouts, dismissed lethal prompts, and History.
- Renamed the radial menu **Log** pill and modal to **History** with plain-English entries (e.g., `P1 took 10 commander damage from P2`, `P2 took 5 damage`), smart tap-grouping for rapid adjustments, knockout/revive logging, and relative timestamps (`just now`, `2m ago`).

### v37 — Refined `LIFE` Wordmark
- Replaced the `LIFE` setup header logo with a matching chunky orange wordmark and tall cream scratched tally-mark `I` aligned with the `DECK PICKER` typography.

### v36 — Damage Log, Undo Toasts & Card Preview Polish
- Added a **Damage Log** pill in the Life Counter radial menu, **Undo** toasts for commander damage and poison adjustments, exact commander `set`/`cn` thumbnail lookups, cached deck value timestamps, card-preview arrows placed below Game Changer badges, and a 10-game Stats backup reminder.

### Earlier updates (`v35` & earlier)
Includes short Scryfall set code normalization and migration, full-set-name reverse lookup for pricing batches, radial pinwheel Life Counter center menu, bidirectional swipe drawers, partner commander damage split cards, High Roll d20 animations, Sync Now cache bypass, EDHREC **Suggest 3**, DFC flip support, bracket/Game Changer detection, and full match-history editing.

## Hosting & Backup

Host `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, and `decktrack_lists.json` in the repository root (`main` branch) for GitHub Pages. Export a JSON backup from **Stats** before clearing browser storage or reinstalling the PWA.
