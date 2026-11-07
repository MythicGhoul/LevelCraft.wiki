# D-Rank: Fortification Timber — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `d_supply_1`

## Objective

- Complete the Guild order for 256 logs.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank: Fortification Timber |
| Icon | SPRUCE_LOG |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 256 |
| Quest-Line | d_rank_supply |
| Line-Order | 1 |
| Permission-Tier | D |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 950 |
| Skill-XP | Enabled: True; WOODCUTTING: 1155 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-d-rank-supply)

## Full configuration record

```yaml
d_supply_1:
  Display-Name: '&fD-Rank: Fortification Timber'
  Description:
  - '&7Complete the Guild order for &e256 logs&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SPRUCE_LOG
  Type: CHOP_LOG
  Target: ANY
  Amount: 256
  Quest-Line: d_rank_supply
  Line-Order: 1
  Permission-Tier: D
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 950
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 1155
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
