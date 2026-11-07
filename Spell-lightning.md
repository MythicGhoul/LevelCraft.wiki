# Lightning Spell

**School:** Storm · **Tier:** Basic · **Identifier:** `lightning`

## Unlock requirements

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 10 |
| Mana cost (base) | 7 |
| Cooldown (base) | 5 seconds |
| Base damage | 20.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Base damage | 20.0 |
| Power multiplier | 1.5× |
| At unlock level 10 | 43.12 |
| At Sorcery 50 | 168.92 |

**Ideal total at unlock:** 43.12 damage. **Ideal total at Sorcery 50:** 168.92 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What the spell does

- **Visual effects:** `ELECTRIC_SPARK`, `FLASH`.
- **Cast sound:** `ENTITY_LIGHTNING_BOLT_THUNDER`.

## Archmage discount (Sorcery 50)

If the player enables the level-50 **Archmage** perk, both base mana and cooldown are multiplied by **0.90**. Mana is rounded **up** to a whole number and never below 1; cooldown is clamped to at least 0.25 seconds. Mana is charged only after a spell cast reports success.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
