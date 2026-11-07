# C-Rank: Frostfang Huntmaster Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_standing_4`

## Objective

- Defeat the world boss Frostfang Huntmaster.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Frostfang Huntmaster Contract |
| Icon | NETHER_STAR |
| Type | KILL_BOSS |
| Target | FROSTFANG_HUNTMASTER |
| Amount | 1 |
| Quest-Line | c_rank_standing |
| Line-Order | 4 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 4000 |
| Skill-XP | Enabled: True; COMBAT: 5000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-standing)

## Full configuration record

```yaml
c_standing_4:
  Display-Name: '&6C-Rank: Frostfang Huntmaster Contract'
  Description:
  - '&7Defeat the world boss &eFrostfang Huntmaster&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_STAR
  Type: KILL_BOSS
  Target: FROSTFANG_HUNTMASTER
  Amount: 1
  Quest-Line: c_rank_standing
  Line-Order: 4
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 4000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 5000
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
