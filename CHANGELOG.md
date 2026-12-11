# Changelog

## 1.3.0 (2026-12-11)

- Added three trackers: Aramex, Aramex Australia and New Zealand (formerly Fastway), and Pakistani couriers (TCS, Leopards, M&P, Trax, Blue-Ex, PostEx, Call Courier, Pakistan Post, DEX and Speedaf).
- Added the `find-shipping-location` skill: USPS, UPS and FedEx counters, drop-off and pickup points near a US ZIP code, with hours and distance.
- Checked every Actor's inputs, limits and prices against its live Apify listing. UPS now returns the dated scan history, ship date, service and destination; Maersk takes 100 numbers per run on every plan; the multi-carrier tracker returns UPS status only, so UPS numbers always go to the UPS tracker.
- Skills now point at shared reference files with explicit relative paths.
- If the plugin was connected before this version, disconnect and reconnect the `package-tracking` server once so the new tools appear.

## 1.2.0 (2026-11-16)

- Packaged for OpenAI Codex, Gemini CLI, GitHub Copilot and OpenCode.
- Added n8n workflow templates for package tracking.

## 1.1.1 (2026-11-13)

- Lookup costs are quoted from the price table, not from a run's usage figures.
- Corrected the Hermes Agent sign-in steps.

## 1.1.0 (2026-11-13)

- Added Amazon Shipping, GOFO, SPX Express and Maersk container trackers.
- Packaged for Grok and Hermes Agent.

## 1.0.1 (2026-11-06)

- Version bump for a fresh directory check.

## 1.0.0 (2026-11-04)

- First release: DHL, FedEx, UPS, USPS and 17TRACK tracking.
