# E-Rank: Militia Shields — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_supply_4`

## Objective

- Complete the Guild order for 2 Shield.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Militia Shields |
| Icon | SHIELD |
| Type | CRAFT_ITEM |
| Target | SHIELD |
| Amount | 2 |
| Quest-Line | e_rank_supply |
| Line-Order | 4 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 900 |
| Skill-XP | Enabled: True; SMITHING: 1080 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-supply)

## Full configuration record

```yaml
e_supply_4:
  Display-Name: '&bE-Rank: Militia Shields'
  Description:
  - '&7Complete the Guild order for &e2 Shield&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SHIELD
  Type: CRAFT_ITEM
  Target: SHIELD
  Amount: 2
  Quest-Line: e_rank_supply
  Line-Order: 4
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 900
    Skill-XP:
      Enabled: true
      Rewards:
        SMITHING: 1080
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
