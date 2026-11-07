# Nether Thought That Scrap'd Make A Good Axe — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `brank_netherite_axes`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Nether Thought That Scrap'd Make A Good Axe |
| Type | SMITH_ITEM |
| Target | NETHERITE_AXE |
| Amount | 5 |
| Quest-Line | brank |
| Line-Order | 11 |
| Permission-Tier | C |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; SMITHING: 4500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-brank)

## Full configuration record

```yaml
brank_netherite_axes:
  Display-Name: '&9&lNether Thought That Scrap''d Make A Good Axe'
  Type: SMITH_ITEM
  Target: NETHERITE_AXE
  Amount: 5
  Quest-Line: brank
  Line-Order: 11
  Permission-Tier: C
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        SMITHING: 4500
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
