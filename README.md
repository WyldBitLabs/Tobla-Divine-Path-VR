# Tobla - Divine Path VR

Free, unofficial OpenXR mod for [Tobla - Divine Path on Steam](https://store.steampowered.com/app/2717750/Tobla_Divine_Path/) · Public beta **0.1.3** · [Deutsch](README.de.md)

**[Download the Windows x64 ZIP](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)** · [Release notes](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/tag/v0.1.3) · [Installation](#installation) · [Controls](#controls) · [VR settings](#vr-settings) · [Report an issue](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/issues)

Tobla is a quiet, beautifully designed first-person puzzle game. In VR, you can hold a cube over a switch with your right hand and turn to see which part of the puzzle changes. Keep your hand still and the cube stays put, even while you look around.

| Both hands in view | Carry a cube | Swap two blocks |
|:---:|:---:|:---:|
| [![Both hands and forearms in the courtyard](hands.png)](hands.png) | [![A cube held in front of the right hand](carry.png)](carry.png) | [![Aiming at the second block](swap.png)](swap.png) |

*In-game captures from builds 0.1.1 and 0.1.2 with simulated tracking. Select an image to enlarge it.*

## What you can do in VR

- **Look and lean in 6DoF.** The game renders a separate view for each eye in stereo 3D. Lean around a block to see what’s behind it or peer down over the edge of a platform.
- **See both hands and forearms.** Each hand follows its own motion controller. The right hand keeps Tobla’s animations. The left uses a mirrored version of the game’s hand model with relaxed fingers. You can hide it and keep using all left-controller buttons.
- **Carry a cube with your right hand.** Point at it and tap the right grip once. Lift your hand, lower it or point to one side to position the cube. Tap again to let go. Tobla still handles collisions, so a wall can stop the cube.
- **Swap two blocks at a distance.** Once you unlock swapping, aim at the first block, pull the right trigger and release. Point at the second block and pull again. The beam starts at your right hand, so you can watch the destination while you aim.
- **Play at your own pace.** Choose snap or smooth turns, slow down walking and adjust the scale of the world. The main and pause menus sit on a virtual screen. The in-game HUD and subtitles are visible in VR.

## Installation

You need your own Steam copy of Tobla, Windows x64, Direct3D 11, an active OpenXR runtime and two motion controllers. The mod targets Steam build `15418311`. On Quest, one option is Virtual Desktop with VDXR.

1. Close Tobla. In your Steam Library, right-click **Tobla - Divine Path → Manage → Browse local files**. The folder may still be called `A Divine Guide To Puzzle Solving`.
2. Download **[ToblaVR-0.1.3.zip](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)**. GitHub’s automatic *Source code* archives contain the guides and images only.
3. Extract everything inside the ZIP directly into the game folder. You should see `winhttp.dll` and the `BepInEx` folder beside `Tobla - Divine Path.exe`. The loader is included. If another mod loader is already installed, avoid overwriting its files.
4. Connect your headset and controllers, then click **Play** in Steam. No special launch options are needed. The first launch takes a little longer while BepInEx prepares the game. Keep the game window in focus.

You can continue your regular save. To start through Steam from a Windows command prompt, use `start "" "steam://rungameid/2717750"`.

## Controls

These are the Quest controls with Tobla’s default gamepad bindings. Use the **left stick** and **A** on the main menu. Release the sticks and buttons briefly as the level loads, then face forward and **click both sticks together** to center your view and hands.

| Input | Action |
| --- | --- |
| Left stick | Walk relative to your view or move through menus |
| Right stick left / right | Turn in 30° steps by default, or turn smoothly |
| A / B | Jump or confirm / go back |
| Right controller | Aim and move the cube you’re carrying |
| Right grip or X | Pick up, put down or activate a switch |
| Right trigger | Select the two blocks in turn, or click a VR setting |
| Left grip | Pause or resume |
| Y while paused | Open VR settings |
| Both stick clicks together | Recenter |

The **right hand** handles all cube interactions. The left hand is visual only. If a tutorial shows an Xbox **X** prompt, either **X** or the **right grip** will work.

## VR settings

In a level, press **left grip → Y**, or point at **VR Settings** in the lower right of the pause menu and pull the right trigger. Use that trigger to select a tab and press **−** or **+**. The panel follows the game language and appears in German or English.

**Hold X** to see the scene with your changes or **hold Y** to preview the menu screen. Release to return to the same tab. **B** takes you back to pause, then **left grip** resumes play. Changes save automatically. **Defaults** asks for confirmation and resets only the VR options.

| Tab | Options and ranges |
| --- | --- |
| **Display** | **Render resolution** 40–110% in 5-point steps. **Image effects** start on and **Shadows** start off. Adjust **Eye height** from −60 to +60 cm and **World scale** from 60 to 160%. |
| **Movement** | Set **Turning** to Snap or Smooth. **Snap angle** ranges from 10° to 90° (default 30°). **Turn speed** ranges from 30 to 240°/s (default 90°/s). **Walk speed** ranges from 40 to 100%. |
| **View** | Adjust **Menu size** (65–130%) and **Menu distance** (130–260 cm, default 190 cm). **Camera setback** moves the viewpoint back by 0–60 cm. **HUD size** scales the in-game display from 60 to 125%. |
| **Pointer** | Choose a **Pointer color** (gold, white, cyan, pink or green), **Pointer width** (1–9 mm) and **Pointer pitch** (−45° to +75°). Switch off **Aim guide** to hide the guide during play and keep the menu pointer. |
| **Hands** | Set **Hand size** (55–110%), **Forearm width** (80–190%), **Hand pitch** (−50° to +50°) and **Wrist rotation** (−120° to +120°). **Left hand** toggles the model on the left. |

**For a sharper or smoother picture**, start at the default **100%** of the recommended OpenXR resolution per eye. If motion stutters, try 95%, then 90%. Adjust **World scale** separately if objects feel too large or small.

### Make the hands match your grip

Hold both controllers comfortably, thumbs up and palms facing each other. Open **Hands** and hold **X** to check the pose in the scene.

1. If your palms look too flat, adjust **Wrist rotation**. Both wrists turn in mirror directions. Use **Hand pitch** to raise or lower the fingertips. Each press changes the angle by 5°.
2. If the hands look right but the beam points too high or low, change **Pointer → Pointer pitch**. This keeps the hand pose you just set.
3. If the arms look too thin, increase **Forearm width** without changing **Hand size**. The defaults are **135%** for the forearms and **80%** for the hands.

[<img src="hand-settings.png" alt="The German Hands tab with controls for hand size, forearm width, pitch, rotation and the left hand" width="520">](hand-settings.png)

*The German Hands tab in build 0.1.1, with hand size set to 90% for this example.*

## Troubleshooting and desktop play

| What you see | What to try |
| --- | --- |
| The menu is in the headset but the world is flat | Menus use a virtual screen. Enter a level to see stereo 3D. **F4** toggles the flat preview. |
| Your hands or view are off center | Look forward and click both sticks, press **F8** or choose **Recenter view** in VR settings. |
| Input stops after switching windows | Return focus to Tobla and release the controls briefly. Check controller tracking if a hand disappears. |
| The image is upside down | **F2** flips the menu screen vertically. **F3** flips the entire output. Press once and check the result. |
| The headset stays blank | Check the active OpenXR runtime and headset connection. **F9** switches to desktop or retries VR. Check `BepInEx\LogOutput.log` if startup fails. |

To start on the monitor by default, close Tobla and set `Enabled = false` under `[Start]` in `BepInEx\config\at.wyldbitlabs.toblavr.cfg`. To remove the VR plugin, move `BepInEx\plugins\ToblaVR` out of the game folder while the game is closed. This leaves BepInEx and other plugins in place.

## Beta notes and feedback

Tested on Quest during development. In-game tests with simulated tracking covered movement, carrying and swapping blocks, subtitles, pause and VR settings. A fresh 0.1.3 installation started at 100% and returned to 100% after resetting the options. A full playthrough and other headsets still need testing.

Elbows are estimated from your head and controller positions. Crossing your arms or bending your wrists sharply can cause overlap. The game also reported a tutorial error when an automated test closed it during the tutorial.

[Report an issue](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/issues) with your headset, OpenXR runtime, game build, level and steps to reproduce it. Please remove personal information from any log excerpts.

## Credits

Tobla - Divine Path is by Nementic Games. Thanks to King-EJ for the [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) and to Astien for the OpenXR bridge. The package includes [BepInEx](https://github.com/BepInEx/BepInEx) 6, HarmonyX, Il2CppInterop and Unity Doorstop. Please keep the included licenses with the mod. The OpenXR bridge may only be distributed free of charge for non-commercial use.
