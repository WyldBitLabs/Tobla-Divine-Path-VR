# Tobla - Divine Path VR

**[Download ToblaVR 0.1.3 for Windows x64](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)** · [Release notes](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/tag/v0.1.3) · [Deutsch](README.de.md)

A free, unofficial OpenXR mod for [Tobla - Divine Path on Steam](https://store.steampowered.com/app/2717750/Tobla_Divine_Path/). Pick up a cube with your right hand and look around for the next switch. The cube stays where you point. Once you unlock swapping, aim at two blocks in turn to trade their places.

| Both hands in stereo 3D | Carry a cube | Swap two blocks |
|:---:|:---:|:---:|
| [![Both hands in the courtyard](hands.png)](hands.png) | [![Lifting a cube with the right controller](carry.png)](carry.png) | [![Aiming at the second block](swap.png)](swap.png) |

*Public beta · In-game captures from development builds 0.1.1 and 0.1.2 with simulated tracking.*

## Installation

You need the Steam game, Windows x64, Direct3D 11, an active OpenXR runtime and two motion controllers. Tested on the Steam build `15418311` with Quest. The mod uses your regular save.

1. Close the game. In Steam, right-click **Tobla - Divine Path → Manage → Browse local files**.
2. Extract **everything inside [ToblaVR-0.1.3.zip](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/releases/download/v0.1.3/ToblaVR-0.1.3.zip)** into that folder. You should see `winhttp.dll` next to `Tobla - Divine Path.exe`. The loader is included. Avoid overwriting an existing mod loader. GitHub’s *Source code* archives contain the guides and screenshots only.
3. Connect your headset and controllers and click **Play** in Steam. Leave launch options empty. The first launch may take a little longer. To start through Steam from a Windows command prompt, use `start "" "steam://rungameid/2717750"`.

## Controls

Use the left stick and **A** on the menu screen. Once in the level, face forward and click both sticks together to recenter.

| Quest input | Action |
|---|---|
| Left stick / right stick | Walk / turn in steps or smoothly |
| A / B | Jump or confirm / back |
| Right grip or X | Pick up, put down or interact |
| Right trigger | Select the first block, release, then select the second |
| Left grip, then Y | Pause and open VR settings |

Under **Display**, render resolution starts at **100%** of the OpenXR recommendation. Lower it in 5% steps if needed. Adjust hand angles separately from the pointer under **Hands**. Hold **X** in settings to preview the scene.

**F9** switches to desktop or retries VR. To uninstall the plugin, close the game and move `BepInEx\plugins\ToblaVR` out of the game folder. This leaves BepInEx installed.

[Report an issue](https://github.com/WyldBitLabs/Tobla-Divine-Path-VR/issues) with your headset, runtime and level. The full campaign and other headsets still need testing.

Thanks to King-EJ for the Unity VR Mod Kit and Astien for the OpenXR bridge. Free, non-commercial distribution only. Keep the included licenses with the mod.
