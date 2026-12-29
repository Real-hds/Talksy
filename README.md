# TALKsy — V37 source release

The latest source checkpoint is **TALKsy V37 — Messaging Completion**, continuing from V36 Authentication & Account Security. Start with `TALKsy_V37_README.md` and `CHANGELOG_V37.md`.

## Important upgrade notes
- Back up the complete project directory and `talksy_db` before any upgrade.
- Review `database/upgrade_v37_messaging.sql`; it is an additive compatibility guard for the existing message receipt table.
- Keep the V36 security migration and server environment configuration from the prior release.
- Do not import `database/talksy.sql` over an existing live database.

## Verification
Run `sh tools/check-v37.sh` in a shell with PHP installed. Node.js is used for the JavaScript syntax check when available. These are source-level checks, not proof of live XAMPP/MySQL, browser, email or multi-user acceptance.

See `TALKsy_V37_README.md`, `CHANGELOG_V37.md`, and `EXTREME_ROADMAP.md` for implementation details and remaining work.
"# Talksy" 
