# Well That Really Spruce'd The Place Up — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `brank_spruce`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Well That Really Spruce'd The Place Up |
| Type | CHOP_LOG |
| Target | SPRUCE_LOG |
| Amount | 2500 |
| Quest-Line | brank |
| Line-Order | 7 |
| Permission-Tier | C |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; WOODCUTTING: 3250 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-brank)

## Full configuration record

```yaml
brank_spruce:
  Display-Name: '&9&lWell That Really Spruce''d The Place Up'
  Type: CHOP_LOG
  Target: SPRUCE_LOG
  Amount: 2500
  Quest-Line: brank
  Line-Order: 7
  Permission-Tier: C
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        WOODCUTTING: 3250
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
