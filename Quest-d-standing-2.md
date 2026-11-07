# D-Rank: Guild Contribution — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_standing_2`

## Objective

- Pay 25,000 coins through Vault.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Guild Contribution |
| Icon | GOLD_INGOT |
| Type | PAY_MONEY |
| Target | ANY |
| Amount | 25000 |
| Quest-Line | d_rank_standing |
| Line-Order | 2 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; CRAFTING: 770, SMITHING: 770 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-standing)

## Full configuration record

```yaml
d_standing_2:
  Display-Name: '&fD-Rank: Guild Contribution'
  Description:
  - '&7Pay &e25,000 coins&7 through Vault.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLD_INGOT
  Type: PAY_MONEY
  Target: ANY
  Amount: 25000
  Quest-Line: d_rank_standing
  Line-Order: 2
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 770
        SMITHING: 770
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
