# Modifying Options

ALE Psych supports custom options through an `options.json` file. This system works like `data.json`, but is more complex because it defines both categories and option types.

The file must be placed in the root of your mod. The engine merges your options into the Options menu at runtime.

---

## File Structure

Top-level object requires a `categories` array. Each category can:

* Define a list of options (`options`)
* Link to a state (`stateData.state`)
* Link to a substate (`stateData.subState`)

```json
{
  "categories": []
}
```

---

## Categories

### Normal Category

A category that contains options.

```json
{
  "name": "My Category",
  "options": []
}
```

### Category Linking to a State

Opens a new state when selected.

```json
{
  "name": "My State",
  "stateData": {   
    "state": "funkin.states.OptionsState",
    "script": false
  }
}
```

### Category Linking to a Substate

Opens a substate overlay when selected.

```json
{
  "name": "My SubState",
  "stateData": {
    "subState": "funkin.substates.ControlsSubState",
    "script": false
  }
}
```

### Category Fields

* **name** `(String)` – Category label.
* **options** `(Array)` – List of options.
* **stateData** `(Object)` – Defines a state or substate target.
* **state** `(String)` – Fully qualified state name.
* **subState** `(String)` – Fully qualified substate name.
* **script** `(Bool)` – Whether the target is script-based.

---

## Options

Each option is defined inside a category’s `options` array. The option type controls how it’s displayed and stored.

### Bool Option

```json
{
  "name": "My Bool",
  "description": "Bool type option",
  "variable": "boolOption",
  "type": "bool",
  "initialValue": false
}
```

### Float Option

```json
{
  "name": "My Float",
  "description": "Float type option",
  "variable": "floatOption",
  "type": "float",
  "initialValue": 0,
  "min": 0,
  "max": 1,
  "change": 0.1,
  "decimals": 2
}
```

### Integer Option

```json
{
  "name": "My Integer",
  "description": "Integer type option",
  "variable": "integerOption",
  "type": "integer",
  "initialValue": 0,
  "min": 0,
  "max": 10,
  "change": 2
}
```

### String Option

```json
{
  "name": "My String",
  "description": "String type option",
  "variable": "stringOption",
  "type": "string",
  "initialValue": "Option 0",
  "strings": [
    "Option 0",
    "Option 1",
    "Option 2"
  ]
}
```

### Option Fields

* **name** `(String)` – Display name in the menu.
* **description** `(String)` – Tooltip description.
* **variable** `(String)` – Key stored in `ClientPrefs.custom`.
* **type** `(String)` – One of `"bool"`, `"float"`, `"integer"`, `"string"`.
* **initialValue** – Default value.
* **min / max** `(Float|Int)` – Range for floats and integers.
* **change** `(Float|Int)` – Step size when adjusting values.
* **decimals** `(Int)` – Number of decimal places (floats only).
* **strings** `(Array<String>)` – Available options (strings only).

---

## Example File

```json
{
  "categories": [
    {
      "stateData": {
        "subState": "funkin.substates.ControlsSubState",
        "script": false
      },
      "name": "Controls"
    },
    {
      "stateData": {
        "state": "game.states.NoteOffsetState",
        "script": false
      },
      "name": "Delay and Combo"
    },
    {
      "options": [
        {
          "variable": "lowQuality",
          "description": "Disables background details for performance.",
          "initialValue": false,
          "type": "bool",
          "name": "Low Quality"
        },
        {
          "variable": "framerate",
          "description": "Target FPS",
          "initialValue": 60,
          "min": 30,
          "max": 240,
          "change": 1,
          "type": "integer",
          "name": "Framerate"
        }
      ],
      "name": "Graphics"
    },
    {
      "options": [
        {
          "variable": "pauseMusic",
          "description": "Select background music while paused.",
          "initialValue": "Tea Time",
          "strings": ["None", "Breakfast", "Tea Time"],
          "type": "string",
          "name": "Pause Music"
        },
        {
          "variable": "discordRPC",
          "description": "Show Discord Rich Presence status.",
          "initialValue": true,
          "type": "bool",
          "name": "Discord Rich Presence"
        }
      ],
      "name": "Visuals and UI"
    },
    {
      "options": [
        {
          "variable": "downScroll",
          "description": "Notes scroll down instead of up.",
          "initialValue": false,
          "type": "bool",
          "name": "Downscroll"
        },
        {
          "variable": "ghostTapping",
          "description": "Pressing empty keys doesn’t cause misses.",
          "initialValue": true,
          "type": "bool",
          "name": "Ghost Tapping"
        }
      ],
      "name": "Gameplay"
    }
  ]
}
```

---

## Developer Notes

* All custom option variables are stored under `ClientPrefs.custom`.
* Be careful with naming. Avoid collisions with engine defaults.
* Float and integer ranges should be kept reasonable to avoid breaking UI rendering.
* String arrays should be short and user-friendly.
