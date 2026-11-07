# I Cast Everything — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `srank_spells`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | I Cast Everything |
| Type | CAST_SPELL |
| Target | ANY |
| Amount | 1500 |
| Quest-Line | srank |
| Line-Order | 6 |
| Permission-Tier | A |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; SORCERY: 6500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-srank)

## Full configuration record

```yaml
srank_spells:
  Display-Name: '&6&lI Cast Everything'
  Type: CAST_SPELL
  Target: ANY
  Amount: 1500
  Quest-Line: srank
  Line-Order: 6
  Permission-Tier: A
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        SORCERY: 6500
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
