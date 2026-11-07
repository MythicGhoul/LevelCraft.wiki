# Arcane Upgrade Forge

*[Equipment](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ForgeSystem/UpgradeForge.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The Upgrade Forge can improve LevelCraft rarity gear when the player has access to the appropriate Forge Core. `UpgradeForge.java` implements a **27-slot inventory** with the **Core slot 12**, **Item slot 14** and **Upgrade button slot 22**.

**Smithing requirement:** level 10 to open the forge.

## Workflow

1. Open `/lc forge` after reaching Smithing 10.
2. Place a valid Forge Core at slot 12.
3. Place eligible equipment at slot 14.
4. Activate the button at slot 22 and follow the animation/result feedback.
5. Final result depends on item rarity, core tier and internal upgrade logic; do not assume every attempted upgrade succeeds.

Forge cores carry PDC tags `forge_core` and `forge_core_tier`. The system supports core categories matching rarity tier and includes protections against removing items while an upgrade is active.

**Implementation:** `src/ForgeSystem/UpgradeForge.java`, `ForgeCoreItems.java`, `ForgeStructureListener.java`.

[Rarity tiers](Equipment-Rarities) · [Smithing](Skill-Smithing)

---

[← Wiki home](Home) · [All pages](All-Pages)
