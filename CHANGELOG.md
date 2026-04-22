# CHANGELOG

All notable changes to LarderLedgr are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-04-09

- Hotfix for the FIFO pull list not sorting correctly when a SKU had multiple receive dates within the same 24-hour window — this was causing some items to get flagged as oldest when they weren't (#1337)
- Fixed a crash in the spoilage prediction engine that only happened if you had zero sales logged for a category during the look-back window (edge case but a bad one)
- Minor fixes

---

## [2.4.0] - 2026-03-14

- Rewrote the refrigeration unit sync layer to handle dropped BLE connections more gracefully — if the sensor goes offline mid-shift the inventory map now holds its last known state instead of zeroing out the whole zone (#892)
- Added configurable thresholds for the health code violation pre-alerts; previously these were hardcoded to the FDA Model Food Code defaults, now you can override per-item or per-category to match your local jurisdiction
- POS cross-reference now supports Square in addition to Toast and Lightspeed — took longer than expected because Square's webhook payloads are structured differently than their docs say they are
- Performance improvements

---

## [2.3.2] - 2026-01-30

- Patched the 48-hour spoilage prediction to account for refrigeration units that run warmer on weekends due to door traffic patterns; the model was systematically under-predicting spoilage risk on Sunday nights (#441)
- Expiration date OCR on receiving now handles the `MM/YYYY` format used by most dairy distributors — this had been silently falling back to manual entry for months and I only noticed because a user emailed me

---

## [2.2.0] - 2025-08-07

- Initial release of the morning pull list feature — generates a prioritized FIFO pick sheet at 5am local time and can push to email, Slack, or a printed PDF depending on your setup
- Inventory map now renders a heat-map overlay showing temperature variance across walk-in zones using the multi-sensor data; helps spot coil problems before they become a health code issue
- Reworked the onboarding flow for new refrigeration unit pairings, the old one required too many steps and people were giving up halfway through (#388)
- Minor fixes and dependency updates