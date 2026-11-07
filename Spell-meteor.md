# Meteor Spell

**School:** Cosmic · **Tier:** Epic · **Identifier:** `meteor`

## Unlock requirements

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 38 |
| Mana cost (base) | 20 |
| Cooldown (base) | 8 seconds |
| Base damage | 35.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Base damage | 35.0 |
| Power multiplier | 2.1× |
| At unlock level 38 | 160.14 |
| At Sorcery 50 | 213.68 |

**Ideal total at unlock:** Variable by location/strikes damage. **Ideal total at Sorcery 50:** Variable by location/strikes damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What the spell does

- Meteor area impact with distance-based falloff; source does not guarantee every target takes full scaled damage.
- **Visual effects:** `FLAME`, `LAVA`, `SMOKE`.
- **Cast sound:** `ENTITY_BLAZE_SHOOT`.

## Archmage discount (Sorcery 50)

If the player enables the level-50 **Archmage** perk, both base mana and cooldown are multiplied by **0.90**. Mana is rounded **up** to a whole number and never below 1; cooldown is clamped to at least 0.25 seconds. Mana is charged only after a spell cast reports success.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
