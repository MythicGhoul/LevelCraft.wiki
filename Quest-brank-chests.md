# Storage? What's That? — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `brank_chests`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Storage? What's That? |
| Type | CRAFT_ITEM |
| Target | CHEST |
| Amount | 1000 |
| Quest-Line | brank |
| Line-Order | 9 |
| Permission-Tier | C |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; CRAFTING: 2500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-brank)

## Full configuration record

```yaml
brank_chests:
  Display-Name: '&9&lStorage? What''s That?'
  Type: CRAFT_ITEM
  Target: CHEST
  Amount: 1000
  Quest-Line: brank
  Line-Order: 9
  Permission-Tier: C
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 2500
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
