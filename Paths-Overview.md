# Paths and Passive Specialisations

*[Paths](Home) · [All articles](All-Pages)*

> **Source of truth:** `RankConfig.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The uploaded `RankConfig.yml` defines **5 selectable paths**. Paths use their own passive sets, primary and secondary skills, and level-based titles.

| Path | Primary skill | Secondary skill | Passive set |
| --- | --- | --- | --- |
| [Warrior](Path-Warrior) | COMBAT | SMITHING | WARRIOR |
| [Artisan](Path-Artisan) | SMITHING | FARMING | ARTISAN |
| [Ranger](Path-Ranger) | HUNTING | WOODCUTTING | RANGER |
| [Scholar](Path-Scholar) | SORCERY | EXPLORATION | SCHOLAR |
| [Nomad](Path-Nomad) | EXPLORATION | EXCAVATION | NOMAD |

## Changing paths

| Configuration setting | Default |
| --- | --- |
| Enabled | Yes |
| Allow-Change | No |
| Change-Cost | 5000 |
| Use-Total-Level | Yes |

## Source discrepancy to know about

The Java listener contains references to **THIEF** passive behavior, but the supplied `RankConfig.yml` lists only **Warrior, Artisan, Ranger, Scholar and Nomad**. There is **no configured selectable Mage, Craftsman, Explorer or Shadow path** under those names in this snapshot. The Wiki documents what exists in the uploaded files instead of presenting earlier planned choices as live features.

[Choosing a race](Races-Overview) · [Power Tiers](Path-Power-Tiers)

---

[← Wiki home](Home) · [All pages](All-Pages)
