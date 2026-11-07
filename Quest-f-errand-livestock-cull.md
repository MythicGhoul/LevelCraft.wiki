# F-Rank: Livestock Cull — Quest

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Internal Quest ID:** `f_errand_livestock_cull`

## Objective

- Hunt 12 cows for the Guild kitchens.
- A modest contract for aspiring hunters.

| Setting | Value |
| --- | --- |
| Display-Name | F-Rank: Livestock Cull |
| Icon | BEEF |
| Type | KILL_MOB |
| Target | COW |
| Amount | 12 |
| Quest-Line | f_rank_errands |
| Line-Order | 4 |
| Permission-Tier | F |
| Repeatable | Yes |
| Required-Quests | None |

## Rewards

| Reward category | Configured reward |
| --- | --- |
| Economy | Enabled: True; 65 |
| Skill-XP | Enabled: True; HUNTING: 90 |
| Items | Enabled: False; None |
| Commands | Enabled: False; None |

[Return to questline](Questline-f-rank-errands)

## Full configuration record

```yaml
f_errand_livestock_cull:
  Display-Name: '&7F-Rank: Livestock Cull'
  Description:
  - '&7Hunt &612 cows &7for the Guild kitchens.'
  - '&8A modest contract for aspiring hunters.'
  Icon: BEEF
  Type: KILL_MOB
  Target: COW
  Amount: 12
  Quest-Line: f_rank_errands
  Line-Order: 4
  Permission-Tier: F
  Required-Quests: []
  Repeatable: true
  Rewards:
    Economy:
      Enabled: true
      Amount: 65
    Skill-XP:
      Enabled: true
      Rewards:
        HUNTING: 90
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
