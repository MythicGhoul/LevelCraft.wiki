# Miner’s Lucky Charm Tier 2

*[Items](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/MiscItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Base item:** `RAW_GOLD` · **Admin ID:** `minersluckycharm2` · **Tier:** 2

## Effect

Inventory charm; extra ore drops on mining without Silk Touch.

**Bonus ore-drop chance:** 15% (not with Silk Touch).

## Technical notes

Custom PDC tags identify the item and ensure ordinary vanilla items do not trigger this ability. Active items are generally right-clicked, thrown, or held in the inventory depending on the description; some are consumed on successful activation.

Source: `src/ItemHandlers/MiscItems.java`, factory `createMinersLuckyCharm(...)`, plus item event handlers within that class.

[All special items](Misc-Custom-Items)

---

[← Wiki home](Home) · [All pages](All-Pages)
