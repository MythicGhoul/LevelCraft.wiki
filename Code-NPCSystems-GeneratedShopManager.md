# GeneratedShopManager — Java Source Reference

*[Developer](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/NPCSystems/GeneratedShopManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Java source:** `src/NPCSystems/GeneratedShopManager.java` · **Package:** `NPCSystems` · **Lines:** 543.

This is a navigable **code-facing reference**, derived from declarations in the uploaded source. It is not the proprietary class source itself. Public/private method listings describe API signatures, not guaranteed plugin-command endpoints.

## Persistent data keys

| PDC key |
| --- |
| `scythe` |
| `scythe_model` |

## Declared methods

| Method signature | Return/type | Visibility |
| --- | --- | --- |
| `layoutFor(VillagerShopType type)` | `VillagerShopLayout` | public |
| `populate(VillagerShopNPC npc, boolean overwrite)` | `int` | public |
| `createWeapons()` | `List<GeneratedOffer>` | private |
| `createArmor()` | `List<GeneratedOffer>` | private |
| `createTools()` | `List<GeneratedOffer>` | private |
| `createSocketGems()` | `List<GeneratedOffer>` | private |
| `createMagic()` | `List<GeneratedOffer>` | private |
| `createEnchantments()` | `List<GeneratedOffer>` | private |
| `createMythicEnchantments()` | `List<GeneratedOffer>` | private |
| `createMisc()` | `List<GeneratedOffer>` | private |
| `addMisc(List<GeneratedOffer> offers, Supplier<ItemStack> supplier, double price)` | `void` | private |
| `addGear(List<GeneratedOffer> offers, String category, Material material, Rarity rarity, double price)` | `void` | private |
| `addMaterialFamily(List<GeneratedOffer> offers, String category, String itemSuffix, Rarity rarity, double basePrice, List<String> materialTiers)` | `void` | private |
| `addMaterialGear(List<GeneratedOffer> offers, String category, String materialTier, String itemSuffix, Rarity rarity, double basePrice)` | `void` | private |
| `addSpearFamily(List<GeneratedOffer> offers, String category, Rarity rarity, double basePrice)` | `void` | private |
| `weaponToolMaterials()` | `List<String>` | private |
| `armorMaterials()` | `List<String>` | private |
| `materialPriceMultiplier(String materialTier)` | `double` | private |
| `applyMaterialDisplayName(ItemStack item, String materialTier, String itemSuffix)` | `void` | private |
| `pretty(String raw)` | `String` | private |
| `createScythe(Rarity rarity)` | `ItemStack` | private |
| `scytheModel(Rarity rarity)` | `int` | private |
| `spellCategory(SpellData spell)` | `String` | private |
| `spellBasePrice(SpellData spell)` | `double` | private |
| `enchantmentCategory(String key, int maxLevel)` | `String` | private |
| `enchantmentKey(Enchantment enchantment)` | `String` | private |
| `enchantmentBase(String category)` | `double` | private |
| `mythicEnchantBase(String category)` | `double` | private |
| `isMythicEnchantAvailable()` | `boolean` | public |
| `getMythicEnchantBookRarity(ItemStack item)` | `String` | public |
| `rarityBase(Rarity rarity)` | `double` | private |
| `saleRarities()` | `List<Rarity>` | private |
| `firstFree(Map<Integer, VillagerShopEntry> page)` | `int` | private |
| `roundPrice(double value)` | `double` | private |

## Internal dependencies (import declarations)

| Imported source class |
| --- |
| `ItemHandlers.MiscItems` |
| `ItemHandlers.Rarity` |
| `ItemHandlers.RarityApplier` |
| `MagicItems.SpellData` |
| `MagicItems.SpellDiscoveryManager` |
| `MagicItems.SpellRegistry` |
| `MagicItems.WandManager` |
| `SocketSystem.GemType` |
| `SocketSystem.SocketManager` |
| `me.Ghoul.LevelCraft.Main` |


[Complete Java class index](Java-Source-Index) · [All documentation](All-Pages)

---

[← Wiki home](Home) · [All pages](All-Pages)
