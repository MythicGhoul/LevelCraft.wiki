# F-Rank: Coal Delivery — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_coal_delivery`

## Objective

- Mine 24 coal ore for the local forges.
- Steady work with a steady payout.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Coal Delivery |
| Icon | COAL |
| Type | MINE_BLOCK |
| Target | COAL_ORE |
| Amount | 24 |
| Quest-Line | f_rank_errands |
| Line-Order | 5 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 90 |
| Skill-XP | Enabled: True; MINING: 120 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_coal_delivery:
  Display-Name: '&7F-Rank: Coal Delivery'
  Description:
  - '&7Mine &824 coal ore &7for the local forges.'
  - '&8Steady work with a steady payout.'
  Icon: COAL
  Type: MINE_BLOCK
  Target: COAL_ORE
  Amount: 24
  Quest-Line: f_rank_errands
  Line-Order: 5
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 90
    Skill-XP:
      Enabled: true
      Rewards:
        MINING: 120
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
