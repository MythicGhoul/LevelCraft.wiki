# A Vote For D-Rank — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `drank_votes`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | A Vote For D-Rank |
| Type | VOTE |
| Target | ANY |
| Amount | 20 |
| Quest-Line | drank |
| Line-Order | 11 |
| Permission-Tier | E |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: False; |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-drank)

## Full configuration record

```yaml
drank_votes:
  Display-Name: '&e&lA Vote For D-Rank'
  Type: VOTE
  Target: ANY
  Amount: 20
  Quest-Line: drank
  Line-Order: 11
  Permission-Tier: E
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: false
      Rewards: {}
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
