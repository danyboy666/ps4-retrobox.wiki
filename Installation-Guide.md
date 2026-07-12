# Installation Guide

## Quick Start (First Time)

1. Download `ps4-retrobox-v1.7-stable.zip` from [Releases](https://github.com/danyboy666/ps4-retrobox/releases/tag/v1.7-stable)
2. Extract on your PC
3. FTP 3 files to PS4 (see below)
4. Jailbreak → GoldHEN → Enable BinLoader → send **1GB payload**
5. Install runs automatically — creates 3GB `.img`, extracts rootfs, asks to expand
6. Reboot → Linux boots into EmulationStation

## Daily Use

### Option A: Netcat (PC required)
1. Jailbreak → GoldHEN → Enable BinLoader
2. From PC: `netcat -w 5 <PS4-IP> 9020 < payload-960-2gb.elf`
3. Linux boots → ES launches → play!

### Option B: Payload Loader (No PC needed)
1. Jailbreak → GoldHEN → Payload Loader
2. Select `/data/payloads/payload-960-2gb.elf`
3. Linux boots → ES launches → play!

**One-time setup for Option B:** Download [Payload Loader PKG](https://pkg-zone.com/download/ps4/FLTZ00001/latest), install via GoldHEN → Package Installer, FTP `payload-960-2gb.elf` to `/data/payloads/`.

## FTP Files to PS4

FTP these 3 files (use FileZilla, port 2121, no auth):

| File | FTP Path |
|------|----------|
| `bzImage` | `/data/linux/boot/bzImage` |
| `initramfs.cpio.gz` | `/data/linux/boot/initramfs.cpio.gz` |
| `arch.tar.xz` | `/user/system/boot/arch.tar.xz` |

## Install to HDD

1. Jailbreak (PSFree-Enhanced or karo218.ir)
2. Enable BinLoader in GoldHEN
3. Send **1GB payload** from PC
4. Script auto-detects HDD partition, decrypts, creates 3GB .img, extracts rootfs
5. Choose: keep 3GB or expand (16/32/50GB)
6. Reboot → Linux boots into EmulationStation

**Use the 1GB payload for install** (leaves max RAM for extraction). For daily gaming, use the 2GB payload.

## Adding ROMs

**SCP/SFTP:**
```bash
scp -r /path/to/roms/* PS4@<PS4-IP>:/home/PS4/ROMS/snes/
# Password: PS4
```

**Samba:** After install, run `sudo setup-samba.sh` to configure Samba share from your PC.

ROMs appear in ES automatically. If not, press Start → Quit → restart ES.

## BIOS Files

| System | File | Source |
|--------|------|--------|
| Neo Geo | neogeo.zip | Pre-installed (ngdevkit nullbios) |
| PlayStation | scph5500/5501/5502.bin | Run `download-bios.sh` |
| Sega 32X | 32X_M/S/G_BIOS.BIN | Run `download-bios.sh` |
| Atari 5200 | 5200.rom | Run `download-bios.sh` |
| TurboGrafx-CD | syscard3.pce | Run `download-bios.sh` |

```bash
# Auto-download all BIOS files
sudo /home/PS4/.emulationstation/systems/download-bios.sh
```

## Recovery

Delete `.img` to fully restore OrbisOS:
```bash
# Via SSH
sudo rm /ps4hdd/home/arch.img
sudo rm /data/linux/boot/bzImage /data/linux/boot/initramfs.cpio.gz
```

If Linux won't boot, PS4 simply boots OrbisOS normally. No risk of bricking.

---

**PS4 RetroBox** | [Installation](Installation-Guide) | [Controller](Controller-Setup) | [Systems](Systems-and-ROMs) | [Troubleshooting](Troubleshooting) | [Network](Network-File-Transfer) | [GitHub](https://github.com/danyboy666/ps4-retrobox)

*Tested on CUH-1000/1100 Aeolia — Firmware 9.60 — v1.7-stable*
