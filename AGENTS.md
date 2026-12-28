# DTC_RaidTracker — Agent Rules

Read `ai-context/01_SPEC.md`, `02_ARCHITECTURE.md`, and `04_DECISIONS.md` before structural changes.

## Architecture & Files
- 100% Lua World of Warcraft addon (v7.3.17).
- Entry/config: `DTC_RaidTracker.toc`, `Core.lua`, `Config.lua`, `Localization.lua`.
- Feature modules: `Models/`, `UI/`, `Utils/`.
- Keep changes modular; do not collapse UI/model logic into `Core.lua`.

## WoW Addon Constraints
- Update `DTC_RaidTracker.toc` whenever adding or renaming `.lua` or `.xml` files.
- Preserve SavedVariables schemas and backwards compatibility for existing raid history/leaderboards.
- Avoid tainting Blizzard UI frames or using deprecated WoW APIs; localize globals carefully.
- Update `CHANGELOG.md` and `BUGFIX_REPORT.md` when fixing tracked issues.