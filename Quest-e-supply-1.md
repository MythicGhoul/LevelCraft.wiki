# E-Rank: Timber for Shelter — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_supply_1`

## Objective

- Complete the Guild order for 128 logs.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Timber for Shelter |
| Icon | OAK_LOG |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 128 |
| Quest-Line | e_rank_supply |
| Line-Order | 1 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 500 |
| Skill-XP | Enabled: True; WOODCUTTING: 630 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-supply)

## Full configuration record

```yaml
e_supply_1:
  Display-Name: '&bE-Rank: Timber for Shelter'
  Description:
  - '&7Complete the Guild order for &e128 logs&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: OAK_LOG
  Type: CHOP_LOG
  Target: ANY
  Amount: 128
  Quest-Line: e_rank_supply
  Line-Order: 1
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 500
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 630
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
