# Scythes and Crafting Recipe

*[Items](Home) · [All articles](All-Pages)*

> **Source of truth:** `src/ItemHandlers/ScytheRecipes.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

Scythes use a `NETHERITE_SWORD` base item so they inherit the standard LevelCraft sword, rarity, Power Level, enchantment and Combat calculations. Their distinct appearance is a resource-pack item model keyed by rarity.

## Recipe

```text
[NETHERITE_INGOT] [NETHERITE_INGOT] [NETHERITE_INGOT]
[               ] [               ] [STICK           ]
[               ] [               ] [STICK           ]
```

Craft preview shows the common model; after the craft, the actual rarity and corresponding texture are applied. The special handler handles shift-click to preserve scythe PDC and model data.

**Source:** `src/ItemHandlers/ScytheRecipes.java`.

[Equipment](Equipment-Rarities)

---

[← Wiki home](Home) · [All pages](All-Pages)

[Scythe crafting grid](Recipe-Netherite-Scythe)
