# DeckTally

A mobile-first Magic: The Gathering Commander deck and win/loss tracker.

**Open the app:** https://questfortheweekend.github.io/decktally/

## What it does

* **Track your decks & records:** Import lists from Moxfield or ManaBox (text or CSV), log wins/losses/draws with opponent names (autofilled from previous games) and optional notes.

* **Browse cards & find upgrades:** Tap any card or commander thumbnail to view its art and swipe left/right through the deck, or use **Suggest 3** to pull top EDHREC cards not yet in your list.

* **Commander Brackets & card flags:** Flags official Game Changers, Fast Mana Game Changers, and common 2-card combos, with auto-estimated Commander Brackets and manual overrides.

* **Stats & insights:** See overall win rate, per-deck performance, color breakdown, opponent head-to-head stats (most wins against, most losses to, most draws with), and wishlists.

* **Deck Picker wheel:** Spin randomly or weight toward your least-played decks, with optional Bracket filters.

* **Private & offline-friendly:** Everything stays saved locally on your phone (no accounts, logins, or servers). Export a JSON backup anytime.

## Install on your phone

* **iPhone (Safari):** Open the link above → tap **Share** → **Add to Home Screen**.

* **Android (Chrome):** Open the link above → tap **Install App on Phone** in the **Stats** tab (or Chrome menu → **Install app**).

## Changelog

### v13 (2026-12-29)

* **Remove & add Commanders:** Each row inside the yellow **Commander** box now has an **×** button to remove duplicate/mis-detected alternate-name commanders (with options to delete the duplicate or move it to The 99), plus a **+** button in the header to search any card or promote a creature from your deck straight into the Commander slot. The box stays visible even if emptied so you can always re-add a commander.

* **Mass Land Denial (purple dot & Bracket 5):** Added a **purple dot** category tracking **83 Mass Land Denial cards** (synced via `decktrack_lists.json`), shown on deck rows, in the legend, in card previews, and in the bracket summary line (`MLD`). Under the updated December 14, 2026 Commander Bracket rules, any deck containing Mass Land Denial automatically estimates to **Bracket 5 (Unlimited)**.

### v12 (2026-12-27)

* **Double-faced cards (DFCs) & flip preview:** Tap a double-faced card image (or the **Flip** button below it) in the card preview modal to flip smoothly between both faces, with preloading for instant flipping.

* **No duplicate DFC commanders & fixed art thumbnails:** Decks with double-faced commanders (like *Bruce Banner // The Incredible Hulk*) now collapse into a single Commander entry and reliably load their front-face art thumbnail on **My Decks** using a Scryfall front-face fallback.

* **Room, Adventure, Preparation & MDFC grouping fix:** Fixed type classification and Scryfall metadata lookups so **Room — Enchantment** cards appear under **Enchantments**, and multi-face/spell cards—including **Adventure** cards, **Preparation** cards (like *Joined Researchers // Secret Rendezvous*), and **MDFCs**—are grouped under their main (front) card type.

### v11 (2026-12-24)

* Added **118 more** unique header quips across all three tabs (**+38 on Decks**, **+40 on Stats**, and **+40 on Picker**), including more opponent-aware lines.

### v10

* Added **120** new header quips across **Decks**, **Stats**, and **Picker**, including dynamic callouts for opponents you beat or lose to often.

### v9

* Added an **Opponents** section on the **Stats** page showing highlight cards (**Most Wins Against**, **Most Losses To**, **Most Draws With**, **Most Played Against**) and a full breakdown sorted by games played.

### v8

* Added an opponent logging modal when tapping **Win**, **Loss**, or **Draw**, with case-insensitive autofill, quick-tap chips for previous opponents, and an optional game note. Saved opponents now appear in Game History.

### v7

* Added tappable **Commander art thumbnails** on the **My Decks** screen so you can open the commander card preview right from the main list (swipeable to Partner if present).

### v6

* Added an **EDHREC Card Suggester** (**Suggest 3** button inside each deck) that pulls top cards not already in your list, with one-tap **+ Wish**, **Show 3 More**, **Open EDHREC**, and an automatic Scryfall `order:edhrec` fallback.

### v5

* Upgraded the card preview modal with **left/right touch swiping**, **‹ Prev / Next ›** buttons, keyboard arrow support, a `X / Y` counter, and neighbor image preloading across both decks and Wishlists.

### v4 & earlier

* Built DeckTally with **@decktally** styling across all three tabs (`DECKTALLY`, `STATS`, `DECK PICKER`), enlarged `LL` app icon, PWA install support, and offline-capable service worker (`Sync Now` checks for updates and refreshes automatically).

* Added WUBRG/C color pips on **My Decks**, full set names underneath card and commander titles, Scryfall autocomplete for Commander/Partner inputs, hardened JSON imports, and parser fixes for blank lines after `// COMMANDER` and ManaBox `[SECTION]` headers.

Built by [Quest for the Weekend](https://www.youtube.com/channel/UCGQhdjnC0RokPb64Sb2d5eA?sub_confirmation=1).