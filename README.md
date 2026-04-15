# GoPro MOD

`GoPro MOD` adds a first-person observation mode for a selected NPC or mutant in `S.T.A.L.K.E.R. Anomaly 1.5.3 + Modded Exes`.

During gameplay, you can aim at a living target, press the hotkey, and switch to a camera attached to the selected bone on that target. Press the hotkey again to exit the mode and return control to the player.

## What the mod does

- Switches the camera to the POV of the selected NPC or mutant.
- Hides the player HUD and weapon while observing.
- Keeps the player safe during observation and temporarily removes them from normal AI combat targeting.
- Can keep the player following the observed target so it does not get lost during streaming or level transitions.
- Supports `Death cam`: a short POV view from the dead unit after it dies.
- Supports `Death auto switch`: automatic switching to the next target after the observed unit dies.
- Provides a popup tuning window that can be opened directly during observation.

## Requirements

- `S.T.A.L.K.E.R. Anomaly 1.5.3`
- `Modded Exes`
- `Anomaly Mod Configuration Menu (MCM)`

## Basic usage

1. Aim at a living NPC or mutant.
2. Press the POV toggle key.
3. Press the same key again to leave observation mode.

Default controls:
- `G` — enable or disable POV
- `H` — open the popup tuner during active observation
- `Left Alt` — hold for free mouse look
- `Left / Right` — switch between members of the current squad
- `Up / Down` — switch between squads on the current level

The popup cannot be opened unless observation is currently active.

## MCM configuration

The main settings are available in `MCM -> GoPro MOD`.

Key options:
- `Enable Mod` — global on/off switch for the mod.
- `Toggle Key` — hotkey for entering and leaving POV mode.
- `UI Toggle Key` — open the popup tuner during observation.
- `Free Look Key` — hold key for free look.
- `Follow Actor` — keep the player near the observed target.
- `Hide Target Head In POV` — hide the target's head if the camera is attached to a head or eye bone.
- `Death cam` — show a short camera view from the dead target.
- `Death auto switch` — automatically find a new target after the current one dies.
- `Death auto switch mode`:
  - `auto` — priority: squad member first, then the nearest suitable target
  - `killer` — switch to the killer of the current target first

Camera settings:
- `POV FOV`
- `Camera Update Rate`
- `EMA Smoothness`
- `Lag Compensation`
- `Camera Bone`
- `Roll Offset`
- `Viewport Near`
- `Forward / Up / Right Offset`

## Popup tuner

While observation is active, you can open a popup tuning window.

It is meant for quick calibration without leaving the game for MCM:
- choose the camera bone
- adjust `FOV`
- adjust smoothing and lag compensation
- adjust position and rotation offsets
- enable or disable observation-related options

Changes made in the popup are applied immediately while you are already viewing through the selected target.

## Notes

- The mod is designed for living targets. The main use case is NPCs and mutants. Some mutants may have invalid bones, which can result in incorrect camera placement.
- Different models may require different camera bones and different offsets.
- If the target moves to another level, the mod will try to handle the transition correctly when actor follow is enabled.
- For best results, first choose the correct bone, then fine-tune offsets and smoothing.
