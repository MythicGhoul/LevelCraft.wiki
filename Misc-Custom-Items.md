# All 28 Miscellaneous Custom Items

*[Items](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/MiscItems.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The supplied `MiscItems.java` factory returns **28 unique item variants**, including tiered charms. Each page gives the item ID, vanilla base, actual trigger/effect, and its numeric chance/range where available.

| Item | Vanilla base | Function |
| --- | --- | --- |
| [Scuba Helmet](Item-scubahelmet) | LEATHER_HELMET | Prevents drowning damage when equipped; includes Respiration III. |
| [Volatile Grenade](Item-volatilegrenade) | FIRE_CHARGE | Drop to throw; explosive countdown 3 seconds; terrain griefing disabled. |
| [Recall Stone](Item-recallstone) | ECHO_SHARD | Right-click to teleport to bed spawn or world spawn; consumed on use. |
| [Soul Lantern](Item-soullantern) | SOUL_LANTERN | Right-click to reveal nearby hostile, boss and corrupted mobs; 60-second cooldown. |
| [Verdant Charm Tier 1](Item-verdantcharm1) | EMERALD | Inventory charm; chance to replant harvested crops if the seed/crop is available. |
| [Verdant Charm Tier 2](Item-verdantcharm2) | EMERALD | Inventory charm; chance to replant harvested crops if the seed/crop is available. |
| [Verdant Charm Tier 3](Item-verdantcharm3) | EMERALD | Inventory charm; chance to replant harvested crops if the seed/crop is available. |
| [Miner’s Lucky Charm Tier 1](Item-minersluckycharm1) | RAW_GOLD | Inventory charm; extra ore drops on mining without Silk Touch. |
| [Miner’s Lucky Charm Tier 2](Item-minersluckycharm2) | RAW_GOLD | Inventory charm; extra ore drops on mining without Silk Touch. |
| [Miner’s Lucky Charm Tier 3](Item-minersluckycharm3) | RAW_GOLD | Inventory charm; extra ore drops on mining without Silk Touch. |
| [Windstep Feather](Item-windstepfeather) | FEATHER | Right-click dash and brief Slow Falling; 25-second cooldown. |
| [Void Pearl](Item-voidpearl) | ENDER_PEARL | Right-click forward blink without normal pearl damage; 20-second cooldown. |
| [Blood Pact Charm](Item-bloodpactcharm) | REDSTONE | Prevents fatal damage once, grants a little health then brief Weakness; consumed on trigger. |
| [Guardian Totem](Item-guardiantotem) | TOTEM_OF_UNDYING | Totem PDC stores three charges and protective trigger behavior. |
| [Abyssal Compass](Item-abyssalcompass) | RECOVERY_COMPASS | Right-click to locate a nearby boss or corrupted enemy; 30-second cooldown. |
| [Coin Magnet Tier 1](Item-coinmagnet1) | GOLD_INGOT | Inventory relic pulls nearby LevelCraft coin bags. |
| [Coin Magnet Tier 2](Item-coinmagnet2) | GOLD_INGOT | Inventory relic pulls nearby LevelCraft coin bags. |
| [Coin Magnet Tier 3](Item-coinmagnet3) | GOLD_INGOT | Inventory relic pulls nearby LevelCraft coin bags. |
| [Berserker Rune](Item-berserkerrune) | BLAZE_POWDER | Right-click to receive Strength and Speed, followed by Weakness; 120-second cooldown. |
| [Frost Core](Item-frostcore) | HEART_OF_THE_SEA | Right-click to damage and slow/freeze nearby hostile mobs; 45-second cooldown. |
| [Phoenix Feather](Item-phoenixfeather) | FEATHER | Prevents fatal fire/lava damage once, extinguishes flames and grants brief Fire Resistance; consumed. |
| [Mana Crystal](Item-manacrystal) | LAPIS_LAZULI | Right-click to instantly restore 50 mana; consumed on use. |
| [Corruption Lens](Item-corruptionlens) | ENDER_EYE | Right-click to locate nearest active corruption core; 60-second cooldown. |
| [Fortune Coin Tier 1](Item-fortunecoin1) | GOLD_NUGGET | Inventory charm gives a chance to improve coin bag value. |
| [Fortune Coin Tier 2](Item-fortunecoin2) | GOLD_NUGGET | Inventory charm gives a chance to improve coin bag value. |
| [Fortune Coin Tier 3](Item-fortunecoin3) | GOLD_NUGGET | Inventory charm gives a chance to improve coin bag value. |
| [Inferno Core](Item-infernocore) | MAGMA_CREAM | Right-click to burn enemies and gain short Fire Resistance; 45-second cooldown. |
| [Angelwing Charm](Item-angelwingcharm) | PHANTOM_MEMBRANE | Prevents fatal fall damage once, lifts player and grants Slow Falling; consumed. |

Some effects apply through direct event listeners rather than passive equipment attributes; protecting the PDC metadata matters for third-party shop compatibility.

[Equipment](Equipment-Rarities) · [Bombs](Bombs)

---

[← Wiki home](Home) · [All pages](All-Pages)
