# E-Rank: Corruption Response — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_path_4`

## Objective

- Eliminate 2 corruption cores of any level.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Corruption Response |
| Icon | RESPAWN_ANCHOR |
| Type | CORRUPTION_CORE |
| Target | ANY |
| Amount | 2 |
| Quest-Line | e_rank_pathfinder |
| Line-Order | 4 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1000 |
| Skill-XP | Enabled: True; COMBAT: 720, EXPLORATION: 720 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-pathfinder)

## Full configuration record

```yaml
e_path_4:
  Display-Name: '&bE-Rank: Corruption Response'
  Description:
  - '&7Eliminate &e2 corruption cores&7 of any level.'
  - '&8Complete this contract to advance the questline.'
  Icon: RESPAWN_ANCHOR
  Type: CORRUPTION_CORE
  Target: ANY
  Amount: 2
  Quest-Line: e_rank_pathfinder
  Line-Order: 4
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 720
        EXPLORATION: 720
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
