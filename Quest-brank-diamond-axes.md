# Now You're Gonna Die-Mon — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `brank_diamond_axes`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Now You're Gonna Die-Mon |
| Type | CRAFT_ITEM |
| Target | DIAMOND_AXE |
| Amount | 25 |
| Quest-Line | brank |
| Line-Order | 10 |
| Permission-Tier | C |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; CRAFTING: 3000, SMITHING: 1500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-brank)

## Full configuration record

```yaml
brank_diamond_axes:
  Display-Name: '&9&lNow You''re Gonna Die-Mon'
  Type: CRAFT_ITEM
  Target: DIAMOND_AXE
  Amount: 25
  Quest-Line: brank
  Line-Order: 10
  Permission-Tier: C
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        CRAFTING: 3000
        SMITHING: 1500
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
