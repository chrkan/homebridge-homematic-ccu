# homebridge-homematic-ccu

[**English**](README.md) | [Deutsch](README.de.md)

Homebridge plugin for the **Homematic CCU3 and OpenCCU** (also RaspberryMatic and CCU2), written for **Homebridge v2**.
It talks to the CCU via XML-RPC and receives state changes through an event callback, so there is no polling (exceptions: system variables and CUxD, see below).

> **Note on how this project came about:** The code of this plugin was written and tested entirely by **Claude** (an AI assistant by [Anthropic](https://www.anthropic.com)), commissioned and guided by the repository owner.
> The **original idea** comes from [thkl/homebridge-homematic](https://github.com/thkl/homebridge-homematic), the long-standing Homematic plugin for Homebridge. This project is a rewrite for Homebridge v2 and **not a fork**; no code from the original project was used. See [Credits](#credits).

**Homebridge v2:** This plugin is built for and works with **Homebridge v2** (tested with Homebridge 2.4.0 on Node.js 22 and 26). It uses the current Homebridge v2 / HAP-NodeJS APIs (`onGet`/`onSet` handlers, `HapStatusError`) and no deprecated calls; the test log shows no deprecation warnings. Homebridge 1.9+ is declared as supported in `engines`, but only v2 is covered by the automated test.

**Status:** early version (0.1.3). The end-to-end test runs against a real Homebridge 2.x and a *simulated* CCU. The plugin has not yet been tested broadly against real hardware. Bug reports with logs are welcome.

## Contents

- [Features](#features)
- [Supported devices](#supported-devices)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Migrating from homebridge-homematic](#migrating-from-homebridge-homematic)
- [How it works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Development and tests](#development-and-tests)
- [Credits](#credits)
- [License](#license)

## Features

- Automatic device discovery through the CCU (BidCos-RF, HmIP-RF, optionally BidCos-Wired)
- Channel names from the CCU (ReGa) are used as HomeKit names
- Events via XML-RPC callback, with a watchdog that re-registers after a CCU restart or a lost connection
- Correctly typed writes (`FLOAT` as `double`, `ENUM`/`INTEGER` as `int`, `BOOL` as `bool`), as the CCU requires
- System variables (boolean) and CUxD channels as switches
- `include`/`exclude` filters and mapping as outlet, light or window in Config UI X
- Select devices by CCU trade (*Gewerk*): expose only the trades you choose and ignore everything else

## Supported devices

| HomeKit | Homematic channel types | Example devices |
|---|---|---|
| Switch / outlet / light | `SWITCH`, `SWITCH_VIRTUAL_RECEIVER` | HM-LC-Sw1-FM, HmIP-PS, HmIP-PSM, HmIP-BSM, HmIP-FSM |
| Dimmer (light) | `DIMMER`, `DIMMER_VIRTUAL_RECEIVER` | HM-LC-Dim1T-FM, HmIP-BDT, HmIP-FDT |
| Blind / shutter (optionally as window) | `BLIND`, `BLIND_VIRTUAL_RECEIVER`, `SHUTTER_VIRTUAL_RECEIVER` | HM-LC-Bl1-FM, HmIP-BROLL, HmIP-FROLL, HmIP-BBL |
| Contact sensor | `SHUTTER_CONTACT`, `ROTARY_HANDLE_SENSOR`, `ROTARY_HANDLE_TRANSCEIVER` | HM-Sec-SC, HM-Sec-RHS, HmIP-SWDO, HmIP-SRH |
| Thermostat | `CLIMATECONTROL_RT_TRANSCEIVER`, `HEATING_CLIMATECONTROL_TRANSCEIVER`, `THERMALCONTROL_TRANSMIT`, `CLIMATECONTROL_REGULATOR` | HM-CC-RT-DN, HM-CC-TC, HM-TC-IT-WM-W-EU, HmIP-eTRV, HmIP-WTH, HmIP-STH |
| Switch (via ReGa) | System variables (boolean), CUxD channels | `Presence`, `CUxD.CUX0200001:1` |

The plugin decides which channels to expose based on the parameter description reported by the CCU (for example, only channels with a writable `STATE` or `LEVEL`). The device names in the table are examples of devices that use these channel types, not a verified compatibility list.

**Thermostats:** *Off* corresponds to the minimum temperature, *Heat* is manual mode, *Auto* switches to the automatic schedule. HmIP devices use `CONTROL_MODE`, the HM-CC-RT-DN uses `AUTO_MODE`/`MANU_MODE`. Changes to the target temperature are debounced so that dragging the HomeKit slider does not flood the CCU with commands.

**HM-CC-TC (and compatible wall thermostats):** The device spans two channels. The plugin takes the setpoint from channel 2 (`CLIMATECONTROL_REGULATOR`) and the temperature and humidity from the neighbouring channel 1 (`WEATHER`) and shows them as one thermostat. The device has no valve position and no automatic mode that HomeKit could switch: *Off* sets the minimum of 6 °C, and the heating state is shown as *heating* while the temperature is below the setpoint. In the Gewerke filter and in `include`/`exclude`, use the address of channel 2 (or the device).

**Blinds:** The position is passed through 1:1 (100 % = open). The movement direction comes from `ACTIVITY_STATE` (HmIP) or `WORKING`/`DIRECTION` (HM).

## Requirements

- **Homebridge v2** (tested with 2.4.0); Homebridge 1.9+ is declared as supported but not covered by the tests. Node.js 20.18 or newer (tested with 22 and 26)
- A CCU3 or OpenCCU (RaspberryMatic/CCU2 should work the same way)
- CCU firewall (*Settings > Control panel > Security > Firewall*):
  - **Homematic XML-RPC API** set to *Full access* or *Restricted access*. With *Restricted access*, add the IP of your Homebridge host and open ports **2001** (RF) and **2010** (HmIP), plus **2000** for wired devices and **9292** for heating groups (`virtualDevices`).
  - **Remote Homematic-Script API** for channel names, system variables and CUxD (port **8181**). Without it the plugin still works, but devices are named after type and address.
- The CCU connects back to Homebridge: TCP port `callbackPort` (default **9190**) must be reachable from the CCU. Keep this in mind with Docker or a firewall on the Homebridge host.
- Enabled authentication on the CCU (user name/password for XML-RPC and ReGa) is not supported yet.

## Installation

### From the console (download, build, install)

On the machine that runs Homebridge (Node.js 20.18+ and git required):

```bash
git clone https://github.com/chrkan/homebridge-homematic-ccu.git
cd homebridge-homematic-ccu
npm install
npm run build
npm pack
```

`npm pack` creates the package `homebridge-homematic-ccu-<version>.tgz`. Install it with one of these, depending on your setup:

```bash
# Homebridge image / hb-service (Raspberry Pi, Debian, Proxmox LXC)
sudo hb-service add ./homebridge-homematic-ccu-*.tgz

# Homebridge installed globally via npm
sudo npm install -g ./homebridge-homematic-ccu-*.tgz
```

Without git, download and unpack the source archive instead of `git clone`:

```bash
curl -L -o homebridge-homematic-ccu.tar.gz https://github.com/chrkan/homebridge-homematic-ccu/archive/refs/heads/main.tar.gz
tar xzf homebridge-homematic-ccu.tar.gz
cd homebridge-homematic-ccu-main
```
(If the default branch is called `master`, replace `main` in both lines.) Then continue with `npm install`, `npm run build` and `npm pack` as above.

Update: `git pull` in the folder, then repeat `npm install`, `npm run build`, `npm pack` and the install command. Uninstall: `sudo npm uninstall -g homebridge-homematic-ccu` (or remove the plugin in Config UI X).

### From a release package (`.tgz`)

If you already have the package file (for example from a GitHub release):

```bash
# Homebridge image / hb-service
sudo hb-service add ./homebridge-homematic-ccu-0.1.3.tgz

# Homebridge installed globally via npm
sudo npm install -g ./homebridge-homematic-ccu-0.1.3.tgz
```

Docker (`homebridge/homebridge`): put the package into the `/homebridge` volume and run `cd /homebridge && npm install ./homebridge-homematic-ccu-0.1.3.tgz` inside the container.

### Directly from GitHub

```bash
sudo npm install -g github:chrkan/homebridge-homematic-ccu
```

Then restart Homebridge and configure the plugin in Config UI X under *Plugins*.

## Configuration

Minimal `config.json` example:

```json
{
  "platform": "HomematicCCU",
  "name": "Homematic CCU",
  "ccuHost": "192.168.0.100"
}
```

Extended example:

```json
{
  "platform": "HomematicCCU",
  "name": "Homematic CCU",
  "ccuHost": "192.168.0.100",
  "bidcosRf": true,
  "hmipRf": true,
  "outlets": ["BidCos-RF.NEQ0123456:1", "HmIP-RF.000213C99095C3:3"],
  "windows": ["BidCos-RF.NEQ0654321:1"],
  "exclude": ["NEQ0999999"],
  "variables": ["Presence_HomeKit"],
  "cuxdSwitches": ["CUxD.CUX0200001:1"],
  "serviceOverrides": [{ "type": "HM-LC-Sw4-SM:SWITCH", "kind": "blind" }]
}
```

| Option | Type | Default | Description |
|---|---|---|---|
| `ccuHost` | string | – | IP address or host name of the CCU (**required**) |
| `bidcosRf` | boolean | `true` | RF devices (port 2001) |
| `hmipRf` | boolean | `true` | HomeMatic IP (port 2010) |
| `bidcosWired` | boolean | `false` | Wired devices (port 2000) |
| `virtualDevices` | boolean | `false` | Heating groups and other virtual devices of the CCU (interface *VirtualDevices*, port 9292) |
| `useReGaNames` | boolean | `true` | Use channel names from the CCU (port 8181) |
| `functions` | list | empty | Only expose channels assigned to these trades (*Gewerke*) in the CCU; empty = no trade filter (needs port 8181) |
| `include` | list | empty | Expose these devices/channels. Without `functions`: only these (empty = all supported). With `functions`: added on top of the trades |
| `exclude` | list | empty | Exclude these devices/channels |
| `outlets` | list | empty | Switch channels to expose as outlet |
| `lights` | list | empty | Switch channels to expose as light |
| `windows` | list | empty | Blind channels to expose as HomeKit window |
| `variables` | list | empty | System variables (boolean) as switches |
| `cuxdSwitches` | list | empty | CUxD switch channels (accessed via ReGa) |
| `pollInterval` | number (s) | `10` | Polling interval for variables and CUxD (minimum 5) |
| `serviceOverrides` | list | empty | Override the mapping: `type` = `deviceType:channelType`, `kind` = `switch`, `dimmer`, `blind`, `contact` or `thermostat` |
| `localIp` | string | automatic | IP of the Homebridge host; only set if auto-detection picks the wrong one |
| `callbackPort` | number | `9190` | Port for events from the CCU |

Addresses in the lists refer to a device (`NEQ0123456`) or a channel (`NEQ0123456:1`). An interface prefix such as `BidCos-RF.`, `HmIP-RF.` or `CUxD.` may be written in front and is ignored.

If an HmIP device has several virtual receiver channels, only the first one is exposed automatically; add the others via `include`.

### Selecting devices by trade (Gewerk)

Use `functions` to expose only the channels that are assigned to certain **trades** (*Gewerke*) in your CCU. Everything else is ignored.

```json
{
  "platform": "HomematicCCU",
  "name": "Homematic CCU",
  "ccuHost": "192.168.0.100",
  "functions": ["Light", "Heating", "Shutters"]
}
```

- Assign the channels to trades in the CCU WebUI (*Settings > Trades*, German: *Einstellungen > Gewerke*). The plugin then only exposes channels of the trades listed in `functions`. Names are matched case-insensitively and must be spelled like in the CCU.
- Without `functions` (empty or not set) there is no trade filter and all supported devices are exposed.
- `include` adds individual devices/channels on top of the selected trades, `exclude` always wins.
- System variables (`variables`) and CUxD channels (`cuxdSwitches`) are listed explicitly and are not affected by the trade filter.
- If a trade name is not found, the log lists the trades that exist in the CCU.
- Reading trades needs the *Remote Homematic-Script API* (port 8181). If it cannot be read, nothing is added by trade, existing accessories are kept and the plugin tries again after 60 seconds.
- Heating groups of the CCU (addresses like `INT0000001:1`) live on the *VirtualDevices* interface. If your trade *Heating* only contains such groups, set `"virtualDevices": true`. The log warns when channels of a selected trade belong to no enabled interface.
- Changing a trade assignment on the CCU does not send an event: restart Homebridge to apply it.

## Migrating from homebridge-homematic

The file `homematic_config.json` is not read; all settings live in the plugin config.

| old `homematic_config.json` | new |
|---|---|
| `filter_device`, `filter_channel` | `exclude` |
| `outlets` | `outlets` (optionally `lights`) |
| `windows` | `windows` |
| `variables` | `variables` (booleans only, via ReGa) |
| `services` (`"HM-LC-Sw4-SM:BLIND"` + service class) | `serviceOverrides` with `type` and `kind` |
| CUxD channels in `outlets` | `cuxdSwitches` (additionally in `outlets` to show them as outlet) |
| `programs` | not supported |

Also:

- Uninstall the old plugin and remove its cached accessories in Config UI X, otherwise devices appear twice.
- The accessories get new IDs. Rooms, scenes and automations in the Home app need to be reassigned.
- Not carried over: programs, garage door, Keymatic, smoke detectors, motion detectors, RGBW, battery status, variables other than booleans.

## How it works

1. On startup the plugin opens an XML-RPC server on `callbackPort` and registers it with the CCU's interfaces via `init`.
2. It reads the channels with `listDevices` and `getParamsetDescription` and maps them to a HomeKit service based on their type and writable data points. Each channel becomes one accessory.
3. The CCU sends changes to the plugin via `event`/`system.multicall`, and the plugin updates the HomeKit values. Writes go to the CCU as `setValue`.
4. A watchdog sends `ping` at regular intervals. If no events arrive for several minutes, the plugin registers again.
5. When devices change on the CCU (`newDevices`, `deleteDevices`, etc.), discovery is repeated after a short delay.
6. System variables and CUxD channels are read and written with ReGa scripts, because CUxD devices cannot be controlled via XML-RPC.

## Troubleshooting

| Symptom | Possible cause |
|---|---|
| Log shows `Anmeldung an der CCU fehlgeschlagen` (registration with the CCU failed) | CCU XML-RPC firewall, wrong IP, or port not opened |
| Devices show up, but state changes do not arrive | The CCU cannot reach `callbackPort` (firewall, Docker network, wrong `localIp`) |
| Log shows `seit … min keine Events` (no events for … min) | Callback blocked or CCU restarted; the plugin tries to re-register |
| Devices are named like `HmIP-… 00ABC:3` instead of their CCU name | *Remote Homematic-Script API* not enabled, or `useReGaNames` is off |
| A device is missing | Channel type not supported, filtered by `include`/`exclude`, or no writable data point; check with the debug log (`homebridge -D`) |
| Nothing (or too little) shows up although `functions` is set | Trade name does not match (the log lists the existing trades), channels are not assigned to the trade in the CCU, the Remote Homematic-Script API (port 8181) is not enabled, or the trade only contains heating groups (set `virtualDevices`; the log then warns about channels of no enabled interface) |
| An HmIP device shows up only once although it has several channels | Only the first virtual receiver channel is added automatically; add others via `include` |
| A variable or CUxD channel reacts with a delay | They are polled; reduce `pollInterval` |

Please open an [issue](https://github.com/chrkan/homebridge-homematic-ccu/issues) and attach a log created with `homebridge -D` (debug), from startup until the problem occurs, when reporting bugs. Device type and channel type are shown in the log lines for newly created accessories.

Note: log messages are currently in German.

## Limitations

- No support for enabled authentication on the CCU
- No programs, no system variables other than booleans, no Keymatic/garage door, no smoke or motion detectors, no RGBW, no battery status
- One accessory per channel; Homebridge limits a bridge to 150 accessories (use a child bridge or filter with `include` for large installations)
- Little experience yet with very large installations and with all device types on real hardware

## Development and tests

```bash
npm install
npm install --no-save --ignore-scripts --omit=optional hap-controller   # only needed for the tests
npm run build
npm test
```

`npm test` starts a real Homebridge 2.x together with a simulated CCU (XML-RPC on ports 2001 and 2010, ReGa on 8181) and pairs an HAP controller. Among other things it checks device selection, names, writes with correct data types, events (including via `system.multicall`), thermostat modes, `windows`, `serviceOverrides`, interface prefixes, and system variables and CUxD via ReGa. The ReGa scripts are only verified against the simulation, not against a real CCU.

The code is TypeScript and kept small: `src/rpc.ts` (XML-RPC and ReGa), `src/platform.ts` (discovery, mapping, polling) and one handler per device type in `src/handlers/`.

## Credits

- **Code:** written and tested by **Claude** (an AI assistant by [Anthropic](https://www.anthropic.com)), commissioned and guided by the repository owner, who reviews, publishes and is responsible for the result.
- **Original idea:** [thkl/homebridge-homematic](https://github.com/thkl/homebridge-homematic). The original project brought Homematic to HomeKit for many years and is now archived. This plugin picks up its idea (CCU devices appear in HomeKit automatically, configuration through lists such as `outlets` and `windows`) but is a complete rewrite and not a fork.
- The [`homematic-xmlrpc`](https://www.npmjs.com/package/homematic-xmlrpc) library is used for the XML-RPC transport. Homebridge and HAP-NodeJS belong to their respective projects.
- Homematic and Homematic IP are trademarks of eQ-3 AG. This project is not affiliated with eQ-3, ELV or Anthropic.

## License

[MIT](LICENSE)
