# E-Rank • Pathfinder & Arcana — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `e_rank_pathfinder`

- Travel, fishing, spellcasting and corruption response.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank • Pathfinder & Arcana |
| Icon | RECOVERY_COMPASS |
| Slot | 22 |
| Sequential | Yes |
| Permission-Tier | E |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [E-Rank: Roads of the Realm](Quest-e-path-1) | WALK_DISTANCE | ANY | 3500 |
| 2 | [E-Rank: Angler Survey](Quest-e-path-2) | CATCH_FISH | ANY | 30 |
| 3 | [E-Rank: Arcane Fieldwork](Quest-e-path-3) | CAST_SPELL | ANY | 25 |
| 4 | [E-Rank: Corruption Response](Quest-e-path-4) | CORRUPTION_CORE | ANY | 2 |

## Exact questline configuration

```yaml
e_rank_pathfinder:
  Display-Name: '&bE-Rank • Pathfinder & Arcana'
  Description:
  - '&7Travel, fishing, spellcasting and corruption response.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: RECOVERY_COMPASS
  Slot: 22
  Sequential: true
  Permission-Tier: E
  Quests:
  - e_path_1
  - e_path_2
  - e_path_3
  - e_path_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
