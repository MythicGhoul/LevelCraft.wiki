# D Stands For Don't Touch MEE!! — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `drank_boss`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | D Stands For Don't Touch MEE!! |
| Type | KILL_BOSS |
| Target | D_RANK_PROMO |
| Amount | 1 |
| Quest-Line | drank |
| Line-Order | 12 |
| Permission-Tier | E |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 2500 |
| Items | Enabled: False; None |
| Commands | Enabled: True; msg %player% Congratulations on finishing your exam! You are now D-Rank, manuadd %player% d-rank, crate key givem %player% artifact 1, bcast Congratulations %player%, for reaching D-Rank., manudelp %player% essentials.warps.Boss-D-Rank, manload |

**Note:** command rewards depend on installed external plugins or command syntax; this Wiki reproduces their configured form and does not guarantee the external command exists.

[Return to questline](Questline-drank)

## Full configuration record

```yaml
drank_boss:
  Display-Name: '&2&lD Stands For Don''t Touch MEE!!'
  Type: KILL_BOSS
  Target: D_RANK_PROMO
  Amount: 1
  Quest-Line: drank
  Line-Order: 12
  Permission-Tier: E
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 2500
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: true
      Rewards:
      - msg %player% Congratulations on finishing your exam! You are now &2D-Rank
      - manuadd %player% d-rank
      - crate key givem %player% artifact 1
      - bcast Congratulations %player%, for reaching D-Rank.
      - manudelp %player% essentials.warps.Boss-D-Rank
      - manload
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
