# Vangaurd Farmer — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `vangaurdfarm`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Vangaurd Farmer |
| Type | HARVEST_CROP |
| Target | CARROTS |
| Amount | 200 |
| Quest-Line | greenthumb |
| Line-Order | 5 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; FARMING: 450 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-greenthumb)

## Full configuration record

```yaml
vangaurdfarm:
  Display-Name: '&aVangaurd Farmer'
  Type: HARVEST_CROP
  Target: CARROTS
  Amount: 200
  Quest-Line: greenthumb
  Line-Order: 5
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        FARMING: 450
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
