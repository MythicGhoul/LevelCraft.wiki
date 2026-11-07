# First Join, Onboarding and Starter Kit

*[Players](Home) · [All articles](All-Pages)*

> **Source of truth:** `OnboardingManager.java / StarterKit.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

## First-join progression

LevelCraft supports an onboarding region that guides new players through selecting their **race** and **path** before allowing unrestricted departure. Race/path selection signs and GUI confirmations are handled by separate systems. The spawn/selection areas and return point are configurable; they are **not embedded world coordinates** in the plugin.

## Default starter kit

| Slot | Item |
| --- | --- |
| Starter Sword | Uncommon Stone Sword ×1 |
| Starter Pickaxe | Uncommon Stone Pickaxe ×1 |
| Starter Axe | Uncommon Stone Axe ×1 |
| Starter Shovel | Uncommon Stone Shovel ×1 |
| Helmet | Uncommon Leather Helmet, auto-equipped where possible |
| Chestplate | Uncommon Leather Chestplate, auto-equipped |
| Leggings | Uncommon Leather Leggings, auto-equipped |
| Boots | Uncommon Leather Boots, auto-equipped |
| Torches | ×8 |
| Apples | ×3 |
| Bread | ×3 |

The starter-kit `StarterKit` listener is intended to avoid double grants on ordinary rejoin. The kit can also be supplied by admins with `/lc admin starterkit <player>`.

## Admin commands

`/lc admin onboarding race <pos1|pos2|return|info>`, `/lc admin onboarding path <pos1|pos2|return|info>`, `/lc admin onboarding info|reset|complete|enable|disable`, and race/path sign creation commands.

[Race selection](Races-Overview) · [Path selection](Paths-Overview) · [Administration](Admin-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
