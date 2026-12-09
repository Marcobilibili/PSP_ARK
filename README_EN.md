# PSP XMB Portable Launcher

> **Read this first**: If Windows shows "Windows protected your PC" or your antivirus flags the launcher, this is a **false positive** from PyInstaller's single-file packaging. Click "More info" → "Run anyway", or add the whole PSP_ARK folder to your antivirus whitelist before running.

[中文](README.md) | English

> Boot the original Sony PSP system UI (XMB / VSH) through PPSSPP on Windows,
> with high-resolution rendering and one-click launching.

## What is this

A **portable, no-install PSP nostalgia setup**. It bundles the PPSSPP emulator, the ARK patch and the launcher, so double-clicking the launcher drops you straight into Sony's original XMB — the wave-background menu you saw when booting a PSP back in the day.

It is not a real PSP, and not a recreated lookalike menu — it makes the emulator **actually run the original PSP system UI**.

## What it can do

- Boot straight into XMB: original boot music, wave background, real menus and sounds
- High-resolution rendering: 4x by default (1920x1088), selectable from native (480x272) to 6x in the launcher, far sharper than a real PSP
- One-click fullscreen: select fullscreen in the launcher, no menu clicking
- Launch games from XMB: ISO / CSO images and EBOOT.PBP folder games are listed and playable
- Fully portable: copy the whole folder to a USB drive or another PC and it just works
- Author link: the "About the author" button at the lower-left of the launcher opens Marco's Bilibili page

## Download and verification

Each official release includes a `SHA256SUMS.txt` listing the SHA-256 hash of every file. Verify your download with a built-in tool:

```
In PowerShell, run:
Get-FileHash .\PSP_ARK_v1.0.zip -Algorithm SHA256
```

Compare the output with the matching line in `SHA256SUMS.txt`. A match means the file is intact and untampered.

## Getting started

### Step 1: Get the firmware (required)

This package **contains no Sony files**. To run XMB you need the official PSP 6.61 system update, downloaded from Sony's official server:

[Official 6.61 update (playstation.org)](http://du01.psp.update.playstation.org/update/psp/image/us/2014_1212_6be8878f475ac5b1a499b95ab2f7d301/EBOOT.PBP)

You will get a file named `EBOOT.PBP`.

### Step 2: Install the firmware

Open the PPSSPP main window and go to Settings (either of two ways — both lead to the same page):

- Method 1: click the "Game settings" button (wrench icon) in the upper-right corner
- Method 2: click "Game(G)" in the top menu bar, then choose "More settings" from the menu

On the settings page, click "System" on the left side, find "PSP Firmware (XMB)" in the list on the right, then click "Install PSP firmware update".

Select the downloaded `EBOOT.PBP` and confirm. PPSSPP will unpack the firmware into `memstick\PSP\NAND\flash0`, which is required for XMB to boot.

> If you launch before installing, you will get a "vshmain.prx missing" error — that is normal. Install the firmware and it goes away.

### Step 3: Add games

Put your games in the folders described below. No games are included — bring your own.

### Step 4: Launch

Double-click `PSP原生系统启动器.exe` — a window titled **Marco** pops up. Choose the rendering scale (in-game resolution) and whether to go fullscreen, then click "Run" to boot straight into XMB. Defaults to 4x + fullscreen.

> If you run `PPSSPPWindows64.exe` directly without the launcher, PPSSPP uses its own config (1x windowed by default). This is not a fault — 4x + fullscreen are parameters passed by the launcher.

## Where to put games

In the paths below, `X:` is the drive where you extracted this folder, and `XXX` is the folders between the drive and PSP_ARK (e.g. `Users\YourName\Desktop`). Example: if your folder is at `C:\Users\marco\Desktop\PSP_ARK\`, then every `X:\XXX\PSP_ARK\` below refers to it.

**ISO images (disc games)**

```
X:\XXX\PSP_ARK\memstick\ISO\game.iso
```

They appear automatically in XMB's Game menu. Supports ISO / CSO.

**Folder games (EBOOT.PBP, e.g. homebrew, PS1 games)**

```
X:\XXX\PSP_ARK\memstick\PSP\GAME\game name\EBOOT.PBP
```

It must be inside a subfolder — don't drop EBOOT.PBP directly into the GAME root.

## Where to put music, photos, video and themes

Paths follow the real PSP layout; `X:\XXX\PSP_ARK\` still refers to this folder:

| Content | Path |
| --- | --- |
| Music | `X:\XXX\PSP_ARK\memstick\MUSIC\` |
| Photos | `X:\XXX\PSP_ARK\memstick\PICTURE\` |
| Video | `X:\XXX\PSP_ARK\memstick\VIDEO\` |
| Themes | `X:\XXX\PSP_ARK\memstick\PSP\THEME\` |

Videos must be in a PSP-compatible format (H.264 Baseline, 480x272, AAC audio), otherwise they will not show in XMB. Themes go into their own subfolders in PSP theme format.

## Button mapping

Leave XMB, go back to the PPSSPP main window (the Games tab), and open `Settings -> Controls`. Button mappings and system shortcuts are all here; save the changes and they take effect the next time you open XMB.

System shortcuts currently set (on the numeric keypad):

| Key | Function |
|---|---|
| Numpad `+` | Volume up |
| Numpad `-` | Volume down |
| Numpad `*` | Brightness control (not working yet) |
| Numpad `/` | PSP Note key (not working yet) |

## Notes

- Save states and rewind are disabled inside XMB
- Games: ISO / CSO only — ZSO is listed but won't boot, CHD is not detected
- A region error pops up on first launch; press O to dismiss it
- The whole folder is portable — launchers use relative paths
- On first run PPSSPP creates empty config files in `SYSTEM`; this is normal

## Legal

This repository **contains no Sony files and no game images** — only configuration documentation and the launcher.

- Get the firmware from Sony's official server and use it on a device you legally own
- Bring your own game images; this repo does not provide or link to any game content
- PPSSPP is an open-source emulator and ARK is an open-source custom firmware; credits to their respective authors

## Setup author and credits

### Setup author

This "boot the original Sony PSP XMB through PPSSPP on Windows" setup was researched,
integrated and verified by **Marco**. The work includes: overall design, getting the PPSSPP
devbuild to boot the original XMB, integrating ARK vshctrl, verifying 4x/8x rendering and
fullscreen flags, the folder layout for listing ISO/CSO and EBOOT.PBP games in XMB,
checking the media paths for music/photos/video/themes, and writing the launcher
and bilingual documentation.

### Open-source credits

- **PPSSPP** — https://github.com/hrydgard/ppsspp  
  by Henrik Rydgård (hrydgard) and contributors, GPL-2.0 license.
- [PPSSPP XMB official docs](https://www.ppsspp.org/docs/getting-started/how-to-run-the-xmb/) — official VSH guide.
- **ARK-4** — https://github.com/PSP-Archive/ARK-4  
  by the ARK-4 Team (lead developer JoseAaronLopezGarcia / arthrnus and others); its
  vshctrl component lets the XMB list game images under `memstick\ISO`.

### Copyright

PPSSPP and ARK remain the property of their respective authors under their own licenses.
This is an integration and configuration guide only, not affiliated with those projects.
PSP system files are copyrighted by Sony and must be obtained by the user from official sources.
