# Farmers Paradise — Questline

*[Quests](Home) · [All articles](All-Pages)*

> **Source of truth:** `quests.yml` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

**Questline ID:** `greenthumb`

- Show off your farming skills
- and grow some food

## Questline settings

| Setting | Value |
| --- | --- |
| Display-Name | Farmers Paradise |
| Icon | IRON_HOE |
| Slot | 13 |
| Sequential | Yes |
| Permission-Tier | F |

## Ordered quest steps

| Step | Quest | Objective type | Target | Amount |
| --- | --- | --- | --- | --- |
| 1 | [Novice Farmer](Quest-novicefarm) | HARVEST_CROP | WHEAT | 25 |
| 2 | [Apprentice Farmer](Quest-apprenticefarm) | HARVEST_CROP | WHEAT | 50 |
| 3 | [Initiate Farmer](Quest-initiatefarm) | HARVEST_CROP | WHEAT | 75 |
| 4 | [Adept Farmer](Quest-adeptfarm) | HARVEST_CROP | WHEAT | 150 |
| 5 | [Vangaurd Farmer](Quest-vangaurdfarm) | HARVEST_CROP | CARROTS | 200 |
| 6 | [Elite Farmer](Quest-elitefarm) | HARVEST_CROP | CARROTS | 400 |
| 7 | [Champion Farmer](Quest-championfarm) | HARVEST_CROP | POTATOES | 300 |
| 8 | [MasterCultivator](Quest-mastercultivator) | HARVEST_CROP | POTATOES | 600 |
| 9 | [Elder Farmer](Quest-elder-farmer) | HARVEST_CROP | BEETROOTS | 500 |
| 10 | [Mythic Harvestlord](Quest-mythicharvest) | HARVEST_CROP | NETHER_WART | 750 |

## Exact questline configuration

```yaml
greenthumb:
  Display-Name: '&aFarmers Paradise'
  Description:
  - Show off your farming skills
  - and grow some food
  Icon: IRON_HOE
  Slot: 13
  Sequential: true
  Permission-Tier: F
  Quests:
  - novicefarm
  - apprenticefarm
  - initiatefarm
  - adeptfarm
  - vangaurdfarm
  - elitefarm
  - championfarm
  - mastercultivator
  - elder_farmer
  - mythicharvest
```

[All questlines](Quest-Lines) · [Quest index](Quests-Overview)

---

[← Wiki home](Home) · [All pages](All-Pages)
