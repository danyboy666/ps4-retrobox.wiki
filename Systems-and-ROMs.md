# Systems and ROMs

## Supported Systems (44)

66 homebrew ROMs included out of the box.

### Nintendo

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| Super Nintendo | `snes` | snes9x | No | ✓ Working |
| Super Famicom | `sfc` | snes9x | No | ✓ Working |
| NES | `nes` | nestopia | No | ✓ Working |
| Famicom | `famicom` | nestopia | No | Untested |
| Famicom Disk System | `fds` | mesen | No | Untested |
| Nintendo 64 | `n64` | mupen64plus_next | No | Untested |
| Game Boy | `gb` | gambatte | No | ✓ Working |
| Game Boy Color | `gbc` | gambatte | No | ✓ Working |
| Game Boy Advance | `gba` | mgba | No | ✓ Working |
| Virtual Boy | `virtualboy` | mednafen_vb | No | Untested |

### Sega

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| Mega Drive | `megadrive` | genesis_plus_gx | No | ✓ Working |
| Genesis | `genesis` | genesis_plus_gx | No | ✓ Working |
| Master System | `mastersystem` | genesis_plus_gx | No | ✓ Working |
| Game Gear | `gamegear` | genesis_plus_gx | No | ✓ Working |
| SG-1000 | `sg-1000` | gearsystem | No | Untested |
| Sega 32X | `sega32x` | picodrive | Yes | Untested |
| Sega CD | `segacd` | genesis_plus_gx | Optional | Untested |
| Mega CD | `mega-cd` | genesis_plus_gx | Optional | Untested |

### Sony

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| PlayStation | `psx` | mednafen_psx | Yes | ✓ Working |
| PlayStation Portable | `psp` | ppsspp | Yes | Untested |

### NEC

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| TurboGrafx-16 | `tg16` | mednafen_pce_fast | No | ✓ Working |
| TurboGrafx-CD | `tgcd` | mednafen_pce_fast | Yes | Untested |
| SuperGrafx | `supergrafx` | mednafen_supergrafx | No | Untested |

### Atari

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| Atari 2600 | `atari2600` | stella | No | ✓ Working |
| Atari 5200 | `atari5200` | atari800 | Yes | ✓ Working |
| Atari 7800 | `atari7800` | prosystem | No | ✓ Working |
| Atari Jaguar | `atarijaguar` | virtualjaguar | No | Untested |
| Atari Lynx | `atarilynx` | mednafen_lynx | No | Untested |

### SNK

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| Neo Geo | `neogeo` | fbneo | Yes | Needs BIOS |
| Neo Geo Pocket | `ngp` | mednafen_ngp | No | Untested |
| Neo Geo Pocket Color | `ngpc` | mednafen_ngp | No | Untested |

### Bandai

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| WonderSwan | `wonderswan` | mednafen_wswan | No | Untested |
| WonderSwan Color | `wonderswancolor` | mednafen_wswan | No | Untested |

### Arcade

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| Arcade | `arcade` | fbneo | Depends | ✓ Working (needs BIOS for most games) |
| MAME | `mame-libretro` | mame2003_plus | Depends | Untested (needs BIOS sets) |

### Others

| System | Folder | Core | BIOS | Status |
|--------|--------|------|------|--------|
| ColecoVision | `colecovision` | gearcoleco | No | Untested |
| Fairchild Channel F | `channelf` | freechaf | No | Untested |
| Game and Watch | `gameandwatch` | gw | No | Untested |
| GCE Vectrex | `vectrex` | vecx | No | Untested |

## ROM Directories

```
/home/PS4/ROMS/
├── snes/  nes/  n64/  gba/  gb/  gbc/
├── famicom/  fds/
├── megadrive/  genesis/  mastersystem/  gamegear/  sg-1000/
├── segacd/  mega-cd/  sega32x/
├── psx/  psp/
├── tg16/  tgcd/  supergrafx/
├── atari2600/  atari5200/  atari7800/  atarijaguar/  atarilynx/
├── neogeo/  ngp/  ngpc/
├── wonderswan/  wonderswancolor/
├── arcade/  mame-libretro/
├── colecovision/  channelf/  gameandwatch/  vectrex/
└── virtualboy/
```

## BIOS Files

Some systems require BIOS files to function. PS4 RetroBox does **not** include proprietary BIOS files due to copyright restrictions.

### BIOS Directory

```
/home/PS4/.config/retroarch/system/
```

Place all BIOS files in this directory.

### Systems Requiring BIOS

#### 1. Sony PlayStation (Core: mednafen_psx)

Required files:
- `scph5500.bin` — Japanese games
- `scph5501.bin` — US/North American games
- `scph5502.bin` — European games

#### 2. SNK Neo Geo & Arcade (Core: fbneo / mame2003_plus)

Required file:
- `neogeo.zip` — **DO NOT EXTRACT.** Place the zip file directly into the system folder, or alongside your Neo Geo / Arcade ROMs.

Sources for Neo Geo BIOS:
- [ngdevkit nullbios](https://github.com/dciabrin/ngdevkit) — Open source, LGPL/GPL licensed
- [UniBios](http://unibios.free.fr/) — Free for personal use (v4.0)

#### 3. Sega 32X (Core: picodrive)

Required files:
- `32x_bios_m.bin` — Master BIOS
- `32x_bios_s.bin` — Slave BIOS
- `32x_bios_g.bin` — Gencore BIOS

#### 4. Atari 5200 (Core: atari800)

Required file:
- `5200.rom`

#### 5. NEC TurboGrafx-CD (Core: mednafen_pce_fast)

Required file:
- `syscard3.pce`

#### 6. Sega CD (Core: genesis_plus_gx)

Built-in HLE BIOS works for most games. Optionally add original BIOS:
- `bios_CD_U.bin` (US)
- `bios_CD_E.bin` (Europe)
- `bios_CD_J.bin` (Japan)

#### 7. PSP (Core: ppsspp)

Required file:
- `ppsspp/system/ppge_atlas.raw` (included with PPSSPP core usually)

### BIOS Sources

| Source | What | License |
|--------|------|---------|
| [MAME project](https://github.com/mamedev/mame) | Arcade/Neo Geo BIOS sets | MAME license |
| [ngdevkit](https://github.com/dciabrin/ngdevkit) | Neo Geo nullbios | LGPL/GPL |
| [UniBios](http://unibios.free.fr/) | Neo Geo enhanced BIOS | Free for personal use |
| [PPSSPP](https://www.ppsspp.org/) | PSP system files | Open source |

### Where to Place BIOS Files

Copy BIOS files to the PS4 via SSH/SCP:

```bash
scp scph5500.bin scph5501.bin scph5502.bin PS4@<IP>:/home/PS4/.config/retroarch/system/
```

Or via SFTP to: `/home/PS4/.config/retroarch/system/`

---

**PS4 RetroBox** | [Installation](Installation-Guide) | [Controller](Controller-Setup) | [Systems](Systems-and-ROMs) | [CLI Access](CLI-Access) | [Troubleshooting](Troubleshooting) | [Network](Network-File-Transfer) | [Build](Build-Guide) | [GitHub](https://github.com/danyboy666/ps4-retrobox)

*Tested on CUH-1000/1100 Aeolia — Firmware 9.60 — [Latest Release](https://github.com/danyboy666/ps4-retrobox/releases/latest)*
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
