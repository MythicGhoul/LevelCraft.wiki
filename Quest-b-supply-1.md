# B-Rank: Warfront Timber — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_supply_1`

## Objective

- Complete the Guild order for 640 logs.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Warfront Timber |
| Icon | MANGROVE_LOG |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 640 |
| Quest-Line | b_rank_supply |
| Line-Order | 1 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2950 |
| Skill-XP | Enabled: True; WOODCUTTING: 3675 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-supply)

## Full configuration record

```yaml
b_supply_1:
  Display-Name: '&9B-Rank: Warfront Timber'
  Description:
  - '&7Complete the Guild order for &e640 logs&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: MANGROVE_LOG
  Type: CHOP_LOG
  Target: ANY
  Amount: 640
  Quest-Line: b_rank_supply
  Line-Order: 1
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2950
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 3675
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
