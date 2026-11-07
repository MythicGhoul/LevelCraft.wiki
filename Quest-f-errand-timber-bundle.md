# F-Rank: Timber Bundle — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_timber_bundle`

## Objective

- Chop 32 logs for Guild construction.
- Any common log will satisfy the order.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Timber Bundle |
| Icon | OAK_LOG |
| Type | CHOP_LOG |
| Target | ANY |
| Amount | 32 |
| Quest-Line | f_rank_errands |
| Line-Order | 7 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 75 |
| Skill-XP | Enabled: True; WOODCUTTING: 110 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_timber_bundle:
  Display-Name: '&7F-Rank: Timber Bundle'
  Description:
  - '&7Chop &632 logs &7for Guild construction.'
  - '&8Any common log will satisfy the order.'
  Icon: OAK_LOG
  Type: CHOP_LOG
  Target: ANY
  Amount: 32
  Quest-Line: f_rank_errands
  Line-Order: 7
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 75
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 110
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
