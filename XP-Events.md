# Double XP Events and Multipliers

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `ExpSystem/XPEventManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

A temporary world-wide XP event multiplies eligible LevelCraft skill XP when the multiplier is applied through `XPEventManager`.

- Administrators can start an event for a specified duration and multiplier, inspect status or stop it.
- Duration parser accepts mixed units: `s`, `m`, `h` and `d` (e.g. `1h30m`).
- `applyMultiplier(int amount)` applies the event bonus; individual XP producers must call the correct helper to benefit. This is important when auditing missing double-XP cases.
- Active event information is exposed through PlaceholderAPI.

**Commands:** `/lc admin xpevent start <duration> [multiplier]`, `/lc admin xpevent status`, `/lc admin xpevent stop`.

**Source:** `ExpSystem/XPEventManager.java`, `SkillXPManager.java`.

[Skills](Skills-Overview) · [PlaceholderAPI](PlaceholderAPI-Reference)

---

[← Wiki home](Home) · [All pages](All-Pages)
