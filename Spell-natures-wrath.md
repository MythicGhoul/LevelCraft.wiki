# Nature's Wrath

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Nature · **Tier:** Ultimate · **Internal ID:** `natures_wrath`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 40 |
| Mana cost (base) | 45 |
| Cooldown (base) | 40 seconds |
| Registry base damage | 40.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 40.0 |
| Power multiplier | 1.9× |
| At unlock level 40 | 186.56 |
| At Sorcery 50 | 218.49 |

**Ideal total at unlock:** 186.56 damage. **Ideal total at Sorcery 50:** 218.49 damage. These are **pre-mitigation estimates**, not promised combat damage; pulses, invulnerability frames, armor and range matter.

## What happens when cast

- The spell is implemented through `SpellVisuals.castNaturesWrath(...)`.
- Potion/status types referenced in the implementation: `SLOWNESS`.
- Visual particle types referenced: `HAPPY_VILLAGER`, `BLOCK`.
- Cast sound: `BLOCK_GRASS_BREAK`.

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
