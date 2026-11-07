# S-Rank: Worldtree Timber — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_supply_1`

## Objective

- Complete the Guild order for 1500 logs.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Worldtree Timber |
| Icon | WARPED_STEM |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 1500 |
| Quest-Line | s_rank_supply |
| Line-Order | 1 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 8400 |
| Skill-XP | Enabled: True; WOODCUTTING: 10500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-supply)

## Full configuration record

```yaml
s_supply_1:
  Display-Name: '&4&lS-Rank: Worldtree Timber'
  Description:
  - '&7Complete the Guild order for &e1500 logs&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: WARPED_STEM
  Type: CHOP_LOG
  Target: ANY
  Amount: 1500
  Quest-Line: s_rank_supply
  Line-Order: 1
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 8400
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 10500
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
