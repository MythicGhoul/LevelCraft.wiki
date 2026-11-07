# C-Rank • Guild Provisioning — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `c_rank_supply`

- Logging, farming and crafting orders for the Guild.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | C-Rank • Guild Provisioning |
| Icon | GOLDEN_HOE |
| Slot | 39 |
| Sequential | Yes |
| Permission-Tier | C |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [C-Rank: Heartland Timber](Quest-c-supply-1) | CHOP_LOG | ANY | 384 |
| 2 | [C-Rank: Caravan Produce](Quest-c-supply-2) | HARVEST_CROP | CARROTS | 384 |
| 3 | [C-Rank: Enchanting Hall](Quest-c-supply-3) | CRAFT_ITEM | ENCHANTING_TABLE | 2 |
| 4 | [C-Rank: Secure Storage](Quest-c-supply-4) | CRAFT_ITEM | ENDER_CHEST | 8 |

## Exact questline configuration

```yaml
c_rank_supply:
  Display-Name: '&6C-Rank • Guild Provisioning'
  Description:
  - '&7Logging, farming and crafting orders for the Guild.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: GOLDEN_HOE
  Slot: 39
  Sequential: true
  Permission-Tier: C
  Quests:
  - c_supply_1
  - c_supply_2
  - c_supply_3
  - c_supply_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
