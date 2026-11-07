# Event Horizon

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Spatial · **Tier:** Legendary · **Internal ID:** `event_horizon`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 50 |
| Mana cost (base) | 65 |
| Cooldown (base) | 60 seconds |
| Registry base damage | 62.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 62.0 |
| Power multiplier | 2.15× |
| At unlock level 50 | 328.79 |
| At Sorcery 50 | 328.79 |

**Ideal total at unlock:** 556.41 damage. **Ideal total at Sorcery 50:** 556.41 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What happens when cast

- Initial impact plus nine 1/13-strength pulses.
- The spell is implemented through `SpellVisuals.castEventHorizon(...)`.
- Visual particle types referenced: `FLASH`, `EXPLOSION`, `REVERSE_PORTAL`.
- Cast sound: `BLOCK_RESPAWN_ANCHOR_CHARGE`.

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
