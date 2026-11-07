# B-Rank: Frost Warden Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_standing_4`

## Objective

- Defeat the world boss Frost Warden.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Frost Warden Contract |
| Icon | NETHER_STAR |
| Type | KILL_BOSS |
| Target | FROST_WARDEN |
| Amount | 1 |
| Quest-Line | b_rank_standing |
| Line-Order | 4 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 7000 |
| Skill-XP | Enabled: True; COMBAT: 8750 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-standing)

## Full configuration record

```yaml
b_standing_4:
  Display-Name: '&9B-Rank: Frost Warden Contract'
  Description:
  - '&7Defeat the world boss &eFrost Warden&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_STAR
  Type: KILL_BOSS
  Target: FROST_WARDEN
  Amount: 1
  Quest-Line: b_rank_standing
  Line-Order: 4
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 7000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 8750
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
