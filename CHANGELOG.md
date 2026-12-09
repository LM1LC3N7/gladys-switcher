# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice: Switcher and its logo are trademarks of their respective owner (no logo on the cover: the official site refuses automated reads)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-06

### Added

- First version: Switcher water heaters (V2, V4, Mini, Touch), Power Plug,
  Runner and Runner Mini shutters and Breeze air conditioners, found by the
  network scan of Gladys (UDP announcements) and read and driven over their
  local TCP protocol, one connection at a time per device: on/off, power and
  time left of the water heaters, on/off and power of the plug, position and
  stop of the shutters, state, room temperature, setpoint and mode of the
  Breeze (switching off only).
- Stops (water heater, plug and Breeze off, shutter stop) need no option, kept
  in /data until a read shows them applied, sent again up to 3 answered times;
  a stop the device never answers is never given up.
- Water heater and plug frames whose check sum alone differs are read and
  flagged; Runner and Breeze announcements refused for it are named.
- Switching on (water heaters, plugs) and moving the shutters behind options,
  off by default; every switch-on of a water heater carries the device timer
  of the configured run (1 to 150 minutes), and a run still on 2 minutes after
  its end is switched off by the integration.

[Unreleased]: https://github.com/LM1LC3N7/gladys-switcher/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-switcher/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-switcher/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-switcher/releases/tag/v0.1.1
