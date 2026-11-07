# B-Rank • Guild Provisioning — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `b_rank_supply`

- Logging, farming and crafting orders for the Guild.
- Objectives rise from introductory to elite within this rank.

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | B-Rank • Guild Provisioning |
| Icon | GOLDEN_HOE |
| Slot | 12 |
| Sequential | Yes |
| Permission-Tier | B |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [B-Rank: Warfront Timber](Quest-b-supply-1) | CHOP_LOG | ANY | 640 |
| 2 | [B-Rank: Alchemical Stores](Quest-b-supply-2) | HARVEST_CROP | NETHER_WART | 512 |
| 3 | [B-Rank: Elite Provisions](Quest-b-supply-3) | CRAFT_ITEM | GOLDEN_APPLE | 16 |
| 4 | [B-Rank: Anchor Reserve](Quest-b-supply-4) | CRAFT_ITEM | RESPAWN_ANCHOR | 4 |

## Exact questline configuration

```yaml
b_rank_supply:
  Display-Name: '&9B-Rank • Guild Provisioning'
  Description:
  - '&7Logging, farming and crafting orders for the Guild.'
  - '&7Objectives rise from introductory to elite within this rank.'
  Icon: GOLDEN_HOE
  Slot: 12
  Sequential: true
  Permission-Tier: B
  Quests:
  - b_supply_1
  - b_supply_2
  - b_supply_3
  - b_supply_4
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
