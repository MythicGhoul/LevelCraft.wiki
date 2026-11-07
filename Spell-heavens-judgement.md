# Heaven's Judgement

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Light · **Tier:** Ultimate · **Internal ID:** `heavens_judgement`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 46 |
| Mana cost (base) | 50 |
| Cooldown (base) | 45 seconds |
| Registry base damage | 56.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 56.0 |
| Power multiplier | 2.0× |
| At unlock level 46 | 272.34 |
| At Sorcery 50 | 287.79 |

**Ideal total at unlock:** 272.34 damage. **Ideal total at Sorcery 50:** 287.79 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What happens when cast

- Deals an additional +30% damage versus undead targets.
- The spell is implemented through `SpellVisuals.castHeavensJudgement(...)`.
- Visual particle types referenced: `END_ROD`, `DUST`, `D`, `FLASH`, `EXPLOSION`.
- Cast sound: `BLOCK_BEACON_ACTIVATE`.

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
