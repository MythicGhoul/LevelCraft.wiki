# C-Rank: Raid Suppression — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `c_hunt_1`

## Objective

- Defeat 100 Pillager.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank: Raid Suppression |
| Icon | CROSSBOW |
| Type | KILL_MOB |
| Target | PILLAGER |
| Amount | 100 |
| Quest-Line | c_rank_hunts |
| Line-Order | 1 |
| Permission-Tier | C |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 1700 |
| Skill-XP | Enabled: True; COMBAT: 2000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-c-rank-hunts)

## Full configuration record

```yaml
c_hunt_1:
  Display-Name: '&6C-Rank: Raid Suppression'
  Description:
  - '&7Defeat &e100 Pillager&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: CROSSBOW
  Type: KILL_MOB
  Target: PILLAGER
  Amount: 100
  Quest-Line: c_rank_hunts
  Line-Order: 1
  Permission-Tier: C
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 1700
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2000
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
