# A-Rank: Corruption Response — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_path_4`

## Objective

- Eliminate 12 corruption cores of any level.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Corruption Response |
| Icon | RESPAWN_ANCHOR |
| Type | CORRUPTION_CORE |
| Target | ANY |
| Amount | 12 |
| Quest-Line | a_rank_pathfinder |
| Line-Order | 4 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 9600 |
| Skill-XP | Enabled: True; COMBAT: 7200, EXPLORATION: 7200 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-pathfinder)

## Full configuration record

```yaml
a_path_4:
  Display-Name: '&cA-Rank: Corruption Response'
  Description:
  - '&7Eliminate &e12 corruption cores&7 of any level.'
  - '&8Complete this contract to advance the questline.'
  Icon: RESPAWN_ANCHOR
  Type: CORRUPTION_CORE
  Target: ANY
  Amount: 12
  Quest-Line: a_rank_pathfinder
  Line-Order: 4
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 9600
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 7200
        EXPLORATION: 7200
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
