# DeckTally

A mobile-first Magic: The Gathering Commander deck tracker, stats log, and tabletop life counter.

**Open the app:** https://questfortheweekend.github.io/decktally/

## Features

* **Decks & cards:** Import from Moxfield or ManaBox (text or CSV), view printing-accurate art and values via Scryfall, swipe up/down through cards, tap double-faced cards to flip, and get EDHREC upgrades with **Suggest 3**.
* **Brackets & flags:** Automatic Bracket estimates with flags for Game Changers, Fast Mana, Mass Land Denial, and 2-card combos.
* **Life Counter:** Full-screen 2–6 player layouts with d20 High Roll, swipe-up seat options (name, color, partners, vertical poison counter, K.O.), viewer-oriented Commander Damage, radial center menu, and direct game logging.
* **Stats & Deck Picker:** Track win rates, commander color identity, full editable game history, opponent head-to-head records, wishlists, and a weighted random Deck Picker wheel.
* **Local & offline:** All data is stored locally on the device with JSON backup export and offline PWA support.

## Install

* **iPhone (Safari):** Open the link above → **Share** → **Add to Home Screen**.
* **Android (Chrome):** Open the link above → **Install App on Phone** in **Stats** (or Chrome menu → **Install app**).

## Changelog

### v35 (2026-12-31)
* Normalized `c.set` to short Scryfall codes inside `resolveCardPrinting()`, added an automatic startup migration to convert existing saved full set names into short codes (while still displaying full set names in subtitles), and updated `fetchExactCommanderArt()` to honor specified `set` and collector numbers.

### v34 (2026-12-31)
* Fixed **Deck Value** showing large numbers of unpriced cards when imported decks store full set names (e.g., `"Commander Masters"` instead of `"cmm"`): added `resolveSetCode()` reverse-lookup using Scryfall's cached set list, removed the 40-card fallback cap, and gently throttled fallback requests to avoid rate limits.

### v33 (2026-12-31)
* Styled the **`I`** in the **LIFE** setup header as a cream-and-gold scratched tally mark matching the rest of the app logos, and added rotating fun quips underneath.

### Earlier updates (v32 & earlier)
* Oriented K.O. modal, random seat colors on Restart, full math & stats audit, **Most Losses To** winner-count ranking & clean Partner Commander Damage cards, roomier swipe-up options drawer & rotated **Seat Name** modal, **Sync Now** cache-bypass fix, bidirectional Life Counter swipes, clean **Inter** typography & vertical **Poison** counter, radial pinwheel menu, Deck Value exact-printing fixes, refresh location persistence, commander color identity Stats pie, Life Counter tab with 2–6 player layouts and K.O. sayings, vertical card swiping, editable **Games Logged** history, Winner crown tagging, `is:commander` autocomplete, Mass Land Denial / Bracket 5 support, DFC flip, **Opponents** stats, EDHREC **Suggest 3**, and PWA offline sync.

Built by [Quest for the Weekend](https://www.youtube.com/channel/UCGQhdjnC0RokPb64Sb2d5eA?sub_confirmation=1).
