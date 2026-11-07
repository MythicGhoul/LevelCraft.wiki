# Double XP Events and Multipliers

A temporary world-wide XP event multiplies eligible LevelCraft skill XP when the multiplier is applied through `XPEventManager`.

- Administrators can start an event for a specified duration and multiplier, inspect status or stop it.
- Duration parser accepts mixed units: `s`, `m`, `h` and `d` (e.g. `1h30m`).
- `applyMultiplier(int amount)` applies the event bonus; individual XP producers must call the correct helper to benefit. This is important when auditing missing double-XP cases.
- Active event information is exposed through PlaceholderAPI.

**Commands:** `/lc admin xpevent start <duration> [multiplier]`, `/lc admin xpevent status`, `/lc admin xpevent stop`.

[Skills](Skills-Overview) · PlaceholderAPI

---

[← Wiki home](Home) · [Browse all features](All-Pages)
