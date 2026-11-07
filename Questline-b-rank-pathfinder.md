# B-Rank • Pathfinder & Arcana — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `b_rank_pathfinder`

- Travel, fishing, spellcasting and corruption response.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank • Pathfinder & Arcana |
| Icon | RECOVERY_COMPASS |
| Slot | 13 |
| Sequential | Yes |
| Permission-Tier | B |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [B-Rank: Roads of the Realm](Quest-b-path-1) | WALK_DISTANCE | ANY | 24000 |
| 2 | [B-Rank: Angler Survey](Quest-b-path-2) | CATCH_FISH | ANY | 140 |
| 3 | [B-Rank: Arcane Fieldwork](Quest-b-path-3) | CAST_SPELL | ANY | 115 |
| 4 | [B-Rank: Corruption Response](Quest-b-path-4) | CORRUPTION_CORE | ANY | 8 |

## Exact questline configuration

```yaml
b_rank_pathfinder:
  Display-Name: '&9B-Rank • Pathfinder & Arcana'
  Description:
  - '&7Travel, fishing, spellcasting and corruption response.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: RECOVERY_COMPASS
  Slot: 13
  Sequential: true
  Permission-Tier: B
  Quests:
  - b_path_1
  - b_path_2
  - b_path_3
  - b_path_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
