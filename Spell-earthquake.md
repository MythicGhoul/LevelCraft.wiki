# Earthquake

**School:** Earth · **Tier:** Advanced · **Identifier:** `earthquake`

## Unlock requirements

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 21 |
| Mana cost (base) | 16 |
| Cooldown (base) | 10 seconds |
| Base damage | 24.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Base damage | 24.0 |
| Power multiplier | 1.5× |
| At unlock level 21 | 68.46 |
| At Sorcery 50 | 166.96 |

**Ideal total at unlock:** Variable by location/strikes damage. **Ideal total at Sorcery 50:** Variable by location/strikes damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What the spell does

- Area spell with distance-based falloff; a single fixed total would mislead.
- **Visual effects:** `CAMPFIRE_COSY_SMOKE`.
- **Cast sound:** `ENTITY_IRON_GOLEM_ATTACK`.

## Archmage discount (Sorcery 50)

If the player enables the level-50 **Archmage** perk, both base mana and cooldown are multiplied by **0.90**. Mana is rounded **up** to a whole number and never below 1; cooldown is clamped to at least 0.25 seconds. Mana is charged only after a spell cast reports success.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
