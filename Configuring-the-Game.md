Got it. Here’s a developer-oriented rewrite. Focus is on precision, usage context, and technical notes:

---

# Configuring the Game

ALE Psych supports runtime configuration through a `data.json` file located in the root of your mod. This file overrides defaults in the Engine without requiring code changes.

If a key is missing, the Engine falls back to its hardcoded default. Always specify only the keys you need.

Future releases may expand supported keys. Keep your configuration minimal to avoid breakage.

## Variables in `data.json`

### Development and Debug

* **developerMode** `(Bool, default = false)`
  Enables developer features:

  * Editor menus
  * Hot reload system
  * Debug variables (see below)

* **mobileDebug** `(Bool, default = false)`
  Only applies if `developerMode` is true.
  Forces `CoolVars.mobileControls = true` on desktop. On mobile builds this is always true.

* **scriptsHotReloading** `(Bool, default = false)`
  Requires `developerMode = true`.
  Monitors menu scripts and reloads them on change. Desktop only. Expect higher CPU and memory usage.

### Menu Flow

* **initialState** `(String, default = "TitleState")`
  Entry point menu when the game launches.

* **freeplayState** `(String, default = "FreeplayState")`
  Destination after a song ends outside of story mode.

* **storyMenuState** `(String, default = "StoryMenuState")`
  Destination after a song ends in story mode.

* **masterEditorMenu** `(String, default = "MasterEditorMenu")`
  Menu invoked when selecting Editors from Main Menu.

* **mainMenuState** `(String, default = "MainMenuState")`
  Common fallback when exiting other menus.

* **loadDefaultWeeks** `(Bool, default = true)`
  Controls whether base game weeks are registered in Freeplay and Story Mode.

### Substates

* **pauseSubState** `(String, default = "PauseSubState")`
  Substate loaded when pausing during gameplay.

* **gameOverScreen** `(String, default = "GameOverSubState")`
  Substate loaded when failing a song.

* **transition** `(String, default = "FadeTransition")`
  Transition handler when switching menus through `CoolUtil.switchState`.

### Window and Presentation

* **title** `(String, default = "Friday Night Funkin': ALE Psych")`
  Window caption.

* **icon** `(String, default = "appIcon")`
  Window icon. Must exist as `appIcon.png` in the game root.

* **width** `(Int, default = 1280)`
  Window width in pixels.

* **height** `(Int, default = 720)`
  Window height in pixels.

* **bpm** `(Float, default = 102.0)`
  Tick rate for menu timing. Menus sync to this BPM.

### Integration

* **discordID** `(String, default = "1309982575368077416")`
  Discord Rich Presence Application ID. Used in the “Playing” status.

## Example File

Path: `mods/modName/data.json`

```json
{
  "developerMode": true,
  "scriptsHotReloading": true,

  "initialState": "TitleState",
  "freeplayState": "FreeplayState",
  "storyMenuState": "StoryMenuState",
  "masterEditorMenu": "MasterEditorMenu",
  "mainMenuState": "MainMenuState",

  "pauseSubState": "PauseSubState",
  "gameOverScreen": "GameOverSubState",
  "transition": "FadeTransition",

  "title": "Custom Mod",
  "icon": "appIcon",

  "width": 1920,
  "height": 1080,

  "bpm": 120,

  "discordID": "123456789012345678"
}
```

---

Do you want me to also add **implementation notes** (e.g. which Haxe classes read these values and how they are applied at runtime)?
