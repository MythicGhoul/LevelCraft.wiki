# S-Rank: Corruption Response — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_path_4`

## Objective

- Eliminate 20 corruption cores of any level.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Corruption Response |
| Icon | RESPAWN_ANCHOR |
| Type | CORRUPTION_CORE |
| Target | ANY |
| Amount | 20 |
| Quest-Line | s_rank_pathfinder |
| Line-Order | 4 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 16000 |
| Skill-XP | Enabled: True; COMBAT: 12000, EXPLORATION: 12000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-pathfinder)

## Full configuration record

```yaml
s_path_4:
  Display-Name: '&4&lS-Rank: Corruption Response'
  Description:
  - '&7Eliminate &e20 corruption cores&7 of any level.'
  - '&8Complete this contract to advance the questline.'
  Icon: RESPAWN_ANCHOR
  Type: CORRUPTION_CORE
  Target: ANY
  Amount: 20
  Quest-Line: s_rank_pathfinder
  Line-Order: 4
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 16000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 12000
        EXPLORATION: 12000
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
