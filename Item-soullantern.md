# Soul Lantern

*[Items](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/MiscItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Base item:** `SOUL_LANTERN` · **Admin ID:** `soullantern`

## Effect

Right-click to reveal nearby hostile, boss and corrupted mobs; 60-second cooldown.



## Technical notes

Custom PDC tags identify the item and ensure ordinary vanilla items do not trigger this ability. Active items are generally right-clicked, thrown, or held in the inventory depending on the description; some are consumed on successful activation.

Source: `src/ItemHandlers/MiscItems.java`, factory `createSoulLantern(...)`, plus item event handlers within that class.

[All special items](Misc-Custom-Items)

---

[← Wiki home](Home) · [All pages](All-Pages)
