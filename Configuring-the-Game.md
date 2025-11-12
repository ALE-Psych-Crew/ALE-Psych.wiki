# Configuring the Game – `data.json`

ALE Psych supports runtime configuration via a `data.json` file located in the root of your mod folder:

```
mods/<mod-name>/data.json
```

This file is read at launch and overrides several engine-level defaults. It allows mods to control boot states, UI flow, debug behavior, and window configuration **without modifying the engine source code**.

Keys you don’t define will fall back to their internal defaults. To reduce breakage across engine updates, only define what your mod needs.

----------

## Example File

Path: `mods/<mod-name>/data.json`

```json
{
  "developerMode": true,
  "mobileDebug": false,
  "scriptsHotReloading": true,
  "verbose": true,
  "allowDebugPrint": true,

  "initialState": "TitleState",
  "freeplayState": "FreeplayState",
  "storyMenuState": "StoryMenuState",
  "masterEditorState": "MasterEditorState",
  "mainMenuState": "MainMenuState",

  "pauseSubState": "PauseSubState",
  "gameOverScreen": "GameOverSubState",
  "transition": "FadeTransition",

  "loadDefaultWeeks": true,

  "title": "My ALE Psych Mod",
  "icon": "custom_icon",

  "width": 1280,
  "height": 720,

  "bpm": 120,
  "discordID": "123456789012345678"
}

```

----------

## Supported Keys

### Development and Debug

These options control editor tools, hot-reloading, and debug output.

-   **`developerMode`** `(Bool, default: false)`  
    Enables developer tooling:
    
    -   Enables in-game editors and editor shortcut

    -   Activates hot reload systems
        
    -   Shows debug helpers
        
-   **`mobileDebug`** `(Bool, default: false)`  
    Requires `developerMode = true`.  
    Forces mobile-style touch control logic on desktop, useful for debugging mobile UX.
    
-   **`scriptsHotReloading`** `(Bool, default: false)`  
    Automatically reloads Lua scripts for `ScriptState` and `CustomState` when modified.  
    Applies only during dev mode, desktop only. Increases CPU/memory usage during runtime.
    
-   **`verbose`** `(Bool, default: false)`  
    Enables extra internal logs — useful for engine-level debugging, not recommended for release builds.
    
-   **`allowDebugPrint`** `(Bool, default: true)`  
    Forwards log output to the in-game **Debug Print** plugin window, if present.
    

----------

### Menu Flow

Controls which state classes the engine uses for menus and flow transitions. Useful for full-conversion mods or custom UI logic.

-   **`initialState`** `(String, default: "TitleState")`  
    The entry point when the game boots.  
    Can be set to a custom class that extends `MusicBeatState`.
    
-   **`freeplayState`** `(String, default: "FreeplayState")`  
    Destination state after a Freeplay song ends or when navigating to Freeplay from a menu.
    
-   **`storyMenuState`** `(String, default: "StoryMenuState")`  
    Destination state after a Story song ends or when navigating to Story Mode.
    
-   **`masterEditorState`** `(String, default: "MasterEditorState")`  
    State that handles editor UI flow, this is used when exiting from tools like the Chart Editor.
    
-   **`mainMenuState`** `(String, default: "MainMenuState")`  
    state for navigation (e.g., returning from options or freeplay).
    
-   **`loadDefaultWeeks`** `(Bool, default: true)`  
    If true, vanilla Story and Freeplay weeks are included alongside your mod's content.  
    Set to false for total conversion mods.
    

----------

### Substates

These are used for in-game flow, pausing, transitions, and game over behavior.

-   **`pauseSubState`** `(String, default: "PauseSubState")`  
    Substate shown when pausing during gameplay. Can be swapped for a custom one.
    
-   **`gameOverScreen`** `(String, default: "GameOverSubState")`  
    Substate triggered when the player fails a song.
    
-   **`transition`** `(String, default: "FadeTransition")`  
    Transition substate used during state switches (e.g., loading a new menu).  
    Must inherit from `MusicBeatSubstate`.
    

----------

### Window and Presentation

These settings control how the window is rendered and identified at runtime.

-   **`title`** `(String, default: "Friday Night Funkin': ALE Psych")`  
    Text shown in the OS window title bar.
    
-   **`icon`** `(String, default: "appIcon")`  
    Name of the icon image used for the window.  
    File **must** be a `.png`, placed in the mod root (e.g., `custom_icon.png`).  
    Do **not** include the extension in the config.
    
-   **`width`** `(Int, default: project setting)`  
    Window and render width, in pixels.
    
-   **`height`** `(Int, default: project setting)`  
    Window and render height, in pixels.
    
-   **`bpm`** `(Float, default: 102.0)`  
    Default BPM for the game’s metronome before a song overrides it.  
    Used by menus and any time-based systems outside of songs

    

----------

### Integration

-   **`discordID`** `(String, default: "1309982575368077416")`  
    Discord Rich Presence Application ID.  
    Determines what shows in Discord’s "Now Playing" status.
    
