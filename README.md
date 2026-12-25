<div align="center">

# zVipeer's Dynamic Lighting

**Change every vehicle light in GTA VI while you play, police lights included.**

[**Download**](https://github.com/dsvipeer/zVipeers-Dynamic-Lighting-GTA6/releases/latest) · [Install](#install) · [How to use it](#how-to-use-it) · [Problems](#problems) · [Português](LEIA-ME.md)

![The menu](images/cover.png)

</div>

Too weak headlights by day? Police patterns you don't like? Open the menu, move a slider and see the change on the cars around you right away. Save it and it stays after a restart.

One file, nothing else to install. It replaces no game files.

## What it does

- **All vehicle lights:** 14 kinds, from headlights and brake lights to taxi signs, cabin lights and neon
- **Settings for each:** brightness by day, brightness by night, reach, flare size, flare strength and lamp glow, plus beam width for headlights and extra lamps
- **Ready-made strengths:** Vanilla, Strong, Very strong, Extreme
- **Everything at once:** change all lights together, or only front, rear, signals or police
- **Emergency patterns:** flash style, colours, rhythm and speed for police, ambulance and fire vehicles
- **Lamp by lamp:** set the flash and timing of every single lamp
- **Copy and paste** for lights and for patterns
- **Undo and redo**, go back to what you saved, or everything back to vanilla
- **Keyboard or mouse**, four menu sizes, four colours, and you can move and resize it

## Pictures

| Every setting of one light | All emergency patterns |
|:---:|:---:|
| ![Headlights](images/headlights.png) | ![Patterns](images/patterns.png) |
| **One pattern, live** | **Lamp by lamp** |
| ![One pattern](images/pattern.png) | ![Lamps](images/lamps.png) |
| **All kinds of light** | **Emergency vehicles close by** |
| ![Lights](images/lights.png) | ![Emergency](images/emergency.png) |
| **Save and undo** | **The menu your way** |
| ![Save](images/save.png) | ![Menu settings](images/menu.png) |

## You need

- GTA VI build **1.0.2.1**. On another build the mod does nothing until it is updated.
- The **VODKA** launcher. The mod was made and tested with it. Other launchers that load DLL mods from a `mods` folder may work too.

Single player / offline only.

## Install

1. Close the game.
2. Download the zip from the [latest release](https://github.com/dsvipeer/zVipeers-Dynamic-Lighting-GTA6/releases/latest) and unpack it.
3. Copy its `mods` folder into your launcher's folder and let it merge. `VehicleLights.dll` must end up directly inside `mods`.
4. Check in the launcher's Mods tab that `VehicleLights` is on, then start the game.
5. Once you can walk around, press **Home**.

The first start uses the **Strong** set, so lights are already brighter than in the plain game. For the game's own lights choose **Vanilla** in Ready-made strength and press Enter.

## How to use it

| Key | What it does |
|---|---|
| **Home** | Opens and closes the menu |
| **Up / Down** | Move through the rows |
| **Left / Right** | Change the value |
| **Enter** | Open, use or switch. On a light slider: small steps |
| **Backspace** | Back. On the first page it takes you to the list on the left |
| **Tab** | Mouse on or off. The camera stands still while it is on |

With the mouse on you can click and drag everything, drag the top of the menu to move it and its lower right corner to resize it. A right click goes back.

**Make all lights stronger:** Home › *Ready-made strength* › choose › Enter.

**Change only the headlights:** Lights › Headlights › move the sliders. x1 is the game's own value.

**Change a police car's lights:** stand near it, then Emergency › choose the car › choose a pattern. Switch on *Light it up on this car* to see it while you edit.

**Use your pattern on other vehicles:** on the pattern's page choose *Use it on the closest vehicle* or *Use it on all emergency vehicles*.

**Keep your changes:** Save › *Save*. Until then they last only for this session. *Save by itself* does it for you.

## Good to know

- Police cars share light bars. If you change a pattern, every vehicle that uses it changes too.
- *Light it up on this car* can also start the siren sound.
- On some cars the glass of the lamp keeps its own strength, whatever you set.

## Problems

| | |
|---|---|
| **Home does nothing** | Wait until you can walk around. Then check that `VehicleLights.dll` is directly in `mods` and switched on in the launcher. |
| **Still nothing** | Open `VehicleLights.log`, next to the DLL. It says what went wrong, for example an unknown game build. |
| **Another mod also uses Home** | Switch one of them off. The key can't be changed yet. |
| **I went too far** | Save › *Everything back to vanilla*, Enter twice. |
| **Start from zero** | Close the game and delete `VehicleLights.ini` and `VehicleLights-ui.ini`, next to the DLL. |

Something else? [Open an issue](https://github.com/dsvipeer/zVipeers-Dynamic-Lighting-GTA6/issues) and add your `VehicleLights.log`.

## Remove

Close the game and delete `VehicleLights.dll`, `VehicleLights.ini`, `VehicleLights-ui.ini` and `VehicleLights.log` from `mods`. Your saves are not touched.
