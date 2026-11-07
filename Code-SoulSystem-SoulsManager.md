# SoulsManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/SoulSystem/SoulsManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/SoulSystem/SoulsManager.java` · **Package:** `SoulSystem` · **Lines:** 616.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onJoin` | `PlayerJoinEvent` |
| `onQuit` | `PlayerQuitEvent` |
| `onActivityMove` | `PlayerMoveEvent` |
| `onActivityBreak` | `BlockBreakEvent` |
| `onActivityPlace` | `BlockPlaceEvent` |
| `onActivityInteract` | `PlayerInteractEvent` |
| `onActivityInventoryClick` | `InventoryClickEvent` |
| `onActivityHeld` | `PlayerItemHeldEvent` |
| `onActivitySwap` | `PlayerSwapHandItemsEvent` |
| `onActivityDrop` | `PlayerDropItemEvent` |
| `onActivitySneak` | `PlayerToggleSneakEvent` |
| `onActivitySprint` | `PlayerToggleSprintEvent` |
| `onActivityCommand` | `PlayerCommandPreprocessEvent` |
| `onActivityChat` | `AsyncPlayerChatEvent` |
| `onActivityDamage` | `EntityDamageByEntityEvent` |
| `onUsePurifiedSoul` | `PlayerInteractEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `PLAYTIME_PROGRESS_KEY` | `String` | `"Soul-Playtime-Minutes"` |
| `SOUL_RECIPE_CUSTOM_KEY` | `String` | `"purified_soul_from_fragments_custom"` |
| `SOUL_RECIPE_FALLBACK_KEY` | `String` | `"purified_soul_from_fragments_fallback"` |
| `OLD_SOUL_RECIPE_KEY` | `String` | `"purified_soul_from_fragments"` |

## Configuration paths read directly

| Path |
| --- |
| `Souls.Soul-Fragments.Crafting.Enabled` |
| `Resource-Pack.Enabled` |
| `Souls.Playtime-Rewards.Enabled` |
| `Souls.Playtime-Rewards.Check-Interval-Seconds` |
| `Souls.Playtime-Rewards.Count-Spectators` |
| `Souls.Playtime-Rewards.Notify` |
| `Souls.Playtime-Rewards.Anti-AFK.Enabled` |
| `Souls.Playtime-Rewards.Anti-AFK.AFK-After-Minutes` |
| `Souls.Playtime-Rewards.Anti-AFK.Notify-When-AFK` |
| `Souls.Playtime-Rewards.Anti-AFK.Count-Movement-As-Activity` |
| `Souls.Playtime-Rewards.Anti-AFK.Ignore-Liquid-Movement` |
| `Souls.Playtime-Rewards.Hours-Per-Soul` |
| `Souls.Starting` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `registerSoulCraftingRecipe()` | `void` | public |
| `unregisterSoulCraftingRecipes()` | `void` | private |
| `registerSoulCraftingRecipeFor(boolean resourcePackEnabled, String recipeKeyName)` | `void` | private |
| `startPlaytimeSoulTask()` | `void` | private |
| `handlePlaytimeSoulProgress(Player player, int minutesToAdd)` | `void` | private |
| `givePurifiedSoulItems(Player player, int amount)` | `void` | private |
| `plural(int amount, String single, String plural)` | `String` | private |
| `isAfkForSoulPlaytime(Player player)` | `boolean` | private |
| `notifyAfkBlocked(Player player, long now)` | `void` | private |
| `markActive(Player player)` | `void` | private |
| `shouldCountMovementAsActivity()` | `boolean` | private |
| `shouldIgnoreLiquidMovement()` | `boolean` | private |
| `isLiquidMovement(Player player, Location from, Location to)` | `boolean` | private |
| `isLiquidLocation(Location location)` | `boolean` | private |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `onActivityMove(PlayerMoveEvent event)` | `void` | public |
| `onActivityBreak(BlockBreakEvent event)` | `void` | public |
| `onActivityPlace(BlockPlaceEvent event)` | `void` | public |
| `onActivityInteract(PlayerInteractEvent event)` | `void` | public |
| `onActivityInventoryClick(InventoryClickEvent event)` | `void` | public |
| `onActivityHeld(PlayerItemHeldEvent event)` | `void` | public |
| `onActivitySwap(PlayerSwapHandItemsEvent event)` | `void` | public |
| `onActivityDrop(PlayerDropItemEvent event)` | `void` | public |
| `onActivitySneak(PlayerToggleSneakEvent event)` | `void` | public |
| `onActivitySprint(PlayerToggleSprintEvent event)` | `void` | public |
| `onActivityCommand(PlayerCommandPreprocessEvent event)` | `void` | public |
| `onActivityChat(AsyncPlayerChatEvent event)` | `void` | public |
| `onActivityDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `getPlaytimeSoulRequiredMinutes()` | `int` | public |
| `getPlaytimeSoulProgress(Player player)` | `int` | public |
| `getPlaytimeSoulRemainingMinutes(Player player)` | `int` | public |
| `setPlaytimeSoulProgress(Player player, int minutes)` | `void` | public |
| `onUsePurifiedSoul(PlayerInteractEvent event)` | `void` | public |
| `createSoulItem(SoulType type)` | `ItemStack` | public |
| `createSoulItem(SoulType type, boolean resourcePackEnabled)` | `ItemStack` | private |
| `isPurifiedSoul(ItemStack item)` | `boolean` | private |
| `getSouls(Player p)` | `int` | public |
| `setSouls(Player p, int amount)` | `void` | public |
| `addSouls(Player p, int amount)` | `void` | public |
| `removeSoul(Player p)` | `boolean` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `PrestigeSystem.PrestigeManager` |
| `Utils.StatsConfig` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
