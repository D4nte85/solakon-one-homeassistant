# Solakon ONE Home Assistant Integration

A complete Home Assistant custom integration for Solakon ONE devices using Modbus TCP communication.

> ⚠️ **IMPORTANT**: This is a Home Assistant **Integration**, not an Add-on.
> - Do NOT add this as an Add-on repository
> - Install it through HACS as an Integration (see instructions below)

## Changelog

### Latest Version
**Backup outlet switch and a tidier device page:**
- 🔌 **Backup outlet**: a switch turns the backup outlet (EPS) on and off, see
  [Backup Outlet](#backup-outlet). It replaces the `Output` select: EPS and UPS work the
  same on the Solakon ONE. The select's registry entry is removed on update; automations
  that use it have to move to the `Backup outlet` switch.
- 🔍 **Diagnostics**: voltages, currents, frequencies, temperatures, power factor, reactive
  power and similar values moved to the Diagnostic section of the device page, so
  Sensors only lists state of charge, power and energy. Entity IDs and history stay the
  same; entities in the Diagnostic section don't appear on the automatically generated
  Overview dashboard.
- 📊 **Ready-made dashboard** to paste, see [Ready-Made Dashboard](#ready-made-dashboard).

**Simpler battery control:**
- 🎛️ **Home Assistant control**: one switch hands the battery to Home Assistant, one
  slider sets its power (positive = discharge up to 1200 W, negative = charge up to
  1200 W). The integration keeps the remote control timeout alive on its own, see
  [Battery Control](#battery-control).
- 🧹 **Removed**: `Remote reactive power` (not needed by the Solakon ONE) and the
  `Force mode` / `Force mode duration` / `Force mode power` entities. Their registry
  entries are removed on update; automations that use them have to move to the new
  switch and slider or to the raw remote control entities.
- 🔧 **Raw remote control entities** (`Remote control mode`, `Remote control power`,
  `Remote control timeout`, `Remote timeout countdown`) stay for own automations and
  zero-export integrations, but are disabled by default on new installations. The
  mode only offers Off / Force discharge / Force charge: the Solakon ONE ignores the
  controlled target, so the former 9 modes did the same as these three.
- 🐛 **Fixes**: `Remote control power` accepts 1200 W for charging again (#322, #324);
  the `Operating mode` sensor shows the modes the device actually reports.

### Previous Versions
- Initial release with basic monitoring capabilities

## Features

### Monitoring
- Real-time monitoring of all inverter parameters
- PV string monitoring (voltage, current, power)
- Battery management (SOC, power, voltage, current, temperature)
- Energy statistics (total and daily generation)
- Temperature monitoring
- Alarm and status monitoring
- Power factor and grid frequency monitoring
- Grid metering via an external meter or CT (Meter1/CT1 and Meter2/CT2)

### Device Control
- **Battery Control**: hand the battery to Home Assistant and set its charge or
  discharge power with one slider
- **Backup Outlet**: turn the backup outlet (EPS) on and off with one switch
- **Battery SoC Management**: Set minimum and maximum state of charge limits
- **Raw remote control registers** for own automations (disabled by default)

### Integration
- Full UI configuration support
- Configurable update intervals
- Energy Dashboard compatible (solar production works out-of-the-box)
- Battery integration works directly with native energy sensors

## Monitored Sensors

On the device page, **Sensors** only lists what you'd normally look at: state of charge,
power and energy. Voltages, currents, frequencies, temperatures, power factor, reactive
power, cell voltages and similar values are listed under **Diagnostic**.

### Power Sensors
- PV Power (total from all strings)
- Active Power
- Reactive Power
- Load Power
- Battery Power

### Voltage & Current (diagnostic)
- String 1-4 Voltage & Current
- Grid Voltage and Frequency
- Battery Voltage & Current
- EPS (backup outlet) Voltage, Current & Frequency

### Energy Statistics

All counters are seen from the Solakon ONE, not from your house:

- **PV energy**: energy produced by the solar modules connected to the ONE
- **Battery charge energy**: energy that went into the battery (from PV or from the AC side)
- **Battery discharge energy**: energy that came out of the battery
- **Output (AC)**: energy the ONE delivered on its AC side (into the house, and from there possibly into the grid)
- **Charging (AC)**: energy the ONE drew from its AC side, e.g. to charge the battery from the grid
- **Total energy generated** / **Daily energy**: inverter generation counters

These are not your household's grid import and export. For those you need a meter, see
[Grid Import/Export](#grid-importexport-requires-a-meter-or-ct).

The lifetime counters never decrease: a single reading lower than the previous one (e.g.
after a Modbus timeout or a firmware update) is ignored, so it can't cause spikes in the
Energy Dashboard.

Daily counters (PV, battery charge/discharge, output/charging (AC) today) are disabled by
default. The device resets them at its own day boundary, which may not match your Home
Assistant time zone. If you need daily values in your time zone, use a
[Utility Meter](https://www.home-assistant.io/integrations/utility_meter/) on the
lifetime counters instead.

### Battery Information
- Battery Power
- Battery Voltage
- Battery Current
- Battery State of Charge (SOC)
- Battery State of Health (SOH)
- BMS min/max temperature and min/max cell voltage (diagnostic): the current lowest and
  highest value across all cells, not extremes over a time window

The Solakon ONE has one BMS that covers all connected battery modules, so SoC and SoH
always describe the whole battery.

### System Information
- Inverter Temperature (diagnostic)
- Power Factor (diagnostic)
- Grid Frequency (diagnostic)
- Network Status
- Available Import/Export Power: the power the device can currently take in or deliver,
  after derating (e.g. by battery temperature)

### Meter / CT Sensors

These read the Meter1/CT1 (`38801`–`38846`) and Meter2/CT2 (`38901`–`38946`) register
blocks and the aggregated `[Meter collection] Active power` register (`39168`). They
only carry data when an external meter or CT is connected, so **the measurement sensors
are disabled by default** — see [Grid Import/Export](#grid-importexport-requires-a-meter-or-ct)
for how to enable them. The two connection-state entities stay enabled so you can tell
whether a meter is present at all.

- Meter Connection State (Meter 1 / Meter 2) — enabled by default, reports whether the
  inverter sees a meter
- Grid Meter Power (aggregated across meters; positive = export, negative = import)
- Per meter: Power; as diagnostics: Reactive Power, Apparent Power, Power Factor,
  Frequency
- Per meter and phase (R/S/T), as diagnostics: Voltage, Current, Power, Reactive
  Power, Apparent Power, Power Factor

### Control Status Sensors
These sensors display the current values of controllable parameters:
- Backup outlet (switch: on for EPS or UPS, off when disabled)
- Minimum/Maximum/OnGrid SoC Settings
- Operating mode (disabled by default)
- Remote control status and remaining timeout (disabled by default)

## Installation

### Prerequisites
- Home Assistant 2024.1.0 or newer
- HACS (Home Assistant Community Store) installed
- Your Solakon ONE device connected to your network with Modbus TCP enabled

### HACS Installation (Recommended)

1. Open HACS in your Home Assistant instance
2. Click on **"Integrations"** (NOT Add-ons!)
3. Click the **three dots menu** in the top right → **"Custom repositories"**
4. Add this repository URL: `https://github.com/solakon-de/solakon-one-homeassistant`
5. Select category: **"Integration"** (⚠️ NOT "Add-on"!)
6. Click **"Add"**
7. Close the custom repositories dialog
8. Click **"+ Explore & Download Repositories"**
9. Search for **"Solakon ONE"** and install it
10. **Restart Home Assistant**
11. Go to **Settings → Devices & Services**
12. Click **"+ Add Integration"**
13. Search for **"Solakon ONE"** and configure it

### Manual Installation

1. Copy the `custom_components/solakon_one` folder to your Home Assistant's `custom_components` directory
2. Restart Home Assistant
3. Add the integration via Settings → Devices & Services

## Configuration

### Via UI (Recommended)

1. Go to Settings → Devices & Services
2. Click "Add Integration"
3. Search for "Solakon ONE"
4. Enter configuration:
   - **Host**: IP address of your Solakon ONE device
   - **Port**: Modbus TCP port (default: 502)
   - **Device Name**: Friendly name for your device
   - **Modbus Device ID**: Usually 1 (range: 1-247)
   - **Update Interval**: How often to poll (1-300 seconds)

### Changing the IP Address or Port

If your Solakon ONE gets a new IP address, you do not need to delete and re-add
the integration:

1. Go to Settings → Devices & Services
2. Find the **Solakon ONE** entry, click the three dots menu → **"Reconfigure"**
3. Enter the new **Host**, **Port**, or **Modbus Device ID**
4. Submit — Home Assistant verifies the device is reachable and reloads the integration

All entities keep their entity IDs, custom names, and recorded history.

### Network Requirements

- Ensure your Solakon ONE device is connected to your network
- Modbus TCP must be enabled on the device
- Default Modbus TCP port is 502
- Device must be accessible from Home Assistant

## Ready-Made Dashboard

A dashboard with the most important entities, using only cards that come with Home
Assistant:

1. Go to Settings → Dashboards → **Add dashboard** → **New dashboard from scratch**, name
   it e.g. "Solakon ONE" and open it
2. Click the pencil (edit) icon, then the three dots menu → **Raw configuration editor**
3. Replace the content with the YAML below and click **Save**

```yaml
title: Solakon ONE
views:
  - title: Solakon ONE
    path: solakon-one
    type: sections
    max_columns: 3
    sections:
      - type: grid
        cards:
          - type: heading
            heading: Control
            icon: mdi:home-battery
          - type: tile
            entity: switch.solakon_one_home_assistant_control
            name: Home Assistant control
            grid_options:
              columns: full
          - type: entities
            entities:
              - entity: number.solakon_one_battery_power_discharge_charge
                name: Battery power (+ discharge / - charge)
              # Work mode, disabled by default: enable "Operating mode" on the
              # device page first, then remove the # below
              # - entity: sensor.solakon_one_operating_mode
      - type: grid
        cards:
          - type: heading
            heading: Battery
            icon: mdi:battery
          - type: gauge
            entity: sensor.solakon_one_battery_state_of_charge
            name: State of charge
            min: 0
            max: 100
            severity:
              green: 50
              yellow: 20
              red: 0
          - type: tile
            entity: sensor.solakon_one_battery_power
            name: Power
          - type: tile
            entity: sensor.solakon_one_battery_charge_energy
            name: Charge energy
          - type: tile
            entity: sensor.solakon_one_battery_discharge_energy
            name: Discharge energy
      - type: grid
        cards:
          - type: heading
            heading: Solar and inverter
            icon: mdi:solar-power
          - type: tile
            entity: sensor.solakon_one_pv_power
            name: PV power
          - type: tile
            entity: sensor.solakon_one_active_power
            name: AC power
          - type: tile
            entity: sensor.solakon_one_pv_energy
            name: PV energy
          - type: tile
            entity: sensor.solakon_one_output_ac
            name: Output (AC)
          - type: tile
            entity: sensor.solakon_one_charging_ac
            name: Charging (AC)
          - type: history-graph
            hours_to_show: 24
            entities:
              - entity: sensor.solakon_one_pv_power
                name: PV power
              - entity: sensor.solakon_one_active_power
                name: AC power
              - entity: sensor.solakon_one_battery_power
                name: Battery power
      - type: grid
        cards:
          - type: heading
            heading: Grid
            icon: mdi:transmission-tower
          - type: tile
            entity: binary_sensor.solakon_one_grid
            name: Grid
          - type: tile
            entity: sensor.solakon_one_grid_voltage
            name: Voltage
          - type: tile
            entity: number.solakon_one_grid_export_power_limit
            name: Export power limit
          # With a meter or CT: enable "Grid meter power" on the device page
          # first, then remove the # in the next two lines
          # - type: tile
          #   entity: sensor.solakon_one_grid_meter_power
      - type: grid
        cards:
          - type: heading
            heading: Backup outlet
            icon: mdi:power-socket-de
          - type: tile
            entity: switch.solakon_one_backup_outlet
            name: Backup outlet
          - type: tile
            entity: sensor.solakon_one_eps_power
            name: Power
```

The entity IDs above are the ones a new installation gets when Home Assistant runs in
English and the device is named "Solakon ONE". Home Assistant builds them once, when an
entity is created, from the device name and the entity name. They are different if:

- **Your device has another name**: replace `solakon_one_` with your device name in
  lower case, with `_` instead of spaces and without accents, e.g. `solakon_one_office_`
  for "Solakon ONE Office".
- **Home Assistant runs in German**: the IDs are built from the German names, see the
  table below.
- **You installed the integration with an older version**: entity names changed over
  time, and existing entities keep the ID they got when they were created.

To look an ID up, open the entity (e.g. from the device page) → gear icon →
**Entity ID**, or search under Settings → Devices & Services → **Entities**. In the raw
configuration editor, replace each ID that differs. Cards with an ID that doesn't exist
show a warning.

| English (in the YAML above) | German |
|---|---|
| `switch.solakon_one_home_assistant_control` | `switch.solakon_one_steuerung_durch_home_assistant` |
| `number.solakon_one_battery_power_discharge_charge` | `number.solakon_one_speicherleistung_entladen_laden` |
| `sensor.solakon_one_operating_mode` | `sensor.solakon_one_betriebsart` |
| `sensor.solakon_one_battery_state_of_charge` | `sensor.solakon_one_batterie_ladestand` |
| `sensor.solakon_one_battery_power` | `sensor.solakon_one_batterie_leistung` |
| `sensor.solakon_one_battery_charge_energy` | `sensor.solakon_one_batterie_ladeenergie` |
| `sensor.solakon_one_battery_discharge_energy` | `sensor.solakon_one_batterie_entladeenergie` |
| `sensor.solakon_one_pv_power` | `sensor.solakon_one_pv_leistung` |
| `sensor.solakon_one_active_power` | `sensor.solakon_one_leistung` |
| `sensor.solakon_one_pv_energy` | `sensor.solakon_one_pv_energie` |
| `sensor.solakon_one_output_ac` | `sensor.solakon_one_ausgabe_ac` |
| `sensor.solakon_one_charging_ac` | `sensor.solakon_one_ladung_ac` |
| `binary_sensor.solakon_one_grid` | `binary_sensor.solakon_one_netz` |
| `sensor.solakon_one_grid_voltage` | `sensor.solakon_one_netzspannung` |
| `number.solakon_one_grid_export_power_limit` | `number.solakon_one_netz_ausgangsleistungsgrenze` |
| `sensor.solakon_one_grid_meter_power` | `sensor.solakon_one_zahler_netzleistung` |
| `switch.solakon_one_backup_outlet` | `switch.solakon_one_notstrom_steckdose` |
| `sensor.solakon_one_eps_power` | `sensor.solakon_one_steckdose_leistung` |

## Device Control

The integration provides control entities to manage your Solakon ONE device directly from Home Assistant.

### Battery Control

Two entities are all you need to control the battery from Home Assistant:

| Entity | What it does |
|---|---|
| **Home Assistant control** (switch) | Off: the device follows its own work mode and the energy plans of the Solakon app. On: it follows the slider below. |
| **Battery power (+ discharge / - charge)** (number, W) | Positive values discharge (up to 1200 W), negative values charge (up to 1200 W), 0 holds the battery. |

While the switch is on, the integration keeps the device in remote control on its own:
it checks the remote control registers on every poll and writes them again where they
differ, for example after a restart of the device. You don't have to set a timeout.

When Home Assistant stops or the integration is reloaded, it switches remote control
off, so the device goes back to its own work mode and energy plans; after a restart the
switch takes over again on the first poll. The switch and the slider keep their values
across restarts of Home Assistant.

> ⚠️ If Home Assistant crashes or loses the connection to the device while the switch is
> on, the device keeps the last power until it is restarted or remote control is switched
> off (e.g. in the Solakon app by changing the operating mode). The device has a remote
> control timeout for this case, and the integration keeps it at 10 minutes, but on
> inverter firmware 2.034 it does not count down.

While Home Assistant control is on, the Solakon app's energy plans and modes have no
effect, and the raw remote control entities below should not be used: the integration
would overwrite them on the next poll.

```yaml
automation:
  - alias: "Charge the battery with 1200 W at night"
    trigger:
      - platform: time
        at: "02:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.solakon_one_battery_power_discharge_charge
        data:
          value: -1200
      - service: switch.turn_on
        target:
          entity_id: switch.solakon_one_home_assistant_control
```

### Backup Outlet

The **Backup outlet** switch turns the backup outlet (EPS) of the Solakon ONE on and off
(register `46613`). On: the outlet keeps supplying power from the battery and PV when
the grid fails, with a switchover in under 10 ms; in off-grid operation the battery is
discharged down to `Minimum state of charge`. Off: the outlet is disabled.

The device knows two modes for the outlet, EPS (emergency power supply) and UPS
(uninterruptible power supply). On the Solakon ONE both work the same, so the switch
turns the outlet on in EPS mode and also shows UPS (e.g. set in the Solakon app) as on.

The switch replaces the former `Output` select (Disable / EPS / UPS). Its registry entry
is removed on update; automations that used `select.select_option` on it have to use
`switch.turn_on` / `switch.turn_off` on the `Backup outlet` switch instead.

### Number Entities

**Battery SoC Management**
- `Minimum state of charge`: Set minimum battery state of charge (0-100%)
- `Maximum state of charge`: Set maximum battery state of charge (0-100%)
- `Minimum state of charge (on-grid)`: Set minimum SoC when grid-connected (0-100%)

**Power Limit**
- `Grid export power limit`: Maximum power that is exported to the grid (0-1200W)

### Raw Remote Control (advanced)

For own automations and zero-export integrations that control the registers
themselves. These entities are disabled by default on new installations; enable them
under Settings → Devices & Services → Solakon ONE → entities. Don't use them while
Home Assistant control is on.

| Entity | Register | Values |
|---|---|---|
| `Remote control mode` | `46001` | `Off`, `Force discharge` (positive power discharges), `Force charge` (positive power charges) |
| `Remote control power` | `46003` | W, signed; the sign that discharges depends on the mode |
| `Remote control timeout` | `46002` | seconds, 0-65535 |
| `Remote timeout countdown` | `46007` | seconds left (sensor) |

How the Solakon ONE handles them (FoxESS, December 2026):
- The mode's direction bit only sets the sign of the power: with `Force discharge`
  positive values discharge and negative values charge, with `Force charge` the other
  way round. The controlled target (AC, battery, grid) is ignored by the Solakon ONE.
- A timeout of **0 switches remote control off immediately**. The countdown only
  restarts when the timeout is written again. When it reaches 0, the device clears the
  mode and the power and falls back to its work mode and energy plans. On inverter
  firmware 2.034 the countdown does not run (tested December 2026): the remaining time
  stays at the value written, and remote control stays on.
- Recommended order: timeout, mode, power. Refresh the timeout before it runs out;
  the power only needs to be written when it changes.
- Field reports: the firmware sometimes ignores a write to the mode when the timeout
  doesn't change with it. Write a different timeout before every mode write (e.g.
  alternate between T and T - 1), wait about a second, then write the mode, and read
  the mode back. Home Assistant control does this on its own.
- While remote control is active it overrides the work mode and the energy plans.
  Discharging stops at `Minimum SoC OnGrid`; charging can go up to 100 %.
- None of these registers survives a restart of the device.

Energy plans and modes set in the Solakon app (e.g. *Smart meter mode*, *Überschussladen*)
are not visible over Modbus. Settings changed here are applied on the device but are not
shown in the Solakon app or web portal.

> ⚠️ **Power limit**: This fork limits discharging like charging to 1200W (upstream: 800W discharge). The integration does not accept settings above 1200W for the grid export power limit, the battery power slider and the raw remote power. Before a remote control mode is enabled, the device is read first and a power setpoint above 1200W is lowered to 1200W. Values that are already stored on the device, or that are changed outside of Home Assistant (e.g. in the Solakon app), are not corrected.

> ⚠️ **Warning**: Modifying these settings can affect your system's operation. Make sure you understand what each setting does before changing it. Some settings may require the device to be in specific modes to take effect.

## Troubleshooting

### Connection Issues

1. Verify network connectivity:
   ```bash
   ping <device-ip>
   ```

2. Test Modbus connection:
   ```bash
   telnet <device-ip> 502
   ```

3. Check Home Assistant logs:
   ```
   Settings → System → Logs → Search for "solakon"
   ```

### Common Issues

- **Cannot connect**: Verify IP address and port are correct — if the device's IP changed, use *Reconfigure* (see [Changing the IP Address or Port](#changing-the-ip-address-or-port))
- **No data**: Check Modbus device ID (usually 1)
- **Intermittent data**: Increase update interval if network is slow
- **Missing sensors**: Some sensors only appear if hardware is present (e.g., battery sensors)
- **Setting a value fails**: If the device does not accept a write or is not connected, the action (e.g. `number.set_value`, `switch.turn_on`) fails with an error instead of silently keeping the old value. The log shows the register address and the Modbus response.

## Energy Dashboard Integration

### Solar Production (Works Out-of-the-Box)

To add solar production to your Energy Dashboard:

1. Go to Settings → Dashboards → Energy
2. Under **Solar production**, select "PV Energy" and "PV Power"

### Battery Integration (Works Directly)

The integration provides native `Battery charge energy` and `Battery discharge energy` sensors, so no helpers are needed for the Energy Dashboard:

1. Go to Settings → Dashboards → Energy
2. Under **Battery systems**, click "Add battery system".
3. Configure:
   - **Energy going in to the battery**: Select the `Battery charge energy` sensor.
   - **Energy going out of the battery**: Select the `Battery discharge energy` sensor.

#### Optional: Real Time Power Display

If you also want live power values on the battery card, create two template power sensors first.

Go to Settings → Devices & Services → Helpers → Create Helper → Template → Template a sensor

Create two template sensors with the following settings:

**Battery Discharge Power:**
- Name: `Battery Discharge Power`
- State template: `{{ max(0, states('sensor.solakon_one_battery_power') | float(default=0)) }}`
- Unit of measurement: `W`
- Device class: `Power`
- State class: `Measurement`

**Battery Charge Power:**
- Name: `Battery Charge Power`
- State template: `{{ max(0, 0 - states('sensor.solakon_one_battery_power') | float(default=0)) }}`
- Unit of measurement: `W`
- Device class: `Power`
- State class: `Measurement`

#### Assign the Power Sensors

Back on the battery system card, you can assign the template sensors created above for real time information:
   - **Power going in to the battery**: Select the `Battery Charge Power` template sensor.
   - **Power going out of the battery**: Select the `Battery Discharge Power` template sensor.

### Grid Import/Export (Requires a Meter or CT)

The Modbus protocol does expose grid-side metering, but only through an external meter
or CT: the Meter1/CT1 block (`38801`–`38846`), the Meter2/CT2 block (`38901`–`38946`),
and the aggregated `[Meter collection] Active power` register (`39168`). The
integration reads all of them, but the meter sensors are **disabled by default**
because the registers stay at zero on systems without a meter.

#### Enable the Meter Sensors

1. Check the `Meter 1` (or `Meter 2`) diagnostic entity on the device page. It reports
   the meter's connection state — if it stays `Disconnected`, the inverter does not see
   a meter and the remaining sensors will not produce useful values.
2. On the device page, open **+N entities not shown** and enable the meter sensors you
   want. `Grid meter power` is the aggregated reading:
   **positive = exporting to the grid, negative = importing from the grid**.

#### Add Grid Import/Export to the Energy Dashboard

The Energy Dashboard needs energy (kWh), while the meter registers report power (W), so
the signed power sensor has to be split and integrated. This mirrors the battery
workaround above.

Go to Settings → Devices & Services → Helpers → Create Helper → Template → Template a sensor
and create:

**Grid Import Power:**
- Name: `Grid Import Power`
- State template: `{{ max(0, 0 - states('sensor.solakon_one_grid_meter_power') | float(default=0)) }}`
- Unit of measurement: `W`
- Device class: `Power`
- State class: `Measurement`

**Grid Export Power:**
- Name: `Grid Export Power`
- State template: `{{ max(0, states('sensor.solakon_one_grid_meter_power') | float(default=0)) }}`
- Unit of measurement: `W`
- Device class: `Power`
- State class: `Measurement`

Then create an **Integral sensor** helper for each of the two (Create Helper → Integral
sensor), with metric prefix `k` and time unit `h` to get kWh. Finally, in
Settings → Dashboards → Energy, use the resulting kWh sensors under **Grid consumption**
(import) and **Return to grid** (export).

> **Note**: These sensors have not been verified against hardware with a meter attached.
> If the sign convention or scaling looks wrong on your system, please
> [open an issue](https://github.com/solakon-de/solakon-one-homeassistant/issues).
The sensors `Output (AC)` (register 39621) and `Charging (AC)` (register 39625) count the energy at the AC connection of the device, not at the grid connection of the house: output is everything the device delivered (PV and battery), input is everything it charged from AC. They are not suitable as grid import/export in the Energy Dashboard; use the meter sensors above.

### Solakon PowerTracker IR Integration

You can integrate the Solakon PowerTracker IR via Home Assistant's REST sensor. Add the following to your `configuration.yaml`:

```yaml
rest:
  - resource: "http://<TRACKER_IP>/api/v1/status"
    scan_interval: 1
    sensor:
      - name: "Solakon PowerTracker IR"
        value_template: "{{ value_json.extracted.instantaneous_power_w }}"
```

Replace `<TRACKER_IP>` with the IP address of your PowerTracker IR.

> **Note**: After adding this configuration, reload the REST integration via Developer Tools → YAML → REST. A full Home Assistant restart is not required.

## Automation Examples

### Battery Power Monitoring
```yaml
automation:
  - alias: "Battery Discharging Alert"
    trigger:
      - platform: numeric_state
        entity_id: sensor.solakon_one_battery_power
        above: 5000  # Alert when discharging more than 5kW
    action:
      - service: notify.mobile_app
        data:
          message: "Battery is discharging at high rate!"
```

### Control Battery SoC Based on Time
```yaml
automation:
  - alias: "Set Battery Limits for Night"
    trigger:
      - platform: time
        at: "22:00:00"
    action:
      - service: number.set_value
        target:
          entity_id: number.solakon_one_minimum_state_of_charge
        data:
          value: 20
      - service: number.set_value
        target:
          entity_id: number.solakon_one_maximum_state_of_charge
        data:
          value: 100
```

### Turn the Backup Outlet On When the Grid Fails
```yaml
automation:
  - alias: "Enable the backup outlet on grid loss"
    trigger:
      - platform: state
        entity_id: binary_sensor.solakon_one_grid
        to: "off"
    action:
      - service: switch.turn_on
        target:
          entity_id: switch.solakon_one_backup_outlet
```

## Device Control via Entities

Device control is implemented using Home Assistant entities (Switch, Number and Select entities). Use these entities in your dashboards and automations:

**Available Control Entities** (entity IDs with Home Assistant in English):
- `switch.solakon_one_home_assistant_control`: Hand the battery to Home Assistant
- `number.solakon_one_battery_power_discharge_charge`: Battery power while Home Assistant controls it
- `switch.solakon_one_backup_outlet`: Backup outlet on/off
- `number.solakon_one_minimum_state_of_charge`: Minimum battery SoC
- `number.solakon_one_maximum_state_of_charge`: Maximum battery SoC
- `number.solakon_one_minimum_state_of_charge_on_grid`: Minimum SoC when grid-connected
- `number.solakon_one_grid_export_power_limit`: Grid export power limit
- Raw remote control (disabled by default): `select.solakon_one_remote_control_mode`,
  `number.solakon_one_remote_control_power`, `number.solakon_one_remote_control_timeout`

The exact entity IDs depend on the device name and the language Home Assistant used
when the entities were created; see [Entity Names (English / German)](#entity-names-english--german)
for all entities and [Ready-Made Dashboard](#ready-made-dashboard) for the dashboard ones,
or check them under Settings → Entities.

**Future Services (Planned):**
- `solakon_one.set_time_of_use`: Configure TOU schedules

## Entity Names (English / German)

Home Assistant derives the entity ID from the device name and the entity name in the language that was active when the device was added. The table lists both variants for a device named `Solakon ONE`; a second device gets the suffix `_2`. Entity IDs of existing installations do not change when a name changes. Renamed so far: `Ambient temperature` → `Battery electronics temperature`, `Grid export energy` → `Output (AC)`, `Grid import energy` → `Charging (AC)`, `Grid export energy today` → `Output (AC) today`, `Grid import energy today` → `Charging (AC) today`, and in German `Fernsteuerung Zeitüberschreitung` (sensor) → `Fernsteuerung Restzeit`; older installations keep IDs like `sensor.solakon_one_grid_export_energy`. Regenerate the table with `PYTHONPATH=. uv run python scripts/entity_table.py`.

<!-- entity-table:start -->
| Platform | Key | English entity ID | German entity ID |
|---|---|---|---|
| binary_sensor | `battery_charging` | `binary_sensor.solakon_one_charging` | `binary_sensor.solakon_one_ladestatus` |
| binary_sensor | `grid_status` | `binary_sensor.solakon_one_grid` | `binary_sensor.solakon_one_netz` |
| binary_sensor | `meter1_connect_state` | `binary_sensor.solakon_one_meter_1` | `binary_sensor.solakon_one_zahler_1` |
| binary_sensor | `meter2_connect_state` | `binary_sensor.solakon_one_meter_2` | `binary_sensor.solakon_one_zahler_2` |
| number | `battery_max_charge_current` | `number.solakon_one_maximum_charge_current` | `number.solakon_one_maximaler_ladestrom` |
| number | `battery_max_discharge_current` | `number.solakon_one_maximum_discharge_current` | `number.solakon_one_maximaler_entladestrom` |
| number | `control_power` | `number.solakon_one_battery_power_discharge_charge` | `number.solakon_one_speicherleistung_entladen_laden` |
| number | `grid_export_power_limit` | `number.solakon_one_grid_export_power_limit` | `number.solakon_one_netz_ausgangsleistungsgrenze` |
| number | `maximum_soc` | `number.solakon_one_maximum_state_of_charge` | `number.solakon_one_maximaler_ladestand` |
| number | `minimum_soc` | `number.solakon_one_minimum_state_of_charge` | `number.solakon_one_minimaler_ladestand` |
| number | `minimum_soc_ongrid` | `number.solakon_one_minimum_state_of_charge_on_grid` | `number.solakon_one_minimaler_ladestand_netzbetrieb` |
| number | `remote_active_power` | `number.solakon_one_remote_control_power` | `number.solakon_one_fernsteuerung_leistung` |
| number | `remote_timeout_set` | `number.solakon_one_remote_control_timeout` | `number.solakon_one_fernsteuerung_zeituberschreitung` |
| select | `remote_control_mode` | `select.solakon_one_remote_control_mode` | `select.solakon_one_modus_fernsteuern` |
| sensor | `active_power` | `sensor.solakon_one_active_power` | `sensor.solakon_one_leistung` |
| sensor | `available_export_power` | `sensor.solakon_one_available_export_power` | `sensor.solakon_one_verfugbare_exportleistung` |
| sensor | `available_import_power` | `sensor.solakon_one_available_import_power` | `sensor.solakon_one_verfugbare_importleistung` |
| sensor | `battery1_current` | `sensor.solakon_one_battery_current` | `sensor.solakon_one_batterie_strom` |
| sensor | `battery1_voltage` | `sensor.solakon_one_battery_voltage` | `sensor.solakon_one_batterie_spannung` |
| sensor | `battery_daily_charge_energy` | `sensor.solakon_one_battery_charge_energy_today` | `sensor.solakon_one_batterie_ladeenergie_heute` |
| sensor | `battery_daily_discharge_energy` | `sensor.solakon_one_battery_discharge_energy_today` | `sensor.solakon_one_batterie_entladeenergie_heute` |
| sensor | `battery_power` | `sensor.solakon_one_battery_power` | `sensor.solakon_one_batterie_leistung` |
| sensor | `battery_soc` | `sensor.solakon_one_battery_state_of_charge` | `sensor.solakon_one_batterie_ladestand` |
| sensor | `battery_total_charge_energy` | `sensor.solakon_one_battery_charge_energy` | `sensor.solakon_one_batterie_ladeenergie` |
| sensor | `battery_total_discharge_energy` | `sensor.solakon_one_battery_discharge_energy` | `sensor.solakon_one_batterie_entladeenergie` |
| sensor | `bms1_ambient_temp` | `sensor.solakon_one_battery_electronics_temperature` | `sensor.solakon_one_speicher_elektroniktemperatur` |
| sensor | `bms1_design_energy` | `sensor.solakon_one_battery_capacity` | `sensor.solakon_one_batteriekapazitat` |
| sensor | `bms1_max_cell_voltage` | `sensor.solakon_one_battery_max_cell_voltage` | `sensor.solakon_one_batterie_max_zellspannung` |
| sensor | `bms1_max_temp` | `sensor.solakon_one_battery_max_temperature` | `sensor.solakon_one_batterie_max_temperatur` |
| sensor | `bms1_min_cell_voltage` | `sensor.solakon_one_battery_min_cell_voltage` | `sensor.solakon_one_batterie_min_zellspannung` |
| sensor | `bms1_min_temp` | `sensor.solakon_one_battery_min_temperature` | `sensor.solakon_one_batterie_min_temperatur` |
| sensor | `bms1_soh` | `sensor.solakon_one_battery_state_of_health` | `sensor.solakon_one_batterie_gesundheitszustand` |
| sensor | `bms1_version` | `sensor.solakon_one_bms_version` | `sensor.solakon_one_bms_version` |
| sensor | `cumulative_generation` | `sensor.solakon_one_total_energy` | `sensor.solakon_one_energie` |
| sensor | `daily_generation` | `sensor.solakon_one_daily_energy` | `sensor.solakon_one_tagliche_energie` |
| sensor | `eps_current` | `sensor.solakon_one_eps_current` | `sensor.solakon_one_steckdose_strom` |
| sensor | `eps_frequency` | `sensor.solakon_one_eps_frequency` | `sensor.solakon_one_steckdose_frequenz` |
| sensor | `eps_power` | `sensor.solakon_one_eps_power` | `sensor.solakon_one_steckdose_leistung` |
| sensor | `eps_voltage` | `sensor.solakon_one_eps_voltage` | `sensor.solakon_one_steckdose_spannung` |
| sensor | `grid_daily_export_energy` | `sensor.solakon_one_output_ac_today` | `sensor.solakon_one_ausgabe_ac_heute` |
| sensor | `grid_daily_import_energy` | `sensor.solakon_one_charging_ac_today` | `sensor.solakon_one_ladung_ac_heute` |
| sensor | `grid_frequency` | `sensor.solakon_one_grid_frequency` | `sensor.solakon_one_netzfrequenz` |
| sensor | `grid_r_voltage` | `sensor.solakon_one_grid_voltage` | `sensor.solakon_one_netzspannung` |
| sensor | `grid_standard_code` | `sensor.solakon_one_grid_standard` | `sensor.solakon_one_netzstandard` |
| sensor | `grid_total_export_energy` | `sensor.solakon_one_output_ac` | `sensor.solakon_one_ausgabe_ac` |
| sensor | `grid_total_import_energy` | `sensor.solakon_one_charging_ac` | `sensor.solakon_one_ladung_ac` |
| sensor | `internal_temp` | `sensor.solakon_one_inverter_temperature` | `sensor.solakon_one_wechselrichter_temperatur` |
| sensor | `inverter_r_frequency` | `sensor.solakon_one_inverter_frequency` | `sensor.solakon_one_wechselrichter_frequenz` |
| sensor | `inverter_version` | `sensor.solakon_one_inverter_version` | `sensor.solakon_one_wechselrichter_version` |
| sensor | `max_active_power` | `sensor.solakon_one_grid_maximum_export_power_limit` | `sensor.solakon_one_netz_maximale_ausgangsleistungsgrenze` |
| sensor | `meter1_active_power` | `sensor.solakon_one_meter_1_power` | `sensor.solakon_one_zahler_1_leistung` |
| sensor | `meter1_apparent_power` | `sensor.solakon_one_meter_1_apparent_power` | `sensor.solakon_one_zahler_1_scheinleistung` |
| sensor | `meter1_frequency` | `sensor.solakon_one_meter_1_frequency` | `sensor.solakon_one_zahler_1_frequenz` |
| sensor | `meter1_power_factor` | `sensor.solakon_one_meter_1_power_factor` | `sensor.solakon_one_zahler_1_leistungsfaktor` |
| sensor | `meter1_r_active_power` | `sensor.solakon_one_meter_1_r_power` | `sensor.solakon_one_zahler_1_leistung_r` |
| sensor | `meter1_r_apparent_power` | `sensor.solakon_one_meter_1_r_apparent_power` | `sensor.solakon_one_zahler_1_scheinleistung_r` |
| sensor | `meter1_r_current` | `sensor.solakon_one_meter_1_r_current` | `sensor.solakon_one_zahler_1_strom_r` |
| sensor | `meter1_r_power_factor` | `sensor.solakon_one_meter_1_r_power_factor` | `sensor.solakon_one_zahler_1_leistungsfaktor_r` |
| sensor | `meter1_r_reactive_power` | `sensor.solakon_one_meter_1_r_reactive_power` | `sensor.solakon_one_zahler_1_blindleistung_r` |
| sensor | `meter1_r_voltage` | `sensor.solakon_one_meter_1_r_voltage` | `sensor.solakon_one_zahler_1_spannung_r` |
| sensor | `meter1_reactive_power` | `sensor.solakon_one_meter_1_reactive_power` | `sensor.solakon_one_zahler_1_blindleistung` |
| sensor | `meter1_s_active_power` | `sensor.solakon_one_meter_1_s_power` | `sensor.solakon_one_zahler_1_leistung_s` |
| sensor | `meter1_s_apparent_power` | `sensor.solakon_one_meter_1_s_apparent_power` | `sensor.solakon_one_zahler_1_scheinleistung_s` |
| sensor | `meter1_s_current` | `sensor.solakon_one_meter_1_s_current` | `sensor.solakon_one_zahler_1_strom_s` |
| sensor | `meter1_s_power_factor` | `sensor.solakon_one_meter_1_s_power_factor` | `sensor.solakon_one_zahler_1_leistungsfaktor_s` |
| sensor | `meter1_s_reactive_power` | `sensor.solakon_one_meter_1_s_reactive_power` | `sensor.solakon_one_zahler_1_blindleistung_s` |
| sensor | `meter1_s_voltage` | `sensor.solakon_one_meter_1_s_voltage` | `sensor.solakon_one_zahler_1_spannung_s` |
| sensor | `meter1_t_active_power` | `sensor.solakon_one_meter_1_t_power` | `sensor.solakon_one_zahler_1_leistung_t` |
| sensor | `meter1_t_apparent_power` | `sensor.solakon_one_meter_1_t_apparent_power` | `sensor.solakon_one_zahler_1_scheinleistung_t` |
| sensor | `meter1_t_current` | `sensor.solakon_one_meter_1_t_current` | `sensor.solakon_one_zahler_1_strom_t` |
| sensor | `meter1_t_power_factor` | `sensor.solakon_one_meter_1_t_power_factor` | `sensor.solakon_one_zahler_1_leistungsfaktor_t` |
| sensor | `meter1_t_reactive_power` | `sensor.solakon_one_meter_1_t_reactive_power` | `sensor.solakon_one_zahler_1_blindleistung_t` |
| sensor | `meter1_t_voltage` | `sensor.solakon_one_meter_1_t_voltage` | `sensor.solakon_one_zahler_1_spannung_t` |
| sensor | `meter2_active_power` | `sensor.solakon_one_meter_2_power` | `sensor.solakon_one_zahler_2_leistung` |
| sensor | `meter2_apparent_power` | `sensor.solakon_one_meter_2_apparent_power` | `sensor.solakon_one_zahler_2_scheinleistung` |
| sensor | `meter2_frequency` | `sensor.solakon_one_meter_2_frequency` | `sensor.solakon_one_zahler_2_frequenz` |
| sensor | `meter2_power_factor` | `sensor.solakon_one_meter_2_power_factor` | `sensor.solakon_one_zahler_2_leistungsfaktor` |
| sensor | `meter2_r_active_power` | `sensor.solakon_one_meter_2_r_power` | `sensor.solakon_one_zahler_2_leistung_r` |
| sensor | `meter2_r_apparent_power` | `sensor.solakon_one_meter_2_r_apparent_power` | `sensor.solakon_one_zahler_2_scheinleistung_r` |
| sensor | `meter2_r_current` | `sensor.solakon_one_meter_2_r_current` | `sensor.solakon_one_zahler_2_strom_r` |
| sensor | `meter2_r_power_factor` | `sensor.solakon_one_meter_2_r_power_factor` | `sensor.solakon_one_zahler_2_leistungsfaktor_r` |
| sensor | `meter2_r_reactive_power` | `sensor.solakon_one_meter_2_r_reactive_power` | `sensor.solakon_one_zahler_2_blindleistung_r` |
| sensor | `meter2_r_voltage` | `sensor.solakon_one_meter_2_r_voltage` | `sensor.solakon_one_zahler_2_spannung_r` |
| sensor | `meter2_reactive_power` | `sensor.solakon_one_meter_2_reactive_power` | `sensor.solakon_one_zahler_2_blindleistung` |
| sensor | `meter2_s_active_power` | `sensor.solakon_one_meter_2_s_power` | `sensor.solakon_one_zahler_2_leistung_s` |
| sensor | `meter2_s_apparent_power` | `sensor.solakon_one_meter_2_s_apparent_power` | `sensor.solakon_one_zahler_2_scheinleistung_s` |
| sensor | `meter2_s_current` | `sensor.solakon_one_meter_2_s_current` | `sensor.solakon_one_zahler_2_strom_s` |
| sensor | `meter2_s_power_factor` | `sensor.solakon_one_meter_2_s_power_factor` | `sensor.solakon_one_zahler_2_leistungsfaktor_s` |
| sensor | `meter2_s_reactive_power` | `sensor.solakon_one_meter_2_s_reactive_power` | `sensor.solakon_one_zahler_2_blindleistung_s` |
| sensor | `meter2_s_voltage` | `sensor.solakon_one_meter_2_s_voltage` | `sensor.solakon_one_zahler_2_spannung_s` |
| sensor | `meter2_t_active_power` | `sensor.solakon_one_meter_2_t_power` | `sensor.solakon_one_zahler_2_leistung_t` |
| sensor | `meter2_t_apparent_power` | `sensor.solakon_one_meter_2_t_apparent_power` | `sensor.solakon_one_zahler_2_scheinleistung_t` |
| sensor | `meter2_t_current` | `sensor.solakon_one_meter_2_t_current` | `sensor.solakon_one_zahler_2_strom_t` |
| sensor | `meter2_t_power_factor` | `sensor.solakon_one_meter_2_t_power_factor` | `sensor.solakon_one_zahler_2_leistungsfaktor_t` |
| sensor | `meter2_t_reactive_power` | `sensor.solakon_one_meter_2_t_reactive_power` | `sensor.solakon_one_zahler_2_blindleistung_t` |
| sensor | `meter2_t_voltage` | `sensor.solakon_one_meter_2_t_voltage` | `sensor.solakon_one_zahler_2_spannung_t` |
| sensor | `meter_collection_active_power` | `sensor.solakon_one_grid_meter_power` | `sensor.solakon_one_zahler_netzleistung` |
| sensor | `network_status` | `sensor.solakon_one_network` | `sensor.solakon_one_netzwerk` |
| sensor | `operating_mode` | `sensor.solakon_one_operating_mode` | `sensor.solakon_one_betriebsart` |
| sensor | `power_factor` | `sensor.solakon_one_power_factor` | `sensor.solakon_one_leistungsfaktor` |
| sensor | `pv1_current` | `sensor.solakon_one_string_1_current` | `sensor.solakon_one_string_1_strom` |
| sensor | `pv1_power` | `sensor.solakon_one_string_1_power` | `sensor.solakon_one_string_1_leistung` |
| sensor | `pv1_voltage` | `sensor.solakon_one_string_1_voltage` | `sensor.solakon_one_string_1_spannung` |
| sensor | `pv2_current` | `sensor.solakon_one_string_2_current` | `sensor.solakon_one_string_2_strom` |
| sensor | `pv2_power` | `sensor.solakon_one_string_2_power` | `sensor.solakon_one_string_2_leistung` |
| sensor | `pv2_voltage` | `sensor.solakon_one_string_2_voltage` | `sensor.solakon_one_string_2_spannung` |
| sensor | `pv3_current` | `sensor.solakon_one_string_3_current` | `sensor.solakon_one_string_3_strom` |
| sensor | `pv3_power` | `sensor.solakon_one_string_3_power` | `sensor.solakon_one_string_3_leistung` |
| sensor | `pv3_voltage` | `sensor.solakon_one_string_3_voltage` | `sensor.solakon_one_string_3_spannung` |
| sensor | `pv4_current` | `sensor.solakon_one_string_4_current` | `sensor.solakon_one_string_4_strom` |
| sensor | `pv4_power` | `sensor.solakon_one_string_4_power` | `sensor.solakon_one_string_4_leistung` |
| sensor | `pv4_voltage` | `sensor.solakon_one_string_4_voltage` | `sensor.solakon_one_string_4_spannung` |
| sensor | `pv_daily_energy` | `sensor.solakon_one_pv_energy_today` | `sensor.solakon_one_pv_energie_heute` |
| sensor | `pv_total_energy` | `sensor.solakon_one_pv_energy` | `sensor.solakon_one_pv_energie` |
| sensor | `pv_version` | `sensor.solakon_one_pv_version` | `sensor.solakon_one_pv_version` |
| sensor | `reactive_power` | `sensor.solakon_one_reactive_power` | `sensor.solakon_one_blindleistung` |
| sensor | `remote_control` | `sensor.solakon_one_remote_control` | `sensor.solakon_one_fernsteuerung` |
| sensor | `remote_timeout_countdown` | `sensor.solakon_one_remote_timeout_countdown` | `sensor.solakon_one_fernsteuerung_restzeit` |
| sensor | `total_pv_power` | `sensor.solakon_one_pv_power` | `sensor.solakon_one_pv_leistung` |
| switch | `backup_outlet` | `switch.solakon_one_backup_outlet` | `switch.solakon_one_notstrom_steckdose` |
| switch | `home_assistant_control` | `switch.solakon_one_home_assistant_control` | `switch.solakon_one_steuerung_durch_home_assistant` |
<!-- entity-table:end -->

## Support

For issues or questions:
- Report issues on [GitHub](https://github.com/solakon-de/solakon-one-homeassistant/issues)

## License

This integration is provided as-is under the MIT License.
