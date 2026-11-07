# Eye of the Abyss

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Void · **Tier:** Ultimate · **Internal ID:** `eye_of_the_abyss`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 47 |
| Mana cost (base) | 60 |
| Cooldown (base) | 60 seconds |
| Registry base damage | 58.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 58.0 |
| Power multiplier | 2.15× |
| At unlock level 47 | 299.99 |
| At Sorcery 50 | 312.24 |

**Ideal total at unlock:** 549.98 damage. **Ideal total at Sorcery 50:** 572.44 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What happens when cast

- Initial impact plus ten 1/12-strength pulses.
- The spell is implemented through `SpellVisuals.castEyeOfTheAbyss(...)`.
- Visual particle types referenced: `FLASH`, `EXPLOSION`, `REVERSE_PORTAL`, `SOUL`.
- Cast sound: `ENTITY_ENDER_DRAGON_GROWL`.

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
