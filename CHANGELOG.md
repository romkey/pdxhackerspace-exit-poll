# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- **Breaking:** restructured to follow
  [esphome-ai-coding-rules](https://github.com/romkey/esphome-ai-coding-rules).
  `esphome/` is gone: board-independent packages are in `packages/`, board
  configs in `examples/`. Remote includes of `esphome/*.yml` must move to
  `packages/*.yaml`.
- **Breaking:** substitutions renamed with their package's prefix
  (`led_data_pin` → `exit_poll_leds_pin`, `display_model` →
  `exit_poll_panel_model` or `appliances_display_model`, etc.); bus pins
  are now set directly in the examples.
- **Breaking:** OTA uses encryption with the API key instead of a password;
  secrets renamed (`api_key` → `api_encryption_key`, `wifi_ap_password` →
  `fallback_ap_password`) and `web_server_username`/`web_server_password`
  added.
- **Breaking:** the 320x480 screen is `packages/exit-poll-panel-320x480.yaml`,
  with `exit_poll_panel_*` substitutions and `panel-*.png` images; its source
  art is in `panel-art/`.
- The message line's text now comes from `input_text.exit_poll_message` by
  default (was `sensor.exit_poll_message`).
- Redesigned the Guition 5" screen: a sweeping header, arched section
  headers and bars with rounded end caps, in larger, smoother type. It no longer
  shows AV and water, which still count toward System Status.
- The web server requires a password and no longer accepts firmware uploads.
- TinyS3 and TinyPICO examples use esp-idf instead of Arduino.
- esphome-lib packages pinned to v0.2.0 instead of `main`.
- Project name is `romkey.pdxhackerspace-exit-poll` for all devices.

### Fixed

- Guition 5" example: colors were wrong (blue and red drawn as green, green
  as dull red) because `byte_order: little_endian` swapped the bytes of every
  pixel. The example now uses the display's default byte order.

### Added

- Guition LVGL screen: a Bus area (doors open and unlocked only), a
  message line under the header whose text comes from Home Assistant and
  whose colors are the colors of two Home Assistant lights, and tapping a
  Doors or Locks bar shows that area's issue list from Home Assistant for
  15 seconds. New `packages/exit-poll-extras.yaml` reads them; Bus door counts count toward System Status.
- Guition LVGL screen: tapping the header or the "EXIT POLL" title shows a
  diagnostics panel with the device's IP address, Wi-Fi, Home Assistant
  connection, uptime and versions.
- `docs/home-assistant.md`: the Home Assistant entities the displays read
  and how to create them, including template lights for the message colors.
- Home Assistant entity ids for every count are substitutions.
- Examples for the Hosyond board with the appliance display and for the
  Guition board with logs on its USB port.
- Safe mode and factory reset buttons, I2C scan, `min_version`.
- Docker Compose services, GitHub CI/lint/release workflows, pre-commit
  hooks, Renovate, docs, AGENTS.md and SECURITY.md.

### Removed

- The duplicate Restart button (esphome-lib's replaces it, same name).
