# C-Rank • Pathfinder & Arcana — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `c_rank_pathfinder`

- Travel, fishing, spellcasting and corruption response.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank • Pathfinder & Arcana |
| Icon | RECOVERY_COMPASS |
| Slot | 40 |
| Sequential | Yes |
| Permission-Tier | C |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [C-Rank: Roads of the Realm](Quest-c-path-1) | WALK_DISTANCE | ANY | 14000 |
| 2 | [C-Rank: Angler Survey](Quest-c-path-2) | CATCH_FISH | ANY | 90 |
| 3 | [C-Rank: Arcane Fieldwork](Quest-c-path-3) | CAST_SPELL | ANY | 75 |
| 4 | [C-Rank: Corruption Response](Quest-c-path-4) | CORRUPTION_CORE | ANY | 5 |

## Exact questline configuration

```yaml
c_rank_pathfinder:
  Display-Name: '&6C-Rank • Pathfinder & Arcana'
  Description:
  - '&7Travel, fishing, spellcasting and corruption response.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: RECOVERY_COMPASS
  Slot: 40
  Sequential: true
  Permission-Tier: C
  Quests:
  - c_path_1
  - c_path_2
  - c_path_3
  - c_path_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
