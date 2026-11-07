# Okay Yeah, This One Is Iron-ic — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `drank_smelt_iron`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Okay Yeah, This One Is Iron-ic |
| Type | SMELT_ITEM |
| Target | IRON_INGOT |
| Amount | 128 |
| Quest-Line | drank |
| Line-Order | 7 |
| Permission-Tier | E |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; SMITHING: 1000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-drank)

## Full configuration record

```yaml
drank_smelt_iron:
  Display-Name: '&2&lOkay Yeah, This One Is Iron-ic'
  Type: SMELT_ITEM
  Target: IRON_INGOT
  Amount: 128
  Quest-Line: drank
  Line-Order: 7
  Permission-Tier: E
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        SMITHING: 1000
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
