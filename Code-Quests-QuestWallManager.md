# QuestWallManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Quests/QuestWallManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Quests/QuestWallManager.java` · **Package:** `Quests` · **Lines:** 883.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onInteract` | `PlayerInteractEvent` |
| `onSignEdit` | `SignChangeEvent` |
| `onBreak` | `BlockBreakEvent` |
| `onEntityExplosion` | `EntityExplodeEvent` |
| `onBlockExplosion` | `BlockExplodeEvent` |
| `onQuit` | `PlayerQuitEvent` |
| `onWorldChange` | `PlayerChangedWorldEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `WIDTH` | `int` | `4` |
| `HEIGHT` | `int` | `3` |
| `QUEST_SLOTS` | `int` | `10` |
| `PREVIOUS_SLOT` | `int` | `10` |
| `NEXT_SLOT` | `int` | `11` |
| `CONFIRM_MILLIS` | `long` | `12_000L` |
| `RESEND_MILLIS` | `long` | `10_000L` |
| `VIEW_DISTANCE_SQUARED` | `double` | `18.0 * 18.0` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `shutdown()` | `void` | public |
| `reload()` | `void` | public |
| `load()` | `void` | private |
| `save()` | `void` | private |
| `onCommand(CommandSender sender, Command command, String label, String[] args)` | `boolean` | public |
| `onTabComplete(CommandSender sender, Command command, String alias, String[] args)` | `List<String>` | public |
| `matches(List<String> values, String token)` | `List<String>` | private |
| `onInteract(PlayerInteractEvent event)` | `void` | public |
| `finishSelection(Player player, Selection selection, Block bottomRight)` | `void` | private |
| `interactQuest(Player player, Board board, Quest quest)` | `void` | private |
| `onSignEdit(SignChangeEvent event)` | `void` | public |
| `onBreak(BlockBreakEvent event)` | `void` | public |
| `onEntityExplosion(EntityExplodeEvent event)` | `void` | public |
| `onBlockExplosion(BlockExplodeEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `onWorldChange(PlayerChangedWorldEvent event)` | `void` | public |
| `refreshOnline()` | `void` | private |
| `forceRefresh(Player player)` | `void` | private |
| `render(Player player, Board board, boolean force)` | `void` | private |
| `makeLines(Player player, Board board, WallView view, int slot, int maxPage, List<QuestLine> lines, List<Quest> steps)` | `String[]` | private |
| `describeLine(Player player, QuestLine line, QuestTier rank, Section stepSection)` | `void` | private |
| `strip(String text)` | `String` | private |
| `lineSignName(QuestLine line, QuestTier rank)` | `String` | private |
| `isLineMenu(Section section)` | `boolean` | private |
| `isStepMenu(Section section)` | `boolean` | private |
| `backSection(Section section)` | `Section` | private |
| `listingLines(WallView view)` | `List<QuestLine>` | private |
| `listingSteps(WallView view)` | `List<Quest>` | private |
| `stepsFor(boolean promotion, QuestTier rank, String lineId)` | `List<Quest>` | private |
| `playerRank(Player player)` | `String` | private |
| `countNormalQuests(QuestTier tier)` | `int` | private |
| `countPromotionQuests(QuestTier target)` | `int` | private |
| `shorten(String value, int max)` | `String` | private |
| `sendVirtualSign(Player player, Block block, String[] lines)` | `void` | private |
| `clearDisplay(Player player)` | `void` | private |
| `clearBoard(Player player, Board board)` | `void` | private |
| `resetBaseText(Board board, boolean blank)` | `void` | private |
| `rebuildListings()` | `void` | private |
| `indexLines(QuestTier rank, boolean promotion, List<Quest> questsForRank, Map<QuestTier, List<QuestLine>> destination, Comparator<QuestLine> lineOrder)` | `void` | private |
| `getPromotionTargetTier(QuestLine line)` | `QuestTier` | private |
| `nextRank(QuestTier rank)` | `QuestTier` | private |
| `previousRank(QuestTier rank)` | `QuestTier` | private |
| `currentView(Player player, Board board)` | `WallView` | private |
| `initialView(Board board)` | `WallView` | private |
| `changeView(Player player, Board board, WallView view)` | `void` | private |
| `isNear(Player player, Board board)` | `boolean` | private |
| `isChunkLoaded(Location loc)` | `boolean` | private |
| `find(Block clicked)` | `Hit` | private |
| `block(Board board, int slot)` | `Block` | private |
| `cell(Block topLeft, BlockFace facing, int right, int down)` | `Block` | private |
| `rightOf(BlockFace facing)` | `BlockFace` | private |
| `isHorizontal(BlockFace face)` | `boolean` | private |
| `isWallSign(Block block)` | `boolean` | private |
| `validFilter(String filter)` | `boolean` | private |
| `normalizeFilter(String filter)` | `String` | private |
| `Selection(String id, Location topLeft, BlockFace facing)` | `record` | private |
| `Confirmation(String boardId, String questId, long expires)` | `record` | private |
| `WallView(Section section, QuestTier rank, String lineId, int page)` | `record` | private |
| `Hit(Board board, int slot)` | `record` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
