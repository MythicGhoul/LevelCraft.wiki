# D-Rank • Pathfinder & Arcana — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `d_rank_pathfinder`

- Travel, fishing, spellcasting and corruption response.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank • Pathfinder & Arcana |
| Icon | RECOVERY_COMPASS |
| Slot | 31 |
| Sequential | Yes |
| Permission-Tier | D |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [D-Rank: Roads of the Realm](Quest-d-path-1) | WALK_DISTANCE | ANY | 7000 |
| 2 | [D-Rank: Angler Survey](Quest-d-path-2) | CATCH_FISH | ANY | 55 |
| 3 | [D-Rank: Arcane Fieldwork](Quest-d-path-3) | CAST_SPELL | ANY | 45 |
| 4 | [D-Rank: Corruption Response](Quest-d-path-4) | CORRUPTION_CORE | ANY | 3 |

## Exact questline configuration

```yaml
d_rank_pathfinder:
  Display-Name: '&fD-Rank • Pathfinder & Arcana'
  Description:
  - '&7Travel, fishing, spellcasting and corruption response.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: RECOVERY_COMPASS
  Slot: 31
  Sequential: true
  Permission-Tier: D
  Quests:
  - d_path_1
  - d_path_2
  - d_path_3
  - d_path_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
