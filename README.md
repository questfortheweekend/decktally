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

### v27 (2026-12-31)
* Fixed **Sync Now** bypassing stale HTTP caches when checking for app updates: fetches `sw.js` with `no-store`, clears old caches automatically when a newer version is found, and shows clear status feedback. Updated `sw.js` to register with `updateViaCache: 'none'`.

### v26 (2026-12-31)
* Added bidirectional Life Counter swipes: swipe down to close seat options and swipe left/right to exit Commander Damage mode.

### v25 (2026-12-31)
* Switched the Life Counter to clean **Inter** medium typography with larger seat-filling numbers, moved the **Poison** counter vertically to the right side of the drawer, and fixed the **High Roll** and **Log Win** radial menu buttons.

### Earlier updates (v24 & earlier)
* Radial pinwheel menu & split Partner cards, Deck Value exact-printing fixes, refresh location persistence, commander color identity Stats pie, Life Counter tab with 2–6 player layouts and K.O. sayings, vertical card swiping, editable **Games Logged** history, Winner crown tagging, `is:commander` autocomplete, Mass Land Denial / Bracket 5 support, DFC flip, **Opponents** stats, EDHREC **Suggest 3**, and PWA offline sync.

Built by [Quest for the Weekend](https://www.youtube.com/channel/UCGQhdjnC0RokPb64Sb2d5eA?sub_confirmation=1).
