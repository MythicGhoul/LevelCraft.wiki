# Toxic Cloud

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Poison · **Tier:** Advanced · **Internal ID:** `toxic_cloud`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 19 |
| Mana cost (base) | 13 |
| Cooldown (base) | 9 seconds |
| Registry base damage | 19.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 19.0 |
| Power multiplier | 1.35× |
| At unlock level 19 | 51.27 |
| At Sorcery 50 | 143.45 |

**Ideal total at unlock:** 61.52 damage. **Ideal total at Sorcery 50:** 172.14 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What happens when cast

- Damage-over-time cloud: 12 pulses at 10% scaled damage each (before effects/mitigation).
- The spell is implemented through `SpellVisuals.castToxicCloud(...)`.
- Potion/status types referenced in the implementation: `POISON`.
- Visual particle types referenced: `WITCH`.
- Cast sound: `BLOCK_BREWING_STAND_BREW`.

## Mana and cooldown at Sorcery 50

If the player enables the level-50 **Archmage** perk, both base mana and cooldown are multiplied by **0.90**. Mana is rounded **up** to a whole number and never below 1; cooldown is clamped to at least 0.25 seconds. Mana is charged only after a spell cast reports success.

## Technical references

- Registry: `src/MagicItems/SpellRegistry.java`
- Casting: `src/MagicItems/WandListener.java`
- Damage scaling: `src/MagicItems/SpellDamageCalculator.java`
- Visual/effects: `src/MagicItems/SpellVisuals.java`

[All spells](Spells-Overview) · [Damage formula](Spell-Damage-Calculation) · [Mana and wands](Mana-and-Wands)

---

[← Wiki home](Home) · [All pages](All-Pages)
