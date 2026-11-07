# D-Rank • Guild Provisioning — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `d_rank_supply`

- Logging, farming and crafting orders for the Guild.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | D-Rank • Guild Provisioning |
| Icon | GOLDEN_HOE |
| Slot | 30 |
| Sequential | Yes |
| Permission-Tier | D |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [D-Rank: Fortification Timber](Quest-d-supply-1) | CHOP_LOG | ANY | 256 |
| 2 | [D-Rank: Potato Stores](Quest-d-supply-2) | HARVEST_CROP | POTATOES | 256 |
| 3 | [D-Rank: Archive Expansion](Quest-d-supply-3) | CRAFT_ITEM | BOOKSHELF | 16 |
| 4 | [D-Rank: Forge Anvils](Quest-d-supply-4) | CRAFT_ITEM | ANVIL | 2 |

## Exact questline configuration

```yaml
d_rank_supply:
  Display-Name: '&fD-Rank • Guild Provisioning'
  Description:
  - '&7Logging, farming and crafting orders for the Guild.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: GOLDEN_HOE
  Slot: 30
  Sequential: true
  Permission-Tier: D
  Quests:
  - d_supply_1
  - d_supply_2
  - d_supply_3
  - d_supply_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
