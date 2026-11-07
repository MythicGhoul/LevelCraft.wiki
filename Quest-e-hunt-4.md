# E-Rank: Powder Watch — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_hunt_4`

## Objective

- Defeat 30 Creeper.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Powder Watch |
| Icon | GUNPOWDER |
| Type | KILL_MOB |
| Target | CREEPER |
| Amount | 30 |
| Quest-Line | e_rank_hunts |
| Line-Order | 4 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 900 |
| Skill-XP | Enabled: True; COMBAT: 960 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-hunts)

## Full configuration record

```yaml
e_hunt_4:
  Display-Name: '&bE-Rank: Powder Watch'
  Description:
  - '&7Defeat &e30 Creeper&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: GUNPOWDER
  Type: KILL_MOB
  Target: CREEPER
  Amount: 30
  Quest-Line: e_rank_hunts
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
        COMBAT: 960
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
