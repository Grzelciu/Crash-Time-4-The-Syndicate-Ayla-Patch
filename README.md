# Crash Time 4: The Syndicate - Ayla Patch

An open-source `xlive.dll` replacement for **Crash Time 4: The Syndicate** (Synetic). It removes the dependency on
Games for Windows LIVE and adds LAN play over virtual networks (Radmin VPN by default), mod support and a few
quality-of-life options. Works with both `CrashTime4Hi.exe` and `CrashTime4Low.exe`.

## Features

- **LAN over VPN** - discovery broadcast sent per adapter, adapter selection (default: Radmin VPN, `26.x.x.x`).
- **No GFWL** - the game starts without Games for Windows LIVE; the LIVE buttons are greyed out.
- **Mods in multiplayer** - the "database was modified" check can be skipped.
- **AddOns** - extra tracks and cars from `.pak` (RAR5) packages, merged into the game's databases without touching
  `Tracks.db3` / `cars.db3`.
- **Lobby timer** - freeze the 2:00 timer, END always available, custom countdown once everyone is ready.
- **Timers** - custom results-screen countdown and "game ends in" countdown after the first finisher.
- **Video** - V-Sync on/off and an FPS limit.

## Installation

1. Put `xlive.dll` and `ayla_patch.ini` into the game folder (next to `CrashTime4Hi.exe` / `CrashTime4Low.exe`).
   The DLL must be named `xlive.dll` - the game looks for exactly that file.
2. Edit `ayla_patch.ini` to taste. All options are documented inside.
3. Every player in a multiplayer session should use the same patch version, the same ini values for shared options
   (e.g. `RaceEndSeconds`) and the same mods.

For bug reports set `Log=1` (or `2` for every socket call) and attach `ayla_patch.ini.log`.

## Building

Requires MinGW-w64 with a 32-bit target (MSYS2: `pacman -S mingw-w64-i686-gcc`).

```
build.bat          (Windows)
make               (MSYS2 / Linux cross-compiler)
```

Source overview: `xlive.c` (exports, LAN, in-memory game patches), `addons.c` (overlay file system and database
injection), `rar5.c` (RAR5 reader), `video.c` (V-Sync / FPS limit), `xlive.def` (the 73 ordinal exports).

## How it works

The game imports 73 functions from `xlive.dll` by ordinal. The patch exports all of them with matching stdcall
signatures, forwards networking to Winsock and patches the running game in memory by byte-pattern search (every pattern
must match exactly once, otherwise nothing is patched). No game files are modified.

## Credits

- Patch: **Grzelciu**
- Testing: **Yoshi**, **Ace480**, **Vortezik**, **Malczak**, **Malpka**, **Buszmen**, **and others!** 
- Cars and maps for testing the AddOns system: **legacyseen**, **RacingCultureGR**

Thank you for your help!

## Disclaimer

Unofficial fan project, not affiliated with or endorsed by Synetic GmbH or its publishers. No game files or assets are
included. Provided as is, without warranty.
