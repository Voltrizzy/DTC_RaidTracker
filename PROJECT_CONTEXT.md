# DTC_RaidTracker — Project Context

## Stack & Runtime
- **Platform:** *World of Warcraft* Addon (100% Lua, no external dependencies)
- **Current Version:** v7.3.17
- **Entry & Metadata:** `DTC_RaidTracker.toc`, `Core.lua`
- **Docs & Release Tracking:** `CHANGELOG.md`, `BUGFIX_REPORT.md`, `README.md`

## Repository Layout
- `DTC_RaidTracker.toc` — Addon metadata, `SavedVariables` declarations, and strict file load order.
- `Core.lua` — Initialization, event registration, and top-level wiring.
- `Config.lua` — Addon configuration defaults and settings UI hooks.
- `Localization.lua` — Centralized strings and UI labels.
- `Models/` — Data models, state management, attendance/roster tracking, and voting/commerce math.
- `UI/` — Frames, voting dialogs, leaderboards, and roster views.
- `Utils/` — Shared Lua helper functions.
- `ai-context/` — Project specs (`01_SPEC.md`), architecture notes (`02_ARCHITECTURE.md`), active tasks (`03_TASKS.md`), and decisions (`04_DECISIONS.md`).

## Common Workflows
- **Local testing:** Copy/symlink the repo folder into your WoW `_retail_/Interface/AddOns/DTC_RaidTracker` directory and run `/reload` in-game.
- **Adding/renaming files:** Update `DTC_RaidTracker.toc` in the proper load order.
- **Packaging / releases:** Document notable fixes and version bumps in `CHANGELOG.md` and `BUGFIX_REPORT.md`.

## Key Conventions & Safety Rules
- Keep business/data logic in `Models/` and frame rendering in `UI/`—do not collapse feature logic into `Core.lua`.
- Preserve `SavedVariables` backwards compatibility so existing raid history and leaderboards survive upgrades.
- Avoid tainting Blizzard UI frames and localize frequently used Lua globals.
- Never commit `repomix-output.xml` or other temporary codebase bundle files.