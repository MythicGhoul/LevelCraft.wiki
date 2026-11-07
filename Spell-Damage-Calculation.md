# Spell Damage Calculation

*[Magic](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/MagicItems/SpellDamageCalculator.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The authoritative code is `SpellDamageCalculator.getScaledDamage(player, spell)`. For a spell whose registry damage is above 0:

```text
D = BaseDamage × SpellSpecificPowerMultiplier
D = D + SorceryLevel × 0.75
D = D × (1 + min(0.75, SorceryLevel × 0.015))
if internal ID begins with "greater_": D = D × 1.40
if Sorcery level ≥ 40 and level-40 perk enabled: D = D × 1.10
D = D × (1 + max(0, min(level, 50) - 20) × TierCatchup)
TierCatchup: BASIC 0.010, ADVANCED 0.006, RARE 0.003, EPIC/ULTIMATE/LEGENDARY 0.000
```

### Examples

- **[Flame Spell](Spell-flame)** — base 15.0; level 1: **21.31**; level 50: **144.52** damage before mitigation.
- **[Greater Fire Spell](Spell-greater-fire)** — base 23.0; level 20: **94.28**; level 50: **236.28** damage before mitigation.
- **[Lightning Spell](Spell-lightning)** — base 20.0; level 10: **43.12**; level 50: **168.92** damage before mitigation.
- **[Meteor Spell](Spell-meteor)** — base 35.0; level 38: **160.14**; level 50: **213.68** damage before mitigation.
- **[Event Horizon](Spell-event-horizon)** — base 62.0; level 50: **328.79**; level 50: **328.79** damage before mitigation.
- **[DOOM](Spell-doom)** — base 72.0; level 50: **390.97**; level 50: **390.97** damage before mitigation.

**Crucial caveats:** multi-hit spells, critical hits, enemy armor, hit timing, distance falloff and downstream race/path effects change actual damage. The spellbook's “estimated cast total” uses special per-spell multipliers; it is not a guaranteed hit. Spells with zero registry damage are utility/heal spells.

[Full spell table](Spells-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
