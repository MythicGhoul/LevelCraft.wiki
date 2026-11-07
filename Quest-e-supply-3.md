# E-Rank: Guild Rations — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_supply_3`

## Objective

- Complete the Guild order for 32 Bread.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Guild Rations |
| Icon | BREAD |
| Type | CRAFT_ITEM |
| Target | BREAD |
| Amount | 32 |
| Quest-Line | e_rank_supply |
| Line-Order | 3 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 800 |
| Skill-XP | Enabled: True; CRAFTING: 930 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-supply)

## Full configuration record

```yaml
e_supply_3:
  Display-Name: '&bE-Rank: Guild Rations'
  Description:
  - '&7Complete the Guild order for &e32 Bread&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: BREAD
  Type: CRAFT_ITEM
  Target: BREAD
  Amount: 32
  Quest-Line: e_rank_supply
  Line-Order: 3
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 800
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 930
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
