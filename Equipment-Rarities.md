# Item Rarity, Bonuses and Sources

*[Equipment](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/Rarity.java / SocketManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Weapons, armor, tools, shields, bows, tridents, maces, elytra and fishing rods can receive LevelCraft rarity metadata. **VoidTouched** is corruption-exclusive and not part of ordinary rarity rolls.

| ID | Display name | Damage bonus | Armor bonus | Gem sockets |
| --- | --- | --- | --- | --- |
| COMMON | Common | +1 | +4 | 0 |
| UNCOMMON | Uncommon | +2 | +6 | 1 |
| RARE | Rare | +4 | +9 | 2 |
| EPIC | Epic | +7 | +13 | 3 |
| LEGENDARY | Legendary | +11 | +18 | 4 |
| MASTERCRAFT | Mastercraft | +16 | +25 | 5 |
| VOIDTOUCHED | VoidTouched | +35 | +35 | 5 |

## How rarity is assigned

The source contains listeners for crafted items, mob drops, villager trades and structure loot conversion, with rarity application delegated to `RarityApplier`, `RarityManager`, `RarityChances` and `NaturalLootRarityListener`. The code may preserve existing custom items/metadata instead of converting them.

## Why Power Level matters

Rarity adds damage and defense statistics, while item **Power Level** can reduce effective damage if your Total Level is too low. These mechanics are distinct. See [Power Level](Item-Power-Level).

## Forge and sockets

Item tier determines gem socket capacity (0–5). The upgrade forge uses specific tier cores and requires Smithing 10.

[Gem catalogue](Gems-and-Sockets) · [Upgrade Forge](Upgrade-Forge) · [Structure loot conversion](Structure-Loot)

---

[← Wiki home](Home) · [All pages](All-Pages)
