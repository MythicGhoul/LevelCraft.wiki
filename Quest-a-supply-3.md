# A-Rank: Champion Provisions — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_supply_3`

## Objective

- Complete the Guild order for 32 Golden Apple.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Champion Provisions |
| Icon | GOLDEN_APPLE |
| Type | CRAFT_ITEM |
| Target | GOLDEN_APPLE |
| Amount | 32 |
| Quest-Line | a_rank_supply |
| Line-Order | 3 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 7450 |
| Skill-XP | Enabled: True; CRAFTING: 9300 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-supply)

## Full configuration record

```yaml
a_supply_3:
  Display-Name: '&cA-Rank: Champion Provisions'
  Description:
  - '&7Complete the Guild order for &e32 Golden Apple&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: GOLDEN_APPLE
  Type: CRAFT_ITEM
  Target: GOLDEN_APPLE
  Amount: 32
  Quest-Line: a_rank_supply
  Line-Order: 3
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 7450
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 9300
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
