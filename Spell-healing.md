# Healing Spell

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `SpellRegistry.java / WandListener.java / SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**School:** Restoration · **Tier:** Basic · **Internal ID:** `healing`

## Requirements and cast cost

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 1 |
| Mana cost (base) | 4 |
| Cooldown (base) | 3 seconds |
| Registry base damage | 0.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Registry base damage | 0.0 |
| Power multiplier | 1.25× |
| At unlock level 1 | 0 |
| At Sorcery 50 | 0 |

This is a **utility/restoration** spell; zero registry damage does not mean it has no effect.

## What happens when cast

- Self-heal. Uses base healing 8 in a separate formula: `(8 × 1.35 + Sorcery × 0.25) × (1 + min(0.50, Sorcery × 0.01))`, then ×1.10 if level-40 perk enabled; cannot cast at full health.
- The spell is implemented through `SpellVisuals.castFlameStream(...)`.
- Visual particle types referenced: `FLAME`.
- Cast sound: `ENTITY_PLAYER_LEVELUP`.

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
