# D-Rank: Dune Reaver Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_standing_4`

## Objective

- Defeat the world boss Dune Reaver.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Dune Reaver Contract |
| Icon | NETHER_STAR |
| Type | KILL_BOSS |
| Target | DUNE_REAVER |
| Amount | 1 |
| Quest-Line | d_rank_standing |
| Line-Order | 4 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2250 |
| Skill-XP | Enabled: True; COMBAT: 2750 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-standing)

## Full configuration record

```yaml
d_standing_4:
  Display-Name: '&fD-Rank: Dune Reaver Contract'
  Description:
  - '&7Defeat the world boss &eDune Reaver&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_STAR
  Type: KILL_BOSS
  Target: DUNE_REAVER
  Amount: 1
  Quest-Line: d_rank_standing
  Line-Order: 4
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2250
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2750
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
