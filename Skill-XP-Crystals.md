# Skill EXP Crystals and Mining Drops

*[Progression](Home) · [All articles](All-Pages)*

> **Source of truth:** `ExpCrystals.yml / ExpCrystalManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

EXP Crystals are custom `AMETHYST_SHARD` items with PDC key `skill_exp_crystal`, a skill-specific custom model and enchantment-style rarity presentation.

## How it works

- Ores roll an independently configurable chance between 0 and 100%.
- A successful drop creates a crystal tied to a specific skill, or a randomly selected skill depending on setting.
- Right-click the crystal to consume it and award a randomized amount of XP.
- The source checks Silk Touch, Creative mode, vein-mining, drop location and player-placed ore rules via config.
- Admins can reload crystal settings and give a skill-specific or all-skill supply.

## Exact crystal config

| Key | Current value |
| --- | --- |
| settings.enabled | Yes |
| settings.allow-creative | No |
| settings.allow-silk-touch | No |
| settings.prevent-player-placed-ores | Yes |
| settings.vein-mining-drops | Yes |
| settings.drop-at-block | Yes |
| rewards.min-exp | 150 |
| rewards.max-exp | 350 |
| models.COMBAT | 11001 |
| models.MINING | 11002 |
| models.WOODCUTTING | 11003 |
| models.FARMING | 11004 |
| models.FISHING | 11005 |
| models.HUNTING | 11006 |
| models.SMITHING | 11007 |
| models.EXPLORATION | 11008 |
| models.EXCAVATION | 11009 |
| models.SORCERY | 11010 |
| models.CRAFTING | 11011 |
| ores.COAL_ORE | 0.75 |
| ores.COPPER_ORE | 0.85 |
| ores.IRON_ORE | 1.0 |
| ores.GOLD_ORE | 1.25 |
| ores.REDSTONE_ORE | 1.0 |
| ores.LAPIS_ORE | 1.25 |
| ores.DIAMOND_ORE | 2.0 |
| ores.EMERALD_ORE | 2.5 |
| ores.ANCIENT_DEBRIS | 3.0 |
| ores.NETHER_QUARTZ_ORE | 0.65 |
| ores.NETHER_GOLD_ORE | 1.0 |
| ores.DEEPSLATE_COAL_ORE | 0.75 |
| ores.DEEPSLATE_COPPER_ORE | 0.85 |
| ores.DEEPSLATE_IRON_ORE | 1.0 |
| ores.DEEPSLATE_GOLD_ORE | 1.25 |
| ores.DEEPSLATE_REDSTONE_ORE | 1.0 |
| ores.DEEPSLATE_LAPIS_ORE | 1.25 |
| ores.DEEPSLATE_DIAMOND_ORE | 2.0 |
| ores.DEEPSLATE_EMERALD_ORE | 2.5 |

**Admin commands:** `/lc admin xpcrystal <player> <skill|random|all> [amount]`, `/lc admin xpcrystal reload`.

[Skills](Skills-Overview) · [Admin commands](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
