# The Way Of The Axe — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `lumberjack`

- Lets do some logging!
- Increased log count means more XP.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | The Way Of The Axe |
| Icon | IRON_AXE |
| Slot | 11 |
| Sequential | Yes |
| Permission-Tier | F |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [First Swing](Quest-log1) | CHOP_LOG | ANY | 10 |
| 2 | [Splintered Beginnings](Quest-log2) | CHOP_LOG | ANY | 25 |
| 3 | [Woodland Worker](Quest-log3) | CHOP_LOG | ANY | 40 |
| 4 | [Axe Apprentice](Quest-log4) | CHOP_LOG | ANY | 60 |
| 5 | [Timber Trail](Quest-log-5) | CHOP_LOG | ANY | 85 |
| 6 | [Forest Forager](Quest-log6) | CHOP_LOG | ANY | 110 |
| 7 | [Canopy Cutter](Quest-log7) | CHOP_LOG | ANY | 140 |
| 8 | [Timber Titan](Quest-log8) | CHOP_LOG | ANY | 175 |
| 9 | [Heart Of The Forest](Quest-log9) | CHOP_LOG | ANY | 210 |
| 10 | [Master Lumberjack](Quest-log10) | CHOP_LOG | ANY | 250 |

## Exact questline configuration

```yaml
lumberjack:
  Display-Name: '&aThe Way Of The Axe'
  Description:
  - Lets do some logging!
  - Increased log count means more XP.
  Icon: IRON_AXE
  Slot: 11
  Sequential: true
  Permission-Tier: F
  Quests:
  - log1
  - log2
  - log3
  - log4
  - log_5
  - log6
  - log7
  - log8
  - log9
  - log10
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
