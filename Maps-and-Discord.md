# Dynmap, BlueMap, Discord and Web Integrations

*[Integrations](Home) · [All articles](All-Pages)*

> **Source of truth:** `MapIntergration/* / DiscordHooks/*` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Live maps

The plugin can create overlays and points of interest for corruption cores, clan claims, NPC market locations, shrines and boss arenas. Dynmap and BlueMap are **optional**; no map plugin is needed for LevelCraft progression.

| Setting | Default |
| --- | --- |
| BlueMap.Enabled | Yes |
| BlueMap.Clans.Enabled | Yes |
| BlueMap.Clans.Fill-Opacity | 0.2 |
| BlueMap.Clans.Border-Opacity | 0.85 |
| BlueMap.Corruption.Enabled | Yes |
| BlueMap.Corruption.Fill-Opacity | 0.25 |
| BlueMap.Corruption.Border-Opacity | 0.9 |
| BlueMap.Corruption.Show-Cores | Yes |
| BlueMap.Shrines.Enabled | Yes |
| BlueMap.Shrines.Discovered-Only | Yes |
| BlueMap.Shrines.Hide-Collapsed | Yes |
| BlueMap.Shrines.Hidden-By-Default | No |
| BlueMap.NPCs.Enabled | Yes |
| BlueMap.NPCs.Hidden-By-Default | No |
| Dynmap.Enabled | Yes |
| Dynmap.Shrines.Enabled | Yes |
| Dynmap.Shrines.Discovered-Only | Yes |
| Dynmap.Shrines.Hide-Collapsed | Yes |
| Dynmap.NPCs.Enabled | Yes |

Dynmap markers are managed by the relevant `*DynmapHook` classes and `LevelCraftDynmapPOIHook`; BlueMap support is in `MapIntergration/LevelCraftBlueMapHook.java` (the package name is spelled *Intergration* in this source).

## Discord

Hooks can announce level milestones, corruption outbreaks, Blood Moons and fishing competitions using configured Discord webhooks or DiscordSRV integrations. The uploaded `discord.yml` is blank: there are no configured webhook URLs in the archive to publish. You must supply your own webhook settings where expected.

**Source:** `DiscordHooks/*.java`, `MapIntergration/*.java`.

[Corruption](Corruption) · [Shrines](Shrines-and-Ruins)

---

[← Wiki home](Home) · [All pages](All-Pages)
