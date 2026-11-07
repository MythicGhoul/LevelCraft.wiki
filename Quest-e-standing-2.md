# E-Rank: Guild Contribution — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_standing_2`

## Objective

- Pay 10,000 coins through Vault.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Guild Contribution |
| Icon | GOLD_INGOT |
| Type | PAY_MONEY |
| Target | ANY |
| Amount | 10000 |
| Quest-Line | e_rank_standing |
| Line-Order | 2 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; CRAFTING: 420, SMITHING: 420 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-standing)

## Full configuration record

```yaml
e_standing_2:
  Display-Name: '&bE-Rank: Guild Contribution'
  Description:
  - '&7Pay &e10,000 coins&7 through Vault.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLD_INGOT
  Type: PAY_MONEY
  Target: ANY
  Amount: 10000
  Quest-Line: e_rank_standing
  Line-Order: 2
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 420
        SMITHING: 420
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
