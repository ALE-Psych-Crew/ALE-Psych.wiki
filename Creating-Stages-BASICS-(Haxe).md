# Adding Stages (Basics)

Stages in ALE Psych with Hscript/Haxe are defined by **two files**:

* A `.json` file for positions, zoom, and camera.
* A `.hx` file for visuals and custom logic.

Both files must go inside your mod’s `stages` folder:

```
mods/
└─ YourMod/
   └─ stages/
      ├─ StageName.json
      └─ StageName.hx
```

This guide covers only the **basics**.

---

## JSON Setup

The JSON file defines where characters spawn and how the camera behaves.

```json
{
  "directory": "",
  "defaultZoom": 0.75,
  "stageUI": "",
  "boyfriend": [770, 100],
  "girlfriend": [400, 130],
  "opponent": [100, 100],
  "hide_girlfriend": false,
  "camera_boyfriend": [0, 0],
  "camera_opponent": [0, 0],
  "camera_girlfriend": [0, 0],
  "camera_speed": 1
}
```

### Key Fields

* **defaultZoom** → camera zoom level.
* **boyfriend / girlfriend / opponent** → character positions.
* **camera\_character** → offsets for each character’s camera.
* **hide\_girlfriend** → `true` removes GF from the stage.
* **camera\_speed** → how quickly the camera moves.

---

## Haxe Setup

The `.hx` file is where you add visuals. These can be either:

* **Picture graphics** (static images)
* **Animated sprites** (atlases with multiple frames)

---

### Picture Graphics (Static Images)

Use this for single `.png` backgrounds, walls, or props.

```haxe
var myImage = new FlxSprite(0, 10);
myImage.loadGraphic(Paths.image('stages/StageName/MyImage'));
myImage.antialiasing = ClientPrefs.data.antialiasing;
myImage.scrollFactor.set(0.99, 0.99);
addBehindGF(myImage);
```

**Notes**

* `MyImage` = the name of your `.png` file.
* `scrollFactor` controls parallax (lower = slower).
* `addBehindGF` draws behind characters. Use `add` to draw in front.

---

### Animated Sprites (Atlases)

Use this when you need animations (e.g., moving props, enemies, effects).
You’ll need a `.png` and an `.xml` (exported atlas).

```haxe
//Put this in the begging of the whole file
var mySprite:FlxSprite;
```

```haxe
var mySprite = new FlxSprite(-600, 850);
mySprite.frames = Paths.getAtlas('stages/StageName/MySheet');
mySprite.animation.addByPrefix('idle', 'ANIMNAME IN XML HERE', 24, false);
mySprite.animation.play('idle', true);
mySprite.scrollFactor.set(1.7, 1.5);
mySprite.antialiasing = ClientPrefs.data.antialiasing;
add(mySprite);

function onBeatHit(b:Int)
{
    if (b % 2 == 0)
        mySprite.animation.play('idle', true);
}
```

**Notes**

* `MySheet` = the name of your spritesheet.
* `ANIMNAME IN XML HERE` = the animation name inside the spritesheet.
* `onBeatHit` = replays the animation every 2 beats (optional).

---

### Full Example.Hx

Example of a Stage With A Image and A Spritesheet with a Anim that Repeats Every 2 Beats

```haxe
import flixel.FlxSprite;

var mySprite:FlxSprite; // animated sprite declared at top (global)

function onCreate()
{
    // --- Picture graphic (static PNG) ---
    var myImage = new FlxSprite(0, 10);
    myImage.loadGraphic(Paths.image('stages/StageName/MyImage')); // <--- MyImage.png
    myImage.antialiasing = ClientPrefs.data.antialiasing;
    myImage.scrollFactor.set(0.99, 0.99); // parallax
    addBehindGF(myImage); // draw behind characters

    // --- Animated sprite (atlas PNG + XML) ---
    mySprite = new FlxSprite(-600, 850);
    mySprite.frames = Paths.getAtlas('stages/StageName/MySheet'); // <--- MySheet.png + MySheet.xml
    mySprite.animation.addByPrefix('idle', 'IdleAnim', 24, false); // <--- 'IdleAnim' = anim name in XML
    mySprite.animation.play('idle', true);
    mySprite.scrollFactor.set(1.7, 1.5);
    mySprite.antialiasing = ClientPrefs.data.antialiasing;
    add(mySprite); // draw in front of characters if layering requires
}

function onBeatHit(b:Int)
{
    // Re-trigger the short idle every 2 beats
    if (b % 2 == 0)
        mySprite.animation.play('idle', true);
}
```
---

## Summary

* **.json** → positions, zoom, camera.
* **.hx** → visuals (images and animations).
* Use **picture graphics** for single images.
* Use **animated sprites** for atlases.
* Names like `MyImage`, `MySheet`, `IdleAnim` are **placeholders**. Replace with your own.

---