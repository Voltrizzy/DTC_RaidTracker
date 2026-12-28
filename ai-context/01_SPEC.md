# DTC_RaidTracker — Product Spec

**Stack:** 100% Lua (*World of Warcraft* Addon, v7.3.17). Entry: `DTC_RaidTracker.toc`, `Core.lua`.

## Goal
Modular *World of Warcraft* addon that tracks raid attendance and performance while adding interactive boss-fight voting and point-based commerce/game-theory mechanics.

## Core Features (MVP Scope)
- **Attendance & Roster:** Raid roster management, attendance tracking, and persistent history.
- **Boss-Fight Voting:** Awards points through in-game voting frames after encounters.
- **Commerce / Game-Theory Mechanics:** Bribe, proposition, and lobby workflows tied to voting points.
- **Leaderboards & History:** Viewable point standings and historical raid records.
- **Configuration & Localization:** User-configurable options (`Config.lua`) and string centralization (`Localization.lua`).

## Non-Goals / Out of Scope
- Breaking existing SavedVariables schemas for guilds with historical raid data.
- External dependencies outside standard WoW Lua APIs.