# It's Too Early For Them There Horns! — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `crank_raids`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | It's Too Early For Them There Horns! |
| Type | STATISTIC |
| Target | RAID_WIN |
| Amount | 10 |
| Quest-Line | crank |
| Line-Order | 8 |
| Permission-Tier | D |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; EXPLORATION: 1500, COMBAT: 1500 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-crank)

## Full configuration record

```yaml
crank_raids:
  Display-Name: '&b&lIt''s Too Early For Them There Horns!'
  Type: STATISTIC
  Target: RAID_WIN
  Amount: 10
  Quest-Line: crank
  Line-Order: 8
  Permission-Tier: D
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        EXPLORATION: 1500
        COMBAT: 1500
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
