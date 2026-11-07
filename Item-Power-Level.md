# Gear Power Level and Combat Effectiveness

*[Equipment](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/GearUtil.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Power Level is a requirement stored on LevelCraft equipment using persistent item metadata (`power_level`). It is separate from the player's Total Level and gear rarity. The damage pipeline combines vanilla/skill damage with rarity bonuses and an effectiveness multiplier if the character is under-leveled for the item.

Key behaviors:

- Source files `GearUtil.java`, `RarityApplier.java`, `RarityManager.java`, `PlayerSkills/Combat.java` and `CombatUtil.java` govern creation, display and combat integration.
- A player whose Total Level meets the item's Power Level avoids the under-level penalty.
- Item Power Level is not necessarily equal to mob level, and numerical defaults should be read from the actual item and code path.
- Projectiles may be routed through separate combat event logic from direct melee attacks.

[Combat](Combat-and-Mob-Scaling) · [Rarities](Equipment-Rarities) · [Upgrade Forge](Upgrade-Forge)

---

[← Wiki home](Home) · [All pages](All-Pages)
