# S-Rank: Heroic Provisions — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_supply_3`

## Objective

- Complete the Guild order for 64 Golden Apple.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Heroic Provisions |
| Icon | ENCHANTED_GOLDEN_APPLE |
| Type | CRAFT_ITEM |
| Target | GOLDEN_APPLE |
| Amount | 64 |
| Quest-Line | s_rank_supply |
| Line-Order | 3 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 12400 |
| Skill-XP | Enabled: True; CRAFTING: 15500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-supply)

## Full configuration record

```yaml
s_supply_3:
  Display-Name: '&4&lS-Rank: Heroic Provisions'
  Description:
  - '&7Complete the Guild order for &e64 Golden Apple&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTED_GOLDEN_APPLE
  Type: CRAFT_ITEM
  Target: GOLDEN_APPLE
  Amount: 64
  Quest-Line: s_rank_supply
  Line-Order: 3
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 12400
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 15500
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
