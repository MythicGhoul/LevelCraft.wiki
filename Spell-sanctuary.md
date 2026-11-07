# Sanctuary

**School:** Light · **Tier:** Rare · **Identifier:** `sanctuary`

## Unlock requirements

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 34 |
| Mana cost (base) | 18 |
| Cooldown (base) | 15 seconds |
| Base damage | 0.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Base damage | 0.0 |
| Power multiplier | 1.25× |
| At unlock level 34 | 0 |
| At Sorcery 50 | 0 |

This is a **utility/restoration** spell; zero registry damage does not mean it has no effect.

## What the spell does

- Area restoration, passed healing base 2.5 through the separate healing formula; 0 in registry means no direct damage.
- **Visual effects:** `END_ROD`, `HAPPY_VILLAGER`.
- **Cast sound:** `BLOCK_BEACON_ACTIVATE`.

## Archmage discount (Sorcery 50)

If the player enables the level-50 **Archmage** perk, both base mana and cooldown are multiplied by **0.90**. Mana is rounded **up** to a whole number and never below 1; cooldown is clamped to at least 0.25 seconds. Mana is charged only after a spell cast reports success.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
