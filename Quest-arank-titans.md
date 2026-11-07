# A Titanic Mistake — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `arank_titans`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | A Titanic Mistake |
| Type | KILL_BOSS |
| Target | INFERNAL_TITAN |
| Amount | 3 |
| Quest-Line | arank |
| Line-Order | 5 |
| Permission-Tier | B |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 5500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-arank)

## Full configuration record

```yaml
arank_titans:
  Display-Name: '&d&lA Titanic Mistake'
  Type: KILL_BOSS
  Target: INFERNAL_TITAN
  Amount: 3
  Quest-Line: arank
  Line-Order: 5
  Permission-Tier: B
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 5500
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
