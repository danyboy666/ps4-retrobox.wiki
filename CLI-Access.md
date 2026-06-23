# CLI Access

## SSH (recommended)

```bash
ssh PS4@<PS4-IP>  # Password: PS4
```

## Virtual Terminal (USB keyboard)

1. **Ctrl+Alt+F2** → tty2 login
2. Type `exit`, then **Ctrl+Alt+F1** → back to ES

## Kill ES

```bash
killall emulationstation
```

Restart: `emulationstation &`

## Useful Commands

```bash
uname -a                    # Kernel version
free -h                     # RAM usage
df -h /                     # Disk usage
ip a                        # IP addresses
sudo shutdown -h now        # Shutdown
sudo reboot                 # Restart
dmesg | tail                # Kernel messages
```

---

**PS4 RetroBox** | [Installation](Installation-Guide) | [Controller](Controller-Setup) | [CLI Access](CLI-Access) | [Troubleshooting](Troubleshooting) | [Network](Network-File-Transfer) | [GitHub](https://github.com/danyboy666/ps4-retrobox)

*Tested on CUH-1000/1100 Aeolia — Firmware 9.60 — v1.3 WIP — Not a stable release*
