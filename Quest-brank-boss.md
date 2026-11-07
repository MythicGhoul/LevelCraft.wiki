# B Is For Back, Foul Demon!!!! — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `brank_boss`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | B Is For Back, Foul Demon!!!! |
| Type | KILL_BOSS |
| Target | B_RANK_PROMO |
| Amount | 1 |
| Quest-Line | brank |
| Line-Order | 14 |
| Permission-Tier | C |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 5000 |
| Items | Enabled: False; None |
| Commands | Enabled: True; msg %player% Congratulations on finishing your exam! You are now B-Rank, manuadd %player% b-rank, crate key givem %player% artifact 3, bcast Congratulations %player%, for reaching B-Rank., manudelp %player% essentials.warps.Boss-B-Rank, manload |

**Note:** command rewards depend on installed external plugins or command syntax; this Wiki reproduces their configured form and does not guarantee the external command exists.

[Return to questline](Questline-brank)

## Full configuration record

```yaml
brank_boss:
  Display-Name: '&9&lB Is For Back, Foul Demon!!!!'
  Type: KILL_BOSS
  Target: B_RANK_PROMO
  Amount: 1
  Quest-Line: brank
  Line-Order: 14
  Permission-Tier: C
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 5000
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: true
      Rewards:
      - msg %player% Congratulations on finishing your exam! You are now &9B-Rank
      - manuadd %player% b-rank
      - crate key givem %player% artifact 3
      - bcast Congratulations %player%, for reaching B-Rank.
      - manudelp %player% essentials.warps.Boss-B-Rank
      - manload
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
