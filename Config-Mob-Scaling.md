# config.yml — Mob-Scaling

*[Configuration](Home) · [All articles](All-Pages)*

> **Source of truth:** `config.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

These are **all leaf values** under `Mob-Scaling` in the supplied source archive's `config.yml`. Dotted paths are shown relative to that root. For example, `Enabled` here corresponds to `Mob-Scaling.Enabled` in `config.yml`.

| Relative YAML key | Actual shipped value |
| --- | --- |
| Max-Lvl | 550 |
| Distance-Lvl-Up | 250 |
| Enabled | Yes |
| Spawn-Range.Min-Factor | 0.9 |
| Spawn-Range.Max-Factor | 1.1 |
| Progression.Enabled | Yes |
| Progression.Challenge-Starts-At | 150 |
| Progression.Health.Early-Per-Level | 0.015 |
| Progression.Health.Late-Quadratic | 9.5e-05 |
| Progression.Health.Max-Multiplier | 25.0 |
| Progression.Damage.Early-Per-Level | 0.006 |
| Progression.Damage.Late-Quadratic | 3e-05 |
| Progression.Damage.Max-Multiplier | 10.0 |
| Progression.Armor.Early-Per-Level | 0.016 |
| Progression.Armor.Late-Per-Level | 0.022 |
| Progression.Armor.Max-Bonus | 18.0 |
| Progression.Armor-Toughness.Early-Per-Level | 0.005 |
| Progression.Armor-Toughness.Late-Per-Level | 0.02 |
| Progression.Armor-Toughness.Max-Bonus | 10.0 |
| Progression.Knockback-Resistance.Early-Per-Level | 0.0003 |
| Progression.Knockback-Resistance.Late-Per-Level | 0.0011 |
| Progression.Knockback-Resistance.Max-Bonus | 0.55 |
| BloodEffects.Mobs | Yes |
| BloodEffects.Player | Yes |

Defaults are not necessarily equal to the operator's live-server settings. To change settings safely, stop the server, edit YAML, restart or use the supported reload command, and retain a backup.

[Configuration index](Configuration-Files) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
