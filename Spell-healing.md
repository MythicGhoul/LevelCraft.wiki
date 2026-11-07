# Healing Spell

**School:** Restoration · **Tier:** Basic · **Identifier:** `healing`

## Unlock requirements

| Stat | Value |
| --- | --- |
| Minimum Sorcery level | 1 |
| Mana cost (base) | 4 |
| Cooldown (base) | 3 seconds |
| Base damage | 0.0 |

The player must **learn/discover** the spell and equip it in one of six spellbook slots before casting. A learned spell still cannot be cast below its required Sorcery level.

## Damage and scaling

| Damage statistic | Value |
| --- | --- |
| Base damage | 0.0 |
| Power multiplier | 1.25× |
| At unlock level 1 | 0 |
| At Sorcery 50 | 0 |

This is a **utility/restoration** spell; zero registry damage does not mean it has no effect.

## What the spell does

- Self-heal. Uses base healing 8 in a separate formula: `(8 × 1.35 + Sorcery × 0.25) × (1 + min(0.50, Sorcery × 0.01))`, then ×1.10 if level-40 perk enabled; cannot cast at full health.
- **Visual effects:** `FLAME`.
- **Cast sound:** `ENTITY_PLAYER_LEVELUP`.

## Archmage discount (Sorcery 50)

If the player enables the level-50 **Archmage** perk, both base mana and cooldown are multiplied by **0.90**. Mana is rounded **up** to a whole number and never below 1; cooldown is clamped to at least 0.25 seconds. Mana is charged only after a spell cast reports success.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
