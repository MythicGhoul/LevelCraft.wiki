# Phase Step

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Spatial · **Tier:** Rare · **Internal ID:** `phase_step`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 36 |
| Mana cost (base) | 18 |
| Cooldown (base) | 12 seconds |
| Registry base damage | 0.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 0.0 |
| Power multiplier | 1.25× |
| At unlock level 36 | 0 |
| At Sorcery 50 | 0 |

This is a **utility/restoration** spell; zero registry damage does not mean it has no effect.

## What happens when cast

- Spatial movement spell. An invalid destination causes cast failure without mana consumption.
- The spell is implemented through `SpellVisuals.castPhaseStep(...)`.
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
