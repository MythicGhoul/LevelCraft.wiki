# B-Rank: Guild Contribution — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_standing_2`

## Objective

- Pay 100,000 coins through Vault.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Guild Contribution |
| Icon | GOLD_INGOT |
| Type | PAY_MONEY |
| Target | ANY |
| Amount | 100000 |
| Quest-Line | b_rank_standing |
| Line-Order | 2 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; CRAFTING: 2450, SMITHING: 2450 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-standing)

## Full configuration record

```yaml
b_standing_2:
  Display-Name: '&9B-Rank: Guild Contribution'
  Description:
  - '&7Pay &e100,000 coins&7 through Vault.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLD_INGOT
  Type: PAY_MONEY
  Target: ANY
  Amount: 100000
  Quest-Line: b_rank_standing
  Line-Order: 2
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 2450
        SMITHING: 2450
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
