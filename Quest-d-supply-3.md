# D-Rank: Archive Expansion — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_supply_3`

## Objective

- Complete the Guild order for 16 Bookshelf.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Archive Expansion |
| Icon | BOOKSHELF |
| Type | CRAFT_ITEM |
| Target | BOOKSHELF |
| Amount | 16 |
| Quest-Line | d_rank_supply |
| Line-Order | 3 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1400 |
| Skill-XP | Enabled: True; CRAFTING: 1705 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-supply)

## Full configuration record

```yaml
d_supply_3:
  Display-Name: '&fD-Rank: Archive Expansion'
  Description:
  - '&7Complete the Guild order for &e16 Bookshelf&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: BOOKSHELF
  Type: CRAFT_ITEM
  Target: BOOKSHELF
  Amount: 16
  Quest-Line: d_rank_supply
  Line-Order: 3
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1400
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 1705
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
