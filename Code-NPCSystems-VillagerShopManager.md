# VillagerShopManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/VillagerShopManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/VillagerShopManager.java` · **Package:** `NPCSystems` · **Lines:** 907.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `NPC_PDC_KEY` | `String` | `"lc_shop_npc_id"` |

## Configuration paths read directly

| Path |
| --- |
| `Settings.Look-At-Players.Update-Ticks` |
| `Settings.Default-Shop-Title` |
| `Settings.Default-Shop-Layout` |
| `Settings.Default-Guild-Buyer-Title` |
| `Settings.Default-Farewell` |
| `Settings.Default-Quest-Farewell` |
| `NPCs` |
| `Settings.Look-At-Players.Enabled` |
| `Settings.Look-At-Players.Range` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `getAdminGUI()` | `VillagerAdminGUI` | public |
| `getEditorGUI()` | `VillagerEditorGUI` | public |
| `getShopGUI()` | `VillagerShopGUI` | public |
| `getShopSellGUI()` | `VillagerShopSellGUI` | public |
| `getShopBuyEditorGUI()` | `VillagerShopBuyEditorGUI` | public |
| `getShopEditorGUI()` | `VillagerShopEditorGUI` | public |
| `getGeneratedShopManager()` | `GeneratedShopManager` | public |
| `getGuildBuyerGUI()` | `GuildLootBuyerGUI` | public |
| `getGuildBuyerEditorGUI()` | `GuildLootBuyerEditorGUI` | public |
| `getNpcKey()` | `NamespacedKey` | public |
| `getNpc(String id)` | `VillagerShopNPC` | public |
| `getNpc(Villager villager)` | `VillagerShopNPC` | public |
| `isManaged(Villager villager)` | `boolean` | public |
| `getNpcIds()` | `List<String>` | public |
| `createNpc(Player creator, String requestedId)` | `VillagerShopNPC` | public |
| `deleteNpc(String id)` | `boolean` | public |
| `moveNpc(VillagerShopNPC npc, Location location)` | `void` | public |
| `respawnNpc(VillagerShopNPC npc)` | `Villager` | public |
| `applyNpc(VillagerShopNPC npc)` | `Villager` | public |
| `getEntity(VillagerShopNPC npc)` | `Villager` | public |
| `handleChunkVillager(Villager villager)` | `void` | public |
| `saveNpc(VillagerShopNPC npc)` | `void` | public |
| `sendFarewell(Player player, VillagerShopNPC npc)` | `void` | public |
| `sendDialog(Player player, VillagerShopNPC npc)` | `void` | public |
| `saveAll()` | `void` | public |
| `shutdown()` | `void` | public |
| `reload()` | `void` | public |
| `handleAdminCommand(CommandSender sender, String[] args)` | `boolean` | public |
| `refreshMapMarkers()` | `void` | private |
| `loadAll()` | `void` | private |
| `spawnOrRestore(VillagerShopNPC npc)` | `Villager` | private |
| `spawnFreshNpc(VillagerShopNPC npc)` | `Villager` | private |
| `spawnAllRuntimeNpcs()` | `void` | private |
| `despawnAllRuntimeNpcs()` | `void` | private |
| `ensureHomeChunkLoaded(VillagerShopNPC npc)` | `void` | private |
| `applyEntitySettings(VillagerShopNPC npc, Villager villager)` | `void` | private |
| `cleanupUnknownManagedEntities()` | `void` | private |
| `removeAllEntitiesForNpc(String id)` | `void` | private |
| `anchorLoadedNpcs()` | `void` | private |
| `updateNpcLooks()` | `void` | private |
| `parseNpcType(String value)` | `VillagerNPCType` | private |
| `parseProfession(String value)` | `Villager.Profession` | private |
| `parseType(String value)` | `Villager.Type` | private |
| `nextGeneratedId()` | `String` | private |
| `normalizeId(String input)` | `String` | private |
| `colour(String input)` | `String` | public |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `EconomyHandlers.GuildLootManager` |
| `EconomyHandlers.GuildLootRarity` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
