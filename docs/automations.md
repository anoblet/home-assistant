# Home Assistant Packages Automation Documentation

The living-room Christmas tree uses the WLED light `light.storage_room_printer` (retained entity ID). It turns on at sunset and off at sunrise. It is exposed to Google Assistant as the WLED light; Google Home requires a Home Assistant Core restart after exposure changes, then a metadata sync for the linked account.

Living-room heating resets to its configured default after one continuous hour of vacancy.

The bedroom morning script requests a 60-second transition when turning on the bedroom light group. Its blinds and adaptive-lighting steps are unchanged.

Bedroom thermostat presence control turns both thermostats on after one continuous minute of bedroom presence. It turns them off after five continuous minutes of vacancy, day or night. Only the default heating target follows the day/night schedule. Both rules still require bedroom presence detection to be enabled. Manual thermostat controls remain available, but using them does not suspend presence rules.

Living-room thermostat presence control lives in `packages/areas/living_room/presence/`. With living-room presence detection enabled, both thermostats turn on after one continuous minute of living-room presence and turn off after five continuous minutes of no occupancy from that same sensor. The common-area start rule also requires a full minute of living-room presence. Neither uses a manual override. Reloading automations or restarting Home Assistant clears a pending hold.

Bathroom exhaust fan vacancy control lives in `packages/areas/bathroom/exhaust_fan/vacancy.yaml`. Between 08:00 and 20:00 Home Assistant local time, it starts the fan after the bathroom, bedroom, hallway, kitchen, living room, and storage room occupancy detectors have all been clear for five continuous minutes, but only if the bathroom door contact reports open. A closed, unknown, or unavailable door state blocks the start. It also checks at 08:00 for an apartment that is already vacant. The offline bedroom LD2410C and unassigned Zigbee detector also participate whenever they report a usable state. The primary detectors must report clear. The existing bathroom door automations still control the fan on door events. If the switch confirms that the vacancy automation started the current fan run, the first detected presence stops it, including after 20:00. A fan that was already running or was subsequently switched off and back on is outside that run. Restarting Home Assistant or reloading automations ends the pending presence wait.

Bedroom presence-off automations (air purifier, ceiling fan, gate tracking, humidifier, and lights) run only within the daily window defined by `input_datetime.bedroom_presence_off_start` and `input_datetime.bedroom_presence_off_end`, configured to 08:00–22:00 in Home Assistant local time. These helpers live in `packages/areas/bedroom/presence/detection_input.yaml` and appear in both bedroom Configuration views. Skipped overnight triggers are not replayed at 08:00.

Bedroom display daily reboot lives in `packages/areas/bedroom/display/reboot.yaml` and presses the Google Home integration’s `button.bedroom_display_reboot`. Its time-only helper in `reboot_input.yaml` is seeded to noon (12:00 Home Assistant local time) and is editable in both bedroom Configuration views. Missed reboots are not replayed.

Departure vacuuming lives in `packages/people/andrew/home/leave/vacuum.yaml` and replaces the Sunday-noon schedule. After Andrew remains away for five minutes, it calls the existing `script.vacuum_start` (its configured room selection and passes) if the vacuum is docked, paused, or idle and at least seven days have elapsed since the previous verified completed departure cleaning. Success requires observing cleaning → returning → docked with the Valetudo status flag `none` after docking (allowing ten seconds for MQTT updates); the flag may remain `resumable` throughout a successful return trip. pauses, errors, unavailable state, returns that remain resumable after docking, timeouts, and observed Home Assistant stop/return commands leave the timestamp unchanged so the next departure can retry. The monitor is conservative: reload/restart during a run discards verification and allows a retry. The integration has no dedicated success event, so a direct robot/UI cancellation that mimics a normal return cannot be distinguished. A persistent completion timestamp survives restarts (the existing `input_datetime.vacuum_departure_last_start` ID is retained for compatibility, labeled Last Completed). Delay, interval, and completion helpers live in `packages/shared/vacuum/departure_input.yaml` and the Configuration dashboard's Shared view. Unknown presence cannot trigger cleaning. Reloads/restarts reset the pending absence timer and begin a fresh timer if Andrew is already away. Manual vacuum starts remain independent.

Open-window reminders live in `packages/reminders/open_windows.yaml`, with persistent helpers in `open_windows_input.yaml` surfaced in Configuration → Reminders. The daily phone notification is seeded to 09:00 local time and becomes due seven calendar days after the last confirmation. “Completed” records completion and clears the tagged notification; “Snooze” releases the notification first so the phone does not hold it, but the reminder stays due with no confirmation recorded, so it returns at the next daily reminder. Swiping it away behaves the same way. Settings restore across restarts. Initial setup seeds the completion timestamp to seven days ago so the first scheduled reminder is due; this timestamp is a setup baseline, not evidence of an actual opening. Missed daily reminders are not replayed after downtime.

Every reminder notification in `packages/reminders/` carries two Android actions: “Completed”, which records the completion where a helper backs it, and “Snooze”, which clears the alert only. A `mobile_app_notification_action` handler per feature reacts to each action id.

Air purifier filter reminders live in `packages/reminders/purifier_filters.yaml`, with persistent helpers in `purifier_filters_input.yaml` under Configuration → Reminders. The daily phone notification is seeded to 09:00 local time and becomes due 30 calendar days after the last cleaning confirmation, so the first reminder fires on the 31st day and then repeats each day until “Completed” is tapped. The notification carries two actions: Completed records the completion timestamp, clears the tagged notification, and starts the next monthly cycle; Snooze only clears the notification, so the reminder returns at the next day's time. Swiping it away behaves like Snooze. Missed daily reminders are not replayed after downtime. For a new installation, seed the reminder time to 09:00, the interval to 30 days, and the last-cleaned timestamp to 30 days before setup so the next scheduled reminder is due.

Plant watering reminders live in `packages/reminders/water_plants.yaml`, with persistent helpers in `water_plants_input.yaml` under Configuration → Reminders. When due, the reminder appears on the hour from 08:00 through 20:00 local time by default. “Completed” records completion and clears the notification, while “Snooze” only clears it for the day; swiping it away behaves like Snooze, so the reminder returns at the next hour within the window or at the start of the next day’s window. The next cycle starts after the configured interval (14 calendar days by default) from the last watering confirmation. For a new installation, seed the start and end to 08:00 and 20:00, the interval to 14 days, and the last-watered timestamp to 14 days before setup so the next scheduled reminder is due.

## Overview

Living Room TV backlight sunrise and sunset automations live in `packages/integrations/hisense_backlight.yaml`, with editable host and level helpers in `hisense_backlight_input.yaml` and the Configuration dashboard's Integrations view. The helpers are seeded once to the TV host, sunset 0 and sunrise 50; subsequent edits persist. `script.living_room_tv_backlight_set` calls `bin/hisense_backlight.py` in Home Assistant Core's Python runtime using the verified TCP 7310 BKLV protocol, validating reply checksums and reading back the vendor value after 700 ms. The TV's native IP Control Port must be enabled. Unreachable or rejected commands fail visibly in the script trace; the automation does not turn the TV on. Sunrise, sunset and manual changes update the saved slider. `packages/areas/living_room/tv/backlight/control.yaml` sends changes while the TV is on and applies the sunrise preset by day or sunset preset by night after `remote.hismarttv_a4` stays on for five seconds, even if the value is unchanged.

This document provides comprehensive documentation for the Home Assistant packages automation system. The packages directory structure provides a modular, organized approach to managing automations, configurations, and entities across the entire Home Assistant installation.

Use this document as a deep reference. For day-to-day editing rules and validation workflow, start with `docs/structure-guidelines.md`. Package placement and naming in this repo follow the current six-directory taxonomy: `areas/`, `integrations/`, `people/`, `reminders/`, `schedules/`, and `shared/`.

## Table of Contents

1. [Architecture](#architecture)
2. [Package Organization](#package-organization)
3. [Naming Conventions](#naming-conventions)
4. [Automation Lifecycle](#automation-lifecycle)
5. [Trigger Types and Flow](#trigger-types-and-flow)
6. [Bedroom AC Off-on-Vacancy Flow](#bedroom-ac-off-on-vacancy-flow)
7. [Best Practices](#best-practices)
8. [Examples](#examples)
9. [Troubleshooting](#troubleshooting)

---

## Architecture

The Home Assistant packages system uses a hierarchical structure where `configuration.yaml` loads all package files, which are then merged by domain name to create a cohesive configuration.

### System Architecture Diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#161b22", "primaryTextColor": "#e6edf3", "primaryBorderColor": "#30363d", "lineColor": "#7d8590", "secondaryColor": "#0d1117", "tertiaryColor": "#010409", "background": "#0d1117", "mainBkg": "#161b22", "secondBkg": "#0d1117", "tertiaryBkg": "#010409", "textColor": "#e6edf3", "border1": "#30363d", "border2": "#21262d", "arrowheadColor": "#7d8590", "fontFamily": "ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace", "fontSize": "14px", "nodeBorder": "#30363d", "clusterBkg": "#161b22", "clusterBorder": "#30363d", "defaultLinkColor": "#7d8590", "titleColor": "#e6edf3", "edgeLabelBackground": "#161b22", "nodeTextColor": "#e6edf3"}}}%%
flowchart TB
  config[configuration.yaml]
  packages[packages/]

  config -->|"!include_dir_merge_named"| packages

  packages --> areas[areas/]
  packages --> integrations[integrations/]
  packages --> people[people/]
  packages --> reminders[reminders/]
  packages --> schedules[schedules/]
  packages --> shared[shared/]

  areas --> area_example["bedroom/light/group.yaml"]
  integrations --> integration_example["adaptive_lighting.yaml"]
  people --> people_example["andrew/home/enter/sqm.yaml"]
  reminders --> reminders_example["brush_teeth.yaml"]
  schedules --> schedules_example["morning.yaml"]
  shared --> shared_example["script/sqm_toggle.yaml"]

  style config fill:#161b22,stroke:#30363d,color:#e6edf3
  style packages fill:#161b22,stroke:#30363d,color:#e6edf3
  style areas fill:#161b22,stroke:#30363d,color:#e6edf3
  style integrations fill:#161b22,stroke:#30363d,color:#e6edf3
  style people fill:#161b22,stroke:#30363d,color:#e6edf3
  style reminders fill:#161b22,stroke:#30363d,color:#e6edf3
  style schedules fill:#161b22,stroke:#30363d,color:#e6edf3
  style shared fill:#161b22,stroke:#30363d,color:#e6edf3
  style area_example fill:#161b22,stroke:#30363d,color:#e6edf3
  style integration_example fill:#161b22,stroke:#30363d,color:#e6edf3
  style people_example fill:#161b22,stroke:#30363d,color:#e6edf3
  style reminders_example fill:#161b22,stroke:#30363d,color:#e6edf3
  style schedules_example fill:#161b22,stroke:#30363d,color:#e6edf3
  style shared_example fill:#161b22,stroke:#30363d,color:#e6edf3
```

### Configuration Loading

In `configuration.yaml`, packages are loaded with a single directive:

```yaml
homeassistant:
  packages: !include_dir_merge_named packages/
```

This directive:

- Scans the entire `packages/` directory recursively
- Loads all `.yaml` files
- Merges configurations by their package name (root key in each YAML file)
- Allows multiple files to contribute to the same domain

---

## Package Organization

The packages directory is organized into six taxonomy directories:

### 1. Areas (`areas/`)

Area-scoped configuration such as per-room devices, automations, scripts, and helpers. Area packages typically follow a `{area}/{domain}/{feature}.yaml` layout.

### 2. Integrations (`integrations/`)

Integration-specific configuration for shared platforms and services such as `adaptive_lighting`, `google_assistant`, `esphome`, or tracking integrations.

### 3. People (`people/`)

Person-scoped configuration where helpers, automations, or scripts belong to a specific person rather than a room or global concern.

### 4. Reminders (`reminders/`)

Reminder and notification packages for recurring tasks and personal prompts.

### 5. Schedules (`schedules/`)

Time-of-day schedule anchors such as `morning`, `evening`, `night`, and other reusable scheduling helpers.

### 6. Shared (`shared/`)

Cross-cutting configuration that is not tied to one room or person, including shared scripts, presence logic, Lovelace packages, zones, and grouped devices.

Do not place new package files at the `packages/` root. Every package under `packages/` is loadable input through `!include_dir_merge_named`, so only create standalone package files inside the active taxonomy directories.

When automations, scripts, or integration logic need package-owned helpers, define the `input_*` blocks in a separate standalone package file rather than mixing them into the logic package. When one feature owns helpers across multiple input domains, prefer a feature-scoped `_input` package key such as `shared_background_music_input`.

---

## Naming Conventions

Package names follow a strict hierarchical pattern that maps directly to their file path.

### Naming Pattern Diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#161b22", "primaryTextColor": "#e6edf3", "primaryBorderColor": "#30363d", "lineColor": "#7d8590", "secondaryColor": "#0d1117", "tertiaryColor": "#010409", "background": "#0d1117", "mainBkg": "#161b22", "secondBkg": "#0d1117", "tertiaryBkg": "#010409", "textColor": "#e6edf3", "border1": "#30363d", "border2": "#21262d", "arrowheadColor": "#7d8590", "fontFamily": "ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace", "fontSize": "14px", "nodeBorder": "#30363d", "clusterBkg": "#161b22", "clusterBorder": "#30363d", "defaultLinkColor": "#7d8590", "titleColor": "#e6edf3", "edgeLabelBackground": "#161b22", "nodeTextColor": "#e6edf3"}}}%%
flowchart TD
  Start([Package File Path]) --> Category{Category Type}

  Category -->|areas| AreaPattern["{area}_{domain}_{feature...}"]
  Category -->|integrations| IntegrationPattern["integrations_{name}"]
  Category -->|people| PeoplePattern["people_{name}_{feature...}"]
  Category -->|reminders| ReminderPattern["reminders_{name}"]
  Category -->|schedules| SchedulePattern["schedules_{name}"]
  Category -->|shared| SharedPattern["shared_{domain}_{feature...}"]

  AreaPattern --> AreaExample["areas/bedroom/light/group.yaml<br/>→ bedroom_light_group:"]
  IntegrationPattern --> IntegrationExample["integrations/adaptive_lighting.yaml<br/>→ integrations_adaptive_lighting:"]
  PeoplePattern --> PeopleExample["people/andrew/home/enter/sqm.yaml<br/>→ people_andrew_home_enter_sqm:"]
  ReminderPattern --> ReminderExample["reminders/brush_teeth.yaml<br/>→ reminders_brush_teeth:"]
  SchedulePattern --> ScheduleExample["schedules/day.yaml<br/>→ schedules_day:"]
  SharedPattern --> SharedExample["shared/script/sqm_toggle.yaml<br/>→ shared_script_sqm_toggle:"]

  style Start fill:#161b22,stroke:#30363d,color:#e6edf3
  style Category fill:#161b22,stroke:#30363d,color:#e6edf3
  style AreaPattern fill:#0d1117,stroke:#30363d,color:#e6edf3
  style IntegrationPattern fill:#0d1117,stroke:#30363d,color:#e6edf3
  style PeoplePattern fill:#0d1117,stroke:#30363d,color:#e6edf3
  style ReminderPattern fill:#0d1117,stroke:#30363d,color:#e6edf3
  style SchedulePattern fill:#0d1117,stroke:#30363d,color:#e6edf3
  style SharedPattern fill:#0d1117,stroke:#30363d,color:#e6edf3
```

### Naming Rules

1. **No root-level packages**: Place all new package files under one of the six active taxonomy directories.

2. **Use snake_case**: All package names, IDs, and entity IDs use snake_case.
   - Consistent with Home Assistant conventions
   - Easy to read and maintain

3. **Use the taxonomy-specific prefix rule**: The package key should match the active directory convention.

- Area-based: `bedroom_light_group`
- Integration-based: `integrations_adaptive_lighting`
- People-based: `people_andrew_home_enter_sqm`
- Schedule-based: `schedules_day`
- Shared-based: `shared_script_sqm_toggle`
- Reminder-based: `reminders_brush_teeth`

4. **Keep package keys globally unique**: `!include_dir_merge_named` merges every YAML file under `packages/`, so duplicate top-level keys will collide.

### Naming Examples

| File Path                                                       | Package Name                               |
| --------------------------------------------------------------- | ------------------------------------------ |
| `packages/areas/bedroom/light/group.yaml`                       | `bedroom_light_group:`                     |
| `packages/integrations/adaptive_lighting.yaml`                  | `integrations_adaptive_lighting:`          |
| `packages/people/andrew/home/enter/sqm.yaml`                    | `people_andrew_home_enter_sqm:`            |
| `packages/reminders/brush_teeth.yaml`                           | `reminders_brush_teeth:`                   |
| `packages/schedules/day.yaml`                                   | `schedules_day:`                           |
| `packages/shared/script/sqm_toggle.yaml`                        | `shared_script_sqm_toggle:`                |

---

## Automation Lifecycle

Understanding how automations flow from configuration to execution is crucial for effective debugging and development.

### Lifecycle Sequence Diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#161b22", "primaryTextColor": "#e6edf3", "primaryBorderColor": "#30363d", "lineColor": "#7d8590", "secondaryColor": "#0d1117", "tertiaryColor": "#010409", "background": "#0d1117", "mainBkg": "#161b22", "secondBkg": "#0d1117", "tertiaryBkg": "#010409", "textColor": "#e6edf3", "border1": "#30363d", "border2": "#21262d", "arrowheadColor": "#7d8590", "fontFamily": "ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace", "fontSize": "14px", "nodeBorder": "#30363d", "clusterBkg": "#161b22", "clusterBorder": "#30363d", "defaultLinkColor": "#7d8590", "titleColor": "#e6edf3", "edgeLabelBackground": "#161b22", "nodeTextColor": "#e6edf3", "actorBkg": "#161b22", "actorBorder": "#30363d", "actorTextColor": "#e6edf3", "actorLineColor": "#7d8590", "signalColor": "#e6edf3", "signalTextColor": "#e6edf3", "labelBoxBkgColor": "#161b22", "labelBoxBorderColor": "#30363d", "labelTextColor": "#e6edf3", "loopTextColor": "#e6edf3", "noteBorderColor": "#30363d", "noteBkgColor": "#161b22", "noteTextColor": "#e6edf3", "activationBorderColor": "#30363d", "activationBkgColor": "#0d1117", "sequenceNumberColor": "#e6edf3"}}}%%
sequenceDiagram
    participant HA as Home Assistant Core
    participant Config as configuration.yaml
    participant Packages as packages/
    participant Merger as Config Merger
    participant AutoEngine as Automation Engine
    participant Monitor as Trigger Monitor
    participant Eval as Condition Evaluator
    participant Executor as Action Executor
    participant Services as Service Registry
    participant Device as Devices/Entities

    Note over HA: Startup Phase
    HA->>Config: Load main configuration
    Config->>HA: Returns config with packages directive
    HA->>Packages: Scan packages directory
    Packages->>Merger: Load all YAML files
    Note over Merger: Merge configs by domain<br/>(multiple files can contribute<br/>to same automation domain)
    Merger->>AutoEngine: Register automation:<br/>alias: "Example"<br/>id: unique_id<br/>mode: default
    AutoEngine->>Monitor: Setup trigger monitoring
    Note over Monitor: Monitor trigger:<br/>platform: time<br/>at: input_datetime.time

    Note over HA,Device: Runtime Phase
    loop Continuous Monitoring
        Monitor->>Monitor: Check trigger conditions
    end

    Monitor->>AutoEngine: Trigger fired!<br/>(time matched)
    AutoEngine->>Eval: Evaluate conditions
    Eval->>Device: Check state of<br/>input_boolean.switch
    Device->>Eval: state: "on"
    Eval->>AutoEngine: Conditions passed ✓

    AutoEngine->>Executor: Execute action sequence
    Executor->>Services: Call service:<br/>light.turn_on
    Services->>Device: Control entity:<br/>light.bedroom
    Device->>Services: Execution complete
    Services->>Executor: Service call complete
    Executor->>AutoEngine: Action sequence finished
    AutoEngine->>AutoEngine: Automation complete<br/>(mode: default)
```

### Lifecycle Phases

#### 1. Startup Phase

**Configuration Loading:**

- Home Assistant loads `configuration.yaml`
- Encounters `packages: !include_dir_merge_named packages/`
- Recursively scans all YAML files in `packages/`

**Package Merging:**

- Groups configurations by package name (root key)
- Merges multiple files that share the same package name
- Example: Multiple files can all contribute to the `automation:` domain

**Registration:**

- Each automation is registered with the Automation Engine
- Assigned a unique ID for tracking
- Mode is validated (single, restart, queued, parallel)
- Trigger monitors are set up

#### 2. Runtime Phase

**Trigger Monitoring:**

- Monitors continuously watch for trigger events
- Different platforms monitor different event types:
  - Time platform: Watches the clock
  - State platform: Monitors entity state changes
  - Zone platform: Tracks device location
  - Numeric state platform: Monitors sensor values

**Condition Evaluation:**

- When a trigger fires, all conditions are evaluated
- Must ALL pass for automation to proceed
- Common conditions:
  - State checks
  - Time windows
  - Numeric comparisons
  - Template evaluations

**Action Execution:**

- Services are called sequentially (unless parallel execution)
- Each action can:
  - Control devices
  - Change entity states
  - Send notifications
  - Call other scripts
  - Execute choose/if-then logic

**Completion:**

- Automation mode determines behavior after completion
- Logging and tracing are updated
- Ready for next trigger (based on mode)

---

## Trigger Types and Flow

Different trigger types have different behaviors and use cases. Understanding these helps design reliable automations.

### Trigger Flow Diagram

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#161b22", "primaryTextColor": "#e6edf3", "primaryBorderColor": "#30363d", "lineColor": "#7d8590", "secondaryColor": "#0d1117", "tertiaryColor": "#010409", "background": "#0d1117", "mainBkg": "#161b22", "secondBkg": "#0d1117", "tertiaryBkg": "#010409", "textColor": "#e6edf3", "border1": "#30363d", "border2": "#21262d", "arrowheadColor": "#7d8590", "fontFamily": "ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace", "fontSize": "14px", "nodeBorder": "#30363d", "clusterBkg": "#161b22", "clusterBorder": "#30363d", "defaultLinkColor": "#7d8590", "titleColor": "#e6edf3", "edgeLabelBackground": "#161b22", "nodeTextColor": "#e6edf3"}}}%%
flowchart TD
    Start([Event Occurs in HA]) --> TriggerType{Determine<br/>Trigger Type}

    TriggerType -->|Time| TimeEx[Time Trigger<br/>at: input_datetime.morning]
    TriggerType -->|State| StateEx[State Trigger<br/>entity: sensor changes]
    TriggerType -->|Zone| ZoneEx[Zone Trigger<br/>zone: home, event: enter]
    TriggerType -->|Numeric State| NumericEx[Numeric State Trigger<br/>entity: sensor.pm_10<br/>above: 150]

    TimeEx --> Example1[Morning Automation<br/>Adaptive Lighting Sleep Off]
    StateEx --> Example2[State Change<br/>Adaptive Lighting Manual Reset]
    ZoneEx --> Example3[Home Enter<br/>Turn on lights & climate]
    NumericEx --> Example4[PM10 Alert<br/>Notify when > 150]

    Example1 --> CheckMode{Check<br/>Automation Mode}
    Example2 --> CheckMode
    Example3 --> CheckMode
    Example4 --> CheckMode

    CheckMode -->|single| Single[Only one instance<br/>Skip if running]
    CheckMode -->|restart| Restart[Stop current<br/>Restart automation]
    CheckMode -->|queued| Queued[Add to queue<br/>Run after current]
    CheckMode -->|parallel| Parallel[Run multiple<br/>instances]

    Single --> CanRun{Already<br/>Running?}
    CanRun -->|Yes| Skip[Skip Execution]
    CanRun -->|No| EvalCond

    Restart --> RestartCurrent[Stop Current] --> EvalCond
    Queued --> AddQueue[Add to Queue] --> EvalCond
    Parallel --> EvalCond[Evaluate Conditions]

    EvalCond --> CondCheck{All Conditions<br/>Met?}
    CondCheck -->|No| Skip
    CondCheck -->|Yes| Execute[Execute Actions]

    Execute --> Action1[Service Calls]
    Execute --> Action2[State Changes]
    Execute --> Action3[Notifications]

    Action1 --> Complete([Automation Complete])
    Action2 --> Complete
    Action3 --> Complete
    Skip --> Complete

    style Start fill:#0d1117,stroke:#30363d,color:#e6edf3
    style Complete fill:#0d1117,stroke:#30363d,color:#e6edf3
    style TriggerType fill:#161b22,stroke:#30363d,color:#e6edf3
    style CheckMode fill:#161b22,stroke:#30363d,color:#e6edf3
    style CondCheck fill:#161b22,stroke:#30363d,color:#e6edf3
    style CanRun fill:#161b22,stroke:#30363d,color:#e6edf3
    style TimeEx fill:#161b22,stroke:#58a6ff,color:#e6edf3
    style StateEx fill:#161b22,stroke:#58a6ff,color:#e6edf3
    style ZoneEx fill:#161b22,stroke:#58a6ff,color:#e6edf3
    style NumericEx fill:#161b22,stroke:#58a6ff,color:#e6edf3
    style Example1 fill:#161b22,stroke:#3fb950,color:#e6edf3
    style Example2 fill:#161b22,stroke:#3fb950,color:#e6edf3
    style Example3 fill:#161b22,stroke:#3fb950,color:#e6edf3
    style Example4 fill:#161b22,stroke:#3fb950,color:#e6edf3
    style Single fill:#161b22,stroke:#f778ba,color:#e6edf3
    style Restart fill:#161b22,stroke:#f778ba,color:#e6edf3
    style Queued fill:#161b22,stroke:#f778ba,color:#e6edf3
    style Parallel fill:#161b22,stroke:#f778ba,color:#e6edf3
    style Execute fill:#161b22,stroke:#3fb950,color:#e6edf3
    style Skip fill:#161b22,stroke:#f85149,color:#e6edf3
```

### Trigger Types

#### 1. Time Trigger

Executes at a specific time.

```yaml
trigger:
  - platform: time
    at: input_datetime.morning
```

**Use cases:**

- Morning routines
- Evening lighting changes
- Scheduled tasks

**Example:** `bedroom_bedtime`

- Triggers at bedtime
- Turns on air purifier in auto mode

#### 2. State Trigger

Executes when an entity changes state.

```yaml
trigger:
  - platform: state
    entity_id: light.bedroom
    from: 'off'
    to: 'on'
```

**Use cases:**

- Response to manual control
- Cascading automations
- Reset logic

**Example:** `bedroom_presence_off_thermostat`

- Fires when `binary_sensor.bedroom_presence_presence` goes `off` and stays `off` for 15 s (`for: seconds: 15`)
- Turns off both bedroom thermostats (see [Example 6](#example-6-presence-based-climate-control))

#### 3. Zone Trigger

Executes when a device enters or leaves a zone.

```yaml
trigger:
  - platform: zone
    entity_id: device_tracker.pixel_6_pro
    zone: zone.home
    event: enter
```

**Use cases:**

- Arrival automations
- Departure routines
- Location-based triggers

**Example:** `shared_zone_home_enter`

- Turns on lights
- Enables climate control
- Activates humidifier

#### 4. Numeric State Trigger

Executes when a sensor crosses a threshold.

```yaml
trigger:
  - platform: numeric_state
    entity_id: sensor.bedroom_sen55_pm_10
    above: 150
```

**Use cases:**

- Environmental alerts
- Safety notifications
- Threshold-based actions

**Example:** `bedroom_pm_10`

- Alerts when PM10 exceeds 150 µg/m³
- Suggests running air purifier

### Automation Modes

#### single (Implicit default)

- Only one instance runs at a time
- New triggers are ignored while running
- Best for: Non-overlapping automations
- This mode is implicit in Home Assistant and is usually omitted from YAML.

#### restart

- Stops current execution
- Restarts from beginning
- Best for: Presence detection, motion lighting

```yaml
mode: restart
```

#### queued

- Queues new triggers
- Runs them sequentially
- Best for: Sequential tasks

```yaml
mode: queued
max: 5 # Maximum queue size
```

#### parallel

- Runs multiple instances simultaneously
- Best for: Independent actions per trigger

```yaml
mode: parallel
max: 10 # Maximum parallel instances
```

---

## Bedroom AC Off-on-Vacancy Flow

When the bedroom is vacated, the ESPHome LD2412 radar (`binary_sensor.bedroom_presence_presence`, device `bedroom-presence`) must hold `off` for **15 s** before `automation.bedroom_presence_off_thermostat` fires. The automation is gated by two helper conditions — `input_boolean.bedroom_presence_detection` must be `on` and `input_boolean.bedroom_thermostat_manual` must be `off` — and then calls `climate.turn_off` on both `climate.bedroom_thermostat_cool` and `climate.bedroom_thermostat_heat`. Because the cool thermostat (generic_thermostat, `ac_mode: true`) uses `switch.bedroom_air_conditioner_virtual` as its heater, turning it off cascades into the template switch's `turn_off` action, which runs `script.bedroom_air_conditioner_off`. The script only proceeds while the virtual switch reports `on`, debounces up to **30 s** (`timeout: '00:00:30'`), then sends a Harmony `remote.send_command` `PowerToggle` (device `74936935`) to cut the physical AC. On return, presence `on` (no hold) fires `automation.bedroom_presence_on_thermostat`, which calls `climate.turn_on` and resumes cooling at the stored setpoint (e.g., 78 °F).

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#161b22", "primaryTextColor": "#e6edf3", "primaryBorderColor": "#30363d", "lineColor": "#7d8590", "secondaryColor": "#0d1117", "tertiaryColor": "#010409", "background": "#0d1117", "mainBkg": "#161b22", "secondBkg": "#0d1117", "tertiaryBkg": "#010409", "textColor": "#e6edf3", "border1": "#30363d", "border2": "#21262d", "arrowheadColor": "#7d8590", "fontFamily": "ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace", "fontSize": "14px", "nodeBorder": "#30363d", "clusterBkg": "#161b22", "clusterBorder": "#30363d", "defaultLinkColor": "#7d8590", "titleColor": "#e6edf3", "edgeLabelBackground": "#161b22", "nodeTextColor": "#e6edf3"}}}%%
flowchart TD
    Sensor["binary_sensor.bedroom_presence_presence<br/>ESPHome LD2412 mmWave · bedroom-presence"] -->|"off · hold 15 s"| OffAuto["automation.bedroom_presence_off_thermostat<br/>packages/areas/bedroom/presence/off/thermostat.yaml"]

    OffAuto --> Gate1{"input_boolean.bedroom_presence_detection<br/>== 'on'?"}
    Gate1 -->|no| Skip([No action])
    Gate1 -->|yes| Gate2{"input_boolean.bedroom_thermostat_manual<br/>== 'off'?"}
    Gate2 -->|no| Skip
    Gate2 -->|yes| TurnOff["climate.turn_off<br/>cool + heat"]

    TurnOff -->|cool| Cool["climate.bedroom_thermostat_cool<br/>generic_thermostat · ac_mode: true"]
    TurnOff -->|heat| Heat["climate.bedroom_thermostat_heat<br/>generic_thermostat"]
    Heat --> Skip
    Cool -->|"heater → switch.turn_off"| Virtual["switch.bedroom_air_conditioner_virtual<br/>template switch"]
    Virtual -->|turn_off| OffScript["script.bedroom_air_conditioner_off<br/>packages/areas/bedroom/script/air_conditioner/off.yaml"]
    OffScript --> Guard{"switch.bedroom_air_conditioner_virtual<br/>state == 'on'?"}
    Guard -->|no| Skip
    Guard -->|yes| Wait["30 s debounce<br/>timeout '00:00:30'"]
    Wait -->|"remote.send_command"| Harmony["PowerToggle<br/>Harmony device 74936935"]
    Harmony -->|"physical relay / IR"| AcOff(["AC off"])

    Sensor -.->|"on · no hold"| OnAuto["automation.bedroom_presence_on_thermostat<br/>packages/areas/bedroom/presence/on/thermostat.yaml"]
    OnAuto -.->|"climate.turn_on"| Resume["Resumes cooling<br/>at stored setpoint · e.g., 78 °F"]
    Resume -.-> Virtual

    style Sensor fill:#161b22,stroke:#58a6ff,color:#e6edf3
    style OffAuto fill:#161b22,stroke:#58a6ff,color:#e6edf3
    style Gate1 fill:#0d1117,stroke:#30363d,color:#e6edf3
    style Gate2 fill:#0d1117,stroke:#30363d,color:#e6edf3
    style TurnOff fill:#161b22,stroke:#3fb950,color:#e6edf3
    style Cool fill:#161b22,stroke:#30363d,color:#e6edf3
    style Heat fill:#161b22,stroke:#30363d,color:#e6edf3
    style Virtual fill:#161b22,stroke:#f778ba,color:#e6edf3
    style OffScript fill:#161b22,stroke:#f778ba,color:#e6edf3
    style Guard fill:#0d1117,stroke:#30363d,color:#e6edf3
    style Wait fill:#161b22,stroke:#f778ba,color:#e6edf3
    style Harmony fill:#161b22,stroke:#3fb950,color:#e6edf3
    style AcOff fill:#0d1117,stroke:#3fb950,color:#e6edf3
    style Skip fill:#0d1117,stroke:#f85149,color:#e6edf3
    style OnAuto fill:#161b22,stroke:#58a6ff,color:#e6edf3
    style Resume fill:#161b22,stroke:#3fb950,color:#e6edf3
```

---

## Best Practices

### 1. File Organization

**Do:**

- Group related automations by area or domain
- Use descriptive filenames that match content
- Keep files small and focused (single responsibility)
- Keep package-owned `input_*` helpers in a separate standalone package file; use a feature-scoped `_input` name when one feature spans multiple input domains
- Move user-configurable values into helpers instead of hard-coding them in automation or script logic, and surface those helpers on the unified Configuration dashboard
- Use subdirectories for complex areas

**Don't:**

- Mix unrelated automations in one file
- Create deeply nested directory structures
- Use generic names like `automation1.yaml`
- Leave user-editable entity targets, schedules, thresholds, or toggles hard-coded in logic packages

### 2. Naming Conventions

**Do:**

- Use snake_case for all names
- Include context in names (area, domain, feature)
- Keep automation aliases descriptive
- Use unique, meaningful IDs

**Don't:**

- Use spaces or special characters
- Create ambiguous names
- Reuse IDs across automations

### 3. Automation Structure

**Do:**

- Add comments explaining complex logic
- Use descriptive aliases
- Include package path in comments
- Set appropriate mode for use case

**Don't:**

- Declare `mode: single` explicitly; it is implicit and usually omitted.
- Create empty conditions
- Put comments at the end of blocks

**Example:**

```yaml
# Package path: packages/areas/bedroom/pm_10.yaml
bedroom_pm_10:
  # Alerts when particulate matter exceeds the safe bedroom threshold.
  automation:
    - alias: 'Bedroom - PM10 Alert'
      id: bedroom_automation_pm_10
      description: 'Notify when bedroom SEN55 PM10 exceeds 150 ug/m3.'
      trigger:
        - platform: numeric_state
          entity_id: sensor.bedroom_sen55_pm_10
          above: 150
      action:
        - service: notify.mobile_app_pixel_6_pro
          data:
            title: 'Bedroom Air Quality'
            message: >-
              PM10 is {{ states('sensor.bedroom_sen55_pm_10') }} ug/m3.
              Consider running the air purifier.
```

### 4. Testing and Debugging

**Do:**

- Test automations after creation
- Use Developer Tools > States to check entity states
- Review `home-assistant.log` for errors
- Use `pnpm reload` to reload configurations

**Don't:**

- Deploy untested automations
- Ignore warnings in logs
- Skip validation before committing

### 5. Maintenance

**Do:**

- Document complex logic
- Keep related automations together
- Regularly review and clean up unused automations
- Version control your configuration

**Don't:**

- Leave commented-out code indefinitely
- Create duplicate automations
- Ignore deprecation warnings

---

## Examples

### Example 1: Time-Based Automation

**File:** `packages/areas/bedroom/bedtime.yaml`

**Package Name:** `bedroom_bedtime`

```yaml
bedroom_bedtime:
  automation:
    - trigger:
        platform: time
        at: input_datetime.bedroom_bedtime
      action:
        - service: fan.turn_on
          data:
            preset_mode: auto
          target:
            entity_id: fan.bedroom_air_purifier
      alias: 'Bedroom - Bedtime'
      id: bedroom_bedtime
```

**Purpose:** Turns on the bedroom air purifier in auto mode at bedtime.

**Key Points:**

- Uses `input_datetime` for configurable timing
- Simple single action
- No conditions needed
- Mode defaults to `single` in Home Assistant and is usually omitted

---

### Example 2: Numeric State Alert

**File:** `packages/areas/bedroom/pm_10.yaml`

**Package Name:** `bedroom_pm_10`

```yaml
bedroom_pm_10:
  # Alerts when particulate matter exceeds the safe bedroom threshold.
  automation:
    - alias: 'Bedroom - PM10 Alert'
      id: bedroom_automation_pm_10
      description: 'Notify when bedroom SEN55 PM10 exceeds 150 ug/m3.'
      trigger:
        - platform: numeric_state
          entity_id: sensor.bedroom_sen55_pm_10
          above: 150
      action:
        - service: notify.mobile_app_pixel_6_pro
          data:
            title: 'Bedroom Air Quality'
            message: >-
              PM10 is {{ states('sensor.bedroom_sen55_pm_10') }} ug/m3.
              Consider running the air purifier.
```

**Purpose:** Sends a mobile notification when PM10 levels exceed safe thresholds.

**Key Points:**

- Monitors air quality sensor
- Uses template in message for current value
- Add `for:` in the trigger when you need debounce behavior
- Clear, actionable message

---

### Example 3: Zone-Based Automation

**File:** `packages/shared/zone/home/enter.yaml`

**Package Name:** `shared_zone_home_enter`

```yaml
shared_zone_home_enter:
  automation:
    action:
      - choose:
          - conditions:
              - condition: state
                entity_id: input_select.bedroom_climate_zone
                state: 'Home'
            sequence:
              # Turn on the lights
              - service: light.turn_on
                target:
                  entity_id: light.bedroom_light_group_zigbee
              # Turn on the thermostat
              - service: climate.turn_on
                target:
                  entity_id: climate.bedroom_thermostat
              # Turn on the humidifier
              - service: humidifier.turn_on
                target:
                  entity_id: humidifier.bedroom_humidifier_virtual
    alias: Home - Andrew - Enter
    id: zone_home_andrew_enter
    trigger:
      - entity_id: device_tracker.pixel_6_pro
        event: enter
        platform: zone
        zone: zone.home
```

**Purpose:** When arriving home, activates bedroom climate and lighting.

**Key Points:**

- Zone trigger for location awareness
- Conditional logic with choose
- Multiple coordinated actions
- Respects climate zone preference
- The companion zone-leave automations call `climate.turn_off` on `climate.bedroom_thermostat` as a phone-zone backup; room-vacancy handling lives in the presence automations (see [Example 6](#example-6-presence-based-climate-control))

---

### Example 4: Conditional Time Automation

**File:** `packages/integrations/adaptive_lighting/sleep_mode/on/weekday.yaml`

**Package Name:** `integrations_adaptive_lighting_sleep_mode_on_weekday`

```yaml
integrations_adaptive_lighting_sleep_mode_on_weekday:
  automation:
    - action:
        - service: switch.turn_on
          target:
            entity_id: switch.adaptive_lighting_sleep_mode_common
      alias: Adaptive Lighting - Sleep Mode - On - Weekday
      condition:
        - condition: time
          weekday:
            - mon
            - tue
            - wed
            - thu
            - sun
      id: adaptive_lighting_sleep_mode_on_weekday
      trigger:
        - at: input_datetime.adaptive_lighting_sleep_mode_on_weekday
          platform: time
```

Pair `input_datetime.adaptive_lighting_sleep_mode_on_weekday` with a separate standalone input package, for example `integrations_adaptive_lighting_sleep_mode_on_weekday_input`, so the logic file stays focused on the automation.

**Purpose:** Enables adaptive lighting sleep mode on weekday evenings.

**Key Points:**

- Time-based trigger with weekday condition
- References a helper defined in a separate standalone input package
- Only runs on specified days
- Keeps the logic package focused on automation behavior

---

### Example 5: Reminder Automation

**File:** `packages/reminders/brush_teeth.yaml`

**Package Name:** `reminders_brush_teeth`

```yaml
reminders_brush_teeth:
  automation:
    - id: morning_brush_teeth_reminder
      alias: Morning Brush Teeth Reminder
      description: Reminds to brush teeth in the morning
      trigger:
        platform: time
        at: '07:00:00'
      condition:
        condition: state
        entity_id: input_boolean.brush_teeth_reminder
        state: 'on'
      action:
        - service: persistent_notification.create
          data:
            title: 'Morning Reminder'
            message: 'Time to brush your teeth!'
            notification_id: 'morning_brush_teeth_reminder'
        - service: notify.mobile_app_pixel_6_pro
          data:
            title: 'Morning Routine'
            message: "Don't forget to brush your teeth!"
            data:
              actions:
                - action: 'MARK_COMPLETE'
                  title: 'Mark as Complete'

    - id: evening_brush_teeth_reminder
      alias: Evening Brush Teeth Reminder
      description: Reminds to brush teeth in the evening
      trigger:
        platform: time
        at: '21:00:00'
      condition:
        condition: state
        entity_id: input_boolean.brush_teeth_reminder
        state: 'on'
      action:
        - service: persistent_notification.create
          data:
            title: 'Evening Reminder'
            message: 'Time to brush your teeth!'
            notification_id: 'evening_brush_teeth_reminder'
        - service: notify.mobile_app_pixel_6_pro
          data:
            title: 'Evening Routine'
            message: "Don't forget to brush your teeth!"
            data:
              actions:
                - action: 'MARK_COMPLETE'
                  title: 'Mark as Complete'
```

Define `input_boolean.brush_teeth_reminder` in a separate standalone input package, for example `reminders_brush_teeth_input`, instead of in the same file as the automations.

**Purpose:** Daily reminders for brushing teeth, morning and evening.

**Key Points:**

- Multiple automations in one package
- Toggle switch lives in a separate standalone input package
- Both persistent notifications and mobile notifications
- Actionable notifications
- Keeps helper ownership separate from automation logic

---

### Example 6: Presence-Based Climate Control

**Files:** `packages/areas/bedroom/presence/on/thermostat.yaml`, `packages/areas/bedroom/presence/off/thermostat.yaml`, and `packages/areas/bedroom/script/air_conditioner/off.yaml`

**Package Names:** `bedroom_presence_on_thermostat` / `bedroom_presence_off_thermostat` / `bedroom_script_air_conditioner_off`

```yaml
# packages/areas/bedroom/presence/on/thermostat.yaml
bedroom_presence_on_thermostat:
  automation:
    action:
      - service: climate.turn_on
        target:
          entity_id:
            - climate.bedroom_thermostat_cool
            - climate.bedroom_thermostat_heat
    alias: Bedroom - Presence - On - Thermostat
    condition:
      - condition: state
        entity_id: input_boolean.bedroom_presence_detection
        state: 'on'
      - condition: state
        entity_id: input_boolean.bedroom_thermostat_manual
        state: 'off'
    id: bedroom_presence_on_thermostat
    trigger:
      - entity_id: binary_sensor.bedroom_presence_presence
        from: 'off'
        platform: state
        to: 'on'
```

```yaml
# packages/areas/bedroom/presence/off/thermostat.yaml
bedroom_presence_off_thermostat:
  automation:
    action:
      - service: climate.turn_off
        target:
          entity_id:
            - climate.bedroom_thermostat_cool
            - climate.bedroom_thermostat_heat
    alias: Bedroom - Presence - Off - Thermostat
    condition:
      - condition: state
        entity_id: input_boolean.bedroom_presence_detection
        state: 'on'
      - condition: state
        entity_id: input_boolean.bedroom_thermostat_manual
        state: 'off'
    id: bedroom_presence_off_thermostat
    trigger:
      - entity_id: binary_sensor.bedroom_presence_presence
        for:
          seconds: 15
        platform: state
        to: 'off'
```

```yaml
# packages/areas/bedroom/script/air_conditioner/off.yaml
bedroom_script_air_conditioner_off:
  script:
    bedroom_air_conditioner_off:
      alias: Bedroom - Air Conditioner - Off
      sequence:
        - condition: state
          entity_id: switch.bedroom_air_conditioner_virtual
          state: 'on'
        - wait_template: >-
            {{ (as_timestamp(now()) - as_timestamp(states.switch.bedroom_air_conditioner_virtual.last_changed)) > 30 }}
          timeout: '00:00:30'
        - service: remote.send_command
          target:
            device_id: 3e7ee94a7c26430387bfc75775ba00bd
          data:
            device: '74936935'
            command: PowerToggle
```

**Purpose:** Turns the bedroom air conditioner off when the room is vacated and back on when presence returns. Vacating the room starts a 15 s hold on `binary_sensor.bedroom_presence_presence`; once it holds, `climate.turn_off` flips both thermostats (`climate.bedroom_thermostat_cool` and `climate.bedroom_thermostat_heat`) to `off`. The generic thermostat turns off its heater switch, the template switch `switch.bedroom_air_conditioner_virtual` follows, and `script.bedroom_air_conditioner_off` debounces for at most 30 s (`timeout: '00:00:30'`) before sending the Harmony `PowerToggle` that powers the physical AC off. When presence returns, `climate.turn_on` resumes both thermostats at the last setpoint (78 °F cool default).

**Key Points:**

- Symmetric on/off pair on the same presence sensor: on fires immediately (`from: 'off'` → `to: 'on'`), off requires a 15 s hold to absorb radar blips
- The off action is `climate.turn_off`, not setpoint changes — previously the off path only raised away setpoints (80 °F cool / 62 °F heat) behind a 1-minute hold that almost never completed, so the AC never stopped
- Both automations are gated by `input_boolean.bedroom_presence_detection` (`on`) and `input_boolean.bedroom_thermostat_manual` (`off`) so manual control wins
- The physical toggle is a debounced Harmony IR `PowerToggle`, bounded by `timeout: '00:00:30'` so the AC powers down within ~30–60 s of vacancy
- Zone-leave automations (`packages/shared/zone/*/leave.yaml`) provide a phone-zone backup that also calls `climate.turn_off`

---

## Troubleshooting

### Common Issues

#### 1. Automation Not Firing

**Symptoms:**

- Trigger event occurs but automation doesn't run
- No errors in logs

**Diagnosis:**

1. Check automation is enabled in UI
2. Verify trigger entity exists and is correct
3. Test conditions manually in Developer Tools
4. Check automation mode isn't preventing execution
5. Review trace in Developer Tools > Automation
6. Check the trigger's `for:` hold — a hold that is rarely satisfied (for example a long hold on a flickering sensor) silently prevents the automation from ever firing; compare `last_triggered` age against sibling automations on the same entity

**Solutions:**

- Enable automation in UI
- Fix entity_id references
- Adjust conditions
- Change mode if needed
- Shorten or remove an unsatisfiable `for:` hold so the trigger can fire

#### 2. Configuration Not Loading

**Symptoms:**

- Changes don't appear after reload
- Errors on startup

**Diagnosis:**

1. Check YAML syntax with online validator
2. Review `home-assistant.log` for errors
3. Verify package name is unique
4. Check for duplicate IDs

**Solutions:**

- Fix YAML syntax errors
- Rename conflicting packages
- Use unique IDs for all automations
- Run `pnpm reload` to see errors

#### 3. Automation Firing Too Often

**Symptoms:**

- Actions repeat unexpectedly
- Multiple notifications

**Diagnosis:**

1. Check automation mode
2. Review trigger conditions
3. Look for trigger loops (automation triggering itself)
4. Check for multiple automations with same trigger

**Solutions:**

- Use `mode: restart` or `mode: queued` when overlap must be controlled
- Add cooldown with `for:` in trigger
- Add conditions to prevent loops
- Consolidate duplicate automations

#### 4. Package Merge Conflicts

**Symptoms:**

- Some automations missing
- Unexpected behavior

**Diagnosis:**

1. Check for duplicate package names
2. Verify domain names are correct
3. Look for conflicting IDs

**Solutions:**

- Use unique package names
- Ensure package names follow conventions
- Use unique automation IDs

### Debugging Tools

#### Developer Tools

1. **States Tab:**
   - View current state of all entities
   - Check if sensors/switches are working

2. **Services Tab:**
   - Test service calls manually
   - Verify syntax before using in automation

3. **Automations Tab:**
   - View all automations
   - Enable/disable individual automations
   - Trigger manually for testing
   - View execution traces

#### Logs

Check `home-assistant.log` for:

- Syntax errors
- Runtime errors
- Automation triggers
- Service call failures

Enable debug logging in `packages/logger.yaml`:

```yaml
logger:
  logs:
    homeassistant.components.automation: debug
```

#### Reload Commands

Use `pnpm reload` to run:

```bash
npx hass-cli call homeassistant reload_all
```

This reloads:

- Automations
- Scripts
- Groups
- Input helpers
- And more

When migrating user-editable values from hard-coded YAML into new helpers, do not add helper `initial` values just to force the current setting into place. Reload the configuration, restart Home Assistant core if the brand-new helper entities do not register yet, seed the new helper state once with an explicit service call or committed manual migration script, then verify the resulting runtime state so later user edits continue to persist.

For the background music helper migration, use `script.background_music_seed_helper_defaults` once after the new helper entities exist. It seeds the legacy play target, stop target, and Monday-through-Friday schedule only when the target helpers are still blank, so later user edits are not overwritten. The live background music script and weekday automations intentionally fail closed until those helper values are populated, so run the seed script before expecting the schedule to resume on an existing install.

### Best Practices for Debugging

1. **Make small changes:** Test one thing at a time
2. **Use aliases:** Descriptive names help identify issues
3. **Add descriptions:** Document complex logic
4. **Test incrementally:** Verify each step works
5. **Review traces:** Use automation traces to see execution flow
6. **Check logs regularly:** Catch errors early
7. **Use version control:** Easy rollback if something breaks

---

## Additional Resources

### Home Assistant Documentation

- [Automations](https://www.home-assistant.io/docs/automation/)
- [Packages](https://www.home-assistant.io/docs/configuration/packages/)
- [Triggers](https://www.home-assistant.io/docs/automation/trigger/)
- [Conditions](https://www.home-assistant.io/docs/automation/condition/)
- [Actions](https://www.home-assistant.io/docs/automation/action/)

### Community Resources

- [Home Assistant Community Forum](https://community.home-assistant.io/)
- [Home Assistant Reddit](https://www.reddit.com/r/homeassistant/)
- [Home Assistant Discord](https://discord.gg/home-assistant)

### Tools

- **YAML Validators:**
  - [YAML Lint](http://www.yamllint.com/)
  - VS Code with Home Assistant extension

- **CLI Tools:**
  - `hass-cli` - Command-line interface for Home Assistant
  - `yamllint` - YAML linter

---

## Conclusion

The packages automation system provides a powerful, modular approach to Home Assistant configuration. By following the organizational patterns and naming conventions documented here, you can create a maintainable, scalable smart home setup.

Key takeaways:

- **Organize by purpose:** Use areas for location-based, domains for cross-cutting concerns
- **Follow naming conventions:** Consistent names make navigation easier
- **Keep it modular:** Small, focused files are easier to maintain
- **Document your work:** Comments and descriptions save time later
- **Test thoroughly:** Verify automations before deploying

Remember: Good organization at the start pays dividends as your system grows. Take time to structure your packages properly, and you'll thank yourself later.

## Bedroom Night Radio

`packages/areas/bedroom/display/night.yaml` plays radio daily on the bedroom display through Music Assistant. The time and URI are configured by the helpers in `display/night_input.yaml`, available in both bedroom Configuration views. They are seeded to 22:00 (Home Assistant local time) and `library://radio/5`; subsequent user changes persist.

## Bedroom Morning and Seasonal Blinds

`packages/areas/bedroom/blinds/morning.yaml` opens all bedroom blinds daily at
`input_datetime.bedroom_morning` (configured to 08:00), independently of automatic
sun tracking. The existing Morning helper is available in the unified Configuration
dashboard. Sunrise, TV-off and manual-reset enable automatic control only while
`sensor.season` is `summer`. The season guard in `blinds/automatic.yaml` turns
automatic control off outside summer, including after startup, reload, season
changes or a direct attempt to enable it. Unknown or unavailable season fails closed.
