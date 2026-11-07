# D-Rank: Corruption Response — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_path_4`

## Objective

- Eliminate 3 corruption cores of any level.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Corruption Response |
| Icon | RESPAWN_ANCHOR |
| Type | CORRUPTION_CORE |
| Target | ANY |
| Amount | 3 |
| Quest-Line | d_rank_pathfinder |
| Line-Order | 4 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1800 |
| Skill-XP | Enabled: True; COMBAT: 1320, EXPLORATION: 1320 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-pathfinder)

## Full configuration record

```yaml
d_path_4:
  Display-Name: '&fD-Rank: Corruption Response'
  Description:
  - '&7Eliminate &e3 corruption cores&7 of any level.'
  - '&8Complete this contract to advance the questline.'
  Icon: RESPAWN_ANCHOR
  Type: CORRUPTION_CORE
  Target: ANY
  Amount: 3
  Quest-Line: d_rank_pathfinder
  Line-Order: 4
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1800
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1320
        EXPLORATION: 1320
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: false
      Rewards: []
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
