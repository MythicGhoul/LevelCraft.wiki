# Death Wave

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Necrotic · **Tier:** Rare · **Internal ID:** `death_wave`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 32 |
| Mana cost (base) | 20 |
| Cooldown (base) | 11 seconds |
| Registry base damage | 28.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 28.0 |
| Power multiplier | 1.55× |
| At unlock level 32 | 103.34 |
| At Sorcery 50 | 169.75 |

**Ideal total at unlock:** 103.34 damage. **Ideal total at Sorcery 50:** 169.75 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What happens when cast

- The spell is implemented through `SpellVisuals.castDeathWave(...)`.
- Potion/status types referenced in the implementation: `WITHER`.
- Visual particle types referenced: `SOUL`.
- Cast sound: `ENTITY_WITHER_AMBIENT`.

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
