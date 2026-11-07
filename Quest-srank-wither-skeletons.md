# Withering Heights — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `srank_wither_skeletons`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Withering Heights |
| Type | KILL_MOB |
| Target | WITHER_SKELETON |
| Amount | 500 |
| Quest-Line | srank |
| Line-Order | 2 |
| Permission-Tier | A |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 5500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-srank)

## Full configuration record

```yaml
srank_wither_skeletons:
  Display-Name: '&6&lWithering Heights'
  Type: KILL_MOB
  Target: WITHER_SKELETON
  Amount: 500
  Quest-Line: srank
  Line-Order: 2
  Permission-Tier: A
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
