# TradeSystem — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/Trading/TradeSystem.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/Trading/TradeSystem.java` · **Package:** `Trading` · **Lines:** 769.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onInventoryClick` | `InventoryClickEvent` |
| `onDrag` | `InventoryDragEvent` |
| `onClose` | `InventoryCloseEvent` |
| `onQuit` | `PlayerQuitEvent` |
| `onDeath` | `PlayerDeathEvent` |
| `onGameMode` | `PlayerGameModeChangeEvent` |
| `onJoin` | `PlayerJoinEvent` |

## Named constants and default expressions

| Constant | Java type | Expression |
| --- | --- | --- |
| `PREFIX` | `String` | `ChatColor.DARK_GRAY + "[" + ChatColor.GOLD + "LC Trade" + ChatColor.DARK_GRAY + "] " + ChatColor.RESET` |
| `SIZE` | `int` | `54` |
| `OWN` | `int[]` | `{0, 1, 2, 3, 9, 10, 11, 12, 18, 19, 20, 21, 27, 28, 29, 30}` |
| `OTHER` | `int[]` | `{5, 6, 7, 8, 14, 15, 16, 17, 23, 24, 25, 26, 32, 33, 34, 35}` |
| `ACCEPT` | `int` | `46` |
| `CANCEL` | `int` | `49` |
| `OTHER_STATUS` | `int` | `52` |
| `INVITE_TICKS` | `long` | `20L * 60L` |
| `SPAM_COOLDOWN_MS` | `long` | `3_000L` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `onCommand(CommandSender sender, Command command, String label, String[] args)` | `boolean` | public |
| `request(Player sender, String name)` | `void` | private |
| `isSendingInvite(UUID uuid)` | `boolean` | private |
| `acceptInvite(Player target, String[] args)` | `void` | private |
| `matchesOptionalSender(String[] args, Invite invitation)` | `boolean` | private |
| `denyInvite(Player target, String[] args)` | `void` | private |
| `cancelByCommand(Player player)` | `void` | private |
| `canTrade(Player player)` | `boolean` | private |
| `getInventory()` | `Inventory` | public |
| `gui(UUID id)` | `Inventory` | private |
| `other(UUID id)` | `UUID` | private |
| `accepted(UUID id)` | `boolean` | private |
| `setAccepted(UUID id, boolean accept)` | `void` | private |
| `button(Material material, String label, String... lore)` | `ItemStack` | private |
| `render(Session session)` | `void` | private |
| `paint(Session session, UUID owner)` | `void` | private |
| `isOwnSlot(int slot)` | `boolean` | private |
| `isOtherSlot(int slot)` | `boolean` | private |
| `isItem(ItemStack stack)` | `boolean` | private |
| `onInventoryClick(InventoryClickEvent event)` | `void` | public |
| `onDrag(InventoryDragEvent event)` | `void` | public |
| `resetReadiness(Session session)` | `void` | private |
| `startCountdown(Session session)` | `void` | private |
| `viewing(Player player, Inventory expected)` | `boolean` | private |
| `stopCountdown(Session session)` | `void` | private |
| `offered(Inventory gui)` | `List<ItemStack>` | private |
| `clearOwn(Inventory gui)` | `void` | private |
| `finish(Session session)` | `void` | private |
| `abort(Session session, String reason, UUID forceMailbox)` | `void` | private |
| `refund(UUID owner, List<ItemStack> items, UUID forceMailbox)` | `void` | private |
| `onClose(InventoryCloseEvent event)` | `void` | public |
| `onQuit(PlayerQuitEvent event)` | `void` | public |
| `onDeath(PlayerDeathEvent event)` | `void` | public |
| `onGameMode(PlayerGameModeChangeEvent event)` | `void` | public |
| `onJoin(PlayerJoinEvent event)` | `void` | public |
| `shutdown()` | `void` | public |
| `loadMailbox()` | `void` | private |
| `saveMailbox()` | `boolean` | private |
| `queueExchange(UUID first, List<ItemStack> firstIncoming, UUID second, List<ItemStack> secondIncoming)` | `boolean` | private |
| `copyList(List<ItemStack> source)` | `List<ItemStack>` | private |
| `queueMail(UUID owner, List<ItemStack> items)` | `boolean` | private |
| `collect(Player player, boolean verbose)` | `void` | private |
| `onTabComplete(CommandSender sender, Command command, String alias, String[] args)` | `List<String>` | public |
| `msg(Player player, String message)` | `void` | private |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
