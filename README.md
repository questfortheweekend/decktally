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

### v14 (2026-12-29)

* **Legendary autocomplete in Add Commander:** The **+** button inside the yellow **Commander** box now autocompletes directly from Scryfall's legal commanders (`is:commander`), including alternate printed names (like *Zangief, the Red Cyclone* / *Maarika, Brutal Gladiator*).

* **Commander art refresh fix:** Changing, removing, or promoting a commander (including Universes Beyond / flavor-name reprints) now indexes `printed_name` and fetches the exact art immediately so **My Decks** updates the thumbnail right away.

### v13 (2026-12-29)

* **Remove & add Commanders:** Each row inside the yellow **Commander** box now has an **×** button to remove duplicate/mis-detected alternate-name commanders (with options to delete the duplicate or move it to The 99), plus a **+** button in the header to search any card or promote a creature from your deck straight into the Commander slot. The box stays visible even if emptied so you can always re-add a commander.

* **Mass Land Denial (purple dot & Bracket 5):** Added a **purple dot** category tracking **83 Mass Land Denial cards** (synced via `decktrack_lists.json`), shown on deck rows, in the legend, in card previews, and in the bracket summary line (`MLD`). Under the updated December 14, 2026 Commander Bracket rules, any deck containing Mass Land Denial automatically estimates to **Bracket 5 (Unlimited)**.

### v12 (2026-12-27)

* **Double-faced cards (DFCs) & flip preview:** Tap a double-faced card image (or the **Flip** button below it) in the card preview modal to flip smoothly between both faces, with preloading for instant flipping.

* **No duplicate DFC commanders & fixed art thumbnails:** Decks with double-faced commanders (like *Bruce Banner // The Incredible Hulk*) now collapse into a single Commander entry and reliably load their front-face art thumbnail on **My Decks** using a Scryfall front-face fallback.

* **Room, Adventure, Preparation & MDFC grouping fix:** Fixed type classification and Scryfall metadata lookups so **Room — Enchantment** cards appear under **Enchantments**, and multi-face/spell cards—including **Adventure** cards, **Preparation** cards (like *Joined Researchers // Secret Rendezvous*), and **MDFCs**—are grouped under their main (front) card type.

### Earlier updates (v11 & earlier)

* Added 238 dynamic header quips (v10–v11), **Opponents** stats & autofill game logging (v8–v9), tappable commander thumbnails (v7), EDHREC **Suggest 3** card suggester (v6), swipeable card previews (v5), PWA install/offline sync, WUBRG/C color pips, set names, and Moxfield/ManaBox import fixes.

Built by [Quest for the Weekend](https://www.youtube.com/channel/UCGQhdjnC0RokPb64Sb2d5eA?sub_confirmation=1).