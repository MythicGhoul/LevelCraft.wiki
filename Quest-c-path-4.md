# C-Rank: Corruption Response — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_path_4`

## Objective

- Eliminate 5 corruption cores of any level.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Corruption Response |
| Icon | RESPAWN_ANCHOR |
| Type | CORRUPTION_CORE |
| Target | ANY |
| Amount | 5 |
| Quest-Line | c_rank_pathfinder |
| Line-Order | 4 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 3200 |
| Skill-XP | Enabled: True; COMBAT: 2400, EXPLORATION: 2400 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-pathfinder)

## Full configuration record

```yaml
c_path_4:
  Display-Name: '&6C-Rank: Corruption Response'
  Description:
  - '&7Eliminate &e5 corruption cores&7 of any level.'
  - '&8Complete this contract to advance the questline.'
  Icon: RESPAWN_ANCHOR
  Type: CORRUPTION_CORE
  Target: ANY
  Amount: 5
  Quest-Line: c_rank_pathfinder
  Line-Order: 4
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 3200
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2400
        EXPLORATION: 2400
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
