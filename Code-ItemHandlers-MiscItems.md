# MiscItems — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/MiscItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/ItemHandlers/MiscItems.java` · **Package:** `ItemHandlers` · **Lines:** 1911.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Bukkit event listeners

| Method | Bukkit event |
| --- | --- |
| `onDrownDamage` | `EntityDamageEvent` |
| `onPlayerDropItem` | `PlayerDropItemEvent` |
| `onArmedGrenadePickup` | `EntityPickupItemEvent` |
| `onRelicUse` | `PlayerInteractEvent` |
| `onFatalDamage` | `EntityDamageEvent` |
| `onGuardianTotemDamage` | `EntityDamageByEntityEvent` |
| `onBlockBreak` | `BlockBreakEvent` |
| `onMobDeathFortuneCoin` | `EntityDeathEvent` |

## Configuration paths read directly

| Path |
| --- |
| `Misc-Items.Mana-Crystal.Restore-Amount` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `key(String name)` | `NamespacedKey` | private |
| `createScubaHelmet()` | `ItemStack` | public |
| `createVolatileGrenade()` | `ItemStack` | public |
| `createRecallStone()` | `ItemStack` | public |
| `createSoulLantern()` | `ItemStack` | public |
| `createVerdantCharm()` | `ItemStack` | public |
| `createVerdantCharm(int tier)` | `ItemStack` | public |
| `createMinersLuckyCharm()` | `ItemStack` | public |
| `createMinersLuckyCharm(int tier)` | `ItemStack` | public |
| `createWindstepFeather()` | `ItemStack` | public |
| `createVoidPearl()` | `ItemStack` | public |
| `createBloodPactCharm()` | `ItemStack` | public |
| `createGuardianTotem()` | `ItemStack` | public |
| `createAbyssalCompass()` | `ItemStack` | public |
| `createCoinMagnet()` | `ItemStack` | public |
| `createCoinMagnet(int tier)` | `ItemStack` | public |
| `createBerserkerRune()` | `ItemStack` | public |
| `createFrostCore()` | `ItemStack` | public |
| `createPhoenixFeather()` | `ItemStack` | public |
| `createManaCrystal()` | `ItemStack` | public |
| `createCorruptionLens()` | `ItemStack` | public |
| `createFortuneCoin()` | `ItemStack` | public |
| `createFortuneCoin(int tier)` | `ItemStack` | public |
| `createInfernoCore()` | `ItemStack` | public |
| `createAngelwingCharm()` | `ItemStack` | public |
| `createAllMiscItems()` | `List<ItemStack>` | public |
| `createMiscItemById(String id)` | `ItemStack` | public |
| `createMiscItem(Material material, String name, List<String> lore, String itemKey, boolean unique)` | `ItemStack` | private |
| `onDrownDamage(EntityDamageEvent event)` | `void` | public |
| `onPlayerDropItem(PlayerDropItemEvent event)` | `void` | public |
| `onArmedGrenadePickup(EntityPickupItemEvent event)` | `void` | public |
| `run()` | `void` | public |
| `onRelicUse(PlayerInteractEvent event)` | `void` | public |
| `useRecallStone(Player player)` | `void` | private |
| `useSoulLantern(Player player)` | `void` | private |
| `useWindstepFeather(Player player)` | `void` | private |
| `useVoidPearl(Player player)` | `void` | private |
| `useAbyssalCompass(Player player, ItemStack compass)` | `void` | private |
| `useBerserkerRune(Player player)` | `void` | private |
| `useFrostCore(Player player)` | `void` | private |
| `useManaCrystal(Player player)` | `void` | private |
| `useCorruptionLens(Player player)` | `void` | private |
| `useInfernoCore(Player player)` | `void` | private |
| `onFatalDamage(EntityDamageEvent event)` | `void` | public |
| `isFireDamage(EntityDamageEvent.DamageCause cause)` | `boolean` | private |
| `onGuardianTotemDamage(EntityDamageByEntityEvent event)` | `void` | public |
| `getGuardianTotemLore(int charges)` | `List<String>` | private |
| `getGuardianCharges(ItemStack item)` | `int` | private |
| `setGuardianCharges(ItemStack item, int charges)` | `void` | private |
| `onBlockBreak(BlockBreakEvent event)` | `void` | public |
| `handleVerdantCharm(BlockBreakEvent event)` | `void` | private |
| `handleMinersLuckyCharm(BlockBreakEvent event)` | `void` | private |
| `isSupportedCrop(Material material)` | `boolean` | private |
| `getSeedForCrop(Material material)` | `Material` | private |
| `isOre(Material material)` | `boolean` | private |
| `startCoinMagnetTask()` | `void` | private |
| `run()` | `void` | public |
| `handleCoinMagnet(Player player)` | `void` | private |
| `isCoinBag(ItemStack item)` | `boolean` | private |
| `onMobDeathFortuneCoin(EntityDeathEvent event)` | `void` | public |
| `boostCoinBagValue(ItemStack item, double multiplier)` | `boolean` | private |
| `isOnCooldown(Player player, String id, int seconds)` | `boolean` | private |
| `isCustomItem(ItemStack item, String id)` | `boolean` | private |
| `getHighestTier(Player player, String itemId)` | `int` | private |
| `getFortuneCoinTier(Player player)` | `int` | public |
| `getHighestTierStatic(Player player, String itemId)` | `int` | private |
| `getTier(ItemStack item)` | `int` | private |
| `setTier(ItemStack item, int tier)` | `void` | private |
| `clampTier(int tier)` | `int` | private |
| `getRomanTier(int tier)` | `String` | private |
| `getTierColour(int tier)` | `String` | private |
| `getVerdantChance(int tier)` | `int` | private |
| `getMinerChance(int tier)` | `int` | private |
| `getFortuneCoinChance(int tier)` | `int` | private |
| `getFortuneCoinBoostPercent(int tier)` | `int` | private |
| `getFortuneCoinMultiplier(int tier)` | `double` | private |
| `getCoinMagnetRange(int tier)` | `int` | private |
| `consumeMainHandItem(Player player)` | `void` | private |
| `removeOneFromInventory(Player player, String itemId)` | `boolean` | private |
| `removeOneMaterial(Player player, Material material)` | `boolean` | private |
| `findFirstItemSlot(Player player, String itemId)` | `int` | private |
| `findNearestSpecialEnemy(Player player, double radius)` | `LivingEntity` | private |
| `isSpecialEnemy(Entity entity)` | `boolean` | private |
| `findNearestCorruptionCore(Player player)` | `CorruptionCoreTarget` | private |
| `getCorruptionManager()` | `Object` | private |
| `callBoolean(Object object, String method, boolean fallback)` | `boolean` | private |
| `callInt(Object object, String method, int fallback)` | `int` | private |
| `callString(Object object, String method, String fallback)` | `String` | private |
| `callLocation(Object object, String method)` | `Location` | private |
| `findSafeTeleportLocation(Location target, Player player)` | `Location` | private |
| `findSafeNearby(Location origin, Player player)` | `Location` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ManaSystem.ManaManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
