# First Blood — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `first_blood`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | First Blood |
| Type | KILL_MOB |
| Target | ZOMBIE |
| Amount | 15 |
| Quest-Line | starter |
| Line-Order | 6 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 200 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-starter)

## Full configuration record

```yaml
first_blood:
  Display-Name: '&4First Blood'
  Type: KILL_MOB
  Target: ZOMBIE
  Amount: 15
  Quest-Line: starter
  Line-Order: 6
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 200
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
