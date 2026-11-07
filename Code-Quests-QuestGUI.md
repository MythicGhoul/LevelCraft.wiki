# QuestGUI — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestGUI.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Quests/QuestGUI.java` · **Package:** `Quests` · **Lines:** 1013.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onClick` | `InventoryClickEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `MENU_TITLE` | `String` | `"Quest Menu"` |
| `QUEST_HUB_TITLE_PREFIX` | `String` | `"Questlines"` |
| `PROMOTION_HUB_TITLE_PREFIX` | `String` | `"Rank Promotions"` |
| `LINE_TITLE_PREFIX` | `String` | `"Questline"` |

## Persistent data keys

| PDC key |
| --- |
| `quest_gui_id` |
| `quest_line_gui_id` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `open(Player player)` | `void` | public |
| `openMainMenu(Player player)` | `void` | public |
| `openHub(Player player)` | `void` | public |
| `openQuestlines(Player player)` | `void` | public |
| `openNormalQuestlines(Player player)` | `void` | private |
| `openPromotions(Player player)` | `void` | public |
| `openSectionHub(Player player, boolean promotions, int requestedPage)` | `void` | private |
| `openPromotionHub(Player player)` | `void` | private |
| `getPromotionButtonSlot(QuestTier tier)` | `int` | private |
| `findPromotionLineForTier(List<QuestLine> lines, QuestTier targetTier)` | `QuestLine` | private |
| `getPromotionTargetTier(QuestLine line)` | `QuestTier` | private |
| `getNextTier(QuestTier current)` | `QuestTier` | private |
| `openLine(Player player, String lineId)` | `void` | public |
| `openLine(Player player, String lineId, int requestedPage)` | `void` | private |
| `getHubPageForTier(QuestTier tier)` | `int` | private |
| `getHubTiersForPage(int page)` | `QuestTier[]` | private |
| `getRankRowStart(int page, QuestTier tier)` | `int` | private |
| `resolveHubSlot(QuestLine line, boolean[] occupied)` | `int` | private |
| `createRankMarker(QuestTier tier, boolean promotions)` | `ItemStack` | private |
| `countLinesForTier(QuestTier tier, boolean promotions)` | `int` | private |
| `getTierMarkerMaterial(QuestTier tier)` | `Material` | private |
| `countLines(boolean promotions)` | `int` | private |
| `getHubTierOrder(QuestTier tier)` | `int` | private |
| `getHubLineOrderWithinTier(QuestLine line)` | `int` | private |
| `createLineItem(Player player, QuestLine line)` | `ItemStack` | private |
| `createLineHeader(Player player, QuestLine line)` | `ItemStack` | private |
| `createQuestItem(Player player, Quest quest)` | `ItemStack` | private |
| `onClick(InventoryClickEvent event)` | `void` | public |
| `getLineStats(Player player, QuestLine line)` | `LineStats` | private |
| `addRewardLore(List<String> lore, Quest quest)` | `void` | private |
| `getPlayerTierDisplay(Player player)` | `String` | private |
| `createProgressBar(int current, int max)` | `String` | private |
| `getString(ItemStack item, NamespacedKey key)` | `String` | private |
| `strip(String text)` | `String` | private |
| `colour(String text)` | `String` | private |
| `format(String text)` | `String` | private |
| `item(Material material, String name, String... lore)` | `ItemStack` | private |
| `pane(Material material, String name)` | `ItemStack` | private |
| `fill(Inventory inv)` | `void` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
