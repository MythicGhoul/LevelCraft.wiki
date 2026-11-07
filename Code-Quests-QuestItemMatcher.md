# QuestItemMatcher — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestItemMatcher.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Quests/QuestItemMatcher.java` · **Package:** `Quests` · **Lines:** 311.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `wand_type` |
| `spell_id` |
| `forge_core` |
| `forge_core_tier` |
| `socket_gem` |
| `rarity` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getTargets(Plugin plugin, ItemStack item)` | `Set<String>` | public |
| `matches(Plugin plugin, ItemStack item, String target)` | `boolean` | public |
| `addWandTargets(Plugin plugin, Set<String> targets, PersistentDataContainer pdc)` | `void` | private |
| `addForgeCoreTargets(Plugin plugin, Set<String> targets, PersistentDataContainer pdc)` | `void` | private |
| `addGemTargets(Set<String> targets, PersistentDataContainer pdc)` | `void` | private |
| `addRarityTargets(Plugin plugin, Set<String> targets, ItemStack item, PersistentDataContainer pdc)` | `void` | private |
| `addCustomItemTargets(Plugin plugin, Set<String> targets, PersistentDataContainer pdc)` | `void` | private |
| `addSoulTargets(Set<String> targets, ItemStack item, ItemMeta meta)` | `void` | private |
| `addItemModelTargets(Set<String> targets, ItemMeta meta)` | `void` | private |
| `addMaterialFamilyAliases(Set<String> targets, Material material)` | `void` | private |
| `isWeapon(Material material)` | `boolean` | private |
| `isArmor(Material material)` | `boolean` | private |
| `isTool(Material material)` | `boolean` | private |
| `add(Set<String> targets, String value)` | `void` | private |
| `normalize(String input)` | `String` | public |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
