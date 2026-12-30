# Paper Mario: The Thousand-Year Door Vita

<img src=screenshots/shot1.png></img>

A native PSvita port of Paper Mario: The Thousand-Year Door, based on the [TTYD decompilation](https://github.com/LLCOOLT/ttyd).

## Features

- 544p internal resolution.
- Gamespeed untied from the framerate ensuring the game will feel fullspeed even when framerate drops below 60.
- 2x and 4x MSAA support (Defaults to 2x).
- English, French, German, Italian and Spanish languages support.
- True widescreen support (Enabled by default).

## Special Controls

- Tap the upper-left corner of the front touchscreen to open the Options menu.

## How to Install

1. Download and extract `PaperMarioTTYD-Vita.zip` from the Releases tab and install `PaperMarioTTYD.vpk`.
2. Install [CapUnlocker](https://github.com/GrapheneCt/CapUnlocker/tree/master).
3. Install `libshacccg.suprx` on the Vita if it is missing via [ShaRKBR33D installer](https://github.com/Rinnegatamante/ShaRKBR33D/releases).
4. Use your own **European GameCube disc dump, `G8MP01` revision 0**. Install [Python 3.10 or later](https://www.python.org/downloads/) and extract a [Dolphin](https://dolphin-emu.org/download/) build containing `DolphinTool.exe`.
5. Open PowerShell in the extracted release folder and run the preparation script with your paths.

   ```powershell
   python .\tools\prepare_vita_data.py --image "C:\Games\TTYD PAL.rvz" --dolphin "C:\Dolphin\DolphinTool.exe"
   ```

   Pass an ISO with the same `--image` option, or run the following command if your disc dump is already extracted into `sys` and `files` directories. If Windows registered Python as `py`, use `py -3` in place of `python`.

   ```powershell
   python .\tools\prepare_vita_data.py --extracted "C:\Games\TTYD PAL extracted"
   ```

4. Copy the generated `ttyd-data.psarc` to `ux0:data/ttyd/ttyd-data.psarc`.

## Changelog

### v.1.1

- Increased precompiled shaders cache coverage with new entries.
- Updated vitaGL to latest private build bringing extra GPU and CPU workload optimizations.
- Fixed an issue causing a spam of errors in the stdout, resulting in bad performances on devkits/testkits.
- Fixed a stuttering issue when the ship turns over on arriving in Rogueport.
- Fixed the ship and Toadsworth showing at the edge of the screen before their entrance in widescreen.
- Mitigated z-fighting issues for nearby surfaces.
- Fixed missing textures when paper peels away, such as the fence in Rogueport, the paper stairs underground and the posters in the Glitz Pit lobby.
- Fixed five of the seven Crystal Stars not showing: Emerald, Gold, Ruby, Sapphire and Garnet. The star on Rawk Hawk's belt was missing for the same reason.
- Fixed a crash in Chapter 2 after Flurrie blows the leaves off the secret entrance of the Great Tree.
- Fixed crashes in Glitzville after Mario peeks into Grubba's office from the air duct.

### v.1.0.1

- Fixed several crashes instances caused by the renderer running out of rendertargets.

### v.1.0

- Improved widescreen handling for some scenes strictly designed for 4:3.
- Fixed a bug causing a few sporadic lines to show on some textures.
- Fixed a bug causing options menu to get burn in when closing it while in 4:3 mode.
- Severely optimized draw preparation logic: improves framerate by up to 35%.
- Rebalanced CPU cores usage in order to prevent sporadic audio stutterings.
- Fixed a bug causing sporadic texture glitches, especially in menus.
- Increased precompiled shaders cache coverage with new entries.

### v.0.9

- First release.

## Credits

- Maxx for the Livearea assets.
- LLCOOLT and the contributors to the [TTYD decompilation](https://github.com/LLCOOLT/ttyd).
- The beta testers on Vita Nuova who reported gameplay, rendering and performance issues.
