# Mod Options Guide (for `options.json`)

This guide will help you set up custom settings for your mod using a file called `options.json`. These settings show up in the Options menu and can do different things like toggles, sliders, or opening menus.

---

## Where to Put the File

Save your file at:

```
mods/<YourModFolder>/options.json
```

When your mod is active, this file will be used instead of the default one. If you want the normal settings too, copy the default `assets/options.json` and add your stuff.

---

## Example File with Everything

Here’s a full base working `options.json` that shows every type of option and uses multiple categories.

```json
{
    "categories": [
        {
            "name": "Miscellaneous",
            "options": [
                {
                    "name": "Controls",
                    "description": "Adjust the delay for the game audio.",
                    "type": "substate",
                    "path": "ControlsSubState",
                    "platform": "desktop",
                    "scripted": true
                },
                {
                    "name": "Note Offset",
                    "description": "Adjust the delay for the game audio.",
                    "type": "state",
                    "path": "NoteOffsetState",
                    "scripted": true
                },
                {
                    "name": "Reset Options",
                    "description": "Restore Default Settings",
                    "type": "substate",
                    "path": "ResetOptionsSubState",
                    "scripted": true
                }
            ]
        },
        {
            "name": "Graphics",
            "options": [
                {
                    "name": "Low Quality",
                    "description": "If checked, disables some background details, decreases loading times and improves performance.",
                    "variable": "lowQuality",
                    "type": "bool",
                    "initialValue": false
                },
                {
                    "name": "Anti-Aliasing",
                    "description": "If unchecked, disables anti-aliasing, increases performance at the cost of sharper visuals.",
                    "variable": "antialiasing",
                    "type": "bool",
                    "initialValue": true
                },
                {
                    "name": "Shaders",
                    "description": "If unchecked, disables shaders. It's used for some visual effects, and also CPU intensive for weaker PCs.",
                    "variable": "shaders",
                    "type": "bool",
                    "initialValue": true
                },
                {
                    "name": "GPU Caching",
                    "description": "If checked, allows the GPU to be used for caching textures, decreasing RAM usage. Don't turn this on if you have a shitty Graphics Card.",
                    "variable": "cacheOnGPU",
                    "type": "bool",
                    "initialValue": true
                },
                {
                    "name": "Framerate",
                    "description": "Pretty self explanatory, isn't it?",
                    "variable": "framerate",
                    "type": "integer",
                    "min": 30,
                    "max": 240,
                    "change": 1,
                    "initialValue": 60
                }
            ]
        },
        {
            "name": "Visuals and UI",
            "options": [
                {
                    "name": "Note Splash Opacity",
                    "description": "How much transparent should the Note Splashes be.",
                    "variable": "splashAlpha",
                    "type": "integer",
                    "min": 0,
                    "max": 100,
                    "change": 1,
                    "initialValue": 60
                },
                {
                    "name": "Flashing Lights",
                    "description": "Uncheck this if you're sensitive to flashing lights!",
                    "variable": "flashing",
                    "type": "bool",
                    "initialValue": true
                },
                {
                    "name": "Check for Updates",
                    "description": "Turn this on to check for updates when you start the game.",
                    "variable": "checkForUpdates",
                    "type": "bool",
                    "initialValue": true
                },
                {
                    "name": "Discord Rich Presence",
                    "description": "Uncheck this to prevent accidental leaks, it will hide the Application from your \"Playing\" box on Discord.",
                    "variable": "discordRPC",
                    "type": "bool",
                    "initialValue": true
                }
            ]
        },
        {
            "name": "Gameplay",
            "options": [
                {
                    "name": "Downscroll",
                    "description": "If checked, notes go Down instead of Up, simple enough.",
                    "variable": "downScroll",
                    "type": "bool",
                    "initialValue": false
                },
                {
                    "name": "Ghost Tapping",
                    "description": "If checked, you won't get misses from pressing keys while there are no notes able to hit.",
                    "variable": "ghostTapping",
                    "type": "bool",
                    "initialValue": true
                },
                {
                    "name": "Disable Reset Button",
                    "description": "If checked, pressing Reset won't do anything.",
                    "variable": "noReset",
                    "type": "bool",
                    "initialValue": false
                },
                {
                    "name": "Botplay",
                    "description": "If checked, the game will basically play itself (This will not prevent the player from dying and will not save the score).",
                    "variable": "botplay",
                    "type": "bool",
                    "initialValue": false
                },
                {
                    "name": "Practice Mode",
                    "description": "If checked, the game will disable the possibility of dying (This will not save your score).",
                    "variable": "practice",
                    "type": "bool",
                    "initialValue": false
                }
            ]
        }
    ]
}
```

---

## What Each Option Type Needs

### All Option Types Have:

* `name`: The title shown in the menu
* `description`: Text that shows below when you hover/select it
* `type`: The kind of setting
* `platform`: Optional — limits to `desktop` or `mobile`
* `initialValue`: The first value it uses if no save exists

### `bool` (on/off)

```json
{
  "type": "bool",
  "variable": "flashWarning",
  "initialValue": false
}
```

### `integer` (whole number slider)

```json
{
  "type": "integer",
  "variable": "framerate",
  "min": 30,
  "max": 240,
  "change": 1,
  "initialValue": 60
}
```

### `float` (decimal slider)

```json
{
  "type": "float",
  "variable": "noteScale",
  "min": 0.5,
  "max": 1.5,
  "change": 0.05,
  "decimals": 2,
  "initialValue": 1.0
}
```

### `string` (pick from list)

```json
{
  "type": "string",
  "variable": "laneColor",
  "strings": ["Classic", "Pastel", "Contrast"],
  "initialValue": "Classic"
}
```

### `state` / `substate` (open a new menu)

```json
{
  "type": "state",
  "path": "PracticeModeState",
  "scripted": true
}
```

```json
{
  "type": "substate",
  "path": "GraphicsPresetSubState",
  "scripted": false,
  "platform": "desktop"
}
```

* `scripted: true` loads a script file (`.hx` or `.lua`) from your mod folder
* `scripted: false` loads a real Haxe class from the game
* You can also add `stateData` to send info into the state or substate if your script needs it

---

## How to Use Settings in Lua

You can use these in `.lua` or `.hx` mod scripts:

```lua
-- Check the value
local isOn = getCustomSetting("flashWarning", false)

-- Change it
setCustomSetting("flashWarning", true)

-- Save it (optional if not in gameplay)
saveSettings()
```

---

## How to Use Settings in Haxe

```haxe
// Read the value
var value = ClientPrefs.custom.get("flashWarning");

// Change and save
ClientPrefs.custom.set("flashWarning", true);
CoolUtil.save.save();
```

---

## Fixing Common Problems

* Setting doesn’t show? Check if `type` or `platform` is spelled right
* Value resets? You didn’t save it
* Not working? Your code needs to read the value and use it
* Your mod’s file replaces the original one, it doesn’t combine

---

## Wrap-Up

With `options.json`, your mod can:

* Show its own options in the Options menu
* Use sliders, toggles, dropdowns, and menus
* Save and load values automatically
* Change how the game behaves using Lua or Haxe
