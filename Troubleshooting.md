# Troubleshooting and Common Errors

*[Administration](Home) · [All articles](All-Pages)*

> **Source of truth:** `Source-wide` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## A command only shows usage

Verify that command is registered in `plugin.yml` and the initiating player has the permission. `/lc ...` handles many subcommands under the `lc` root; `/trade` and `/questwall` have their own root registrations. Ensure your JAR is compiled with `Main.java` that creates and registers each manager.

## Wiki links return 404

GitHub's **Wiki** is a separate repository (`LevelCraft.wiki.git`) from the project's code repository. Wiki pages live in the wiki repository root. Do not upload flat Wiki pages to `main/docs/` while using Wiki navigation links, or upload a docs directory without it when using relative README links. Follow the setup guide provided alongside this package.

## LevelCraft fails to load

Check Vault and your economy backend first. Confirm Java/server API compatibility and examine startup error logs for `NoClassDefFoundError`, config parse issues or missing optional hooks.

## Wrong Power Level / rarity / no gear stats

Check PDC metadata, `RarityApplier`, `RarityManager`, and structure-loot conversion. Ensure another plugin is not removing custom tags or rewriting item meta on conversion/trade.

## XP events don't appear to double all XP

Check whether the specific XP producer calls `XPEventManager.applyMultiplier` or `SkillXPManager` with multiplier enabled, and test with a reproducible XP value large enough to distinguish from integer rounding.

## Boss / mob stats become excessive

The ordinary mob curve intentionally becomes steeper **after Total Level 150** in this snapshot. Bosses and forced elite mobs have separate scalers, and virtual health is not the vanilla health cap. Inspect `Mob-Scaling` config.

## Shrines never appear

Check `World-Shrines`, whether eligible worlds are enabled, schematic files are accessible, WorldEdit/FAWE is present if required, and safe terrain-generation conditions can be met.

## NPC shops don't appear

Check `VillageTrade.yml`, whether your loaded NPCs are created in-game, if Vault's provider is available and if other plugins cancel villager interaction events.

## Untextured or purple/black items

Confirm server resource-pack URL, SHA-1, custom model data IDs and pack version. Custom item PDC alone does not install textures on clients.

## Scoreboard or nametag conflict

Other scoreboard/team plugins can override prefixes and armor-stand/nametag presentation. Disable overlapping features or use appropriate compatibility settings.

## Corruption leaves terrain behind

Check chunk unload/reload handling and chunk visual-repair tasks. Make a world backup before running bulk cleanses.

[Installation](Installation-and-Requirements) · [Config reference](Configuration-Files) · [Updates](Updating-and-Backups)

---

[← Wiki home](Home) · [All pages](All-Pages)
