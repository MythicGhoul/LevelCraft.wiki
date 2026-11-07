# Explosive Whispers — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `erank_creeper`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Explosive Whispers |
| Type | KILL_MOB |
| Target | CREEPER |
| Amount | 25 |
| Quest-Line | erank |
| Line-Order | 4 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 250 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-erank)

## Full configuration record

```yaml
erank_creeper:
  Display-Name: '&b&lExplosive Whispers'
  Type: KILL_MOB
  Target: CREEPER
  Amount: 25
  Quest-Line: erank
  Line-Order: 4
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 250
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
