# F-Rank: Fresh Catch — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_fresh_catch`

## Objective

- Catch 8 fish for tonight's meal.
- The Guild pays a little for fresh supplies.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Fresh Catch |
| Icon | COD |
| Type | CATCH_FISH |
| Target | ANY |
| Amount | 8 |
| Quest-Line | f_rank_errands |
| Line-Order | 11 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 80 |
| Skill-XP | Enabled: True; FISHING: 110 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_fresh_catch:
  Display-Name: '&7F-Rank: Fresh Catch'
  Description:
  - '&7Catch &b8 fish &7for tonight''s meal.'
  - '&8The Guild pays a little for fresh supplies.'
  Icon: COD
  Type: CATCH_FISH
  Target: ANY
  Amount: 8
  Quest-Line: f_rank_errands
  Line-Order: 11
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 80
    Skill-XP:
      Enabled: true
      Rewards:
        FISHING: 110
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
