# ESPHome Integration for TCL-based Mini-Split Air Conditioners

ESPHome component/firmware for controlling TCL-based mini-split air conditioners (and rebranded units such as Della) directly via the unit’s Wi-Fi module, without relying on the Tuya cloud or Tuya Local.

This repository is a fork that builds on the original work with additional refinements, better diagnostics, and a flash/backup guide focused on the Della Vario series.

---

## Features

### Climate Control
- Modes: Auto, Cool, Dry, Fan Only, Heat
- Fan speeds: Mute, Min, Min-Mid, Mid, Mid-High, High, Turbo
- Indoor unit temperature (current)
- Target temperature setpoint
- Swing mode (available in additional settings)

### Switches/Misc
- Eco mode
- Display on/off
- Beep on/off
- WiFi signal strength

### Improvements in this fork
- Exposed Eco, Display, and Beep as proper ESPHome switches
- Exposed WiFi signal strength
- Enhanced UART packet diagnostics and tracking
- Refactored command rebuilding and settings-change detection
- Extensive diagnostic and logging code left commented out so the next person can enable it quickly when debugging

---

## Tested Hardware

| Unit | Model | Notes |
|------|-------|-------|
| Della Vario | TL-12K2VB-23S-I+O (12,000 BTU) | Primary test unit |

**Wi-Fi module details**
- Module label: `32001-000140`
- Board: `TYJW2 v.2.0`
- Chip: `TYWE1S` (ESP8266-based, functionally equivalent to ESP8266 WROOM-2)

![32001-000140 module](images/32001-000140%20module.png)

![TYJW2 board front](images/TYJW2%20board%20front.png)

![TYJW2 board back](images/TYJW2%20board%20back.png)

---

## Why ESPHome instead of Tuya Local?

Tuya Local works for some devices, but the author experienced reliability and maintainability issues with it on other hardware. This project keeps everything inside ESPHome for a fully local, transparent, and easily extensible solution.

---

## Hardware Preparation & Flashing

### Required tools
- CP2102 (or similar) USB-to-TTL serial adapter
- Soldering iron / jumper wires for the pads
- `esptool.py` (ESP flash tool for backup and identification)
- ESPHome (for final flash)

### Pin connections (TYJW2 board)

| USB-TTL (CP2102) | TYJW2 board          |
|------------------|----------------------|
| GND              | Wired GND            |
| +5V              | Wired 5V             |
| RX               | Pad TXD0             |
| TX               | Pad RXD0             |
| GND              | Pad BOOT             |

> My board required the BOOT pad connected to GND during power-up to enter flash mode.  But then BOOT had to be disconnected for the board to boot after the initial flash.

### Install ESPTool (if needed; ubuntu/debian)
```bash
sudo apt update && sudo apt install esptool
```

### Identify the port
```bash
ls -l /dev/ttyUSB*
```

### Identify the chip

```bash
esptool --port /dev/ttyUSB0 flash-id
```

### Example output:
```text
esptool v5.4.0
Connected to ESP8266 on /dev/ttyUSB0:
Chip type:          ESP8266EX
Features:           Wi-Fi, 160MHz
Crystal frequency:  26MHz
MAC:                c4:5b:be:7f:47:e2

Flash Memory Information:
=========================
Manufacturer: c8
Device: 4015
Detected flash size: 2MB
```
### Backup original firmware
```bash
esptool --port /dev/ttyUSB0 --baud 115200 read-flash 0x000000 0x200000 della_original.bin
```
You can restore this later if needed.

### Flash with ESPHome

Copy Della.yml into your ESPHome configuration directory or cut-n-paste into ESPHome Builder after adding a blank esp8266 device.

Update Wi-Fi credentials and any entity names as desired.

After installing/flashing, the device should appear in Home Assistant via the ESPHome integration and expose the climate entity plus the Eco / Display / Beep switches.  Please Note: The remote does not reflect the actual settings on the unit, it only knows what it sent last.

### Diagnostics & Debugging
A significant amount of UART packet logging and diagnostic code is present but currently commented out in YAML and C. Uncomment the relevant sections in the YAML / component code when you need detailed visibility into the communication between the ESP and the indoor unit. This makes it much easier to reverse-engineer additional features or adapt the integration to a slightly different board revision.Configuration Notes

The configuration is written for ESPHome and expects an ESP8266 (TYWE1S).
All climate and switch entities are fully local.
Swing, Eco, Display, and Beep behavior may vary slightly between TCL clones; the current implementation works reliably on the Della Vario TL-12K2VB-23S-I+O.

### Credits
Original integration work for TCL-based air conditioners was done by lNikazzzl and his repo here: https://github.com/lNikazzzl/tcl_ac_esphome

### License
See the original repository for license information. Contributions and adaptations for other TCL-based units are welcome.
