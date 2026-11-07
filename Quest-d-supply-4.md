# D-Rank: Forge Anvils — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_supply_4`

## Objective

- Complete the Guild order for 2 Anvil.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Forge Anvils |
| Icon | ANVIL |
| Type | CRAFT_ITEM |
| Target | ANVIL |
| Amount | 2 |
| Quest-Line | d_rank_supply |
| Line-Order | 4 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1600 |
| Skill-XP | Enabled: True; SMITHING: 1980 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-supply)

## Full configuration record

```yaml
d_supply_4:
  Display-Name: '&fD-Rank: Forge Anvils'
  Description:
  - '&7Complete the Guild order for &e2 Anvil&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ANVIL
  Type: CRAFT_ITEM
  Target: ANVIL
  Amount: 2
  Quest-Line: d_rank_supply
  Line-Order: 4
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1600
    Skill-XP:
      Enabled: true
      Rewards:
        SMITHING: 1980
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
