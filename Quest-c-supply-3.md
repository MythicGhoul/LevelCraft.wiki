# C-Rank: Enchanting Hall — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_supply_3`

## Objective

- Complete the Guild order for 2 Enchanting Table.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Enchanting Hall |
| Icon | ENCHANTING_TABLE |
| Type | CRAFT_ITEM |
| Target | ENCHANTING_TABLE |
| Amount | 2 |
| Quest-Line | c_rank_supply |
| Line-Order | 3 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2500 |
| Skill-XP | Enabled: True; CRAFTING: 3100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-supply)

## Full configuration record

```yaml
c_supply_3:
  Display-Name: '&6C-Rank: Enchanting Hall'
  Description:
  - '&7Complete the Guild order for &e2 Enchanting Table&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENCHANTING_TABLE
  Type: CRAFT_ITEM
  Target: ENCHANTING_TABLE
  Amount: 2
  Quest-Line: c_rank_supply
  Line-Order: 3
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2500
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 3100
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
