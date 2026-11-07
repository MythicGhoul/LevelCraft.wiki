# S Is For Send Help! — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `srank_boss`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | S Is For Send Help! |
| Type | KILL_BOSS |
| Target | S_RANK_PROMO |
| Amount | 1 |
| Quest-Line | srank |
| Line-Order | 12 |
| Permission-Tier | A |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 10000 |
| Items | Enabled: False; None |
| Commands | Enabled: True; msg %player% Congratulations on finishing the final exam! You are now S-Rank, manuadd %player% s-rank, crate key givem %player% artifact 5, bcast Congratulations %player%, for reaching the legendary S-Rank!, manudelp %player% essentials.warps.Boss-S-Rank, manload |

**Note:** command rewards depend on installed external plugins or command syntax; this Wiki reproduces their configured form and does not guarantee the external command exists.

[Return to questline](Questline-srank)

## Full configuration record

```yaml
srank_boss:
  Display-Name: '&6&lS Is For Send Help!'
  Type: KILL_BOSS
  Target: S_RANK_PROMO
  Amount: 1
  Quest-Line: srank
  Line-Order: 12
  Permission-Tier: A
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 10000
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: true
      Rewards:
      - msg %player% Congratulations on finishing the final exam! You are now &6S-Rank
      - manuadd %player% s-rank
      - crate key givem %player% artifact 5
      - bcast Congratulations %player%, for reaching the legendary S-Rank!
      - manudelp %player% essentials.warps.Boss-S-Rank
      - manload
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
