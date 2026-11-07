# Fortune Coin Tier 2

*[Items](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/MiscItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Base item:** `GOLD_NUGGET` · **Admin ID:** `fortunecoin2` · **Tier:** 2

## Effect

Inventory charm gives a chance to improve coin bag value.

**Bonus proc chance:** 15%; **bag value boost on proc:** +25%.

## Technical notes

Custom PDC tags identify the item and ensure ordinary vanilla items do not trigger this ability. Active items are generally right-clicked, thrown, or held in the inventory depending on the description; some are consumed on successful activation.

Source: `src/ItemHandlers/MiscItems.java`, factory `createFortuneCoin(...)`, plus item event handlers within that class.

[All special items](Misc-Custom-Items)

---

[← Wiki home](Home) · [All pages](All-Pages)
