# S-Rank • Pathfinder & Arcana — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `s_rank_pathfinder`

- Travel, fishing, spellcasting and corruption response.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank • Pathfinder & Arcana |
| Icon | RECOVERY_COMPASS |
| Slot | 31 |
| Sequential | Yes |
| Permission-Tier | S |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [S-Rank: Roads of the Realm](Quest-s-path-1) | WALK_DISTANCE | ANY | 65000 |
| 2 | [S-Rank: Angler Survey](Quest-s-path-2) | CATCH_FISH | ANY | 350 |
| 3 | [S-Rank: Arcane Fieldwork](Quest-s-path-3) | CAST_SPELL | ANY | 275 |
| 4 | [S-Rank: Corruption Response](Quest-s-path-4) | CORRUPTION_CORE | ANY | 20 |

## Exact questline configuration

```yaml
s_rank_pathfinder:
  Display-Name: '&4&lS-Rank • Pathfinder & Arcana'
  Description:
  - '&7Travel, fishing, spellcasting and corruption response.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: RECOVERY_COMPASS
  Slot: 31
  Sequential: true
  Permission-Tier: S
  Quests:
  - s_path_1
  - s_path_2
  - s_path_3
  - s_path_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
