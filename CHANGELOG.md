# Changelog

## 2026-12-28

- Expose the WLED Christmas tree light to Google Assistant instead of the removed switch.

## 2026-12-26

- Apply the current sunrise or sunset preset five seconds after Hisense power-on, overriding any previous manual level.
- Apply the same bedroom thermostat presence timing day and night while retaining separate heating defaults.

## 2026-12-25

- Shorten bedroom thermostat shutoff to five minutes of vacancy within the existing daily window.
- Require one continuous minute of room presence before starting bedroom or living-room thermostats, including the common-area path.

## 2026-12-24

- Use the living-room WLED tree light at sunset and switch it off at sunrise instead of midnight.
- Shorten living-room heating and cooling shutoff to five continuous minutes of vacancy.
- Reset the living-room heating target only after one continuous hour of vacancy, not hourly.

- Extend the bedroom morning light fade from 30 to 60 seconds.

## 2026-12-23

- Remove the living-room thermostat presence override and shut off heating and cooling after five continuous minutes of living-room vacancy.
- Increase the living-room thermostat vacancy hold from five to ten minutes.
- Turn on the living-room thermostats immediately when the room occupancy sensor detects presence.
- Remove the bedroom thermostat presence override without changing its occupancy timing or shutoff window.

## 2026-12-20

- Require the bathroom door to be open before the apartment-vacancy automation starts the exhaust fan.
- Fix the Printer Night action domain, the bedroom input to Apartment Temperature, and the vacuum battery reading in Assist and its legacy compatibility sensor.

## 2026-12-07

- Added a transition to the light turn-on in `script.bedroom_morning`, set to 30 seconds, so the bedroom lights fade in instead of snapping on.

## 2026-12-06

- Fixed the Hisense TV backlight shell command. It passed the host helper through `to_json`, which produced a double-quoted value that `shell_command` strips, so the TV hostname became `192.168.1.223` unquoted and `socket.create_connection` treated it as a DNS name and failed with "Name does not resolve" on every sunset/sunrise run. The host is now normalized with `regex_replace('\s+', '')` and passed bare.
- Removed `input_boolean.my_tasks_reminder` from `packages/reminders/input.yaml` and the Reminders dashboard; the My Tasks reminder is now gated only by `schedule.day` plus the automation entity's own enable/disable. The helper entity is left in the live registry but unused, and the automation is currently disabled by Andrew's request.
- Fixed the My Tasks reminder, which never notified. Its templated `variables` used doubled single quotes and a two-step template chain, so the message variable rendered an error and the run aborted before any notification; the templates are now block-style with the namespace built in its own step.
- Renamed the hourly random-task notification title to just "Task".
- Fixed the hourly random-task nudge never sending. Its `variables` block had used Jinja string literals with doubled single quotes around `items`, which Home Assistant renders as an error and silently aborts the run — the same bug `packages/reminders/my_tasks.yaml` had. Variables are now all block-style YAML with no nested quote escaping, and the run uses `choose` instead of a top-level condition so unset state cannot abort it.
- Added an hourly random-task nudge in `packages/reminders/random_tasks.yaml`. Every hour from 08:00 through 20:00 it picks one random pending item from `todo.my_tasks` (Google Tasks) and sends it to the phone with Completed and Snooze buttons; Completed marks that Google Task done via `todo.update_item`, and both dismiss the alert. The chosen `uid` is encoded in the Completed action so the right item is completed.
- Fixed hallway lights never turning off when the hallway empties. Both `input_boolean.hallway_motion` and `input_boolean.hallway_light_manual` had been stuck `on` since startup, so the motion-cleared automation skipped its turn-off action. They now default to on/off respectively (the manual flag resets by design on any non-user light change), and the live values were corrected.
- Added monthly air purifier filter cleaning reminders in `packages/reminders/purifier_filters.yaml`, with helper-backed settings in `purifier_filters_input.yaml` surfaced in Configuration → Reminders. The daily phone notification repeats each day at the configured time while cleaning is overdue and offers "Completed" and "Snooze": Completed records the completion timestamp and clears the tag, while Snooze only clears the notification so it returns the next day.
- Gave the other reminder notifications the same Completed and Snooze actions: open windows, plant watering, brush teeth (both morning and evening), and My Tasks. Completed records the completion where a helper backs it (windows, plants); Snooze only dismisses today's alert. My Tasks keeps its items pending either way, and all reminders now share a stable notification tag so repeat sends replace the prior alert.

## 2026-11-24

- Added the bedroom blinds vacancy automation in `packages/areas/bedroom/blinds/vacancy.yaml`. It opens the blinds after 15 uninterrupted minutes without bedroom presence in autumn, winter, and spring.

## 2026-09-29

- Split the single bedroom thermostat heat default helper into day and night helpers (`input_number.bedroom_thermostat_heat_default_day` and `input_number.bedroom_thermostat_heat_default_night`) in `packages/areas/bedroom/thermostat/input.yaml`.
- Updated `packages/areas/bedroom/thermostat/heat/default.yaml` so the default-reset automation selects the day helper while `schedule.day` is `on` and the night helper otherwise, keeping the `is_number` guard and the stable automation id.
- Surfaced both helpers on the bedroom `Configuration` subview and the unified Configuration dashboard, and repointed the bedroom `Configuration` tile at the day helper.
- Seeded both new helpers with the previous live value (68 °F) after reload. Note that a newly added `input_number` without `initial` registers at its minimum (`0`), so the automation's `is_number` guard does not protect against an unseeded helper.

## 2026-08-06

- Fixed the bedroom AC off-on-vacancy behavior: `packages/areas/bedroom/presence/off/thermostat.yaml` now calls `climate.turn_off` on both thermostats after a 15 s presence-off hold (the old 1-minute hold with setpoint-only actions never fired, so the AC never stopped), and `packages/areas/bedroom/script/air_conditioner/off.yaml` bounds the physical `PowerToggle` debounce to 30 s via `timeout: '00:00:30'` (was an unbounded 300 s wait).
- Updated `docs/automations.md` with Example 6 documenting the presence on/off bedroom climate chain (15 s hold → `climate.turn_off` → template switch → debounced Harmony `PowerToggle`; presence on → `climate.turn_on` resumes at the current setpoint), a State Trigger example reference, a zone-leave cross-reference in Example 3, and a Troubleshooting note on unsatisfiable `for:` holds.

## 2026-04-26

- Added the existing Motion / Occupancy view to the Presence dashboard by including `includes/lovelace/views/motion/index.yaml` in `includes/lovelace/dashboards/presence.yaml`, keeping the existing `path: motion` route and renaming the view title for clarity.

## 2026-04-20

- Split the five background music helpers with no `initial` values into `packages/shared/background_music_input.yaml` under `shared_background_music_input`, leaving `packages/shared/background_music.yaml` focused on Google Assistant exposure, the script, and the weekday automations. The script and automations still read the same helper entity ids at runtime.
- Documented the forward-looking rule that package-owned input helpers belong in a separate standalone package file, typically using a feature-scoped `_input` suffix when one feature spans multiple input domains.

## 2026-04-19

- Simplified the shared SQM toggle loop so it rereads helper timing bounds each cycle, normalizes inverted min/max pairs, uses inclusive second-granularity random windows, and drops warning-level trace logging from the normal enable/disable path.
- Corrected `docs/automations.md` so its package-layout and worked-example references match the active six-directory taxonomy and current package keys.

## 2026-04-14

- Documented the room configuration subview entities-card standard for the Rooms dashboard: one built-in `entities` card per concern section, with the authoritative guidance kept aligned across the repo instructions and structure guidance.

## 2026-04-13

- Documented the bathroom Lovelace polish changes: shortened labels in the Bathroom configuration subview, moved the Configuration tile onto its own final row, and improved select/dropdown contrast in the active Unicorn Vampire theme.

## 2026-04-10

- Documented the completed bathroom helper and subview work: helper-backed bathroom timing and lighting tunables, helper-driven Adaptive Lighting sync, and the Bathroom `Configuration` subview on the Rooms dashboard.

## 2026-04-06

- Documented the living room TV refactor pattern: split multi-responsibility area automations into nested trigger directories with one concern per file, with the living room TV `on/` and `off/` automations as the reference example.

## 2026-04-05

- Documented two Home Assistant validation lessons from the SQM helper session: use `pnpm home-assistant error-log` when the Supervisor core-log endpoint is unavailable, and do not assume helper `initial` value changes overwrite persisted live helper state after `pnpm reload`.
- Documented that SQM dashboards and other entity references should use the live `_2` SQM toggle automation ids until the stale unsuffixed restored duplicates are cleaned up from the entity registry.

## 2026-03-23

### Package Reorganization (Phase 2)

Completed migration of `packages/domains/` and `packages/common/` into the active taxonomy. All 315 YAML package files now reside exclusively under the six active directories.

#### Structural changes

- **Migrated `packages/domains/`** — 42 files moved to `areas/` (21), `integrations/` (6), and `shared/` (36, including vacuum scripts and zone definitions).
- **Migrated `packages/common/`** — 4 presence-related files moved to `shared/presence/`.
- **Migrated root-level packages** — 16 YAML files at `packages/` root moved to `integrations/` (4), `shared/` (9), and `schedules/` (3).
- **Created `packages/integrations/`** and **`packages/shared/`** directories for cross-cutting configuration.
- **Renamed kebab-case directory** `carbon-dioxide/` → `carbon_dioxide/` under `areas/bedroom/climate/`.

#### Cleanup

- Removed 12 dead/orphaned files (commented-out, empty, invalid, or redirect stubs).
- Removed orphaned `includes/lovelace/dashboards.yaml` (not referenced by `configuration.yaml`).

#### Naming convention

- Renamed 63 top-level YAML keys to follow taxonomy-prefixed snake_case:
  - Area packages: `area_domain_feature` (e.g., `bedroom_script_cast_display`)
  - Integration packages: `integrations_name` (e.g., `integrations_adaptive_lighting`)
  - Shared packages: `shared_domain_feature` (e.g., `shared_vacuum_start`)
  - Schedule packages: `schedules_name` (e.g., `schedules_morning`)
- Zero key collisions across all 315 files.

#### Validation

- All 315 YAML files pass syntax validation.
- All 10 Lovelace dashboard `filename:` paths verified to point to existing include files.
- Zero stale cross-references to `packages/common/` or `packages/domains/`.

#### File distribution

| Directory       | Files   |
| --------------- | ------- |
| `areas/`        | 243     |
| `integrations/` | 10      |
| `people/`       | 6       |
| `reminders/`    | 3       |
| `schedules/`    | 4       |
| `shared/`       | 49      |
| **Total**       | **315** |

#### Deferred items

- Dashboard entrypoint filenames in `includes/lovelace/dashboards/` remain kebab-case (high risk, requires HA restart).
- Empty `domains/` and `common/` directory trees remain (terminal policy prevented `rmdir`; directories are inert).
- Pre-existing naming inconsistencies (`reminders/my_tasks.yaml` key, `living_room/blinds/blinds.yaml` redundancy) not in scope.

## 2026-03-22

- Updated repository documentation to reflect the phase-1 reorganization of `packages/` and `includes/lovelace/`.
- Documented the active package taxonomy, standardized Lovelace dashboard entrypoint filenames, and the validation caveat that dashboard path moves may require a Home Assistant restart.
- Clarified that `!include_dir_merge_named packages/` loads YAML recursively, so nested helper fragments should not live under active package owner folders unless they are intentional standalone package entries.
- Consolidated background music into a single inlined `packages/integrations/media_player/background_music/core.yaml` package entrypoint that owns the Google Assistant exposure, script behavior, and weekday automations while preserving the live script and automation ids.
- Retired the old `packages/shared/media/background_music.yaml` and empty `packages/integrations/plants/reminder.yaml` files out of the active package tree so they no longer load as exceptions.
- Reduced the remaining discoverability exception list to the legacy `packages/common/` subtree.
