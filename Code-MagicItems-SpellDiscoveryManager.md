# SpellDiscoveryManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MagicItems/SpellDiscoveryManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/MagicItems/SpellDiscoveryManager.java` · **Package:** `MagicItems` · **Lines:** 734.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |
| `onTomeUse` | `PlayerInteractEvent` |
| `onLootGenerate` | `LootGenerateEvent` |
| `onMobDeath` | `EntityDeathEvent` |
| `onFishing` | `PlayerFishEvent` |
| `onMine` | `BlockBreakEvent` |
| `onExplore` | `PlayerMoveEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `STARTER_SPELLS` | `List<String>` | `Arrays.asList("healing", "flame", "arcane_missile")` |
| `COMBAT_LOADOUT_SIZE` | `int` | `6` |

## Persistent data keys

| PDC key |
| --- |
| `spell_tome_spell` |
| `spell_tome` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getOrCreate(Main plugin)` | `SpellDiscoveryManager` | public |
| `getInstance()` | `SpellDiscoveryManager` | public |
| `ensurePlayer(Player player)` | `void` | public |
| `knowsSpell(Player player, String spellId)` | `boolean` | public |
| `canUseSpell(Player player, SpellData spell)` | `boolean` | public |
| `getUsableSpells(Player player)` | `List<SpellData>` | public |
| `getCombatLoadout(Player player)` | `List<String>` | public |
| `ensureCombatLoadout(Player player, String preferredSpellId)` | `List<String>` | public |
| `getUsableCombatLoadout(Player player, String preferredSpellId)` | `List<SpellData>` | public |
| `setCombatLoadoutSpell(Player player, int slot, String spellId)` | `boolean` | public |
| `clearCombatLoadoutSlot(Player player, int slot)` | `boolean` | public |
| `getCombatLoadoutSlot(Player player, String spellId)` | `int` | public |
| `emptyLoadout()` | `List<String>` | private |
| `learnSpell(Player player, String spellId, boolean silent)` | `boolean` | public |
| `learnLegacySpell(Player player, String spellId)` | `boolean` | public |
| `forceLearnSpell(Player player, String spellId)` | `boolean` | public |
| `forceLearnAll(Player player)` | `int` | public |
| `forceForgetSpell(Player player, String spellId)` | `boolean` | public |
| `forceForgetAll(Player player)` | `int` | public |
| `isStarterSpell(String spellId)` | `boolean` | public |
| `createSpellTome(String spellId)` | `ItemStack` | public |
| `isSpellTome(ItemStack item)` | `boolean` | public |
| `getTomeSpellId(ItemStack item)` | `String` | public |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `onTomeUse(PlayerInteractEvent event)` | `void` | public |
| `onLootGenerate(LootGenerateEvent event)` | `void` | public |
| `onMobDeath(EntityDeathEvent event)` | `void` | public |
| `onFishing(PlayerFishEvent event)` | `void` | public |
| `onMine(BlockBreakEvent event)` | `void` | public |
| `onExplore(PlayerMoveEvent event)` | `void` | public |
| `passesDiscoveryRoll(Player player, double baseChance)` | `boolean` | private |
| `choosePlayerWeightedSpell(Player player, Set<String> schools, SpellTier maxTier, boolean allowUltimate)` | `SpellData` | private |
| `chooseWeightedSpell(Set<String> schools, SpellTier maxTier, boolean allowUltimate)` | `SpellData` | private |
| `weightedPick(List<SpellData> spells)` | `SpellData` | private |
| `profileForLootTable(String key)` | `LootProfile` | private |
| `profileForMob(EntityType type)` | `MobProfile` | private |
| `root(Player player)` | `String` | private |
| `save()` | `void` | private |
| `containsIgnoreCase(List<String> list, String value)` | `boolean` | private |
| `isCustomBoss(Set<String> tags, boolean metadataBoss)` | `boolean` | private |
| `set(String... values)` | `Set<String>` | private |
| `getTierColor(SpellData spell)` | `String` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ExpSystem.SkillToggleManager` |
| `ExpSystem.SkillType` |
| `ExpSystem.SkillXPManager` |
| `MagicItems.SpellData.SpellTier` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
