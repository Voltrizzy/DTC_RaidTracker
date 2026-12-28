# DTC_RaidTracker — Architecture

## Repository Map
- `DTC_RaidTracker.toc` — Addon metadata, SavedVariables declarations, and strict file load order.
- `Core.lua` — Initialization, event registration, and top-level wiring.
- `Config.lua` — Addon configuration defaults and settings UI hooks.
- `Localization.lua` — Localized strings and UI labels.
- `Models/` — Data models, state management, and point/attendance/voting logic.
- `UI/` — Frames, voting dialogs, leaderboards, and roster views.
- `Utils/` — Shared Lua helper functions.
- `CHANGELOG.md` & `BUGFIX_REPORT.md` — Release notes and tracked bugfix logs.

## Constraints
- Keep business/data logic inside `Models/` and rendering inside `UI/`—do not collapse feature code into `Core.lua`.
- Any new, renamed, or deleted `.lua` / `.xml` file must be reflected in `DTC_RaidTracker.toc` in the proper load order.
- Avoid tainting Blizzard UI frames and localize frequently used globals.