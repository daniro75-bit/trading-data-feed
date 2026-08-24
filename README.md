# Trading Data Feed

Cloud-reachable mirror of Daniel's trading data files, so scheduled report triggers (EU Market Open Briefing, US Pre-Market Briefing, ES/NQ 0DTE Hourly Check-In) can read current data without depending on his Mac being open and connected to the device bridge.

Public repo, read-only for anyone browsing -- writes happen only via an authenticated push from Claude sessions Daniel has approved (run on Daniel's own device, since the cloud sandbox's git proxy blocks pushes to repos outside its own authorized set).

## Files (`data/`)

- **`menthorq_gamma_eod.csv`** -- MenthorQ EOD gamma levels (Call/Put Resistance, HVL, GEX, etc.) for ES1!/NQ1!. Append-only timestamped history (`logged_at` column, ISO 8601 UTC) -- never overwritten. Source of truth is still `/Users/dml/Documents/Claude/Projects/Trading/data/menthorq_gamma_eod.csv` on Daniel's Mac; this is a mirror pushed after each manual log via the MenthorQ Quick Log artifact.
- **`menthorq_blindspots.csv`** -- MenthorQ blindspot levels, same append-only/`logged_at` schema and mirroring rule as above.
- **`economic_calendar.csv`** -- high-impact USD economic events log. Placeholder/empty as of 2026-08-24 (header row only) -- this file has never been successfully populated yet.
- **`expected_move_today.md`** -- daily ATM-straddle expected-move snapshot, overwritten each morning. Not yet created as of 2026-08-24.

## Why this exists

See Claude project memory `local_device_binding_decision.md` and `menthorq_manual_logging.md` (in Daniel's Trading project) for the full history: scheduled tasks bound to Daniel's local device (`requires_local_device: true`) repeatedly failed to establish a device-bridge connection even when his Mac was confirmed open and connected. This repo lets the three report-generating triggers run as ordinary cloud sessions instead, reading this mirror over plain HTTPS rather than needing the device bridge at all.
