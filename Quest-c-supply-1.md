# C-Rank: Heartland Timber — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_supply_1`

## Objective

- Complete the Guild order for 384 logs.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Heartland Timber |
| Icon | DARK_OAK_LOG |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 384 |
| Quest-Line | c_rank_supply |
| Line-Order | 1 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1700 |
| Skill-XP | Enabled: True; WOODCUTTING: 2100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-supply)

## Full configuration record

```yaml
c_supply_1:
  Display-Name: '&6C-Rank: Heartland Timber'
  Description:
  - '&7Complete the Guild order for &e384 logs&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: DARK_OAK_LOG
  Type: CHOP_LOG
  Target: ANY
  Amount: 384
  Quest-Line: c_rank_supply
  Line-Order: 1
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1700
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 2100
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
