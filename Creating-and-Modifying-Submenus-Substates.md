---

# Creating and Modifying Submenus/Substates

ALE Psych lets you create new submenus (substates) or override existing ones without touching the engine source. Substates are used for overlays like pause screens, game over, and transitions.

HScript supports both creation and modification. Lua supports creation only.

---

## HScript

### Creating a Submenu

Add a `.hx` script under `scripts/substates/`. The filename is used as the submenu’s identifier.

Example:

```
mods/modName/scripts/substates/MySubMenu.hx
```

### Modifying a Submenu

To override a built-in submenu:

1. Locate the script in `assets/scripts/substates`.
2. Copy it into your mod’s `scripts/substates/`.
3. Edit the copy. The engine loads your version instead of the default.

Tip: The FPS counter shows the active submenu name for quick reference.

### Accessing a Submenu

Call `CoolUtil.openSubState`:

```haxe
CoolUtil.openSubState(new CustomSubState('ScriptName'));
```

---

## Lua

### Creating a Submenu

Place a `.lua` script under `scripts/substates/`.

Example:

```
mods/modName/scripts/substates/MySubMenu.lua
```

### Modifying a Submenu

Not supported. Base submenus are written in HScript. Use HScript if you need overrides.

### Accessing a Submenu

Call `openSubState`:

```lua
openSubState('funkin.substates.CustomSubState', {'ScriptName'})
```

---

## Developer Notes

* Substates are managed on top of the active state. The parent state is paused until the submenu closes.
* Use `close()` in HScript or `closeSubState()` in Lua to exit back to the parent state.
* Heavy logic inside substates may impact performance, since both the substate and the underlying state update.

---