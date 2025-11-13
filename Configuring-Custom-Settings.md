# Configuring Custom Settings

The Engine lets mods define their own persistent settings using `settings.json`. These options appear in the Settings menu, save automatically, and can be used in both Lua and Haxe scripts.

This guide shows how to create new settings, customize existing ones, and access them at runtime – all from the mods folder.

---

## File Locations

* `mods/<your-mod>/options.json` – Defines what appears in the Settings menu

---

## Creating New Settings

To define a new setting, create or edit this file:

```
mods/<your-mod>/options.json
```

Each setting is an object with fields like `name`, `description`, `type`, and `variable`.

### Example: Add a toggle

```json
{
  "name": "Flash Warning",
  "description": "Turn off screen flashes and bright effects.",
  "type": "bool",
  "variable": "flashWarning",
  "initialValue": false
}
```

Once this is added, the setting will appear in the Settings menu and save to disk.

The setting’s value is stored in `ClientPrefs.custom.flashWarning` (Haxe) or accessed via `getCustomSetting("flashWarning")` in Lua.

---

## Supported Setting Types

The engine supports the following types:

* `bool` – on/off toggle
* `integer` – slider with step
* `number` – decimal slider
* `string` – dropdown menu with options
* `state` – opens a custom menu state
* `substate` – opens a scripted substate

Extra fields depend on type. For example, sliders need `min`, `max`, and `change`; string pickers need a `strings` array.

Check the base `assets/options.json` for working examples.

---

## Editing Existing Settings

You can override any built-in setting (like `downScroll` or `ghostTapping`) by using the same `variable` name.

Your mod's definition will replace how it appears in the Settings menu, but still control the original engine behavior.

### Example: Rename `downScroll`

```json
{
  "name": "Note Direction",
  "description": "If enabled, notes fall downward instead of rising.",
  "type": "bool",
  "variable": "downScroll",
  "initialValue": false
}
```

This still maps to `ClientPrefs.data.downScroll` and works the same, you're just changing how it’s shown.

---

## Using Settings in Lua

Use these helpers in your mod scripts:

```lua
-- Read a custom setting
local enabled = getCustomSetting("flashWarning", false)

-- Change it
setCustomSetting("flashWarning", true)

-- Save it (optional unless done mid-game)
saveSettings()
```

The second argument of `getCustomSetting` is a fallback if the setting doesn't exist yet.

---

## Using Settings in Haxe

From your custom Haxe scripts:

```haxe
// Read a setting
var value = ClientPrefs.custom.get("flashWarning");

// Change and save
ClientPrefs.custom.set("flashWarning", true);
CoolUtil.save.save();
```

This works in any modded state, script, or gameplay logic — no engine edit required.

---

## Example: Create and Use a Slider

Step 1: Define the setting in your mod’s `assets/options.json`

```json
{
  "name": "Judgment Opacity",
  "description": "Controls how transparent combo popups should be.",
  "type": "integer",
  "variable": "judgementOpacity",
  "min": 0,
  "max": 100,
  "change": 5,
  "initialValue": 100
}
```

Step 2: Use the value in a Lua script

```lua
function onUpdatePost()
    local alpha = getCustomSetting("judgementOpacity", 100) / 100
    setProperty("comboHUD.alpha", alpha)
end
```

Step 3: Or use it in a Haxe script

```haxe
var opacity = Std.int(ClientPrefs.custom.get("judgementOpacity") ?? 100);
comboGroup.alpha = opacity / 100.0;
```

The engine saves this setting automatically after it's changed in the menu.

---

## Tips and Troubleshooting

* If your setting doesn't show up, check for typos in `type`, `variable`, or missing fields like `min` and `max`.
* If you change a setting in script and want it to persist immediately, call `saveSettings()` (Lua) or `CoolUtil.save.save()` (Haxe).
* Different mods use separate `settings.json` files automatically, based on their folder or `modID` in `data.json`.
* Avoid naming conflicts by choosing unique `variable` names for custom settings.

---

## Summary

You can use the mods folder to:

* Add new settings that appear in the Settings menu
* Override built-in ones without changing engine code
* Store persistent values that survive restarts
* Use those values in both Lua and Haxe
* Save and load everything per-mod