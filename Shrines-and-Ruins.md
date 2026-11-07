# World Shrines, Structure Spawning and Collapse

World Shrines are prebuilt schematic structures placed into world terrain using the WorldEdit/FAWE integration. They store a `Shrine` record with location, tier, visited status and a lifecycle state.

## Lifecycle

1. World eligibility and safe terrain positions are checked.
2. A structure is pasted from a schematic adapter or template.
3. Players can approach/explore the shrine and loot its protected chests.
4. After the configured completion/visit trigger, the shrine may enter its collapse sequence, playing particle and sound effects while deconstructing the placed blocks.
5. The manager persists active and completed shrines for reloads, and provides marker updates to supported maps.

---

[← Wiki home](Home) · [Browse all features](All-Pages)
