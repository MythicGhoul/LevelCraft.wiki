# C-Rank: Secure Storage — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_supply_4`

## Objective

- Complete the Guild order for 8 Ender Chest.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Secure Storage |
| Icon | ENDER_CHEST |
| Type | CRAFT_ITEM |
| Target | ENDER_CHEST |
| Amount | 8 |
| Quest-Line | c_rank_supply |
| Line-Order | 4 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2900 |
| Skill-XP | Enabled: True; SMITHING: 3600 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-supply)

## Full configuration record

```yaml
c_supply_4:
  Display-Name: '&6C-Rank: Secure Storage'
  Description:
  - '&7Complete the Guild order for &e8 Ender Chest&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENDER_CHEST
  Type: CRAFT_ITEM
  Target: ENDER_CHEST
  Amount: 8
  Quest-Line: c_rank_supply
  Line-Order: 4
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2900
    Skill-XP:
      Enabled: true
      Rewards:
        SMITHING: 3600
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
