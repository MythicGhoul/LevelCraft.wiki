# B-Rank: Elite Provisions — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `b_supply_3`

## Objective

- Complete the Guild order for 16 Golden Apple.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank: Elite Provisions |
| Icon | GOLDEN_APPLE |
| Type | CRAFT_ITEM |
| Target | GOLDEN_APPLE |
| Amount | 16 |
| Quest-Line | b_rank_supply |
| Line-Order | 3 |
| Permission-Tier | B |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 4350 |
| Skill-XP | Enabled: True; CRAFTING: 5425 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-b-rank-supply)

## Full configuration record

```yaml
b_supply_3:
  Display-Name: '&9B-Rank: Elite Provisions'
  Description:
  - '&7Complete the Guild order for &e16 Golden Apple&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLDEN_APPLE
  Type: CRAFT_ITEM
  Target: GOLDEN_APPLE
  Amount: 16
  Quest-Line: b_rank_supply
  Line-Order: 3
  Permission-Tier: B
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 4350
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 5425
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
