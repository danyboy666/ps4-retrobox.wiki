---

## BIOS Downloader Script

A built-in script can automatically download all required BIOS files:

```bash
ssh PS4@<IP> "/usr/local/bin/scripts/download-bios.sh"
```

This downloads from [Abdess/retrobios](https://github.com/Abdess/retrobios) (MIT License) — no files are bundled in the project.

## Other Scripts

| Script | Description |
|--------|-------------|
| `/usr/local/bin/scripts/download-bios.sh` | Download BIOS files from retorbios |
| `/usr/local/bin/scripts/rest-mode.sh` | Put PS4 into rest/suspend mode |
| `/usr/local/bin/scripts/led-control.sh` | Control DS4 LED color |
| `/usr/local/bin/scripts/system-info.sh` | Show system info |
| `/usr/local/bin/scripts/reboot.sh` | Reboot PS4 |
| `/usr/local/bin/scripts/shutdown.sh` | Shutdown PS4 |
| `/usr/local/bin/scripts/test-network.sh` | Test network connectivity |
| `/usr/local/bin/scripts/setup-launching-images.sh` | Info about launching images |
| `/usr/local/bin/scripts/setup-samba.sh` | Samba share setup |
| `/usr/local/bin/scripts/toggle-storage.sh` | Toggle UFS/Samba storage |

### LED Control

```bash
# Set LED color
led-control.sh --color red
led-control.sh --color blue
led-control.sh --color off
```

### Rest Mode

```bash
rest-mode.sh
```
