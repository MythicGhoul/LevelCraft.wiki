# Supple Sourdough — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `erank_bread1`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Supple Sourdough |
| Type | CRAFT_ITEM |
| Target | BREAD |
| Amount | 10 |
| Quest-Line | erank |
| Line-Order | 2 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; CRAFTING: 100, FARMING: 100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-erank)

## Full configuration record

```yaml
erank_bread1:
  Display-Name: '&b&lSupple Sourdough'
  Type: CRAFT_ITEM
  Target: BREAD
  Amount: 10
  Quest-Line: erank
  Line-Order: 2
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 100
        FARMING: 100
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
