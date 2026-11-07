# A-Rank: Evoker Eradication — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_hunt_1`

## Objective

- Defeat 65 Evoker.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Evoker Eradication |
| Icon | TOTEM_OF_UNDYING |
| Type | KILL_MOB |
| Target | EVOKER |
| Amount | 65 |
| Quest-Line | a_rank_hunts |
| Line-Order | 1 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 5050 |
| Skill-XP | Enabled: True; COMBAT: 6000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-hunts)

## Full configuration record

```yaml
a_hunt_1:
  Display-Name: '&cA-Rank: Evoker Eradication'
  Description:
  - '&7Defeat &e65 Evoker&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: TOTEM_OF_UNDYING
  Type: KILL_MOB
  Target: EVOKER
  Amount: 65
  Quest-Line: a_rank_hunts
  Line-Order: 1
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 5050
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 6000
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
