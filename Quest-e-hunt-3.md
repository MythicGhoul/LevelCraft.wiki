# E-Rank: Webbed Roads — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_hunt_3`

## Objective

- Defeat 40 Spider.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Webbed Roads |
| Icon | SPIDER_EYE |
| Type | KILL_MOB |
| Target | SPIDER |
| Amount | 40 |
| Quest-Line | e_rank_hunts |
| Line-Order | 3 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 800 |
| Skill-XP | Enabled: True; COMBAT: 840 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-hunts)

## Full configuration record

```yaml
e_hunt_3:
  Display-Name: '&bE-Rank: Webbed Roads'
  Description:
  - '&7Defeat &e40 Spider&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: SPIDER_EYE
  Type: KILL_MOB
  Target: SPIDER
  Amount: 40
  Quest-Line: e_rank_hunts
  Line-Order: 3
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 800
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 840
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
