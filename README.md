# DeckTally

A mobile-first Magic: The Gathering Commander deck and win/loss tracker.

**Open the app:** https://questfortheweekend.github.io/decktally/

## What it does

* **Track your decks & records:** Import lists from Moxfield or ManaBox (text or CSV), log wins/losses/draws with opponent names (autofilled from previous games) and optional notes.

* **Browse cards & find upgrades:** Tap any card or commander thumbnail to view its art and swipe left/right through the deck, or use **Suggest 3** to pull top EDHREC cards not yet in your list.

* **Commander Brackets & card flags:** Flags official Game Changers, Fast Mana Game Changers, Mass Land Denial, and common 2-card combos, with auto-estimated Commander Brackets and manual overrides.

* **Stats & insights:** See overall win rate, per-deck performance, color breakdown, opponent head-to-head stats (most wins against, most losses to, most draws with), and wishlists.

* **Deck Picker wheel:** Spin randomly or weight toward your least-played decks, with optional Bracket filters.

* **Private & offline-friendly:** Everything stays saved locally on your phone (no accounts, logins, or servers). Export a JSON backup anytime.

## Install on your phone

* **iPhone (Safari):** Open the link above → tap **Share** → **Add to Home Screen**.

* **Android (Chrome):** Open the link above → tap **Install App on Phone** in the **Stats** tab (or Chrome menu → **Install app**).

## Changelog

### v21 (2026-12-31)

* **Fixed jumping Life Counter menu button:** Wrapped the center hexagon button in a stationary centered container so pressing it no longer overrides its centering transform and makes it jump under your thumb.

### v20 (2026-12-31)

* **Life Counter full-screen centering fix:** Fixed the **4-player** grid accidentally rendering 3 rows (leaving a blank bottom third) so 4-player games now fill the entire screen with the center hexagon button dead-center between all four seats. Also aligned the **5-player** center button right at the 4-way corner of the top four seats (`33.33%`).

### v19 (2026-12-31)

* **New Life Counter tab (`Life`):** Full-screen tabletop layouts for **2–6 players** (40 / 30 / 20 starting life) with an animated **d20 first-player roll**, Wake Lock so your phone stays awake, translucent `−` / `+` buttons (tap for **±1**, hold for **±5**), and always-visible color-coded **commander damage dots** on every seat.

* **Seat gestures & viewer-oriented Commander Damage:** Swipe **up** on any seat to pick its color, name (autofilled from saved opponents), **Partners**, **Poison** counter, or **Kill**. Swipe **left or right** to open **Commander Damage** with every opponent's counter rotated to **face you**—each point auto-subtracts from your life total.

* **KO confirmation & 50 silly sayings:** Reaching `0` life, `21` commander damage from one source, or `10` poison counters asks **"Are you knocked out?"** (Yes / No). KO'd seats cycle randomly through **50 ironic MTG sayings** every 5–8 seconds (with a **Revive** button). Finish & confirm the winner from the center menu to log the game straight into DeckTally.

### Earlier updates (v18 & earlier)

* Added vertical card-preview swiping (v18), tappable **Games Logged** full game editor on Stats (v17), **Winner** crown tagging on Losses (v16), **Edit last game** & full past-game editing (v15), legendary `is:commander` autocomplete & flavor-name art refresh (v14), Commander add/remove buttons & **Mass Land Denial** purple dots / Bracket 5 rule (v13), tap-to-flip double-faced cards & Room/Adventure/Preparation/MDFC grouping fixes (v12), 238 dynamic header quips (v10–v11), **Opponents** stats & autofill game logging (v8–v9), tappable commander thumbnails (v7), EDHREC **Suggest 3** (v6), PWA install/offline sync, color pips, set names, and Moxfield/ManaBox import fixes.

Built by [Quest for the Weekend](https://www.youtube.com/channel/UCGQhdjnC0RokPb64Sb2d5eA?sub_confirmation=1).
