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

## Architecture Context & Verification
- Always read `ai-context/02_ARCHITECTURE.md` alongside `AGENTS.md` and `PROJECT_CONTEXT.md` before proposing a design, schema change, or code (do not skip it due to subdirectory nesting or filename typos).
- Before implementing a feature, list the 3–5 constraints from `ai-context/02_ARCHITECTURE.md` that apply (routing/server-action boundaries, auth/role checks, caching, Drizzle schema/migration conventions), confirm how the plan satisfies each one, and note any existing Warcraft Logs helpers being reused rather than duplicated.
