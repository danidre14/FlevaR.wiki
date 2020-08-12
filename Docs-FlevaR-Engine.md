# Flevar Engine

## Property Summary

Property | Description | Details
--: | --- | --:
**state** | An object for storing custom attributes / property values that belongs to the engine. | Cannot be inherited from other flobtives.
**type** | The engine's description type. | **readonly**
**[Key](Docs-Module-Key)** | The engine's Key Module.
**[Meta](Docs-Module-Meta)** | The engine's Meta module. | **readonly**
**[Mouse](Docs-Module-Mouse)** | The engine's Mouse Module.
**[SharedObject](Docs-Module-SharedObject)** | The engine's SharedObject Module.
**[Sound](Docs-Module-Sound)** | The engine's Sound Module.
**[_root](#_root)** | The engine's stage, used to reference stage properties and methods, or flevaclips within the main lifecycle of the application.

## Method Summary

Method | Description
--: | ---
**[addScript()](#addscriptscript)** | Adds a copy of the script specified to the engine's heirarchy.
**[changeState()](#changestatekey-value)** | Modifies the engine's state by creating or replacing the attribute specified.
**createGraphic()** | Create a graphic and add it to engine's library.
**createLoop()** | Creates a loop that executes a specified function or evaluates an expression multiple times, at set time intervals specified in milliseconds.
**createPainting()** | Create a painting and add it to engine's library.
**createPrefab()** | Create a prefab and add it to engine's library.
**createScene()** | Create a scene and add it to engine's library.
**createScript()** | Create a script and add it to engine's library.
**createSound()** | Create a sound and add it to engine's library.
**[createSprite()](#createspritename-props-definition)** | Create a sprite and add it to engine's library.
**createSpriteSheet()** | Create a spritesheet and add it to engine's library.
**createTextField()** | Create a graphic and add it to engine's library.
**createTimeout()** | Calls a function or evaluates an expression after a specified number of milliseconds.
**deleteLoop()** | Deletes existing loop with the speficied id.
**deleteTimeout()** | Prevents function in existing timeout from executing.
**getGraphic()** | Get signature of the graphic specified.
**getPainting()** | Get signature of the painting specified.
**getRawGraphic()** | Gets raw visual of a graphic with the specified name, if it has been loaded. <br /> *Useful when drawing images in paintings.*
**getRawSprite()** | Gets raw visual of a sprite with the specified name, if it has been loaded. <br /> *Useful when drawing images in paintings.*
**getScript()** | Get signature of the script specified.
**getSound()** | Get signature of the sound specified.
**getSprite()** | Get signature of the sprite specified.
**getSpriteSheet()** | Get signature of the spritesheet specified.
**pauseLoop()** | Pauses existing loop with the specified id.
**playLoop()** | Resumes existing loop with the specified id.
**resetScene()** | Requests scene reload. Reloads the active scene.
**setState()** | Merges the prefab's current state with the object specified or evaluated from any functions specified.
**sleep()** | Halts the runtime for the amount of seconds specified.
**start()** | Starts the application runtime with the fps specified.
**stop()** | Stops the application runtime.
**[trace()](#tracevalue)** | Display a value in the output panel.
**useLoader()** | Loads all flobtives and assets specified before engine starts.
**useScene()** | Requests scene change. Unloads active scene and loads specified scene. <br /> Ignored if specified scene is active scene.
**useState()** | Overwrites the prefab's current state with the object specified or evaluated from any functions specified.
**utils()** | Utility functions.

## Properties

### `_root`
The engine's stage, used to reference stage properties and methods, or flevaclips within the main [lifecycle](Docs-Conventions#lifecycle) of the application.

#### Properties

Property | Description | Details
--: | --- | --:
**type** | The stage's description type. | **readonly**
**_color** | The background color of the stage.
**_height** | The vertical dimension of the stage, in pixels. | **readonly**
**_scene** | The current scene being used. | **readonly**
**_width** | The horizontal dimension of the stage, in pixels. | **readonly**
**_xmouse** | The horizontal position / x coordinate of the mouse relative to the coordinates of the stage, in pixels. | Smaller values to the left, larger values to the right. | **readonly**
**_ymouse** | The vertical position / y coordinate of the mouse relative to the coordinates of the stage, in pixels. | Smaller values to the top, larger values to the bottom. | **readonly**
**_xmouseMov** | The horizontal movement of the mouse coordinates, in pixels. | Negative values when moved left, positive values when moved right. | **readonly**
**_ymouseMov** | The vertical movement of the mouse coordinates, in pixels. | Negative values when moved up, positive values when moved down. | **readonly**

#### Methods

Method | Description
--: | ---
**attachPrefab()** | Adds the specified prefab to the stage.
**attachTextField()** | Adds the specified textfield to the stage.
**removePrefab()** | Removes the specified prefab from the stage.
**removeTextField()** | Removes the specified textfield from the stage.

#### Order Priority
- **FlevaClips**
- **Stage Properties**
- **Stage Methods**

#### Example
Assuming `const _root = flevar._root;`:
```js
/* within a script added to engine */
// Attach a prefab to the stage
_root.attachPrefab("my_prefab", { _x: 45, _y: 60, instanceName: "myAttachedClip" });

// Change the stage's color to blue
_root._color = "blue";
```

The `_root` property also provides access to a flevaclip with an instanceName, in absolute terms:

```js
// trace prefab's properties
flevar.trace(_root.myAttachedClip._x);

// > 45

flevar.trace(_root.myAttachedClip._y);

// > 60
```
Due to [order priority](#order-priority), giving flevaclips instanceNames that conflict with stage properties/methods causes the _root accessor to reference the flevaclips instead.
Assuming a flevaclip on stage has `instanceName: "_color"`:
```js
/* within a scene's onload */

// add flevaclip to scene
scene.addPrefab("my_prefab", { _x: 150, instanceName: "_color" });

// attempt changing stage's color to blue
_root._color = "blue"; // <-- silently fails

// trace _color property in _root
flevar.trace(_root._color);

// > [type Prefab]
```

-----


## Methods

### `addScript(script)`
Adds a copy of the specified script to the engine's heirarchy.

#### Parameters
- script
  - Types: `string` | `Script` | `function`
     - `string`: A label to identify the name of a script existing in the engine's library.
     - `Script`: A reference to an existing script in the engine's library.
     - `function`: A custom function to act directly upon the engine.
  - The script is then bound to the engine, and executed in every game loop for the life-cycle of the engine.

#### Example
Assuming the script is originally created:
```js
/* Within flevar's onload */

// create function to turn into script
const myFunction = function() {
    flevar.trace("Hello World!");
}

// create script and add to flevar's library
flevar.createScript("my_script", myFunction);
```

Adding a script by its label:
```js
/* within engine's onload */

// add script to engine from library with label "my_script"
flevar.addScript("my_script");
```

Adding a script by its reference:
```js
/* within engine's onload */

// create a reference of the script
const myScript = flevar.getScript("my_script");
// add script to engine from its reference
flevar.addScript(myScript);
```

Adding a script using a function:
```js
/* within engine's onload */

// add script to engine from function created earlier
flevar.addScript(myFunction);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `changeState(key, value)`
Modifies the engine's state by creating or replacing the attribute specified.

#### Parameters
- key
  - Type: `string`
  - The name of the state attribute being modified.
- value
  - Type: `any`
  - The value of the state attribute being modified.

#### Example
Assuming the state was previously set, and already has attributes:
```js
/* within engine's onload */

// output the attributes of state
flevar.trace(flevar.state);

// > { baz: 3, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to change already existing attribute `baz`:
```js
/* within engine's onload */

// modify `baz` attribute
flevar.changeState("baz", 8);

// output the attributes of state
flevar.trace(flevar.state);

// > { baz: 8, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to create new attribute `hue`:
```js
/* within engine's onload */

// create `hue` attribute
flevar.changeState("hue", "#e44d26");

// output the attributes of state
flevar.trace(flevar.state);

// > { baz: 8, foo: "bar", hue: "#e44d26", plank: "Descendant of tree" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----
### `createSprite(name, props, definition)`
Create a sprite and add it to engine's library.

#### Parameters
- name
  - Type: `string`
  - The name of the sprite being created. Must be unique to other sprite names.
- props
  - Type: `object`
  - Extra options to assist in sprite creation.
  - Values:
    - `_width`:
      - Type: `number`
      - Default: `100`
      - The width to be used for the sprite.
    - `_height`:
      - Type: `number`
      - Default: `100`
      - The height to be used for the sprite.
- definition
  - Types: `Script` | `function` | `Graphic` | `Painting` | `Sprite` | `string`
    - `Script`: A reference to an existing script in the engine's library.
    - `function`: A custom function to act directly upon the Sprite.
    - `Graphic`: A reference to an existing Graphic, or signature of a potential Graphic.
    - `Painting`: A reference to an existing Painting, or signature of a potential Painting.
    - `Sprite`: A reference to an existing Sprite, or signature of a potential Sprite.
    - `string`: A label to identify the name of a sprite existing in the engine's library.
  - Default: ![default_sprite](https://i.imgur.com/rQIk1oe.png)
  - The function, script, or appearance flobtive that is used for the sprite's visuals.
    

#### Notes
- Scripts and functions use canvas' 2D context for the sprite's visuals.
- `(context, {_x, _y, _width, _height})` parameters are passed to Scripts and functions. <br /> `_x` and `_y` parameters are always `0` when defining sprites.
- options parameter is optional, and can be ommitted. <br />`createSprite(name, definition)` also works, instead of sending an empty options object.

#### Example
Create a sprite using function:
```js
/* within engine's onload */

// create sprite
flevar.createSprite("my_sprite", function(ctx, {_x, _y, _width, _height}) {
    // set color to yellow
    ctx.fillStyle = "yellow";

    // fill sprite dimensions as yellow box
    ctx.fillRect(_x, _y, _width, _height);

    // set color to orange
    ctx.fillStyle = "orange";

    // fill sprite center with orange circle
    ctx.fillEllipse(_x + _width / 4, _y + _height / 4, _width / 2, _height / 2);
});
```

Assuming a Script was previously created:
```js
flevar.createScript("black_box_sprite_definition", function(ctx, {_x, _y, _width, _height}) {
    ctx.fillStyle = "black";
    ctx.fillRect(_x, _y, _width, _height);
});
```

Create sprite using Script:
```js
/* within engine's onload */

// create sprite
flevar.createSprite("my_sprite", flevar.getScript("black_box_sprite_definition"));
```

Assuming a Graphic was previously created:
```js
flevar.createGraphic("my_graphic");
```

Create sprite using Graphic:
```js
/* within engine's onload */

// create sprite
flevar.createSprite("my_sprite", flevar.getGraphic("my_graphic"));
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----
### `trace(value)`
Display a value in the output panel.

The `trace` function is a debugging tool used only within the development mode of the FlevaR application; it allows us to check the value of a variable or expression at any point during the application's lifecycle.

#### Parameters
- value
  - Type: `any`
  - The expression to be resolved and then displayed in the output panel.

#### Example
Assuming `const trace = flevar.trace;`:

```js
// output the value of gameName
const gameName = "Bob the Brawler";
trace(gameName);

// > "Bob the Brawler"

// output the x coordinate of an existing flevaclip; say, with value 50
trace(_root.myflevaclip._x);

// > 50

// resolve then output the expression
trace("hello" + " there");

// > "hello there"
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

## \**(Working Draft)*