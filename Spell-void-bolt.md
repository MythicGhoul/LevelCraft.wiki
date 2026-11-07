# Void Bolt

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Void · **Tier:** Advanced · **Internal ID:** `void_bolt`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 16 |
| Mana cost (base) | 9 |
| Cooldown (base) | 5 seconds |
| Registry base damage | 23.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 23.0 |
| Power multiplier | 1.45× |
| At unlock level 16 | 56.23 |
| At Sorcery 50 | 160.94 |

**Ideal total at unlock:** 56.23 damage. **Ideal total at Sorcery 50:** 160.94 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What happens when cast

- The spell is implemented through `SpellVisuals.castVoidBolt(...)`.
- Visual particle types referenced: `REVERSE_PORTAL`, `SOUL`.
- Cast sound: `ENTITY_ENDERMAN_TELEPORT`.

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
