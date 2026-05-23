# Wiki Changelog

## 2026-05-23: Feature Documentation Parity

### Configuration
- Added `--prune-older-than-days`, `--prune-importance-threshold`, `--codemode-internal-full-access` CLI flags
- Added `PRUNE_OLDER_THAN_DAYS`, `PRUNE_IMPORTANCE_THRESHOLD`, `CODEMODE_INTERNAL_FULL_ACCESS` environment variables

### Code-Mode
- Added "Internal Full Access" section documenting `CODEMODE_INTERNAL_FULL_ACCESS` for bypassing tool filter inside sandbox

### Architecture
- Added `auto-prune.ts` to server module directory listing
- Replaced stale monolithic `server-instructions.md` with modular `server-instructions/` directory layout (7 source files + README)

## 2026-05-23: Documentation Parity Sync

- Initialized standard wiki changelog to separate wiki documentation updates from the main codebase repository updates.
