# Changelog

All notable changes to LarderLedgr will be documented in this file.

Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Semver-ish. Don't @ me.

---

<!-- last touched 2026-05-02 ~1:50am, couldn't sleep, pushed patch — see GH #1047 -->

## [2.7.1] — 2026-05-02

### Fixed

- **Spoilage threshold recalibration** — the 72-hour soft-warn window was drifting by about 4-6 minutes per cycle due to a timezone offset bug that crept in when we refactored the UTC conversion in 2.6.8. Nobody noticed until Priya ran the quarterly audit and half the dairy flagged green when it should've been amber. Fixed. Sorry Priya.
  - Affected: `SpoilageWatcher.recalibrate()`, `ThresholdConfig.applyOffset()`
  - ref: issue #1041, also tangentially related to the mess in #998 that we "fixed" in March

- **FIFO pull list timing** — items added within the same clock-second were being sorted non-deterministically on pull list generation. In practice this only bit us on bulk ingest (scanner gun imports, EDI feeds) but it was causing some genuinely baffling rotation order on high-volume shelves. Added tiebreaker on `ingest_seq` column. Should've been there from day one tbh
  - NOTE: if you're running migrations manually, `0047_fifo_tiebreak.sql` needs to run before restarting the worker. I'm adding a preflight check but it's not in this release. TODO: make it louder — Tomasz mentioned this caught him off guard on staging

- **Sensor reader stability** — the BLE polling loop in `SensorBridge` was occasionally locking up on malformed GATT characteristic reads, specifically on the Inkbird IBS-TH2 and a couple of the knockoff units that Warehouse B bought last fall (you know the ones). Added read timeout + exponential backoff. No more frozen dashboards at 3am
  - `sensor_bridge/ble_reader.py` lines 188–243 — old loop was... not great. je ne sais quoi
  - also fixed a silent swallow of `BleakError` that had been there since 2.4.x. how did nobody catch this. how did *I* not catch this

### Changed

- Bumped spoilage config schema to v4 — backwards compatible, old configs will load with a deprecation warning in logs. We'll drop v2 support in 2.9 probably
- Sensor poll interval default changed from 45s → 60s. 45 was too aggressive for the Inkbird units and was contributing to the lockups above. Power consumption on battery sensors also improves a bit

### Notes

- No API changes in this release
- Docker image: `larderlgr/app:2.7.1` — pushed to registry, SHA pinned in deploy config
- 2.8.0 is still blocked on the supplier EDI rework (see milestone). est. late May if Kenji gets the mapping table finished

---

## [2.7.0] — 2026-04-11

### Added

- Multi-location support (beta) — assign shelves and cold zones to named locations. UI is rough, we know
- New `PullListExporter` supporting CSV and basic PDF. PDF margins are slightly wrong on A4, ticket #1029, will fix in a point release
- Webhook support for spoilage events — docs in `/docs/webhooks.md`, probably incomplete

### Fixed

- Dashboard date filter was ignoring user timezone preference (#1003)
- Category tree drag-and-drop broken on Firefox since 2.6.9 (#1011) — turns out Firefox still doesn't support that specific DnD API properly. reverted to the old approach

### Changed

- Minimum Node bumped to 20.x — sorry if this breaks your setup but 18 is EOL
- Redis dependency now optional for single-instance deploys. See `config/cache.example.yml`

---

## [2.6.9] — 2026-03-03

### Fixed

- Critical: pull list could generate duplicate line items when two users triggered a reorder scan simultaneously. Race condition in `PullListBuilder.lock()`. This was bad. Fixed with a proper advisory lock, not the fake one we had before
- Sensor reads were occasionally writing NaN to the DB when a probe returned an empty string instead of null (firmware bug on some units, not our fault but our problem)
- Minor UI fixes, some copy edits

---

## [2.6.8] — 2026-02-14

### Changed

- UTC refactor — moved all internal timestamps to UTC storage. This is the one that introduced the spoilage offset bug fixed in 2.7.1. in hindsight the migration was rushed. lesson learned

### Added

- Basic REST API, undocumented, use at your own risk

---

## [2.6.0] — 2025-11-20

### Added

- Initial sensor integration (BLE, experimental)
- FIFO pull list engine — first pass, had some rough edges (see 2.7.1 fix above)
- Spoilage alerting v1

---

<!-- 
  older history lives in CHANGELOG.legacy.md — didn't want to bloat this file
  versions before 2.6.0 are in there going back to 1.0 (2024-06)
-->