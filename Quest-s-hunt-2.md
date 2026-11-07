# S-Rank: Void Extermination — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `s_hunt_2`

## Objective

- Defeat 350 Enderman.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | S-Rank: Void Extermination |
| Icon | ENDER_EYE |
| Type | KILL_MOB |
| Target | ENDERMAN |
| Amount | 350 |
| Quest-Line | s_rank_hunts |
| Line-Order | 2 |
| Permission-Tier | S |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 10400 |
| Skill-XP | Enabled: True; COMBAT: 12000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-s-rank-hunts)

## Full configuration record

```yaml
s_hunt_2:
  Display-Name: '&4&lS-Rank: Void Extermination'
  Description:
  - '&7Defeat &e350 Enderman&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: ENDER_EYE
  Type: KILL_MOB
  Target: ENDERMAN
  Amount: 350
  Quest-Line: s_rank_hunts
  Line-Order: 2
  Permission-Tier: S
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 10400
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 12000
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
