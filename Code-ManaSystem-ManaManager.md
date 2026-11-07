# ManaManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ManaSystem/ManaManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ManaSystem/ManaManager.java` · **Package:** `ManaSystem` · **Lines:** 109.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Configuration paths read directly

| Path |
| --- |
| `Player-Stats.` |
| `Mana-Settings.Starting` |
| `Mana-Settings.Max` |
| `Mana-Settings.Regen.Starting` |
| `Mana-Settings.Regen.Max` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getMana(Player player)` | `int` | public |
| `sendManaBar(Player player)` | `void` | public |
| `setMana(Player player, int amount)` | `void` | public |
| `addMana(Player player, int amount)` | `void` | public |
| `removeMana(Player player, int amount)` | `void` | public |
| `hasMana(Player player, int amount)` | `boolean` | public |
| `useMana(Player player, int amount)` | `boolean` | public |
| `getMaxMana(Player player)` | `int` | public |
| `getManaRegen(Player player)` | `int` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `PrestigeSystem.PrestigeManager` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
