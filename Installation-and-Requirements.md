# Installing LevelCraft v6.4.2

*[Getting started](Home) · [All articles](All-Pages)*

> **Source of truth:** `plugin.yml / Main.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## Server requirements

| Property | Value |
| --- | --- |
| Plugin | LevelCraft |
| Version | 6.4.2 |
| Main Java class | me.Ghoul.LevelCraft.Main |
| Server API string | 26.3 |
| Hard dependency | Vault |
| Optional hooks | PlaceholderAPI, dynmap, FastAsyncWorldEdit, WorldEdit, MythicEnchant, BlueMap |

## Installation sequence

1. Use a compatible Java runtime and a Spigot/Paper-compatible server that matches the plugin's `api-version` / Minecraft server build.
2. Install **Vault** and a compatible economy backend. Vault is a *hard* dependency and must initialize before LevelCraft.
3. Place the LevelCraft JAR in `plugins/`, then perform a clean server restart.
4. Verify startup in the console. The plugin should generate its YAML folders and initialize managers such as quests, magic, bosses and world events.
5. Configure worlds, economy, default path/race areas and spawn onboarding in `plugins/LevelCraft/`.
6. Install optional hooks (PlaceholderAPI, WorldEdit/FAWE, Dynmap/BlueMap, MythicEnchant) only for the corresponding extra features.
7. If using server-side custom textures, install or host the matching LevelCraft resource pack; test custom model items before opening the server publicly.
8. Run `/lc` and `/stats`, then test the [first-join journey](First-Join-and-Starter-Kit), [spells](Spells-Overview), [quests](Quests-Overview) and [equipment](Equipment-Rarities).

## Important

The archive contains an **Eclipse, non-Maven Java source project**. The Wiki ZIP does not compile or publish the proprietary project. The source's `api-version: 26.3` reflects its intended server integration; verify it on the exact server build before assuming compatibility with arbitrary modern Bukkit releases.

[Configuration](Configuration-Files) · [Troubleshooting](Troubleshooting) · [Permissions](Permissions-Reference)

---

[← Wiki home](Home) · [All pages](All-Pages)
