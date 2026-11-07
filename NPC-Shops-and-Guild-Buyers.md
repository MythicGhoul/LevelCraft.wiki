# NPC Shops, Guild Buyers and In-game Editors

*[Economy](Home) · [All articles](All-Pages)*

> **Source of truth:** `NPCSystems/* / VillageTrade.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The NPC trading system provides managed villager characters that can act as shopkeepers, Guild Loot buyers, quest NPCs and dialogue-only characters depending on their configured `VillagerNPCType`.

## Supported NPC concepts

- Weapon, armor and tool shops with rarity-tier/category navigation and pricing multipliers.
- Magic shops for spells, wands, tomes and soul-related items.
- General/farmer/fisherman style flat shops, with individually edited stock.
- Guild Exchange NPCs that buy LevelCraft loot, optionally with stack/bulk sell matching.
- Price-per-item and category configuration; quantity-selection purchasing can be supported in shop GUIs.
- Persistent villager spawn location and appearance settings; NPCs may turn towards players.
- NPC creation, editing, moving, teleporting, removal and config reload through admin controls.
- Admin editor copies real `ItemStack` data, so external/plugin custom items can survive if their persistent metadata is preserved.

## Shipped NPC config

The uploaded `VillageTrade.yml` contains the following **current** values. It is much shorter than some earlier server configuration exports, so do not assume every earlier town NPC is stored here.

| Path | Value |
| --- | --- |
| Settings.Default-Shop-Title | %npc% |
| Settings.Default-Shop-Layout | RARITY |
| Settings.Default-Guild-Buyer-Title | Guild Exchange - %npc% |
| Settings.Default-Farewell | Happy adventuring, %player%! |
| Settings.Default-Quest-Farewell | Happy adventuring, %player%! |
| Settings.Look-At-Players.Enabled | Yes |
| Settings.Look-At-Players.Range | 8.0 |
| Settings.Look-At-Players.Update-Ticks | 4 |
| Settings.Purchase-Sound | ENTITY_EXPERIENCE_ORB_PICKUP |
| Settings.Denied-Sound | ENTITY_VILLAGER_NO |
| Settings.Open-Sound | ENTITY_VILLAGER_TRADE |

## Commands and hooks

`/lc admin villager ...` opens the NPC creation/edit/navigation flow. Relevant classes include `VillagerShopManager`, `GeneratedShopManager`, `VillagerShopGUI`, `GuildLootBuyerGUI`, `VillagerEditorGUI`, `VillageTradeConfig` and `MythicEnchantShopHook`.

[Guild loot catalogue](Guild-Loot-Items) · [Admin commands](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
