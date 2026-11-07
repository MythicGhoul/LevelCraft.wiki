# C-Rank: Guild Contribution — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_standing_2`

## Objective

- Pay 50,000 coins through Vault.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Guild Contribution |
| Icon | GOLD_INGOT |
| Type | PAY_MONEY |
| Target | ANY |
| Amount | 50000 |
| Quest-Line | c_rank_standing |
| Line-Order | 2 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; CRAFTING: 1400, SMITHING: 1400 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-standing)

## Full configuration record

```yaml
c_standing_2:
  Display-Name: '&6C-Rank: Guild Contribution'
  Description:
  - '&7Pay &e50,000 coins&7 through Vault.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLD_INGOT
  Type: PAY_MONEY
  Target: ANY
  Amount: 50000
  Quest-Line: c_rank_standing
  Line-Order: 2
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 1400
        SMITHING: 1400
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
