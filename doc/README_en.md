<img src="https://raw.githubusercontent.com/NetZhizni/ha-dtek-krem-outages/main/custom_components/dtek_krem_outages/brand/icon.png" alt="DTEK KREM Outages" width="96" align="right">

# DTEK KREM Outages

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://hacs.xyz/)
[![Validate](https://github.com/NetZhizni/ha-dtek-krem-outages/actions/workflows/validate.yml/badge.svg)](https://github.com/NetZhizni/ha-dtek-krem-outages/actions/workflows/validate.yml)
[![Tests](https://github.com/NetZhizni/ha-dtek-krem-outages/actions/workflows/tests.yml/badge.svg)](https://github.com/NetZhizni/ha-dtek-krem-outages/actions/workflows/tests.yml)

[Українська](../README.md) | **English**

Home Assistant integration for the power outage schedules of [DTEK Kyiv Regional Electric Networks](https://www.dtek-krem.com.ua/ua/shutdowns) (DTEK KREM, Kyiv region). It shows your group, the schedule for today and tomorrow and the outages reported for your address, and fires events when the schedule changes or an outage is about to start.

> Data provided by [DTEK KREM](https://www.dtek-krem.com.ua/ua/shutdowns). This project is not affiliated with DTEK.

## What it is

You pick your settlement, street and house the same way as on the DTEK website. The integration finds your group ("черга"), polls DTEK every few minutes and creates a device with sensors, a calendar and an event entity. It is configured entirely in the UI.

The schedule changes often, sometimes several times a day. So the integration:

- **keeps the current state** in Home Assistant storage: the schedule by day, its DTEK version, the weekly schedule of possible outages and the outage reported for the address. A restart, or both data sources being down (common during blackouts), doesn't lose the schedule: entities keep working on what is stored, and the `data_status` attribute tells that the last update did not confirm it;
- **applies a new version only to the future**: half-hours that already passed keep what was in effect, the current and later half-hours take the new values. Days DTEK doesn't list (tomorrow before it is published) are kept;
- **shows what the DTEK website shows**: when the page hides the schedule of the day or the weekly schedule of possible outages, the entities and the calendar hide it too;
- **follows every group of the house**: when DTEK lists several groups for the address (including one added later), the other groups are shown in a calendar of their own and, if wanted, combined with the main one into one schedule;
- **announces changes**: `schedule_published` (a new day appeared, usually tomorrow) and `schedule_changed` (the rest of a day changed), with the new and the previous outages;
- **warns before outages**: `outage_warning` before a scheduled outage starts, `possible_outage_warning` before a possible outage in the schedule of the day and `outage_end_warning` before an outage ends (power returns), each at the times you tick (e.g. 30 and 5 minutes). `outage_started` and `outage_ended` come at the exact times, without waiting for the next poll.

## What it looks like

<img src="https://raw.githubusercontent.com/NetZhizni/ha-dtek-krem-outages/main/doc/images/dashboard.png" alt="Markdown, Entities and Calendar cards with the integration's data" width="640">

Setup: settlement → street → house, the same as on the DTEK site.

<img src="https://raw.githubusercontent.com/NetZhizni/ha-dtek-krem-outages/main/doc/images/setup.gif" alt="Adding the integration: choosing the settlement, street and house" width="400">

| Device | Calendar |
|---|---|
| <img src="https://raw.githubusercontent.com/NetZhizni/ha-dtek-krem-outages/main/doc/images/device.png" alt="Device page with the sensors" width="380"> | <img src="https://raw.githubusercontent.com/NetZhizni/ha-dtek-krem-outages/main/doc/images/calendar.png" alt="Outage calendar with an event" width="480"> |

Screenshots are from a Home Assistant instance with the Ukrainian UI.

## How it gets the data

| Source | What | When |
|---|---|---|
| [dtek-krem.com.ua](https://www.dtek-krem.com.ua/ua/shutdowns) | Houses of your street with their group and current outage, the actual schedule (`fact`), the weekly schedule (`preset`) and the flags telling what of it the page shows | Every update |
| [uapowerguardkit/outage-data-ua](https://github.com/uapowerguardkit/outage-data-ua) (public mirror of the same `fact`/`preset`, updated about every 5 min) | Schedule only, no address data | Only when DTEK fails, and only if its version is newer; always for an entry without an address |

The DTEK pages are behind an anti-bot JavaScript challenge, but the endpoint the shutdowns page loads its data from (`POST /ua/ajax`) is not. The integration uses that endpoint like the page does: with the site's CSRF token, one request per entry per update and an honest User-Agent. It sends the version it already has, and DTEK includes the schedule only when there is a newer one, so most answers are a few kilobytes. The integration does not get around the anti-bot challenge and does not pretend to be a browser.

After a failed request the update interval doubles (5 → 10 → 15 min by default, with a little random jitter) and returns to normal after the first successful answer. This keeps the integration from flooding DTEK while the site isn't answering.

## Installation

> Home Assistant version requirement:
>
> - Core $\geq$ 2025.8

### Method 1: [HACS](https://hacs.xyz/) (recommended)

[![Open your Home Assistant instance and open the DTEK KREM Outages repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=NetZhizni&repository=ha-dtek-krem-outages&category=integration)

Or find it in HACS yourself, there's no need to add the repository by hand:

1. Open HACS, type **DTEK KREM Outages** in the search box → open it → **Download**.
2. Restart Home Assistant.

### Method 2: Git clone from GitHub

```bash
cd /config
git clone https://github.com/NetZhizni/ha-dtek-krem-outages.git
mkdir -p custom_components
cp -r ha-dtek-krem-outages/custom_components/dtek_krem_outages custom_components/
```

Restart Home Assistant afterwards. To switch to a release later, `git fetch --tags && git checkout <version>` in the clone and copy the folder again.

### Method 3: Manual installation via [Samba](https://github.com/home-assistant/addons/tree/master/samba) / [FTPS](https://github.com/hassio-addons/addon-ftp)

1. Download the latest release from [Releases](https://github.com/NetZhizni/ha-dtek-krem-outages/releases).
2. Copy `custom_components/dtek_krem_outages` into `config/custom_components`.
3. Restart Home Assistant.

## Configuration

[![Open your Home Assistant instance and start setting up a new DTEK KREM Outages integration instance.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=dtek_krem_outages)

**Settings → Devices & services → Add integration → DTEK KREM Outages**, then:

1. **Settlement**: start typing, e.g. `Бориспіль`. The list is the one DTEK uses (about 1200 settlements).
2. **Street**: villages without street names have `Без вулиці`. DTEK lists some places under several spellings (`с. Софіївська Борщагівка` and `Софіївська Борщагівка`). The streets of all of them are shown, the ones of another spelling with it in brackets, so the settlement you picked does not matter.
3. **House**: as DTEK lists it (`43`, `8 а`, `1/2`, ...). Optionally give the entry a short **Name**, e.g. `Home`: entity IDs are built from it (`sensor.home_next_outage`). The examples below assume that name. **Language of entity names**: Ukrainian (default), English or Russian, see the options below.
4. **Group**: asked only when DTEK lists no group or several groups for the house. Otherwise the group is detected. It doesn't change by itself afterwards: if DTEK starts listing other groups for the house without it, the integration offers to change it, see [Changing the main group](#changing-the-main-group). With several groups, the one you choose is the main group and the others are followed too, see [Several groups at one address](#several-groups-at-one-address). During a stabilization outage DTEK lists only the group of that outage for the house, so then the integration offers every group with that one chosen.

Each address can be added once; add several entries for several addresses. **⋮ → Reconfigure** changes the address or group.

### When DTEK is unavailable

When the list of settlements can't be loaded from DTEK while adding the entry, the integration offers two choices:

- **Try again**;
- **Follow a group without an address**: you choose the group (the DTEK website shows it after you enter the address), and the schedule comes from the mirror. There is no address data then (group detection and changes, outages at the address), so the address entities are not created. The entry gets a title like `Черга 3.1` (`Group 3.1` in English). Once DTEK is back, the address can be added with **⋮ → Reconfigure**.

### Several groups at one address

DTEK sometimes lists several groups for one house, e.g. when its entrances are on different lines. The main group is the one of the entry; the other groups DTEK lists for the house are followed with it, each with its own schedule:

- **A new group** is taken with the next update, with no reconfiguring, and a `groups_changed` event fires. The same goes after updating the integration from a version older than 0.1.5: the groups DTEK already lists are taken with the first request.
- **A group DTEK no longer lists** is dropped after three answers in a row without it (about 15 min with a 5 min interval), with a `groups_changed` event. If the house is missing from the DTEK answer, its group list is empty or DTEK doesn't answer, nothing is dropped. Its past outages stay in the `…_other_groups` calendar for 7 days, like the past schedule of the main group.
- **While DTEK reports a stabilization outage for the house**, it lists only the group of that outage. No group is dropped then (one already missing from the answers before included), such answers don't count for [changing the main group](#changing-the-main-group), while a new group is still taken. Emergency outages and planned works don't shorten the group list.
- **Where to see them**: the `calendar.…_other_groups` calendar (every event named with its group, e.g. `Group 4.2: Power outage`), the `extra_groups` attribute of `sensor.…_group` and `groups` in the `get_schedule` response.
- **Schedule mode**: the "Other groups of the address in the schedule" option tells what all entities, events, warnings and the `…_outages` calendar follow:
  - **Main group only** (default): the other groups are only in the `…_other_groups` calendar;
  - **Outage when any group is off**: every half hour takes the worst of the groups — an outage if any group has one, else a possible outage, else power;
  - **Outage when all groups are off, possible outage when some are**: an outage (`scheduled_outage`, `next_outage`, `outage_warning`) only where all groups are off at once, and where only some are, a possible outage with the `possible_outage_warning` warning. A group with no schedule for that day yet is not taken as off: an outage of the others is then only possible.
- **In the combined modes** every event of the `…_outages` calendar names the groups off during it (`Groups 3.1, 5.1`), and the warnings and outage events have a `groups` field. What already happened is not rewritten: a change of the groups or of the mode changes the schedule from now on only.
- **A group that isn't yours**: if you know your entrance is on the main group, tick the others in the "Leave out groups" option. Such a group leaves the `…_other_groups` calendar too, its past included. A group taken out of it is back as soon as the options are saved, with no `groups_changed` event.

The "any group" mode is pessimistic: a flat is usually fed by one line, so it can show outages you won't have. It helps when something the whole house shares (a lift, a pump) is on another line. The "all groups" mode suits when you don't know your group: its outages are certain, and its possible outages depend on which line is yours.

How to set it up:

1. Nothing is needed to see the other groups: they appear in the `…_other_groups` calendar (in the **Calendar** side panel, "Entry name Other groups", e.g. "Home Інші черги" with Ukrainian names) as soon as DTEK lists them. Tick both calendars to see the main and the other groups together:

   <img src="https://raw.githubusercontent.com/NetZhizni/ha-dtek-krem-outages/main/doc/images/other-groups-calendar.png" alt="Calendar: events of the main group and of group 5.1 side by side" width="480">

2. For the sensors and warnings to follow the other groups: **Settings → Devices & services → DTEK KREM Outages →** the cog next to the entry. At the bottom of the form, in **"Other groups of the address in the schedule"**, choose the mode and press **Submit**; the entry reloads by itself.

   <img src="https://raw.githubusercontent.com/NetZhizni/ha-dtek-krem-outages/main/doc/images/groups-options.png" alt="Options: the &quot;Other groups of the address in the schedule&quot; mode and &quot;Leave out groups&quot;" width="480">

3. If a group doesn't concern you, add it to **"Leave out groups"** in the same form.

When you don't know which line feeds your flat, the third mode suits: the `…_outages` calendar shows "Power outage" where all groups are off and "Possible outage" where some are, with the groups named in the event description; `outage_warning` comes before an outage of all groups, `possible_outage_warning` before a possible one.

An entry without an address doesn't know the groups of the house: its other groups are chosen in the "Other groups" option.

### Changing the main group

The main group doesn't change by itself, whether it was detected or you chose it. When DTEK lists groups for the house without the main one in three answers in a row (about 15 min with a 5 min interval), **Settings → System → Repairs** gets the repair "DTEK lists other groups for …". Answers during a stabilization outage don't count.

- **Repair**: choose one of the groups DTEK lists (groups in "Leave out groups" are not offered). The past schedule stays, the schedule of the new group is fetched at once, a `group_changed` event fires, and the group counts as chosen by you from then on (`manual: true`).
- **Ignore**: the main group stays, and the other groups are still followed.
- Once DTEK lists the main group again, the repair goes away by itself. After a restart of Home Assistant it is back at once, without waiting for new answers.

**⋮ → Reconfigure** changes the main group at any time too. The `manual` attribute of `sensor.…_group` tells how it was set.

### Options

| Option | Default | Description |
|---|---|---|
| Update interval | 5 min | Minutes between requests to DTEK, at least 2. After failures it grows for a while, up to 15 min (or your interval if it is longer) |
| Warn before an outage starts | 30 min | Checkboxes (1, 5, 10, 15, 30, 60, 120 min): when `outage_warning` fires, and `possible_outage_warning` before a possible outage in the schedule of the day, one event per ticked time; nothing ticked turns it off |
| Warn before an outage ends (power returns) | none | The same for `outage_end_warning` |
| Use the backup source | on | Take the schedule from the mirror when DTEK can't be reached. Not offered for an entry without an address, where the mirror is the only source |
| Show possible outages in the calendar | on | Fill the next 7 days without an actual schedule with the weekly schedule of possible outages, while DTEK shows that schedule on its website |
| Other groups of the address in the schedule | Main group only | What the entities, events and the `…_outages` calendar follow when there are several groups: the main one, an outage of any group, or an outage of all groups (of some, as a possible outage), see [Several groups at one address](#several-groups-at-one-address) |
| Leave out groups | none | Groups DTEK lists for the house that are not followed. Only for an entry with an address |
| Other groups | none | Groups followed besides the main one. Only for an entry without an address |
| Language of entity names | Українська | Language of the entity names and calendar events (Ukrainian, English or Russian), whatever the language of Home Assistant. Entity IDs stay in English |

The entry reloads by itself after saving.

## Entities

Each entry creates one device:

| Entity | State |
|---|---|
| `sensor.…_group` | Main group, e.g. `3.1`. Attributes: `group_id` (`GPV3.1`), `groups_at_address`, `extra_groups` (the other groups followed), `groups_mode` (`main` / `any` / `all`; the mode in effect, so `main` while there are no other groups), `manual` (`true` when you chose the group: while setting up or in Repairs), the address, `external_operator` |
| `sensor.…_groups_status` | Which groups of the address are off now, each by its own schedule: `none`, `main` (the main group only), `main_some` / `main_all` (the main and some / all other groups), `others_some` / `others_all` (only some / all other groups). Attributes: `groups_off`, `main_group`, `extra_groups`, `level` (a number 0–5: `none`, `others_some`, `others_all`, `main`, `main_some`, `main_all`), `today` and `tomorrow` — the whole day as runs `{start, end, state, level, groups, power}` (`null` until the day has a schedule). `power` is `on`, `off` or `maybe` by the schedule the entities follow, that is, by the "Other groups of the address in the schedule" option (`null` if that schedule has no such day) |
| `sensor.…_next_outage` | Start of the next scheduled outage (timestamp). Attributes: `end`, `duration_minutes` |
| `sensor.…_outage_end` | End of the outage in progress; `unknown` when there is none |
| `sensor.…_outages_today` | Scheduled outage time today, hours. Attributes: `outages_text` (`12:00–14:00, 18:00–20:30`), `outages`, `possible_text`, `schedule`, `published`, `groups` (the outages of every group alone, the main one first: `{"3.2": "06:00–07:30", "5.1": "07:00–11:00"}`) |
| `sensor.…_outages_tomorrow` | The same for tomorrow; `unknown` until DTEK publishes it |
| `sensor.…_schedule_updated` | When DTEK last changed the schedule. Attributes: `version`, `source` (`dtek` / `mirror` / `storage`) |
| `sensor.…_address_status` | What DTEK reports for the house: `none` (no outage), `stabilization`, `emergency`, `planned` or `other`. Attributes: `reason`, `start`, `end`, `active` (now between start and end), `external_operator`. `unavailable` when DTEK itself can't be reached or its answer has no such house |
| `sensor.…_estimated_restoration` | When DTEK expects the power back at the address (timestamp); `unknown` without an outage. Attribute: `reason` |
| `sensor.…_last_update` | Last time a source answered (diagnostic). Attribute: `last_error` |
| `sensor.…_dtek_connection` | What answered the last update (diagnostic): `ok` (DTEK), `mirror` (only the mirror) or `offline` (nothing, stored data in use). Attributes: `last_success`, `last_dtek_success`, `consecutive_failures`, `update_interval_minutes`, `blocked` (DTEK answered with the anti-bot challenge), `last_error`, `daily_schedule_shown`, `weekly_schedule_shown` |
| `binary_sensor.…_scheduled_outage` | `on` (shown as *Problem*) during a scheduled outage. Attributes: `start`, `end`, `next_start`, `next_end` |
| `binary_sensor.…_address_outage` | `on` (shown as *Problem*) while an outage DTEK reports for the house lasts: stabilization, emergency or planned works, with its own start and end. Attributes: `reason`, `kind`, `start`, `end`. `unavailable` when DTEK itself can't be reached or its answer has no such house |
| `calendar.…_outages` | Scheduled outages, possible outages and non-stabilization works reported for the address. Works DTEK no longer shows stay in the calendar as they went for 7 days, like the past schedule, see [Address works in the calendar](#address-works-in-the-calendar) |
| `calendar.…_other_groups` | Outages and possible outages of the other groups of the address, each named with its group. Empty while there is one group. The past of a group DTEK no longer lists stays for 7 days |
| `event.…_outage_events` | Every event below (`event_type` is the event type, attributes are its data) |

An entry without an address has no `address_status`, `estimated_restoration` and `address_outage`.

The entities computed from the schedule (`groups_status`, `next_outage`, `outage_end`, `outages_today`, `outages_tomorrow`, `scheduled_outage`, the calendars) have one more attribute, `data_status`: `current` when the last update got the schedule from DTEK or the mirror, `stale` when no source answered and the entities work on what is stored. When a source last confirmed the schedule is the state of `sensor.…_last_update` (and `last_success` of `sensor.…_dtek_connection`). These entities have no attribute that would change with every update, so an update without news doesn't write them again.

All times are Kyiv time. Sensors switch at the exact moment an outage starts or ends and at midnight, not only on updates.

When DTEK reports several outages for a house at once, the most severe one is shown (emergency, then stabilization, then planned works). If DTEK marks the house as served by another operator, `external_operator` is `true` and a warning goes to the log: the DTEK schedule may not apply to such a house.

### Address works in the calendar

DTEK shows only the current outage of the house and often adds or removes one after the fact. So an outage DTEK stops showing goes to the history and stays in the `…_outages` calendar for 7 days:

- one removed while it was going on ends when DTEK removed it (to within the update interval);
- one removed after its end keeps the end DTEK gave;
- one called off before it started (planned works moved, for example) is not added;
- when DTEK shows an outage with the same start again, it is current again, with no duplicate in the calendar;
- when DTEK corrects the start of an outage (one of the same kind overlapping it in time), it is the same outage: the calendar has it once, with the new start, and the `address_outage` event comes with `status: updated`.

A DTEK answer without the house changes nothing: the outage stays as it was, and the address entities are unavailable until DTEK lists the house again.

The history survives restarts and is in `address_history` of the `get_schedule` service. Stabilization outages are not added to the calendar: the schedule already has them.

## Events

Every event is fired on the bus as `dtek_krem_outages_event` with `type`, and on the event entity with the same data.

Every event has `type`, `group` (`GPV3.1`), `group_name` (`3.1`), `settlement`, `street`, `house` (`null` for an entry without an address), `config_entry_id`, `entry_title`, plus:

| `type` | When | Fields |
|---|---|---|
| `schedule_published` | A day got its schedule for the first time (usually tomorrow, in the evening) | `date`, `day` (`today` / `tomorrow` / `other`), `outages` (`[{start, end}]`), `outages_text`, `outage_minutes`, `possible`, `schedule`, `schedule_updated`, `source` |
| `schedule_changed` | The schedule of a day changed from now on | the same, plus `previous_outages`, `previous_outages_text`, `previous_outage_minutes` |
| `outage_warning` | N minutes before a scheduled outage starts, once for each ticked time, or at once (a single event) if a new outage starts sooner | `start`, `end`, `duration_minutes`, `minutes` (left), `groups` |
| `possible_outage_warning` | The same for a possible outage in the schedule of the day (`?` in `schedule`; most often some of the groups in the "all groups" mode) that starts while the power is on. A possible outage straight after an outage gets none, and neither does the weekly schedule of possible outages | `start`, `end`, `duration_minutes`, `minutes` (left), `groups` |
| `outage_end_warning` | N minutes before a scheduled outage ends and the power returns, once for each ticked time (not for a time longer than the outage) | `start`, `end`, `duration_minutes`, `minutes` (left), `groups` |
| `outage_started` | A scheduled outage starts | `start`, `end`, `duration_minutes`, `groups` |
| `outage_ended` | A scheduled outage ends | `start`, `end`, `duration_minutes`, `groups`, `next_start`, `next_end` |
| `address_outage` | DTEK reports an outage for the house, changes its start or end, or clears it | `status` (`new` / `updated` / `cleared`), `reason`, `kind` (`stabilization` / `emergency` / `planned` / `other`), `start`, `end`, `previous_end` |
| `group_changed` | The main group was changed in Repairs, see [Changing the main group](#changing-the-main-group) | `previous_group`, `previous_group_name` |
| `groups_changed` | DTEK added a group for the house or no longer lists one | `added`, `removed`, `extra_groups` (group names, e.g. `["4.2"]`) |

Rules:

- **First run**: the current state is recorded silently, no schedule events.
- **Combined groups**: the schedule, outage and warning events are about the combined schedule, and their `group` is the main group. `groups` has the names of the groups off at that time (`["3.1", "5.1"]`); without combining, only the main one. A group added or dropped that changes the combined schedule gives `groups_changed` followed by `schedule_changed`.
- **Changes in the past only** (DTEK rewrites a finished half-hour) fire nothing.
- **DTEK hides the schedule of the day** (the page stops showing the table): the rest of the day and the following days are cleared and `schedule_changed` fires with no outages. When the table is back, the integration asks for the whole schedule at once and another `schedule_changed` fires.
- **After a restart**, changes published while Home Assistant was down are announced. Events wait until Home Assistant has started, so automations receive them.
- `outage_started` / `outage_ended` are not fired for an edge that passed while Home Assistant was down. A warning is not repeated after a restart. When the integration wakes up late, inside several ticked times at once, it sends one event, not one per time.

## Services

| Service | Description |
|---|---|
| `dtek_krem_outages.refresh` | Update now. `config_entry_id` is optional; fails when no source answered. An entry updated less than a minute ago doesn't ask DTEK again: the call gives the result of that update, so calling it often from an automation doesn't flood DTEK |
| `dtek_krem_outages.get_schedule` | Returns `{entries: [{group, extra_groups, groups_mode, days: {date: {outages, outages_text, outage_minutes, possible, schedule}}, weekly, groups: {GPV3.1: {group_name, days, weekly}, ...}, address_outage, address_history, source, connection, data_status, publication, ...}]}`. `days` and `weekly` are the schedule the entities show, `groups` has every group alone, `address_history` the outages of the address DTEK no longer shows (7 days) |

## Examples

The examples are written for an entry named `Home`, that is, for IDs like `sensor.home_next_outage`. Check them against the IDs of your entities in **Settings → Devices & services → Entities**. When the device is in an area, Home Assistant (2026.10 at least) starts the ID of a new entity with the area name. So entities that came with updates of the integration can have IDs that start differently from the rest: `sensor.kitchen_home_address_status` next to `sensor.home_next_outage`. An ID can be changed in the settings of the entity.

The integration gives the times in its attributes in Kyiv time with the offset (`2026-10-18T12:00:00+03:00`). The cards show them with `as_datetime(...).strftime(...)`, so they stay in Kyiv time even when Home Assistant is set to another time zone; `timestamp_custom` shows a time in the time zone of Home Assistant.

### New or changed schedule → Telegram

```yaml
alias: "Outage schedule → Telegram"
triggers:
  - trigger: event
    event_type: dtek_krem_outages_event
    event_data:
      type: schedule_published
  - trigger: event
    event_type: dtek_krem_outages_event
    event_data:
      type: schedule_changed
actions:
  - action: telegram_bot.send_message
    data:
      message: >-
        {{ '🆕 Schedule for' if trigger.event.data.type == 'schedule_published'
           else '✏️ Changed schedule for' }}
        {{ trigger.event.data.day if trigger.event.data.day != 'other'
           else trigger.event.data.date }}
        (group {{ trigger.event.data.group_name }}):
        {{ trigger.event.data.outages_text or 'no outages' }}
        {%- if trigger.event.data.previous_outages_text is defined %}
        (was: {{ trigger.event.data.previous_outages_text or 'no outages' }})
        {%- endif %}
mode: queued
```

### Warning on the phone

Tick the times in the options (e.g. 30 and 5 minutes before the start); `minutes` tells which one fired. Use `type: outage_end_warning` the same way for the power coming back.

```yaml
alias: "Outage soon → phone"
triggers:
  - trigger: event
    event_type: dtek_krem_outages_event
    event_data:
      type: outage_warning
conditions:
  # Don't warn from a schedule no source has confirmed.
  - condition: state
    entity_id: binary_sensor.home_scheduled_outage
    attribute: data_status
    state: current
actions:
  - action: notify.mobile_app_my_phone
    data:
      title: "⚡ Outage in {{ trigger.event.data.minutes }} min"
      message: >-
        {{ as_timestamp(trigger.event.data.start) | timestamp_custom('%H:%M') }}–{{
           as_timestamp(trigger.event.data.end) | timestamp_custom('%H:%M') }}
mode: queued
```

### Emergency works at the address

```yaml
alias: "Emergency outage at home"
triggers:
  - trigger: event
    event_type: dtek_krem_outages_event
    event_data:
      type: address_outage
conditions:
  - "{{ trigger.event.data.status != 'cleared' }}"
  - "{{ trigger.event.data.kind != 'stabilization' }}"
actions:
  - action: notify.mobile_app_my_phone
    data:
      title: "🚧 {{ trigger.event.data.reason }}"
      message: >-
        Until {{ as_timestamp(trigger.event.data.end) | timestamp_custom('%d.%m %H:%M')
                 if trigger.event.data.end else 'unknown' }}
mode: queued
```

Instead of the bus event you can trigger on the event entity; the data is then in `trigger.to_state.attributes`:

```yaml
triggers:
  - trigger: state
    entity_id: event.home_outage_events
    attribute: event_type
    to: outage_warning
```

### Calendar reminder of planned works

A calendar trigger fires at an offset from the start of an event. Works at the address are the only calendar events with a `location`:

```yaml
alias: "Planned works tomorrow → phone"
triggers:
  - trigger: calendar
    event: start
    entity_id: calendar.home_outages
    offset: "-12:00:00"
conditions:
  - "{{ trigger.calendar_event.location | default('', true) != '' }}"
actions:
  - action: notify.mobile_app_my_phone
    data:
      title: "🛠 {{ trigger.calendar_event.summary }}"
      message: >-
        {{ as_timestamp(trigger.calendar_event.start) | timestamp_custom('%d.%m %H:%M') }}–{{
           as_timestamp(trigger.calendar_event.end) | timestamp_custom('%H:%M') }}
mode: queued
```

### DTEK silent for an hour

```yaml
alias: "No connection to DTEK"
triggers:
  - trigger: state
    entity_id: sensor.home_dtek_connection
    to: offline
    for: "01:00:00"
actions:
  - action: notify.mobile_app_my_phone
    data:
      title: "📡 No connection to DTEK"
      message: >-
        The schedule from {{ as_timestamp(state_attr('sensor.home_dtek_connection', 'last_success'))
                             | timestamp_custom('%d.%m %H:%M') }} may be out of date.
```

### Lovelace card

```yaml
type: markdown
content: |
  **Group {{ states('sensor.home_group') }}**

  Today: {{ state_attr('sensor.home_outages_today', 'outages_text') or 'no outages' }}

  Tomorrow: {% if state_attr('sensor.home_outages_tomorrow', 'published') -%}
  {{ state_attr('sensor.home_outages_tomorrow', 'outages_text') or 'no outages' }}
  {%- else %}not published yet{% endif %}

  {% set a = 'sensor.home_address_status' -%}
  {% set a_start, a_end = state_attr(a, 'start'), state_attr(a, 'end') -%}
  {% if states(a) in ['emergency', 'planned', 'other']
        and (state_attr(a, 'active') or (a_start and as_datetime(a_start) > now())) -%}
  🚧 **{{ state_attr(a, 'reason') }}**
  {%- if not state_attr(a, 'active') %} from {{ as_datetime(a_start).strftime('%d.%m %H:%M') }}{% endif %}
  {%- if a_end %} until {{ as_datetime(a_end).strftime('%d.%m %H:%M') }}{% else %}, end unknown{% endif %}
  {%- endif %}

  {% set b = 'binary_sensor.home_scheduled_outage' -%}
  {% if is_state(b, 'on') -%}
  ⚫ Power back at {{ as_datetime(state_attr(b, 'end')).strftime('%H:%M') }}
  {%- elif state_attr(b, 'next_start') -%}
  🟢 Next outage {{ as_datetime(state_attr(b, 'next_start')).strftime('%d.%m %H:%M') }}
  {%- endif %}

  {% if state_attr(b, 'data_status') == 'stale' -%}
  ⚠️ No connection to DTEK, showing the stored schedule
  {%- endif %}

  <sub>Data: DTEK KREM, updated {{ state_attr('sensor.home_schedule_updated', 'version') or 'unknown' }}</sub>
```

Emergency works, planned works and other outages DTEK reports for the house get a 🚧 line of their own while they last or when they are still ahead. Stabilization outages are left out there: the schedule already has them. An entry without an address has no `sensor.home_address_status`, and the line just stays empty.

For a week view, with the address works that are over too, use the standard **Calendar** card with `calendar.home_outages`.

### Groups status bar

When the address has several groups, `sensor.…_groups_status` on a **History graph** card shows when the main group alone was off, the main one with the others, or only the others:

```yaml
type: history-graph
title: Outages by group
hours_to_show: 48
entities:
  - entity: sensor.home_groups_status
    name: Groups
```

This card shows only what already happened and picks the colors itself.

### Schedule by group

A **Markdown** card with the `today` and `tomorrow` attributes shows the current period as a colored block of its own (how long it still lasts and until when), and below it the next runs of today and tomorrow: 🌕 power on, 🌗 maybe off, 🌑 power off. With several groups, it then tells which of them are off by their own schedules (`main group only · 3.2`). Runs that are over disappear by themselves.

```yaml
type: markdown
content: |
  {%- set s = 'sensor.home_groups_status' %}
  {%- set on, maybe, off = '🌕', '🌗', '🌑' %}
  {%- set mark = {'on': on ~ ' **power on**', 'off': off ~ ' **power off**'} %}
  {%- set label = {'others_some': 'some other groups', 'others_all': 'other groups only',
                   'main': 'main group only', 'main_some': 'main and some other groups',
                   'main_all': 'all groups'} %}
  {%- set alert = {'on': ('success', on ~ ' Power on now'),
                   'off': ('error', off ~ ' Power off now')} %}
  {%- set many = state_attr(s, 'extra_groups') %}
  {%- set a = 'sensor.home_address_status' %}
  {%- set a_start, a_end = state_attr(a, 'start'), state_attr(a, 'end') %}
  {%- set works = states(a) in ['emergency', 'planned', 'other'] %}
  {%- set active = works and state_attr(a, 'active') %}
  {%- if active or (works and a_start and as_datetime(a_start) > now()) %}
  <ha-alert alert-type="{{ 'error' if active else 'info' }}" title="🚧 {{ state_attr(a, 'reason') }}">
  {% if not active %}from <b>{{ as_datetime(a_start).strftime('%d.%m %H:%M') }}</b> {% endif %}{% if a_end %}until <b>{{ as_datetime(a_end).strftime('%d.%m %H:%M') }}</b>{% else %}end unknown{% endif %} · at the address, apart from the group schedule
  </ha-alert>
  {%- endif %}
  {%- set ns = namespace(cur=none) %}
  {%- for r in (state_attr(s, 'today') or []) + (state_attr(s, 'tomorrow') or []) %}
    {%- if r.power is not none and as_datetime(r.start) <= now() < as_datetime(r.end) %}{% set ns.cur = r %}{% endif %}
  {%- endfor %}
  {%- if ns.cur %}
  {%- set r = ns.cur %}
  {%- set type, title = alert.get(r.power, ('warning', maybe ~ ' Power maybe off now')) %}
  {%- if active and r.power == 'on' %}{% set type, title = 'info', on ~ ' Power on by the group schedule' %}{% endif %}
  {%- set left = ((as_datetime(r.end) - now()).total_seconds() // 60) | int %}
  {%- set end = '24:00' if r.end[11:16] == '00:00' else r.end[11:16] %}
  <ha-alert alert-type="{{ type }}" title="{{ title }}">
  until <b>{{ end }}</b> · {% if left >= 60 %}{{ left // 60 }} h {% endif %}{{ left % 60 }} min left{% if many and r.state in label %} · {{ label[r.state] }}{% endif %}{% if r.groups %} · {{ r.groups | join(', ') }}{% endif %}
  </ha-alert>
  {%- endif %}

  {% for key, title in [('today', 'Later today'), ('tomorrow', 'Tomorrow')] %}
  {%- set all_runs = state_attr(s, key) %}
  **{{ title }}**{% if all_runs %} · 📅 {{ all_runs[0].start[8:10] }}.{{ all_runs[0].start[5:7] }}{% endif %}

  {% if not all_runs or all_runs[0].power is none -%}
  not published yet
  {%- else -%}
  {%- for r in all_runs if as_datetime(r.start) > now() %}
  {%- set end = '24:00' if r.end[11:16] == '00:00' else r.end[11:16] %}
  `{{ r.start[11:16] }}–{{ end }}` {{ mark.get(r.power, maybe ~ ' **maybe off**') }}{% if many and r.state in label %} · {{ label[r.state] }}{% endif %}{% if r.groups %} · {{ r.groups | join(', ') }}{% endif %}<br>
  {%- else -%}
  no more changes
  {%- endfor %}
  {%- endif %}

  {% endfor -%}
  <sub>{{ on }} power on · {{ maybe }} maybe off · {{ off }} power off</sub>
```

The mark comes from the `power` field of the run, that is, from the schedule the entities follow. So it goes by the "Other groups of the address in the schedule" option:

- **Main group only**: the power is off when the main group is off; the other groups alone being off don't take the power away;
- **any group**: the power is off when any group is off;
- **all groups**: the power is off when all groups are off, and maybe off when some are.

A day the schedule of the entities doesn't have yet (`power: null`, e.g. the main group has no schedule for tomorrow yet) reads "not published yet".

Above the current period, the works at the address get a block of their own: red while they last, blue when they are still ahead. They don't depend on the group schedule: during emergency works the power is off even when the schedule says the group is on. So the current period then says "Power on by the group schedule" instead of "Power on now".

The marks are on the second line of the template; `'🟡', '🔶', '⚫'` work too, for example.

## Troubleshooting

| What you see | What to do |
|---|---|
| The integration is not in the list | Restart Home Assistant. Check that `manifest.json` is right in `config/custom_components/dtek_krem_outages/` |
| Your settlement, street or house is missing | Check the address on [dtek-krem.com.ua](https://www.dtek-krem.com.ua/ua/shutdowns): the list is the same. Kyiv city is served by another operator (DTEK KEM / Yasno) |
| "DTEK is unavailable" while adding | Try again later, or add the entry by group only and the address later with **Reconfigure** |
| `sensor.…_dtek_connection` shows `mirror` or `offline` | DTEK is not answering right now; `blocked: true` means it answered with the anti-bot challenge. The integration retries by itself, at most every 15 min. Don't remove and re-add the entry: the stored schedule keeps working anyway |
| No possible outages in the calendar | DTEK doesn't show the weekly schedule right now (`weekly_schedule_shown: false` on `sensor.…_dtek_connection`), or the "Show possible outages" option is off |
| The schedule suddenly says "no outages" | If `daily_schedule_shown` is `false`, DTEK hid the schedule on its website; the integration shows it again as soon as it is back |
| `external_operator: true` | DTEK says another operator serves the house, and its schedule may not apply to the address |
| The "Other groups" calendar or the combined schedule has a group that isn't yours | Tick it in the "Leave out groups" option |
| Repairs has "DTEK lists other groups for …" | DTEK hasn't listed the main group for the house in several answers in a row. If it really moved the house, choose **Repair** and the new group; if your group is still the same, ignore the repair, see [Changing the main group](#changing-the-main-group) |
| A card from the examples doesn't show the works at the address or part of the data | Check the entity IDs in the card against **Settings → Devices & services → Entities**. When the device is in an area, the entities added by updates of the integration have IDs that start with the area name (`sensor.kitchen_home_address_status`) |

## Diagnostics

**Devices & services → DTEK KREM Outages → ⋮ → Download diagnostics**. The street and house number are redacted; the settlement, group and schedule stay, and so do the counters of the groups (how many answers in a row another group or the main one was missing) and the past of the other groups.

## Known limitations

- The integration depends on the DTEK website. If DTEK changes the endpoint or puts it behind the anti-bot challenge too, the schedule still comes from the mirror, but the address data (group detection, `address_outage`) stops until the integration is updated.
- The mirror updates about every 5 minutes and can lag behind DTEK.
- The schedule has half-hour precision, like on the DTEK website. On DST change days the missing or repeated hour follows the wall clock.
- During a stabilization outage DTEK lists only the group of that outage for the house. The integration then drops no group and doesn't count such answers for changing the main one, so it notices a real change of the groups only after the outage ends.
- The main group doesn't change by itself. If DTEK really moves the house to another group, the entities follow the old one until you change it in Repairs (the repair comes after about 15 min).
- Each address can be added only once, so the other groups of a house are followed in the same entry, not as entries of their own. The other groups have no sensors of their own: they are in the `…_other_groups` calendar, the attributes and `get_schedule`, and the "Other groups of the address in the schedule" option turns the sensors to all groups.
- In the "any group" mode the schedule takes the worst of all groups. If your flat is fed by one line, it shows the outages of the other lines too.
- Only DTEK KREM (Kyiv region). Kyiv city is served by DTEK KEM / Yasno, which this integration does not cover.

## Comparison with other integrations

Two more Home Assistant integrations cover DTEK KREM. The comparison is based on their code as of 2026-10-18: [groove-max/ha-dtek-monitor](https://github.com/groove-max/ha-dtek-monitor) version 1.7.0 and [aavdberg/ha-dtek](https://github.com/aavdberg/ha-dtek) version 0.1.3. Both are developed actively, so check their repositories for the current state.

| | **DTEK KREM Outages** (this one) | **DTEK Monitor** (groove-max) | **DTEK Outages** (aavdberg) |
|---|---|---|---|
| Operators | DTEK KREM | DTEK OEM, KREM, DNEM, KEM | DTEK DNEM, KEM, KREM, OEM |
| How it gets the data | `POST /ua/ajax` with the CSRF token from the cookie, honest User-Agent | Loads the `/ua/shutdowns` page with `curl_cffi`, which imitates Chrome (TLS fingerprint, headers), then `/ua/ajax` | Loads the `/ua/shutdowns` page with `aiohttp` and a browser User-Agent, then `/ua/ajax` |
| Third-party dependencies | none | `curl_cffi` | none |
| Backup source | uapowerguardkit mirror | none | none |
| Hourly schedule of the group | yes, 7 days of history | yes, 8 days ahead | no, only outages at the address |
| Weekly schedule of possible outages | yes, when DTEK shows it | yes, when DTEK shows it | no |
| Outages at the address | kind, reason, start, estimated restoration; past ones in the calendar for 7 days | kind, description, start, end | reason, next outage, restoration |
| House with several groups | the main group to choose, the others in a calendar of their own and, if wanted, in the combined schedule (any or all groups) | all groups together, each calendar event knows its own | the first group listed |
| Sensors switch | at the exact start and end of a scheduled outage | from the address status, on every poll (5 min) | on every poll (15 min) |
| Events and warnings | 10 event types, warnings N min before an outage, a possible outage and the end of an outage | none | none |
| Services | `refresh`, `get_schedule` | none | none |
| When DTEK doesn't answer | keeps working on the stored schedule, `data_status: stale`, mirror | "live" calendars are empty, a separate "last known schedule" calendar | entities become unavailable |
| Setup without access to DTEK | yes, by group only (schedule from the mirror) | no | yes, manual group entry |
| DTEK personal account | no | no | yes, phone and password sign-in |
| UI languages | Ukrainian, English, Russian; a separate choice of the entity name language | Ukrainian, English | English, Dutch, Ukrainian |
| Minimum HA version | 2025.8 | 2026.3 | 2026.9 |
| License | MIT | PolyForm Noncommercial 1.0.0 (not an OSI open-source license) | MIT |

Some notes on the table:

- On KREM the `/ua/shutdowns` page is behind the Incapsula JavaScript challenge. On 2026-10-18 a plain request to it got a 212-byte stub without a CSRF token. DTEK Monitor gets through by imitating a browser. DTEK Outages looks for the token in that very page, so for KREM it depends on Incapsula letting it through. This integration doesn't load the page.
- DTEK Outages tells the outage kind by the `type` code: `1` planned works, `2` emergency. On KREM the scheduled stabilization outages have code `2` too, so they show as emergencies. This integration and DTEK Monitor tell the kind by the text of the reason.
- DTEK Monitor covers four operators and is very strict about data freshness. Besides the outages at the address, DTEK Outages shows personal account data: balance, meter, contract.

### What was taken from these projects

Version 0.1.3 brought over ideas (not code) from both projects:

- from DTEK Monitor:
  - the DTEK page flags: a hidden daily or weekly schedule is not shown;
  - a house DTEK lists as several records, one per outage;
  - the other operator mark (`external_operator`);
  - the DTEK connection sensor and the `data_status` attribute (and `last_verified_at` before 0.2.0);
  - a longer interval after failures, with random jitter;
  - separate sensors for the address status and the estimated restoration;
  - the groups of the house besides the chosen one, with the group named in every calendar event (in version 0.1.5);
- from DTEK Outages:
  - an entry by group only when DTEK is unavailable;
  - house numbers found regardless of case, spaces and Latin letters;
  - the calendar reminder example.

Deliberately left out:

- **Imitating a browser for other operators.** This integration won't get around the anti-bot challenge.
- **The personal account.** It would mean storing the phone number and password of the account.

## Attribution

Outage data is provided by DTEK Kyiv Regional Electric Networks; every entity carries the attribution `Data provided by DTEK Kyiv Regional Electric Networks`. The backup copy comes from [uapowerguardkit/outage-data-ua](https://github.com/uapowerguardkit/outage-data-ua).

## Releases

The `Tag & Release` workflow runs on every push to `main` and reads `version` from `custom_components/dtek_krem_outages/manifest.json`, the only place the version is kept. It first runs the tests, hassfest and HACS validation. If they pass and the tag or GitHub release for that version doesn't exist yet, the workflow creates whichever is missing, and HACS offers that release as an update. The release notes are the version's section in `CHANGELOG.md`. To publish a release:

1. Bump `version` in `manifest.json`.
2. Add a `## [X.Y.Z] - YYYY-MM-DD` section to `CHANGELOG.md` (a test checks it exists).
3. Push to `main`.

## Feedback

- A bug, an address that can't be found or a wrong group: [open an issue](https://github.com/NetZhizni/ha-dtek-krem-outages/issues/new/choose), there is a template for each case.
- Questions, ideas, your automations and dashboards: [Discussions](https://github.com/NetZhizni/ha-dtek-krem-outages/discussions).
- Want to help with the code: see [CONTRIBUTING.md](../CONTRIBUTING.md).

If the integration is useful to you, star the repository: it helps others find it.

## License

[MIT](../LICENSE)
