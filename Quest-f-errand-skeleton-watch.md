# F-Rank: Skeleton Watch — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_skeleton_watch`

## Objective

- Defeat 10 skeletons roaming the roads.
- Keep travellers safe for a small reward.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Skeleton Watch |
| Icon | BONE |
| Type | KILL_MOB |
| Target | SKELETON |
| Amount | 10 |
| Quest-Line | f_rank_errands |
| Line-Order | 2 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 75 |
| Skill-XP | Enabled: True; COMBAT: 100 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_skeleton_watch:
  Display-Name: '&7F-Rank: Skeleton Watch'
  Description:
  - '&7Defeat &f10 skeletons &7roaming the roads.'
  - '&8Keep travellers safe for a small reward.'
  Icon: BONE
  Type: KILL_MOB
  Target: SKELETON
  Amount: 10
  Quest-Line: f_rank_errands
  Line-Order: 2
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 75
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 100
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
