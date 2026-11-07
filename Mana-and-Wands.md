# Mana, Wands, Spell Learning and Loadouts

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `ManaManager.java / WandListener.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Mana pool

The default config has:

| Setting | Value |
| --- | --- |
| Starting | 50 |
| Max | 1000 |
| Regen | Enabled: True, Interval-Seconds: 3, Starting: 3, Max: 45 |


Max mana is **starting mana + round((maximum − starting) × min(1, Sorcery Level ÷ 50)) + Prestige Arcane bonus**. Sorcery level is not subtracting 1; even level 1 contributes some progress.

Mana regeneration uses the analogous formula for `Regen.Starting` and `Regen.Max`, plus Prestige Arcane regen bonus. See `ManaRegenTask.java` for the tick schedule.

## Learning and using spells

1. Learn a spell from its discoverable tome or an administrator command; spell unlocks are saved per player.
2. Meet the required Sorcery level from [the full spell list](Spells-Overview).
3. Open `/spells` or `/spellbook` (aliases of `/lc`) and assign spells to up to **six** combat loadout slots.
4. Hold a universal Arcane Wand. **Left-click** casts selected loadout spell; **right-click** selects the next; **sneak + right-click** selects the previous.
5. Cooldown is tracked by wand ID and spell ID. Unsuccessful heals/invalid targeted teleports do not consume mana.

## Arcane Wand crafting recipe

```text
[     ] [AMETHYST_SHARD] [     ]
[     ] [BLAZE_POWDER ] [     ]
[     ] [STICK        ] [     ]
```

The source removes obsolete spell-specific wand recipes and registers **one universal Arcane Wand**.

## Sorcery perk interactions

- Level 5 **Arcane Flicker:** 15% chance to refund 2–4 mana after cast.
- Level 10: spell-casting Sorcery XP bonus ×1.10.
- Level 15 **Arcane Economy:** 10% chance to refund 25% of effective mana cost (at least 1).
- Level 20 **Mana Surge:** 10% chance to refund max(3, 25% of effective cost).
- Level 40: spell damage/healing multiplied by 1.10 when perk enabled.
- Level 50: -10% base mana and spell cooldown (mana rounded up).

## Source references

`src/ManaSystem/ManaManager.java`, `ManaRegenTask.java`, `src/MagicItems/WandListener.java`, `WandRecipes.java`, `WandManager.java`, `SpellbookGUI.java`, `SpellDiscoveryManager.java`.

[Spell compendium](Spells-Overview) · [Sorcery skill](Skill-Sorcery)

---

[← Wiki home](Home) · [All pages](All-Pages)
