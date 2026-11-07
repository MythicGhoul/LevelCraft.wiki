# E-Rank: Bone Patrol — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `e_hunt_2`

## Objective

- Defeat 40 Skeleton.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | E-Rank: Bone Patrol |
| Icon | BONE |
| Type | KILL_MOB |
| Target | SKELETON |
| Amount | 40 |
| Quest-Line | e_rank_hunts |
| Line-Order | 2 |
| Permission-Tier | E |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 650 |
| Skill-XP | Enabled: True; COMBAT: 720 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-e-rank-hunts)

## Full configuration record

```yaml
e_hunt_2:
  Display-Name: '&bE-Rank: Bone Patrol'
  Description:
  - '&7Defeat &e40 Skeleton&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: BONE
  Type: KILL_MOB
  Target: SKELETON
  Amount: 40
  Quest-Line: e_rank_hunts
  Line-Order: 2
  Permission-Tier: E
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 650
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 720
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
