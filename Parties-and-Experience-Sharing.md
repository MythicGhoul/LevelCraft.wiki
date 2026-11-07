# Parties and Shared Skill Experience

*[Social](Home) · [All articles](All-Pages)*

> **Source of truth:** `Party/PartyManager.java` from the uploaded 7 November 2026 source archive. These are code/config defaults; server operators may override them.

The party system has member roles, invites, persistent state and shared XP logic. It uses `/party` with alias `/p`.

## Player controls

| Command | Purpose |
| --- | --- |
| /party create | Create a party |
| /party invite <player> | Invite a player |
| /party accept | Accept pending invite |
| /party deny | Reject an invite |
| /party leave | Leave party |
| /party kick <player> | Kick member (authorized roles) |
| /party disband | Disband the party (leader) |
| /party info | Party roster and state |
| /party chat <message> | Send party-only message |
| /p <message> | Alias supports quick party communication |

Party members can share a percentage of the experience earned by nearby members, subject to distance limits and the implementation’s anti-duplication checks. The leader is not automatically forced to lose all skill experience when their party receives shared rewards.

**Source:** `Party/PartyManager.java`, `Party/PartyCommand.java`, `Party/PartyListener.java`, `Party/PartyFileManager.java`.

[Skills](Skills-Overview) · [Commands](Player-Commands)

---

[← Wiki home](Home) · [All pages](All-Pages)
