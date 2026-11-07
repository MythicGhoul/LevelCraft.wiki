# C-Rank: Axe Guard — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_hunt_2`

## Objective

- Defeat 55 Vindicator.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Axe Guard |
| Icon | IRON_AXE |
| Type | KILL_MOB |
| Target | VINDICATOR |
| Amount | 55 |
| Quest-Line | c_rank_hunts |
| Line-Order | 2 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 2100 |
| Skill-XP | Enabled: True; COMBAT: 2400 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-hunts)

## Full configuration record

```yaml
c_hunt_2:
  Display-Name: '&6C-Rank: Axe Guard'
  Description:
  - '&7Defeat &e55 Vindicator&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: IRON_AXE
  Type: KILL_MOB
  Target: VINDICATOR
  Amount: 55
  Quest-Line: c_rank_hunts
  Line-Order: 2
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 2100
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2400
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
