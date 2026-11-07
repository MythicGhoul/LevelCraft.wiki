# Leveling Wolves and Pet Regeneration

*[Players](Home) · [All articles](All-Pages)*

> **Source of truth:** `Pets/WolfLevelManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Tamed player wolves can be managed as persistent RPG companions. Pet level/XP and owner are stored in PDC, so they survive ordinary loading.

| Stat | Hardcoded default |
| --- | --- |
| Maximum pet level | 600 |
| XP inherited from nearby owner | 40% |
| XP acquisition horizontal range | 48 blocks |
| XP acquisition vertical range | 24 blocks |
| Base max health | 50 |
| Additional health per level | 3.5 |
| Base attack damage | 10 |
| Additional attack damage per level | 0.55 |
| Base regeneration | 2.0 |
| Additional regeneration per level | 0.04 |
| Additional regeneration ceiling relative to max health | 2% |

Pets display configurable level and health information in their nametag. Ownership, regeneration and kill-XP propagation use `WolfLevelManager`, `WolfLevelListener` and `WolfRegenTask`.

[Combat scaling](Combat-and-Mob-Scaling)

---

[← Wiki home](Home) · [All pages](All-Pages)
