# Coin Magnet Tier 3

*[Items](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/MiscItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Base item:** `GOLD_INGOT` · **Admin ID:** `coinmagnet3` · **Tier:** 3

## Effect

Inventory relic pulls nearby LevelCraft coin bags.

**Coin collection radius:** 10 blocks.

## Technical notes

Custom PDC tags identify the item and ensure ordinary vanilla items do not trigger this ability. Active items are generally right-clicked, thrown, or held in the inventory depending on the description; some are consumed on successful activation.

Source: `src/ItemHandlers/MiscItems.java`, factory `createCoinMagnet(...)`, plus item event handlers within that class.

[All special items](Misc-Custom-Items)

---

[← Wiki home](Home) · [All pages](All-Pages)
