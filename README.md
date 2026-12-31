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

### v24 (2026-12-31)

* **Radial pinwheel center menu:** Tapping the center hexagon now dims the board and fans out five spring-animated pill buttons (**Restart**, **High Roll**, **Log Win**, **Players**, **Exit**) around the **X** hexagon—matching your reference video.

* **Split Partner sub-cards & sliding drawer lip:** In **Commander Damage** mode, opponents with **Partners** now split into two distinct rounded cards with a crisp black gutter between them. The swipe-up options drawer now shows a matching colored grab-bar lip along the top edge to slide back shut.

* **Smoother transitions & pastel star High Roll:** Added crisp `cubic-bezier` card-in transitions, tighter uniform `5px` gutters between seats, and a shifting pastel rainbow gradient with star confetti dots for the High Roll winner.

### v23 (2026-12-31)

* **Deck Value & exact printing fix:** Rebuilt deck value calculation to match each card's exact **set & collector number** (plus foil/etched finish and flavor/printed names) via Scryfall `/cards/collection`, with automatic per-card fallback retries so unpriced or missing printings no longer drop whole batches. Card preview caching also keys on normalized set + collector number so art and prices always match that specific printing.

* **Persist location on refresh:** DeckTally now saves your current tab, open deck, and sub-tab in `localStorage` (`decktally_nav_v1`) so refreshing the page keeps you right where you were instead of jumping back to Decks.

* **Commander color identity pie on Stats:** Changed the overall Color Pie diagram on the **Stats** page to reflect the **color identity of your commanders** (including partner combinations and colorless decks) instead of individual cards in your decks.

### v22 (2026-12-31)

* **Life Counter rotated-box scaling & Partner fix:** Switched seats to CSS container queries (`container-type: size`) so rotated seats swap width and height accurately on every phone screen. **Partner** commander damage now splits cleanly into two full, readable tallies side-by-side (`P1` / `P2`) without clipping off the edges.

* **Logo font, bigger numbers & responsive drawer:** Applied DeckTally's **Luckiest Guy** display font and larger native-scaling numbers across life totals, d20 rolls, commander damage, and K.O. overlays. Tightened the swipe-up **color picker & options drawer** so swatches and buttons fit with comfortable margins on smaller screens, plus added safe-area padding (`100dvh`/`100vw`).

* **Back-button exit lock:** While a Life Counter game is active, pressing the back button or swiping back from the edge stays inside the Life Counter (modals still close normally)—use the center hexagon menu to exit.

### Earlier updates (v21 & earlier)

* Fixed jumping center menu button (v21), fixed 4- and 5-player Life Counter full-screen centering (v20), added the **Life Counter** tab with 2–6 player layouts, d20 roll, commander damage mode, poison, KO prompts & 50 sayings (v19), vertical card-preview swiping (v18), tappable **Games Logged** full game editor on Stats (v17), **Winner** crown tagging on Losses (v16), **Edit last game** & full past-game editing (v15), legendary `is:commander` autocomplete & flavor-name art refresh (v14), Commander add/remove buttons & **Mass Land Denial** purple dots / Bracket 5 rule (v13), tap-to-flip double-faced cards & Room/Adventure/Preparation/MDFC grouping fixes (v12), 238 dynamic header quips (v10–v11), **Opponents** stats & autofill game logging (v8–v9), tappable commander thumbnails (v7), EDHREC **Suggest 3** (v6), PWA install/offline sync, color pips, set names, and Moxfield/ManaBox import fixes.

Built by [Quest for the Weekend](https://www.youtube.com/channel/UCGQhdjnC0RokPb64Sb2d5eA?sub_confirmation=1).
