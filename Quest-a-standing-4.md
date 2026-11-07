# A-Rank: Infernal Titan Contract — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `a_standing_4`

## Objective

- Defeat the world boss Infernal Titan.
- Complete this contract to advance the questline.

| Setting | Value |
| --- | --- |
| Display-Name | A-Rank: Infernal Titan Contract |
| Icon | NETHER_STAR |
| Type | KILL_BOSS |
| Target | INFERNAL_TITAN |
| Amount | 1 |
| Quest-Line | a_rank_standing |
| Line-Order | 4 |
| Permission-Tier | A |
| Repeatable | No |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 12000 |
| Skill-XP | Enabled: True; COMBAT: 15000 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-a-rank-standing)

## Full configuration record

```yaml
a_standing_4:
  Display-Name: '&cA-Rank: Infernal Titan Contract'
  Description:
  - '&7Defeat the world boss &eInfernal Titan&7.'
  - '&8Complete this contract to advance the questline.'
  Icon: NETHER_STAR
  Type: KILL_BOSS
  Target: INFERNAL_TITAN
  Amount: 1
  Quest-Line: a_rank_standing
  Line-Order: 4
  Permission-Tier: A
  Required-Quests: []
  Repeatable: false
  Rewards:
    Economy:
      Enabled: true
      Amount: 12000
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 15000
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
