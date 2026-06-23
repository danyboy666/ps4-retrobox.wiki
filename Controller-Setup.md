# Controller Setup

## DualShock 4 (DS4)

The DS4 uses the **hid-generic** driver via `usbhid.quirks` in bootargs.txt. This prevents `hid_playstation` from crashing the xhci_aeolia USB controller.

**Connection:** USB wired only (Bluetooth not supported on CUH-1000/1100). Use a good cable — bad cables cause disconnects.

### DS4 Button Mapping (verified on PS4 hardware)

| DS4 Button | js0 Button | ES | RetroArch |
|------------|-----------|-----|-----------|
| D-Pad | Hat switch | Navigate | D-Pad |
| Left Stick | Axes 0,1 | Navigate | Left Analog |
| Cross | btn 1 | Confirm | A |
| Circle | btn 0 | Back | B |
| Triangle | btn 2 | Info | X |
| Square | btn 3 | Details | Y |
| L1 | btn 4 | Page Up | L1 |
| R1 | btn 5 | Page Down | R1 |
| L2 | axis 2 | — | L2 |
| R2 | axis 5 | — | R2 |
| Start | btn 9 | — | Start |
| Select | btn 8 | — | Select |
| L3 Click | btn 10 | — | L3 |
| R3 Click | btn 11 | — | R3 |
| PS Button | btn 12 | — | Guide/Hotkey |

### RetroArch Hotkey Combo

| Combo | Action |
|-------|--------|
| **Hold Select + Cross** | Open RetroArch Menu |
| **Hold Select + Start** | Exit Game |
| **Hold Select + L1** | Load State |
| **Hold Select + R1** | Save State |
| **Hold Select + Left** | Decrease State Slot |
| **Hold Select + Right** | Increase State Slot |
| **Hold Select + Triangle** | Screenshot |
| **Hold Select + Square** | Fast Forward |

Hold **Select**, then press the second button. Select must be held the entire time.

### RetroArch Configuration

RetroArch uses a configscript that reads ES input and generates RetroArch config:

```bash
ssh PS4@<PS4-IP>   # Password: PS4
/usr/local/bin/retroarch-configscript.sh
```

### Multi-Controller Support

437 official RetroArch autoconfig profiles at `/usr/share/retroarch/assets/autoconfig/udev/`. Any RetroArch-compatible controller auto-detects. For unmapped controllers, use ES → Configure Input → run configscript.

## DS4 Lightbar LED

Customize the DS4 lightbar color via SSH:

```bash
ssh PS4@<PS4-IP>
nano ~/.emulationstation/ds4_led.cfg
```

```xml
<?xml version="1.0"?>
<config>
  <string name="Color" value="purple" />
  <string name="Pattern" value="solid" />
</config>
```

**Colors:** `purple`, `red`, `green`, `blue`, `orange`, `cyan`, `magenta`, `yellow`, `white`, `off`

**Patterns:** `solid`, `breathing`, `fast_breathing`, `pulse`, `off`

Script: `/usr/local/bin/ds4-led.sh` — reads config on ES startup.

## ROM Directories

```
```


---

**PS4 RetroBox** | [Installation](Installation-Guide) | [Controller](Controller-Setup) | [Troubleshooting](Troubleshooting) | [Network](Network-File-Transfer) | [GitHub](https://github.com/danyboy666/ps4-retrobox)

*Tested on CUH-1000/1100 Aeolia — v1.3 WIP — Not a stable release*
