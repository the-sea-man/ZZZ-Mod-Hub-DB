# ZZZ Mod Hub — Authoritative Character & Asset Database (`ZZZ-Mod-Hub-DB`)

> **Role:** Authoritative source repository for Zenless Zone Zero in-game asset metadata, 3DMigoto buffer/texture hashes, and UI artwork distributed to `ZzzModManager-Tauri` (`the-sea-man/ZZZ-Mod-Hub-DB`).
> Prioritizes direct offline game-file extraction for released game content over external scraping or legacy imports.

## Contents

- `playable_characters.json` — Playable Agents, outfits, component trees, and 3DMigoto buffer/texture hashes.
- `bangboos.json` — Bangboo companion definitions and component hashes.
- `hash_migrations.json` & `hash_lineage.json` — Versioned 3DMigoto hash migration rules across Zenless Zone Zero game patches.
- `npcs.json`, `weapons.json`, `enemies.json`, `ui.json` — Non-playable entity and UI target definitions.
- `notifications.json`, `community_feed.json`, `supporters.json`, `special_thanks.json` — In-app release announcements, community feed, Patreon supporters, and people thanked for testing or other help.
- `images/` — Agent and outfit portraits, icons, and mindscape artwork.

## Local Workspace Contributors

- Read `AGENTS.md` for source hierarchy, OpSec rules, and cross-project boundaries.
- Route cross-project updates, sync requests, and bug reports through `INBOX.md`.
- Validate schema, image headers, and repository integrity before publishing:
  - `python -B scripts/db_doctor.py`
  - `python -B -m unittest discover -s tests -t . -v` (`tests/test_db_integrity.py`)
