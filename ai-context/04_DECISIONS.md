# DTC_RaidTracker — Architecture Decisions

- **Modular `Models/` + `UI/` + `Utils/` split:** Separates game-theory/voting state from WoW frame rendering so UI tweaks do not risk corrupting point math or SavedVariables.
- **Backwards-compatible SavedVariables:** Existing raid history and leaderboard records must survive version upgrades without manual resets.
- **Tracked docs (`CHANGELOG.md` / `BUGFIX_REPORT.md`):** Meaningful fixes and version bumps (currently v7.3.17) are recorded directly in repo docs for easy release tracking.
- **Single-source instruction files:** `AGENTS.md` holds all repo rules; `CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md` point to it.