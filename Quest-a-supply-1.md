# A-Rank: Citadel Timber — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_supply_1`

## Objective

- Complete the Guild order for 960 logs.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Citadel Timber |
| Icon | CHERRY_LOG |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 960 |
| Quest-Line | a_rank_supply |
| Line-Order | 1 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 5050 |
| Skill-XP | Enabled: True; WOODCUTTING: 6300 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-supply)

## Full configuration record

```yaml
a_supply_1:
  Display-Name: '&cA-Rank: Citadel Timber'
  Description:
  - '&7Complete the Guild order for &e960 logs&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CHERRY_LOG
  Type: CHOP_LOG
  Target: ANY
  Amount: 960
  Quest-Line: a_rank_supply
  Line-Order: 1
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 5050
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 6300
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
