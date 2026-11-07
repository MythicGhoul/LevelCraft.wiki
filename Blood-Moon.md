# Blood Moon: Nighttime World Event

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `BloodMoonEventManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Blood Moon is a scheduled/configurable hostile-night event. Active worlds can acquire stronger zombie encounters, special spawn rules, rewards, and server announcements. Its own scheduler, visual feedback and Discord hook are separate from normal Corruption and the global XP event.

## Complete shipped configuration

| Setting | Default |
| --- | --- |
| Chance-Percent | 10.0 |
| Horde.Interval-Seconds | 45 |
| Horde.Min-Zombies-Per-Player | 5 |
| Horde.Max-Zombies-Per-Player | 15 |
| Horde.Max-Zombies-Near-Player | 25 |

## Operational notes

- The manager selects eligible worlds, checks the moon timing/rolls and marks active worlds.
- Special zombies carry PDC identity to preserve behavior.
- Spawn density and sunlight-burning behavior are configurable.
- Admins can manually force events through available handlers/GUI controls where exposed.

**Source:** `WorldEvents/BloodMoonEventManager.java`.

[World encounters](World-Encounters) · [Fishing events](Fishing-Events)

---

[← Wiki home](Home) · [All pages](All-Pages)
