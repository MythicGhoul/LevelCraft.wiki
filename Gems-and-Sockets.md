# Sockets and Every Gem Tier

*[Gems](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/SocketSystem/GemType.java / SocketManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

There are **42** tier-specific gem IDs in `GemType.java`, grouped into 14 gem families. Each family offers Tier I–III and an explicit cumulative cap.

## Socket capacity by rarity

| Item rarity | Sockets |
| --- | --- |
| Common | 0 |
| Uncommon | 1 |
| Rare | 2 |
| Epic | 3 |
| Legendary | 4 |
| Mastercraft | 5 |
| VoidTouched | 5 |

## Gem families and all tier values

| Family (Tier I page) | Effect | Tier I | Tier II | Tier III | Max stacking | Restriction |
| --- | --- | --- | --- | --- | --- | --- |
| [ruby_damage](Gem-ruby-damage) | Weapon bonus damage | 1 | 1.8 | 2.5 | 18 | WEAPON |
| [sapphire_health](Gem-sapphire-health) | Maximum health | 2 | 3.5 | 5 | 30 | ARMOR |
| [emerald_xp](Gem-emerald-xp) | Skill XP fraction | 3% | 5% | 7% | 40% | UNIVERSAL |
| [amethyst_speed](Gem-amethyst-speed) | Movement speed | 0.5% | 1% | 1.5% | 8% | ARMOR |
| [topaz_mining_speed](Gem-topaz-mining-speed) | Mining efficiency | 3% | 6% | 9% | 45% | TOOL |
| [amber_durability](Gem-amber-durability) | Durability-save chance | 3% | 6% | 9% | 45% | TOOL/ARMOR |
| [citrine_double_drop](Gem-citrine-double-drop) | Double-drop chance | 2% | 4% | 6% | 30% | TOOL |
| [garnet_auto_smelt](Gem-garnet-auto-smelt) | Auto-smelt chance | 3% | 6% | 9% | 45% | TOOL |
| [oakroot_woodcutting](Gem-oakroot-woodcutting) | Woodcutting bonus-drop chance | 2% | 4% | 6% | 30% | TOOL |
| [onyx_excavation](Gem-onyx-excavation) | Excavation bonus-drop chance | 2% | 4% | 6% | 30% | TOOL |
| [jade_harvest](Gem-jade-harvest) | Farming bonus-drop chance | 2% | 4% | 6% | 30% | TOOL |
| [aquamarine_fishing_xp](Gem-aquamarine-fishing-xp) | Fishing XP / fish weight | 3% / 1% | 6% / 2.5% | 9% / 4% | 45% / 20% | FISHING_ROD |
| [pearl_extra_fish](Gem-pearl-extra-fish) | Extra-fish / minimum weight | 2% / 1% | 4% / 2% | 6% / 3% | 30% / 15% | FISHING_ROD |
| [opal_rare_fish](Gem-opal-rare-fish) | Fishing treasure chance | 2% | 3.5% | 5% | 25% | FISHING_ROD |

## Placement restrictions

- Ruby: weapons; Sapphire and Amethyst: armor; Emerald XP: universal eligible equipment.
- Topaz, Citrine, Garnet: pickaxes; Oakroot: axes; Onyx: shovels; Jade: hoes.
- Amber: tools and armor; Aquamarine/Pearl/Opal: fishing rods.

**Important:** gems do not give uncapped bonuses just because 5 sockets are filled. For example, five Tier III Topaz gems provide 5×9%=45% mining efficiency, not +120%.

[Equipment rarities](Equipment-Rarities)

---

[← Wiki home](Home) · [All pages](All-Pages)
