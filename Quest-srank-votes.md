# The People Have Spoken — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `srank_votes`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | The People Have Spoken |
| Type | VOTE |
| Target | ANY |
| Amount | 150 |
| Quest-Line | srank |
| Line-Order | 11 |
| Permission-Tier | A |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: False; |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-srank)

## Full configuration record

```yaml
srank_votes:
  Display-Name: '&e&lThe People Have Spoken'
  Type: VOTE
  Target: ANY
  Amount: 150
  Quest-Line: srank
  Line-Order: 11
  Permission-Tier: A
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
