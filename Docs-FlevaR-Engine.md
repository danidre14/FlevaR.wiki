# Flevar Engine

## Config Props
Prop | Description | Type | Default
--: | --- | --- | ---
**_height** | The vertical dimension of the application, in pixels | `number` | `500`
**_width** | The horizontal dimension of the application, in pixels | `number` | `600`
**fps** | The application's fps. | `number` | `30`
**graphicPath** | The default location for graphics. | `string` | `"assets"`
**graphicType** | The default type for graphics. | `string` | `"png"`
**name** | The application's name. | `string` | `"flevar_application"`
**soundPath** | The default location for sounds. | `string` | `"assets"`
**soundType** | The default type for sounds. | `string` | `"mp3"`
**useEditor** | A value that indicates whether or not to use a helper tool that assists in app testing, such as showing bounds. | `boolean` | `false`
**useLoader** | A value that indicates whether the assets are preloaded or not. | `boolean` | `true`
~~**useFlevaScript**~~ | ~~A value that indicates whether the application is run with JavaScript (`false`), or FlevaScript (`true`).~~ <br/> *Disabled* | ~~`boolean`~~ | ~~`false`~~

## Property Summary

Property | Description | Details
--: | --- | --:
**state** | An object for storing custom attributes / property values that belongs to the engine. | Cannot be inherited from other flobtives.
**type** | The engine's description type. | `readonly`
**[Key](Docs-Module-Key)** | The engine's Key Module.
**[Meta](Docs-Module-Meta)** | The engine's Meta module. | `readonly`
**[Mouse](Docs-Module-Mouse)** | The engine's Mouse Module.
**[VCam](Docs-Module-VCam)** | The engine's VCam Module.
**[SharedObject](Docs-Module-SharedObject)** | The engine's SharedObject Module.
**[Sound](Docs-Module-Sound)** | The engine's Sound Module.
**[_root](#_root)** | The engine's stage, used to reference stage properties and methods, or flevaclips within the main lifecycle of the application.

## Method Summary

Method | Description
--: | ---
**[addScript()](#addscriptscript)** | Adds a copy of the script specified to the engine's heirarchy.
**callScript()** | Executes a specified script.
**[changeState()](#changestatekey-value)** | Modifies the engine's state by creating or replacing the attribute specified.
**[createGraphic()](#creategraphic)** | Create a graphic and add it to the engine's library.
**[createLoop()](#createloop)** | Creates a loop that executes a specified scription or evaluates an expression multiple times, at set time intervals specified in milliseconds.
**[createPainting()](#createpaintingname-formula)** | Create a painting and add it to the engine's library.
**[createPrefab()](#createprefab)** | Create a prefab and add it to the engine's library.
**[createScene()](#createscenename-onload)** | Create a scene and add it to the engine's library.
**[createScript()](#createscriptname-scription)** | Create a script and add it to the engine's library.
**[createSound()](#createsound)** | Create a sound clip and add it to the engine's library.
**[createSprite()](#createspritename-props-definition)** | Create a sprite and add it to the engine's library.
**[createSpriteSheet()](#createspritesheetname-config-definitions)** | Create a spritesheet and add it to the engine's library.
**[createTextfield()](#createtextfield)** | Create a textfield and add it to the engine's library.
**[createTimeout()](#createtimeoutscription-milliseconds-args)** | Calls a scription or evaluates an expression after a specified number of milliseconds.
**[deleteLoop()](#deleteloopid)** | Deletes existing loop with the speficied id.
**[deleteTimeout()](#deletetimeoutid)** | Prevents scription in existing timeout from executing.
**getGraphic()** | Get signature of the graphic specified.
**getPainting()** | Get signature of the painting specified.
**getRawGraphic()** | Gets raw visual of a graphic with the specified name, if it has been loaded. <br /> *Useful when drawing images in paintings.*
**getRawSprite()** | Gets raw visual of a sprite with the specified name, if it has been loaded. <br /> *Useful when drawing images in paintings.*
**getScript()** | Get signature of the script specified.
**getSound()** | Get signature of the sound specified.
**getSprite()** | Get signature of the sprite specified.
**getSpriteSheet()** | Get signature of the spritesheet specified.
**pauseLoop()** | Pauses an existing loop with the specified id.
**playLoop()** | Resumes an existing loop with the specified id.
**[resetScene()](#resetscene)** | Reloads the current active scene.
**[setState()](#setstatestate)** | Merges the prefab's current state with the object specified or evaluated from any functions specified.
**sleep()** | Halts the runtime for the amount of seconds specified.
**[trace()](#tracevalue)** | Display a value in the output panel.
**[useScene()](#usescenename)** | Unloads the current active scene and loads the specified scene. <br /> *Ignored if specified scene is already the current active scene.*
**[useState()](#usestatestate)** | Overwrites the prefab's current state with the object specified or evaluated from any functions specified.
**utils()** | Utility functions.

## Properties

### `_root`
The engine's stage, used to reference stage properties and methods, or flevaclips within the main [lifecycle](Docs-Conventions#lifecycle) of the application.

#### Properties

Property | Description | Details
--: | --- | --:
**type** | The stage's description type. | `readonly`
**_color** | The background color of the stage.
**_height** | The vertical dimension of the stage, in pixels. | `readonly`
**_scene** | The current scene being used. | `readonly`
**_width** | The horizontal dimension of the stage, in pixels. | `readonly`
**_xmouse** | The horizontal position / x coordinate of the mouse relative to the coordinates of the stage, in pixels. <br /> *Smaller values to the left, larger values to the right.* | `readonly`
**_ymouse** | The vertical position / y coordinate of the mouse relative to the coordinates of the stage, in pixels. <br /> *Smaller values to the top, larger values to the bottom.* | `readonly`

#### Methods

Method | Description
--: | ---
**[attachPrefab()](#attachprefab)** | Adds a copy of the prefab flevaclip specified to the stage's heirarchy.
**[attachTextfield()](#attachtextfield)** | Adds a copy of the textfield specified to the stage's heirarchy.
**[removePrefab()](#removeprefabattachedname)** | Removes the prefab flevaclip specified by the attachedName from the stage.
**[removeTextfield()](#removetextfieldattachedname)** | Removes the specified textfield from the stage.

#### Order Priority
- **FlevaClips**
- **Stage Properties**
- **Stage Methods**

#### Example
Assuming `const _root = flevar._root;`:
```js
/* Within a script added to engine */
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
/* Within a scene's onload */

// add flevaclip to scene
scene.addPrefab("my_prefab", { _x: 150, instanceName: "_color" });

// attempt changing stage's color to blue
_root._color = "blue"; // <-- silently fails

// trace _color property in _root
flevar.trace(_root._color);

// > [type Prefab]
```

<div align="right"><a href="#root"><i>go to _root</i></a></div>

-----

#### _root Methods

### `attachPrefab()`
Adds a copy of the [prefab](docs-flobtive-prefabs) flevaclip specified to the stage's heirarchy.

#### Usages
- `attachPrefab(name, props, onload)`
- `attachPrefab(name, props)`
- `attachPrefab(name, onload)`
- `attachPrefab(name)`
- `attachPrefab(props, onload)`
- `attachPrefab(props)`
- `attachPrefab(onload)`

#### Parameters
- name
  - Types: `string` | `array`
    `string`: A label to identify the name of a prefab existing in the engine's library.
    `array`: A list of labels to identify the names of prefabs existing in the engine's library.
  The prefab(s) by which to inherit properties from, when added to stage.
- props
  - Type: `object`
  - Default prefab properties.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **attachedName** | The prefab's attached name. | `string`
    **instanceName** | The prefab's reference name. | `string`
    **_alpha** | The prefab's alpha transparency value. | `number` | `1`
    **_anchorX** | The prefab's horizontal axis. | `number` | `0`
    **_anchorY** | The prefab's vertical axis. | `number` | `0`
    **_height** | The prefab's vertical dimension. | `number` | `100`
    **_rotation** | The prefab's rotation. | `number` | `0`
    **_visible** | The prefab's visibility. | `boolean` | `true`
    **_width** | The prefab's horizontal dimension. | `number` | `100`
    **_x** | The prefab's horizontal position. | `number` | `0`
    **_y** | The prefab's vertical position. | `number` | `0`
  - > For more information, see [Prefab Properties](docs-flobtive-prefabs#properties)
- onload
  - Types: `function` | `Script`
    - `function`: The onload function which is called when the prefab is loaded.
    - `Script`: The script reference which is called when the prefab is loaded.
  - > The `function` or `Script` returned is used as the prefab's `onunload`.

#### Notes
- Props are merged by the order written. i.e. Props declared earlier are overwritten by props declared later.
- Props are merged by the order inherited. i.e. Props inherited from prefabs earlier are overwritten by similar props inherited from prefabs later.
- Prefab onloads are called in the order defined and inherited. i.e. Onloads inherited earlier are called before onloads inherited later; Onloads written earlier are called before onloads inherited later.
- Attached prefabs persist throughout the [lifecycle](docs-conventions#lifecycle) of the application, until explicitly removed.
- Attaching a prefab with an `attachedName` already assigned to another flevaclip causes the old flevaclip's attached reference to be overwritten. i.e. It can no longer be removed, since it can no longer be detected.
- Onloads on attached prefabs are called right away.
- Onunloads on attached prefabs are called when the prefab is removed.
- Additional parameters passed as [scriptions](Docs-Conventions#scription) are also stored as additional prefab onloads.

#### Example
Adding a random prefab to the stage:
```js
/* Within engine's onload */
_root.attachPrefab({ _x: 50 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace(prefab._x);
  flevar.trace(prefab._y);
  flevar.trace(prefab._width);
  flevar.trace(prefab._height);
});

/* Output when engine loads */
// > "Hello World"
// > 50
// > 0
// > 100
// > 100
```

Assuming a prefab is already in the engine's library called `"myPrefab"`:
```js
/* Within engine's onload */
flevar.createPrefab("myPrefab", { _x : 40, _y: 20, _width: 300 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace("Hello World");
})
```

Adding a prefab to the engine, inheriting from `myPrefab` in the library:
```js
/* Within engine's onload */
_root.attachPrefab("myPrefab", { _x: 50, attachedName: "myAttachedPrefab" }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace(prefab._x);
  flevar.trace(prefab._y);
  flevar.trace(prefab._width);
  flevar.trace(prefab._height);
});

/* Output when engine loads */
// > "Hello World"
// > 50
// > 20
// > 300
// > 100
```

Assuming another prefab is already in the engine's library called `"myPrefab2"`:
```js
/* Within engine's onload */
flevar.createPrefab("myPrefab2", { _height: 250 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace("My 1st onload");
}, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace("My 2nd onload");
})
```

Adding a prefab to the engine, inheriting multiple prefabs from the library:
```js
/* Within engine's onload */
_root.attachPrefab(["myPrefab", "myPrefab2", "myPrefab"], { _width: 50 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace(prefab._x);
  flevar.trace(prefab._y);
  flevar.trace(prefab._width);
  flevar.trace(prefab._height);
});

/* Output when engine loads */
// > "Hello World"
// > "My 1st onload"
// > "My 2nd onload"
// > "Hello World"
// > 40
// > 20
// > 50
// > 250
```

<div align="right"><a href="#methods"><i>go to top</i></a></div>

-----

### `attachTextfield()`
Adds a copy of the [textfield](docs-flobtive-textfields) flevaclip specified to the stage's heirarchy.

#### Usages
- `attachTextfield(name, props, onload)`
- `attachTextfield(name, props)`
- `attachTextfield(name, onload)`
- `attachTextfield(name)`
- `attachTextfield(props, onload)`
- `attachTextfield(props)`
- `attachTextfield(onload)`

#### Parameters
- name
  - Types: `string` | `array`
    `string`: A label to identify the name of a textfield existing in the engine's library.
    `array`: A list of labels to identify the names of textfields existing in the engine's library.
  The textfield(s) by which to inherit properties from, when added to stage.
- props
  - Type: `object`
  - Default textfield properties.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **attachedName** | The textfield's attached name. | `string`
    **instanceName** | The textfield's reference name. | `string`
    **_alpha** | The textfield's alpha transparency value. | `number` | `1`
    **_anchorX** | The textfield's horizontal axis. | `number` | `0`
    **_anchorY** | The textfield's vertical axis. | `number` | `0`
    **_backgroundColor** | The textfield's background color. | `string` | **dynamic:** `"none"` <br/> **input:** `"white"` <br/> **password:** `"white"`
    **_borderColor** | The textfield's border color. | `string` | **dynamic:** `"none"` <br/> **input:** `"green"` <br/> **password:** `"green"`
    **_fontColor** | The textfield's text color. | `string` | `"black"`
    **_fontFamily** | The textfield's font family. <br/> *Property not inherited by the password text type.* | `"string"` | **dynamic:** `"Arial, Sans-Serif"` <br/> **input:** `"Arial, Sans-Serif"` <br/> **password:** `"monospace"`
    **_fontSize** | The textfield's font size, in pixels. <br /> `Min: 8 \| Max: 80` | `number` | `20`
    **_height** | The vertical dimension of the textfield, in pixels.  <br /> `Min: 1` | `number` | `20`
    **_lineHeight** | The textfield's height of a line. | <br/> *Property not inherited by the password text type.* | `number` | `_fontSize`
    **_multiline** | The textfield's multiline text config type. <br/> `true \| false` <br/> *Only set once upon textfield creation* | `boolean` | `true`
    **_padding** | The textfield's padding value. | `number` | `0`
    **_rotation** | The textfield's rotation. | `number` | `0`
    **_text** | The textfield's text content. | `string` | `""`
    **_textAlign** | The textfield's horizontal alignment of text. | `string` | `"left"`
    **_type** | The textfield's text type. <br/> `"dynamic" \| "input" \| "password"` <br/> *Only set once upon textfield creation.* | `string` | `"dynamic"`
    **_visible** | The textfield's visibility. | `boolean` | `true`
    **_width** | The horizontal dimension of the textfield, in pixels.  <br /> `Min: 1` | `number` | `100`
    **_wordWrap** | The textfield's wordwrap property. <br/> *Property not inherited by the password text type.* <br/> *Property only inherited by the multiline text config type.* | `boolean` | `true`
    **_x** | The textfield's horizontal position. | `number` | `0`
    **_y** | The textfield's vertical position. | `number` | `0`
  - > For more information, see [Textfield Properties](docs-flobtive-textfields#properties)
- onload
  - Types: `function` | `Script`
    - `function`: The onload function which is called when the textfield is loaded.
    - `Script`: The script reference which is called when the textfield is loaded.
  - > The `function` or `Script` returned is used as the textfield's `onunload`.

#### Notes
- Props are merged by the order written. i.e. Props declared earlier are overwritten by props declared later.
- Props are merged by the order inherited. i.e. Props inherited from textfields earlier are overwritten by similar props inherited from textfields later.
- Textfield onloads are called in the order defined and inherited. i.e. Onloads inherited earlier are called before onloads inherited later; Onloads written earlier are called before onloads inherited later.
- Attached textfields persist throughout the [lifecycle](docs-conventions#lifecycle) of the application, until explicitly removed.
- Attaching a textfield with an `attachedName` already assigned to another flevaclip causes the old flevaclip's attached reference to be overwritten. i.e. It can no longer be removed, since it can no longer be detected.
- Onloads on attached textfields are called right away.
- Onunloads on attached textfields are called when the textfield is removed.
- Additional parameters passed as [scriptions](Docs-Conventions#scription) are also stored as additional textfield onloads.

#### Example
Adding a random textfield to the stage:
```js
/* Within engine's onload */
_root.attachTextfield({ _x: 50 }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace(textfield._x);
  flevar.trace(textfield._y);
  flevar.trace(textfield._width);
  flevar.trace(textfield._height);
  flevar.trace(textfield._text);
});

/* Output when engine loads */
// > "Hello World"
// > 50
// > 0
// > 100
// > 100
// > ""
```

Assuming a textfield is already in the engine's library called `"myTextfield"`:
```js
/* Within engine's onload */
flevar.createTextfield("myTextfield", { _x : 40, _y: 20, _width: 300, _text: "Nice initial text" }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace("Hello World");
})
```

Adding a textfield to the engine, inheriting from `myTextfield` in the library:
```js
/* Within engine's onload */
_root.attachTextfield("myTextfield", { _x: 50, attachedName: "myAttachedTextfield" }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace(textfield._x);
  flevar.trace(textfield._y);
  flevar.trace(textfield._width);
  flevar.trace(textfield._height);
  flevar.trace(textfield._text);
});

/* Output when engine loads */
// > "Hello World"
// > 50
// > 20
// > 300
// > 100
// > "Nice initial text"
```

Assuming another textfield is already in the engine's library called `"myTextfield2"`:
```js
/* Within engine's onload */
flevar.createTextfield("myTextfield2", { _height: 250 }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace("My 1st onload");
}, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace("My 2nd onload");
})
```

Adding a textfield to the engine, inheriting multiple textfields from the library:
```js
/* Within engine's onload */
_root.attachTextfield(["myTextfield", "myTextfield2", "myTextfield"], { _width: 50, _text: "My altered text" }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace(textfield._x);
  flevar.trace(textfield._y);
  flevar.trace(textfield._width);
  flevar.trace(textfield._height);
  flevar.trace(textfield._text);
});

/* Output when engine loads */
// > "Hello World"
// > "My 1st onload"
// > "My 2nd onload"
// > "Hello World"
// > 40
// > 20
// > 50
// > 250
// > "My altered text"
```

<div align="right"><a href="#methods"><i>go to top</i></a></div>

-----

### `removePrefab(attachedName)`
Removes the prefab flevaclip specified by the attachedName from the stage.

#### Parameters
- attachedName
  - Type: `string`
  - A label to identify the attached prefab existing in the stage's heirarchy.

#### Example
```js
_root.removePrefab("myAttachedPrefab");
```

<div align="right"><a href="#methods"><i>go to top</i></a></div>

-----

### `removeTextfield(attachedName)`
Removes the textfield flevaclip specified by the attachedName from the stage.

#### Parameters
- attachedName
  - Type: `string`
  - A label to identify the attached textfield existing in the stage's heirarchy.

#### Example
```js
_root.removeTextfield("myAttachedTextfield");
```

<div align="right"><a href="#methods"><i>go to top</i></a></div>

-----

## Engine Methods

### `addScript(script)`
Adds a copy of the specified script to the engine's heirarchy.

#### Parameters
- script
  - Types: `string` | `Script` | `function`
     - `string`: A label to identify the name of a script existing in the engine's library.
     - `Script`: A reference to an existing Script in the engine's library.
     - `function`: A custom function to act directly upon the engine.
  - The script is then bound to the engine, and executed in every game loop for the life-cycle of the engine.

#### Example
Assuming the script is originally created:
```js
/* Within engine's onload */

// create function to turn into script
const myFunction = function() {
    flevar.trace("Hello World!");
}

// create script and add to flevar's library
flevar.createScript("my_script", myFunction);
```

Adding a script by its label:
```js
/* Within engine's onload */

// add script to engine from library with label "my_script"
flevar.addScript("my_script");
```

Adding a script by its reference:
```js
/* Within engine's onload */

// create a reference of the script
const myScript = flevar.getScript("my_script");
// add script to engine from its reference
flevar.addScript(myScript);
```

Adding a script using a function:
```js
/* Within engine's onload */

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
/* Within engine's onload */

// output the attributes of state
flevar.trace(flevar.state);

// > { baz: 3, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to change already existing attribute `baz`:
```js
/* Within engine's onload */

// modify `baz` attribute
flevar.changeState("baz", 8);

// output the attributes of state
flevar.trace(flevar.state);

// > { baz: 8, foo: "bar", plank: "Descendant of tree" }
```

Modifying the state to create new attribute `hue`:
```js
/* Within engine's onload */

// create `hue` attribute
flevar.changeState("hue", "#e44d26");

// output the attributes of state
flevar.trace(flevar.state);

// > { baz: 8, foo: "bar", hue: "#e44d26", plank: "Descendant of tree" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createGraphic()`
Create a graphic and add it to the engine's library.

#### Usages
- `createGraphic(name, config)`
- `createGraphic(name)`

#### Parameters
- name
  - Type: `string`
  The name of the graphic being created. Must be unique to other graphic names.
- config
  - Type: `object`
  - Graphic configurations.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **_path** | The image's directory location. | `string` | `"assets"`
    **_type** | The image's extension/type. | `string` | `"png"`
    **_name** | The image's directory name. | `string` | `name`
    **_src** | The image's full directory string. | `string` | `_path + "/" + name + "." + _type`

#### Notes
- By default, `FlevaR` looks for graphics in an `assets` folder, in the same directory path as the main `html` file.
- If the `config` object is ommitted, the graphic is found using the string generated by `_src`.
- If the `_src` property is included in the config, other config properties are ignored.
- If the name of the image is different from the name of the graphic, send the image's name with the config's `_name` property.
- Supported image types include: `jpg`, `jpeg`, `png`, `svg`, `cur`, `bmp`, `ico`, `webp`
- Only the first frame from `gif`s is used as the graphic.
- Images from other websites will only work if the remote server sets the following header appropriately: <br /> `Access-Control-Allow-Origin "*"` <br /><br /> If the information is foreign to you, [click here](https://developer.mozilla.org/en-US/docs/Web/HTML/CORS_enabled_image), or [click here](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/crossorigin) for more information.

#### Examples
Assuming `const createGraphic = flevar.createGraphic;`.

Create a graphic, using a `png` image called `myGraphic` from an `assets` folder in the same directory as the `html` file:
```js
/* Within engine's onload */

createGraphic("myGraphic", { _name: "myGraphic", _type: "png", _path: "assets" }); // <- either 

createGraphic("myGraphic"); // <- or
```
> Note: The `config` object can be ommited, since the default source string generated would already be the defaults.

Create a graphic, using a `jpg` image called `kitten` from an `images` folder in the same directory as the `html` file:
```js
/* Within engine's onload */

createGraphic("myGraphic", { _name: "kitten", _type: "jpg", _path: "images" });
```

Create a graphic, using an free image from another website/url:
```js
/* Within engine's onload */

createGraphic("myGraphic", { _src: "https://i.imgur.com/rQIk1oe.png" });
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createLoop()`
Creates a loop that executes a specified [scription](Docs-Conventions#scription) or evaluates an expression multiple times, at set time intervals specified in milliseconds.

#### Usages
- `createLoop(scription, milliseconds, ...args)`
- `createLoop(scription, options, ...args)`

#### Parameters
- scription
  - Types: `function` | `Script`
    - `function`: The function to be executed every interval.
    - `Script`: A reference to an existing Script in the engine's library, to be executed every interval.
- milliseconds
  - Type: `number`
  - The intervals (in milliseconds) on how often to execute the code. <br /> *If the value is less than 10, the value 10 is used.*
  - Default: `1000`
- options
  - Type: `object`
  - Additional loop options.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **ms** | The intervals (in milliseconds) on how often to execute the code. <br /> *If the value is less than 10, the value 10 is used.* | `number` | `1000`
    **loops** | The amount of times to execute the code. <br /> *If the value is 0, the loop runs until deleted.* | `number` | `0`
    **startNow** | A value that indicates whether the loop starts immediately, or after the milliseconds declared. | `boolean` | `false`
    **skipOlds** | A value that indicates whether the loops queue up if executed asynchronously, or if they are skipped | `boolean` | `false`
- args
  - Optional
  - Additional parameters to pass to the scription.

#### Returns
- Type: `string`
  - A string representing the `ID` value of the loop that is set. <br /> *Use this value with the [deleteLoop()](#deleteloopid) method to cancel the loop.*

#### Example
Assuming `const createLoop = flevar.createLoop;`

Using a plain function:
```js
// create plain "Hello world!" function
const myFunction = function() {
  trace("Hello world!");
}

// call function every 3 seconds
createLoop(myFunction, 3000);

/* Output expected */
// > "Hello world!"
// > "Hello world!"
// > "Hello world!"
// > "Hello world!"
// ...
```

Assuming Script exists within engine's library:
```js
flevar.createScript("myScript", function() {
  trace("Hello world!");
});
```

Using an existing Script:
```js
// call "Hello world!" script 5 times, every 2 seconds.
createLoop(flevar.getScript("myScript"), { ms: 2000, loops: 5 });

/* Output expected */
// > "Hello world!"
// > "Hello world!"
// > "Hello world!"
// > "Hello world!"
// > "Hello world!"
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createPainting(name, formula)`
Create a painting and add it to the engine's library.

#### Parameters
- name
  - Type: `string`
  The name of the painting being created. Must be unique to other painting names.
- formula
  - Types: `function` | `Script`
    - `function`: The painting function which is used as the appearance.
    - `Script`: The script reference which is used as the appearance.

#### Notes
- Paintings are formulas of what the inherited flobtive's appearance may look like.
- Canvas [context2d](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) is used for rendering, so its methods are available for the painting.
- The painting's [scription](Docs-Conventions#scription) receives canvas [context2d](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) as its first parameter (`ctx`), and the dimension properties of the inherited flobtive, as well as a copy of the particular flobtive's state as its second parameter  (`{ _x, _y, _width, _height, state }`).
- Canvas [context2d](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) is also bound to the painting's scription. i.e. The `this` property refers to the [context2d](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) in non-arrow functions.

#### Example
Assuming `const createPainting = flevar.createPainting;`.

Create a painting formula to draw a red box:
```js
/* Within engine's onload */

createPainting("myPainting", function(ctx, props) {
  const { _x, _y, _width, _height } = props;

  // change fill color to red
  ctx.fillStyle = "red";

  // draw red box with dimensions
  ctx.fillRect(_x, _y, _width, _height);
});
```
> Note: As noticed, `_x, _y, _width, _height` obtain the values of `props._x, props._y, props._width, props._height` respectfully. <br /><br /> If the syntax is foreign to you, take a look at [object descructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring).

Assuming a graphic has been created, called `"myGraphic"`:

Create a painting formula that either draws a red box, or `myGraphic`, based on a value in state:
```js
/* Within engine's onload */

createPainting("myPainting", function(ctx, { _x, _y, _width, _height, state }) {
  if(state.foo === "value") {
    // draw graphic using dimensions
    ctx.drawImage(flevar.getRawGraphic("myGraphic"), _x, _y, _width, _height);
  } else {
    // change fill color to red
    ctx.fillStyle = "red";

    // draw red box with dimensions
    ctx.fillRect(_x, _y, _width, _height);
  }
});
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createPrefab()`
Create a [prefab](docs-flobtive-prefabs) and add it to the engine's library.

#### Usages
- `createPrefab(name, props, onload)`
- `createPrefab(name, props)`
- `createPrefab(name, onload)`

#### Parameters
- name
  - Type: `string`
  The name of the prefab being created. Must be unique to other flevaclip names.
- props
  - Type: `object`
  - Default prefab properties.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **_alpha** | The prefab's alpha transparency value. | `number` | `1`
    **_anchorX** | The prefab's horizontal axis. | `number` | `0`
    **_anchorY** | The prefab's vertical axis. | `number` | `0`
    **_height** | The prefab's vertical dimension. | `number` | `100`
    **_rotation** | The prefab's rotation. | `number` | `0`
    **_visible** | The prefab's visibility. | `boolean` | `true`
    **_width** | The prefab's horizontal dimension. | `number` | `100`
    **_x** | The prefab's horizontal position. | `number` | `0`
    **_y** | The prefab's vertical position. | `number` | `0`
  - > For more information, see [Prefab Properties](docs-flobtive-prefabs#properties)
- onload
  - Types: `function` | `Script`
    - `function`: The onload function which is called when the prefab is loaded.
    - `Script`: The script reference which is called when the prefab is loaded.
  - > The `function` or `Script` returned is used as the prefab's `onunload`.

#### Notes
- Additional parameters passed as [scriptions](Docs-Conventions#scription) are also stored as additional prefab onloads.

#### Example
Assuming `const createPrefab = flevar.createPrefab;`.

Create a prefab with two onloads, to be used in scenes later:
```js
/* Within engine's onload */
createPrefab("myPrefab", { _x: 50 }, function onload(prefab) {
  /* Within prefab's onload */

  flevar.trace(prefab._x);
  flevar.trace(prefab._y);
  flevar.trace(prefab._width);
  flevar.trace(prefab._height);
}, function onload2(prefab) {
  /* Within prefab's onload */

  flevar.trace("Hello World!");
});

/* Output if the prefab loads */
// > 50
// > 0
// > 100
// > 100
// > "Hello World!"
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createScene(name, onload)`
 Create a scene and add it to the engine's library.

#### Parameters
- name
  - Type: `string`
  The name of the scene being created. Must be unique to other scene names.
- onload
  - Types: `function` | `Script`
    - `function`: The onload function which is called when the scene is loaded.
    - `Script`: The script reference which is called when the scene is loaded.
  - > The `function` or `Script` returned is used as the scene's `onunload`.

#### Example
Assuming `const createScene = flevar.createScene;`, and a prefab called `"myPrefab"` exists in the engine's library.

Create scene and give it an onload [scription](Docs-Conventions#scription):
```js
/* Within engine's onload */
createScene("myScene", function onload(scene) {
  flevar.trace("myScene has been loaded");

  // add a prefab that will also be loaded when the scene loads
  scene.addPrefab("myPrefab");
})
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createScript(name, scription)`
Create a script and add it to the engine's library.

#### Parameters
- name
  - Type: `string`
  The name of the script being created. Must be unique to other script names.
- scription
  - Type: `function` | `Script`
    - `function`: The function that will be added as a Script.
    - `Script`: A reference to an existing script that will be added as a Script.

#### Example
Assuming `const createScript = flevar.createScript;` and a function exists:
```js
const myFunction = function() {
  trace("Hello world!");
}
```

Create Script using `myFunction`:
```js
/* Within engine's onload */
createScript("myScript", myFunction);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createSound()`
Create a sound clip and add it to the engine's library.

#### Usages
- `createSound(name, config)`
- `createSound(name)`

#### Parameters
- name
  - Type: `string`
  The name of the sound clip being created. Must be unique to other sound names.
- config
  - Type: `object`
  - Sound configurations.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **_path** | The audio clip's directory location. | `string` | `"assets"`
    **_type** | The audio clip's format/extension/type. | `string` | `"mp3"`
    **_name** | The audio clip's directory name. | `string` | `name`
    **_src** | The audio clip's full directory string. | `string` | `_path + "/" + name + "." + _type`
    **_volume** | The audio clip's default volume. | `number` | `100`
    **_loop** | The audio clip's loop property. | `boolean` | `false`

#### Notes
- By default, `FlevaR` looks for audio clips in an `assets` folder, in the same directory path as the main `html` file.
- If the `config` object is ommitted, the audio clip is found using the string generated by `_src`.
- If the `_src` property is included in the config, other config properties are ignored.
- If the name of the audio clip is different from the intended name of the sound clip, send the audio clip's name with the config's `_name` property.
- Supported audio types include: `mp3`, `wav`, `ogg`.

#### Examples
Assuming `const createSound = flevar.createSound;`.

Create a sound clip, using an `mp3` audio clip called `mySound` from an `assets` folder in the same directory as the `html` file:
```js
/* Within engine's onload */

createSound("mySound", { _name: "mySound", _type: "mp3", _path: "assets" }); // <- either 

createSound("mySound"); // <- or
```
> Note: The `config` object can be ommited, since the default source string generated would already be the defaults.

Create a sound clip, using a `wav` audio clip called `meow_sfx` from an `audios` folder in the same directory as the `html` file:
```js
/* Within engine's onload */

createSound("mySound", { _name: "meow_sfx", _type: "wav", _path: "audios" });
```

Create a sound clip, using an free image from another website/url:
```js
/* Within engine's onload */

createSound("mySound", { _src: "https://a.fakeaudiourl.com/rQIk1oe.mp3" });
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createSpriteSheet(name, config, [...definitions])`
Create a spritesheet and add it to the engine's library.

#### Parameters
- name
  - Type: `string`
  - The name of the spritesheet being created. Must be unique to other spritesheet names.
- config
  - Type: `object`
  - Extra options to assist in spritesheet creation.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **_height** | The master height to be used for the spritesheet. | `number` | `100`
    **_width** | The master width to be used for the spritesheet. | `number` | `100`
    **cut** | A value that indicates whether the appearances per definition are cut and distributed into individual spritesheet frames, or simply clipped once it exceeds the master `_width` property. | `boolean` | `false`
    **props** | An array that holds extra options for each individual appearance definition. | `array` | `[ ]`

#### Definition
Each individual element in the `definitions` array. Holds one or more appearance definition that will be added to the spritesheet's frame sequence.

- Types: `Script` | `function` | `Graphic` | `Painting` | `Sprite` | `SpriteSheet` | `string`
  - `Script`: A reference to an existing script in the engine's library.
  - `function`: A custom function to act directly upon the Sprite.
  - `Graphic`: A reference to an existing Graphic, or signature of a potential Graphic.
  - `Painting`: A reference to an existing Painting, or signature of a potential Painting.
  - `Sprite`: A reference to an existing Sprite, or signature of a potential Sprite.
  - `SpriteSheet`: A reference to an existing SpriteSheet, or signature of a potential SpriteSheet.
  - `string`: A label to identify the name of a spritesheet existing in the engine's library.
- Default: ![default_sprite](https://i.imgur.com/rQIk1oe.png)
- The function, script, or appearance flobtive that is used for the spritesheet's visuals.

#### Prop
Each individual element in the `props` array.

> The properties in each prop element affects the definition of that corresponding element number. ach element in the array holds an object with the properties, each corresponding to that relative definition. <br/><br/> *Appearances in the 3rd definition element are affected by the properties in the 3rd prop element.*


- Type: `object`
  - Extra options to assist in spritesheet creation.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **_height** | The height to be used for that individual definition. <br/><br/> *If value is greater than the spritesheet's master height, any exceeding visual is clipped.* | `number` | Spritesheet's master `_height` property.
    **_width** | The width to be used for that individual definition. <br/><br/> *If value is greater than the spritesheet's master height, either multiple frames are created (`cut: true`) or any exceeding visuals clipped (`cut: false`).* | `number` | Spritesheet's master `_width` property.
    **cut** | A value that indicates whether that individual definition is cut and distributed into individual spritesheet frames, or simply clipped once it exceeds the master `_width` property. | `boolean` | Spritesheet's default `cut` property.


#### Notes
- If only using 1 definition, that definition can be passed outside of the expected array for the `definitions` parameter.
- If only using 1 definition, that prop object can be passed outside the expected array for the `props` property in the `config` parameter.
- Scripts and functions use canvas' 2D context for the spritesheet's individual visuals.
- `(context, {_x, _y, _width, _height})` parameters are passed to Scripts and functions. <br /> `_x` and `_y` parameters are always `0` when defining spritesheets' individual frames.
- options parameter is optional, and can be ommitted. <br />`createSprite(name, definition)` also works, instead of sending an empty options object.

#### Example
Assuming a 64x32 Graphic was previously created with a 2 frame sequence, each in size 32x32.
```js
flevar.createGraphic("my_graphic_sequence");
```

Create spritesheet using Graphic, splitting it into 2 sequential frames:
```js
/* Within engine's onload */

// create spritesheet
flevar.createSpriteSheet("my_spritesheet", { _width: 32, _height: 32, cut: true, props: [ { _width: 64, _height: 32, cut: true } ] }, [ flevar.getGraphic("my_graphic_sequence") ]);

// or 
flevar.createSpriteSheet("my_spritesheet", { _width: 32, _height: 32, cut: true, props: { _width: 64, _height: 32, cut: true } }, flevar.getGraphic("my_graphic_sequence"));

// or 
flevar.createSpriteSheet("my_spritesheet", { _width: 32, _height: 32, cut: true, props: { _width: 64 } }, flevar.getGraphic("my_graphic_sequence"));
```

Assuming a 40x32 Sprite also exists, of which only the first 20x16 pixels is desired to be added to the spritesheet sequence, and stretched to fit the 32x32 spritesheet size. This is then followed by a 320x32 Graphic strip needing to be cut into 10 32x32 sequences.
```js
flevar.createGraphic("my_40x32_graphic");
flevar.createSprite("my_40x32_sprite", flevar.getGraphic("my_40x32_graphic"));

flevar.createGraphic("my_320x32_graphic");
```

Create spritesheet using the previously created Graphics and Sprites, following each Graphic's desired case:
```js
/* Within engine's onload */

// create spritesheet
flevar.createSpriteSheet("my_spritesheet", { _width: 32, _height: 32, cut: true, props: [ { _width: 64 }, { _width: 64, _height: 64, cut: false }, { _width: 320 } ] }, [ flevar.getGraphic("my_graphic_sequence"), flevar.getSprite("my_40x32_sprite"), flevar.getGraphic("my_320x32_graphic") ]);

// or, for distinguishability
flevar.createSpriteSheet("my_spritesheet", 
  { 
    _width: 32, 
    _height: 32,
    cut: true, 
    props: [ 
      { _width: 64 }, 
      { _width: 64, _height: 64, cut: false }, 
      { _width: 320 } 
    ] 
  },
  [ 
    flevar.getGraphic("my_graphic_sequence"), 
    flevar.getSprite("my_40x32_sprite"), 
    flevar.getGraphic("my_320x32_graphic")
  ]
);
```
> Note: For the second props, element, the width and height is 64, and cut is false. This causes the 40x32 sprite to be stretched such that only the first 20 pixels in width, and 16 pixels in height, would span that frame, and the remaining excess clipped.


<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createSprite(name, props, definition)`
Create a sprite and add it to the engine's library.

#### Parameters
- name
  - Type: `string`
  - The name of the sprite being created. Must be unique to other sprite names.
- props
  - Type: `object`
  - Extra options to assist in sprite creation.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **_height** | The height to be used for the sprite. | `number` | `100`
    **_width** | The width to be used for the sprite. | `number` | `100`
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
/* Within engine's onload */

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
/* Within engine's onload */

// create sprite
flevar.createSprite("my_sprite", flevar.getScript("black_box_sprite_definition"));
```

Assuming a Graphic was previously created:
```js
flevar.createGraphic("my_graphic");
```

Create sprite using Graphic:
```js
/* Within engine's onload */

// create sprite
flevar.createSprite("my_sprite", flevar.getGraphic("my_graphic"));
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createTextfield()`
Create a [textfield](docs-flobtive-textfields) and add it to the engine's library.

#### Usages
- `createTextfield(name, props, onload)`
- `createTextfield(name, props)`
- `createTextfield(name, onload)`

#### Parameters
- name
  - Type: `string`
  The name of the textfield being created. Must be unique to other flevaclip names.
- props
  - Type: `object`
  - Default textfield properties.
  - Values:
    Property | Description | Type | Default
    --: | --- | --- | ---
    **_alpha** | The textfield's alpha transparency value. | `number` | `1`
    **_anchorX** | The textfield's horizontal axis. | `number` | `0`
    **_anchorY** | The textfield's vertical axis. | `number` | `0`
    **_backgroundColor** | The textfield's background color. | `string` | **dynamic:** `"none"` <br/> **input:** `"white"` <br/> **password:** `"white"`
    **_borderColor** | The textfield's border color. | `string` | **dynamic:** `"none"` <br/> **input:** `"green"` <br/> **password:** `"green"`
    **_fontColor** | The textfield's text color. | `string` | `"black"`
    **_fontFamily** | The textfield's font family. <br/> *Property not inherited by the password text type.* | `"string"` | **dynamic:** `"Arial, Sans-Serif"` <br/> **input:** `"Arial, Sans-Serif"` <br/> **password:** `"monospace"`
    **_fontSize** | The textfield's font size, in pixels. <br /> `Min: 8 \| Max: 80` | `number` | `20`
    **_height** | The vertical dimension of the textfield, in pixels.  <br /> `Min: 1` | `number` | `100`
    **_lineHeight** | The textfield's height of a line. | <br/> *Property not inherited by the password text type.* | `number` | `_fontSize`
    **_multiline** | The textfield's multiline text config type. <br/> `true \| false` <br/> *Only set once upon textfield creation* | `boolean` | `true`
    **_padding** | The textfield's padding value. | `number` | `0`
    **_rotation** | The textfield's rotation. | `number` | `0`
    **_text** | The textfield's text content. | `string` | `""`
    **_textAlign** | The textfield's horizontal alignment of text. | `string` | `"left"`
    **_type** | The textfield's text type. <br/> `"dynamic" \| "input" \| "password"` <br/> *Only set once upon textfield creation.* | `string` | `"dynamic"`
    **_visible** | The textfield's visibility. | `boolean` | `true`
    **_width** | The horizontal dimension of the textfield, in pixels.  <br /> `Min: 1` | `number` | `100`
    **_wordWrap** | The textfield's wordwrap property. <br/> *Property not inherited by the password text type.* <br/> *Property only inherited by the multiline text config type.* | `boolean` | `true`
    **_x** | The textfield's horizontal position. | `number` | `0`
    **_y** | The textfield's vertical position. | `number` | `0`
  - > For more information, see [Textfield Properties](docs-flobtive-textfields#properties)
- onload
  - Types: `function` | `Script`
    - `function`: The onload function which is called when the textfield is loaded.
    - `Script`: The script reference which is called when the textfield is loaded.
  - > The `function` or `Script` returned is used as the textfield's `onunload`.

#### Notes
- Additional parameters passed as [scriptions](Docs-Conventions#scription) are also stored as additional textfield onloads.

#### Example
Assuming `const createTextfield = flevar.createTextfield;`.

Create a textfield with two onloads, to be used in scenes later:
```js
/* Within engine's onload */
createTextfield("myTextfield", { _x: 50, _text: "Nice initial text" }, function onload(textfield) {
  /* Within textfield's onload */

  flevar.trace(textfield._x);
  flevar.trace(textfield._y);
  flevar.trace(textfield._width);
  flevar.trace(textfield._height);
  flevar.trace(textfield._text);
}, function onload2(textfield) {
  /* Within textfield's onload */

  flevar.trace("Hello World!");
});

/* Output if the textfield loads */
// > 50
// > 0
// > 100
// > 100
// > "Nice initial text"
// > "Hello World!"
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `createTimeout(scription, milliseconds, ...args)`
Calls a [scription](Docs-Conventions#scription) or evaluates an expression after a specified number of milliseconds.

#### Parameters
- scription
  - Types: `function` | `Script`
    - `function`: The function that will be executed.
    - `Script`: A reference to an existing Script that will be executed.
- milliseconds
  - Type: `number`
  - The number of milliseconds to wait before executing the code. <br /> *If omitted, the value 0 is used.*
  - Default: `0`
- args
  - Optional
  - Additional parameters to pass to the scription.

#### Returns
- Type: `string`
  - A string representing the `ID` value of the timer that is set. <br /> *Use this value with the [deleteTimeout()](#deletetimeoutid) method to cancel the timer.*

#### Example
Assuming `const createTimeout = flevar.createTimeout;`

Using a plain function:
```js
// create plain "Hello world!" function
const myFunction = function(a, b) {
  trace(`${a} + ${b} = ${a + b}`);
}

// call function after 3 seconds
createTimeout(myFunction, 3000, 20, 45);

/* Output expected */
// > "20 + 45 = 65"
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `deleteLoop(id)`
Deletes existing loop with the speficied id.

#### Parameters
- id
  - Type: `string`
  - The name of the loop returned by the [createLoop()](#createloop) method.

#### Example
Assuming `const deleteLoop = flevar.deleteLoop;` and a previous loop exists:
```js
const myLoop = flevar.createLoop(function() {
  trace("Hello world");
}, 3000);
```

Delete `myLoop`:
```js
deleteLoop(myLoop);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `deleteTimeout(id)`
Prevents [scription](Docs-Conventions#scription) in existing timeout from executing.

#### Parameters
- id
  - Type: `string`
  - The name of the timer returned by the [createTimeout()](#createtimeoutscription-milliseconds-args) method.

#### Example
Assuming `const deleteTimeout = flevar.deleteTimeout;` and a previous loop exists:
```js
const myTimeout = flevar.createTimeout(function() {
  trace("Hello world");
}, 3000);
```

Delete `myTimeout`:
```js
deleteTimeout(myTimeout);
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `resetScene()`
Reloads the current active scene.

#### Notes
- `resetScene` requests the scene reload. i.e. All scripts in the current runtime cycle will be completed before the scene is reloaded.

#### Example
Assuming `const resetScene = flevar.resetScene;`, and the current scene is a scene called `"myScene"`.

Reset the current active scene:
```js
/* Within "myScene"s scripts */

if(flevar.Key.isReleased("R")) {
  resetScene();
}
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----


### `setState(state)`
Merges the engine's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.

#### Parameters
- state
  - Types: `object` | `function` | `Script`
    - `object`: The new state object by which to merge.
    - `function`: The new state function which is evaluated, and the returned object merged.
    - `Script`: The script reference which is evaluated, and the returned object merged.

#### Notes
- FlevaR's setState works similar to React's setState:
  - `object`s passed are merged with the state object.
  - `function`s or `Script`s passed are evaluated with a copy of the flobtive's state passed as its first parameter. The returned object is then merged with the state object.
- A re-appearance is only triggered when the values of state have changed. i.e. If setState passes values that all already exist in the flobtive's state, no re-appearance is triggered.

#### Example
Assuming `const trace = flevar.trace;`, and `const utils = flevar.utils;`.

Using `setState` with an `object`:
```js
/* Within engine's onload */

// trace the state value
trace(flevar.state);

// > { }

// modify the state
flevar.setState({ name: "Bob", currency: 200 });

// trace the state value
trace(flevar.state);

// > { name: "Bob", currency: 200 }
```

Assuming engine's state is as modified above.

Using `setState` with a `function`:
```js
/* Within engine's onload */

// trace the state value
trace(flevar.state);

// > { name: "Bob", currency: 200 }

// modify the state
flevar.setState(function(stateCopy) {
  // create a new state object intended to modify engine's state
  const newState = { color: "red", number: 24 };

  // loop through existing state attributes, using the copy of engine's state, so as to not alter it mistakenly
  for(const attributeName of Object.keys(stateCopy)) {
    // check if attribute is a number
    if(utils.isNumber(stateCopy[attributeName])) {
      // double the number value in the newState object
      newState[attributeName] = stateCopy[attributeName] * 2;
    }
  }

  // trace the newState value
  trace(newState);

  // > { color: "red", number: 24, currency: 400 }

  // return the newState object to be merged with the engine's state
  return newState;
});

// trace the state value
trace(flevar.state);

// > { name: "Bob", currency: 400, color: "red", number: 24 }
```

Assuming a script has been created:
```js
/* Within engine's onload */

flevar.createScript("stateFunc", function(stateCopy) {
  return { message: "Hello World!" };
});
```

Using `setState` with `Script` reference:
```js
/* Within engine's onload */

// trace the state value
trace(flevar.state);

// > { }

// modify the state
flevar.setState(flevar.getScript("stateFunc"));

// trace the state value
trace(flevar.state);

// > { message: "Hello World!" }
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

### `useScene(name)`
Unloads the current active scene and loads the specified scene. Ignored if specified scene is already the current active scene.

#### Parameters
- name
  - Type: `string`
  - A label to identify the name of a scne existing in the engine's library.

#### Notes
- `useScene` requests the scene change. i.e. All scripts in the current runtime cycle will be completed before the scene is changed.

#### Example
Assuming `const useScene = flevar.useScene;`, and a scene called `"myScene"` exists in the engine's library.

Use current scene:
```js
/* Within engine's onload */

useScene("myScene");
```

Assuming a current (`"menu"`) scene is active, and clicking a button goes to another scene:
```js
/* Within prefab's onload */

prefab.onClick = function() {
  // go to game scene
  useScene("level1");
}
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

### `useState(state)`
Overwrites the engine's current state with the object specified or evaluated from any functions specified. Triggers a re-appearance.

#### Parameters
- state
  - Types: `object` | `function` | `Script`
    - `object`: The new state object by which to use.
    - `function`: The new state function which is evaluated, and the returned object used.
    - `Script`: The script reference which is evaluated, and the returned object used.

#### Notes
- FlevaR's useState works similar to React's useState:
  - `object`s passed are used as the new state object.
  - `function`s or `Script`s passed are evaluated with a copy of the flobtive's state passed as its first parameter. The returned object is then used as the new the state object.
- A re-appearance is always triggered with useState, since even if the overwritten object has the same attributes and values, the object is new.

#### Example
Assuming `const trace = flevar.trace;`, and `const utils = flevar.utils;`.

Using `useState` with an `object`:
```js
/* Within engine's onload */

// trace the state value
trace(flevar.state);

// > { }

// modify the state
flevar.useState({ name: "Bob", currency: 200 });

// trace the state value
trace(flevar.state);

// > { name: "Bob", currency: 200 }
```

Assuming engine's state is as modified above.

Using `useState` with a `function`:
```js
/* Within engine's onload */

// trace the state value
trace(flevar.state);

// > { name: "Bob", currency: 200 }

// modify the state
flevar.useState(function(stateCopy) {
  // create a new state object intended to modify engine's state
  const newState = { color: "red", number: 24 };

  // loop through existing state attributes, using the copy of engine's state, so as to not alter it mistakenly
  for(const attributeName of Object.keys(stateCopy)) {
    // check if attribute is a number
    if(utils.isNumber(stateCopy[attributeName])) {
      // double the number value in the newState object
      newState[attributeName] = stateCopy[attributeName] * 2;
    }
  }

  // trace the newState value
  trace(newState);

  // > { color: "red", number: 24, currency: 400 }

  // return the newState object to be used as the new engine's state
  return newState;
});

// trace the state value
trace(flevar.state);

// > { color: "red", number: 24, currency: 400 }
```

Assuming a script has been created:
```js
/* Within engine's onload */

flevar.createScript("stateFunc", function(stateCopy) {
  return { message: "Hello World!" };
});
```

Using `useState` with `Script` reference:
```js
/* Within engine's onload */

// trace the state value
trace(flevar.state);

// > { }

// modify the state
flevar.useState(flevar.getScript("stateFunc"));

// trace the state value
trace(flevar.state);

// > { message: "Hello World!" }
```

<div align="right"><a href="#method-summary"><i>go to top</i></a></div>

-----

## \**(Working Draft)*