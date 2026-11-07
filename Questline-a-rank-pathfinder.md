# A-Rank • Pathfinder & Arcana — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `a_rank_pathfinder`

- Travel, fishing, spellcasting and corruption response.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank • Pathfinder & Arcana |
| Icon | RECOVERY_COMPASS |
| Slot | 22 |
| Sequential | Yes |
| Permission-Tier | A |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [A-Rank: Roads of the Realm](Quest-a-path-1) | WALK_DISTANCE | ANY | 40000 |
| 2 | [A-Rank: Angler Survey](Quest-a-path-2) | CATCH_FISH | ANY | 220 |
| 3 | [A-Rank: Arcane Fieldwork](Quest-a-path-3) | CAST_SPELL | ANY | 175 |
| 4 | [A-Rank: Corruption Response](Quest-a-path-4) | CORRUPTION_CORE | ANY | 12 |

## Exact questline configuration

```yaml
a_rank_pathfinder:
  Display-Name: '&cA-Rank • Pathfinder & Arcana'
  Description:
  - '&7Travel, fishing, spellcasting and corruption response.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: RECOVERY_COMPASS
  Slot: 22
  Sequential: true
  Permission-Tier: A
  Quests:
  - a_path_1
  - a_path_2
  - a_path_3
  - a_path_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
