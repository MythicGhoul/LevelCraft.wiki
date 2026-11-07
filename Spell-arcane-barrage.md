# Arcane Barrage

**School:** Arcane · **Tier:** Advanced · **Identifier:** `arcane_barrage`

## Unlock requirements

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 24 |
| Mana cost (base) | 15 |
| Cooldown (base) | 8 seconds |
| Base damage | 25.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Base damage | 25.0 |
| Power multiplier | 1.5× |
| At unlock level 24 | 77.29 |
| At Sorcery 50 | 170.36 |

**Ideal total at unlock:** 103.05 damage. **Ideal total at Sorcery 50:** 227.15 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What the spell does

- Six-projectile volley. Ideal total assumes every bolt lands; one bolt is approximately 1/4.5 of scaled damage.
- **Cast sound:** `ENTITY_ILLUSIONER_CAST_SPELL`.

## Archmage discount (Sorcery 50)

If the player enables the level-50 **Archmage** perk, both base mana and cooldown are multiplied by **0.90**. Mana is rounded **up** to a whole number and never below 1; cooldown is clamped to at least 0.25 seconds. Mana is charged only after a spell cast reports success.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
