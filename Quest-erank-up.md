# Rank Up Promotion — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `erank_up`

## Objective

No free-text description is defined in `quests.yml`.

| Setting | Value |
| --- | --- |
| Display-Name | Rank Up Promotion |
| Type | KILL_BOSS |
| Target | E_RANK_PROMO |
| Amount | 1 |
| Quest-Line | erank |
| Line-Order | 8 |
| Permission-Tier | F |
| Repeatable | No |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: False; 0 |
| Skill-XP | Enabled: True; COMBAT: 1000 |
| Items | Enabled: False; None |
| Commands | Enabled: True; msg %player% Congratulations on finishing your exam! You are now E-Rank, manuadd %player% e-rank, crate key givem %player% artifact 1, lc admin item %player% BOW rare, bcast Congratulations %player%, for reaching E-Rank., manudelp %player% essentials.warps.Boss-E-Rank, manload |

**Note:** command rewards depend on installed external plugins or command syntax; this Wiki reproduces their configured form and does not guarantee the external command exists.

[Return to questline](Questline-erank)

## Full configuration record

```yaml
erank_up:
  Display-Name: '&6&lRank Up Promotion'
  Type: KILL_BOSS
  Target: E_RANK_PROMO
  Amount: 1
  Quest-Line: erank
  Line-Order: 8
  Permission-Tier: F
  Repeatable: false
  Rewards:
    Economy:
      Enabled: false
      Amount: 0
    Skill-XP:
      Enabled: true
      Rewards:
        COMBAT: 1000
    Items:
      Enabled: false
      Rewards: []
    Commands:
      Enabled: true
      Rewards:
      - msg %player% Congratulations on finishing your exam! You are now &bE-Rank
      - manuadd %player% e-rank
      - crate key givem %player% artifact 1
      - lc admin item %player% BOW rare
      - bcast Congratulations %player%, for reaching E-Rank.
      - manudelp %player% essentials.warps.Boss-E-Rank
      - manload
```

[Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
