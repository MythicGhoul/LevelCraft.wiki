# Vanilla and Shrine Structure Loot Conversion

*[World](Home) · [All articles](All-Pages)*

> **Source of truth:** `Structures/StructureLootConverter.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

LevelCraft can examine equipment generated in loot containers and convert eligible items into LevelCraft rarity/Power-Level variants. The converter avoids indiscriminately overwriting existing custom PDC payloads.

## Configuration

| Setting | Default |
| --- | --- |
| Enabled | Yes |
| Include-Vanilla-Structures | Yes |
| Include-Shrines | Yes |
| Include-Plugin-Generated | No |
| Include-Custom-Loot-Tables | No |
| Conversion-Chance | 1.0 |
| Skip-Persistent-Data-Items | Yes |
| Skip-Named-Items | Yes |
| Skip-Lore-Items | Yes |
| Skip-Custom-Model-Items | Yes |
| Skip-Attribute-Items | Yes |
| Excluded-Materials | List of 0 items: None |
| Excluded-Loot-Tables | List of 0 items: None |
| Structure-Source-Name | Ancient Structure |
| Shrine-Source-Name | Ancient Shrine |
| Default-Tier | 1 |
| Table-Tiers.chests/simple_dungeon | 1 |
| Table-Tiers.chests/abandoned_mineshaft | 1 |
| Table-Tiers.chests/village/village_weaponsmith | 2 |
| Table-Tiers.chests/ruined_portal | 2 |
| Table-Tiers.chests/pillager_outpost | 2 |
| Table-Tiers.chests/shipwreck_supply | 1 |
| Table-Tiers.chests/shipwreck_treasure | 3 |
| Table-Tiers.chests/desert_pyramid | 3 |
| Table-Tiers.chests/jungle_temple | 3 |
| Table-Tiers.chests/buried_treasure | 3 |
| Table-Tiers.chests/stronghold_corridor | 3 |
| Table-Tiers.chests/stronghold_library | 4 |
| Table-Tiers.chests/nether_bridge | 4 |
| Table-Tiers.chests/woodland_mansion | 4 |
| Table-Tiers.chests/bastion_bridge | 4 |
| Table-Tiers.chests/bastion_treasure | 5 |
| Table-Tiers.chests/ancient_city | 5 |
| Table-Tiers.chests/end_city_treasure | 5 |
| Rarity-Weights.1.COMMON | 55 |
| Rarity-Weights.1.UNCOMMON | 35 |
| Rarity-Weights.1.RARE | 10 |
| Rarity-Weights.1.EPIC | 0 |
| Rarity-Weights.1.LEGENDARY | 0 |
| Rarity-Weights.1.MASTERCRAFT | 0 |
| Rarity-Weights.2.COMMON | 20 |
| Rarity-Weights.2.UNCOMMON | 45 |
| Rarity-Weights.2.RARE | 28 |
| Rarity-Weights.2.EPIC | 7 |
| Rarity-Weights.2.LEGENDARY | 0 |
| Rarity-Weights.2.MASTERCRAFT | 0 |
| Rarity-Weights.3.COMMON | 0 |
| Rarity-Weights.3.UNCOMMON | 10 |
| Rarity-Weights.3.RARE | 50 |
| Rarity-Weights.3.EPIC | 30 |
| Rarity-Weights.3.LEGENDARY | 10 |
| Rarity-Weights.3.MASTERCRAFT | 0 |
| Rarity-Weights.4.COMMON | 0 |
| Rarity-Weights.4.UNCOMMON | 0 |
| Rarity-Weights.4.RARE | 15 |
| Rarity-Weights.4.EPIC | 50 |
| Rarity-Weights.4.LEGENDARY | 30 |
| Rarity-Weights.4.MASTERCRAFT | 5 |
| Rarity-Weights.5.COMMON | 0 |
| Rarity-Weights.5.UNCOMMON | 0 |
| Rarity-Weights.5.RARE | 0 |
| Rarity-Weights.5.EPIC | 20 |
| Rarity-Weights.5.LEGENDARY | 55 |
| Rarity-Weights.5.MASTERCRAFT | 25 |

## Technical considerations

- Natural dungeon, ruin, stronghold and other loot generation can happen through Bukkit `LootGenerateEvent` or custom shrine chest population.
- `Structures/StructureLootConverter.java` handles conversion logic, while `ShrineLootManager.java` handles custom shrine rewards.
- Existing plugin custom items or external custom model data should be preserved/filtered, not stripped by a blanket replacement.

[Shrines](Shrines-and-Ruins) · [Rarities](Equipment-Rarities)

---

[← Wiki home](Home) · [All pages](All-Pages)
